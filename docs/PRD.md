# Quiz Studio

## Purpose 

Application that allows users to play knowledge-testing quizzes and monitor progress.

## Target Users

Quiz players. Certification candidates.

## Goal

### Welcome Page

The Welcome page is the user's dashboard for starting quiz activities, discovering available quizzes, and reviewing learning progress.

### Browse available quizzes

A user can view a quiz if at least one of the following conditions is true:

- The Quiz is `Published`.
- The Quiz was uploaded by the `Current User`.

### Question pool

The backend guarantees well-formed question data.

Quiz play cannot start when no questions are available.

Part data is optional only for quizzes with no parts. 
For quizzes with parts, the player must enforce part selection.

If the quiz contains parts:

- User must select one or more parts before starting the quiz.
- All parts are selected by default.
- Quiz play cannot start if the selected parts result in zero available questions.
- Only questions belonging to the selected parts should be included in the quiz play.
- All gameplay modes must use only questions from selected parts.

If the quiz does not contain parts:

- Use all quiz questions.
- Do not display part-related UI elements.

### Play quiz in two gameplay modes

**Instant Feedback mode**

Questions ordering:

- Question sort fields should not be used during quiz play.
- Questions must be ordered in the following groups by Progress:

1. Unanswered
2. Incorrect
3. Improved
4. Correct

- Within each group, questions should be randomly ordered.

Process:

- Questions are presented one at a time.
- After each answer submission, the user immediately sees whether the answer is correct or incorrect.
- User may revisit previous questions for review purposes but cannot modify submitted answers.
- Learning progress will be updated after each answer submission.

If the user gives a correct answer: 

1. Display a success answer banner.
2. Wait for 2 seconds.
3. Automatically move to the next question.

If the user gives wrong answer:

1. Display an incorrect answer banner.
2. Display explanation section if an explanation is available for the question.
3. Replace the `Evaluate Answer` button with a `Continue` button
4. The user must manually proceed to the next question.

After all session questions are answered (correctly or incorrectly):
- Display toast message indicating the quiz session is complete.
- Display Quiz Details page for the completed quiz.

**Exam mode (timed assessment)**

Before starting, the user must select exam parameters:

- The number of questions to include in the quiz play (cannot exceed the number of questions available after part filtering).
- The time allowed for completion.

Questions ordering:

- Exam Mode intentionally ignores learning progress.
- Questions are selected randomly from the available question pool until the requested number of questions is reached.
- Selected questions are displayed in random order.

Process:

- All questions are answered without immediate feedback.
- A countdown timer is displayed during the assessment.
- Explanations are shown only after the quiz is completed.
- User may move between questions until submission.
- The quiz can be submitted only manually or automatically if the timer reaches zero.
- All unanswered questions are treated as incorrect when the exam is automatically submitted.
- After quiz submission the session result will be calculated (number of correct answers / total questions included in the session * 100).
- Exam is passed if the unrounded session result is equal to `Passing Score` or more.

Submission:

- If the submission starts, wait navigating (in any possible scenario) for all remaining progress updates until completion.
- Reloading or closing the page will not guarantee completion of submission.
- If the submission fails, display a submission error message.
- Do not attempt to roll back or repeat the submission.
- Only after submission (successful or failed) the Quiz Result will be displayed.

**Abandonment rules (Exam Mode only)**

Leaving an unsubmitted exam abandons the session by actions such as:
- Navigating away using the in-app Back button. 
- Using the browser Back button.
- Changing routes, reloading, or closing the page.

An abandoned exam must:
- Stop its timer.
- Discard its session.
- Show no Quiz Results.
- Make no learning-progress updates.
- Display Quiz Details page (in any possible scenario).
- Abandoned exam session cannot be resumed.

### Answer questions

Supported question types ONLY:

**Single choice**

- More than one variant with exactly one correct variant means a single-choice answer.
- The correct variant must be selected.

**Multiple choice**

- More than one correct variant means a multiple-choice answer.
- All correct variants must be selected.
- No incorrect variants may be selected.
- Partial matches are considered incorrect.

**Text answer**

