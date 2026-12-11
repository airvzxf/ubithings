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
| 57 | In a container or item assigned to someone else, the other members of the inventory can see it, search it, move it and move things in or out of it, so the inventory keeps saying where everything is; moving is not editing, and they cannot edit or delete it. Hiding it from them is the `hidden` flag (#42) | adopted | 2026-12-11 | Owner |
| 58 | An administrator of the inventory can always change or remove an assignment, except on a hidden container (#60), so nothing stays locked when its people leave the inventory or lose their account | adopted | 2026-12-11 | Owner |
| 59 | The data model holds assignments from the first version, so no data has to be migrated later; the screen to assign people comes after the MVP | adopted | 2026-12-11 | Owner |
| 76 | An assignment (#51) is a group of people with two roles. Its administrators manage the group (add and remove people, make or unmake administrators) and decide whether the container is hidden; they all have the same powers, so one may remove another. Everyone in the group, member or administrator, may see, add, move, edit and delete, as the person assigned could before. Whoever creates a hidden container is its first administrator (#62). A third role that only sees, for guests, comes after the MVP, like the read-only role of the inventory (#41); it matters only in a hidden container, since the other members already see what is not hidden (#57). This replaces the earlier one person per assignment | adopted | 2026-12-11 | Owner |
| 77 | The last administrator of a group (#76), hidden or not, cannot leave the group without naming another administrator first, or, in a hidden container, emptying or deleting it. If they lose their account, the member who has been in the group the longest becomes administrator. When nobody is left in the group of a hidden container, #60 applies. An administrator of the inventory can still change the group of anything not hidden (#58) | adopted | 2026-12-11 | Owner |
| 78 | Requests: when something of someone else stands in the way (#72), the person asks an administrator of the inventory, who accepts, rejects or moves the thing, and on accepting may pass it to the requester's group. It needs notifications and a conversation with buttons to accept, reject or move. Outside the MVP | pending | 2026-12-11 | Owner |
| 82 | When the last administrator of a group (#76) leaves the inventory or is removed from it, and members are left, the member who has been in the group the longest becomes administrator, as when the last one loses their account (#77). Leaving only the group still needs another administrator named first (#77) | adopted | 2026-12-11 | Owner |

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
| 13 | The container tree is stored as a parent reference plus a closure table that lists every ancestor of each container. Only the parent reference is synced: the server and each local copy build their own closure table from it, so the table on a device always agrees with the parent references it holds, and moving a large container sends one changed row instead of one for everything inside it. A path such as `house → box`, a search and "everything inside" stay direct reads offline, and the reach of an assignment (#56) is one lookup. Items stay out of the tree tables: each points to its container, if it has one (#86). The cost: moving a container rewrites the closure rows of everything inside it, on the server and on every device. To measure: how long a modest phone takes to update the table after a move in a large tree. This replaces the earlier "the closure table also travels to the local copy" | adopted | 2026-12-07; decided 2026-12-11 | Exploration |
| 14 | A container can be marked fixed (a house, a room), and the database then refuses to move it on its own (#70, #71), whether the change comes from the app, the API or an import; to fix a mistake, the mark is removed first. A movable container (a toolbox) can go anywhere. No container can ever go inside itself or inside anything it holds | adopted | before 2026-10-27; decided 2026-12-11 | Owner raised the need; the solution came from exploration |
| 15 | Moving a container moves everything inside it: what is inside stays in its container and travels with it untouched. The move history (#19) records one move, the container's; where a screw was on a given date is rebuilt from the moves of its containers. Whatever enters an assigned container falls under that assignment, unless it has its own (#56) | adopted | before 2026-10-27; decided 2026-12-11 | Owner |
| 16 | Each item has two places: where it should be (its home) and where it is now | adopted | before 2026-10-27 | Owner |
| 17 | Temporary places ("working in the yard") are zones that archive themselves once they have been empty for some days, instead of expiring at a fixed time | adopted | 2026-12-07 | Owner raised the need; the solution came from exploration |
| 18 | Quantity is a numeric value, a unit from an open catalogue and an ordinal level (full, half, empty); fractions are broken down into the proper unit. A fourth field holding the quantity as free text is under consideration: it solves real cases, but converting text to numbers and searching it may be slow | adopted | 2026-12-07 | Exploration |
| 19 | Move history from the MVP: every move of an item or a container is recorded (what moved, from where, to where, who and when) | adopted | before 2026-10-27; decided 2026-12-10 | Owner |
| 54 | Soft delete from the MVP: deleting marks a container or item as deleted instead of removing it, and the mark travels with the sync, which the devices need anyway to learn about a deletion. The trash, a screen to recover what was deleted, and its automatic purge come after the MVP, as with assignments (#59) | adopted | before 2026-10-27; decided 2026-12-11 | Owner, after exploration |
| 55 | A lot split across places (50 screws, 12 chairs) stays outside the MVP: a part that goes elsewhere is registered as another item and added back by hand when it returns, so each item keeps one current place (#16) | adopted | 2026-12-10 | Owner, after exploration |
| 64 | Deleting a container with things inside: the app asks whether to move them elsewhere or to delete the whole branch, which comes back whole if it is recovered (#54). Whatever inside is assigned to someone else is not deleted with the branch (#57): it has to be moved out first | adopted | 2026-12-11 | Owner |
| 67 | A movable container (#14) has a home too, like an item (#16): if the toolbox is in the yard and its home is the garage, the app shows it out of place. The drill inside it is still at home, because its home is the toolbox | adopted | 2026-12-11 | Owner |
| 70 | Fixed (#14) means that what holds a fixed container never changes: it is not moved into another container, nor to the top of the tree, except when it has to move because its container is deleted (#71), because another group hides a container around it (#72), because a container around it goes into a hidden container that it cannot enter (#81), or because it is assigned to someone who leaves the group of a hidden container around it (#79). It still travels with a movable container that holds it (#15). A fixed shelf in a cabinet on wheels goes with the cabinet | adopted | 2026-12-11 | Owner |
| 71 | Deleting a branch that holds fixed containers (#14): the app says so to whoever deletes it, except for those hidden from them (#69), and they choose. They can move the contents elsewhere (#64), fixed ones included: deleting the container that holds a fixed one lets it change place without removing its mark. The same goes for a fixed container that has to be moved out because it is assigned to someone else (#64), and for a fixed hidden one that moves up (#69). They can delete the whole branch with its fixed containers, knowing they are there. Or they can stop, remove the mark (#14), and then move or delete each one | adopted | 2026-12-11 | Owner |
| 73 | Undo in the MVP: right after a deletion, the app offers to undo it, so a mistake is fixed on the spot until the trash arrives (#54). Undo clears the deletion marks that deletion set, and only those: a branch comes back whole, nothing deleted before it comes back, and whatever the deletion moved elsewhere (#64, #69, #71) stays where it went | adopted | 2026-12-11 | Owner |
| 74 | When the container that is the home of an item (#16) or of a movable container (#67) is deleted, on its own or with its branch, the home keeps pointing to it. While it is deleted, the app shows that thing with no home; if the container comes back (#54, #73), so does the home. Likewise, if the home is a hidden container (#42), the others see that thing with no home, and only the hidden container's group sees it | adopted | 2026-12-11 | Owner |
| 83 | When the home of a thing is a hidden container (#74), someone outside its group who may edit that thing (#57) sees it with no home and may give it another one. The new home replaces the hidden one: refusing would reveal that the hidden container is there | adopted | 2026-12-11 | Owner |
| 86 | The root of the inventory, above the containers at the top of the tree, can hold items too, with no container; the app shows them with no place. That is where an item goes when it has to move up and there is no container above (#79, #87) | adopted | 2026-12-11 | Owner |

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
| 41 | Roles inside an inventory: administrators and members (#50), and people assigned to containers and items (#51). A member may add, move, edit and delete whatever has no one assigned; to protect something, people are assigned to it (#51, #76), and its administrators may also hide it (#42, #62). The deletion mark (#54) keeps what was deleted by mistake, to be recovered once the trash arrives. A read-only role, for guests or a shared tablet in the kitchen, comes after the MVP: it sees what a member sees, minus hidden containers, and changes nothing; adding it then is one more value for the role, with no data to migrate. The early notes suggested owner, editor and reader | adopted | before 2026-10-27; decided 2026-12-11 | Owner |
| 42 | A `hidden` flag per container: a private drawer that family or guests never see, not even in the copy on their devices | adopted | 2026-12-07 | Exploration |
| 60 | A hidden container (#42) is seen only by the people of its group (#76), not even by the inventory's administrators. It is the one exception to #58: an administrator of the inventory cannot reassign it, and if nobody is left in its group (#77), they can only delete it without opening it | adopted | 2026-12-11 | Owner |
| 62 | A hidden container always has its group, with at least one administrator (#76, #77). Whoever creates a container as hidden is its first administrator, without the assignment screen (#59); an existing container can be hidden only by an administrator of its group, under #72. Nobody can hide from the others something they all used, and no hidden container is left that no one can see | adopted | 2026-12-11 | Owner |
| 63 | When the last person in the group of a hidden container leaves the inventory but keeps their account, the app first warns them that they have hidden containers, so they can empty or delete them. If they leave anyway, or are removed, the rule for an empty group applies (#60): an administrator of the inventory can only delete it, unopened. If someone of the group rejoins before that, they get it back | adopted | 2026-12-11 | Owner |
| 69 | When someone deletes a branch that holds a hidden container they cannot see (#60), the hidden container is not deleted: it moves up to the container that held the branch, and the move is recorded (#19) where only its group sees it. Whoever deleted the branch never learns that it was there | adopted | 2026-12-11 | Owner |
| 72 | An existing container can be hidden (#62) only if everything inside it, at any depth, belongs to its group (#76): someone in the group put it there, by creating it there or moving it in, and it is not assigned to anyone outside the group. Whatever does not belong has to come out first, and the app lists it. The exception is a hidden container of another group, which the app cannot list: it moves up to the container that held the one being hidden, as in #69, and the move is recorded where only its own group sees it. Likewise, nothing assigned to someone outside the group can be moved into a hidden container. So nobody hides by mistake something the others put there, and nobody hides what is theirs (#57); what has no one assigned can still be moved in on purpose (#85) | adopted | 2026-12-11 | Owner |
| 75 | In the move history (#19), the moves into, inside or out of a hidden container (#42), at any depth, are seen only by its group (#76), whether they were made before or after it was hidden. The others see the history without those steps, and those steps never reach the copy on their devices | adopted | 2026-12-11 | Owner |
| 79 | When someone leaves the group (#76) of a hidden container, or is removed from it, whatever inside it, at any depth, has its own assignment (#56) whose group includes them, alone or with others, moves up to the container that held the hidden one, as in #69, so nothing stays assigned to someone who cannot see it; with no container above, it goes to the root (#86). It takes along what is inside it (#15), except what has its own assignment without that person, which stays behind in the container that held the thing moving up. Only that person, and those in the group who can see the thing, see the move (#19): an exception to #75 for that person. The same happens when they leave the inventory, or are removed from it, while others stay in the group: the app warns them first, as in #63, and what is left with no one in its group falls under #58, or under #60 if it is a hidden container. When they are the last one in the group, nothing moves out of it: the hidden container stays whole and unopened (#60, #63) | adopted | 2026-12-11 | Owner |
| 80 | Inside a hidden container (#42), at any depth, things are assigned only to people of its group (#76): neither assigning something inside nor adding someone to the group of something inside may bring in anyone from outside. With #72, which keeps out what is assigned to someone outside, nothing inside a hidden container is ever assigned to someone who cannot see it | adopted | 2026-12-11 | Owner |
| 81 | When someone moves a container into a hidden container (#72) and it holds a hidden container of another group that they cannot see, that hidden container does not go in: it moves up to the container that held the one being moved, as in #69 and #72, and the move is recorded where only its own group sees it. Whoever moved the container never learns that it was there | adopted | 2026-12-11 | Owner |
| 84 | The check of #72, that someone in the group put each thing there, looks at the group as it is when the container is hidden: if whoever put something there is no longer in the group, that thing has to come out first, and the app lists it. Whoever put a thing there is whoever made the last move that brought it, or a container that holds it, into that container (#15), creating it there included; an automatic move (#69, #79, #81, #87) counts for whoever caused it | adopted | 2026-12-11 | Owner |
| 85 | The check of #72 keeps a container from being hidden by mistake with what others put in it, not on purpose: someone in the group can still move in, before or after hiding it, something that has no one assigned. To keep something out of a hidden container, it is assigned (#41) | adopted | 2026-12-11 | Owner |
| 87 | The checks of #72 ignore what is deleted (#54). If undo (#73), or later the trash, brings something back into a container that is now hidden and it cannot be there, because it is assigned to someone outside the group (#80), it moves up to the container that held the hidden one, as in #79 | adopted | 2026-12-11 | Owner |
| 88 | When someone comes back to an inventory they left or were removed from, they get back the groups (#76) they had left empty, if nobody changed them since, as #63 does for a hidden container. A group that went on without them takes them back only if one of its administrators adds them | adopted | 2026-12-11 | Owner |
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
