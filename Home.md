# Welcome to the Amber Wiki!

> We use a [Private Drive](https://drive.google.com/drive/u/2/folders/0AJO2sggYLG_kUk9PVA) for our meeting notes and organization.  
> The wiki contains the general conventions.

---

## Local Firebase Configuration

To run and test Amber with Firebase services, each developer needs the Amber Firebase configuration file.

1. Downloadable file: [google-services.json](https://github.com/user-attachments/files/33288157/google-services.json)

2. Save it locally at: `app/google-services.json`
3. Sync Gradle and run the app.

> **Note:** `app/google-services.json` is intentionally ignored by Git. Do not commit it or share it publicly. The file must belong to the Amber Firebase project and Android application.
>
> If Google Sign-In fails after installing the file, verify with a project administrator that the SHA-1 certificate for the local debug signing key is registered in Firebase.

---

## Conventions for Names and Review

- **Branch Naming:** Follow the [ToolsMint "Git Branch Naming Conventions" guide](https://www.toolsmint.com/learn/git-branch-naming-conventions).
- **Commit Messages:** Follow the [SWENT "CommitMessages" convention](https://github.com/swent-epfl/public/blob/main/bootcamp/docs/CommitMessages.md).
- **Pull Request (PR) Rules:**
  - Include a short summary of the feature or bug fix.
  - Have an agent review it before asking a teammate.
  - Focus on one specific task (CI changes included).
  - Run `./gradlew ktfmtFormat` before opening the PR.
- **Review Process:** Follow the [SWENT "Reviewing Code" convention](https://github.com/swent-epfl/public/blob/main/project/README.md#reviewing-code).

---

## Conventions for Agent Usage

### General Agent Rules

- Acknowledge the AI when it writes code.
- After implementing a feature, invoke a **test agent**, which then invokes a **review agent**.
- The review agent and the coding/testing agent iterate until they reach an agreement.
- The review agent opens a PR onto the working branch (`feature/[feature-name]`) for the developer to review. The developer can then open the PR on `main`.
- The coding and testing agent **never works directly on the working branch**. It uses `feature/[feature-name-or-bug-id]`.

---

### Skill Definitions

#### 1. Testing Skill

- Write unit tests for maximum coverage.
- Every test must actually assert something.
- Use test doubles (mocks and fakes), especially for infrastructure links (e.g., fake a repository). **Tests NEVER hit the network.**
- UI tests use test tags to assert that elements are displayed, locked, etc., not specific inputs.

#### 2. Coding Skill

- Read `AGENTS.md` and inspect the relevant implementation before making changes.
- Work in an isolated `feature/<feature-or-bug-id>-code` worktree; never edit the developer’s working branch directly.
- Follow MVVM: composables render UI, ViewModels own UI state and events, and repositories/data sources handle Firebase and other external services.
- **ViewModels must NEVER import Firebase.**
- Keep changes focused, preserve contributor acknowledgements, and update directly related documentation.
- Do not write tests or review the implementation in the coding session.
- Return the branch/worktree name, changed files, checks actually run, known risks, and a suggested prompt for the test session.

#### 3. Review Skill

- Review the integrated implementation and tests in a fresh session using `AGENTS.md` and the project review checklist.
- Verify that tests assert meaningful behavior, changes are focused, error handling and edge cases are covered, and MVVM is respected.
- Verify that changed source files include the required contributor acknowledgement.
- Report every review point as `OK` or `ISSUE`, with concise evidence.
- Never assume a test or check passed based only on a claim; report missing evidence as an `ISSUE`.
- Do not approve or merge pull requests; the developer makes the final review and merge decision.
- Iterate with coding and testing work until all reported issues are resolved.

> For detailed conventions, see [AGENTS.md](https://github.com/Amber-Swent/amber/blob/main/AGENTS.md).

---

## Architecture

We use **Model-View-ViewModel (MVVM)** architecture. The ViewModels **never** import Firebase.

### Architecture Diagram

![Architecture Diagram](https://github.com/user-attachments/assets/bf1a4844-b391-4c34-822f-c6d0a9389f28)

> *This is a preliminary draft, which will evolve as our work progresses.*
