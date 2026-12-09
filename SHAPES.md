# Authoring kit shapes (kitVersion 1)

This folder is the contract for authoring content **outside** the app with an AI
assistant and importing the result. There is no in-app AI and no outbound call:
you copy your source material into the tool of your choice, paste the
instructions from `AI_INSTRUCTIONS.md`, and paste the JSON it returns into
the builder's import pane.

The machine-readable rules live in:

| Kind | Schema | Envelope `items[]` shape |
| --- | --- | --- |
| Questions | `question.schema.json` | closed or open question |
| Mock exams | `mock.schema.json` | six question-ID module arrays |
| Vocabulary | `vocab.schema.json` | flashcard |

The backend validator enforces exactly these rules. `ERROR_CODES.md` lists every
error the validator can return and how to fix it.

Question text may contain math. Wrap the **whole expression** in `$...$`
(inline) or `$$...$$` (display) and use LaTeX inside; see
`AI_INSTRUCTIONS.md` §3e. A standalone equation goes in its own `$$...$$`
block with a blank line before and after; prose follows on a new line. Never
glue text to a closing delimiter. Never use Unicode superscripts (²), bare
`^`, `√`, `π`, `θ`, `°`, or comparison symbols outside the delimiters — the
importer rejects them in math questions.

## Envelope

Every file is one JSON object with exactly two fields:

```json
{
  "kitVersion": 1,
  "items": []
}
```

- `kitVersion` must be `1`. A different version is rejected with
  `kit_version_unsupported` so a future schema can change without silently
  accepting old shapes.
- `items` holds 1–500 items. An empty list is rejected (`item_count_invalid`);
  501+ is rejected before any validation work (`cap_exceeded`).
- The whole request body — the `{kind, payload}` wrapper plus the kit — must stay
  under **1 MiB** (1,048,576 bytes). A larger body is rejected with
  `payload_too_large` (HTTP 413) before parsing; split the kit into smaller
  imports. Long passages make 500 items exceed the byte ceiling even though the
  item count is legal.
- Imports are **append-only**. Nothing is updated or replaced. Mock slugs and
  vocabulary words are natural keys, so an existing one is rejected; questions
  have no natural key, so repeated question text is not rejected as a duplicate.
  Import is all-or-nothing (one transaction).

### Validator request shape

The dry run is `POST /api/v1/builder/import/validate` (builder roles only). The
request names the kind and wraps the pasted envelope:

```json
{
  "kind": "questions",
  "payload": {
    "kitVersion": 1,
    "items": []
  }
}
```

`kind` is `questions`, `mocks`, or `vocabulary`. A clean payload returns `200`
with `{ "ok": true, "preview": { "counts": { ... }, "referencedIds": [ ... ] }, "errors": [] }`.
A payload with problems returns `400` with `"ok": false` and one
`{ "code", "path", "message", "doc" }` per issue. The endpoint never writes; it
is a dry run.

### Export

`GET /api/v1/builder/export/{questions,mocks,vocabulary}` (builder roles only)
returns the same `{ "kitVersion": 1, "items": [ ... ] }` envelope the import
accepts, plus optional `skipped`/`message` metadata (paste only `kitVersion` and
`items` back into import). Export omits rows whose stored values cannot be
represented in the kit (e.g. free-text topics or non-canonical themes) and
reports the count as `skipped`. If nothing is importable the response is still
`200` with `"items": []` and a `message`; a kitVersion 1 import itself requires
at least one item, so an empty export cannot be imported.

Export does **not** enforce the kit-level import caps, with one per-item
exception: a mock with more than 500 IDs in any single module array is treated as
unrepresentable and dropped (`skipped`). The kit-level caps (>500 items, >2,000
distinct referenced question IDs) are only warned about. When the export exceeds
either cap the `message` says so: keep 500 items or fewer, and at most 2,000
distinct referenced question IDs, by splitting the export into smaller kits
before importing. The 1 MiB request body ceiling also still applies, so a legal
500-item kit with long passages may need splitting further.

### Unknown fields are rejected

The decoder is strict. Every object here has `"additionalProperties": false`, so
one stray key fails the whole import:

```json
{ "word": "lucid", "pos": "adjective", ... }
```

fails with `unknown_field` at `items[0].pos`. Do not add `id`, timestamps,
`created_by`, or other database fields — export emits only the fields below.

## Questions

Source of truth: `backend/internal/store` — `normalizeQuestionSubject`,
`normalizeQuestionType`, `normalizeChoices`, `normalizeCorrectAnswer`,
`NormalizeStudentResponse`, `normalizeImageURL`, and the taxonomy maps in
`taxonomy.go`.

