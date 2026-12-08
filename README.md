# CPTE Oral Assessment Simulation Portal

A lightweight, browser-based simulation tool designed to help candidates prepare for the **Canadian Physiotherapy Examination (CPTE) Oral Assessment**. 

Built as a zero-backend, single-page web application, it replicates a split-screen clinical station interface—pairing a structured **Client Profile & Clinical Scenario** on the left with **Sequential Case Questions, Live Speech-to-Text Transcription, and Station Timers** on the right.

---

## Key Features

- **Realistic Split-Screen Exam Interface**
  - **Left Pane:** Structured Client Profile, Practice Setting, Subjective Information, Objective Physiotherapy Assessment, and Clinical Scenario.
  - **Right Pane:** Sequential Case Questions with individual audio recording controls, editable answer boxes, and a master 15-minute station countdown timer with audio cues at 2:00 and 0:00.
- **Real-Time Speech-to-Text Transcription**
  - Uses the browser's Web Speech API (`en-CA`) to transcribe spoken responses live into each question's answer box, with automatic recovery for continuous long-form speaking and a live words-per-minute (WPM) pace indicator.
  - Fully editable text boxes so candidates can refine clinical terminology (e.g., *supraspinatus*, *Hawkins-Kennedy*) after recording.
- **Exam Mode vs. Practice Mode**
  - **Exam Mode:** Enforces a strict 15:00 station timer per case and automatically advances through multi-case sets at `0:00`.
  - **Practice Mode:** Lets candidates switch between cases freely without auto-advancing.
- **Study & Clinical Reasoning Tools**
  - **Text Highlighter:** Select key subjective/objective clues directly on the client chart in yellow (click any highlight to remove it).
  - **Clinical Scratchpad:** Collapsible notes drawer per case for organizing differential diagnoses and frameworks.
- **JSON Case Import & AI Grading Export**
  - Comes pre-loaded with a built-in sample case (*Zara – Chronic Right Shoulder Pain*).
  - Supports importing custom single-case or multi-case `.json` sets, or pasting AI-generated JSON directly into the setup screen (includes a built-in prompt generator for ChatGPT and Gemini).
  - Exports completed transcripts bundled with a structured CPTE grading prompt for rapid AI evaluation (expected topics, covered vs. missed points, score, and concise model answers).

---

## Getting Started

### Option 1: Use Online via GitHub Pages
1. Open the live GitHub Pages URL in **Google Chrome** or **Microsoft Edge** (recommended for best Web Speech API support).
2. Click **Test microphone** on the setup screen and allow browser microphone permissions.
3. Click **Start with Built-in Sample Case** (or import/paste your own JSON cases) and begin your session.

### Option 2: Run Locally
1. Download or clone this repository.
2. Open `index.html` directly in Google Chrome or Microsoft Edge. No build step, Node.js installation, or backend server is required.

---

## Custom Case JSON Format

To import your own practice cases via `.json` file or the **Paste Cases JSON** box, use the following structure:

```json
{
  "examTitle": "CPTE Practice Set 1",
  "cases": [
    {
      "caseId": "CASE-001",
      "clientProfile": {
        "clientName": "Zara",
        "age": "52",
        "gender": "Female",
        "occupation": "Accountant, team manager"
      },
      "practiceSetting": "Private practice clinic",
      "subjectiveInformation": {
        "reasonForReferral": ["Chronic right shoulder pain."],
        "historyOfPresentCondition": [
          "Gradual onset of right shoulder pain over 6 months, worsening in the past 8 weeks.",
          "Difficulty with overhead activities and dressing.",
          "Pain: NPRS 3/10 at best, 6/10 at worst, dull ache and occasional sharp pain with movement."
        ],
        "pastMedicalHistory": ["Unremarkable."],
        "socialEnvironmentalHistory": [
          "Prolonged desk work, often exceeding 10-hour workdays.",
          "Single mother to three kids aged 16, 14, and 9."
        ],
        "managementHistory": ["First time attending physiotherapy."],
        "clientGoalsExpectations": [
          "Reduce pain, especially when doing work-related tasks and daily activities at home."
        ]
      },
      "objectiveInformation": {
        "physiotherapyAssessment": [
          "Observation: Mild swelling over the right shoulder, no redness.",
          "ROM: Limited active and passive abduction and external rotation due to pain.",
          "(+) Neer Test.",
          "(+) Hawkins-Kennedy Test."
        ]
      },
      "clinicalScenario": "Narrative clinical encounter description ending with a direct quote.",
      "questions": [
        {
          "questionNumber": 1,
          "prompt": "Main question prompt:",
          "bulletPoints": [
            "Sub-requirement 1.",
            "Sub-requirement 2."
          ]
        }
      ]
    }
  ]
}
