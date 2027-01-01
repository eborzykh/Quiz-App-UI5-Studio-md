# Backend Service

## OData Service

The application uses two OData V2 services.

Service Quiz provides quiz content and updates the user's learning progress.
Service Usage provides analytics, usage statistics and learning progress.

### Quiz

Service URL: 
<OData host>/sap/opu/odata/sap/ZNEPT_QZ_UI_QUIZ_M_O2/

Metadata URL: 
<OData host>/sap/opu/odata/sap/ZNEPT_QZ_UI_QUIZ_M_O2/$metadata

MVP Quiz actions:
- Publish
- Unpublish
- AIQuizClone
- AIQuizCreate
- triviaQuiz

MVP Question actions:
- activitySetCorrect
- activitySetIncorrect

### Usage

Service URL: 
<OData host>/sap/opu/odata/sap/ZNEPT_QZ_UI_USAGE_O2/

Metadata URL: 
<OData host>/sap/opu/odata/sap/ZNEPT_QZ_UI_USAGE_O2/$metadata

The service is read-only.

## MVP Quiz Entities

### Quiz

Acts as the root entity for retrieving quiz content.

Entity set: `Quiz`

Entity type: `cds_znept_qz_ui_quiz_m.QuizType`

Key: 
- `TestId`

Properties:
- `TestId`
- `UploadOn`
- `UploadAt`
- `UploadBy`
- `Description`
- `Upload_By_Name`
- `Published`
- `Part_Count`
- `Question_Count`

Navigation properties:
- `Quiz.to_Question`
- `Quiz.to_Part`

`TestId` is the OData entity key for a Quiz record within the Quiz service.

### Part (Optional)

`Part` is optional for the player and for quizzes that have no parts.

Entity set: `Part`

Entity type: `cds_znept_qz_ui_quiz_m.PartType`

Keys:
- `TestId`
- `PartId`

Properties:
- `TestId`
- `PartId`
- `Sort`
- `Description`
- `Version`

Navigation properties:
- `Part.to_Question`
- `Part.to_Quiz`

Associations:
- `Quiz.to_Part`: one quiz to zero or more parts.
  - Mapped by `TestId`.
- `Question.to_Part`: zero or one part for one question.
- `Part.to_Question`: one part to zero or more questions.

### Question

Entity set: `Question`

Entity type: `cds_znept_qz_ui_quiz_m.QuestionType`

Key:
- `TestId`
- `QuestionId`

Properties:
- `TestId`
- `QuestionId`
- `Question`
- `Explanation`
- `SortQuestion`
- `SortPart`
- `PartId`
- `PartDescription`

For questions without a part, the service returns `PartId = "0"` and an empty `PartDescription`. Treat this value as unassigned.

Navigation properties:
- `Question.to_Variant`
- `Question.to_Part`
- `Question.to_Quiz`

### Variant

Entity set: `Variant`

Key:
- `TestId`
- `QuestionId`
- `VariantId`

Properties:
- `TestId`
- `QuestionId`
- `VariantId`
- `Variant`
- `Correct`

Navigation properties:
- `Variant.to_Question`
- `Variant.to_Quiz`

### Current User

Entity set: `Current_User`

Entity type: `cds_znept_qz_ui_quiz_m.Current_UserType`

Key: `UserId`

Properties:
- `UserId`: required backend user ID, maximum 12 characters; metadata specifies an uppercase display format.
- `Language`: optional login language, maximum 2 characters.

The entity set is read-only. 

Use `Current_User.UserId` to identify the `Current User` in both services:
- `Quiz.UploadBy`: user who uploaded the quiz.
- `Usage.SyncBy`: user whose learning progress the record represents.

For every successful request, the backend guarantees exactly one record with a non-blank `UserId` identifying the authenticated backend user making the request.

## MVP Usage Entities

### Usage

Entity set: `Usage`

Entity type: `cds_znept_qz_ui_usage.UsageType`

Key:
- `SyncId`

Properties:
- `SyncId`
- `SyncBy`
- `TestId`
- `UploadOn`
- `UploadAt`
- `Description`
- `Total`
- `Percentage`
- `Progress`
- `Progress_Percent`
- `Progress_Number`
- `Correct`
- `Improved`
- `Incorrect`
- `Unanswered`
- `FirstOn`
- `LastOn`
- `UseDays`
- `LastOnDays`

