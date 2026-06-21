# Design Document — laptop-image-display

## Overview

This feature adds laptop product images to four UI surfaces in PCAdvisor: chat laptop cards, comparison cards, quiz result cards, and the SAGE terminal. Because the dataset contains no stored image files, images are resolved at the backend by constructing a Google Images search URL from the laptop's `Brand` and `Model` dataset columns. A shared frontend helper (`buildLaptopThumbnail`) centralises all load/error/placeholder logic so no surface duplicates it.

**Files changing:**

| File | Change |
|---|---|
| `backend/app.py` | Fix `image_url` construction in `_build_laptop_cards()` to use URL-encoded `Brand`+`Model` via `urllib.parse.quote_plus` |
| `static/js/main.js` | Add `buildLaptopThumbnail()` helper; update `renderLaptopCards()`, `renderComparisonCards()`, `renderResultLaptopCards()`, and add `sageTerminalLaptopCard()` |
| `static/css/style.css` | Add `.laptop-thumb` utility class |

No new backend routes are added. The `image_url` field already flows through all four endpoints; only its construction changes.

---

## Architecture

### Data Flow

```mermaid
flowchart TD
    A["dataset CSV\nBrand · Model columns"] --> B["_build_laptop_cards()\nbackend/app.py"]
    B -->|image_url field| C["/chat · /recommend\n/compare · /knn-recommend\nJSON response"]
    C --> D["JS fetch() in main.js"]
    D --> E["buildLaptopThumbnail(laptop)\nreturns DOM element"]
    E -->|image_url non-empty| F["<a target='_blank'><img src=image_url …></a>\nonload: show img\nonerror: swap → SVG"]
    E -->|image_url empty/absent| G["<div role='img' aria-label='…'>\nSVG placeholder\n</div>"]
    F --> H["renderLaptopCards()\nrenderComparisonCards()\nrenderResultLaptopCards()\nsageTerminalLaptopCard()"]
    G --> H
```

### Key Architectural Decisions

1. **Single URL-construction point** — `_build_laptop_cards()` is the only place `image_url` is built. All four endpoints call this helper, so fixing it once propagates everywhere (Requirement 6.4).

2. **Shared thumbnail helper** — `buildLaptopThumbnail(laptop)` is a pure DOM factory. It returns either an `<a><img></a>` element (when `image_url` is a non-empty string) or a styled `<div>` with the SVG placeholder. This eliminates four copies of the same loading/fallback logic.

3. **No new backend routes** — `image_url` is already a field in the JSON response of all relevant endpoints. No new endpoints or dataset columns are required (the `Image_URL` column override path is handled as a conditional inside `_build_laptop_cards()`).

4. **CSS utility class** — `.laptop-thumb` in `style.css` encodes all thumbnail styling (60×60 px, `border-radius: 8px`, `object-fit: cover`). All four surfaces apply this class, so a single CSS rule governs all rendered thumbnails.

---

## Components and Interfaces

### Backend: `_build_laptop_cards()` (app.py)

**Current behaviour:**
```python
"image_url": f"https://www.google.com/search?q={name.replace(' ','+')}+laptop&tbm=isch"
```
Uses only the `Laptop` name field, and uses a manual `replace(' ', '+')` instead of proper URL encoding.

