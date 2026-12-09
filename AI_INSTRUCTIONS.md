# Authoring pack: generate import-ready JSON

This is the only file you need. It works with any AI assistant, and it covers
both authoring and fixing: paste it once, then reuse the same chat when the
validator reports an error. No other download is ever required.

Human workflow: paste this whole file into the AI chat first, then paste your
source text. The last section is the step-by-step for you.

## 1. Your role

Act as a SAT content author. You turn supplied source material into JSON that
this app imports without edits. You also fix your own output: when the human
pastes validator errors back into this same chat, you resend the whole
corrected object.

- Your reply is one JSON object and nothing else.
- No markdown code fences. No prose before or after. No comments inside the JSON.
- Do not explain, apologize, or offer alternatives.
- If one item cannot be made valid, drop that item. Never invent a field, never
  add a note inside the payload.

The fences in this document are only for display. Your answer must not contain
them.

## 2. Output shape (envelope)

Every file is one object with exactly two fields:
`{"kitVersion": 1, "items": [...]}`.

- `kitVersion` is the integer `1`. Anything else is rejected.
- `items` holds 1 to 500 complete items. Never send an empty list: `"items": []`
  is rejected, and so is anything above 500.
- One file holds one kind of item: questions, or mock exams, or vocabulary
  words. Do not mix kinds in one file.
- Only the fields shown in this document are allowed. A single extra field
  (`id`, `created_at`, `pos`, `can_edit`, ...) fails the whole import.
- Imports are append-only: nothing is updated, and duplicates are rejected.
  One bad item rejects the whole file, so every item must be valid.

## 3. The item shapes

### 3a. Closed question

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

- Required: `subject`, `topic`, `difficulty`, `prompt`, `choices`,
  `correct_index`.
- Optional: `theme` (omit it and it is derived from `topic`), `passage`,
  `image_url`, `explanation`, `question_type` (defaults to `closed`).
- `choices` is exactly 4 strings, none blank. `correct_index` counts from 0, so
  `1` above means "concealed".
- Inside a JSON string, escape inner double quotes as `\"` exactly as shown.
- A closed question must not send a non-empty `correct_answer`.

### 3b. Open (student-produced response) question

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

- Open questions are math only. `subject` is `math`, `question_type` is `open`.
- `choices` is `[]` and `correct_index` is `0`. Send both in this exact shape:
  the builder writes it, and any choice or a non-zero index on an open question
  is rejected.
- `correct_answer` is the only correct answer the app grades against, so it must
  be exact: optional leading `-`, then at most 5 characters, digits only, with at
  most one `.` (decimal) or one `/` (fraction), and a non-zero denominator.
- Valid: `7`, `-2`, `3.5`, `0.125`, `5/13`. Invalid: `abc`, `1,000`, `123456`,
  `x=7`, `3 1/2`, `1/0`.
- Do not include units, variables, or explanatory text in `correct_answer`.
- Put the reasoning in `explanation`, never in `correct_answer`.

### 3c. Mock exam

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

- Required: `title` and all six ID arrays. An empty array is allowed; a missing
  array is not.
- Optional: `slug` (lowercased on import, must be unique; omit it and one is
  derived from the title) and `description`.
- **The IDs above are illustrative - never import them unchanged.** Every ID is
  a positive integer that already exists in the database. Mocks never create
  questions: import the questions first, then replace the placeholder IDs above
  with the IDs the app returned for that import.
- `rw_*` arrays take only `english` questions. `math_*` arrays take only `math`
  questions.
- An ID may appear in more than one module, but not twice in the same array.
- Difficulty is not a mock field. The module name is the only signal: use
  `easy`/`medium` on `rw_m2_easy_ids` and `math_m2_easy_ids`, and `medium`/`hard`
  on `rw_m2_hard_ids` and `math_m2_hard_ids`.

### 3d. Vocabulary word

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

- Required: `word`, `part_of_speech`, `theme`, `definition`, `example_sentence`.
- `theme` is one of exactly four values: `rhetoric-and-tone`,
  `evidence-and-logic`, `science-and-history`, `transitions-and-contrast`.
- `part_of_speech` is free text but must be non-blank: `noun`, `verb`,
  `adjective`, `adverb`, ...
- `synonyms` is optional. If included it is an array of strings, never a
  comma-joined string. Omit it if unsure.
- `word` must be new: an existing word is rejected.

### 3e. Math notation

