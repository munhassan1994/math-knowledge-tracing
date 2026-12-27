# Math Knowledge Tracing

This project uses real math tutoring data to find which skills are hardest to learn and master, using learning curves and survival analysis, and builds a model that predicts whether a student will answer their next question correctly.

## The problem

Knowing which math skills are hardest to learn and master helps teachers and tutors focus on students' areas of weakness and create individual plans to help them improve. It also helps tutoring systems predict when a student is likely to struggle, so they can step in early.

## Data

- **Source:** ASSISTments 2009–2010 Skill Builder dataset (corrected version), from an online math tutoring system used by middle-school students
- **Size:** 346,860 answers from 4,217 students
- **One row:** one student's answer to one question
- **Citation:** https://sites.google.com/site/assistmentsdata/home/2009-2010-assistment-data/skill-builder-data-2009-2010
- **How to get it:** the data isn't included in this repository because of its size. Download the corrected CSV from the page above and place it in a `data` folder.

## Research question

**Which math skills are hardest to learn, and how many practice questions does mastery take?**

- **Part 1, hardest to learn:** I measured how much students improve with practice, using the normalised gain over attempts 1–3 for each skill.
- **Part 2, practice needed for mastery:** I measured how many attempts it takes to get 3 correct answers in a row, using survival analysis (Kaplan–Meier).

I also built a logistic regression model to predict whether a student will answer their next question correctly.

## Data cleaning

| Step | Rows remaining |
|---|---|
| Original data | 346,860 |
| Removed help steps | 275,458 |
| Removed repeated attempts | 271,223 |

- Help steps were fully removed from our data and the main question was kept only, because they're only given after a wrong answer, and are guided sub-questions. 
- Unknown and combined skills were kept; a sensitivity check showed they didn't change the results (the overall median stayed at 5 attempts). 
- First attempts were kept only, because repeated attempts may reflect remembering the answer.
- The documentation was unclear about time order, so I tested order_id: the practice count never went down (0 decreases in 232,155 steps), so I sorted by it.
- The full cleaning log is in notebooks/01_exploration.ipynb.

## Approach

- Students stop practising once they master a skill, so later attempts only include struggling students (selection bias). To compare the same students over time, I used attempts 1–3 for students who reached at least attempt 3. Nobody can master before attempt 3, so fast learners are included.
- I used the normalised gain to calculate the progress students achieved to avoid the ceiling effect, which limits improvement margin for high scorers at the start.
- I decided to include skills that have at least 50 students who tried it, because skills with very few students do not give reliable results. 
- I repeated the analysis with attempts 1–5, and reported only the skills that were hardest in both windows.
- Only 44% of the 43,303 student–skill pairs reached mastery. The other 56% are censored, which is why I used survival analysis.
- I only used information known before the student answers. Using anything from during or after the answer is leakage, so I excluded hint_count, attempt_count, ms_first_response and answer_text. I split by student (80/20), so all of a student's answers stay together and the model is tested on students it has never seen.
- I evaluated the model with AUC, against a baseline that used only the student's past success rate.

## Results

### Part 1: hardest skills to learn

- Rank agreement between attempts 1–3 and 1–5: 0.68; only 5 of the 10 hardest skills matched.
   - The 5 skills hardest in both: Circumference, Pythagorean Theorem, Solving for a variable, Square Root, and Probability of Two Distinct Events."
- A possible pattern: Skills that require steps of rules or formulas or procedures are estimated to be harder to learn (a hypothesis worth testing).

### Part 2: practice needed for mastery

- Median attempts to mastery (Kaplan–Meier): 5 (vs 4 when ignoring students who stopped)
- Skills that fewer than half ever master: Rotations (1%), Reflection (6%) and Translations (8%)
- Skills needing the most attempts: Circle Graph (13), Write Linear Equation from Graph (12) and Median, Pattern Finding and Counting Methods (10).
- Part 1 and part 2 identify different skills, because part 1 measures early improvement and part 2 measures time to mastery. For example, Circumference starts high (76%), so it improves little, but is quick to master.

### Prediction model

| Model | AUC |
|---|---|
| Baseline (student's past success rate) | 0.673 |
| Logistic regression (6 features) | 0.738 |

- The most important feature: Student's prior success rate (+0.55)
- The model's hardest skills match part 2: Rotations, Surface Area Cylinder, Algebraic Solving and Reflection, all in part 2's 'fewer than half master' list.

## Limitations

- Students with only 1 or 2 attempts were left out of part 1, and they were mostly correct (about 77%), so success rate may be a bit lower than it actually is.
- Negative normalised gains may partly reflect that questions get harder as attempts increase, not that the students are necessarily getting worse.
- A low mastery rate may partly be because an assignment or a lesson ended, not that the skill was too hard.
- In Kaplan–Meier, medians at high attempt numbers rest on few remaining students, so they're less certain.
- Combined skills only show one skill name, and 9 skill IDs have no names.
- The data comes from a single tutoring platform, US middle schools, 2009–2010, so the results may not apply elsewhere.
- The model shows what predicts a correct answer, not what causes learning.

## Project structure

- `notebooks/01_exploration.ipynb`: exploring and cleaning the data (full cleaning log)
- `notebooks/02_learning_curves.ipynb`: learning curves, selection bias, part 1 (hardest skills to learn)
- `notebooks/03_mastery.ipynb`: survival analysis (Kaplan–Meier), part 2, sensitivity check
- `notebooks/04_prediction_model.ipynb`: features, the model, AUC and weights

## How to run

1. Install Python with pandas, NumPy and scikit-learn (for example, through Anaconda).
2. Download the data (see the Data section) and place it in a `data` folder.
3. Run the notebooks in order, from 01 to 04. Notebook 01 saves the cleaned data that the others use.