Navigation properties:
- `Usage.to_Usage_Details`

The `SyncBy` field identifies the user whose learning progress and quiz statistics are represented by a Usage record.

The combination (`SyncBy`, `TestId`, `UploadOn`, `UploadAt`) uniquely identifies a user's Usage record for a quiz.

Critical Rule:
For matching Quiz records with Usage records across services MUST use (`TestId`, `UploadOn`, `UploadAt`) and MUST NOT use `TestId` alone.

### Usage Details

Entity set: `Usage_Details`

Entity type: `cds_znept_qz_ui_usage.Usage_DetailsType`

Key:
- `SyncId`
- `Progress`

Properties:
- `SyncId`
- `Progress`
- `TestId`
- `ProgressText`
- `Progress_Count`
- `ProgressInt`

Navigation properties:
- `Usage_Details.to_Usage`
- `Usage_Details.to_Usage_Questions`

### Usage Questions

Entity set: `Usage_Questions`

Entity type: `cds_znept_qz_ui_usage.Usage_QuestionsType`

Key:
- `SyncId`
- `QuestionId`

Properties:
- `SyncId`
- `QuestionId`
- `TestId`
- `PartId`
- `Question`
- `Explanation`
- `Sort`
- `Progress`

Navigation properties:
- `Usage_Questions.to_Usage_Details`

## MVP Quiz Actions

### Quiz Publish action

**Purpose:** 
Makes a quiz visible to all users.

Availability:
- Available only on Quiz Details level.
- Available only for unpublished quizzes (`Published` = "").

Returns:
- Updated quiz entity. 

UI Guidelines:
- Refresh quiz details after action completes.

### Quiz Unpublish action

**Purpose:**
Makes a quiz visible to the user who created the quiz.

Availability:
- Available only on Quiz Details level.
- Available only for published quizzes (`Published` = "X").

Returns:
- Updated quiz entity. 

UI Guidelines:
- Refresh quiz details after action completes.

### Quiz AIQuizClone action

**Purpose:**
Creates a new quiz by using AI to transform an existing quiz.

Availability:
- Available only on Quiz Details level.
- An existing quiz must be opened (`TestId` non-blank) and it must contain questions. 

Returns:
- New quiz entity. 

UI Guidelines:
- Open the new quiz’s Details page when a valid quiz ID (`TestId` non-blank) is received.
- If `TestId` is not a non-blank string, warn that the quiz may have been cloned and ask the user to check the Quiz List before retrying.
- On request errors or timeouts, show the error and the same warning. Do not retry automatically.

Metadata contract:
- Function import: `AIQuizClone`
- HTTP method: `POST`
- Return type: `QuizType` in the `Quiz` entity set.

| Parameter | Type | Metadata constraints |
|---|---|---|
| `TestId` | `Edm.String` | Maximum length 4 |
| `p_Name` | `Edm.String` | Maximum length 100; nullable |
| `p_Count` | `Edm.Int16` | Nullable |
| `p_Difficulty` | `Edm.String` | Maximum length 10; nullable; fixed values |
| `p_Progress` | `Edm.String` | Maximum length 10; nullable; fixed values |
| `p_Key` | `Edm.String` | Maximum length 50; nullable |
| `p_Model` | `Edm.String` | Maximum length 40; nullable; fixed values |

Defaults are read with `GetDfltsFor_AIQuizClone` (`GET`), passing the source `TestId`. The function returns the `ZNEPT_QZ_A_QUIZ_AI_CLONE` complex type.

Response handling:
- In the UI5 success callback, accept a quiz entity directly or inside the `AIQuizClone` property.

### Quiz AIQuizCreate action

**Purpose:**
Creates an entirely new AI-generated quiz.

Availability:
- Available only if no current quiz is selected.

Returns:
- New quiz entity. 

UI Guidelines:
- Open the new quiz’s Details page when a valid quiz ID (`TestId` non-blank) is received.
- If `TestId` is not a non-blank string, warn that the quiz may have been created and ask the user to check the Quiz List before retrying.
- On request errors or timeouts, show the error and the same warning. Do not retry automatically.

Metadata contract:
- Function import: `AIQuizCreate`
- HTTP method: `POST`
- Return type: `QuizType` in the `Quiz` entity set.

