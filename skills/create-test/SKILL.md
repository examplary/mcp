---
name: create-test
description: Create a test, quiz, exam or assessment in Examplary, from a topic, teaching materials or an existing file, or add questions to an existing Examplary test. Use when a teacher wants to make, generate, write, import or extend a test in Examplary. Not for practice spaces, grading or results.
---

# Create a test in Examplary

The result should be a draft the teacher can check and share: questions at the right level, correct answer keys, and rubrics that make open answers gradable.

Say "test" to the user. The API calls it an "exam", so the tools are named `exams_*`. Tool names may carry a prefix in your client.

## 1. Settle the brief

You need a topic or source, the student level, and roughly how many questions of which kinds. Take what you can from the conversation. Ask one short question only if the topic or level is missing and you can't infer it. Otherwise choose sensible defaults and state them at the end.

Write the test in the language the students will use, which may differ from the language of the chat.

If the user wants to extend a test, find it with `exams_list` and read it with `exams_get` first. If several tests match, ask which one.

## 2. Choose a route

| Situation | Route |
| --- | --- |
| A topic, or material you can read in the chat | Write the questions yourself and pass them to `exams_create` |
| The user wants Examplary's own generator, or has long source files at a URL or already in Examplary | `sourceMaterials_create` or `sourceMaterials_list`, then `exams_create` with `sourceMaterialIds`, then `exams_startGeneration` |
| An existing test as a file (PDF, QTI, Moodle XML) | `exams_import` |
| Adding to an existing test | `exams_questions_add`, or `exams_questions_generate` with `insert: true` |

- For the generator, set the level, language, `allowedGenerationQuestionTypes` and any instructions (`context`) when creating the test. Get level IDs from `studentLevels_list`; don't make them up.
- Generation and imports run in the background. If the call returns a job ID, poll `jobs_get`; otherwise check the test with `exams_get`. Don't start a second job because the first is slow.
- File imports need an HTTPS URL, except text exports such as Moodle XML, which can be passed as content. Don't put a private file on a public host to get a URL. Ask the user to upload it in Examplary instead.
- When importing, keep the original wording. Report problems you find rather than silently rewriting questions.

## 3. Write the questions

Common question types:

| Type ID | Settings |
| --- | --- |
| `multiple-choice-single-answer` | `options` (strings), `correctAnswer` (string) |
| `multiple-choice-multiple-answers` | `options` (strings), `correctAnswer` (array of strings) |
| `true-false` | `correctAnswer`: `"true"` or `"false"`, as a string |
| `single-line-text` | none needed |
| `multi-line-text` | none needed |
| `essay` | optional `minWords`, `maxWords` |

`correctAnswer` must copy the option text **exactly**, including punctuation, capitals and HTML. Scoring compares the strings, so a small difference marks every student wrong.

For other types (matching, fill in the blanks, sequence and more), look up the settings first. `questionTypes_list` returns a very large response, so fetch only what you need with `execute`:

```js
const types = await examplary.questionTypes.list();
return types.map(t => ({ id: t.id, name: t.name?.en ?? t.name, settings: (t.settings ?? []).map(s => s.id) }));
```

Then use `questionTypes_get` for the type you picked.

`title` is the question itself, and `description` is optional supporting text. Both accept simple HTML. Write maths as `<inline-math>x^2</inline-math>`, not with `$`.

Good questions:

- Test one thing each, and match the level in both content and reading difficulty.
- Have one defensible answer. Wrong options reflect real misconceptions, and are similar in length and style to the right one.
- Don't give away the answer to another question.
- Mix recall with understanding and application, unless the user asked otherwise.
- Stick to the source, if there is one. Don't test facts it doesn't cover.

## 4. Add rubrics to open questions

Every open question needs `scoring`; the AI grader and the teacher both work from it.

```json
{
  "type": "multi-line-text",
  "title": "Explain why plants need light for photosynthesis.",
  "settings": {},
  "scoring": {
    "rubricType": "simple",
    "criteria": [
      { "description": "States that light provides the energy for the process", "points": 1 },
      { "description": "States that this energy is used to make glucose from carbon dioxide and water", "points": 1 }
    ],
    "modelAnswer": "Light provides the energy plants use to turn carbon dioxide and water into glucose and oxygen."
  }
}
```

- `simple`: a checklist whose points add up. A good default.
- `analytical`: criteria with levels, for essays judged on several aspects.
- `holistic`: one overall level is picked for the whole answer.
- `exact-values`: for short answers with a fixed set of accepted values. It compares strings without AI, so each `description` holds only the accepted value itself.

Describe what a grader can see in the answer, not "shows good understanding".

## 5. Check the result

Read the test back with `exams_get`. Check that:

- every question arrived, in the intended order;
- each `correctAnswer` matches an option and is actually right (work it out again rather than trusting the draft);
- open questions have a rubric with sensible points;
- generated questions fit the level and the source.

Fix mistakes in questions you just made with `exams_questions_update`. For a second opinion, `exams_questions_getQuality` scores a question; it returns `pending` at first, so poll every 5 to 10 seconds.

## 6. Hand over

Give the test's name, its `editUrl`, the number of questions by type, the total points, and any defaults you chose or doubts you have. Ask the teacher to check the questions before sharing. Take links from the response; never construct them.

## Ask first

Creating a draft the user asked for needs no extra confirmation. Get a clear yes before you:

- share the test, publish it, or give anyone access;
- delete or replace questions the user already had;
- change a test that students have started. Changing a question's `scoring` makes Examplary re-grade the answers that were graded automatically.
