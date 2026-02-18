# Magic Mentors Content Repository

Educational content for the Magic Mentors tutoring app — structured as topic-based JSON files following the **10-Step KFC Model** (Knowledge, Fun, Challenge).

## Structure

```
content/
├── class-8/
│   └── bgs/
│       ├── manifest.json      ← Topic index (titles, order, IDs)
│       ├── topic-001.json     ← Full 10-step lesson for topic 1
│       ├── topic-002.json
│       └── ...
├── ssc/                       ← Classes 9-10
│   └── bgs/
│       ├── manifest.json
│       └── topic-XXX.json
└── schema.md                  ← JSON schema documentation
```

## How It Works

1. **App reads `manifest.json`** to get the ordered topic list for a subject
2. **App fetches only today's topic file** — students see one topic per day
3. **Tutor follows the 10-step script** displayed on-screen

## Subjects Available

| Class | Subject | Status |
|-------|---------|--------|
| Class 8 | BGS (বাংলাদেশ ও বিশ্বপরিচয়) | 🟢 In Progress |
| SSC (9-10) | BGS | ⬜ Planned |

## The 10-Step Magic Mentors Lesson

Every topic follows this exact sequence:

1. **The Hook** (2 min) — A real-life puzzle to create curiosity
2. **Why It Matters** (2 min) — Relevance to student's life
3. **The Story** (3 min) — Bengali narrative with relatable character
4. **ELI5 Breakdown** — Concept explained with analogies
5. **Visual** (3 min) — Diagram/timeline the student draws
6. **Do It Together** (5 min) — Interactive activity
7. **Socratic Challenge** — Progressive questioning (easy → hard)
8. **Challenge the Teacher** (3 min) — Student teaches the tutor
9. **Solo Practice** — Independent problems
10. **Test + Teaser** (3 min) — Quick check + preview of tomorrow
