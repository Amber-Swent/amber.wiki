# UI Conventions
> This files is for the team to read. Not the Agent - see `UI_CONVENTIONS_AGENT.md` for the Agent rules. 

## Convention and explanation
> **In one sentence:** as much as possible, use the `Theme` already define. Avoir adding new color, padding, size or constant unless ***necessary***. We want a uniform and modular UI.

> To help you before making your Pull Request and when reviewing one, use the CheckList

### Must 
| Rule | Reason |
|---|---|
| The Figma must be up to date with each screen. ***you*** are responbile for the Figma of the screen you implement | Review reference. Avoid one person having to do it just before a deadline. |
| Every function displaying something has a Preview. This preview uses the `AmberTheme`. | PR reference, allow visualisation without running the App |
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

### Text and translation
> **In one sentence:** never write text the user can see directly in Kotlin. Put it in `strings.xml`, with its French version next to it, so the app can show itself in English or French.

**How it works.** Android has a built-in translation system. All the text lives in two files:
- `res/values/strings.xml`: the English text (the default).
- `res/values-fr/strings.xml`: the same text in French.

Each text has a name (its *key*), and both files use the same key. When the app needs a text, Android looks at the phone's language and picks the right file by itself: French phone → French file, any other language → English. We never check the language ourselves.

```xml
<!-- values/strings.xml -->
<string name="caregiverChoiceCreateCircle">Create a new care circle</string>
<!-- values-fr/strings.xml -->
<string name="caregiverChoiceCreateCircle">Créer un nouveau cercle de soin</string>
```
```kotlin
Text(stringResource(R.string.caregiverChoiceCreateCircle)) // shows the right language
```
A text written in Kotlin (`Text("Create a new care circle")`) skips this system: it stays in English on a French phone.

