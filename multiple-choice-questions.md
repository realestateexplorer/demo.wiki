To create high-quality multiple-choice questions (MCQs) that are fair, rigorous, and (as discussed previously) resistant to simple AI guessing, you can use several established educational and psychometric frameworks.

Here are the top frameworks used by educators and professional psychometricians:

---

### 1. Bloom’s Taxonomy (The Cognitive Depth Framework)
This is the most famous framework. It ensures that your questions move beyond simple memorization and target higher-order thinking.

*   **Remembering:** Recalling facts (e.g., "What is the capital of France?").
*   **Understanding:** Explaining ideas (e.g., "Which of these best summarizes the author’s intent?").
*   **Applying:** Using info in new situations (e.g., "Given these 3 variables, what is the expected outcome?").
*   **Analyzing:** Drawing connections (e.g., "Which of these pieces of evidence contradicts the main thesis?").
*   **Evaluating:** Justifying a stand (e.g., "Based on the criteria provided, which of these is the most ethical choice?").

**Why use it?** It prevents you from writing a test that is 100% "Remembering" questions, which are the easiest for AI to solve.

---

### 2. Haladyna’s 31 Guidelines (The "Gold Standard" for Construction)
Developed by Thomas Haladyna, this is a checklist for the **structure** of the question to ensure validity and eliminate "test-wiseness" (where students guess correctly based on cues).

**Key rules from this framework:**
*   **Minimize Reading:** Keep the stem (the question) concise.
*   **Avoid "All of the Above" or "None of the Above":** These make it too easy to eliminate options.
*   **Keep Distractors Homogeneous:** All options should be similar in length and grammatical structure.
*   **Avoid Clues:** Never use "always" or "never" (AI and smart students look for these).
*   **Negative Stems:** Avoid "Which of the following is NOT..." unless absolutely necessary.

---

### 3. Webb’s Depth of Knowledge (DoK)
While Bloom’s focuses on the type of thinking, Webb’s focuses on the **complexity of the task**.

*   **Level 1 (Recall):** Basic identification.
*   **Level 2 (Skill/Concept):** Using context to solve a problem (multi-step).
*   **Level 3 (Strategic Thinking):** Reasoning, planning, and using evidence.
*   **Level 4 (Extended Thinking):** Complex reasoning over time (usually for projects, but can be adapted for very complex "Scenario-Based" MCQs).

---

### 4. SOLO Taxonomy (Structure of Observed Learning Outcomes)
This framework evaluates how a student’s understanding grows from "knowing one thing" to "relating everything."

*   **Pre-structural:** The student has no idea.
*   **Uni-structural:** One relevant aspect is known (Simple MCQ).
*   **Multi-structural:** Several relevant aspects are known, but independent (List-based MCQ).
*   **Relational:** Aspects are integrated into a whole (MCQ requires finding the connection between A and B).
*   **Extended Abstract:** Creating a new higher-level understanding (The most AI-resistant).

---

### 5. Case-Based or Scenario-Based Assessment (CBA)
This is a structural framework often used in medical and legal exams. Instead of asking a direct question, you provide a "vignette" (a short story or data set).

*   **The Framework:**
    1.  **The Stem:** A unique story/scenario.
    2.  **The Lead-in:** The specific question about the story.
    3.  **The Distractors:** Plausible outcomes based *only* on the story provided.
*   **Benefit:** Since the scenario is custom-written by you, an AI cannot find the answer in its training data.

---

### 6. Item Response Theory (IRT) (The Mathematical Framework)
This is used by professional testing bodies (like the SAT or GRE). It isn't a writing style, but a way to measure question quality.

*   **Difficulty Parameter:** How hard is the item?
*   **Discrimination Parameter:** Does the question distinguish between high-performers and low-performers?
*   **Guessing Parameter:** What is the probability of a student getting it right by pure luck?

---

### 7. The "Triple Jump" Assessment Framework
Usually used in problem-based learning, this can be adapted for digital MCQs:
1.  **Information Seeking:** The student is given a problem and must choose what data they need next.
2.  **Hypothesis Generation:** Based on the data, they choose the most likely cause.
3.  **Self-Directed Learning:** They choose how to solve the cause.

---

