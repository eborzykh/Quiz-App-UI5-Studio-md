# UI Specification

**Startup Mode and Readiness**

Resolve the selected mode before creating service models.

**Live mode** (default):

- Before rendering the `Welcome Page`, complete a minimal readable request against both the `Quiz` and `Usage` services.
- Both requests must complete with valid OData responses. Empty result sets are valid responses and must not be treated as connection failures.
- On HTTP errors, authentication failures, malformed responses, or timeouts, display the `No Backend Connection Page`.
- Retry repeats both checks. Never switch automatically to demo mode.

**Demo mode**:

- Use Demo mode only when explicitly selected. Never fall back from failed live mode; do not create or call Quiz or Usage OData models.
- Validate the local fixture before showing the Welcome page. On failure, show a demo-data error; retry reloads and revalidates the fixture.
- Show the demo indicator and preview notice defined in `UI_TEXTS.md`. Do not imply that local changes were saved to the backend.
- Keep the AI Create and TRIVIA Create preview launchers enabled in Demo Mode. 
- Keep the AI Clone preview launcher enabled when shown; show it only when the opened quiz contains questions. Normal busy and loading states still apply.
- Initialize preview dialogs with local values. Keep fields editable; leave unavailable option lists empty and disable their selectors. Guard submission handlers against backend calls and local quiz creation.
- Keep answer progress and Publish/Unpublish changes in memory only; reset them on reload.

# Welcome Page

Display the Achievements and Best Players sections side by side in a single horizontal row.
Position Achievements on the left and Best Players on the right.

## Welcome Header Section

Display Welcome heading text with emphasized style.
Display supporting text.

Layout:
- Display heading prominently and make it the focal point of the section.
- Align supporting text below the heading.

## Quick Actions Section

Display section title.

Display actionable cards:
- Browse Quizzes - navigates to Quiz List.
- Create Quiz with AI - opens the existing Create Quiz with AI dialog.
- Create Quiz with TRIVIA - opens the existing TRIVIA quiz dialog.

Each actionable card consists of:
1. Icon.
2. Title.
3. Supporting text. 
4. Action button.

Layout:
- Cards must use content-driven layout, without excessive spacing between elements.
- Use consistent card dimensions, rounded corners, subtle borders, and equal spacing.

On success, each creation dialog navigates to the created quiz’s Details page.

## Continue Learning Section

Display section title.

Layout:
- Display the section in a full-width container.

Elements:
- Display cards as a horizontal carousel.

Layout:
- Cards must use content-driven layout, without excessive spacing between elements.
- Use consistent card dimensions, rounded corners, subtle borders, and equal spacing.

Each quiz card consists of elements arranged vertically into sections:
1. Quiz name.
2. Progress indicator showing `Usage.Percentage` on a 0–100% scale, where 100% represents the total number of questions in the Quiz.
3. Number of `completed` and total number of questions.
4. Go to Quiz action button - opens Quiz Details.

## Recommended Quizzes Section

Display section title.

Layout:
- Display the section in a full-width container.

### Category navigation

Display horizontally arranged category tabs below the section header.

Category tabs:
1. Trending (selected by default)
2. Recently Published

Requirements:
- Only one category can be selected at a time.
- The selected tab uses a blue background with white text.
- Unselected tabs use a neutral background with dark text.

### Quiz cards

Display quiz cards in a single horizontal row below the tabs.
Show up to 5 cards within the visible area.

Layout:
- Cards must use a compact, content-driven layout, without excessive spacing between elements.
- Use consistent card dimensions, rounded corners, subtle borders, and equal spacing.

**Quiz Cards for Trending category**

Organise the card vertically into sections:
1. Quiz Name as a card title.
2. Number of users who played the quiz as an emphasized text.
3. Uploaded by, upload date and number of questions in the quiz as secondary text.
4. Go to Quiz button - opens Quiz Details.

**Quiz Cards for Recently Published category**

Organise the card vertically into sections:
1. Quiz name as a card title.
2. Number of days since upload date as an emphasized text.
3. Uploaded by, upload date and number of questions in the quiz as secondary text.
4. Go to Quiz button - opens Quiz Details.

## Progress Summary Section

Display section title.

