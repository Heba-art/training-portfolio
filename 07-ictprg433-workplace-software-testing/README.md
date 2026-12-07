<p align="center">
  <img src="cover-1.jpg" alt="ICTPRG433 Introduction to software testing" width="760">
</p>

# 🧪 ICTPRG433 · Test Software Developments

<p>
  <img src="https://img.shields.io/badge/Unit-ICTPRG433-1F4E9C?style=flat-square">
  <img src="https://img.shields.io/badge/Workplace--based_learning-TAEDEL412-8B5CF6?style=flat-square">
  <img src="https://img.shields.io/badge/Face_to_face-1--to--1-2563EB?style=flat-square">
  <img src="https://img.shields.io/badge/Sessions-3_%C3%97_30_min-F5B83D?style=flat-square">
  <img src="https://img.shields.io/badge/Delivered-29_Sep_2026-16A34A?style=flat-square">
  <img src="https://img.shields.io/badge/Learner_ratings-45%2F45_top_level-0E9F9A?style=flat-square">
</p>

This is the one closest to my day job. Three 30-minute workplace sessions, one-to-one, for a web developer who builds websites and landing pages. The aim: a simple, repeatable way to test his own work before it goes live.

Everything runs on one small login page that I built for the sessions. It has two versions, and one of them has a bug hidden in it on purpose.

Built and delivered during my TAE40122 (delivery cluster) at Victoria University, September 2026.

## 🎯 The learning plan

Before the first session we agreed a workplace-based learning plan: what he will learn, the tasks, resources, safety arrangements and how I would check progress.

**Performance outcome:** identify testing requirements, define basic test cases, execute tests, and record and analyse test results for a web application.

By the end of the three sessions, the learner can:

1. Explain the purpose of software testing and identify basic testing requirements
2. Identify suitable test scenarios for a simple web application
3. Write a basic test case with steps and expected results
4. Execute the test case and record the actual result as Pass, Fail or Blocked
5. Identify and record a simple defect when the actual result doesn't match the expected result

Safety was part of the plan too: workstation setup and screen breaks, clear cables and exits, dummy data only, and testing only on the agreed practice page, never on a live system.

## 🗺️ How the three sessions connect

```mermaid
flowchart LR
    S1["🔍 Session 1<br/>What testing is<br/>Requirements R1–R3<br/>Login scenarios"] --> S2["✍️ Session 2<br/>Write test case TC02<br/>wrong password"]
    S2 --> A["🟢 Session 3<br/>Run TC02 on Build A<br/>PASS"]
    A --> B["🔴 Run TC02 on Build B<br/>FAIL"]
    B --> BUG["🐞 Write defect<br/>report BUG01"]
    style S1 fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A
    style S2 fill:#EDE9FE,stroke:#7C3AED,color:#4C1D95
    style A fill:#DCFCE7,stroke:#16A34A,color:#14532D
    style B fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D
    style BUG fill:#FFEDD5,stroke:#EA580C,color:#7C2D12
```

The test case he writes in Session 2 is the same one he runs in Session 3. Nothing is thrown away.

<table>
  <tr>
    <td width="33%" valign="top">
      <img src="cover-1.jpg" alt="Session 1">
      <h4>1️⃣ Introduction to Software Testing</h4>
      Expected vs actual results, test levels and types, manual vs automated, and three login requirements. He sorts test data and writes his first scenarios.
      <br><br><a href="slides-session-1.pdf">🖥️ Slides</a>
    </td>
    <td width="33%" valign="top">
      <img src="cover-2.jpg" alt="Session 2">
      <h4>2️⃣ Writing a Basic Test Case</h4>
      From a broad scenario to a repeatable test case in five parts. I build TC01 out loud, then he writes TC02 and checks it against a five-point checklist.
      <br><br><a href="slides-session-2.pdf">🖥️ Slides</a>
    </td>
    <td width="33%" valign="top">
      <img src="cover-3.jpg" alt="Session 3">
      <h4>3️⃣ Executing Tests and Recording Results</h4>
      Pass, fail or blocked. He runs his own TC02 on both builds, finds the bug and writes a defect report someone else could reproduce.
      <br><br><a href="slides-session-3.pdf">🖥️ Slides</a>
    </td>
  </tr>