| Parameter | Type | Metadata constraints |
|---|---|---|
| `p_Name` | `Edm.String` | Maximum length 100 |
| `p_Topic` | `Edm.String` | No maximum length specified |
| `p_Count` | `Edm.Int16` | — |
| `p_Key` | `Edm.String` | Maximum length 50 |
| `p_Model` | `Edm.String` | Maximum length 40; fixed values |

Defaults are read with `GetDfltsFor_AIQuizCreate` (`GET`), which returns the `ZNEPT_QZ_A_QUIZ_AI_CREATE` complex type.

Response handling:
- In the UI5 success callback, accept a quiz entity directly or inside the `AIQuizCreate` property.

### AI value-help entity sets

The AI action forms obtain their selectable values from:

| Entity set | Value and display properties |
|---|---|
| `ZZNEPT_QZ_I_AI_MODEL_VH` | `Model`, `ModelText` |
| `ZZNEPT_QZ_I_AI_DIFFPAR_VH` | `Difficulty`, `DifficultyText` |
| `ZZNEPT_QZ_I_AI_PROGRESS_VH` | `Progress`, `ProgressText` |

The `p_Key` parameter is entered in a password field and is cleared when its dialog closes.

### Quiz triviaQuiz action

**Purpose:**
Creates a new quiz using external TRIVIA database questions.

Availability:
- Available only if no current quiz is selected.

Returns:
- New quiz entity.

UI Guidelines:
- Open the new quiz’s Details page when a valid quiz ID (`TestId` non-blank) is received.
- If `TestId` is not a non-blank string, warn that the quiz may have been created and ask the user to check the Quiz List before retrying.
- On request errors or timeouts, show the error and the same warning. Do not retry automatically.

Metadata contract:
- Function import: `triviaQuiz`
- HTTP method: `POST`
- Return type: `QuizType` in the `Quiz` entity set.

| Parameter | Type | Metadata constraints |
|---|---|---|
| `p_Name` | `Edm.String` | Required; maximum length 100 |
| `p_Category` | `Edm.String` | Nullable; maximum length 2 |
| `p_Difficulty` | `Edm.String` | Nullable; maximum length 10; fixed-value value help |
| `p_Count` | `Edm.Int16` | Required; no additional range specified |

Defaults are read with `GetDfltsFor_triviaQuiz` (`GET`, no parameters). The function returns the `ZNEPT_QZ_A_QUIZ_TRIVIA` complex type, containing `p_Category`, `p_Count`, `p_Difficulty`, and `p_Name`.

Response handling:
- In the UI5 success callback, accept a quiz entity directly or inside the `triviaQuiz` property.

Trivia value-help entity sets:

| Parameter | Entity set | Value and display properties |
|---|---|---|
| `p_Category` | `ZZNEPT_QZ_I_TRIVIA_CAT_QUER_VH` | `Category`, `CategoryText` |
| `p_Difficulty` | `ZZNEPT_QZ_I_TRIVIA_DIFFPAR_VH` | `Difficulty`, `DifficultyText` |

## MVP Question Actions

### Question activitySetCorrect action

**Purpose:**
Records that a question has been answered correctly and updates the user's learning progress accordingly.

Availability:

- Available at the Question level.
- Internal action only.
- Not available through the UI.
- Triggered automatically by the application.

Metadata contract:

- Function import: `activitySetCorrect`
- HTTP method: `POST`
- Return type: `cds_znept_qz_ui_quiz_m.DummyFunctionImportResult` (`IsInvalid`: `Edm.Boolean`).

| Parameter | Type | Metadata constraints |
|---|---|---|
| `TestId` | `Edm.String` | Input; maximum length 4 |
| `QuestionId` | `Edm.String` | Input; maximum length 4 |

### Question activitySetIncorrect action

**Purpose:**
Records that a question has been answered incorrectly and updates the user's learning progress accordingly.

Availability:

- Available at the Question level.
- Internal action only.
- Not available through the UI.
- Triggered automatically by the application.

Metadata contract:

- Function import: `activitySetIncorrect`
- HTTP method: `POST`
- Return type: `cds_znept_qz_ui_quiz_m.DummyFunctionImportResult` (`IsInvalid`: `Edm.Boolean`).

| Parameter | Type | Metadata constraints |
|---|---|---|
| `TestId` | `Edm.String` | Input; maximum length 4 |
| `QuestionId` | `Edm.String` | Input; maximum length 4 |