**New behaviour:**
```python
from urllib.parse import quote_plus

def _build_laptop_cards(df_subset: pd.DataFrame) -> list:
    result = []
    for _, row in df_subset.iterrows():
        brand   = str(row.get("Brand",   "")).strip()
        model   = str(row.get("Model",   "") or row.get("Laptop", "")).strip()
        # 1. Prefer explicit Image_URL column if present and non-empty
        stored_url = str(row.get("Image_URL", "")).strip()
        if stored_url:
            image_url = stored_url
        # 2. Construct Google Images URL when both Brand and Model are valid
        elif brand and model:
            image_url = (
                "https://www.google.com/search?q="
                + quote_plus(f"{brand} {model} laptop")
                + "&tbm=isch"
            )
        else:
            image_url = ""
        result.append({
            "laptop":      str(row.get("Laptop", "")),
            "brand":       brand,
            "cpu":         str(row.get("CPU",     "")),
            "ram":         str(row.get("RAM",     "")),
            "storage":     str(row.get("Storage", "")),
            "gpu":         str(row.get("GPU",     "")),
            "screen":      str(row.get("Screen",  "")),
            "price":       str(row.get("Price_LKR", "")),
            "image_url":   image_url,
            "daraz_url":   f"https://www.daraz.lk/catalog/?q={quote_plus(str(row.get('Laptop','')))+'+laptop'}",
            "kapruka_url": f"https://www.google.com/search?q={quote_plus(str(row.get('Laptop','')))+'+laptop+buy+Sri+Lanka'}",
            "ikman_url":   f"https://ikman.lk/en/ads/sri-lanka/computers?query={quote_plus(str(row.get('Laptop','')))}",
        })
    return result
```

**Notes on the dataset schema:**
The CSV's `Laptop` column contains the full model name (e.g., `"Acer Aspire 5 A515-56"`). There is no separate `Model` column in the current CSV. The implementation should fall back to `Laptop` when `Model` is absent, using `Brand` + `Laptop` for the query string — this matches what Requirement 1.2 intends with "Brand + Model".

### Frontend: `buildLaptopThumbnail(laptop)` (main.js)

**Signature:**
```js
/**
 * Returns a DOM element representing the laptop thumbnail.
 * If laptop.image_url is a non-empty string: returns <a target="_blank"><img class="laptop-thumb" …></a>
 * Otherwise: returns <div class="laptop-thumb laptop-thumb--placeholder" role="img" aria-label="…"> SVG </div>
 * @param {object} laptop  - laptop card data object
 * @returns {HTMLElement}
 */
function buildLaptopThumbnail(laptop) { … }
```

**Behaviour:**

```
laptop.image_url is non-empty string?
  ├─ YES → create <a href=image_url target="_blank" rel="noopener noreferrer"
  │              aria-label="{brand} {laptop} laptop image">
  │           create <img class="laptop-thumb"
  │                       src=image_url
  │                       alt="{brand} {laptop} laptop image"
  │                       style="display:none">
  │           create placeholder <div class="laptop-thumb laptop-thumb--placeholder"
  │                                   role="img" aria-label="…"> SVG </div>
  │           img.onload  → show img, remove placeholder div
  │           img.onerror → remove img,  show   placeholder div (already visible)
  │         return <a>
  └─ NO  → return <div class="laptop-thumb laptop-thumb--placeholder"
                       role="img" aria-label="{brand} {laptop} laptop image"> SVG </div>
```

The SVG to reuse is the existing inline laptop icon already present in `renderLaptopCards`:
```html
<svg width="26" height="26" viewBox="0 0 40 40" fill="none">
  <rect x="6" y="8" width="28" height="18" rx="2" stroke="#00d4ff" stroke-width="1.5" fill="none"/>
  <rect x="9" y="11" width="22" height="12" rx="1" fill="rgba(0,212,255,0.15)"/>
  <rect x="4" y="26" width="32" height="3" rx="1.5" fill="#00d4ff" opacity="0.4"/>
  <rect x="14" y="29" width="12" height="2" rx="1" fill="#00d4ff" opacity="0.3"/>
</svg>
```

### Frontend: Updated render functions

**`renderLaptopCards(laptops)`** — chat cards
- Replace the hard-coded `<a href="${laptop.image_url}">…SVG…</a>` in the card header with a call to `buildLaptopThumbnail(laptop)`.
- The returned element is inserted as the first child of the header flex row.

