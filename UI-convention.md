# UI Conventions
> This files is for the team to read. Not the Agent - see `UI_CONVENTIONS_AGENT.md` for the Agent rules. 

## Convention and explanation
> **In one sentence:** as much as possible, use the `Theme` already define. Avoir adding new color, padding, size or constant unless ***necessary***. We want a uniform and modular UI.

> To help you before making your Pull Request and when reviewing one, use the CheckList

### Must 
| Rule | Reason |
|---|---|
| The Figma must be up to date with each screen. ***you*** are responbile for the Figma of the screen you implement | Review reference. Avoid one person having to do it just before a deadline. |
| Every function displaying something has a Preview. This previer use the `AmberTheme`. | PR reference, allow visualisation without running the App |
| All function parameters have default values | Easier previews, tests and reuse |
| Every screen has a ViewModel, even if it's just a skeleton. This include a UIState | Simplifies later implementation |

### Theme : color, size, padding, etc.
| Rule | Reason |
|---|---|
| No magic numbers; use the `Constant.kt` files | One place to tweak spacing and sizes |
| When you must define a size, use percentages - e.g. `fillMaxWidth(fraction)`, not fixed widths | Fixed widths are fragile across screen sizes. Heights are fine if the screen scrolls |
| When you must define a typogrpahy, use `MaterialTheme.typography` (label / body / headline / title; small / medium / large) | see undertitle (patients need medium/large body) |
| When you must define a color, use `MaterialTheme.colorScheme`. If there is no coresponding color, use the one in `Color.kt` | This enable Dark mode automaticly.|
| For light Mode, use orange. For dark Mode, use cyan | We voted on the palette; extra colors break consistency |

### Good practice
| Rule | Reason |
|---|---|
| `collectAsStateWithLifecycle()` instead of `collectAsState()` | Lifecycle-aware; required by `AGENTS.md` |
| Reusable code in `<Name>Utils.kt` | No copy-paste between screens; uniform UI |
| Use the `<Name>Utils.kt` helper function - e.g. CaregiverButtonDisplay, TextFieldDisplay, DatePickerDisplay | Visual consistency and less repeated code |
| Avoid `Spacer`. Use `padding` / `Alignment` or a reusable helper | Keeps spacing identical everywhere |

## PR review checklist

> This is our check list ! A quick look to be sur everythings is in order before the Pull Request or during the review.
### Theme and style
- [ ] No hard-coded colors; colors come from `MaterialTheme.colorScheme` or `Color.kt`
- [ ] Container color and content color are a matching pair ( ex: `primary` with `onPrimary`)
- [ ] No new color added to `Color.kt`, or a justification is given
- [ ] Text uses `MaterialTheme.typography` styles only (no direct font sizes)
- [ ] The text category fits the role (title, body, label, headline); patient screens use medium/large body

### Sizes and layout
- [ ] No magic numbers; values come from `Constant.kt`
- [ ] New constants are really needed
- [ ] Widths use percentages (`fillMaxWidth(fraction)`); fixed heights only on scrollable content
- [ ] No loose `Spacer`; `padding` / `Alignment` or a helper is used instead

### Components and structure
- [ ] Helper functions are used
- [ ] Reusable code is extracted into a `<Name>Utils.kt` file, and that file is used
- [ ] **Every function parameter has a default value**
- [ ] **The screen has a ViewModel (and a UI state), even if basic**
- [ ] State is collected with `collectAsStateWithLifecycle()`
- [ ] Each screen has a preview. *This include helper function*

### Naming and files
- [ ] Screen: file `Name`, function `NameScreen`
- [ ] ViewModel: file and class `NameViewModel`; UI state `NameUIState`
- [ ] Test tags: `object NameTestTags { const val TEST_TAG_NAME = "Name_test_tag_name" }`; helper functions have their own tag
- [ ] If a UI `Name` file have one associated test file, name it `NameTest`. 
If it has separate UI test and unit test, name them `NameAndroidTest` and `NameTest` respectively
- [ ] The file is in the right folder (authentication / onboarding / caregiver / patient)

### Navigation and content decisions
- [ ] No top bar on `TopLevelDestination` screens; sign-out only in Parameters
- [ ] Media: "see media home" leads to separate pictures / audio / text screens
- [ ] Logo only on onboarding and authentication screens

### Figma
- [ ] A Figma file exists for the screen
- [ ] It matches the implementation. It can be checked during the review, and **must be up to date before Friday 8:45**

## Helper
### Quick ways to spot violations

Search the diff (or the project) for these patterns. Each hit is worth a look:

| Search for | Reason |
|---|---|
| `Color(0x`| Hard-coded color |
| `\d+\.dp` in screen files | Possible magic number |
| `fontSize`, `fontWeight` | Typography bypassed |
| `Spacer(` | Could you rather use Alignement or modifier ? |
| `collectAsState()` | Should be `collectAsStateWithLifecycle()` |
| `fun .*\(.*: [A-Za-z<>?]+[,)]` without `=` | Parameter without a default value (read manually) |

### Good to know

- In `@Preview`, the top bar is purple. This is normal. You can run the preview through the emulator. 

- Not every file will use the theme colors perfectly. Use the theme as much as possible, especially for background and primary.
