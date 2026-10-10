# Welcome to the Amber wiki!

> We use a [Private Drive](https://drive.google.com/drive/u/2/folders/0AJO2sggYLG_kUk9PVA) for our meetings notes and our organization.
> The wiki contains the general conventions.

## Local Firebase configuration 
To run and test Amber with Firebase services, each developer needs the Amber Firebase configuration file.                                                                                                                                                                                                                                                                                                      
1. Request the configuration file from the team’s private Drive or a project administrator.     
2. Save it locally at: text app/google-services.json 
3. Sync Gradle and run the app:    

app/google-services.json  is intentionally ignored by Git. Do not commit it or share it publicly. The file must belong to the Amber Firebase project and Android application.     
If Google Sign-In fails after installing the file, verify with a project administrator that the SHA-1 certificate for the local debug signing key is registered in Firebase.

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

The coding skill should contain:   
- Read  AGENTS.md  and inspect the relevant implementation before making changes.                                                                                                                                                                                                                                        - Work in an isolated  agent/<feature-or-bug-id>-code  worktree; never edit the developer’s working branch directly.                                                                                                                                                                                                     - Follow MVVM: composables render UI, ViewModels own UI state and events, and repositories/data sources handle Firebase and other external services.                                                                                                                                                                     - ViewModels must NEVER import Firebase.                                                                                                                                                                                                                                                                                 - Keep the change focused, preserve contributor acknowledgements, and update directly related documentation.                                                                                                                                                                                                             - Do not write tests or review the implementation in the coding session.                                                                                                                                                                                                                                                 - Return the branch/worktree name, changed files, checks actually run, known risks, and a suggested prompt for the test session.

The review skill should contain: 
- Review the integrated implementation and tests in a fresh session using  AGENTS.md  and the project review checklist.                                                                                                                                                                                                  
- Verify that tests assert meaningful behavior, changes are focused, error handling and edge cases are covered, and MVVM is respected.                                                                                                                                                                                  
- Verify that changed source files include the required contributor acknowledgement.     
- Report every review point as  OK  or  ISSUE , with concise evidence.          
- Never assume a test or check passed based only on a claim; report missing evidence as an  ISSUE .           
- Do not approve or merge pull requests; the developer makes the final review and merge decision.            
- Iterate with the coding and testing work until all reported issues are resolved. 

>For the details **Agents Convention**, see the file [AGENTS.md](https://github.com/Amber-Swent/amber/blob/main/AGENTS.md)

## Architecture
We use Model-View-ViewModel (MVVM). The ViewModels never import Firebase.

The architecture diagram is as follows.


<img width="1114" height="904" alt="ArchitectureDiagram" src="https://github.com/user-attachments/assets/bf1a4844-b391-4c34-822f-c6d0a9389f28" />

>This is a preliminary draft, which will evolve as our work progresses.