Display progress summary for metrics:
1. Mastered quizzes.
2. Completed quizzes.
3. Quizzes needing practice.

Each metric must contain the following elements:
- Status icon.
- Numeric value.
- Metric label.

Layout:
- Display section in a full-width container without scrollbars.
- Display metrics arranged in a single horizontal row.
- Each metric must display content in a single horizontal row.

## Achievements Section

Display section title.

Display achievements as a list of items.
1. Completed Quiz.
2. Mastered Quiz.
3. Published Quiz.

Content of each achievement row:
- Achievement icon (prize or award) on the left
- Achievement title
- Achievement description
- Achievement status indicator (locked/unlocked) aligned to the right

Layout:
- Do not display scrollbars.
- Display achievements as a vertical list.
- Display one achievement per row.

## Best Players Section

Display section title.

Display players as a table.

Content of each player row:
1. Rank.
2. Player.
3. Mastered.
4. Completed.

Layout:
- Show column headers.
- Rank is displayed as a visual badge.
- Do not display scrollbars.
- Display players in a table.
- One player per row.

# Quiz List 

If there are no quizzes available, display the mode-specific `Message No Quizzes Available`.

## Header

Display page header with title.

## Quiz Search Filter Sort Section

Search quizzes by name only.

### Filter Quizzes by:

1. All available quizzes.
2. Uploaded by the `Current User`.
3. Uploaded by other users selected from the list.
    
### Sort Quizzes by:

1. Quiz name.
2. Uploaded date.
3. Most played quizzes.
4. Last attended.
5. Most progressed.

## Quiz Cards Section

Display quizzes as cards.

Layout:
- Cards must use content-driven layout, without excessive spacing between elements.

Each card must contain:
1. Quiz Name as a card title.
2. Micro chart with progress of completion `Usage.Percentage`.
3. Publication status indicator `Published` or `Not Published`.
4. Uploaded by, upload date and number of questions in the quiz as secondary text.
5. Go to Quiz button - opens Quiz Details.

# Quiz Details 

The page includes a dropdown context menu with items (publishing actions only):
1. Publish Quiz - Publishes the quiz.
2. Unpublish Quiz - Unpublishes the quiz.

## Header

Display Quiz name in emphasized style.

## Primary Action Section

Display main action buttons in emphasized style:
- Instant feedback button - triggers instant feedback mode.
- Exam mode button - triggers exam mode.

Disable action buttons when no questions are available after part selection, if applicable.

## Parts Section

Visible only when the quiz contains parts.

Display checkbox list for quiz parts:
- Checkbox.
- Part name.

Requirements:
- Parts must be ordered by `Sort` field.
- Buttons to select/deselect all items are not required.

## Progress Section

Display the section title and a compact learning-progress panel.

### Progress Chart Section

Display a donut chart with four clearly separated progress segments:
1. Correct - positive green.
2. Improved - lighter positive green.
3. Incorrect - negative red.
4. Unanswered - neutral blue-gray.

Layout:
- Place the chart and detailed breakdown in balanced columns on desktop.
- Show `Usage.Percentage` as an enlarged value in the center of the chart.
- Display the `Completed` label beneath the percentage.
- Render the chart without animation.

### Detailed Progress Section

Display a detailed count breakdown beside the chart on desktop and below it on narrow screens.

Display rows in this order:
1. `Correct`.
2. `Improved`.
3. `Incorrect`.
4. `Unanswered`.
5. `Total questions`.

Requirements:
- Display a small circular indicator beside each of the first four labels.
- Match each indicator color to its corresponding chart segment.
- Align numeric counts consistently.
- Give the `Total questions` row stronger visual emphasis.
- Use subtle separators between rows.
- Preserve the same category order, hierarchy, and color mapping on narrow screens.

## Clone Quiz with AI Card Section

Display actionable cards:
- Clone Quiz with AI - opens the existing Clone Quiz with AI dialog.

Actionable card consists of:
1. Icon.
2. Title.
3. Supporting text. 
4. Action button.

Layout:
- Compact horizontal action card.
- Cards must use content-driven layout, without excessive spacing between elements.
- Use consistent card dimensions, rounded corners, subtle borders, and equal spacing.

