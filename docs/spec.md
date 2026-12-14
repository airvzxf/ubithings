# UbiThings specification

Status: design, before implementation. Decisions and open questions live in
[decisions.md](decisions.md), and every decision is walked through the
[scenarios](scenarios.md); the [data model](data-model.md) says what is
stored and what the server holds in clear.

## What it is

UbiThings is an open-source (AGPL-3.0) personal inventory that you can
install yourself or use as a hosted service. It answers three questions
instantly:

- Do I have this item?
- Where is it right now?
- Where should it be?

Everything lives in **containers**: a house, a car, a room, a closet, a
drawer, a toolbox. A container holds items and other containers, with no
depth limit. A printed QR label on a container opens its contents on the
phone.

It is made for individuals and families, but closed to no one. A family
shares one inventory, but not everyone can change everything. A small shop,
a club or a workshop can use it too: a hardware store can publish what it
has and in which aisle. Anyone can host it and sell the service. It has no
business features such as invoicing or suppliers.

## Ways to use it

Both are first-class; the same software serves them.

- **Install it yourself.** On your own computer (Linux, Windows or macOS),
  used from the phone on the same home network, or on a VPS or cloud server
  you control. Reaching a home install from outside the home takes some
  skill, such as opening ports on the router or changing its settings. In
  the browser of a phone or another computer, offline use, the camera and
  passkeys need HTTPS; the documentation explains several ways to get it,
  none of them mandatory: an own domain with a certificate, Tailscale, or a
  VPS. Without HTTPS, the native apps cover them, over a connection of
  their own: each phone or computer pairs once, scanning a QR code that the
  server shows on its own computer or taking it from a device already
  paired, with no domain and no certificate to renew.
- **Use the hosted service.** Anyone in the world signs up and builds their
  own containers, sub-containers and items, with no installation. The
  service may be commercial: it charges for the hosting, not for the
  software.

## Needs

1. **Look things up with no signal.** The inventory stays readable where
   the phone has no connection.
2. **Edit when there is signal, and never diverge.** Two devices never end
   up with different inventories, and nobody resolves conflicts by hand.
3. **Boxes inside boxes.** Any depth, and nothing can end up inside itself.
4. **Two places per item.** Where it should be and where it is now: the
   drill is in the yard, and its home is the green toolbox.
5. **The phone does not fill up.** Photos are the heaviest part, so the
   phone keeps them at a reduced size.
6. **Labels last for years.** They keep working when the server, the domain
   or the app changes.
7. **Fast to use.** Common actions take seconds.
8. **The family shares.** Not everyone changes everything, and some
   things stay private.
9. **The app never lies about a place.** It says where a thing is, or that
   nobody knows; it never invents a place for it.
10. **A leak is not a map of the house.** Whoever steals the server's data,
    a backup or a phone learns neither what there is in a house nor where:
    the content is encrypted on the device, and only the inventory's people
    read it.
11. **A slip does not lose everything.** Losing a phone, or every device in
    a fire, does not lose the inventory: another device, another member or a
    recovery key kept outside the home brings it back.
12. **Your data goes with you.** Anyone can export what they see, after
    typing their phrase, to a file that opens without the app, to keep it
    when they leave or for when the app is long gone.

## Concepts

