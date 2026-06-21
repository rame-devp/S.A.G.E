# Requirements Document

## Introduction

The laptop-image-display feature enriches two existing touchpoints in the PCAdvisor application with visual content. Currently, when a customer interacts with the SAGE voice assistant or completes the "Start Quiz" flow, they receive text-based information about laptops. This feature adds relevant laptop images alongside that text content so customers can visually identify products, making recommendations and quiz results more engaging and easier to understand.

The feature covers two surfaces:
1. **SAGE Voice Assistant** — when the assistant mentions or recommends a specific laptop, an image of that laptop is displayed beside the text response.
2. **Start Quiz results** — when quiz results include a laptop, the laptop card shown to the user also displays a product image.

Because the dataset does not contain stored image files, the system will resolve laptop images by constructing a query URL to an external image-search provider (Google Images). An `Image_URL` column may optionally be added to the dataset to support direct image URLs in the future.

---

## Glossary

- **Image_Display_System**: The subsystem responsible for resolving, fetching, and rendering laptop images in the UI.
- **Laptop_Card**: A UI component that displays a single laptop's name, specs, price, and purchase links. Already present in the chat and quiz result views.
- **SAGE**: The voice assistant interface (Smart Advisor for Gadget Evaluation) accessed via the SAGE overlay.
- **Quiz_Flow**: The multi-step modal ("Start Quiz") that collects user preferences and calls the `/recommend` endpoint to return laptop suggestions.
- **Image_URL**: A fully qualified URL pointing to a representative product image for a given laptop model.
- **Placeholder_Image**: A fallback SVG laptop icon shown when a real product image cannot be resolved or fails to load.
- **Backend**: The Flask application (`backend/app.py`) that handles API routes and data logic.
- **Frontend**: The HTML/CSS/JS layer (`templates/index.html`, `static/js/main.js`, `static/css/style.css`) that renders the UI.

---

## Requirements

### Requirement 1: Image URL Resolution for Laptop Cards

**User Story:** As a customer, I want each laptop recommendation to show a product image, so that I can visually identify the laptop being recommended without needing to leave the page.

#### Acceptance Criteria

1. THE Image_Display_System SHALL attach an `image_url` field to every laptop card object returned by the `/chat`, `/recommend`, `/compare`, and `/knn-recommend` endpoints.
2. WHEN a laptop record has non-empty `Brand` and `Model` dataset columns, THE Image_Display_System SHALL construct `image_url` as `https://www.google.com/search?q={Brand}+{Model}+laptop&tbm=isch`, where `{Brand}` and `{Model}` are the URL-encoded values from those columns.
3. WHERE a dataset row contains an explicit `Image_URL` column with a non-empty, non-whitespace string value, THE Image_Display_System SHALL use that stored value as `image_url` instead of the constructed Google Images search URL.
4. IF the `Brand` field, the `Model` field, or both are empty strings or contain only whitespace, THEN THE Image_Display_System SHALL set `image_url` to an empty string `""`.
5. IF only the `Model` field is empty or whitespace but `Brand` is valid, THEN THE Image_Display_System SHALL set `image_url` to an empty string `""` rather than constructing a partial URL.

---

### Requirement 2: Display Laptop Image in SAGE Voice Assistant

**User Story:** As a customer using the SAGE voice assistant, I want to see an image of the laptop being discussed, so that I can visually connect the AI's recommendation to a real product.

#### Acceptance Criteria

1. WHEN the SAGE assistant returns a response that includes one or more laptop cards, THE Frontend SHALL render each laptop's `image_url` as a clickable thumbnail `<img>` inside the SAGE terminal display area, provided the `image_url` value is a non-empty string; IF a laptop object has no `image_url` or the value is an empty string, THEN THE Frontend SHALL render the laptop SVG placeholder icon in place of the thumbnail for that laptop.
2. WHEN the `image_url` contains the substring `tbm=isch`, THE Frontend SHALL render an `<a>` element wrapping an `<img>` tag where the `<img>` has an `alt` attribute set to `"{brand} {laptop_name} laptop image"`, so that clicking the thumbnail opens the Google Images search in a new browser tab.
3. WHILE a laptop image is loading, THE Frontend SHALL display the existing laptop SVG icon placeholder in the thumbnail position until the browser fires the image load success (`onload`) event.
4. IF a laptop image triggers an `onerror` event (network failure or unresolvable URL), THEN THE Frontend SHALL replace the broken image element with the laptop SVG placeholder icon, and THE Frontend SHALL NOT display any browser-default broken-image indicator to the user.
5. THE Frontend SHALL render laptop thumbnail images at a fixed width of 60px and a fixed height of 60px, with an 8px border-radius, and the image content SHALL fill its 60×60px bounds completely, cropping proportionally if the source image aspect ratio differs from 1:1.
6. WHEN a SAGE terminal log entry displays a laptop name, THE Frontend SHALL display the corresponding thumbnail image immediately to the left of the laptop name text within the same terminal entry line; IF the laptop's `image_url` is absent or empty, THEN THE Frontend SHALL display the laptop SVG placeholder icon in that position instead.