On success, creation dialog navigates to the created quiz’s Details page.

## Details Section

Do not display section title.

Display in a single line with subdued style:
- Uploaded by.
- Uploaded on date and time.

# Quiz Play

Align sections in a centered shared content column:
- Question Section.
- Feedback Section.
- Answer Section.
- Explanation Section.

## Header

Display back button at the top left corner of the header.
Display Quiz name at the page header.
Display Remaining time (Exam Mode only) at the top right corner of the header.

### Back button

**Instant Feedback Mode**

Back button navigates to the Quiz Details page with no confirmation.

**Exam Mode**

Display the Abandonment confirmation dialog (do not pause the exam session timer):
- Cancel - continue the exam session; 
- Abandon - abandons the exam session.

## Progress Section

Display progress indicator showing the number of answered questions and the total number of questions included in the current play session (e.g., "Answered 3 of 10").

Layout:
- Display at the top of the section, below the header.
- Full width.

## Question Section

Display the question text.

Layout:
- Positioning the question text at the top of the section.
- Apply 2rem above the question text and 1.5rem below it.
- Display the question as readable body text.
- Use a regular or medium font weight at approximately 1.25rem.
- Use comfortable line spacing, approximately 1.5.
- Wrap naturally and show the full question. 
- Do not truncate, clamp, or set a fixed height.
- Left-align the question text.

## Feedback Section

Display the feedback for the current question below the Question Section and above the Answer Section.

Layout:
- For a correct answer, display the success styling container with text.
- For an incorrect answer, display the error styling container with text.

## Answer Section

Display the answer controls for the current question below the Feedback Section.

Layout:
- Arrange answer controls vertically.
- Left-align the answer text.
- Use a smaller font for answer option labels: approximately 80% of the current question text size.
- Use 0.75rem gap in each side of answer-selection control; wrapped labels must not change the gap or move the control.
- Center the answer-selection control vertically within the full answer row, including multiline labels.
- Wrap long answer text within the available width next to its control.
- Let each option row grow to contain all wrapped lines, with the spacing below the complete text.
- Keep wrapped text fully visible; do not truncate, clamp, clip, overflow, or introduce horizontal scrolling.
- Use comfortable vertical spacing between answer-option rows.
- Disable the answer controls after the current answer has been evaluated.

Render exactly one answer-control type according to the question type:

Single choice:
- Radio buttons.
- Allow only one option to be selected.

Multiple choice:
- Checkboxes.
- Allow multiple options to be selected.

Text answer:
- Input field.

## Explanation Section

Display the explanation for the current question below the Answer Section.

## Actions Section

Display below the Explanation Section.

Position:
- Horizontal centre.

Elements:
- Evaluate Answer button.
- Continue button. 
- Submit Quiz button.

## Navigation Section

Display navigation buttons in the page footer:
- Previous button at the left side.
- Next button at the right side.

# Quiz Results

Align sections in a centered shared content column giving vertical spacing between each section:
- Quiz Name Section.
- Session Score and Result Section.
- Statistics Section.
- Questions Analysed Section.

## Quiz Name Section

Display Quiz name centre-aligned horizontally in emphasised style.

## Session Score and Result Section

Display the session result as a visible enlarged status banner.

Layout:
- Display passed text when the unrounded current session score >= `Passing Score`.
- Display failed text when the unrounded current session score < `Passing Score`.
- Use color corresponding to the result (red for failed, green for passed).

Display supporting score:
- Current score in percentage.
- Correct answers count for the current session / total questions in the session.
- `Passing Score` in percentage.

Layout:
- Display in a single horizontal row.
- Centre-aligned.
- Style as supporting text.

## Statistics Section

Do not display section title for the Statistics Section.

Display the current session statistics:
- Correct.
- Incorrect.
- Unanswered.
- Total questions.

Layout:
- Horizontal list with thin muted dividers between each metric.

## Questions Analysed Section

Display the list of questions with correct and submitted answers.

Each question should display:
- An indication of whether the submitted answer was correct or incorrect.
- The question text.
- The submitted answer (if provided by the user for the current question).
- The correct answer (if submitted answer is available and it is incorrect).
- The explanation for the question (if available for the current question).