- One variant means a text answer.
- Exact text match is required after trimming whitespace and converting both values to the same case.
- Correctness compares against the value in the single variant.

For `Single Choice` and `Multiple Choice` questions, preserve the original option order if the answer variants contain sequence markers such as 1., 2., 3., A., B., or C.. Otherwise, randomly shuffle the answer options once at the start of the quiz session and keep the same order throughout that session.

### Question Progress Model

Progress values:

0 or no Usage record exists = Unanswered (never answered)
1 = Incorrect (last answer was wrong)
2 = Improved (first successful answer after an incorrect answer)
3 = Improved (continued successful reinforcement)
4 = Improved (near mastery)
5 = Correct (mastered)

### Question Progress Count Rules

For completion calculations:

- Progress (0-1) are considered `Incomplete`.
- Progress (2-5) are considered `Completed`.

Detailed progress count:

- Progress (0) counted as `Unanswered`.
- Progress (1) counted as `Incorrectly answered`.
- Progress (2-4) counted as `Improved`.
- Progress (5) counted as `Correctly answered`.

A quiz with no questions is not mastered.

### Parameters

Number of Quizzes In Progress to display on Welcome page = 5
Number of Trending Quizzes to display on Welcome page = 5
Number of Recently Published Quizzes to display on Welcome page = 5
Number of Best Players to display on Welcome page = 4

`Passing Score` = 80%
`Entry Score` = 25%

## Application Flow

Welcome Page
-> Quiz List
-> Quiz Details
-> Quiz Play
-> Quiz Results

## MVP Screens

### Welcome Page

**Welcome header**

Welcome heading and supporting text.

**Quick actions** 

Allow the user to perform quick actions.
- Browse Quizzes.
- Create Quiz with AI `AIQuizCreate`.
- Create Quiz with TRIVIA `triviaQuiz`.

**Continue learning** 

Continue learning section shows quizzes that the user has started but not yet completed.

`Not yet completed quizzes` defined as:
- Existing progress record in `Usage` for the `Current User` with existing corresponding `Quiz`.
- It must match rule for `available quizzes`.
- `Usage.Percentage` must be less than 100.
- The list is limited to the number of quizzes in progress to display on the Welcome page.

**Recommended Quizzes**

Recommended Quizzes shows trending and recently published quizzes that the user may be interested in.

`Trending Quizzes` defined as:
- Determined by backend `Usage` data and must match rule for `available quizzes`.
- Included only quizzes where number of users who played the quiz is greater than one.
- The number of displayed trending quizzes is limited.
- Order by number of users who played the quiz in descending order.

`Recently Published Quizzes` defined as:
- Determined by backend `Quiz` data and must match rule for `available quizzes`.
- The number of displayed recently published quizzes is limited.
- Order by uploaded date in descending order.

**Progress summary** 

Use the user's learning progress determined by backend `Usage` for the `Current User`. 
Only `Usage` records that correspond to existing `Quiz` and match rule for `available quizzes` are considered.

Calculate and show numbers of quizzes for metric:

- Needs practice (number of quizzes where `Current User` has `Usage.Percentage` from `Entry Score` and less than `Passing Score`).
- Mastered (number of quizzes where `Current User` has all questions with progress (5) Correct).
- Completed (number of quizzes where `Current User` has `Usage.Percentage` is equal `Passing Score` or more, but not all questions have progress (5) Correct).

**Achievements**

Achievements recognise user milestones and encourage continued engagement.
Achievement status must be determined by backend data (`Quiz` and `Usage`).
All achievements are always visible.
An achievement displayed as unlocked if its unlock condition is met.

List of achievements, order and unlock conditions:
- Completed Quiz (`Current User` has completed at least one quiz - `Usage.Percentage` is equal `Passing Score` or more).
- Mastered Quiz (`Current User` has mastered at least one quiz - all questions have progress (5) Correct).
- Published Quiz (at least one quiz uploaded by the `Current User` is `Published`).

**Best Players**

Displaying player statistics returned by the backend (`Usage`).
The number of displayed best players is limited.

