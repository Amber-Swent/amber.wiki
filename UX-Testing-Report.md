# UX Testing Report — Weeks 5–6

> [!NOTE]
> **Scope:** user tests of 5 November, and a big user test on the 12 November build.<br>
> **Last updated:** 12 November 2026

## At a glance

**77 issues** in total: 48 from the 5 November tests and 29 new ones from 12 November. Of the 48, **6 are fixed** and **14 are still present**.

> [!IMPORTANT]
> **Fix first:** the five P0 issues. They lose photos or leave people stuck.
>
> 1. Signing out doesn’t warn about unsent photos.
> 2. The next user on the phone inherits them.
> 3. A photo is lost if the new circle’s storage isn’t ready.
> 4. A caregiver without a circle is stuck on an empty Home.
> 5. A patient whose code fails is stuck on Home.

| | Week 5 | New on 12 Nov |
|---|:---:|:---:|
| **P0** · data loss or blocking | 12 | 0 |
| **P1** · confusing flow or missing feature | 29 | 14 |
| **P2** · polish, wording, layout | 14 | 15 |

Week 5 issues on the 12 November build: 6 fixed · 2 partly fixed · 2 not seen · **14 still present** · 24 not re-tested.

---

## Sessions

| | 5 November, 18h | 5 November, 23h | 12 November, 11h |
|---|---|---|---|
| **Type** | Short session | Short session | **Main session** |
| **Build** | APK of 5 Nov, 18h | APK of 5 Nov, 23h | APK built from `main` (PR #391) |
| **Testers** | Friends of Lou-Anne and Camille | A friend of Neha | Neha’s dad (caregiver) and a friend of Neha (patient) |
| **Roles** | Caregiver and patient | Caregiver and patient | Caregiver and patient |
| **Conditions** | Normal use | Normal use, offline | Light and dark mode, offline, French, large text, rotation, real voice recording |
| **Recording** | — | — | No video (testers declined) |

---

## Issues by screen

Click a screen to open its list. Open issues come first. **N** numbers are new on 12 November; <b>18h</b> and <b>23h</b> are the two 5 November builds.

<details>
<summary><b>Sign-in, profile and account</b> — 12 issues · 4 P0 · 1 still present · 5 new</summary>

| | Issue | Status | Fix |
|:---:|---|---|---|
| **P0** | No warning about unsent photos when signing out; they stay on the phone<br><sub>23h, 12 Nov</sub> | **Still present** | Warn “You have N items not sent yet” with **Send now** / **Sign out anyway**, then clear the outbox and cache. |
| **P0** | The next user on the same phone inherits the unsent photos, which then fail<br><sub>23h</sub> | Not re-tested | Tag outbox items with user and circle ID; clear on sign-out, ignore other users’ items. |
| **P0** | A caregiver who closes the app before creating a circle lands on an empty Home with no way out<br><sub>23h</sub> | Not re-tested | On start, open Caregiver choice if the caregiver has no circle. |
| **P0** | A patient whose code fails (e.g. circle already has a patient) is stuck on Home<br><sub>23h</sub> | Not re-tested | Stay on the code screen with the reason and **Try another code**. |
| **P1** | N6 · Sign-in offline fails with no message<br><sub>12 Nov</sub> | **New** | Show “You’re offline. Connect to sign in.” |
| **P1** | N10 · Delete account is one tap, then an unexplained Google account chooser; no “deleted” message<br><sub>12 Nov</sub> | **New** | Red button and confirm dialog, “Confirm with Google” first, “Account deleted” after. |
| **P1** | N11 · The last caregiver can delete their account and strand the patient<br><sub>12 Nov</sub> | **New** | Ask them to invite another caregiver first, or block it. |
| **P1** | After pressing Back, a new role or name is silently ignored<br><sub>23h</sub> | Not re-tested | Re-submit the profile whenever role or name changes. |
| **P1** | No way to delete your account or leave a circle<br><sub>23h</sub> | Partly fixed | Delete account exists; add **Leave circle**. |
| **P2** | N16 · Orange sign-in subtitle is 4.25:1, below the 4.5:1 minimum<br><sub>12 Nov</sub> | **New** | Darken the orange. |
| **P2** | N24 · Create profile: Back says “Sign out”, name not pre-filled, roles unexplained, buttons jump<br><sub>12 Nov</sub> | **New** | “Back”, pre-fill from Google, one line per role, reserve space for errors. |
| **P2** | Create an account: button and text sizes look uneven<br><sub>18h</sub> | Not re-tested | One shared button component and the app’s type scale. |

</details>

<details>
<summary><b>Upload a picture</b> — 19 issues · 1 P0 · 3 still present · 7 new</summary>

| | Issue | Status | Fix |
|:---:|---|---|---|
| **P0** | If the new circle’s storage isn’t ready (up to 30 s), the photo is refused and lost<br><sub>23h</sub> | Not re-tested | Queue it: “Your circle is being set up. Your photo will be sent automatically.” |
| **P1** | Place suggestions are hidden by the keyboard; an unselected place disables Upload with no hint<br><sub>23h, 12 Nov</sub> | **Still present** | Suggestions above the keyboard; hint “Pick a place from the list”. |
| **P1** | No confirmation or preview after uploading<br><sub>18h, 12 Nov</sub> | **Still present** | Show the thumbnail with “Uploaded” or “Will send when you’re online”. |
| **P1** | System Back and Cancel throw away a half-filled form<br><sub>23h, 12 Nov</sub> | **Still present** | Ask “Discard this photo?” with **Keep editing** / **Discard**. |
| **P1** | N1 · No thumbnail of the chosen photo, only “Picture selected”<br><sub>12 Nov</sub> | **New** | Large preview with **Change** / **Remove**. |
| **P1** | N2 · Offline uploads look the same as online ones; no list of what’s waiting<br><sub>12 Nov</sub> | **New** | “Saved, will send when you’re online”; “Waiting to send (N)” on Home. |
| **P1** | N12 · Offline, it says “No one is part of your care circle”<br><sub>12 Nov</sub> | **New** | Cache members; “People will appear when you’re back online”. |
| **P1** | Future dates can be chosen<br><sub>18h</sub> | Not re-tested | Cap the date at today. |
| **P1** | Place shows the address instead of its name (e.g. EPFL)<br><sub>18h</sub> | Not re-tested | Name as the main line, address below. |
| **P1** | Day does nothing while Month is Unknown<br><sub>23h</sub> | Not re-tested | Disable Day with “Choose a month first”. |
| **P1** | “Take a new Picture” does nothing<br><sub>23h</sub> | Fixed | Camera works. |
| **P1** | “Upload Audio” and “Upload Text” do nothing<br><sub>23h</sub> | Fixed | Audio works; Upload Text was removed. |
| **P1** | Photo and description lost if Android closes the app in the background<br><sub>23h</sub> | Fixed | The form’s saved state keeps them (since 31 Oct). Confirm with *Don’t keep activities*. |
| **P2** | N21 · Date picker: no label, defaults to this year, 100-row year wheel, no “Unknown year”<br><sub>12 Nov</sub> | **New** | “When was this?”, default Unknown, type the year or jump by decade. |
| **P2** | N22 · “Another place” unclear; the 38 dp “+” is read as “plus”; selected chips only turn pale<br><sub>12 Nov</sub> | **New** | “Search for a place”, 48 dp “Add a person”, checkmark on selected chips. |
| **P2** | N23 · Nothing marks Description as required<br><sub>12 Nov</sub> | **New** | “Description (required)”. |
| **P2** | N26 · Landscape: only one field fits between header and button<br><sub>12 Nov</sub> | **New** | Let the header and button scroll with the form. |
| **P2** | With the keyboard open, the page scrolls under the status bar<br><sub>23h</sub> | Not re-tested | IME padding together with status-bar insets. |
| **P2** | A trailing blank line is saved with the description<br><sub>23h</sub> | Not re-tested | Trim before saving. |

</details>

<details>
<summary><b>Record audio</b> — 4 issues · 4 new</summary>

| | Issue | Status | Fix |
|:---:|---|---|---|
| **P1** | N3 · No timer, red dot or level while recording<br><sub>12 Nov</sub> | **New** | Red dot, timer and level; show the duration afterwards. |
| **P1** | N4 · After the mic is denied twice, the record button does nothing<br><sub>12 Nov</sub> | **New** | Explain why; offer **Open settings**. |
| **P1** | N5 · The trash button deletes a recording with no confirmation<br><sub>12 Nov</sub> | **New** | Confirm, or offer **Undo**. |
| **P2** | N29 · Same square icon for stop recording and stop listening; no duration<br><sub>12 Nov</sub> | **New** | Pause icon while playing; show the duration. |

</details>

<details>
<summary><b>Invitations and care circles</b> — 14 issues · 3 still present · 1 new</summary>

| | Issue | Status | Fix |
|:---:|---|---|---|
| **P1** | Create Invitation colours are off in dark mode (black on teal, 2.51:1)<br><sub>18h, 12 Nov</sub> | **Still present** | Theme tokens instead of hard-coded colours. |
| **P1** | No confirmation of which circle you joined<br><sub>23h, 12 Nov</sub> | **Still present** | “You joined *circle*, managed by *caregiver*”. |
| **P1** | The code can’t be copied or shared, though the text says “invite link”<br><sub>23h, 12 Nov</sub> | **Still present** | **Copy** and **Share** buttons; say “invite code”. |
| **P1** | A second linked circle is hidden off-screen until you swipe<br><sub>18h, 23h</sub> | Not re-tested | Vertical list or a visible circle selector. |
| **P1** | Second code says “already in a care circle” when it means “this circle”<br><sub>18h, 23h</sub> | Not re-tested | “You’re already in this circle”. |
| **P1** | Offline, Enter Invitation says “Couldn’t redeem”<br><sub>23h</sub> | Not re-tested | “You’re offline. Try again when connected.” |
| **P1** | Offline, the code list looks empty for 10–30 s<br><sub>23h</sub> | Not re-tested | Loader and cached list. |
| **P1** | Lowercase codes aren’t accepted<br><sub>18h</sub> | Not re-tested | Uppercase automatically; caps keyboard. |
| **P1** | Offline, Create Invitation greys out with no message for a minute<br><sub>23h</sub> | Fixed | Inline “Network error” straight away. |
| **P2** | N18 · “Click the left button”, “active 30 days after its creation”, error-red box, US dates<br><sub>12 Nov</sub> | **New** | “Tap Create invitation to get a code”, “Valid for 30 days”, neutral border, local dates. |
| **P2** | Long circle names are cut mid-word<br><sub>23h</sub> | Not re-tested | One line with “…”. |
| **P2** | With large text, the code list wraps badly<br><sub>23h</sub> | Not re-tested | One card per code, monospace. |
| **P2** | A circle with no members still exists<br><sub>18h</sub> | Not re-tested | Delete circles once empty, and document it. |
| **P2** | The page is titled “Parameters”<br><sub>23h</sub> | Fixed | Now “Create Invitation”. |

</details>

<details>
<summary><b>Patient: Home, pictures and audio</b> — 12 issues · 3 still present · 6 new</summary>

| | Issue | Status | Fix |
|:---:|---|---|---|
| **P1** | Pictures can’t be zoomed<br><sub>18h, 12 Nov</sub> | **Still present** | Tap for full screen; pinch and double-tap to zoom. |
| **P1** | “See Texts” does nothing<br><sub>23h, 12 Nov</sub> | **Still present** | Remove it until text memories exist. |
| **P1** | N7 · Descriptions hidden behind “show infos”; recordings have no titles<br><sub>12 Nov</sub> | **New** | Show descriptions and titles by default. |
| **P1** | N8 · Home only says “Hello Arthur!”, with no way to memories and no date<br><sub>12 Nov</sub> | **New** | Big **Look at your memories** button, today’s date, latest memory. |
| **P1** | N9 · Audio keeps playing in the background with no way to stop it<br><sub>12 Nov</sub> | **New** | Pause in the background, or a media notification. |
| **P1** | N14 · Offline, the audio list spun for about 40 s<br><sub>12 Nov</sub> | **New** | Show the cached list straight away. |
| **P1** | Offline, unopened photos show only a small retry icon<br><sub>23h</sub> | Not re-tested | “This photo will load when you’re back online.” |
| **P1** | Description, people, place and date aren’t shown<br><sub>23h</sub> | Fixed | Shown, but behind “show infos” (N7). |
| **P2** | No margin around photos<br><sub>18h, 12 Nov</sub> | **Still present** | 8–16 dp margin. |
| **P2** | N19 · A person added as “Granny” shows as “Rose”<br><sub>12 Nov</sub> | **New** | Show the caregiver’s nickname. |
| **P2** | N28 · Back labelled “Cancel”; “show infos” wording<br><sub>12 Nov</sub> | **New** | “Back”; “Show details”. |
| **P2** | Landscape: photo squeezed into a thin strip and cropped<br><sub>23h</sub> | Not re-tested | Fit the photo without cropping. |

</details>

<details>
<summary><b>Caregiver Home and navigation</b> — 11 issues · 4 still present · 2 new</summary>

| | Issue | Status | Fix |
|:---:|---|---|---|
| **P1** | No way to see, edit or delete uploaded photos<br><sub>23h, 12 Nov</sub> | **Still present** | A **My uploads** list with edit and delete. |
| **P1** | Home doesn’t show the circle’s name<br><sub>23h, 12 Nov</sub> | **Still present** | Circle name in the top bar. |
| **P1** | Back replays every bottom-bar tab visited<br><sub>23h</sub> | Not re-tested | Pop up to Home, single top. |
| **P1** | “Create new caregiver” screen has no Back button<br><sub>18h</sub> | Not re-tested | Top-bar Back arrow (screen to identify). |
| **P1** | The caregiver’s name is hard to find<br><sub>18h</sub> | Partly fixed | Photos say “Added by …”; also list caregivers in a circle header. |
| **P2** | Tapping the word “Cancel” does nothing, only the arrow<br><sub>23h, 12 Nov</sub> | **Still present** | One tappable button. |
| **P2** | Hard to tell which tab is selected<br><sub>23h, 12 Nov</sub> | **Still present** | Filled icon, label and highlight. |
| **P2** | N15 · Bottom bar has no labels; inactive icons are 1.83:1<br><sub>12 Nov</sub> | **New** | Labels; at least 3:1. |
| **P2** | N27 · Home is nearly empty and a toast repeats the screen text<br><sub>12 Nov</sub> | **New** | A next-step card and recent uploads; drop the toast. |
| **P2** | Parameters / See Medias title overlaps the clock<br><sub>23h</sub> | Not seen | Keep checking edge-to-edge insets. |
| **P2** | Caregiver choice logo overlaps the status bar<br><sub>23h</sub> | Not seen | — |

</details>

<details>
<summary><b>Across the app</b> — 5 issues · 4 new</summary>

| | Issue | Status | Fix |
|:---:|---|---|---|
| **P1** | N13 · Errors are 2-second toasts and easy to miss<br><sub>12 Nov</sub> | **New** | Inline messages or snackbars that stay. |
| **P2** | N17 · Mixed words: Setting / Parameters, Medias, invite link / code<br><sub>12 Nov</sub> | **New** | One word list: Settings, Memories, Invite code, Care circle. |
| **P2** | N20 · Dates differ: “02/02/2026” on one photo, “1987” on another<br><sub>12 Nov</sub> | **New** | “2 February 2026”, “February 1987”, “1987”. |
| **P2** | N25 · Dark mode: enabled and disabled buttons look the same; labels hit field borders<br><sub>12 Nov</sub> | **New** | Distinct disabled style; fix the overlap. |
| **P2** | Text fields don’t start with a capital letter<br><sub>18h</sub> | Not re-tested | Capitalise words for names, sentences for descriptions. |

</details>

---

## What worked well

- **Offline outbox:** a photo uploaded offline was sent when the phone reconnected.
- **Offline browsing:** the patient could see cached photos and play recordings in airplane mode.
- **The upload form survives** rotation and light/dark switches.
- **Large text** at 1.3× reflows without clipping.
- **French** is complete, with localised dates.
- **Dark mode contrast** is 5:1 to 8:1 everywhere except Create Invitation.
- **Invitation codes** have clear errors and skip 0/O and 1/I.
- **Patient audio player:** timer, pause, one clip at a time.
- **Delete account** explains what is deleted and warns the last caregiver.
- **Choosing a new photo** correctly replaces the previous one.

## What we won't do

- **Clickable Terms of Service:** we have no terms yet, so remove the “By signing in, you agree…” line until they exist.
- **Codes mixing 0/O and 1/I:** already handled.

## Next steps

1. Fix the five P0 issues before the next test build.
2. Re-test the 24 “Not re-tested” issues on that build.
3. Give every session the same task list: sign in, create a circle, invite the patient, upload a photo, record a voice memo, browse as the patient. Note each tester’s role and whether they finished each task.
4. Test in light mode, dark mode, large text and offline every time.
5. Recruit at least one older adult and one family caregiver.
