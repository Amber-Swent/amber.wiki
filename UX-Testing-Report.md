# UX Testing Report — Weeks 5–6

> [!NOTE]
> **Scope:** user tests of 5 November, and an AI-assisted review of the 12 November build on an Android emulator (not a user session).<br>
> **Last updated:** 12 November 2026

**Contents**

1. [Summary](#summary)
2. [Week 5 findings, re-prioritised](#week-5-findings-re-prioritised)
3. [New findings from the 12 November review](#new-findings-from-the-12-november-review)
4. [What worked well](#what-worked-well)
5. [What we won't do](#what-we-wont-do)
6. [Next steps](#next-steps)

---

## Summary

The two user sessions on 5 November produced **48 distinct issues** (49 noted, one duplicate merged). A review of the 12 November build re-checked them and found **29 new issues**.

> [!IMPORTANT]
> The most urgent problems are **data loss and dead ends**: unsent photos survive sign-out, photos are lost when a new circle's storage isn't ready, and caregivers or patients can end up on a Home screen with no circle and no way out.

| Priority | Meaning | Week 5 issues | New on 12 Nov |
|:---:|---|:---:|:---:|
| **P0** | Data loss, privacy or blocking | 5 | 0 |
| **P1** | Confusing flow or missing core feature | 29 | 14 |
| **P2** | Visual polish, wording and layout | 14 | 15 |
| | **Total** | **48** | **29** |

#### Status of the Week 5 issues in the 12 November build

| Fixed | Partly fixed | Not seen | Still present | Not re-tested |
|:---:|:---:|:---:|:---:|:---:|
| 6 | 2 | 2 | 14 | 24 |

<sub>"Seen in" names the session where an issue appeared: <b>18h</b> and <b>23h</b> are the two 5 November builds, <b>12 Nov</b> is the review.</sub>

---

## Week 5 findings, re-prioritised

> [!NOTE]
> **Changes from the first version:** location and dark-mode colours moved from P0 to P1 (annoying but not data loss); the two "no circle" dead ends moved into P0; the 13 issues that were missing from the tables are now included; the duplicate location item in P2 was merged.

### P0 – Data loss, privacy and blocking

| Issue | Seen in | 12 Nov status | Recommended solution |
|---|---|---|---|
| **Sign out:** no warning about unsent photos, which stay on the phone | 23h, 12 Nov | **Still present** | Before signing out, show "You have N items not sent yet" with **Send now** / **Sign out anyway**. Then clear the outbox and media cache. |
| **Sign out:** the next user on the same phone inherits unsent photos, which then fail to send | 23h | Not re-tested | Tag every outbox item with the user ID and circle ID. Clear the outbox on sign-out and ignore other users' items on sign-in. |
| **UploadPicture:** if the circle's storage isn't ready (up to 30 s), the upload is refused with a technical toast and the photo is lost | 23h | Not re-tested | Queue the photo and send it once storage is ready: "Your circle is being set up. Your photo will be sent automatically." |
| **Caregiver:** closing the app before creating a circle leads to a Home with no circle and no way to create one | 23h | Not re-tested | On start, if a caregiver has no circle, open Caregiver choice instead of Home. |
| **Patient:** if joining fails (e.g. the circle already has a patient), they're stuck on Home and can only sign out | 23h | Not re-tested | Keep the patient on the code screen with the reason and a **Try another code** action. Never route to an empty Home. |

### P1 – Confusing flow or missing core feature

| Issue | Seen in | 12 Nov status | Recommended solution |
|---|---|---|---|
| **Location:** suggestions sit under the field and the keyboard hides them; a typed but unselected place disables Upload with no hint | 23h, 12 Nov | **Still present** | Show suggestions right under the field, above the keyboard. If text is typed but nothing chosen, show "Pick a place from the list". |
| **CreateInvitation:** colours are off in dark theme (black text on teal, 2.51:1) | 18h, 12 Nov | **Still present** | Replace hard-coded colours with theme tokens. Check every screen in dark mode before each build. |
| **UploadPicture:** "Take a new Picture" does nothing | 23h | Fixed | Camera capture works in the 12 Nov build. |
| **Upload:** "Upload Audio" and "Upload Text" do nothing | 23h | Fixed | Audio upload works; Upload Text was removed from the menu. |
| **See Medias:** "See Texts" does nothing | 23h, 12 Nov | **Still present** | Remove the button until text memories exist. |
| **See Pictures:** description, people, place and date aren't shown to the patient | 23h | Fixed | Now shown, but hidden behind "show infos" (see N7). |
| **Parameters:** no way to delete your account or leave a circle | 23h | Partly fixed | Delete account exists. Add **Leave circle**. |
| **See Pictures:** cannot zoom | 18h, 12 Nov | **Still present** | Tap to open full screen; pinch and double-tap to zoom. |
| **Caregiver Home:** no way to see, edit or delete uploaded photos | 23h, 12 Nov | **Still present** | Add a **My uploads** list with edit and delete (delete asks for confirmation). |
| **UploadPicture:** no preview of what was uploaded | 18h, 12 Nov | **Still present** | After upload, show the thumbnail with "Uploaded" or "Will send when you're online". (12 Nov: no confirmation at all.) |
| **UploadPicture:** system Back (and Cancel) throws away a half-filled form | 23h, 12 Nov | **Still present** | If the form has changes, ask "Discard this photo?" with **Keep editing** / **Discard**. |
| **UploadPicture:** if Android closes the app in the background, the chosen photo and description are lost | 23h | Fixed | Already built: the form's saved state keeps the photo, description, date, people and place (since 31 Oct). Rotation keeps them (12 Nov). Still to confirm on a device with *Don't keep activities* on. |
| **Create an account:** after pressing Back, choosing a different role or editing the name is silently ignored | 23h | Not re-tested | Re-submit the profile whenever the role or name changes. |
| **Select date:** future dates can be chosen | 18h | Not re-tested | Cap the date picker at today. |
| **Location:** shows the address instead of the place name (e.g. EPFL) | 18h | Not re-tested | Save the place name as the main line, the address as a secondary line. |
| **Two care circles linked**, but the second is hidden off-screen until you swipe | 18h, 23h | Not re-tested | Show circles in a vertical list or a visible circle selector. |
| **Second circle code:** "already in a care circle" when it means "already in this circle" | 18h, 23h | Not re-tested | Separate the two backend errors and show "You're already in this circle". |
| **EnterInvitation:** no confirmation of which circle you joined | 23h, 12 Nov | **Still present** | Success screen: "You joined *circle name*, managed by *caregiver name*". |
| **Home:** doesn't show the circle's name | 23h, 12 Nov | **Still present** | Show the circle name in the Home top bar. |
| **Caregiver's name** missing or impossible to find | 18h | Partly fixed | Each photo now says "Added by …". Also show the caregivers in a circle header. |
| **CreateInvitation:** code can't be copied or shared, though the text says "invite link" | 23h, 12 Nov | **Still present** | Add **Copy** and **Share** buttons. Say "invite code" everywhere. |
| **CreateInvitation offline:** button greys out with no message for about a minute | 23h | Fixed | 12 Nov shows an inline "Network error" straight away. |
| **EnterInvitation offline:** "Couldn't redeem" instead of "You're offline" | 23h | Not re-tested | Map network errors to "You're offline. Try again when connected." |
| **CreateInvitation offline:** code list looks empty for 10–30 s | 23h | Not re-tested | Show a loader and cache the last known list. |
| **See Pictures offline:** unopened photos show only a small retry icon | 23h | Not re-tested | Placeholder: "This photo will load when you're back online." |
| **Bottom bar:** Back replays every tab visited | 23h | Not re-tested | Navigate tabs with pop-up-to-Home and single-top, so Back from any tab goes Home. |
| **Caregiver parameter:** "create new caregiver" screen has no Back button | 18h | Not re-tested | Add a top-bar Back arrow (screen to be identified at the next session). |
| **EnterInvitation:** lowercase codes aren't accepted | 18h | Not re-tested | Uppercase the input automatically and open the keyboard in caps. |
| **Select date:** Day does nothing while Month is Unknown, with no explanation | 23h | Not re-tested | Disable Day with the hint "Choose a month first". |

### P2 – Polish, wording and layout

| Issue | Seen in | 12 Nov status | Recommended solution |
|---|---|---|---|
| **Text fields:** name and other fields don't start with a capital letter | 18h | Not re-tested | Keyboard capitalisation: words for names, sentences for descriptions. |
| **Create an account:** button and text sizes look uneven | 18h | Not re-tested | Use one shared button component and the app's type scale. |
| **See Pictures:** no margin around photos | 18h, 12 Nov | **Still present** | Add an 8–16 dp margin. |
| **See Pictures (landscape):** photo squeezed into a thin strip and cropped | 23h | Not re-tested | Fit the photo to the screen without cropping. |
| **Parameters / See Medias:** title overlaps the status-bar clock | 23h | Not seen | Not seen on 12 Nov; keep checking edge-to-edge insets. |
| **Caregiver choice:** logo overlaps the status bar, Back sits on the gesture bar | 23h | Not seen | Not seen on 12 Nov. |
| **UploadPicture:** with the keyboard open, the page scrolls under the status bar | 23h | Not re-tested | Add keyboard (IME) padding together with the status-bar insets. |
| **CreateInvitation:** long circle name cut mid-word, no "…" | 23h | Not re-tested | One line with an ellipsis, full name on tap. |
| **CreateInvitation:** with large text, the code list wraps and is hard to read | 23h | Not re-tested | One card per code in a monospace font; test at the largest text size. |
| **Top bar:** tapping the word "Cancel" does nothing, only the arrow works | 23h, 12 Nov | **Still present** | Make the arrow and the word one tappable button. |
| **Bottom bar:** hard to tell which tab is selected | 23h, 12 Nov | **Still present** | Filled icon, label and a coloured highlight on the selected tab. |
| **CreateInvitation:** the page is titled "Parameters" | 23h | Fixed | Now titled "Create Invitation". |
| **Description:** an extra blank line at the end is saved with the text | 23h | Not re-tested | Trim the description before saving. |
| **Care circles:** a circle with no members still exists | 18h | Not re-tested | Decide and document: delete circles once they have no members. |

---

## New findings from the 12 November review

### P1 – Confusing flow or missing core feature

| # | Issue | Recommended solution |
|:---:|---|---|
| N1 | **UploadPicture:** no thumbnail of the chosen photo, only "Picture selected"; the caregiver can't check it's the right one | Show the chosen photo as a large preview with **Change** / **Remove**. |
| N2 | **Uploads:** no "Uploaded" message; offline uploads look identical to online ones, with no list of what's waiting | Snackbar "Uploaded" or "Saved, will send when you're online"; "Waiting to send (N)" on Home. |
| N3 | **Upload Audio:** no timer, red dot or live level while recording | Red dot, running timer and live level while recording; show the duration afterwards. |
| N4 | **Upload Audio:** after mic permission is denied twice, the record button does nothing | Explain why the mic is needed; after a permanent denial show **Open settings**. |
| N5 | **Upload Audio:** the trash button deletes a recording with no confirmation or undo | Ask "Delete this recording?" or offer **Undo**. |
| N6 | **Sign-in offline:** fails with no message (the error is treated as a user cancel) | Detect offline and show "You're offline. Connect to sign in." |
| N7 | **Patient:** photo descriptions hidden behind "show infos"; the audio list shows identical players with no titles | Show the description under each photo and as the title of each recording by default. |
| N8 | **Patient Home:** only "Hello Arthur!", with no entry point to memories and no day or date | Large **Look at your memories** button, today's day and date, and the latest memory. |
| N9 | **See Audios:** audio keeps playing when the app is in the background, with no notification to stop it | Pause when the app goes to the background, or show a media notification with **Stop**. |
| N10 | **Delete account:** one tap on an orange button, then an unexplained Google account chooser listing every account; no "deleted" confirmation | Red destructive button and a confirm dialog; say "Confirm with Google" before the chooser; show "Account deleted" after. |
| N11 | **Delete account:** the last caregiver can leave, stranding the patient in a circle nobody manages | Ask the caregiver to invite another caregiver first, or block the deletion. |
| N12 | **UploadPicture offline:** says "No one is part of your care circle", which is wrong | Cache members; offline show "People will appear when you're back online". |
| N13 | **Errors** appear as 2-second toasts (sign-in, upload, create circle) and are easy to miss | Use inline messages or snackbars that stay until dismissed. |
| N14 | **See Audios offline:** first load showed a spinner for about 40 s (next load: 5 s) | Show the cached list immediately and refresh in the background. |

### P2 – Polish, wording and layout

| # | Issue | Recommended solution |
|:---:|---|---|
| N15 | **Bottom bar:** no text labels; inactive icons measure 1.83:1 in light mode | Add labels; inactive icons at least 3:1. |
| N16 | **Sign-in:** orange subtitle measures 4.25:1, below the 4.5:1 minimum | Darken the orange to reach 4.5:1. |
| N17 | **Terminology mix:** "Setting" vs "Parameters", "Medias", "invite link" vs "code", "family / stories / appointments" | One word list: Settings, Memories, Invite code, Care circle. |
| N18 | **CreateInvitation copy:** "Click the left button", "active 30 days after its creation", red box that looks like an error, US dates | "Tap Create invitation to get a code", "Valid for 30 days", neutral border, local date format. |
| N19 | **See Pictures:** a person added as "Granny" shows as "Rose" | Show the nickname the caregiver chose. |
| N20 | **Dates** are inconsistent: "02/02/2026" on one photo, "1987" on another | One format: "2 February 2026", "February 1987", "1987". |
| N21 | **Date picker:** no label, defaults to the current year, 100-row year wheel, no "Unknown year" | Label "When was this?", default Unknown, allow typing the year or jumping by decade. |
| N22 | **People and place controls:** "Another place" is unclear; "+" is about 38 dp and read as "plus"; selected chips only turn pale | "Search for a place"; a 48 dp button labelled "Add a person"; a checkmark on selected chips. |
| N23 | **UploadPicture:** nothing marks Description as required | Label it "Description (required)". |
| N24 | **Create profile:** Back labelled "Sign out", name not pre-filled from Google, roles unexplained, buttons jump when errors clear | "Back"; pre-fill from Google; one line per role; reserve space for error text. |
| N25 | **Dark mode:** enabled and disabled Upload buttons look the same; floating labels collide with field borders | Distinct disabled style; fix the label/border overlap. |
| N26 | **UploadPicture (landscape):** only one field fits between the header and the button | Let the header scroll away and the button scroll with the form. |
| N27 | **Caregiver Home:** nearly empty, "You are with Arthur!", and a toast repeating the on-screen text | A next-step card ("Invite Arthur") and recent uploads; remove the duplicate toast. |
| N28 | **Patient screens:** back button labelled "Cancel"; "show infos" wording | "Back"; "Show details". |
| N29 | **Upload Audio:** same square icon for stop recording and stop listening; no duration shown | Pause icon while playing; show the duration. |

---

## What worked well

- **Offline outbox:** a photo uploaded offline was sent automatically when the phone reconnected *(12 Nov)*.
- **Offline browsing:** the patient could browse cached photos and play recordings after a cold restart in airplane mode *(12 Nov)*.
- **State survives** rotation and light/dark switches on the upload form *(12 Nov)*.
- **Large text** at 1.3× reflows without clipping *(12 Nov)*.
- **French translation** is complete, with localised dates *(12 Nov)*.
- **Dark mode contrast** is 5:1 to 8:1 everywhere except Create Invitation *(12 Nov)*.
- **Invitation codes:** clear error messages, and the alphabet already excludes 0/O and 1/I *(18h, 12 Nov)*.
- **Patient audio player:** timer, pause, and only one clip plays at a time *(12 Nov)*.
- **Delete account** clearly explains what is deleted and warns the last caregiver *(12 Nov)*.
- **Upload:** choosing a new photo correctly replaces the previous one *(18h)*.

---

## What we won't do

| Request | Decision |
|---|---|
| Clickable Terms of Service | We have no terms yet. Instead, **remove** "By signing in, you agree to our Terms of Service and Privacy Policy" until they exist. |
| Codes mixing 0/O and 1/I | Already handled: the alphabet excludes them. |

---

## Next steps

1. **Fix the five P0 issues** before the next test build, starting with sign-out and the storage data loss.
2. **Re-test the 24 "Not re-tested" issues** on the next build.
3. **Use one task list in every session:** sign in, create a circle, invite the patient, upload a photo, record a voice memo, and browse as the patient. Record each tester's role and whether they completed each task.
4. **Run every session** in light mode, dark mode, large text and offline.
5. **Recruit** at least one older adult and one family caregiver for next week.
