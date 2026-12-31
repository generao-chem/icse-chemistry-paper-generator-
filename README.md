# ICSE Class 10 Chemistry Paper Generator (`icse-chemistry-paper-generator`)

An AI agent skill (`SKILL.md`) that generates **CISCE ICSE Class 10 Chemistry (Science Paper – 2, Code 522)** 80-mark Question Papers and separate Marking Scheme / Solutions Sheets in both `.docx` and `.pdf` formats—complete with programmatic 300-DPI chemistry diagrams, cognitive mix targeting, and cross-paper non-repetition tracking.

## Key Features
* **CISCE 2027 Specimen Structure:**
  * **Page 1 Cover:** Top-right school logo slot, exam title, standard instructions, and supervising examiner note.
  * **Section A (40 Marks, Compulsory):** 15 MCQs (`Q1 [15]`) + 5 structured subparts (`Q2 [25]` covering diagram-based questions, balanced equations, fill in the blanks, Match the Columns, and Organic Chemistry IUPAC naming/structures).
  * **Section B (40 Marks, Attempt any 4):** Questions `Q3`–`Q8` (10 marks each).
* **Strict Syllabus Adherence:** Enforces the 9-unit Class 10 CISCE syllabus (`references/syllabus-522.md`) and prevents out-of-syllabus Class 11/12 drift.
* **Cognitive Mix Targeting:** Targets custom splits across **Application / Understanding / Recall / Analysis** (default: `40% / 20% / 30% / 10%`), keeping tags **hidden** on the Question Paper and **explicit** (with a Target vs. Achieved summary table) on the Solutions Sheet.
* **300-DPI Programmatic Diagrams:** Generates crisp PNG diagrams via `scripts/diagram_generator.py` for industrial processes (Contact, Haber, Ostwald, Hall-Héroult, Electrolysis), lab setups, electron dot-and-cross structures, organic structural formulae, and reaction flowcharts.
* **Zero-Repetition Tracking:** Logs every generated question stem and fingerprint in `references/question-history.json` so subsequent sets (e.g., Set A vs. Set B) never repeat questions.

## Repository Structure
* `SKILL.md` — Core agent instructions and 5-step workflow
* `references/` — `syllabus-522.md`, `exam-pattern.md`, and `question-history.json`
* `scripts/` — `generate_paper.py` and `diagram_generator.py`

## How to Use
1. Click the green **Code** button above and select **Download ZIP** (or clone the repository).
2. Extract the folder and load it into an AI agent environment that supports `SKILL.md` workflows and Python execution.
3. Ask the agent to generate an ICSE Class 10 Chemistry paper. It will ask 4 quick clarifying questions first:
   * Cognitive Mix (%)
   * Chapter / Unit Scope
   * Exam Title, School Name & Optional Logo
   * Output Set Label / Filename
4. Collect all four generated files in `output/`:
   * `<Set>_Question_Paper.docx` and `.pdf`
   * `<Set>_Solutions_Sheet.docx` and `.pdf`

## Who This Is For
* ICSE Chemistry teachers and HODs setting pre-board, mock, and term exams
* EdTech content and assessment teams
* Academic leaders standardizing question paper quality across multiple sets

## License
Released under the MIT License. You are free to use, adapt, and share with attribution.
```[cite: 2]

---

### 4. First Release (`v1.0.0`)
1. On the right sidebar, click **Releases** → **Create a new release**.
2. Click **Choose a tag**, type `v1.0.0`, and select **Create new tag: v1.0.0 on publish**.
3. **Release title:** `v1.0.0 – Initial Public Release`
4. **Release notes:**
   ```text
   Initial public release of icse-chemistry-paper-generator (CISCE Class 10 Chemistry, Code 522).
   - Generates 80-mark Question Papers and separate Solutions Sheets in .docx and .pdf
   - Enforces the 9-unit Class 10 syllabus and CISCE 2027 Specimen structure
   - Includes 300-DPI diagram generation, cognitive mix summary tables, and cross-paper non-repetition tracking
   ```[cite: 2]
5. Click **Publish release**.

<FollowUp label="Want me to double-check your uploaded files list before you publish the release?" query="Yes, I have uploaded the files to GitHub. What should I check in my repository structure before publishing the v1.0.0 release?"/>
