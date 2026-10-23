# 🍎 Fridge Friends — Project Wiki & Developer Guide

**Parent Story:** ADM-1  
**Purpose:** Welcome to the official **Fridge Friends** wiki! This space serves as our central documentation hub for repository structure, Android Studio setup, Git commit conventions, Pull Request (PR) procedures, and code review standards across the COEN 390 project team.

---

## 📑 Table of Contents
1. [Repository & MVC Architecture](#1-repository--mvc-architecture)
2. [Initial Android Studio & GitHub Setup](#2-initial-android-studio--github-setup)
3. [Commit Message Conventions](#3-commit-message-conventions)
4. [Branching & Pull Request (PR) Procedures](#4-branching--pull-request-pr-procedures)
5. [Pull Request Template](#5-pull-request-template)
6. [Code Review Expectations & Clean Code](#6-code-review-expectations--clean-code)

---

## 1. Repository & MVC Architecture

### Top-Level Directory Structure
* **`docs/`** — Project documentation, milestone reports, and the Excel Team Blog.
* **`hardware/`** — ESP32 / sensor schematics, firmware, and hardware layouts.
* **`prototypes/ui/`** — Static UI design mockups, screen sketches, and Figma exports.
* **`src/FridgeFriends/`** — The main **Android Studio** project (Java + XML Views).
* **`tests/`** — Test plans, computer simulation scripts, and validation logs.

### Android App MVC Structure (`src/FridgeFriends`)
All Android code must strictly follow the **Model-View-Controller (MVC)** pattern inside `app/src/main/java/com/example/fridgefriends/`:
* **`model/`** — Standard Java data classes and business logic (e.g., `GroceryItem.java`, `SensorReading.java`) with constructors, getters, and setters.
* **`view/`** — UI logic, Activities, and Fragments (e.g., `MainActivity.java`).
  * Visual screen layouts live in `app/src/main/res/layout/` (`.xml` files).
  * Custom icons and digital-pet character states live in `app/src/main/res/drawable/`.
* **`controller/`** — Database helpers (`DatabaseHelper.java`), lookup tables, `SharedPreferenceHelper.java`, and ESP32/Wi-Fi sensor data receivers.

---

## 2. Initial Android Studio & GitHub Setup

If you are setting up the repository on your computer for the first time, follow these steps:

1. **Clone the Repository:**
   * Open your terminal, command prompt, or GitHub Desktop (or click **Get from VCS** inside Android Studio).
   * Run: `git clone <your-github-repo-url>`
2. **Open the Project in Android Studio:**
   * Open Android Studio and select **Open**.
   * Navigate to your cloned repository and select the `src/FridgeFriends` directory.
   * Ensure the top-left project panel dropdown is set to the **Android** view.
3. **Keep `.gitignore` Intact:**
   * Never delete the `.gitignore` file inside the Android project folder so heavy temporary build files (`build/`, `.gradle/`, `local.properties`) are not uploaded to GitHub.

---

## 3. Commit Message Conventions

All commits must be **atomic** (changing only one feature or logical unit at a time) and linked to a story or task ID from our Product Backlog.

### Commit Format

    <type>(<story-id>): <short summary in imperative mood>

    [Optional body explaining the "why" and "what" if the change is complex]

### Allowed Commit Types

| Type | When to Use It | Example |
| :--- | :--- | :--- |
| **`feat`** | Adding a new feature or user story implementation | `feat(US-4): implement sensor data Wi-Fi polling` |
| **`fix`** | Fixing a compile error, runtime crash, or logic bug | `fix(US-2): resolve null pointer in SharedPreferences helper` |
| **`docs`** | Updating documentation, README, comments, or Wiki | `docs(ADM-1): add PR and code review guidelines to wiki` |
| **`refactor`** | Restructuring code without changing behavior (e.g., MVC cleanup) | `refactor(US-3): move DatabaseHelper to controller package` |
| **`test`** | Adding or updating unit, simulation, or acceptance tests | `test(US-4): add acceptance test for temperature threshold` |
| **`chore`** | Build scripts, Gradle updates, or `.gitignore` cleanup | `chore(ADM-1): update .gitignore for Android Studio build files` |

### Golden Rules for Commits
1. **Use the imperative mood:** Write `"add feature"` or `"fix layout"`, **not** `"added feature"` or `"fixes layout"`.
2. **Always include the Story/Task ID:** Every commit must be traceable to our backlog (e.g., `ADM-1`, `US-2`).
3. **Keep the subject line under 72 characters.**
4. **Compile often & before committing:** Never push code with compile errors to a shared branch.

---

## 4. Branching & Pull Request (PR) Procedures

**Never push directly to `main`.** All work must be completed on a dedicated feature branch created directly through GitHub and merged via a Pull Request.

### Step-by-Step Workflow
1. **Create a Feature Branch on GitHub:**
   * Go to your repository home page on GitHub.
   * Click the **Branch: main** dropdown menu.
   * Type your new branch name using the naming convention `<type>/<story-id>-<short-description>` (e.g., `feat/US-5-fridge-drawer-ui`).
   * Click **Create branch: [branch-name] from 'main'**.
2. **Develop Incrementally in Android Studio:**
   * Pull/fetch changes in your environment, switch to your new branch, change only one feature at a time, and compile frequently.
   * Use `try-catch` blocks to handle runtime errors gracefully and add informative logging statements for debugging.
3. **Pre-PR Check:**
   * In Android Studio, run **Build > Clean Project** and verify the app compiles and runs on the emulator or physical device without crashing.
   * Verify that the story's **Acceptance Criteria (Confirmation)** are completely met[cite: 2].
4. **Open a Pull Request:**
   * Push your changes to your feature branch on GitHub.
   * **WARNING** If it has been a while since you made your branch, you may be behind main (this will create merge conflicts).
   * To avoid merge conflicts, please rebase your branch before making your PR (this pulls the latest version of main into your branch).
   * Navigate to the **Pull Requests** tab on GitHub and click **New Pull Request**.
   * Set the base branch to `main` and compare it against your feature branch.
   * Copy-paste the **PR Template** below into the description box and request a review from at least **1 teammate**.
   * Send the link to your PR into the #PR channel on the project discord server and tag someone to review it.
5. **Merge & Clean Up:**
   * Once approved and all comments are resolved, use **Squash and Merge** on GitHub and delete the feature branch.

---
##  5. Pull Request Template

Copy and paste the template below into the Pull Request description box every time you open a new PR on GitHub:

---

**Parent Story / Task ID:** [e.g., ADM-1 / US-3]

### WHAT WAS DONE:
- [Bullet point 1 describing what was added, modified, or fixed]
- [Bullet point 2 describing architectural/MVC changes or files touched]

### HOW TO TEST:
1. Checkout branch `<branch-name>` and open `src/FridgeFriends` in Android Studio.
2. Run **Build > Clean Project** and launch the app on `[Emulator Name / Physical Device]`.
3. [Step-by-step action to trigger the feature or verify the fix]
4. **Expected Result (Confirmation / Acceptance Criteria):** [Describe the exact binary pass/fail behavior expected]

### Definition of Done Checklist:
- [ ] Project compiles and runs cleanly in Android Studio without crashes.
- [ ] Code strictly follows the MVC package structure (`model`, `view`, `controller`).
- [ ] Clean code naming conventions (`m` for member fields, `s` for static fields) and auto-indentation applied.
- [ ] All Acceptance Criteria (Confirmation) for the story are satisfied.

###  Screenshots / Logcat Output (if applicable):
[Drag and drop UI screenshots or log snippets here]


---

## 6. Code Review Expectations & Clean Code

Every Pull Request requires **at least 1 approval** from another team member before merging. Our Definition of Done requires every slice of functionality to be designed, built, integrated, tested, and documented.

### Reviewer Checklist
When reviewing a teammate's PR, check for the following before approving:
* **Compilation & Stability:** Does the project build and run cleanly? Are potential runtime exceptions handled gracefully using `try-catch` statements rather than crashing the app?
* **Requirements & Acceptance Criteria:** Does the implementation accurately satisfy the story's Acceptance Criteria (Confirmation) without introducing out-of-scope changes?
* **MVC Separation (15% Grading Criteria):** Are XML layouts and Activities/Fragments (`view`) cleanly separated from data classes (`model`) and database/sensor helpers (`controller`)?
* **COEN 390 Clean Code Standards:**
  * Code is properly formatted using **Code > Auto-Indent Lines** (`Ctrl + Alt + L` / `Cmd + Option + L` in Android Studio).
  * Fields are defined at the top of the file and follow naming conventions:
    * Non-public, non-static field names start with `m` (e.g., `mDatabaseHelper`).
    * Static field names start with `s` (e.g., `sInstance`).
    * Constants use `ALL_CAPS_WITH_UNDERSCORES`.
    * Other fields start with a lowercase letter.
  * Every Java class has a header comment at the top describing what the class does.
  * Every method has a brief comment before it describing what the method does.
  * Methods are kept short and `//TODO:` comments are used to flag future features or missing items.
* **Repository Hygiene:** Ensure no local build folders (`build/`, `.gradle/`, `local.properties`) are accidentally committed.
* **Academic Integrity & Originality:** Verify all submitted code is written originally by our team without unauthorized copy-pasting.

### Review Etiquette & Turnaround Time
* **Turnaround Time:** Reviewers should complete their initial review within **24 hours** of a PR being opened so teammates aren't blocked during the sprint.
* **Constructive Feedback:** Critique the code, not the author. Explain *why* a change is needed and suggest how to fix it.
* **Use `nit:` for Minor Suggestions:** Prefix minor formatting or naming suggestions with `nit:` (nitpick) so the author knows if a comment is a critical blocker or a small polish item.
* **Approval:** A PR requires at least **1 approval** from another developer on the team and **0 unresolved conversations** before it can be merged.