# 4-Stage Multimodal Learning Workflow

A repeatable workflow for mastering an unfamiliar subject from scratch using NotebookLM's full suite of visual, audio, and active-recall outputs—either manually inside NotebookLM Studio or automated via [Gemini Notebook Learning Studio](https://github.com/lb1121/gemini-notebook-learning-studio).

---

## When to Use

- Onboarding into a new technical domain, industry, or regulatory standard
- Preparing for professional certifications or university exams
- Turning practical life/health guidelines into daily action sheets and self-tests

---

## Step 1: Isolate 5–15 Primary Sources

1. Create a dedicated notebook per topic (avoid mixing unrelated notes).
2. Prefer **primary guidelines, position stands, official specifications, and benchmark tables** over secondary blog summaries.
3. Name each source clearly (`01_clinical_guideline_2024.md`, `02_food_composition_table.csv`) so inline citations remain readable.

## Step 2: Build Big-Picture Intuition First (Visual + Audio)

Before reading 30 pages of dense prose, generate three complementary entry points:

### Panoramic Mental-Model Infographic
**Use case:** Map how core mechanisms and common beginner traps connect on one canvas.
**Prompt:**
> Based strictly on the uploaded sources, design a clear one-page panoramic visual map covering: (1) core underlying mechanisms with exact quantitative thresholds, (2) the top 3 misconceptions beginners fall for and why they fail, and (3) a simple daily decision rule. Cite source metrics accurately and keep labels concise.

### Beginner-Friendly Dual-Host Audio Overview
**Use case:** Absorb the narrative arc during a commute before diving into tables and formulas.
**Prompt:**
> Guide the two hosts to teach a curious newcomer from first principles. Open with a relatable everyday misconception from the sources, explain the core mechanism using one concrete analogy, walk through 2–3 real numbers that change how someone acts, and close with a 3-step action checklist.

## Step 3: Deep Reading & Structured Comparison

Generate a **Data Table** comparing key options/items across shared quantitative columns, paired with a structured **Field Manual Report** organized from foundational principles to practical edge cases.

## Step 4: Lock Into Memory with Situational Active Recall

### Real-World Scenario Quiz
**Use case:** Test whether you can apply the material in realistic situations rather than memorizing definitions.
**Prompt:**
> Create 10 multiple-choice questions framed around realistic everyday or workplace decision scenarios grounded strictly in the uploaded sources. Make distractors reflect common real-world misconceptions, and include a concise rationale explaining why the correct choice wins quantitatively.
