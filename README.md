# SecureFiles

A browser-based file management interface: sign-in with a simulated second factor, a per-user dashboard, upload with drag-and-drop, search and filtering, sharing, encryption, favourites and trash recovery. Written in HTML, CSS and vanilla JavaScript, with no framework and no build step.

## Why it exists

The interesting part of a file product is the state, not the styling: which user is signed in, which files belong to them, what is shared, what is encrypted, what is in the trash, and what each of those states does to the interface. I built this to write that logic directly against the DOM, without a framework or a component library doing the state handling for me.

Every screen transition goes through one function (`showPage`), every file operation goes through one event delegate (`handleFileAction`), and all data reads come from a single object at the top of `app.js`. That structure is what makes it possible to swap the mock data layer for an API without touching the view code.

## What it does

**Authentication**
- Sign-in and sign-up forms with inline field validation: required username, password of at least 8 characters, matching confirmation, duplicate username check, and per-field error messages that clear on retry.
- Sign-in is followed by a second step: a six-digit code is generated for that session, written to the browser console, and checked against the value entered in a modal.
- Sign-out returns to the auth page and clears the session user.

**Files**
- Dashboard with counts for total files, shared files, recent files and encrypted files, plus a recent-files list.
- Files page with search by name, filter by type (documents, images, encrypted, shared) and sort by date, name or size.
- Upload modal that accepts drag-and-drop or a file picker, lists the selected files with per-type icons and formatted sizes, and lets you remove individual files before committing.
- Per-file actions: preview, share, favourite, encrypt, download, delete to trash, and restore or permanently remove from trash.
- Sharing modal that grants a named person view or edit access to a file.
- Encryption prompt that requires the password again before a download is released.
- Dark-mode toggle, toast notifications for every action, and a responsive layout that collapses to a mobile header and sidebar.

## Stack

| Layer | What it is |
| --- | --- |
| Markup | `index.html`, single page with view containers |
| Styles | `styles.css`, plus `notification.css` for the toast system |
| Logic | `app.js`, roughly 1,700 lines of vanilla JavaScript |
| Icons | Font Awesome |

## Running it

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

Demo account: `johndoe` / `password123`. The second-factor code appears in the browser console after sign-in.

## What is real and what is not

Being precise about this matters, because the interface is complete and the backend is not.

**Real:** all of the interaction logic above, the validation rules, the filtering and sorting, the per-user file ownership checks, the trash and restore flow, the upload preview, and the responsive layout.

**Not real:**

- There is no server. Users, files and share permissions are objects in `app.js`, and nothing is persisted, so a page reload returns to the seeded demo data.
- Passwords are compared as plain strings in that in-memory data. The six-digit code is generated in the browser and printed to the console. Both exist to drive the screens; neither is authentication.
- "Encryption" sets a flag and stores the password on the file record, then asks for it before download. No bytes are encrypted.
- Downloads generate a placeholder text file rather than returning an uploaded file, because nothing is stored.
- Share access is recorded on the file record and shown in the interface. No email or link is sent.
- `securefiles_final_v2.zip` is an earlier export of the same files, kept in the repo by accident.

## What I would do next

- Move the data layer behind an API (Node and Express with MongoDB), keeping the same object shape so the view code changes in one place.
- Hash passwords with bcrypt, issue JWT sessions, and implement the second factor properly with TOTP instead of a console code.
- Store files server-side with signed upload and download URLs, and encrypt at rest rather than flagging a record.
- Add tests around the state transitions, since most of the logic is pure functions over the file list.
- Split `app.js` into modules: auth, files, upload, ui.
