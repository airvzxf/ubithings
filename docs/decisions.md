# Decision log

Every product and design decision of UbiThings: what was decided, its
status, when, and where the idea came from. The owner takes every decision.

- **Status:** `adopted`, `rejected` or `pending`.
- **Date:** when the status was set; for a pending decision, when the
  question came up. "Before 2026-10-27" marks the owner's early notes, which
  are undated.
- **Origin:**
  - *Owner*: the owner's own idea.
  - *Exploration*: the idea came up during research and exploratory tests,
    in which several architecture proposals were compared; the owner picked
    or rejected it.
  - *Owner, after exploration*: the owner's own call, made while reviewing
    those proposals.

## Product

| # | Decision | Status | Date | Origin |
|---|----------|--------|------|--------|
| 1 | Rust server, and a light web UI in the phone and desktop browser, with no heavy SPA framework (React, Vue, Angular) | adopted | before 2026-10-27 | Owner |
| 2 | Open source under AGPL-3.0, with no mandatory third-party service and no dependency with an AGPL-incompatible license | adopted | before 2026-10-27 | Owner |
| 3 | Two ways to use it, both first-class: install it yourself (on your own computer with Linux, Windows or macOS, used from the phone on the same network, or on a VPS), or sign up to a hosted service open to users anywhere in the world. This replaces the earlier "a managed service is only an option" | adopted | 2026-12-07 | Owner |
| 4 | The hosted service may be commercial: it charges for the hosting, not for the software | adopted | 2026-12-07 | Owner |
| 5 | No invented numbers: where a figure is needed, write down what has to be measured. No library, crate or standard is named unless it exists today under that exact name | adopted | before 2026-10-27 | Owner |
| 6 | Ideas outside the MVP are explored but labelled as such (see the specification) | adopted | before 2026-10-27 | Owner |
| 7 | Identifiers, keys and URLs in English | adopted | 2026-12-07 | Owner, after exploration |
| 8 | The UI starts in English and becomes multilingual later | adopted | before 2026-10-27 | Owner |
| 9 | Audience: individuals and families, not businesses. A small group (a club, a workshop) may use it, but there are no business features such as stock levels, purchasing or invoicing | adopted | 2026-12-07; decided 2026-12-11 | Owner |
| 50 | An inventory is an entity of its own, not something a person owns: people relate to it as its administrators or members, it can have several of each, and a person can belong to several inventories | adopted | 2026-12-10 | Owner |
| 51 | People are assigned to the inventory and also to its containers and items, with permissions (dad's toolbox). A container or item with no one assigned follows the inventory's roles; that is the normal case. An inventory always keeps at least one administrator: the last one names another or deletes the inventory | adopted | 2026-12-10; decided 2026-12-11 | Owner |
| 56 | An assignment reaches everything inside the container, sub-containers and items; something inside can have its own assignment, which replaces the inherited one | adopted | 2026-12-11 | Owner |
| 57 | In a container or item assigned to someone else, the other members of the inventory can see it, search it and move things in or out, so the inventory keeps saying where everything is; they cannot edit or delete it. Hiding it from them is the `hidden` flag (#42) | adopted | 2026-12-11 | Owner |
| 58 | An administrator of the inventory can always change or remove an assignment, except on a hidden container (#60), so nothing stays locked when its person leaves the inventory or loses their account | adopted | 2026-12-11 | Owner |
| 59 | The data model holds assignments from the first version, so no data has to be migrated later; the screen to assign people comes after the MVP | adopted | 2026-12-11 | Owner |

## Apps and devices

| # | Decision | Status | Date | Origin |
|---|----------|--------|------|--------|
| 10 | Native apps besides the web UI: Android and iOS for phones and tablets, and desktop apps for Linux, macOS and Windows. This replaces the earlier "web now, Android and iOS later" | adopted | 2026-12-07 | Owner |
| 11 | The phone serves everyday use and quick administration on the spot; a tablet or a computer serves sustained, complex administration | adopted | 2026-12-07 | Owner |
| 12 | The MVP is the web UI only, installable and usable offline. The native apps come after it: Android first, then iOS, then the desktop apps, all on the same JSON API (#53). Android goes first because it covers offline use and the camera in a home install without HTTPS (#52), and it registers the labels' scheme (#25). Until it arrives, a home install without HTTPS works in the browser only online and without the camera. How each app is built is #61 | adopted | 2026-12-07; decided 2026-12-11 | Owner |
| 53 | One JSON API serves the web UI and the native apps. The web UI renders its views in the browser with light JavaScript, online and offline, so each view is written once. This replaces the early notes' HTML with HTMX | adopted | 2026-12-10 | Owner, after exploration |
| 61 | How each native app is built, decided when its turn comes (#12); GTK is a candidate for the Linux desktop app | pending | 2026-12-07; split from #12 2026-12-11 | Owner |

## Containers and items

| # | Decision | Status | Date | Origin |
|---|----------|--------|------|--------|
| 13 | The container tree is stored as a parent reference plus a closure table that lists every ancestor of each container. The closure table also travels to the local copy, so a path such as `house → box`, a search and "everything inside" are direct reads offline, and the reach of an assignment (#56) is one lookup. Items stay out of the tree tables: each points to its container. The cost: moving a container rewrites the closure rows of everything inside it | adopted | 2026-12-07; decided 2026-12-11 | Exploration |
| 14 | A container can be marked fixed (a house, a room), and the database then refuses to move it, whether the change comes from the app, the API or an import; to fix a mistake, the mark is removed first. A movable container (a toolbox) can go anywhere. No container can ever go inside itself or inside anything it holds | adopted | before 2026-10-27; decided 2026-12-11 | Owner raised the need; the solution came from exploration |
| 15 | Moving a container moves everything inside it: what is inside stays in its container and travels with it untouched. The move history (#19) records one move, the container's; where a screw was on a given date is rebuilt from the moves of its containers. Whatever enters an assigned container falls under that assignment, unless it has its own (#56) | adopted | before 2026-10-27; decided 2026-12-11 | Owner |
| 16 | Each item has two places: where it should be (its home) and where it is now | adopted | before 2026-10-27 | Owner |
| 17 | Temporary places ("working in the yard") are zones that archive themselves once they have been empty for some days, instead of expiring at a fixed time | adopted | 2026-12-07 | Owner raised the need; the solution came from exploration |
| 18 | Quantity is a numeric value, a unit from an open catalogue and an ordinal level (full, half, empty); fractions are broken down into the proper unit. A fourth field holding the quantity as free text is under consideration: it solves real cases, but converting text to numbers and searching it may be slow | adopted | 2026-12-07 | Exploration |
| 19 | Move history from the MVP: every move of an item or a container is recorded (what moved, from where, to where, who and when) | adopted | before 2026-10-27; decided 2026-12-10 | Owner |
| 54 | Soft delete from the MVP: deleting marks a container or item as deleted instead of removing it, and the mark travels with the sync, which the devices need anyway to learn about a deletion. The trash, a screen to recover what was deleted, and its automatic purge come after the MVP, as with assignments (#59) | adopted | before 2026-10-27; decided 2026-12-11 | Owner, after exploration |
| 55 | A lot split across places (50 screws, 12 chairs) stays outside the MVP: a part that goes elsewhere is registered as another item and added back by hand when it returns, so each item keeps one current place (#16) | adopted | 2026-12-10 | Owner, after exploration |
| 64 | Deleting a container with things inside: the app asks whether to move them elsewhere or to delete the whole branch, which comes back whole if it is recovered (#54). Whatever inside is assigned to someone else is not deleted with the branch (#57): it has to be moved out first | adopted | 2026-12-11 | Owner |
| 67 | A movable container (#14) has a home too, like an item (#16): if the toolbox is in the yard and its home is the garage, the app shows it out of place. The drill inside it is still at home, because its home is the toolbox | adopted | 2026-12-11 | Owner |

## Labels and QR codes

| # | Decision | Status | Date | Origin |
|---|----------|--------|------|--------|
| 20 | The QR code carries only an ID, and the app (web, mobile or desktop) resolves it, so a label keeps working when the server, the domain or the app changes | adopted | before 2026-10-27; confirmed 2026-12-07 | Owner |
| 21 | Every container can have a QR label; an item can have one too | adopted | before 2026-10-27; confirmed 2026-12-10 | Owner |
| 22 | A `#` fragment in QR URLs: it mixes with page anchors, and a browser reload does not always pick it up | rejected | 2026-12-07 | Exploration |
| 23 | The printed label has two blocks: one for people and one for the app (a three-layer variant also came up) | adopted | 2026-12-07 | Exploration |
| 24 | Label templates: one or two defaults, and the user picks the fields, fixed text and style, or creates a new one | pending | before 2026-10-27 | Owner |
| 25 | Scanning: the app's own scanner (web or native) reads the label and resolves the ID. The QR carries the ID under a scheme of its own (for example `ubithings:`), with no domain; the native apps register that scheme, so the phone's camera app can open them too. To check: that the camera apps on Android and iOS open such a scheme. In the browser the scanner needs HTTPS and may not work in every mobile browser | adopted | before 2026-10-27; decided 2026-12-10 | Owner, after exploration |

## Offline use

| # | Decision | Status | Date | Origin |
|---|----------|--------|------|--------|
| 26 | Read offline, write online. Not local-first: two devices never end up with different inventories, and nobody resolves conflicts by hand | adopted | before 2026-10-27 | Owner |
| 27 | The local copy holds the whole inventory, photos included at a reduced size, so search results can show pictures without filling up the phone; full-size photos stay on the server. This replaces the earlier "everything except photos" | adopted | 2026-12-07 | Owner |
| 28 | Size and resolution of the photos kept on the phone: to be measured | pending | 2026-12-07 | Owner |
| 29 | A local copy of selected containers only | rejected | 2026-12-07 | Exploration |
| 30 | A local copy in which items never opened before show no quantity or notes offline | rejected | 2026-12-07 | Exploration |
| 31 | The app says "offline" only when it is offline; there is no permanent "online" badge | adopted | 2026-12-07 | Owner, after exploration |
| 32 | How the local copy catches up with the server. A server-time watermark is the common answer, not a proven best one | pending | before 2026-10-27 | Owner |
| 33 | How the local copy follows a schema change on the server. One idea: the server announces its schema version and the app adapts | pending | before 2026-10-27 | Owner |
| 65 | Signing out deletes the local copy from the device. If the server revokes the session or removes the person from an inventory, the copy of that inventory is deleted at the next sync, so no data stays on a lent or sold phone, or on the phone of someone who is no longer a member | adopted | 2026-12-11 | Owner |
| 66 | In the browser, the local copy lives in IndexedDB, with a search index of its own. To measure: search speed on a modest phone; if it falls short, this is reviewed. The alternative was SQLite compiled to WebAssembly, which would run the same SQL as the server but adds a binary to the offline bundle and needs more work for lasting storage in Safari on iOS | adopted | 2026-12-11 | Owner, after exploration |

## Everyday use

| # | Decision | Status | Date | Origin |
|---|----------|--------|------|--------|
| 34 | Moving things: the user picks the destination container in the app; scanning a label is one way, not the only one | adopted | 2026-12-07 | Owner, after exploration |
| 35 | Search, browsing the tree, adding things quickly, photos, and import and export (CSV, JSON) | pending | before 2026-10-27 | Owner |

## Platform and operations

| # | Decision | Status | Date | Origin |
|---|----------|--------|------|--------|
| 36 | Database: SQLite, both in a home install and in the hosted service. In the hosted service each inventory lives in its own database file and the accounts in another, so there is one engine and one backup path (#43), and each inventory's data stays apart, which helps #47. To measure: how many inventories one server can hold. The early notes leaned to PostgreSQL; the strongest proposals in the exploration chose SQLite | adopted | before 2026-10-27; decided 2026-12-11 | Owner and exploration |
| 68 | A home install stores its data like the hosted service (#36): one SQLite file per inventory and one for the accounts. There is one path in the code and in the backup (#43), and moving an inventory between a home install and the hosted service starts from copying its file | adopted | 2026-12-11 | Owner |
| 37 | HTTP framework: Axum or Actix-web | pending | before 2026-10-27 | Owner |
| 38 | Where the hosted service runs | pending | before 2026-10-27 | Owner |
| 39 | The hosting documentation explains how to deploy on a VPS | adopted | 2026-12-07 | Owner, after exploration |
| 52 | A home install: the documentation explains several ways to get HTTPS and to reach it from outside the home, none of them mandatory: an own domain with a certificate (Caddy, for example), Tailscale, or a VPS. In the browser, offline use and the camera need HTTPS; without it, the native apps cover both | adopted | 2026-12-10 | Owner, after exploration |
| 40 | Authentication: passwords hashed with Argon2, JWT access and refresh tokens, email verification | pending | before 2026-10-27 | Owner |
| 41 | Roles inside an inventory: administrators and members (#50), and people assigned to containers and items (#51). A member may add, move, edit and delete whatever has no one assigned; to protect something, a person is assigned to it (#51), and that person may also hide it (#42, #62). The deletion mark (#54) keeps what was deleted by mistake, to be recovered once the trash arrives. A read-only role, for guests or a shared tablet in the kitchen, comes after the MVP: it sees what a member sees, minus hidden containers, and changes nothing; adding it then is one more value for the role, with no data to migrate. The early notes suggested owner, editor and reader | adopted | before 2026-10-27; decided 2026-12-11 | Owner |
| 42 | A `hidden` flag per container: a private drawer that family or guests never see, not even in the copy on their devices | adopted | 2026-12-07 | Exploration |
| 60 | A hidden container (#42) is seen only by the person assigned to it, not even by the inventory's administrators. It is the one exception to #58: an administrator cannot reassign it, and if its person loses their account, an administrator can only delete it without opening it | adopted | 2026-12-11 | Owner |
| 62 | A hidden container always has its person. Whoever creates a container as hidden is assigned to it, without the assignment screen (#59); an existing container can be hidden only by the person assigned to it. Nobody can hide from the others something they all used, and no hidden container is left that no one can see | adopted | 2026-12-11 | Owner |
| 63 | When the person of a hidden container leaves the inventory but keeps their account, the app first warns them that they have hidden containers, so they can empty or delete them. If they leave anyway, or are removed, the rule for a lost account applies (#60): an administrator can only delete it, unopened. If they rejoin before that, they get it back | adopted | 2026-12-11 | Owner |
| 69 | When someone deletes a branch that holds a hidden container they cannot see (#60), the hidden container is not deleted: it moves up to the container that held the branch, and the move is recorded (#19) where only its person sees it. Whoever deleted the branch never learns that it was there | adopted | 2026-12-11 | Owner |
| 43 | Backup, if the database is SQLite (#36): a consistent snapshot made with `VACUUM INTO`, packed with the photos into one compressed archive and sent to S3-compatible storage | adopted | 2026-12-07 | Exploration |
| 44 | An off-site copy of the backups with restic | pending | 2026-12-07 | Exploration |
| 45 | zstd rather than zip for compression; measure ratio and speed before relying on it | adopted | 2026-12-07 | Owner, after exploration |
| 46 | Backup and restore in the MVP | pending | before 2026-10-27 | Owner |

## Security

None of the explored proposals covered these.

| # | Decision | Status | Date | Origin |
|---|----------|--------|------|--------|
| 47 | Encryption at rest and per account: a stolen database file must not expose every user's data | pending | 2026-12-07 | Owner |
| 48 | Protection against data theft through the API itself | pending | 2026-12-07 | Owner |
| 49 | Sharing: tokens, access and permissions when one user grants access to another | pending | 2026-12-07 | Owner |
