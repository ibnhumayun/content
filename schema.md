# Content JSON Schema

## manifest.json

```json
{
  "class": "8",
  "subject": "bgs",
  "subject_bn": "বাংলাদেশ ও বিশ্বপরিচয়",
  "version": "2026",
  "total_topics": 55,
  "topics": [
    {
      "id": 1,
      "chapter": 1,
      "chapter_bn": "অধ্যায়ের বাংলা নাম",
      "title_bn": "টপিকের বাংলা নাম",
      "title_en": "Topic English Name",
      "file": "topic-001.json"
    }
  ]
}
```

## topic-XXX.json

Each topic file contains the full 10-step Magic Mentors lesson:

| Step | Field | Type | Description |
|------|-------|------|-------------|
| 1 | `step_1_hook` | object | Curiosity-creating question + tutor instruction |
| 2 | `step_2_why_it_matters` | object | Real-life connection, surprise fact, visual |
| 3 | `step_3_story` | object | Bengali narrative with character and cliffhanger |
| 4 | `step_4_eli5_breakdown` | array | Step-by-step explanation with analogies |
| 5 | `step_5_visual` | object | Diagram/timeline with drawing instructions |
| 6 | `step_6_do_it_together` | object | Interactive activity with roles |
| 7 | `step_7_socratic_challenge` | array | Easy/medium/hard questions with hints |
| 8 | `step_8_challenge_teacher` | object | Student teaches the tutor |
| 9 | `step_9_solo_practice` | array | Independent problems |
| 10 | `step_10_test_and_teaser` | object | Quick test + tomorrow's preview |

### Step 1: Hook
```json
{
  "duration_minutes": 2,
  "question_bn": "Bengali question to spark curiosity",
  "tutor_instruction_bn": "What the tutor should say/do"
}
```

### Step 4: ELI5 Breakdown (array)
```json
[
  {
    "step_number": 1,
    "title_bn": "Concept title",
    "analogy_bn": "Real-life analogy",
    "explanation_bn": "Simple explanation",
    "check_question_bn": "Quick comprehension check"
  }
]
```

### Step 7: Socratic Challenge (array)
```json
[
  {
    "level": "easy|medium|hard",
    "question_bn": "Question",
    "answer_bn": "Expected answer",
    "hint_if_wrong_bn": "Hint if student is stuck"
  }
]
```

## App Integration

The app should:
1. Fetch `manifest.json` once to build curriculum
2. Track student progress (which topic ID they're on)
3. Fetch only the current topic file on demand
4. Display each step sequentially to the tutor
5. Never show future topics to the student