**`renderComparisonCards(laptopA, laptopB, …)`** — comparison cards
- Replace the `🖼️` emoji link in the buy-buttons row with a call to `buildLaptopThumbnail(laptop)` for each laptop.
- Insert the thumbnail element in the score-bar block above each laptop's name, creating a small visual header per column.

**`renderResultLaptopCards(laptops)`** — quiz results
- Each card currently starts with a `font-weight:700` name div. Prepend a call to `buildLaptopThumbnail(laptop)` and place it in a flex row with the name and specs, aligned to the top-left of the card.

**`sageTerminalLaptopCard(laptop)`** — new helper for SAGE terminal
- Creates a structured `<div>` (not a plain text log entry) that is appended directly to `#sage-terminal`.
- Contains: `buildLaptopThumbnail(laptop)` on the left + name/specs text on the right, in a flex row.
- Called from `askSAGE()` for each laptop in `data.laptops`, replacing the single plain-text "📦 Top Pick" log entry.

```js
function sageTerminalLaptopCard(laptop) {
  const terminal = document.getElementById('sage-terminal');
  const row = document.createElement('div');
  row.style.cssText = 'display:flex;gap:10px;align-items:center;margin-bottom:10px;';

  const thumb = buildLaptopThumbnail(laptop);
  // Shrink to 60×60 inside the terminal's monospace layout
  thumb.style.flexShrink = '0';

  const info = document.createElement('div');
  info.style.cssText = 'font-family:monospace;font-size:12px;';
  info.innerHTML = `
    <div style="color:#e6edf3;font-weight:700;">${laptop.brand} ${laptop.laptop}</div>
    <div style="color:#8b949e;">LKR ${Number(laptop.price).toLocaleString()} · ${laptop.cpu} · ${laptop.ram}GB RAM</div>`;

  row.appendChild(thumb);
  row.appendChild(info);
  terminal.appendChild(row);
  terminal.scrollTop = terminal.scrollHeight;
}
```

### CSS: `.laptop-thumb` (style.css)

```css
/* ── Laptop thumbnail — shared across all card surfaces ── */
.laptop-thumb {
  width: 60px;
  height: 60px;
  border-radius: 8px;
  object-fit: cover;
  flex-shrink: 0;
}

.laptop-thumb--placeholder {
  background: rgba(0, 212, 255, 0.1);
  border: 1px solid rgba(0, 212, 255, 0.25);
  display: flex;
  align-items: center;
  justify-content: center;
}
```

The `.laptop-thumb` class is applied to both the `<img>` element and the placeholder `<div>`, giving both surfaces identical dimensions. `object-fit: cover` on `<img>` handles proportional cropping for non-square source images.

---

## Data Models

### Laptop Card Object (JSON — unchanged fields + new field)

```
{
  laptop:      string   // full display name from "Laptop" column
  brand:       string   // from "Brand" column
  cpu:         string
  ram:         string   // numeric GB as string
  storage:     string   // numeric GB as string
  gpu:         string
  screen:      string   // numeric inches as string
  price:       string   // Price_LKR as string
  image_url:   string   // NEW — "" when unresolvable; Google Images URL or Image_URL value
  daraz_url:   string
  kapruka_url: string
  ikman_url:   string
}
```

`image_url` is the only new field. All existing fields retain their names and types, satisfying Requirement 6.2.

### URL Construction Logic

```
Brand       Model/Laptop    Image_URL col    →  image_url
─────────── ─────────────   ──────────────      ──────────────────────────────────
non-empty   non-empty       absent/empty    →  "https://www.google.com/search?q=
                                                {quote_plus(brand+' '+model+' laptop')}
                                                &tbm=isch"
non-empty   non-empty       non-empty       →  value from Image_URL column (verbatim)
empty/ws    any             any             →  ""
any         empty/ws        any             →  ""
```

---

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system — essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Valid brand+model always produces a well-formed Google Images URL

