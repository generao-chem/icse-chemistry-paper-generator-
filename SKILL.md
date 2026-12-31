---
name: icse-chemistry-paper-generator
description: Generates CISCE ICSE Class 10 Chemistry (Science Paper – 2, Code 522) 80-mark Question Papers and separate Marking Scheme / Solutions Sheets in both .docx and .pdf formats, with programmatic 300-DPI chemistry diagrams, strict syllabus adherence, cognitive mix targeting, and cross-paper non-repetition tracking.
---

# ICSE Class 10 Chemistry Question Paper Generator (Code 522)

Use this skill whenever the user asks to create, generate, or design an **ICSE Class 10 Chemistry (Science Paper – 2, Code 522)** question paper, mock test, pre-board paper, or sample paper with solutions.

---

## Step 1: Ask the 4 Clarifying Questions First

**Before generating any paper or writing any JSON spec**, ALWAYS ask the user these 4 clarifying questions (skip only those the user has already explicitly answered in their prompt):

1. **Cognitive Mix (%):** What percentage split do you want across the four CISCE cognitive levels — **Application / Understanding / Recall / Analysis**? *(Default if unsure: `40% / 20% / 30% / 10%`)*
2. **Chapter / Unit Scope:** Should the paper cover the **Full 9-Unit Syllabus** (recommended for 80-mark Board/Pre-Board papers) or **specific chapters/units only**? *(List the 9 units from `references/syllabus-522.md` if helpful.)*
3. **Exam Title, School Name & Optional Logo:** What exam title (e.g., `ICSE PRE-BOARD EXAMINATION 2026–27`), school name, and optional school logo image path (`.png`/`.jpg` for the top-right corner of Page 1; leave blank for a clean `"School Logo"` placeholder box) should appear on Page 1?
4. **Output Set Label / Filename:** What set label or filename prefix should be used (e.g., `Set A`, `Set_A`, `PreBoard_1`)?

Wait for the user's answers before proceeding to Step 2.

---

## Step 2: Load References & Check Question History

1. Read `references/syllabus-522.md` to enforce the strict 9-unit Class 10 CISCE scope and avoid all out-of-syllabus Class 11/12 topics.
2. Read `references/exam-pattern.md` to follow the exact CISCE 2027 Specimen structure:
   - **Page 1:** Cover page with top-right logo slot, exam title, `CHEMISTRY (SCIENCE PAPER – 2)`, `Maximum Marks: 80`, `Time allowed: Two hours`, all 6 standard instructions, and `Instruction for the Supervising Examiner` (omit Specimen NOTE page).
   - **Section A (40 Marks, Compulsory):**
     - `Question 1 [15]`: 15 MCQs `(i)`–`(xv)` (1 mark each), including diagram/flowchart, Assertion-Reason, Statement I/II, table/pH, and numerical MCQs.
     - `Question 2 [25]`: 5 subparts `(i)`–`(v)` of `[5]` marks each:
       - `(i)` Diagram-based question (5 sub-questions `(a)`–`(e)`)
       - `(ii)` Write balanced chemical equations (`(a)`–`(e)`)
       - `(iii)` Fill in the blanks choosing from brackets (`(a)`–`(e)`)
       - `(iv)` Match Column A with Column B (`(a)`–`(e)` vs `1.`–`5.`)
       - `(v)` Organic Chemistry: `(a)` 2 IUPAC naming diagrams `[2]` + `(b)` 3 structural diagrams to draw `[3]`
   - **Section B (40 Marks, Attempt any 4):**
     - `Question 3` through `Question 8`, **10 marks each** (`[10]`), with subparts `(i)`–`(iv)` summing to 10.
3. Read `references/question-history.json` to inspect `used_questions` and `papers`.
   - **Zero Repetition Guarantee:** Never reuse any question stem, identical equation prompt, identical numerical problem, or identical organic structure from `used_questions`. Vary compounds, salts, metals, reactions, and numerical values across sets (e.g., Set A vs. Set B).

---

## Step 3: Design the Paper & Solutions JSON Specification

Construct a structured JSON specification for `scripts/generate_paper.py` (inspect `scripts/generate_paper.py` for the exact expected JSON schema before writing the JSON file):

- **Cognitive Mix:** Hit the user's target cognitive percentages across the 80 marks (or total marks) as closely as possible (within ±2–3%).
- **Strict Separation of Cognitive Tags:**
  - **Question Paper:** NEVER include `[Application]`, `[Understanding]`, `[Recall]`, or `[Analysis]` tags anywhere on the Question Paper.
  - **Solutions Sheet:** ALWAYS include the cognitive tag on every question/subpart, AND include the **Cognitive Mix Summary Table** comparing Target % vs. Achieved % and marks.
- **Diagrams:** Use `scripts/diagram_generator.py` (via the JSON spec) for crisp 300-DPI PNG diagrams:
  - Industrial processes (Contact, Haber, Ostwald, Hall-Héroult, Electroplating/Electrolysis)
  - Lab setups (HCl, NH₃ fountain, HNO₃, gas reduction)
  - Electron dot & cross / orbit structures
  - Organic structural formulae (IUPAC naming & solution structures)
  - Reaction conversion flowcharts
- **Solutions Quality:**
  - Provide complete balanced chemical equations with conditions (`Below 200°C`, `Conc. H₂SO₄`, `Pt / 800°C`, `CaO`).
  - Provide **step-by-step mathematical working** for every Mole Concept / Stoichiometry / Vapour Density question (molar mass → moles → mass/volume at S.T.P.).
  - Provide clear observation keywords (precipitate colour, solubility in excess `NaOH`/`NH₄OH`, gas flame/confirmatory test).

---

## Step 4: Generate `.docx` and `.pdf` Outputs

Run `scripts/generate_paper.py` with the JSON specification to produce all four files in `output/`:
- `<Set>_Question_Paper.docx`
- `<Set>_Question_Paper.pdf`
- `<Set>_Solutions_Sheet.docx`
- `<Set>_Solutions_Sheet.pdf`

Verify that all four files exist, are non-empty, and that Page 1, diagrams, subscripts/superscripts, and tables render cleanly without formatting errors.

---

## Step 5: Update `references/question-history.json`

After successful generation, append the new paper entry to `papers` and every generated question/subpart summary + fingerprint/stem to `used_questions` in `references/question-history.json`:
- Record `paper_id`, `set_label`, `exam_title`, `date`, `cognitive_mix_achieved`, and `question_ids`.
- Record each question's `id`, `paper_id`, `section`, `question_no`, `unit`, `cognitive_type`, `topic`, and `stem_summary` so future papers never repeat them.