| Field | Required | Rule |
| --- | --- | --- |
| `subject` | yes | `english` \| `math` (`reading` is a legacy alias for english) |
| `theme` | no | one of the 8 canonical themes, or `""` to derive from `subject`+`topic`; when omitted it is derived too; a non-empty value must match the topic's theme. Export may emit `""` for legacy rows (meaning derive). |
| `topic` | yes | canonical topic for the subject (see table below) |
| `difficulty` | yes | `easy` \| `medium` \| `hard` |
| `passage` | no | optional stimulus text |
| `image_url` | no | `""`, `https://…`, or `/api/v1/media/<16–64 lowercase hex>`; `http://` and `..` are rejected |
| `prompt` | yes | non-blank question text |
| `choices` | closed: yes | exactly 4 non-blank strings |
| `correct_index` | closed: yes | integer 0–3 |
| `explanation` | no | shown after answering |
| `question_type` | no | `closed` (default) \| `open` |
| `correct_answer` | open: yes | exact-rational answer, math only |

### Closed question (worked example)

```json
{
  "kitVersion": 1,
  "items": [
    {
      "subject": "english",
      "theme": "craft-and-structure",
      "topic": "words-in-context",
      "difficulty": "medium",
      "passage": "Early recordings suffered from surface hiss that obscured subtle vocal phrasing.",
      "prompt": "As used in the text, what does the word \"obscured\" most nearly mean?",
      "choices": ["amplified", "concealed", "imitated", "preserved"],
      "correct_index": 1,
      "explanation": "The hiss hid the phrasing, so \"concealed\" fits."
    }
  ]
}
```

### Open question (worked example)

Open questions are math-only and store an inert `correct_index: 0` with no
choices (that is what the builder writes; the database keeps the same
sentinel). `correct_answer` must be accepted by the same exact-rational parser
used for grading:

- optional leading `-`;
- at most 5 characters after the sign;
- digits only, with at most one `.` (decimal) or one `/` (fraction);
- denominator non-zero.

```json
{
  "kitVersion": 1,
  "items": [
    {
      "subject": "math",
      "topic": "linear-equations",
      "difficulty": "easy",
      "prompt": "Solve 3x - 7 = 14.",
      "question_type": "open",
      "correct_answer": "7",
      "choices": [],
      "correct_index": 0,
      "explanation": "3x = 21, so x = 7."
    }
  ]
}
```

`5/13`, `3.5`, `-2`, and `0.125` are valid answers. `abc`, `1,000`, and
`123456` are not. `1/0` has the right shape but a zero denominator: a JSON
Schema `pattern` cannot express "denominator non-zero", so the validator must
defer to `NormalizeStudentResponse` (which parses the value exactly) and report
`correct_answer_invalid`.

### Taxonomy

| Theme | Topics |
| --- | --- |
| craft-and-structure | words-in-context, text-structure-and-purpose, cross-text-connections |
| information-and-ideas | central-ideas, evidence-use, inferences |
| expression-of-ideas | rhetorical-synthesis, transitions |
| standard-english-conventions | boundaries, form-and-structure |
| algebra | linear-equations, linear-functions, systems-and-inequalities |
| advanced-math | quadratics, nonlinear-functions, equivalent-expressions |
| problem-solving-and-data | ratios-and-rates, percentages-and-probability, data-and-scatterplots |
| geometry-and-trigonometry | area-and-volume, triangles-and-trig, circles |

## Mock exams

Source of truth: the six `*_ids_json` columns in `schema.sql` and
`validateMockQuestionIDs` in `builder_validate.go`.

| Field | Required | Rule |
| --- | --- | --- |
| `slug` | no | lowercased on import, unique; omit to derive from the title |
| `title` | yes | non-blank |
| `description` | no | optional |
| `rw_m1_ids` | yes | english question IDs (may be empty) |
| `rw_m2_easy_ids` | yes | english question IDs (may be empty) |
| `rw_m2_hard_ids` | yes | english question IDs (may be empty) |
| `math_m1_ids` | yes | math question IDs (may be empty) |
| `math_m2_easy_ids` | yes | math question IDs (may be empty) |
| `math_m2_hard_ids` | yes | math question IDs (may be empty) |

Slot rules, enforced against the database at import time:

- every `rw_*` ID must reference an existing **english** question;
- every `math_*` ID must reference an existing **math** question;
- IDs must be positive integers, unique inside each array;
- the same ID may appear in more than one module (the starter mock does this for
  medium questions that belong on both Module 2 routes).
- one import may reference at most 2,000 distinct question IDs in total, and at
  most 500 IDs in any single module array. Reusing an ID across modules or
  across mocks is fine.

Difficulty is not a field on a mock. The `_easy` / `_hard` module names are the
only encoding: put `easy`/`medium` questions on the easy route and
`medium`/`hard` questions on the hard route. This is guidance, not a validation
rule — the validator checks subject, existence, and positivity only.

