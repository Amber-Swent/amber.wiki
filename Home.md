# Welcome to the Amber Wiki!

> We use a [Private Drive](https://drive.google.com/drive/u/2/folders/0AJO2sggYLG_kUk9PVA) for our meeting notes and organization.  
> The wiki contains the general conventions.

---

## Local Firebase Configuration

To run and test Amber with Firebase services, each developer needs the Amber Firebase configuration file.

1. Downloadable file: Home page of Drive folder (please let us know if the link isn't working!)
2. Save it locally at: `app/google-services.json`
3. Sync Gradle and run the app.

> **Note:** If Google Sign-In fails after installing the file, verify with a project administrator that the SHA-1 certificate for the local debug signing key is registered in Firebase.

---

## Design & Resources

- **Figma Workspace:** [Amber M1 Design](https://www.figma.com/design/wHW7M7HObl4S22BM02lFiK/M1?node-id=0-1&p=f&t=PSaTUMAZ0ytHzksK-0)

---

## Conventions for Names and Review

- **Branch Naming:** Follow the [ToolsMint "Git Branch Naming Conventions" guide](https://www.toolsmint.com/learn/git-branch-naming-conventions).
- **Commit Messages:** Follow the [SWENT "CommitMessages" convention](https://github.com/swent-epfl/public/blob/main/bootcamp/docs/CommitMessages.md).
- **Pull Request (PR) Rules:**
  - Follow our standard [GitMore Pull Request Template](https://gitmore.io/blog/pull-request-template).
  - **Comprehensive Description:** Write a thorough summary of the feature or fix. Avoid brief or single-line descriptions; explain what was changed, why, and how to verify it.
  - **Visual Media Requirements:**
    - Attach a **screenshot** of the relevant screen(s).
    - Attach a **screen recording video** demonstrating the navigation and interaction flow.
  - **Bug Logging:** Document any bugs encountered during implementation or testing directly in the PR description, along with how they were resolved or steps to reproduce.
  - Have an agent review it before asking a teammate.
  - Focus on one specific task (CI changes included).
  - Run `./gradlew ktfmtFormat` before opening the PR.
- **Review Process:** Follow the [SWENT "Reviewing Code" convention](https://github.com/swent-epfl/public/blob/main/project/README.md#reviewing-code).

---

## Conventions for Agent Usage & Co-Authorship

### General Agent Rules

- Acknowledge the AI when it writes code.
- **Co-authored Agent Formatting:**
  - **In Files:** Include an explicit header comment acknowledging the agent's contribution (e.g., ` /** Co-authored-by: Agent-Name <agent@domain.com> */`  ).
  - **In Commits & PRs:** Add `Co-authored-by: Agent-Name <agent@domain.com>` at the end of commit messages and PR descriptions.
- After implementing a feature, invoke a **test agent**, which then invokes a **review agent**.
- The review agent and the coding/testing agent iterate until they reach an agreement.
- The review agent opens a PR onto the working branch (`feature/[feature-name]`) for the developer to review. The developer can then open the PR on `main`.
- The coding and testing agent **never works directly on the working branch**. It uses `agent/[feature-name-or-bug-id]`.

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
- Keep changes focused, preserve contributor/agent acknowledgements, and update directly related documentation.
- Do not write tests or review the implementation in the coding session.
- Return the branch/worktree name, changed files, checks actually run, known risks, and a suggested prompt for the test session.

#### 3. Review Skill

- Review the integrated implementation and tests in a fresh session using `AGENTS.md` and the project review checklist.
- Verify that tests assert meaningful behavior, changes are focused, error handling and edge cases are covered, and MVVM is respected.
- Verify that changed source files include the required contributor and agent co-authorship acknowledgements.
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

---

## Current navigation flow

### Navigation Diagram

![Navigation Diagram] <img width="725" height="627" alt="Screenshot 2026-10-12 at 13 19 29" src="https://github.com/user-attachments/assets/58f04021-374b-4d80-9c69-1c7478030b7f" />


> *This is a preliminary draft, which will evolve as our work progresses throughout future sprints.*

---

## Default Pull Request Template

Copy and paste the template below into your `.github/PULL_REQUEST_TEMPLATE.md` file:

```markdown
## Description
<!-- Provide a detailed description of the changes made. Do NOT leave a short or vague description. -->

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Refactoring / Code style update
- [ ] Documentation update
- [ ] CI/CD update

## Visual Evidence
<!-- MANDATORY FOR UI & NAVIGATION CHANGES -->
### Screenshot of Screen
<!-- Insert screenshot here -->

### Navigation Video
<!-- Insert video/GIF of navigation here -->

## Encountered Bugs & Edge Cases
<!-- Detail any bugs encountered during implementation/testing and how they were resolved. -->

## Packages / External Files Imported
<!-- Any backend files that were imported, not written by us nor AI. -->

🤖 Co-authored-by: Agent-Name <agent@domain.com>