- **Inventory**: an entity of its own, not something a person owns. People
  relate to it as administrators or members; it can have several of each,
  and a person can belong to several inventories (their own home and their
  parents', for example). It always keeps at least one administrator: the
  last one names another or deletes the inventory.
- **Container**: a place that holds items and other containers. It has a
  name, an optional short manual code written on it (for example `CR-005`),
  a description, a photo and a QR label. A container can be marked fixed (a
  house, a room), and then it never leaves its place in the tree, though it
  travels with a movable container that holds it. A movable one (a
  toolbox) goes anywhere, carries everything inside it, and has a home,
  like an item.
- **Item**: a thing you own. It has a name, an optional manual code, notes,
  a quantity, a photo, tags, an optional QR label, and two places: its home
  container and the container it is in now. Every item is in a container:
  Unplaced, when nobody knows where.
- **Thing**: a container or an item. Both are one entity, with the same
  rules for moving, deleting, circles, labels and history.
- **Circle**: a named group of people inside an inventory (Dad, or Family
  safe), with administrators and members. A container or an item belongs to
  one circle at most; most belong to none, and then any member can add,
  move, edit and delete them. Everyone in a circle can see, add, move, edit
  and delete what belongs to it. Its level decides who else sees it: at the
  members level, the rest of the inventory sees it, searches it, moves it,
  moves things in or out of it and creates things inside it, but cannot edit
  or delete it; at the private level, only the circle sees it, not even the
  inventory's administrators, and it never reaches anyone else's device; the
  server stores it encrypted with the circle's own key. A circle covers only
  what is given it, never what is inside: moving a thing changes its place,
  never who sees or edits it. Something created inside a place starts in the
  circle of the closest place around it that its creator sees and whose
  circle they are in, so what you create in a box with no circle inside your
  private place starts private too; the creator may change it before saving.
  When something moves into a place where a new thing would start in another
  circle, the app offers to give it that circle ("make it private too?"),
  and only if the person moving it may edit it. Making private something the
  whole inventory saw goes to the trash like a deletion: whoever did it or
  an inventory administrator can undo it. Something you see inside a place
  you do not see shows a path with no hint of where it is:
  `place not visible → passports`.
- **Quantity**: a number, a unit from an open catalogue and a level (full,
  half, empty). Examples it must handle: "50 M5 screws", "3 drill bits of
  ½ inch", "a bottle of oil a quarter full".
- **Temporary place**: a zone such as "working in the yard". Once it has
  held nothing for some days, counting what someone does not see, the app
  deletes it, so the tree does not fill up with old places; like any
  deletion, it goes to the trash.
- **Label**: a printed QR code that carries only the ID of its thing, under
  a scheme of its own and with no domain, laid out in two blocks: one for
  people and one for the app. Scanning a pre-printed label whose ID the
  inventory does not know offers to register a thing with it.
- **Public place**: a container that an inventory administrator opens to
  the public, such as the sales floor of a shop. Everything inside it,
  except what is private, appears in the inventory's public catalogue:
  anyone with its link sees each thing's name, code, photo, quantity, tags
  and place, with no account. Moving a thing in or out puts it in the
  catalogue or takes it out: the one case where moving changes who sees.
- **Unplaced**: a container of the system at the top of every inventory.
  It holds what was in a deleted container when nobody said where it went,
  and whatever someone puts or creates there because they do not know
  where it is.
  Each person sees in it only what they may see.

## How it is used

### Phone, tablet and computer

UbiThings runs in the browser and as native apps: Android and iOS on
phones and tablets, and desktop apps for Linux, macOS and Windows. The
phone serves everyday use and quick administration on the spot: search,
scan, move, register something new. A tablet or a computer serves
sustained, complex administration: building and reorganizing the tree,
registering many items, printing labels.

The MVP is the web UI, installable and usable offline. The native apps come
after it: Android first, then iOS, then the desktop apps. Until then, a home
install without HTTPS works in the browser only online, without the camera,
and opens with a phrase instead of a fingerprint.

### Administration

- Build the tree: create a container at the top or inside another one. The
  parent is preselected from where you are, and you can change it.
- Register items from inside a container, with their quantity, photo,
  notes, tags and home.
- Print labels for containers and, when useful, for items.
- Create circles, add and remove their people, and give things a circle.
  Giving a container a circle offers to give it to what is inside, too.
- Select many things from different places and, at once, give them a
  circle, move them, delete them or print a sheet of their labels. A batch
  is one operation, undone whole.
- Delete things. Deleting a container with things inside asks where they
  are now: in another container, "I don't know" (they go to Unplaced), or
  "gone with it" (they are deleted with it). There is no default answer.
  The answer reaches what the person does not see, too, without mentioning
  it; what they may not delete goes to Unplaced, and the app lists what of
  it they see. If the container holds fixed containers, the app lists them.
  Each move a deletion causes is recorded with its cause ("drawer deleted
  by Ana"; `place not visible` for whoever does not see the drawer). A
  deletion only marks things as deleted: the app offers to undo it right
  after, and later the trash recovers it whole, also what the person
  recovering it does not see. What has been in the trash for 30 days is
  purged automatically. While a thing's home is deleted, the thing shows no
  home.
- Mark a container as public, to open it in the catalogue.

### Everyday use

- **Search** for an item, in the current container or everywhere, and see
  where it is and where it belongs.
- **Scan** a label: a container's label opens its contents, an item's label
  opens its details. The app's own scanner reads it; since the native apps
  register the label's scheme, the phone's camera app can open them too
  (still to be checked on Android and iOS).
- **Browse** the tree, for example `house → study → closet → box CR-005`.
- **Move** things: pick the destination container in the app, or scan its
  label. Scanning is one way, not the only one. A container carries
  everything inside it. Every move is recorded: what moved, from where, to
  where, who and when.

### Public catalogue

A shop shares the link of its catalogue. A customer opens it in any
browser, with no account, and searches or browses what is in the public
places, with paths that start at the public place, such as `sales floor →
aisle 3 → bay 2`, or `place not visible → drill` for something inside a
private box. The catalogue is read-only and works only online, and it never
shows notes, homes, history or people. It is the one content the server
holds in clear: the devices of the inventory publish what is in a public
place, and only under the mark of an administrator, which they verify.

### Without a connection

The app keeps a copy of the whole inventory that the person may see on the
device, with photos at a reduced size, so search results can show pictures;
full-size photos stay on the server. With no connection it stays readable,
and it says "offline" only while it is offline. Changing anything needs a
connection: there is no offline editing in the MVP. Signing out deletes the
copy and its keys from the device, and so does losing access to an
inventory, at the next sync.

### Privacy and keys

Everything written in an inventory is encrypted on the device before it
leaves it: names, codes, notes, photos, tags, quantities, the names of
circles and of people, and the history. Only the devices of the inventory's
people read it; what belongs to a private circle, only the devices of that
circle's people. The server keeps in clear only the structure it needs to
sync: which thing is inside which, circles, marks, dates and who belongs to
the inventory. It can count things and see when they change, but not what or
where they are, so a stolen backup or a breach of the hosted service is not
a map of anyone's house. Search runs on the device, over its copy.

- **Opening the app.** The copy on the device is encrypted too, and opens
  with a fingerprint or face (a passkey) or with a long phrase, also
  offline. Everyone has a phrase, even if they open the app with a
  fingerprint. In a home install without HTTPS, the browser has no passkeys,
  and the phrase opens it. Whatever hands a key or the data to someone else
  asks for the phrase, never only a fingerprint, which works on someone
  asleep: exporting, adding a device, and adding a person to a private
  circle or to the inventory. The account's password only signs in; it never
  opens the data. The phrase is one per person: when it changes on one
  device, each other device asks for the new one at its next sync, and until
  then a device with no connection still opens with the old one.
- **A new device or a new member.** Each person has a key of their own,
  checked in person once: a member's phone scans the QR code the newcomer's
  device shows, or the two compare a short code over a call. Every key
  shared with them goes into a copy of their keys that only their devices
  and their recovery key open, and a new device of theirs is checked the
  same way by another of their devices. A server in hostile hands cannot
  slip in a key of its own.
- **Recovery.** Each account gets a recovery key, to keep outside the home,
  on paper elsewhere or in a password manager: the inventory is needed most
  after a fire or a theft. Recovering the account by email gives back the
  account, not the data. A person who loses every device gets their keys
  back from their recovery key, and the keys they share from the others: the
  inventory's from another member, a circle's from someone in it. What
  nobody can give back is lost: the things stay in their places and with
  their labels, shown as unreadable, until someone writes them again or
  deletes them. The app knows no ages: a child recovers like anyone else.
- **Limits.** A server in hostile hands for a while could serve an altered
  web UI that steals keys, or delete and move things. Encryption stops the
  mass theft of the data, not that; the signed native apps narrow the
  altered web UI, and backups the rest. Without HTTPS, anyone on the same
  network could do the same through the web UI, altering it on its way or
  acting with the password or the session they read. The web UI warns
  while it runs without HTTPS, but the warning does not protect, since an
  altered web UI could hide it; the native apps are not exposed, since
  they encrypt their connection themselves. Whoever opens a phone with
  its owner's finger while they sleep, or with the phone's unlock code,
  sees what the owner sees, screen by screen, but without the phrase they
  cannot hand a key or the data to anyone.

## Principles

- **Rust server, one JSON API, several clients**: a light web UI in any
  browser that renders its views itself, online and offline, with no heavy
  SPA framework; native apps for Android and iOS; and desktop apps
  for Linux, macOS and Windows.
- **Encrypted on the device, one implementation**: the apps encrypt with
  their own code, compiled to WebAssembly for the browser, so the web UI and
  the native apps share it, with or without HTTPS. HTTPS is still what
  keeps the web UI from being altered on its way; the native apps encrypt
  their connection themselves.
- **Runs anywhere**: no mandatory third-party service and no dependency
  with an AGPL-incompatible license, so the same software runs at home, on
  a VPS and as the hosted service.
- **SQLite everywhere**: one database file per inventory and one for the
  accounts, both at home and in the hosted service, so there is one engine
  and one backup path.
- **English** for identifiers, keys and URLs. The UI starts in English and
  becomes multilingual later.
- **No invented numbers**: where a figure is needed, the documentation says
  what has to be measured. No library, crate or standard is named unless it
  exists today under that exact name.

## Outside the MVP

These ideas are explored but kept out of the first version:

- Languages, and switchable modules: everything ships, and the user turns
  modules on or off so the app does not overwhelm them.
- Loans ("who has my screwdriver?") and an alert when something lent does
  not come back.
- Expiry dates and warranties.
- Reminders, for example "unused for six months: donate it?" or "the oil
  is down to a quarter: add it to the shopping list".
- Relations between items: accessories, spare parts, sets.
- Item states: lent, in repair, discarded.
- Purchases and prices, always with their currency, since prices in
  different currencies cannot be compared.
- Lots split across places, each part with its own quantity. Until then, a
  part that goes elsewhere is registered as another item.
- Fuzzy search that tolerates typos, with synonyms (one tool, two names).
- Offline editing.
- A read-only role, for guests or a shared tablet in the kitchen, and a
  guest role in a private circle, which only sees what belongs to it.
- Requests: to edit something of a circle you are not in, or to have it in
  your own, ask an administrator, who accepts, rejects or moves it, with
  notifications.
- The native apps for Android, iOS and the desktop.

## How it gets built

1. Scenarios on paper ([scenarios.md](scenarios.md)), walked through every
   decision; each one later becomes an acceptance test.
2. A throwaway prototype, only for what is risky: offline sync, circles
   and deletion. It is deleted once it has answered its questions.
3. Version 1, written from scratch. Before it, the label ID is frozen. A
   whole inventory moves to another server in its database file. A later
   major version may redo everything, as long as it migrates the previous
   database files: the server migrates the structure, and each device the
   content it reads. A self-hosted install makes a copy before it migrates.

## Next step

The throwaway prototype of "How it gets built", on the
[data model](data-model.md), as the [prototype plan](prototype-plan.md)
lays out.