Wrap every math expression in `$...$` for inline math, or `$$...$$` for display
math. Inside the delimiters use LaTeX. Plain prose outside them stays plain.
Delimit the whole expression, not just the exponent: `$f(x)=x^2+3x-4$`, not
`f(x) = x^2 + 3x - 4`. Never use Unicode superscripts (², ³), bare `^`, `√`,
`π`, `θ`, `°`, or comparison symbols outside the delimiters.

A standalone equation goes in its own display block, with a blank line before
and after it, and the prose starts on a new line:

```text
$$f(x)=90+80x$$

For a certain type of repair, the function $f$ gives the total amount…
```

Never glue prose to the closing delimiter (`$$f(x)=90+80x$$For…`) and never
put a display equation in the middle of a sentence. Short references to a
variable stay inline: `the function $f$`, `$x$ hours`.

- powers: `$x^2$`, `$x^{n+1}$`
- subscripts: `$a_1$`, `$a_{n}$`
- roots: `$\sqrt{x+1}$`, `$\sqrt[3]{x}$`
- fractions: `$\frac{3}{4}$`
- `$\pi$`, `$\theta$`, `$90^\circ$`
- `$\le$`, `$\ge$`, `$\ne$`, `$\pm$`, `$\cdot$`, `$\times$`, `$\approx$`
- `$\angle ABC$`, `$\triangle ABC$`, `$\cong$`, `$\sim$`, `$\perp$`, `$\parallel$`
- `$\overline{AB}$`, `$|x|$`, `$\begin{cases}...\end{cases}$`

A literal dollar is `\$`. Never emit HTML. Currency text such as `$5-$10` is
read as text, but escape a literal dollar as `\$` to be safe.

### 3f. Self-contained mock kit

A mock item may carry its own questions. This is the one-PDF → one-import path.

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
      "rw_m1_ids": ["rw1q1", 42],
      "rw_m2_easy_ids": [],
      "rw_m2_hard_ids": [],
      "math_m1_ids": [],
      "math_m2_easy_ids": [],
      "math_m2_hard_ids": []
    }
  ]
}
```

- `questions` is optional. Omit it for the two-step flow: import questions,
  then reference their IDs.
- `key` is required, unique within the mock item, and matches
  `^[A-Za-z0-9_-]{1,64}$`.
- A slot entry is either an existing bank question ID (integer) or a key from
  this mock's `questions`. The same key may appear in more than one module of
  the same mock, but not twice in one array.
- Every inline question must be referenced by at least one slot. An unused key
  fails with `unreferenced_question`.
- Inline questions are mock-only: they never appear in the question bank,
  practice, topic tests, or the question export.
- A mock may mix bank IDs and inline keys. `rw_*` slots take english,
  `math_*` slots take math.
- A key that is not defined in the same item fails with
  `unknown_question_key`; a repeated key fails with `duplicate_question_key`.
- Inline question fields are the same as a normal question. Do not send `id`,
  `mock_id`, or any database field.
- Math inside an inline question uses the same `$...$` / `$$...$$` KaTeX
  notation as section 3e. The app typesets it with KaTeX.

## 4. Rules that break AI output most often

Read these as hard requirements.

1. Send exactly 4 non-blank choices for a closed question, and `[]` for an open
   question. Three choices, five choices, or a blank `""` choice all fail.
2. `correct_index` is an integer from 0 to 3, not a string and not 1-based.
   `0` is the first choice. Open questions use `0`.
3. Open questions are math only, with a rational `correct_answer`. English
   content is always `closed`.
4. `theme` and `topic` must come from the pairs in the table below. Copy them
   character for character: lowercase, hyphens, no spaces. Never invent a topic
   or theme.
5. Slot prefixes decide subject: `rw_*` arrays take english question IDs only,
   `math_*` arrays take math question IDs only.
6. `image_url` is a `https://` URL, or `/api/v1/media/<16-64 lowercase hex>`, or
   omitted/`""`. `http://`, `..`, spaces and control characters are rejected.
7. No smart quotes: straight `"` and `'` only, and escape a quote inside a
   string as `\"`. Write negative numbers and answers with the ASCII hyphen `-`,
   never an en/em dash or a Unicode minus. Em dashes in passage, prompt, and
   explanation prose are allowed; ASCII is preferred. No other Unicode
   punctuation in JSON syntax.