```json
{
  "kitVersion": 1,
  "items": [
    {
      "slug": "dsat-starter-adaptive-mock",
      "title": "DSAT Starter Adaptive Mock",
      "description": "Starter 4-module adaptive Digital SAT practice exam.",
      "rw_m1_ids": [1, 2, 3],
      "rw_m2_easy_ids": [4, 5],
      "rw_m2_hard_ids": [5, 6],
      "math_m1_ids": [15, 16, 17],
      "math_m2_easy_ids": [18, 19],
      "math_m2_hard_ids": [19, 20]
    }
  ]
}
```

A slot entry is either an existing bank question ID or a key from the mock's
own `questions` array. The two-step flow (import questions, then reference
their IDs) still works. A self-contained mock adds `questions` and uses keys:

```json
{
  "kitVersion": 1,
  "items": [
    {
      "title": "DSAT Practice 4",
      "questions": [
        {
          "key": "rw1q1",
          "subject": "english",
          "topic": "words-in-context",
          "difficulty": "medium",
          "prompt": "Which choice best states the main idea?",
          "choices": ["a", "b", "c", "d"],
          "correct_index": 0
        }
      ],
      "rw_m1_ids": ["rw1q1", 1],
      "rw_m2_easy_ids": [],
      "rw_m2_hard_ids": [],
      "math_m1_ids": [],
      "math_m2_easy_ids": [],
      "math_m2_hard_ids": []
    }
  ]
}
```

Inline questions are mock-only; they never appear in the bank, practice, topic
tests, or the question export. Every inline key must be referenced by a slot.
An undefined key fails with `unknown_question_key`; a repeated key fails with
`duplicate_question_key`; an unused key fails with `unreferenced_question`.
Inline question text uses the same `$...$` / `$$...$$` KaTeX notation as the
question shapes above. One expression stays one math segment: `$L(4)=19$`, not
`$L$(4) = 19`; `$f(x)=3x^2-5x$`, not `$f$($x$) = 3$x^{2}$ - 5$x$`. Inside math
use LaTeX only (`\pi`, `\sqrt{a}`, `\le`, `\cdot`, `^\circ\text{C}`), and write
a literal dollar sign in a price as `\$`.

## Vocabulary

Source of truth: `CreateBuilderVocabulary` in `builder_vocab.go` for the field
rules, and `src/lib/utils/dashboard/themes.ts` (`VOCAB_THEMES`, ~lines 67–75)
for the four themes (`rhetoric-and-tone`, `evidence-and-logic`,
`science-and-history`, `transitions-and-contrast`). The import validator owns
this vocabulary enum (`canonicalVocabThemes` in `taxonomy.go`);
`CreateBuilderVocabulary` only checks that the theme is non-empty.

| Field | Required | Rule |
| --- | --- | --- |
| `word` | yes | non-blank, unique across vocabulary words |
| `part_of_speech` | yes | non-blank, free-form (`noun`, `verb`, `adjective`, …) |
| `theme` | yes | one of the four themes above |
| `definition` | yes | non-blank |
| `example_sentence` | yes | non-blank |
| `synonyms` | no | array of strings; blank entries are accepted and dropped on import (`normalizeSynonyms`) |

```json
{
  "kitVersion": 1,
  "items": [
    {
      "word": "lucid",
      "part_of_speech": "adjective",
      "theme": "rhetoric-and-tone",
      "definition": "Expressed clearly and easy to understand.",
      "example_sentence": "Her lucid explanation made the proof feel obvious.",
      "synonyms": ["clear", "coherent", "intelligible"]
    }
  ]
}
```

## Pasting AI output (hostile paste)

The AI returns text, not a file. Several copy/paste hazards produce JSON that
looks fine but is not:

- **Smart quotes** — `“ ” ‘ ’` instead of `" '`. Smart quotes are always
  rejected: the validator reports `smart_quotes` with the character position. No
  quote is normalized, so replace curly quotes anywhere in the payload,
  including inside prose.
- **Unicode dashes** — `–` or `—` where a `-` belongs (usually a negative
  number). Use the ASCII hyphen.
- **Markdown fences** — strip ` ```json ` / ` ``` ` wrapper lines. The import
  expects a bare JSON object.
- **Trailing commas** — JSON does not allow `[1, 2, 3,]`; the validator reports
  `bad_json` with a line/column.
- **BOM / invisible characters** — a leading byte-order mark fails parsing; save
  or copy as plain UTF-8 text.

When the payload is not valid JSON at all, the error is `bad_json` with the
position; once it parses, every rule above reports a field path such as
`items[2].choices`.