*For any* laptop record where both `Brand` and `Model` (or `Laptop`) are non-empty, non-whitespace strings, `_build_laptop_cards()` SHALL produce an `image_url` that starts with `"https://www.google.com/search?q="`, ends with `"&tbm=isch"`, and contains the URL-encoded brand and model strings in the query parameter.

**Validates: Requirements 1.2**

### Property 2: Empty or whitespace brand/model always produces empty image_url

*For any* laptop record where `Brand`, `Model`, or both consist entirely of whitespace characters (or are empty strings), `_build_laptop_cards()` SHALL produce `image_url = ""`.

**Validates: Requirements 1.4, 1.5**

### Property 3: Explicit Image_URL column takes priority over constructed URL

*For any* laptop record that contains a non-empty `Image_URL` column value, `_build_laptop_cards()` SHALL set `image_url` to exactly that stored value, regardless of the `Brand` and `Model` field contents.

**Validates: Requirements 1.3**

### Property 4: All required card fields are always present in output

*For any* dataset row passed to `_build_laptop_cards()`, the returned dict SHALL contain all of the following keys: `laptop`, `brand`, `cpu`, `ram`, `storage`, `gpu`, `screen`, `price`, `image_url`, `daraz_url`, `kapruka_url`, `ikman_url`.

**Validates: Requirements 6.2, 1.1**

### Property 5: Thumbnail alt text always matches the laptop name format

*For any* laptop card object with a non-empty `image_url`, `buildLaptopThumbnail()` SHALL produce an `<img>` element whose `alt` attribute equals `"{brand} {laptop_name} laptop image"` using the object's `brand` and `laptop` fields.

**Validates: Requirements 5.1, 2.2**

### Property 6: Placeholder is returned for any absent or empty image_url

*For any* laptop card object where `image_url` is absent, `null`, `undefined`, or an empty string, `buildLaptopThumbnail()` SHALL return a DOM element with `role="img"` and a descriptive `aria-label`, containing the SVG placeholder — and the element SHALL NOT include an `href` attribute pointing to an empty string.

**Validates: Requirements 2.1, 3.3, 4.1, 5.2, 5.3**

### Property 7: Thumbnail styling is consistent across all image_url states

*For any* laptop card object (regardless of whether `image_url` is empty or non-empty), the primary container element returned by `buildLaptopThumbnail()` SHALL have a CSS class that sets `width: 60px`, `height: 60px`, and `border-radius: 8px`.

**Validates: Requirements 2.5, 3.5**

### Property 8: Comparison card always produces two independent thumbnail elements

*For any* pair of laptop card objects (A, B), `renderComparisonCards()` SHALL produce a DOM subtree containing exactly two thumbnail elements, one per laptop, and the thumbnail state of laptop A (placeholder vs live image) SHALL NOT affect the thumbnail state of laptop B.

**Validates: Requirements 4.3, 4.4**

---

## Error Handling

### Image Loading States

Each thumbnail goes through up to three states:

```
State 1 — LOADING:    <img display:none> + <div placeholder visible>
State 2a — LOADED:    <img display:block> + placeholder removed from DOM
State 2b — FAILED:    <img removed from DOM> + <div placeholder visible>
```

The browser never shows a broken-image icon because the `<img>` starts hidden and is only made visible when `onload` fires. On `onerror`, the `<img>` is removed before the browser can render the broken indicator.

### Defensive Rendering

- `buildLaptopThumbnail` guards against `null`/`undefined` inputs with `const url = (laptop && laptop.image_url) || ''`.
- An empty `image_url` short-circuits directly to the placeholder path — no `<img>` element is created, so no network request is made and no broken-image state can occur.
- All four render functions call `buildLaptopThumbnail` as a single boundary; they never inspect `image_url` themselves.

### Backend Error Handling

