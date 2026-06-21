# Implementation Plan: laptop-image-display

## Overview

Three files change in strict dependency order. The backend fix lands first (produces correct `image_url` values), then the CSS utility class is added (needed by the JS helper), then the JS `buildLaptopThumbnail` helper is written, and finally the four render functions that call it are updated. Each step is independently testable before the next begins.

## Tasks

- [ ] 1. Fix `image_url` construction in `backend/app.py`
  - [ ] 1.1 Add `urllib.parse.quote_plus` import and rewrite `_build_laptop_cards()`
    - Import `quote_plus` from `urllib.parse` at the top of `app.py`
    - Replace the manual `name.replace(' ', '+')` string inside `_build_laptop_cards()` with the three-branch logic described in the design:
      1. If `row.get("Image_URL", "")` is non-empty after `.strip()` → use it verbatim
      2. Else if both `brand` and `model` (falling back to `Laptop` column) are non-empty after coercing `NaN → ""` via `str(… or "").strip()` → construct `"https://www.google.com/search?q=" + quote_plus(f"{brand} {model} laptop") + "&tbm=isch"`
      3. Else → `image_url = ""`
    - Apply the same `quote_plus` fix to `daraz_url`, `kapruka_url`, and `ikman_url` in the same function so all URLs are properly encoded
    - _Requirements: 1.1, 1.2, 1.3, 1.4, 1.5, 6.2, 6.4_

  - [ ]* 1.2 Write property tests for `_build_laptop_cards()` (Hypothesis)
    - **Property 1: Valid brand+model always produces a well-formed Google Images URL**
    - **Validates: Requirements 1.2**
    - **Property 2: Empty or whitespace brand/model always produces empty `image_url`**
    - **Validates: Requirements 1.4, 1.5**
    - **Property 3: Explicit `Image_URL` column takes priority over constructed URL**
    - **Validates: Requirements 1.3**
    - **Property 4: All required card fields are always present in output**
    - **Validates: Requirements 6.2, 1.1**
    - Use the exact test skeletons from the design's Testing Strategy section; run each with `@settings(max_examples=200)`

- [ ] 2. Add `.laptop-thumb` CSS utility classes in `static/css/style.css`
  - [ ] 2.1 Append `.laptop-thumb` and `.laptop-thumb--placeholder` rules to `style.css`
    - Add the two CSS rules exactly as specified in the design (after the existing FAB media-query block is a clean insertion point):
      ```css
      .laptop-thumb {
        width: 60px; height: 60px;
        border-radius: 8px; object-fit: cover; flex-shrink: 0;
      }
      .laptop-thumb--placeholder {
        background: rgba(0, 212, 255, 0.1);
        border: 1px solid rgba(0, 212, 255, 0.25);
        display: flex; align-items: center; justify-content: center;
      }
      ```
    - _Requirements: 2.5, 3.5_

- [ ] 3. Implement `buildLaptopThumbnail()` helper in `static/js/main.js`
  - [ ] 3.1 Write the `buildLaptopThumbnail(laptop)` factory function
    - Add the function after the existing `renderMarkdown` utility (before the Chatbot section) so it is defined before any render function calls it
    - Guard against `null`/`undefined` with `const url = (laptop && laptop.image_url) || ''`
    - Non-empty `url` path: create `<a href=url target="_blank" rel="noopener noreferrer" aria-label="…">`, then create `<img class="laptop-thumb" src=url alt="{brand} {laptop} laptop image" style="display:none">` inside it, then create a sibling placeholder `<div class="laptop-thumb laptop-thumb--placeholder" role="img" aria-label="…">` containing the reused SVG icon; wire `img.onload` → show img + remove placeholder; wire `img.onerror` → remove img (placeholder stays visible); return the `<a>`
    - Empty `url` path: return the placeholder `<div>` directly (no `<a>`, no `<img>`, no network request)
    - Set `alt` / `aria-label` to `"${laptop.brand} ${laptop.laptop} laptop image"` in both branches
    - _Requirements: 2.1, 2.2, 2.3, 2.4, 2.5, 3.3, 4.1, 5.1, 5.2, 5.3, 6.1, 6.3_

  - [ ]* 3.2 Write property tests for `buildLaptopThumbnail()` (fast-check)
    - **Property 5: Thumbnail `alt` text always matches `"{brand} {laptop} laptop image"` format**
    - **Validates: Requirements 5.1, 2.2**
    - **Property 6: Placeholder returned for any absent or empty `image_url`**
    - **Validates: Requirements 2.1, 3.3, 4.1, 5.2, 5.3**
    - **Property 7: Thumbnail container always carries `.laptop-thumb` class (both states)**
    - **Validates: Requirements 2.5, 3.5**
    - Use the exact fast-check skeletons from the design's Testing Strategy section; run each with `{ numRuns: 200 }`