</table>

Minute-by-minute plans are in [session-plans.md](session-plans.md).

## 🐞 The practice page: one test, two builds

<img src="practice-page-preview.jpg" alt="Build A rejects the wrong password, Build B lets it in" width="100%">

The page checks three rules: valid details open the dashboard (R1), wrong details show "Invalid username or password." (R2), and an empty field shows "Enter username and password." (R3).

Build A follows the rules. Build B accepts any password as long as the username is right. The learner runs exactly the same test, with the same data and the same expected result, and gets two different answers. That gap between expected and actual is what a defect is, and he sees it happen on screen instead of hearing me define it.

It also clears up a common mix-up early: a negative test can **pass**. On Build A the wrong password is rejected, which is exactly what should happen.

> [!TIP]
> Want to try it? Open [login-practice.html](login-practice.html), click **Download raw file**, then open it in any browser. It works offline and only uses dummy details (`sam_demo` / `Demo123!`).

## 🔑 Design choices

- **One thread from start to finish.** Same login page, same requirements, same test case across all three sessions, so each session builds on something he already made.
- **Real examples, not textbook ones.** In Session 2 I show two documented login test cases from my own GitHub testing project and we compare their fields.
- **Think-aloud demos.** I write TC01 and run it while saying what I'm checking and why, then hand over to him for TC02.
- **A model answer for every activity.** He compares his work with mine and spots the difference himself first.
- **A workbook he keeps.** Every activity goes into one fillable workbook, so by the end he has his scenarios, his TC02 and his BUG01 in one place.

<details>
<summary><b>📓 Learner workbook (6 pages)</b></summary>
<br><img src="workbook-preview.jpg" alt="Learner workbook pages" width="100%">
<br><a href="learner-workbook.pdf">📄 Open the workbook</a>
</details>

## ✅ How it went

I delivered all three sessions face to face on 29 September 2026, with my assessor observing.

| From | What they said |
|---|---|
| 👩‍🏫 Assessor | Every observation criterion rated Satisfactory. She noted clear learning outcomes in each session, positive body language and engagement, and that the case studies linked the content to practical situations. |
| 🧑‍💻 Learner | Rated all three sessions at the top level on every question: 15 of 15 each, 45 in total. "I learnt how to make a test case and the elements that went into these." |

### 🔁 What I'll change next time

The one piece of advice from my assessor was to let the learner show what he can do on his own. Looking back, I guided him through some of the tasks. He said that made them easy to follow, but it also meant I saw less of his own thinking.

| Next time | How |
|---|---|
| More independent practice | A short task straight after each demo that he completes without my help, then specific feedback on what he did |
| More open-ended questions | Ask *"Why did you choose Fail?"* before I give my view, so he explains his reasoning |

## 🖼️ Slide previews

<details>
<summary><b>Session 1 · Introduction to Software Testing (13 slides)</b></summary>
<br><img src="preview-1.jpg" alt="Session 1 slides" width="100%">
</details>

<details>
<summary><b>Session 2 · Writing a Basic Test Case (11 slides)</b></summary>
<br><img src="preview-2.jpg" alt="Session 2 slides" width="100%">
</details>

<details>
<summary><b>Session 3 · Executing Tests and Recording Results (13 slides)</b></summary>
<br><img src="preview-3.jpg" alt="Session 3 slides" width="100%">
</details>

> [!NOTE]
> The learner's name and workplace details are not included. The demo account in the materials is made up, and the learning plan, feedback forms and assessment templates stay private.

---
[⬅️ Back to all sessions](../README.md)