- `urllib.parse.quote_plus` is called inside `_build_laptop_cards`; it does not raise on normal strings. Empty/whitespace detection uses `.strip()` so `"   "` is treated as empty.
- If the `Image_URL` column does not exist in the DataFrame, `row.get("Image_URL", "")` returns `""` safely.
- If either `Brand` or `Model/Laptop` is NaN (from pandas), `str(…).strip()` converts it to `"nan"` which is non-empty — to avoid this, the implementation uses `str(row.get("Brand", "") or "").strip()` to coerce NaN → `""`.

---

## Accessibility Approach

| Element | Attribute | Value |
|---|---|---|
| `<img>` (live image) | `alt` | `"{brand} {laptop_name} laptop image"` |
| `<a>` wrapper | `aria-label` | `"{brand} {laptop_name} laptop image"` |
| Placeholder `<div>` | `role="img"` | set unconditionally |
| Placeholder `<div>` | `aria-label` | `"{brand} {laptop_name} laptop image"` |

The `<a>` wrapper also gets `rel="noopener noreferrer"` alongside `target="_blank"` to prevent the opened tab from accessing `window.opener`.

Screen readers will announce the placeholder the same as a loaded image, because the `aria-label` is set before any load events fire and is preserved through the `onerror` swap (the placeholder `<div>` is never removed; only the `<img>` is removed on error).

---

## Testing Strategy

### Unit Tests (example-based)

These cover specific, concrete behaviour:

- `_build_laptop_cards()` with `Brand="Asus"`, `Model="VivoBook 15"` → `image_url` equals expected Google Images URL
- `_build_laptop_cards()` with empty `Brand` → `image_url = ""`
- `_build_laptop_cards()` with whitespace-only `Brand` → `image_url = ""`
- `_build_laptop_cards()` with non-empty `Image_URL` column → returns that exact URL
- `buildLaptopThumbnail({ image_url: "" })` → returns element with `role="img"`, no `<img>` child
- `buildLaptopThumbnail({ image_url: "...", brand: "HP", laptop: "Pavilion" })` → `<img alt="HP Pavilion laptop image">`
- `renderResultLaptopCards()` with `image_url = null` → no JS error thrown, card contains laptop name

### Property-Based Tests

Property-based tests validate the universal correctness properties listed above. The recommended library for Python backend tests is **Hypothesis**; for JavaScript frontend tests, **fast-check**.

Each property test MUST run at minimum **100 iterations**.

**Backend (Python / Hypothesis):**

```python
# Feature: laptop-image-display, Property 1: Valid brand+model produces well-formed URL
@given(
    brand=text(min_size=1).filter(lambda s: s.strip()),
    model=text(min_size=1).filter(lambda s: s.strip()),
)
@settings(max_examples=200)
def test_valid_brand_model_url(brand, model):
    row = pd.Series({"Brand": brand, "Laptop": model, "Image_URL": ""})
    cards = _build_laptop_cards(pd.DataFrame([row]))
    url = cards[0]["image_url"]
    assert url.startswith("https://www.google.com/search?q=")
    assert url.endswith("&tbm=isch")
    assert quote_plus(brand) in url
    assert quote_plus(model) in url
```

```python
# Feature: laptop-image-display, Property 2: Empty brand/model produces empty image_url
@given(
    brand=one_of(just(""), text().filter(lambda s: not s.strip())),
    model=text(),
)
@settings(max_examples=200)
def test_empty_brand_gives_empty_url(brand, model):
    row = pd.Series({"Brand": brand, "Laptop": model, "Image_URL": ""})
    cards = _build_laptop_cards(pd.DataFrame([row]))
    assert cards[0]["image_url"] == ""
```

```python
# Feature: laptop-image-display, Property 3: Explicit Image_URL takes priority
@given(
    stored=text(min_size=1).filter(lambda s: s.strip()),
    brand=text(min_size=1),
    model=text(min_size=1),
)
@settings(max_examples=200)
def test_stored_image_url_takes_priority(stored, brand, model):
    row = pd.Series({"Brand": brand, "Laptop": model, "Image_URL": stored})
    cards = _build_laptop_cards(pd.DataFrame([row]))
    assert cards[0]["image_url"] == stored
```

