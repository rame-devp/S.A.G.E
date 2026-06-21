# Requirements Document

## Introduction

This feature enhances the PC Buying Advisor chatbot's laptop comparison and recommendation display to match the quality and clarity of tools like ChatGPT's structured comparisons. Currently the chatbot can suggest and compare laptops, but the output is largely plain text or minimally styled. The goal is to produce structured, dimension-by-dimension comparisons with clear visual winners per category, a ranked multi-laptop view, and an explicit "best pick" recommendation — all rendered intelligently in the chat interface and the quiz results section.

The feature touches the backend comparison engine (`comparator.py`), the Flask API (`app.py`), and the frontend rendering (`main.js`, `style.css`).

---

## Glossary

- **Advisor**: The PC Buying Advisor chatbot web application.
- **Comparison_Engine**: The backend module (`comparator.py`) responsible for scoring and comparing laptops.
- **LLM**: The large language model (Llama via Groq) used to generate natural-language analysis.
- **Laptop_Card**: A visual UI component that displays a single laptop's key specs, price, and purchase links inside the chat.
- **Comparison_Card**: A structured UI component that displays two or more laptops side-by-side across labelled dimension rows.
- **Dimension**: A measurable laptop attribute used in comparison: CPU, RAM, Storage, GPU, Display (screen size), Battery, and Price.
- **Score**: A normalised floating-point value (0.0–1.0) produced by the Comparison_Engine for a single laptop in a given use-case context.
- **Best_Pick**: The laptop identified by the Comparison_Engine as the highest-scoring option for the user's stated use case and budget.
- **Verdict_Block**: A UI element that prominently displays the Best_Pick, its score advantage, and a one-sentence justification.
- **Use_Case**: A named activity profile (gaming, programming, video editing, data science, office, student, general) that drives the weighting of dimensions in scoring.
- **RAG_Engine**: The semantic search module (`rag_engine.py`) that retrieves relevant laptops from the dataset.
- **Chat_Interface**: The chatbot panel rendered in the browser via `index.html` and `main.js`.
- **Quiz_Results**: The `#results` section rendered after the user completes the budget/use-case quiz modal.

---

## Requirements

### Requirement 1: Structured Dimension-by-Dimension Comparison Display

**User Story:** As a user, I want to see a side-by-side comparison of laptops across labelled dimensions, so that I can quickly understand how each laptop performs in the areas that matter to me.

#### Acceptance Criteria

1. WHEN the Chat_Interface receives a comparison response containing two or more laptops, THE Comparison_Card SHALL render a row for each of the following dimensions: CPU, RAM, Storage, GPU, Display, and Price.
2. THE Comparison_Card SHALL display the winning laptop in each dimension row with a distinct visual highlight (e.g., coloured border or badge).
3. WHEN two laptops tie on a dimension, THE Comparison_Card SHALL display the row as a tie without highlighting either laptop as the winner.
4. THE Comparison_Card SHALL display each laptop's actual spec value for every dimension row, not just a win/loss indicator.
5. WHEN the screen width is 640 px or less, THE Comparison_Card SHALL stack the laptop columns vertically so the layout remains readable on mobile devices.

---

### Requirement 2: Best Pick Verdict Block

**User Story:** As a user, I want the chatbot to clearly state which laptop is the best choice and why, so that I can make a confident purchase decision without reading through all the details.

#### Acceptance Criteria

1. WHEN the Comparison_Engine produces a winner for a comparison query, THE Verdict_Block SHALL display the Best_Pick's brand and model name prominently at the top of the comparison result.
2. THE Verdict_Block SHALL display the Best_Pick's overall Score as a percentage rounded to the nearest whole number (e.g., "Score: 78%").
3. THE Verdict_Block SHALL include a one-sentence justification from the LLM that explains why the Best_Pick wins for the user's Use_Case.
4. IF the score difference between the two laptops is less than 0.05 (on the 0.0–1.0 scale), THEN THE Verdict_Block SHALL display "Near Tie" instead of declaring a single winner, and SHALL list both laptops as viable options.
5. THE Verdict_Block SHALL be visually distinct from surrounding chat messages using an accent-coloured border and a trophy icon.

---

### Requirement 3: Ranked Multi-Laptop Recommendation View

**User Story:** As a user, I want recommended laptops to be displayed in a ranked order with their scores visible, so that I can compare options at a glance and understand which is the best fit.

#### Acceptance Criteria

1. WHEN the Advisor returns three or more recommended laptops, THE Chat_Interface SHALL render the laptops sorted by their Score in descending order.
2. THE Laptop_Card for the highest-ranked laptop SHALL display a "Best Pick" badge.
3. THE Laptop_Card for the second-ranked laptop SHALL display a "Runner Up" badge.
4. WHEN a Use_Case is known, THE Laptop_Card SHALL display the dimension weights used for scoring as a small label (e.g., "Ranked for: Gaming").
5. THE Laptop_Card SHALL display the laptop's Score as a visual progress bar alongside the numerical percentage value.

