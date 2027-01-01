# Demo Data

## Scope

This document defines the format and validation rules for the local demo fixture
[demoData.json](../webapp/testdata/demoData.json). It does not define the live OData contract.

Demo Mode behavior and progress calculations are defined in [PRD.md](./PRD.md).
Fixture loading errors and retry behavior are defined in [UI_SPEC.md](./UI_SPEC.md).

## Composition

Fixture content is flexible. Do not require specific numbers of quizzes,
questions, parts, players, or published quizzes. Any collection may be empty.

Usage may exist for other players and for unpublished quizzes. A user does not
need a pre-existing usage record to play.

## Fixture Structure

All fields below are required. Additional fields are allowed.

| Field | Type |
|---|---|
| `currentUser` | Non-blank string |
| `quizzes` | Array of Quiz records |
| `parts` | Array of Part records |
| `questions` | Array of Question records |
| `usage` | Array of Usage records |

### Required Record Fields

- **Quiz:** `TestId`, `Description`, `Upload_By_Name`, `UploadBy`,
  `UploadOn`, `UploadAt`, `Published`, `Part_Count`, `Question_Count`.
- **Part:** `TestId`, `PartId`, `Sort`, `Description`.
- **Question:** `TestId`, `QuestionId`, `Question`, `Explanation`,
  `SortQuestion`, `SortPart`, `PartId`, `PartDescription`, `to_Variant.results`.
- **Variant:** `VariantId`, `Variant`, `Correct`.
- **Usage:** `SyncId`, `SyncBy`, `TestId`, `UploadOn`, `UploadAt`, `Total`,
  `Percentage`, `Correct`, `Improved`, `Incorrect`, `Unanswered`, `LastOn`,
  `questionProgress`.

### Field Formats

- `TestId`, `PartId`, `QuestionId`, `VariantId`, and `SyncId` are digit
  strings. Preserve leading zeroes. `TestId` and `QuestionId` are at most
  four digits.
- `SyncBy` is a non-blank string. `UploadBy` and `Upload_By_Name` may be
  strings or null. Other text fields are strings.
- `UploadOn` is a parseable `YYYY-MM-DD` string.
- `UploadAt` is an object containing `__edmType: "Edm.Time"` and integer
  `ms` from 0 to 86399999.
- `LastOn` is a date string accepted by JavaScript `Date.parse`. For newly
  prepared data, use ISO 8601 with a timezone.
- Counts are integers. `Percentage` is a finite number.
- Quiz `Published` and variant `Correct` are either `"X"` or `""`.

## Integrity Rules

- Quiz `TestId`, Part `(TestId, PartId)`, Question `(TestId, QuestionId)`,
  Variant `(TestId, QuestionId, VariantId)`, and Usage `SyncId` are unique.
  A nested variant gets `TestId` and `QuestionId` from its parent question.
- A user has at most one Usage record for a quiz upload identity
  `(TestId, UploadOn, UploadAt)`.
- Parts and questions reference an existing quiz. Usage matches an existing
  quiz by its complete upload identity.
- Quiz `Part_Count` and `Question_Count` match its records.
- `PartId = "0"` is reserved for questions without a part and must not be used
  as a Part record's ID. For a quiz without parts, each question uses
  `PartId = "0"`. For a quiz with parts, each question references one of its
  parts.
- Each question has at least one variant. If it has multiple variants, at
  least one must have `Correct = "X"`. A single text-answer variant may use
  either value for `Correct`.

## Usage Progress

Each `questionProgress` array contains one integer from 0 to 5 per quiz
question. Its values correspond to that quiz's questions in their order in the
fixture's `questions` array.

This ordering maps fixture progress to questions only. It does not determine
gameplay order. When migrating a fixture that used the previous `SortQuestion`
ordering, reorder its progress arrays to match the fixture's question order.

`Total` must equal the quiz question count. `Correct`, `Improved`, `Incorrect`,
`Unanswered`, and `Percentage` must match the progress values according to the
rules in [PRD.md](./PRD.md).
