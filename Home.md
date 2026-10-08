# Welcome to the amber wiki!

> We use a [Private Drive](https://drive.google.com/drive/u/2/folders/0AJO2sggYLG_kUk9PVA) for our Meetings Notes and our Organization.
> The wiki contains only the general conventions

## Conventions for Names and Review
For the **Branch naming**, we follow the [ToolsMint, "Git Branch Naming Conventions guide"](https://www.toolsmint.com/learn/git-branch-naming-conventions) convention

For the **Commit naming**, we follow the [SWENT, "CommitMessages"](https://github.com/swent-epfl/public/blob/main/bootcamp/docs/CommitMessages.md) convention

For the **Pull Request** (PR) **rules**, we follow these basic convention:
- Include a short summary of the feature or bug fix.
- Have an agent review it before asking a teammate.
- Focus on one specific task (CI changes included).
- Run *./gradlew ktfmtFormat* before making the PR


For the **Review process**, we follow the [SWENT, "Reviewing code"](https://github.com/swent-epfl/public/blob/main/project/README.md#reviewing-code) convention

## Convention for the use of Agent
For the **Agent rules**, we follow these basic convention:
- Acknowledge the AI when it writes code.
- After implementing a feature, invoke a test agent, which then invokes a review agent.
The review agent and the coding/testing agent iterate until they reach an "agreement".
The review agent then opens a PR onto the working branch (feature/[feature name]) for the developer to review. The developer can then open the PR on main.
The coding and testing agent never works directly on the working branch. It uses agent/[feature name or bug-id].

The test skill should contain :
- Write unit tests for maximum coverage.
- Every test must actually assert something.
- Use test doubles (mocks and fakes), especially for infrastructure links (e.g. fake a repo). Tests NEVER hit the network.
- UI tests use test tags to assert that elements are displayed, locked, etc., not specific inputs.

>For the details **Agent Convention**, see the file ([AGENT.md](http://agent.md/)

## Architecture
We use Model-View-ViewModel (MVVM). The ViewModels never import Firebase.

The architecture diagram is as follows:

>TO INSERT 

This is a preliminary draft, which will evolve as our work progresses.