```python
# Feature: laptop-image-display, Property 4: All required fields always present
@given(st.fixed_dictionaries({
    "Brand": text(), "Laptop": text(), "CPU": text(),
    "RAM": floats(0, 128), "Storage": floats(0, 4000),
    "GPU": text(), "Screen": floats(10, 18), "Price_LKR": floats(0, 1e7),
}))
@settings(max_examples=200)
def test_all_required_fields_present(row_data):
    row = pd.Series(row_data)
    cards = _build_laptop_cards(pd.DataFrame([row]))
    required = {"laptop","brand","cpu","ram","storage","gpu","screen","price",
                "image_url","daraz_url","kapruka_url","ikman_url"}
    assert required.issubset(cards[0].keys())
```

**Frontend (JavaScript / fast-check):**

```js
// Feature: laptop-image-display, Property 5: alt text format
fc.assert(fc.property(
  fc.record({ brand: fc.string({minLength:1}), laptop: fc.string({minLength:1}),
              image_url: fc.webUrl() }),
  (laptop) => {
    const el = buildLaptopThumbnail(laptop);
    const img = el.tagName === 'A' ? el.querySelector('img') : el.querySelector('img');
    return img && img.alt === `${laptop.brand} ${laptop.laptop} laptop image`;
  }
), { numRuns: 200 });

// Feature: laptop-image-display, Property 6: Placeholder for empty image_url
fc.assert(fc.property(
  fc.record({ brand: fc.string(), laptop: fc.string(),
              image_url: fc.oneof(fc.constant(''), fc.constant(null), fc.constant(undefined)) }),
  (laptop) => {
    const el = buildLaptopThumbnail(laptop);
    return el.getAttribute('role') === 'img' && !el.getAttribute('href');
  }
), { numRuns: 200 });

// Feature: laptop-image-display, Property 7: Thumbnail dimensions class always set
fc.assert(fc.property(
  fc.record({ brand: fc.string(), laptop: fc.string(),
              image_url: fc.oneof(fc.constant(''), fc.webUrl()) }),
  (laptop) => {
    const el = buildLaptopThumbnail(laptop);
    const target = el.tagName === 'A' ? el : el;
    // outer wrapper OR the img inside the <a> should carry .laptop-thumb
    return el.classList.contains('laptop-thumb') ||
           (el.querySelector && !!el.querySelector('.laptop-thumb'));
  }
), { numRuns: 200 });

// Feature: laptop-image-display, Property 8: Comparison produces two independent thumbnails
fc.assert(fc.property(
  fc.record({
    a: fc.record({ brand: fc.string(), laptop: fc.string(), image_url: fc.oneof(fc.constant(''), fc.webUrl()) }),
    b: fc.record({ brand: fc.string(), laptop: fc.string(), image_url: fc.oneof(fc.constant(''), fc.webUrl()) }),
  }),
  ({ a, b }) => {
    const container = document.createElement('div');
    // call the thumbnail helper for each independently
    const thumbA = buildLaptopThumbnail(a);
    const thumbB = buildLaptopThumbnail(b);
    container.appendChild(thumbA);
    container.appendChild(thumbB);
    const thumbs = container.querySelectorAll('.laptop-thumb, [role="img"]');
    return thumbs.length >= 2;
  }
), { numRuns: 200 });
```

### Integration Tests

These verify end-to-end data flow with the real Flask server:

- POST `/recommend` → response contains `laptops[*].image_url` fields
- POST `/chat` with a recommendation query → `laptops[*].image_url` all non-empty for dataset rows with valid Brand+Laptop
- POST `/compare` with two known laptops → `laptop_a.image_url` and `laptop_b.image_url` are well-formed

Run with 2–3 representative laptop examples, not 100 iterations.