---

### Requirement 4: Use-Case-Aware Comparison Scoring

**User Story:** As a user, I want the comparison to reflect my specific use case, so that the winner is the laptop that is actually best suited for what I need, not just the most expensive or fastest one.

#### Acceptance Criteria

1. WHEN a comparison or recommendation is triggered, THE Comparison_Engine SHALL apply the Use_Case weight profile (gaming, programming, video editing, data science, office, student, or general) to compute the Score.
2. WHEN no Use_Case is specified, THE Comparison_Engine SHALL default to the "general" weight profile.
3. WHEN the user's chat message explicitly contains a use-case keyword, THE Advisor SHALL pass the detected Use_Case to the Comparison_Engine for the current request.
4. THE Comparison_Card SHALL display the active Use_Case name so the user knows which profile was applied to the scoring.

---

### Requirement 5: Prose Comparison Narrative from the LLM

**User Story:** As a user, I want a human-readable explanation of the comparison result, so that I understand the reasoning behind the recommendation in plain language, not just numbers.

#### Acceptance Criteria

1. WHEN a two-laptop comparison is completed, THE LLM SHALL generate a comparison narrative covering: overall winner, per-laptop strengths, who should buy each laptop, and a value-for-money verdict.
2. THE comparison narrative SHALL be formatted with markdown headings and bullet points so it renders clearly inside the chat bubble.
3. THE LLM SHALL ground the narrative exclusively in the spec data provided by the Comparison_Engine and SHALL NOT fabricate specification values.
4. WHEN the Comparison_Engine detects a near-tie (score difference < 0.05), THE LLM SHALL acknowledge both laptops as strong options and frame the recommendation as use-case-dependent rather than declaring a single winner.
5. THE LLM SHALL produce the comparison narrative within 1200 tokens.

---

### Requirement 6: In-Chat "Compare" Button on Laptop Cards

**User Story:** As a user, I want to trigger a comparison directly from a laptop card, so that I can compare two recommended laptops without retyping their names.

#### Acceptance Criteria

1. THE Laptop_Card SHALL include a "Compare" button for every laptop card rendered in the Chat_Interface.
2. WHEN the user clicks the "Compare" button on a first laptop, THE Chat_Interface SHALL prompt the user to select a second laptop to compare with.
3. WHEN the user clicks "Compare" on a second laptop while a first laptop is already queued, THE Chat_Interface SHALL automatically send a comparison request for the two selected laptops without requiring any further user input.
4. WHEN only one laptop is queued and the user sends a free-text message that contains a second laptop name, THE Chat_Interface SHALL treat the queued laptop as Laptop A and the named laptop in the message as Laptop B for the comparison.
5. IF the user clicks "Compare" three or more times without completing a pair, THEN THE Chat_Interface SHALL discard any previous queue and start a new selection with the most recently clicked laptop as Laptop A.

---

### Requirement 7: Comparison Display in Quiz Results Section

**User Story:** As a user, I want the quiz results page to show the recommended laptops in a ranked comparison format, so that I get the same quality of information whether I use the quiz or the chat.

#### Acceptance Criteria

1. WHEN the Quiz_Results section displays three or more laptops, THE Advisor SHALL render the laptops using the same ranked Laptop_Card component used in the Chat_Interface.
2. THE Quiz_Results section SHALL display a Verdict_Block identifying the Best_Pick for the user's stated Use_Case and budget.
3. THE Verdict_Block in Quiz_Results SHALL include the Best_Pick's price and a two-sentence explanation of why it fits the user's Use_Case and budget.
4. WHEN a laptop in the Quiz_Results section exceeds the user's stated budget by any amount, THE Laptop_Card SHALL display a budget warning label.

---

### Requirement 8: Display Consistency and Accessibility

**User Story:** As a user, I want the comparison and recommendation displays to be readable and accessible, so that I can use them comfortably regardless of my device or assistive technology.

#### Acceptance Criteria

1. THE Comparison_Card SHALL use colour and an icon together (not colour alone) to indicate dimension winners, so the information is accessible to users with colour-vision deficiency.
2. THE Comparison_Card SHALL have sufficient colour contrast between text and background colours, meeting a minimum contrast ratio of 4.5:1 for normal text as required by WCAG 2.1 AA.
3. THE Laptop_Card and Comparison_Card SHALL include descriptive `aria-label` attributes on interactive elements (buttons and links) so screen readers can announce their purpose.
4. WHEN the Chat_Interface renders a Comparison_Card or Verdict_Block, THE Chat_Interface SHALL scroll the view to bring the new content into view automatically.
5. THE Comparison_Card and Verdict_Block SHALL match the existing dark-theme design system of the Advisor (using the CSS variables: `--bg`, `--card`, `--card2`, `--cyan`, `--purple`, `--text`, `--muted`, `--border`).
