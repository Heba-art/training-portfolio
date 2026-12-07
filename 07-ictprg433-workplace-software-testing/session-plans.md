# 📝 Session Plans: ICTPRG433 Test Software Developments

Three consecutive 30-minute workplace sessions, face to face and one-to-one, in a simulated workplace. The learner is a web developer. Every activity uses the offline login practice page and the learner workbook.

🔵 Tell · 🟢 Show · 🟠 Do · 🟣 Review

**The login requirements used in every session**

| Rule | When | Expected result |
|---|---|---|
| 🟢 R1 | Valid username and password | The dashboard opens and shows "Welcome, Sam." |
| 🟠 R2 | Both fields filled, but a detail is wrong | Stay on the login page and show "Invalid username or password." |
| 🔴 R3 | Either field is empty | Stay on the login page and show "Enter username and password." |

---

## 1️⃣ Session 1: Introduction to Software Testing

**By the end of this session, the learner can:**
- describe software testing: comparing the expected result with the actual result
- explain why testing is needed
- apply the login requirements R1, R2 and R3
- write positive and negative login scenarios

| Time | Activity | What happens | Stage |
|---|---|---|---|
| 0–3 min | Welcome, WHS and outcomes | WHS briefing: posture, screen position, cables kept clear, screen breaks and emergency exits. The four outcomes and the Explain → Show → Practise → Review approach. | 🔵 Tell |
| 3–11 min | What software testing is | Expected vs actual result. Test levels (unit, integration, system, acceptance) and test types (functional, non-functional, regression). Manual vs automated testing. | 🔵 Tell |
| 11–14 min | Why we test | Find defects early, confirm requirements are met, protect users and data, give the team confidence to release. | 🔵 Tell |
| 14–16 min | The login requirements | R1, R2 and R3, and the exact message for each one. | 🔵 Tell |
| 16–19 min | Trainer demo: valid login | I run a positive login test on Build A, thinking aloud, then compare expected and actual and record the result. | 🟢 Show |
| 19–23 min | Activity 1: sort the login data | The learner matches six rows of login data to R1, R2 or R3 and writes the expected result. We check it with the solution slide. | 🟠 Do |
| 23–27 min | Activity 2: login scenarios | One positive and two negative scenarios, each with an expected result. Feedback using the model answers. | 🟠 Do |
| 27–30 min | Knowledge check | Three questions: the purpose of testing, test levels and when to automate. Preview of Session 2. | 🟣 Review |

---

## 2️⃣ Session 2: Writing a Basic Test Case

**By the end of this session, the learner can:**
- describe a test scenario and its test case
- name the parts of a test case
- write a negative test case
- check that a test case is repeatable

| Time | Activity | What happens | Stage |
|---|---|---|---|
| 0–2 min | Welcome, WHS and outcomes | WHS reminder: posture, screen height, a clear workstation. Session outcomes. | 🔵 Tell |
| 2–4 min | Quick review | Three short questions: expected vs actual, positive vs negative tests, the R2 message. | 🟣 Review |
| 4–9 min | Scenario vs test case | A broad check vs repeatable instructions. The five parts: ID and title, requirement, preconditions and test data, steps, expected result. | 🔵 Tell |
| 9–11 min | Real test cases | Two documented login test cases from my GitHub testing project (TC-SD-001 positive, TC-SD-002 negative). What is the same in both, and what changes? | 🟢 Show |
| 11–16 min | Trainer demo: TC01 | I build TC01 (valid login, R1) out loud, then run it on Build A. | 🟢 Show |
| 16–23 min | Activity: write TC02 | The learner writes TC02, incorrect password (R2), in the workbook: precondition, steps and expected result. | 🟠 Do |
| 23–28 min | Review and feedback | Check TC02 against a five-point checklist, make one improvement together, compare with the model answer. Save TC02 for Session 3. | 🟣 Review |
| 28–30 min | Session review | Three review questions. What makes a test case repeatable? Preview of Session 3. | 🟣 Review |

---

## 3️⃣ Session 3: Executing Tests and Recording Results

**By the end of this session, the learner can:**
- decide Pass, Fail or Blocked
- run a test case and record the result
- explain why a negative test can pass
- write a defect report

| Time | Activity | What happens | Stage |
|---|---|---|---|
| 0–2 min | Welcome, WHS and setup | WHS reminder: posture, cables kept clear, short eye breaks. Check the saved TC02 and that Build A and Build B are ready. | 🔵 Tell |
| 2–5 min | Recap | Expected and actual results, and the three decisions: Pass, Fail, Blocked. | 🔵 Tell |
| 5–9 min | Trainer demo: run TC01 | I run TC01 on Build A, record the actual result with a screenshot as evidence, and decide the result. | 🟢 Show |
| 9–16 min | Activity 1: TC02 on Build A | The learner runs his own TC02 and records the actual result and decision: **Pass**. Why a negative test can pass. | 🟠 Do |
| 16–20 min | Activity 2: TC02 on Build B | Same test, same data, same expected result, different build. The dashboard opens: **Fail**, so a defect must be recorded. | 🟠 Do |
| 20–28 min | Activity 3: write BUG01 | The parts of a defect report. The learner writes BUG01 so someone who wasn't there could reproduce it, then compares it with the model answer. | 🟠 Do |
| 28–30 min | Knowledge check and reflection | Three review questions, then: "What would you do next before this software is released?" | 🟣 Review |

---

## 🧰 Resources and safety

| Resources | Safety arrangements |
|---|---|
| Laptop and browser, slides for each session, the learner workbook (fillable PDF), the offline login practice page with Build A and Build B, model answers for every activity, my GitHub test case examples | No PPE needed for computer-based training. Workstation set up ergonomically, cables and walkways clear, equipment checked before use, short breaks for eye strain, exits reviewed before starting. Dummy data only, and testing only on the practice page, never on a live system. |

**Checking progress:** questioning throughout, plus the learner's own workbook answers (scenarios, TC02 and BUG01).

---
[⬅️ Back to ICTPRG433](README.md)
