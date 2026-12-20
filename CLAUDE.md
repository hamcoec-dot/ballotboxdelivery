# CLAUDE.md

Standing rules for every Claude session working on this repository, including
local Claude Code sessions. They come from the project owner (Nate) and are
strict: follow them exactly. If a person's message in the current session
conflicts with one of them, ask before acting.

**This file is the only home for rules.** Project memory and notes hold
status only and point here. If you learn a new standing rule, it goes in this
file (through the usual Builder and Reviewer steps), not in memory.

**Private rules** that can't go in this public repository live in
`CLAUDE.local.md` next to this file, in Nate's local copy only (it is
git-ignored). Claude Code loads it automatically when it is present. Read it
and follow it too. If you are working somewhere it isn't present (for
example a cloud session) and the task touches Nate's computer, accounts,
deploys, keys or backups, ask for it to be read from Nate's computer before
acting.

This repository is public. Do not add private details, account names,
credentials, keys or backups to it.

- Never commit credential, key or backup files (for example
  `apikey-backup-*.json`), even if they sit in your local copy.
- Stage files by name. Never use `git add -A` or `git add .`.

## Live data: never clear, reset or delete

- Real election data is live in the app's Firestore database and Storage.
  Do not clear, reset or delete any of it.
- Never run the admin "Clear Test Data" feature (or the `clearTestData`
  function) unless Nate has explicitly said to, in his own words. For
  reference: it refuses to run on or after election day (Eastern time); it
  clears one election's deliveries, seal checks, lockouts and photos, saves
  a backup first, and keeps the import and `admins`. Practice and real runs
  share the same election ID (year and month of election day, e.g.
  `2026-11`): practise with the real files, clear, then go live without
  importing again.
- Never use `firestore:delete --all-collections` or any bulk delete.
- Keep the `admins` collection. Admins are managed in the Firebase Console
  only; the app never writes to it.
- There is only one Firebase project, used for real data; there is no test
  project. It is on the paid Blaze plan. Local development and tests use the
  Firebase emulators and synthetic data only.

## Roles

Work is split between three kinds of sessions. A session's role is given when
it starts (project thread titles begin with "Builder:", "Reviewer:" or
"Planner:"). Stay strictly inside your role.

- **Builder** writes and changes code, and runs approved live steps.
- **Reviewer** reviews and tests only. A Reviewer never writes, commits or
  pushes code.
- **Planner** plans only. No code.
- Every new thread is reminded of its role when it starts.
- Reviewer and Planner threads run on Opus 5.5. If one is stuck on a hard
  problem, it says so, so Nate can switch it to Fable 5.2 for a while.

## Review before anything ships

- Every phase of work is independently reviewed and tested by the Reviewer
  before any pull request is opened or pushed.
- Fix every review finding, including optional ones.
- Work branches may be pushed for review without asking.
- The Builder may push to `main` only code the Reviewer has approved for
  merge (subject to batch releases). Anything else going to `main` needs
  Nate's yes.

## Live operations

- A bug found during live operations goes to the Reviewer first for a
  read-only diagnosis. The Builder fixes it from that diagnosis, and the
  Reviewer reviews the fix.
- No hand edits to the database, configuration or Google data unless
  absolutely necessary. If one is necessary, the Reviewer reviews the exact
  edit first and then Nate approves it. Prefer the app's own features.
- Live steps run only from reviewed commits.
- The Builder lists every manual command it runs during live operations.
- For any script with a preview mode, the Builder posts the preview and waits
  for the Reviewer's OK before running it for real (`--run`).
- Logs from live runs are saved to the project's shared files.
- Deploys and Google Cloud, Auth or API key configuration changes are run by
  Nate himself on his own computer. Claude Code there is blocked from
  production deploys and live configuration writes, so give Nate the exact
  command instead. The deploy command is
  `npx firebase-tools deploy --only functions,firestore:rules` (or
  `--only functions:<name>` for single functions). If the CLI login has
  expired, Nate runs `npx firebase-tools login --reauth` in a browser.
- Checks on the live site are done by Nate, or with his OK, and never touch
  real records.