### Recommendation: Which one to use?
*   To **design the "hardness" level**, use **Bloom’s Taxonomy**.
*   To **ensure the question isn't "broken" or easy to guess**, use **Haladyna’s Guidelines**.
*   To **beat AI bots**, use **Case-Based Assessment** combined with **Webb’s DoK Level 3**.
***
If you are looking for ready-to-use open-source codebases that implement psychometric frameworks (IRT), question banking (Bloom’s), or automated generation, here are the most respected projects:

### 1. For Psychometrics & Validation (IRT Framework)
If you need to analyze whether your questions are "good" (Difficulty vs. Discrimination), these libraries are the industry standard.

*   **mirt (R Language):** This is the "gold standard" for Item Response Theory. It allows you to fit IRT models to your MCQ data to see which questions are too easy or aren't distinguishing between high and low performers.
    *   [GitHub: philchalmers/mirt](https://github.com/philchalmers/mirt)
*   **Catsim (Python):** A library specifically for **Computerized Adaptive Testing**. It uses IRT logic to select the next question for a student based on their previous answers.
    *   [GitHub: nancy-huynh/catsim](https://github.com/nancy-huynh/catsim)
*   **Girt (Python):** A library for Generalized Item Response Theory. It's great if you want to implement the math from Method #3 in the previous response.
    *   [GitHub: x-f-p/girt](https://github.com/x-f-p/girt)

### 2. For Automated Question Generation (Bloom’s Taxonomy)
These tools use Natural Language Processing (NLP) to turn text into MCQs, often attempting to map them to cognitive levels.

*   **Questgen.ai:** An open-source NLP-based question generator. It uses T5 and BERT models to generate MCQs, True/False, and "Fill in the Blanks" from a body of text. You can configure it to aim for different Bloom’s levels.
    *   [GitHub: questgen/Questgen.ai](https://github.com/questgen/Questgen.ai)
*   **Open-EDX (Problem XML):** The engine behind edX.org. It has a very strict and robust XML schema for creating "Problem" types that include sophisticated hints, feedback, and randomized variables to prevent cheating.
    *   [GitHub: openedx/edx-platform](https://github.com/openedx/edx-platform)

### 3. For Content Standards (QTI Framework)
The **QTI (Question and Test Interoperability)** standard is the "Open Code" format for MCQs. If you follow this, your questions can be imported into any major LMS (Canvas, Moodle, Blackboard).

*   **PyQTI:** A Python library for creating and parsing QTI-compliant assessment packages.
    *   [GitHub: rshk/pyqti](https://github.com/rshk/pyqti)
*   **TAO Testing:** The largest open-source platform for professional-grade computer-based testing. It fully implements the QTI standard and supports complex item types.
    *   [GitHub: oat-sa/package-tao](https://github.com/oat-sa/package-tao)

### 4. For Learning Management & Metadata (Bloom’s Tagging)
If you want a full system to manage a question bank where questions are tagged by Bloom’s Level or Webb’s DoK.

*   **Moodle:** The world's most popular open-source LMS. Its **Question Bank** module allows for "Tagging." You can create a "Bloom's" tag taxonomy and filter your tests to ensure a 20/20/20 split between Remember/Apply/Analyze.
    *   [GitHub: moodle/moodle](https://github.com/moodle/moodle)
*   **Canvas LMS (Open Source Version):** Canvas has a feature called "Outcome Alignment" where you can align specific MCQ questions to "Learning Outcomes" (which act as your framework).
    *   [GitHub: instructure/canvas-lms](https://github.com/instructure/canvas-lms)

### 5. For Interactive "Case-Based" Questions
*   **H5P (HTML5 Package):** An open-source framework for creating interactive content. Their "Interactive Video" and "Question Set" modules allow you to build complex branching scenarios (Scenario-Based Assessment) that are much harder for AI to solve than static text.
    *   [GitHub: h5p/h5p-php-library](https://github.com/h5p/h5p-php-library)

---

### Summary Recommendation

1.  **To analyze question quality:** Use **mirt** (R) or **Girt** (Python).
2.  **To build an AI question generator:** Use **Questgen.ai**.
3.  **To host a professional exam:** Use **TAO Testing**.
4.  **To make questions AI-resistant:** Use **H5P** to build "Branching Scenarios" where the answer to Question 2 depends on what they picked in Question 1.
***