- [ ] 4. Update render functions to use `buildLaptopThumbnail()`
  - [ ] 4.1 Update `renderLaptopCards()` — chat laptop cards
    - Locate the hard-coded `<a href="${laptop.image_url}">…SVG…</a>` block inside the card header `innerHTML`
    - Remove that inline HTML block; instead, after creating `card` as a DOM element, call `buildLaptopThumbnail(laptop)` and `card.querySelector` the header flex row, then `insertBefore` (or `prepend`) the returned element as the first child of that row
    - The rest of the card's `innerHTML` (name, specs, price, buy buttons) is unchanged
    - _Requirements: 4.1, 4.2, 6.1, 6.3_

  - [ ] 4.2 Update `renderComparisonCards()` — comparison cards
    - For each laptop (A and B) in the score-bar section, call `buildLaptopThumbnail(laptop)` and insert the returned element above (or beside) the laptop name in its score-bar column
    - Replace the `🖼️` emoji `<a>` in the buy-buttons row with a call to `buildLaptopThumbnail(laptop)` so the thumbnail appears there too (or remove the emoji link in favour of the score-bar thumbnail, matching the design)
    - Ensure the two thumbnails are independent DOM elements so an `onerror` on one does not affect the other
    - _Requirements: 4.3, 4.4, 6.1, 6.3_

  - [ ] 4.3 Update `renderResultLaptopCards()` — quiz result cards
    - Refactor `renderResultLaptopCards` to build cards via DOM methods instead of `innerHTML` assignment, so `buildLaptopThumbnail(laptop)` can be inserted as a live DOM node
    - For each card, create a flex-row header element; call `buildLaptopThumbnail(laptop)` and `appendChild` the result as the first child; then append the name/specs/price text div alongside it
    - Keep all existing buy-link anchors intact
    - _Requirements: 3.1, 3.2, 3.3, 3.4, 3.5, 6.1, 6.3_

  - [ ] 4.4 Add `sageTerminalLaptopCard()` and update `askSAGE()` — SAGE terminal
    - Implement `sageTerminalLaptopCard(laptop)` exactly as shown in the design: flex row with `buildLaptopThumbnail(laptop)` on the left and monospace name/price/cpu/ram text on the right; append to `#sage-terminal`
    - In `askSAGE()`, replace the single `sageTerminalLog('📦 Top Pick', …)` call with a loop over `data.laptops` that calls `sageTerminalLaptopCard(laptop)` for each entry
    - _Requirements: 2.1, 2.2, 2.3, 2.4, 2.5, 2.6, 6.1, 6.3_

  - [ ]* 4.5 Write property test for `renderComparisonCards()` producing two independent thumbnails (fast-check)
    - **Property 8: Comparison card always produces two independent thumbnail elements**
    - **Validates: Requirements 4.3, 4.4**
    - Use the fast-check skeleton from the design's Testing Strategy section; run with `{ numRuns: 200 }`

- [ ] 5. Final checkpoint — Ensure all tests pass
  - Ensure all tests pass, ask the user if questions arise.

## Notes

- Tasks marked with `*` are optional and can be skipped for faster MVP
- Task 3 (JS helper) **must** complete before tasks 4.1–4.4; task 2 (CSS) must complete before task 3, since the helper applies `.laptop-thumb` class
- Task 1 (backend) is fully independent and can proceed in parallel with task 2
- Property tests use Hypothesis (backend, `pip install hypothesis`) and fast-check (frontend, `npm install fast-check`)
- The `renderResultLaptopCards` refactor in task 4.3 requires switching from `card.innerHTML = …` to DOM methods so the live thumbnail element can be inserted — this is the trickiest migration

## Task Dependency Graph

```json
{
  "waves": [
    { "id": 0, "tasks": ["1.1", "2.1"] },
    { "id": 1, "tasks": ["1.2", "3.1"] },
    { "id": 2, "tasks": ["3.2", "4.1", "4.2", "4.3", "4.4"] },
    { "id": 3, "tasks": ["4.5"] }
  ]
}
```