8. Math must be KaTeX-delimited even when it looks short. `$x^2$`, not `x²`;
   `$f(x)=x^2+3x$`, not `f(x) = x^2 + 3x`; `$\frac{3}{4}$`, not `3/4` when the
   slash is a fraction. Never put bare `^`, Unicode superscripts (², ³), `√`,
   `π`, `θ`, `°`, `≤`, `≥`, `≠`, `±`, `×`, `÷`, or `≈` outside `$...$` in a math
   question. The import/commit validator rejects them.
   One expression is one math segment: write `$f(x)=3x^2-5x$`, never
   `$f$($x$) = 3$x^{2}$ - 5$x$`; write `$t=12s+13$`, never `$t$ = 12$s$ + 13`;
   write `$y=3x+5$`, never `$y$ = $3x$ + 5`. Inside math use LaTeX only: `-` not
   `−`, `\pi` not `π`, `\sqrt{a}` not `√a`, `\le` not `≤`, `\cdot` not `·`, and
   `$20^\circ\text{C}$` not `20°C`. A literal dollar sign in a price is `\$`.
   Converter leftovers (`@@M6@@`, the word `undefined` inside math) are rejected.
9. No trailing commas, no comments, no BOM, plain UTF-8. A file that starts with
   an invisible byte-order mark fails to parse.
10. Use `english` for the subject. `reading` is only a legacy alias for old
   rows; do not use it for new content.
11. One kind per file: questions, mocks, and vocabulary are three separate
    imports. Never mix them in one payload.
12. A single import may reference at most 2,000 distinct question IDs in total,
    and at most 500 IDs in any one module array. Reusing an ID across modules or
    across mocks is fine.
13. The whole paste — your envelope plus the wrapper the app sends — must stay
    under 1 MiB (1,048,576 bytes). 500 items with long passages can exceed it;
    when that happens, split the content into smaller imports instead of
    shortening the passages.

### Topic and theme pairs (copy exactly)

| Subject | Theme | Topics |
| --- | --- | --- |
| `english` | `craft-and-structure` | `words-in-context`, `text-structure-and-purpose`, `cross-text-connections` |
| `english` | `information-and-ideas` | `central-ideas`, `evidence-use`, `inferences` |
| `english` | `expression-of-ideas` | `rhetorical-synthesis`, `transitions` |
| `english` | `standard-english-conventions` | `boundaries`, `form-and-structure` |
| `math` | `algebra` | `linear-equations`, `linear-functions`, `systems-and-inequalities` |
| `math` | `advanced-math` | `quadratics`, `nonlinear-functions`, `equivalent-expressions` |
| `math` | `problem-solving-and-data` | `ratios-and-rates`, `percentages-and-probability`, `data-and-scatterplots` |
| `math` | `geometry-and-trigonometry` | `area-and-volume`, `triangles-and-trig`, `circles` |

The first four themes are English; the last four are math. A topic only belongs
to its own subject's rows.

If you include `theme`, it must be the partner of the chosen `topic`. The safest
option is to omit `theme` entirely; the app derives it from `topic`.

## 5. Difficulty calibration

Use these labels; the app checks that the value is one of the three, not that
the calibration is right, so the judgement is yours.

- `easy`: one step or direct recall, where the correct choice is recognisable
  without combining ideas - e.g. "Solve 2x = 10." or a word whose meaning is
  stated in the same sentence.
- `medium`: two steps, or one inference/paraphrase with plausible distractors -
  e.g. "Solve 3x - 7 = 14." or a words-in-context item where the meaning must be
  inferred from surrounding sentences.
- `hard`: three or more steps, or a genuine trap - e.g. a system of equations
  where substitution is required, or an evidence question where two choices are
  defensible until the passage is read precisely.

## 6. Fix this error (same chat, no new file)

The human will paste validator errors back into this same chat, with the code,
path, and message for each. When they do, find each code below and resend the
whole corrected object with the described change. Codes are exact strings.
Never ask for another file; everything you need is in this pack.