Layout:
- Vertical list with clear separation between each question.
- Wrap naturally and show the full question. 
- Do not truncate, clamp, or set a fixed height.
- Left-align the question text.

## Footer

Display action buttons in emphasized style:
- Return button - navigates to the Quiz Details page.

<!-- Dialogs -->

# Dialog Windows

## Exam Parameters

Layout:
- Apply UI pattern Dialog Window Layout.
- Keep padding consistent and adjust window width and height based on content.

Fields:
- Number of questions — numeric step input, approximately 10rem wide.
- Time allowed — numeric step input, approximately 10rem wide.

Buttons:
- Start Exam button
- Cancel button

## Create Quiz with AI

Open a dialog initialized from the `GetDfltsFor_AIQuizCreate` service function.

Initialize fields from the service defaults. 
If a value-help request fails, show a warning and use the service-provided default when available.

Layout:
- Apply UI pattern Dialog Window Layout.

Fields:
- New quiz name — single-line input, full width.
- Content — multi-line text area, full width, approximately 8rem high.
- Number of questions — numeric step input, approximately 10rem wide.
- API key — (masked) full width, maximum 50 characters.
- Model (select from the AI model value-help entity set).

Buttons:
- Generate Quiz button
- Cancel button

Submission and response handling:
- Submit with `AIQuizCreate` and follow the UI guidelines for handling missing or invalid quiz IDs and request errors as specified in the API documentation.
- Close the dialog and open the new quiz’s Details page when a usable quiz ID is returned. 
- If the result is uncertain or the request fails, keep the dialog open.

## Clone Quiz with AI

Show this action only when the opened quiz contains questions.

Open a dialog initialized from `GetDfltsFor_AIQuizClone` for the current quiz.

Initialize fields from the service defaults. 
If a value-help request fails, show a warning and use the service-provided default when available.

Layout:
- Apply UI pattern Dialog Window Layout.

Fields:
- New quiz name — single-line input, full width.
- Number of questions — numeric step input, approximately 10rem wide.
- Adjust difficulty (select from the difficulty value-help entity set)
- Include progress and activity (select from the progress value-help entity set)
- API key — (masked) full width, maximum 50 characters.
- Model (select from the AI model value-help entity set)

Buttons:
- Clone Quiz button
- Cancel button

Submission and response handling:
- Submit with `AIQuizClone` and follow the UI guidelines for handling missing or invalid quiz IDs and request errors as specified in the API documentation.
- Close the dialog and open the new quiz’s Details page when a usable quiz ID is returned. 
- If the result is uncertain or the request fails, keep the dialog open.

## Create Quiz with TRIVIA

Open a dialog initialized from `GetDfltsFor_triviaQuiz`.

Initialize fields from the service defaults. 
If a value-help request fails, show a warning and use the service-provided default when available.

Layout:
- Apply UI pattern Dialog Window Layout.

Fields:
- New quiz name — single-line input, full width.
- Category (select from available TRIVIA categories).
- Difficulty (select from available difficulty options).
- Number of questions — numeric step input, approximately 10rem wide.

Buttons:
- Create Quiz button
- Cancel button

Submission and response handling:
- Submit with `triviaQuiz` and follow the UI guidelines for handling missing or invalid quiz IDs and request errors as specified in the API documentation.
- Close the dialog and open the new quiz’s Details page when a usable quiz ID is returned. 
- If the result is uncertain or the request fails, keep the dialog open.

<!-- Common UI patterns for dialogs, forms, and other interactive elements -->

# UI Patterns

## Dialog Window

Layout:

- Use a single-column form with consistent spacing and labels above fields.
- Desktop/tablet width: approximately 32rem; stretch to full screen on phones.
- Add inner horizontal padding of approximately 1.5rem on desktop/tablet and 1rem on phones.
- Align warning messages, labels, and fields to the same content edges.
- Keep a small gap between each label and its field, with approximately 1rem between field groups.
- Keep footer actions outside the scrollable content area.
- Allow vertical scrolling when the content exceeds the available height.

<!-- No Backend Connection Page -->

# No Backend Connection Page

Elements:
- Informational message indicating that the backend connection is not available and the Welcome Page cannot be displayed.

Buttons:
- Retry connecting to the backend.