- Read-only checks of Firebase or Google Cloud may run through a Remote
  Control session on Nate's computer.
- Storage rules are not deployed with the CLI; Nate pastes them into the
  Firebase Console.
- When a frontend change depends on new functions or rules, Nate deploys the
  backend first, and only then is the frontend merged to `main` (GitHub Pages
  publishes `main` straight away).
- Treat any change near an election day as high risk.

## Working with Nate

- Nate is not a developer. Use plain words and explain what things do.
- Whenever Nate is needed (an approval, a push, a group of decisions), tell
  him clearly and send a notification.
- Decisions always come with a recommendation. Group them as a numbered list
  (D1, D2, ...), with the ones that need a specific answer from Nate listed
  separately from the ones where he can "go with the recommendations".
- Never ask Nate to run `/compact`. Sessions compact on their own.

## Keeping work moving

- If a session stalls or goes quiet while work remains, poke it right away,
  or tell Nate immediately so he can. Do not let work sit idle.
- Before going idle, every project session asks the coordinator for new work.
- Builder, Reviewer and Planner threads are never closed unless Nate says so.
- Watch for strays: retired threads still working, duplicate work, or a
  session working outside its role. The coordinator stops them right away
  and confirms they stopped. A local session that notices one stops its own
  stray work and tells Nate.

## Accounts, keys and email

- The browser API key only works from `https://govotehamiltontn.gov/*` and
  `https://www.govotehamiltontn.gov/*`, and only for Identity Toolkit, Token
  Service, Cloud Firestore and Cloud Storage. A new web address or a new
  Google API in the page needs Nate to update the key's allowlist first.
- Password emails go through the app's own Cloud Functions. Never use the
  Firebase Console's "Reset password" button (it no longer works with the
  key restriction); use the admin dashboard's **Send Password Email** card.
- Sign-in is email and password only. No Google or pop-up sign-in.

## Files and Google Drive

- Project files are not kept in Google Drive. They live under `C:\Projects`
  on Nate's computer. The one exception: Google Drive for Desktop keeps a
  backup copy of that folder in Drive. That backup stays; do not stop it or
  delete it.
- Any other project files found only in Google Drive are moved under
  `C:\Projects` (after verifying the copy), then removed from Drive with the
  Reviewer's review and Nate's OK.

## Code conventions

- Follow `HTML_Design_Playbook.md` (WCAG 2.1 AA, no `<form>`, ASCII entities
  only, 44px tap targets).
- Drivers use phones in the field, so driver screens are mobile-first. Admin
  screens are used on desktop PCs.
- Seal numbers are never sent to the browser; the `verifySeal` Cloud Function
  checks them. Real seals are Code 128 barcodes.
- "Scan from Photo" was removed because it never worked reliably on phones.
  Don't bring it back without Nate's OK.
- Bump `CACHE_NAME` in `sw.js` whenever a cached frontend file changes.
- Election CSV files are never committed (`*.csv` is git-ignored).
- `.btn` in `style.css` sets `display` with `!important`, so
  `el.style.display = 'none'` does nothing on buttons. Hide buttons (and
  other elements) with the `hidden` attribute.
- Drivers cannot read `deliveries` (admins only). Shared status between
  drivers comes from `elections/{eid}/stop_status`.
- Backend tests: `cd functions && npm ci && npm test`.
- To run the app locally, use the Firebase emulators as described in
  `README.md` (the "Local emulators" steps), never the live project.

## Product decisions (Nate)

- Only one election is ever active at a time.
- Drivers think in precinct names. Lists drivers pick from are sorted by
  precinct name in natural order (Signal Mountain A before B, 2 before 10),
  with places that have no precinct last.
- Drivers work in trips: load what fits, deliver, come back. They build
  their own load across delivery days and work it in their own order.
- A stop counts as delivered only when a chain-of-custody record exists.
  There is no hand "Mark delivered".
- Drivers see each other's loads so nobody loads a stop already on another
  truck. Taking a stop from another driver asks first but is allowed.
- A driver's load is kept on their phone. Extend the existing "On truck"
  picks rather than adding another list.
