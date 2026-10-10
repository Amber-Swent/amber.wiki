# Welcome to the Amber wiki!

> We use a [Private Drive](https://drive.google.com/drive/u/2/folders/0AJO2sggYLG_kUk9PVA) for our meetings notes and our organization.
> The wiki contains the general conventions.

## Conventions for Names and Review
For the **Branch naming**, we follow the [ToolsMint, "Git Branch Naming Conventions guide"](https://www.toolsmint.com/learn/git-branch-naming-conventions) convention

For **commit messages**, we follow the [SWENT, "CommitMessages"](https://github.com/swent-epfl/public/blob/main/bootcamp/docs/CommitMessages.md) convention

For the **Pull Request** (PR) **rules**, we follow these conventions:
- Include a short summary of the feature or bug fix.
- Have an agent review it before asking a teammate.
- Focus on one specific task (CI changes included).
- Run *./gradlew ktfmtFormat* before opening the PR

For the **Review process**, we follow the [SWENT, "Reviewing code"](https://github.com/swent-epfl/public/blob/main/project/README.md#reviewing-code) convention

## Convention for the use of Agent
For the **Agent rules**, we follow these conventions:
- Acknowledge the AI when it writes code.
- After implementing a feature, invoke a test agent, which then invokes a review agent.
The review agent and the coding/testing agent iterate until they reach an "agreement".
The review agent then opens a PR onto the working branch (feature/[feature name]) for the developer to review. The developer can then open the PR on main.
The coding and testing agent never works directly on the working branch. It uses agent/[feature name or bug-id].

The test skill should contain:
- Write unit tests for maximum coverage.
- Every test must actually assert something.
- Use test doubles (mocks and fakes), especially for infrastructure links (e.g. fake a repo). Tests NEVER hit the network.
- UI tests use test tags to assert that elements are displayed, locked, etc., not specific inputs.

>For the details **Agents Convention**, see the file [AGENTS.md](https://github.com/Amber-Swent/amber/blob/main/AGENTS.md)

## Architecture
We use Model-View-ViewModel (MVVM). The ViewModels never import Firebase.

The architecture diagram is as follows.


<img width="1114" height="904" alt="ArchitectureDiagram" src="https://github.com/user-attachments/assets/bf1a4844-b391-4c34-822f-c6d0a9389f28" />

>This is a preliminary draft, which will evolve as our work progresses.
