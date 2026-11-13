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

- **Figma Workspace:** [Amber M2 Design](https://www.figma.com/design/wHW7M7HObl4S22BM02lFiK/M1?node-id=0-1&p=f&t=PSaTUMAZ0ytHzksK-0)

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
- The developer orchestrates separate sessions: a **coding** session, then a **testing** session, then a **review** session in a fresh session. Agents never invoke other agents.
- The developer feeds the reviewer's issues back into new coding/testing sessions until all issues are resolved.
- The coding and testing agents work **directly on the developer's feature branch** (`feature/[feature-name]`) in the developer's own checkout. Separate `agent/` branches or worktrees are only used if the developer asks for them.
- Agents never switch branches, commit or push unless the developer asks.
- The review agent may open the PR on `main` when authorized, but never approves or merges it; the developer makes the final decision.

---

### Skill Definitions

#### 1. Testing Skill

- Write unit tests for maximum coverage.
- Every test must actually assert something.
- Use test doubles (mocks and fakes), especially for infrastructure links (e.g., fake a repository). **Tests NEVER hit the network.**
- UI tests use test tags to assert that elements are displayed, locked, etc., not specific inputs.
- Never look for English text in a test: find UI text by test tag or `context.getString(R.string.key)`, and have ViewModel tests compare the resource key or the `UiText`, not the English text.

#### 2. Coding Skill

- Read `AGENTS.md` and inspect the relevant implementation before making changes.
- Work directly on the developer's current feature branch; do not switch branches, commit or push unless the developer asks.
- Follow MVVM: composables render UI, ViewModels own UI state and events, and repositories/data sources handle Firebase and other external services.
- **ViewModels must NEVER import Firebase.**
- **Never hardcode user-visible text in Kotlin.** Put it in `strings.xml` with its French version in `values-fr/strings.xml`, and have ViewModels expose a `@StringRes` or a `UiText` (see [UI conventions › Text and translation](https://github.com/Amber-Swent/amber/wiki/UI-convention#text-and-translation)).
- Keep changes focused, preserve contributor/agent acknowledgements, and update directly related documentation.
- Do not write tests or review the implementation in the coding session.
- Return the branch name, changed files, checks actually run, known risks, and a suggested prompt for the test session.

#### 3. Review Skill

- Review the integrated implementation and tests in a fresh session using `AGENTS.md` and the project review checklist.
- Verify that tests assert meaningful behavior, changes are focused, error handling and edge cases are covered, and MVVM is respected.
- Verify that no user-visible text is hardcoded in Kotlin, that every new key has a French version, and that `UiText.Dynamic` never holds app text. Lint catches a missing French key but not text hardcoded in Compose, so check the diff.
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

<!-- ![Architecture Diagram](https://github.com/user-attachments/assets/bf1a4844-b391-4c34-822f-c6d0a9389f28) [alt](url)-->
<!--<img width="2248" height="1083" alt="image" src="https://github.com/user-attachments/assets/b869f872-9bd0-43aa-b5c4-b87de07a457b" /> -->
<img alt="261016_01h24m49s_screenshot" src="https://github.com/user-attachments/assets/f58ab5f6-c925-45f5-ad7e-44becfffc94c" />

<a href="https://github.com/user-attachments/assets/4862753b-1e19-4052-92ed-71a2c476c32d"><img alt="Architecture diagram" src="https://github.com/user-attachments/assets/4862753b-1e19-4052-92ed-71a2c476c32d" /></a>

It can be looked in further details [here](https://excalidraw.com/#json=QAJZSPDfD8yKnnQTsomb1,toolDpLktCSMNc4AzOCzyA)

> *This is a preliminary draft, which will evolve as our work progresses.*

---

## Current Navigation Flow

### Navigation Diagram

<img width="208" height="419" alt="image" src="https://github.com/user-attachments/assets/eb327386-b873-426c-96f0-57c539cf98f4" />
<img width="593" height="419" alt="image" src="https://github.com/user-attachments/assets/55748d9b-66e8-4a04-96f0-af74fe14971f" />



This draft doesn't have the navigation connection explications, to see them look directly on the excalidraw: https://excalidraw.com/#json=ZU73x6eGcw81b7a9NJvsE,rIxheNxIzOFyFMaidUJ2Ag
> *This is a preliminary draft, which will evolve as our work progresses throughout future sprints.*

---

## Default Pull Request Template

The template lives in [`.github/PULL_REQUEST_TEMPLATE.md`](https://github.com/Amber-Swent/amber/blob/main/.github/PULL_REQUEST_TEMPLATE.md), and GitHub pre-fills every new pull request with it, so there is nothing to copy. It is reproduced below for reference:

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