| Rule | Reason |
|---|---|
| No user-visible text in Kotlin: labels, titles, messages, errors **and `contentDescription`**. Use `stringResource(R.string.key)` | Text written in Kotlin is never translated. `contentDescription` is read aloud by the screen reader, so it counts too |
| Every key exists in **both** files | Otherwise `./gradlew check` fails (lint rule `MissingTranslation`) |
| Keys are camelCase and start with the screen name: `createProfileErrorOffline` | Easy to find, and the same style as our Kotlin names |
| In `strings.xml`, group keys under one `<!-- ScreenName -->` comment per screen, in the same order in both files | Easy to compare the English and French files side by side |
| Never build a sentence by gluing pieces (`"Welcome, " + name`). Use a placeholder, see [Text with a value inside](#text-with-a-value-inside) below | Word order changes between languages, so each language needs the whole sentence |
| French: escape apostrophes (`l\'invitation`) and put `&#160;` (non-breaking space) before `:` `?` `!` | An unescaped `'` breaks the build. French typography puts a space before these signs, and the non-breaking one keeps the sign on the same line |
| Test tags and log messages stay in Kotlin | The user never sees them, so they don't need translating |
| Dates use the app language (`LocalConfiguration.current.locales[0]`), never `Locale.ENGLISH` | Month names follow the language too |

#### Text with a value inside
Some texts contain a value that is only known when the app runs: a name, a number of pictures, a date...

**Don't** glue the pieces together in Kotlin:
```kotlin
Text("Welcome, " + name)   // ❌ "Welcome, " is hardcoded English
Text("$count pictures")    // ❌ same problem
```
**Do** write the whole sentence in `strings.xml`, with a *placeholder* where the value goes, then give the value when you show the text.

**Step 1: write the sentence, with a placeholder where the value goes.**
```xml
<!-- values/strings.xml -->
<string name="caregiverChoiceWelcome">Welcome, %1$s</string>
<!-- values-fr/strings.xml -->
<string name="caregiverChoiceWelcome">Bienvenue, %1$s</string>
```
`%1$s` means "put the 1st value here". Read it in two parts:
- `1$`: which value (the 1st one you pass, `2$` for the 2nd, etc.).
- `s` or `d`: what kind of value. `s` for a **text** (a name), `d` for a **whole number** (a count).

**Step 2: show it and pass the value.**
```kotlin
Text(stringResource(R.string.caregiverChoiceWelcome, name))
// name = "Mamie Jo" → "Welcome, Mamie Jo" / "Bienvenue, Mamie Jo"
```
The values come after the key, in order: the 1st one replaces `%1$…`, the 2nd one replaces `%2$…`.

**With two values:**
```xml
<!-- values/strings.xml -->
<string name="uploadPicturesSummary">%1$s added %2$d pictures</string>
<!-- values-fr/strings.xml -->
<string name="uploadPicturesSummary">%2$d photos ajoutées par %1$s</string>
```
```kotlin
Text(stringResource(R.string.uploadPicturesSummary, name, count))
// name = "Ana", count = 3 → "Ana added 3 pictures" / "3 photos ajoutées par Ana"
```
The French sentence puts the number first, and the Kotlin code doesn't change. That's why the values are numbered: each language puts them where its grammar needs them.

> The same values are passed to `UiText.Resource` when the text comes from a ViewModel: `UiText.Resource(R.string.uploadPicturesSummary, listOf(name, count))` (see below).

#### Text with a number
A number is often followed by a word that changes with it: "1 picture", but "3 pictures". A `<string>` has only one wording, so it shows "1 pictures". Lint warns about it (`PluralsCandidate`), and Sonar reports it.

**Do** use a `<plurals>` instead. It holds one wording per case, and Android picks the right one from the number.

**Step 1: write one wording per case.**
```xml
<!-- values/strings.xml -->
<plurals name="inputErrorTooLong">
    <item quantity="one">Use at most %1$d character</item>
    <item quantity="other">Use at most %1$d characters</item>
</plurals>
<!-- values-fr/strings.xml -->
<plurals name="inputErrorTooLong">
    <item quantity="one">Utilisez au plus %1$d caractère</item>
    <item quantity="many">Utilisez au plus %1$d caractères</item>
    <item quantity="other">Utilisez au plus %1$d caractères</item>
</plurals>
```
- `one` is the singular. In English it is used for 1 only. In French it is used for 0 and 1.
- `other` is the plural, for every other number.
- French also needs `many`, used for very large numbers (1 000 000). Lint asks for it. Copy the `other` wording.

**Step 2: show it and pass the number.**
```kotlin
Text(pluralStringResource(R.plurals.inputErrorTooLong, maxLength, maxLength))
// maxLength = 1 → "Use at most 1 character" / "Utilisez au plus 1 caractère"
// maxLength = 3 → "Use at most 3 characters" / "Utilisez au plus 3 caractères"
```
The number is passed twice. The first one picks the wording. The ones after it fill the placeholders, as with `stringResource`.

> The key starts with `R.plurals`, not `R.string`. From a ViewModel, use `UiText.Plural(R.plurals.inputErrorTooLong, maxLength)` (see below).

#### Text that comes from a ViewModel
A ViewModel has no `Context`, so it can't read `strings.xml`. Instead of a `String`, it gives the screen **what** to show, and the screen turns it into text:

- **A fixed message** → a `@StringRes Int`, i.e. the key itself.
  ```kotlin
  // ViewModel
  _uiState.update { it.copy(errorRes = R.string.createProfileErrorOffline) }
  // Screen
  uiState.errorRes?.let { Text(stringResource(it)) }
  ```
- **A text that depends on data** → a `UiText` (`ui/utils/UiText.kt`). It has three kinds:

| Kind | What it is | Example |
|---|---|---|
| `UiText.Resource(key, values)` | **App text**, from `strings.xml`, with the values for its placeholders. It is translated | `UiText.Resource(R.string.unknownMember, listOf(3))` → "Unknown member 3" / "Membre inconnu 3" |
| `UiText.Plural(key, count)` | **App text with a number**, from a `<plurals>` in `strings.xml`. The number picks the wording and fills the placeholder. It is translated | `UiText.Plural(R.plurals.inputErrorTooLong, 3)` → "Use at most 3 characters" / "Utilisez au plus 3 caractères" |
| `UiText.Dynamic(value)` | **User data**, shown exactly as typed. It is never translated | `UiText.Dynamic(member.name)` → "Mamie Jo" in every language |

A real case: each picture shows who uploaded it. If we know the member, it is their name, otherwise "Unknown member 3". Both fit in one field of type `UiText`:
```kotlin
// ViewModel
val uploader: UiText =
    if (name != null) UiText.Dynamic(name)
    else UiText.Resource(R.string.unknownMember, listOf(number))

// Screen
Text(uiState.uploader.asString(LocalResources.current))
```
For a `Toast` shown from a `LaunchedEffect`, read the resources in the composable first, then use them inside the effect:
```kotlin
val resources = LocalResources.current
LaunchedEffect(uiState.error) {
  uiState.error?.let { Toast.makeText(context, it.asString(resources), Toast.LENGTH_SHORT).show() }
}
```
Always take the resources from `LocalResources.current`, never from `context.resources`: only `LocalResources` follows the app language.

`UiText.Plural` is shown the same way, with `asString`. By default, the number is also the only value for the placeholders. If the text has other values, pass them all, in order: `UiText.Plural(R.plurals.uploadPicturesSummary, count, listOf(name, count))`.

> ⚠️ **`Dynamic` is only for user data that is the whole text** (a name, a nickname, a caption). If the data sits inside a sentence, the sentence is app text: use `Resource` with the data as a value. Writing `UiText.Dynamic("Some text")` is just hardcoded English in disguise.

| Text to show | Correct | Wrong |
|---|---|---|
| A name alone: "Mamie Jo" | `UiText.Dynamic(name)` | - |
| Fixed app text: "Anonymous" | `UiText.Resource(R.string.anonymous)` | `UiText.Dynamic("Anonymous")` |
| A number with a word: "3 characters" | `UiText.Plural(R.plurals.key, count)` | `UiText.Resource(R.string.key, listOf(count))` |
| A name in a sentence: "Welcome, Mamie Jo" | `UiText.Resource(R.string.caregiverChoiceWelcome, listOf(name))` | `UiText.Dynamic("Welcome, $name")` |

**Errors:** an exception's message (`e.message`) comes from the code or the server and is in English. Never show it to the user. The ViewModel looks at the *type* of error and picks a key (`R.string.createProfileErrorOffline`). The exception's message stays for the logs.

**Tests:** never look for an English text in a test (`onNodeWithText("Create a new care circle")`), it breaks as soon as the text or the language changes. Use the test tag or `context.getString(R.string.key)`. In ViewModel tests, compare the key or the `UiText`: `assertEquals(R.string.createProfileErrorOffline, state.errorRes)`. To check the French version, Robolectric can run a test in French with `@Config(qualifiers = "fr")`.

## PR review checklist

> This is our check list ! A quick look to be sur everythings is in order before the Pull Request or during the review.
### Theme and style
- [ ] No hard-coded colors; colors come from `MaterialTheme.colorScheme` or `Color.kt`
- [ ] Container color and content color are a matching pair ( ex: `primary` with `onPrimary`)
- [ ] No new color added to `Color.kt`, or a justification is given
- [ ] Text uses `MaterialTheme.typography` styles only (no direct font sizes)
- [ ] The text category fits the role (title, body, label, headline); patient screens use medium/large body

### Text and translation
- [ ] No user-visible text in Kotlin (labels, messages, errors, `contentDescription`); it comes from `strings.xml`
- [ ] Every new key is in `values/strings.xml` **and** `values-fr/strings.xml`, under the screen's comment
- [ ] Sentences with data use placeholders (`%1$s`), not `+` or `"$name ..."`
- [ ] A number followed by a word that changes with it uses a `<plurals>` (`pluralStringResource` or `UiText.Plural`)
- [ ] ViewModels expose a `@StringRes Int` or a `UiText`, never a `String` of app text
- [ ] `UiText.Dynamic` only holds user data (a name, a caption), never app text
- [ ] No `e.message` shown to the user
- [ ] Tests don't search for English text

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
- [ ] Test tags: `object NameOfTheScreenTestTags { const val TEST_TAG_NAME = "Name_of_the_screen_test_tag_name" }`; helper functions have their own tag
- [ ] If a UI `Name` file have one associated test file, name it `NameTest`. 
If it has separate UI test and unit test, name them `NameAndroidTest` and `NameTest` respectively
- [ ] The file is in the right folder (authentication / onboarding / caregiver / patient)

### Navigation and content decisions
- [ ] No top bar on `TopLevelDestination` screens; sign-out only in Parameters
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
| `Text("` , `text = "` , `contentDescription = "` | Hardcoded text; should be `stringResource(...)` |
| `const val .* = "` in a screen or ViewModel | Possibly a text constant; test tags are fine |
| `UiText.Dynamic("` | App text hidden in `Dynamic` |
| `%1$d ` followed by a word in `strings.xml` | Should probably be a `<plurals>` |
| `e.message`, `.message}` | Exception message shown to the user? |
| `onNodeWithText("` in tests | Test relies on English text |

### Good to know

- In `@Preview`, the top bar is purple. This is normal. You can run the preview through the emulator. 

- Not every file will use the theme colors perfectly. Use the theme as much as possible, especially for background and primary.
