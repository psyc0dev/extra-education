# Import error codes (kitVersion 1)

Every validator error is `{ "code", "path", "message", "doc" }`. **Codes are
stable strings**: the import validator and the builder UI key off them, so new
behavior must reuse an existing code or add a row here first. `doc` is the
anchor of the section to re-read (usually in `SHAPES.md`).

`path` uses JSON-pointer-style segments: envelope-level problems point at `$`,
item problems at `items[3].choices`, and array elements at
`items[0].rw_m2_easy_ids[2]`.

| code | path shape | message | fix hint |
| --- | --- | --- | --- |
| `bad_json` | `$` | Could not parse JSON (line L, column C): <parser detail> | Re-copy the whole object. Remove trailing commas, markdown fences, and text before/after the JSON. |
| `smart_quotes` | `$` (with character offset in message) | Smart quote “ at character N | Replace curly quotes with straight `"` / `'`. Re-type the string or run a plain-text replace. |
| `kit_version_unsupported` | `$.kitVersion` | kitVersion must be 1, found N | Use the schema files in this folder; do not invent a version. |
| `item_count_invalid` | `$.items` | items must contain at least 1 item | Ask the AI for at least one item. An empty list is not an import. |
| `cap_exceeded` | `$.items` or `items[i].*_ids` | at most 500 items per import, found N; or at most 500 IDs per module array / 2,000 distinct referenced question IDs per import, found N | Split the content into batches. Keep each module array at 500 IDs or fewer and reference at most 2,000 distinct question IDs per import; reusing an ID across modules or mocks is fine. |
| `payload_too_large` | `$` | request body exceeds the 1048576-byte request limit; split the kit into smaller imports | The request body (wrapper plus kit) is capped at 1 MiB and rejected with HTTP 413 before parsing. Split the kit into smaller imports; long passages can push a legal 500-item kit over the byte ceiling. |
| `unknown_field` | `items[2].pos` | Field "pos" is not allowed in a vocabulary item | Delete the field or rename it to a documented one (`part_of_speech`). Database fields (`id`, `created_at`, …) are never accepted. |
| `missing_field` | `items[2].correct_index` | correct_index is required for closed questions | Add the missing field. Check the worked example for the item kind. |
| `invalid_type` | `items[2].choices` | choices must be an array of strings | Use a JSON array of 4 strings, not a single string or an object. |
| `empty_value` | `items[2].prompt` | prompt cannot be blank | Fill in the field; whitespace-only values are rejected too. |
| `invalid_enum` | `items[2].difficulty` | difficulty must be easy, medium, or hard (found "expert") | Use a documented value verbatim. Do not translate or capitalize. |
| `unknown_theme` | `items[2].theme` | theme "trigonometry" is not a known theme | Questions: use a theme from the taxonomy table in `SHAPES.md`, or omit `theme` to derive it from the topic. Vocabulary: use `rhetoric-and-tone`, `evidence-and-logic`, `science-and-history`, or `transitions-and-contrast`. |
| `unknown_topic` | `items[2].topic` | topic "photosynthesis" is not a known english topic | Use a topic from the taxonomy table for this subject; topics do not cross subjects. |
| `theme_topic_mismatch` | `items[2].theme` | topic linear-equations belongs to theme algebra, not geometry-and-trigonometry | Drop `theme` or correct it to the topic's theme. |
| `choices_length` | `items[2].choices` | need exactly 4 choices, found 3 — add one more wrong answer | Closed questions take exactly 4 choices; open questions take none (`[]`). |
| `correct_index_range` | `items[2].correct_index` | correct_index 4 is out of range 0-3 | Choices are 0-based: 0 is the first choice. Open questions must use 0. |
| `open_requires_math` | `items[2].subject` | open questions require subject math | Set `subject` to `math`, or change `question_type` to `closed` and supply 4 choices. |
| `correct_answer_invalid` | `items[2].correct_answer` | correct_answer "1/0" is not a valid exact-rational answer | Use an integer, decimal, or fraction (optional leading `-`, at most 5 characters after the sign, non-zero denominator). See `SHAPES.md` open questions. |
| `invalid_image_url` | `items[2].image_url` | image_url must be an uploaded /api/v1/media/ path or https URL | Leave it empty, upload the image and use `/api/v1/media/<hex>`, or use an `https://` URL. `http://` and `..` are rejected. |
| `invalid_question_id` | `items[0].rw_m2_easy_ids[2]` | question ID 0 must be a positive integer that exists | Use an ID returned when the questions were imported. IDs come from the database, not from this payload. |
| `slot_subject_mismatch` | `items[0].math_m2_easy_ids[3]` | question 912 is english, slot needs math | Put english questions in `rw_*` slots and math questions in `math_*` slots. |
| `unknown_question_key` | `items[0].rw_m1_ids[1]` | key "rw9" is not defined in this mock's questions | Add the key to the same mock's `questions` array or use a bank question ID. |
| `duplicate_question_key` | `items[0].questions[1].key` | key "rw1" appears more than once | Give each inline question a unique key inside the mock item. |
| `unreferenced_question` | `items[0].questions[2]` | inline question "rw3" is not used by any slot | Reference the key from at least one module array, or remove the question. |
| `duplicate_in_payload` | `items[5].word` | "lucid" appears more than once in this import | Remove the repeated item; content keys must be unique inside one payload. |
| `duplicate_in_payload` | `items[0].rw_m1_ids[1]` | question 12 appears more than once in `rw_m1_ids` | Remove the repeated ID from that module array. The same ID may still appear in a different module. |
| `duplicate_in_payload` | `items[0].rw_m1_ids[1]` | question key "rw1" appears more than once in `rw_m1_ids` | Remove the repeated key from that module array. The same key may still appear in a different module of the same mock. |

Inline question field errors keep their normal question codes (for example
`missing_field`, `invalid_enum`, `choices_length`) with a path under
`items[i].questions[j]`.
| `duplicate_in_db` | `items[5].word` | "lucid" already exists | Imports are append-only. Edit the existing record in the builder instead of re-importing it. |
| `import_conflict` | `items[3].slug` or `items[3].word` | mock slug already exists; vocabulary word already exists; item conflicts with an existing record | The commit found a conflicting row the dry run could not see (a concurrent write). Nothing was imported. Re-run the dry run to see the current state, then edit or remove the conflicting item. |