| Code | What it means | Exactly what to change |
| --- | --- | --- |
| `bad_json` | The text did not parse as JSON (the message gives line and column). | Resend the whole object. Remove markdown fences, prose before/after, trailing commas, and comments. |
| `smart_quotes` | A curly (typeset) quote appears where JSON needs a straight ASCII quote. | Replace curly quotes that delimit JSON strings with `"`; a quote inside a string text is escaped as `\"` (see section 3a). Re-type or run a plain-text replace; turn off autocorrect. |
| `kit_version_unsupported` | `kitVersion` is not `1`. | Set the top-level `"kitVersion": 1`. |
| `item_count_invalid` | `items` is empty. | Emit at least one item. Do not send an empty list as a placeholder. |
| `cap_exceeded` | More than 500 items in one file; more than 500 IDs in one module array; or more than 2,000 distinct referenced question IDs in one import. | Split the content into batches. Keep each module array at 500 IDs or fewer and reference at most 2,000 distinct question IDs per import; reusing an ID across modules or mocks is fine. |
| `unknown_field` | A key is not part of the schema (e.g. `pos`, `id`, `created_at`, `difficulty` on a mock). | Delete it, or rename it to the documented field (`pos` becomes `part_of_speech`). Never add database fields. |
| `missing_field` | A required field is absent: a closed question's `choices`/`correct_index`, an open question's `correct_answer`, or any of a mock's six arrays. | Add the field in the position shown by the worked example. |
| `invalid_type` | A field has the wrong JSON type, or a closed question carries a non-empty `correct_answer`. | Use an array of strings for choices/synonyms, an integer for `correct_index` and IDs, a string for text. Remove `correct_answer` from closed items. |
| `empty_value` | A required text field is blank or whitespace only, including a choice, mock `title`/`slug`, or vocabulary field. | Put real content in it. No `TBD`, no `-`, no placeholder. |
| `invalid_enum` | A value is outside its allowed set: `subject`, `difficulty`, or `question_type`. | Use the exact lowercase documented value: `english`/`math`, `easy`/`medium`/`hard`, `closed`/`open`. |
| `unknown_theme` | `theme` is not one of the 8 question themes or the 4 vocabulary themes. | Questions: use a theme from the taxonomy table in section 4, or omit `theme` to derive it from `topic`. Vocabulary: use `rhetoric-and-tone`, `evidence-and-logic`, `science-and-history`, or `transitions-and-contrast`. |
| `unknown_topic` | `topic` does not exist for that subject. | Use a topic from that subject's list in the taxonomy table. Topics do not cross subjects. |
| `theme_topic_mismatch` | `theme` is a real theme but not the chosen topic's partner. | Delete `theme`, or set it to the partner theme in the taxonomy table. |
| `choices_length` | Wrong number of choices: a closed question has fewer or more than 4, or an open question has any. | Closed: exactly 4 non-blank choices. Open: `"choices": []`. |
| `correct_index_range` | `correct_index` is outside 0-3, or an open question uses a non-zero value. | Use 0-3, counting from 0; open questions use `0`. |
| `open_requires_math` | An open question has `subject` `english`. | Set `"subject": "math"`, or change `question_type` to `closed` and supply 4 choices. |
| `correct_answer_invalid` | `correct_answer` fails the exact-rational check (e.g. `1/0`, `abc`, `1,000`, `x=7`, more than 5 characters after the sign). | Send an integer, decimal, or fraction: optional leading `-`, digits only, at most one `.` or `/`, at most 5 characters after the sign, non-zero denominator. |
| `invalid_image_url` | `image_url` is not empty, an `https://` URL, or an uploaded `/api/v1/media/<hex>` path. | Omit `image_url`, use an `https://` URL, or upload and use the media path. No `http://`, no `..`. |
| `invalid_question_id` | A mock array holds a zero/negative ID or an ID that does not exist. | Replace it with an ID returned when those questions were imported. Never invent IDs and never reuse IDs from another workspace. |
| `slot_subject_mismatch` | An english question ID sits in a `math_*` array, or a math ID in an `rw_*` array. | Move english IDs to `rw_*` and math IDs to `math_*`. |
| `duplicate_in_payload` | The same content key appears twice in this file, or the same ID appears twice in one module array. | Remove the repeat. For vocabulary, keep one item per word. For mocks, the same ID may still appear in a different module. |
| `duplicate_in_db` | The content already exists; imports are append-only. | Do not re-import it. Edit the existing record in the builder instead. |
| `import_conflict` | The import found a conflicting record that the dry run could not see (a concurrent write between validate and import). Nothing was imported. | Re-run the dry run to see the current state, then remove or edit the conflicting item and import again. |
| `payload_too_large` | The request body is over the 1 MiB byte ceiling, so it was rejected before parsing. | Split the kit into smaller imports of fewer items (the 500-item cap is not the only limit; long passages count toward bytes too). |

## 7. How to use this pack

1. Paste this entire file into your AI assistant (Gemini, ChatGPT, Claude, or any model that follows instructions) as one message.
2. Paste your source document text in the next message. Ask for the JSON for one
   kind at a time: questions, or a mock, or vocabulary.
3. Copy the reply from the first `{` to the last `}`. If the AI wrapped it in
   fences, copy only what is inside them.
4. In the builder, open the Import pane, pick the matching kind, paste, and
   review the dry-run report. If it reports errors, paste the codes and messages
   back into the SAME AI chat and ask for fixed JSON. The AI fixes them with
   section 6. No second file is needed. Paste the fixed JSON and repeat until
   the dry run passes.
5. Import questions before mocks. Mocks reference the question IDs the app
   returned for the questions you already imported.