---

### Requirement 3: Display Laptop Image in Quiz Results (Start Quiz Flow)

**User Story:** As a customer completing the "Start Quiz" flow, I want to see an image of each recommended laptop in the results, so that I can quickly recognise and compare the options visually.

#### Acceptance Criteria

1. WHEN the Quiz_Flow displays laptop recommendation results from the `/recommend` endpoint response, THE Frontend SHALL render a 60×60px `<img>` element using `image_url` as its `src` attribute for each Laptop_Card shown in the quiz results section.
2. THE Frontend SHALL display the laptop image thumbnail in the top-left area of each Laptop_Card in the quiz results at 60px × 60px with an 8px border-radius.
3. IF the `image_url` field is an empty string, `null`, `undefined`, or absent from the quiz result data, THEN THE Frontend SHALL display the Placeholder_Image SVG icon without throwing a JavaScript error, and the placeholder container SHALL NOT include an `href` attribute pointing to an empty string.
4. WHEN a user clicks the laptop image thumbnail in a quiz result card AND the `image_url` is a non-empty string, THE Frontend SHALL open the `image_url` in a new browser tab.
5. THE Frontend SHALL render quiz result image thumbnails at 60px × 60px with an 8px border-radius, with image content filling the bounds and cropping proportionally when source aspect ratio differs from 1:1.

---

### Requirement 4: Consistent Image Display Across Chat Laptop Cards

**User Story:** As a customer using the chat interface, I want to see laptop images in the recommendation cards returned by the chatbot, so that the experience is visually consistent across all features.

#### Acceptance Criteria

1. WHEN the chat interface renders a Laptop_Card via `renderLaptopCards()`, THE Frontend SHALL display the laptop image thumbnail using the `image_url` field returned by the `/chat` endpoint; IF `image_url` is absent or empty, THE Frontend SHALL display the Placeholder_Image SVG icon in the card header.
2. THE Frontend SHALL replace the existing static laptop SVG icon in the Laptop_Card header with a live `<img>` element that attempts to load from `image_url` and falls back to the SVG icon via the `onerror` handler.
3. WHEN the chat interface renders a comparison card via `renderComparisonCards()`, THE Frontend SHALL display the image thumbnail for each of the two laptops being compared using that laptop's `image_url`.
4. IF the `image_url` for either laptop in a comparison card is empty, `null`, or triggers an `onerror` event, THEN THE Frontend SHALL display the Placeholder_Image for that laptop without affecting the visibility or layout of the other laptop's image in the same card.

---

### Requirement 5: Accessible Image Rendering

**User Story:** As a customer using assistive technology, I want laptop images to have descriptive alternative text, so that I can understand what each image represents even when images cannot be displayed.

#### Acceptance Criteria

1. THE Frontend SHALL set the `alt` attribute of every laptop thumbnail `<img>` element to `"{brand} {laptop_name} laptop image"`, where `{brand}` and `{laptop_name}` are the values from the laptop card data object at render time.
2. THE Frontend SHALL set `role="img"` on any non-`<img>` container element (e.g. a `<div>` or `<span>`) that acts as a standalone visual unit representing the laptop image.
3. IF an image fails to load and the Placeholder_Image SVG is displayed instead, THEN THE Frontend SHALL preserve a descriptive `aria-label` or `alt` attribute on the placeholder element so screen readers still announce the laptop model name.

---

### Requirement 6: No Degradation of Existing Functionality

**User Story:** As a developer, I want the image display feature to be additive only, so that existing chat, quiz, comparison, and voice assistant functionality is unaffected when images are unavailable.

#### Acceptance Criteria

1. WHEN the `image_url` field is absent from a laptop card object, THE Frontend SHALL render the Laptop_Card with all existing fields (name, specs, price, buy links) fully intact without throwing a JavaScript error.
2. THE Backend SHALL return all pre-existing laptop card fields — `laptop`, `brand`, `cpu`, `ram`, `storage`, `gpu`, `screen`, `price`, `daraz_url`, `kapruka_url`, `ikman_url` — with the same values as before this feature, alongside the new `image_url` field.
3. WHEN the image thumbnail container is absent (e.g. `image_url` is empty), THE Frontend SHALL NOT alter the width, height, alignment, or visibility of any other Laptop_Card element.
4. THE Backend's `_build_laptop_cards()` helper function SHALL be the single authoritative location where `image_url` is constructed, so that all endpoints (`/chat`, `/recommend`, `/compare`, `/knn-recommend`) produce consistent image URLs without duplicating the URL-construction logic.