Ranking users by: 
- Mastered (number of quizzes where user has all questions with progress (5) Correct)
- Completed (number of quizzes where user has `Usage.Percentage` is equal `Passing Score` or more excluding number of Mastered)

Order by: 
1. Mastered descending 
2. Completed descending 
3. `SyncBy` ascending as a deterministic tie-breaker.

Use only users presenting in usage data.
Everyone can view other users’ statistics.
Use `SyncBy` as a user name here. <!-- for now -->

User can:

- Open Quiz Library.
- Generate Quiz with AI `AIQuizCreate`.
- Generate Quiz with TRIVIA `triviaQuiz`.
- Navigate to Trending and Recently Published Quizzes.

### Quiz List

Display available quizzes:

- Quiz name.
- Quiz completion progress (`Usage.Percentage`).
- Upload Date, Time and Uploaded By information.
- Publication status (`Quiz.Published`).
- Number of questions in the quiz.

Do not provide any other information except listed above.

User can:

- Search, Filter and Sort quizzes.
- Open Quiz details.
- Generate new quiz `AIQuizCreate`.
- Generate new quiz `triviaQuiz`.

### Quiz Details

Display selected quiz details:

- Quiz name.
- Detailed progress from `Usage`.
- Total number of questions (the total quiz size).
- Upload Date, Time and Uploaded By information.
- Parts list (only when the quiz contains parts).

User can:

- Start quiz in instant feedback or exam mode.
- Select parts to be included in the quiz.
- Clone existing quiz `AIQuizClone`.

User can in addition if the Quiz is uploaded by the `Current User`:

- Publish Quiz.
- Unpublish Quiz.

### Quiz Play

Display:

- Quiz name.
- Remaining time is displayed only in Exam Mode.
- Session progress (answered questions / questions included in the current play session).
- Part name is displayed only when the quiz contains parts.
- Question and possible answers.

User can:

- Return to Quiz Details.
- Evaluate answer in Instant Feedback mode.
- Submit Quiz in Exam mode.
- Abandon the exam session (only in Exam mode).
- Navigate to next or previous question.

### Quiz Results

Display:

- Quiz name.
- Result score in percentage.
- Number of correct, incorrect, unanswered and total questions included in the current play session.
- List of questions with correct and submitted answers.

User can:

- Navigate to Quiz Details.

## Demo Mode

Quiz Studio provides an optional Demo Mode for running the front-end without the use of the backend:

- Demo Mode can only be selected manually. Live OData mode remains the default.
- Demo Mode uses local fixture data with the fixture-defined current user.
- Answer progress and Publish/Unpublish changes update only in-memory demo data. 
- Quiz progress and question states are maintained only in-memory and are not persisted to the backend.
- Dialogs opened in Demo Mode do not affect the backend.

Demo fixture content is flexible. Collections may be empty; do not require specific numbers of quizzes, questions, parts, players, or published quizzes.

### Question Progress Update Rules (Demo Mode ONLY)

In non-Demo Mode, question progress update is handled by the backend ONLY.

Demo Usage.Percentage = (questions with Progress 2–5 / total quiz questions) * 100, rounded to two decimal places. For a quiz with no questions, use 0%.

A question answered correctly on the first attempt is immediately considered mastered and receives Progress = 5.
The Improved state (2-4) applies only to questions that were previously answered incorrectly.
A question is considered mastered only when Progress = 5.

If the user answers a question correctly:
0 (Unanswered) -> 5 (Correct)
1 (Incorrect) -> 2 (Improved)
2 (Improved) -> 3 (Improved)
3 (Improved) -> 4 (Improved)
4 (Improved) -> 5 (Correct)
5 (Correct) -> 5 (Correct)

If the user answers a question incorrectly:
Progress is set to 1 (Incorrect), regardless of the previous value.

### AI Create, TRIVIA Create, and AI Clone Dialogs (Demo Mode ONLY)

In Demo Mode, users may open:
- AI Create dialog.
- AI Clone dialog.
- TRIVIA Create dialog.

These dialogs are preview-only: 
- Submit buttons are disabled. 
- No quiz is generated, cloned, saved.
- No calls are made to the backend.


