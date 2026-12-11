# UbiThings specification

Status: design, before implementation. Decisions and open questions live in
[decisions.md](decisions.md); the data model is the next step.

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

It is meant for individuals and families. A family shares one inventory,
but not everyone can change everything. A small group (a club, a workshop)
can use it too, but it has no business features such as stock levels,
purchasing or invoicing.

## Ways to use it

Both are first-class; the same software serves them.

- **Install it yourself.** On your own computer (Linux, Windows or macOS),
  used from the phone on the same home network, or on a VPS or cloud
  server you control. Reaching a home install from outside the home takes
  some skill, such as opening ports on the router or changing its settings.
  In the browser, offline use and the camera need HTTPS; the documentation
  explains several ways to get it, none of them mandatory: an own domain
  with a certificate, Tailscale, or a VPS. Without HTTPS, the native apps
  cover both.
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
   containers stay private.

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
  container and the container it is in now. An item can also sit at the root
  of the inventory, with no container.
- **Assignment**: a group of people assigned to a container or an item
  (dad's toolbox, or a drawer for both parents). Its administrators manage
  the group and decide whether a container is hidden; the last one names
  another before leaving, and if they lose their account or leave the
  inventory, the member who has been in the group the longest takes over.
  Everyone in the group can see, add, move, edit and delete. The assignment
  reaches everything inside, unless something inside has its own. The other
  members of the inventory can see it, search it, move it and move things in
  or out, but not edit or delete it; an inventory administrator can always
  change or remove it, except on a hidden container. Most things have no one
  assigned: any member can add, move, edit and delete them.
- **Quantity**: a number, a unit from an open catalogue and a level (full,
  half, empty). Examples it must handle: "50 M5 screws", "3 drill bits of
  ½ inch", "a bottle of oil a quarter full".
- **Temporary place**: a zone such as "working in the yard". It archives
  itself once it has been empty for some days, so the tree does not fill up
  with old places.
- **Label**: a printed QR code that carries only an ID, under a scheme of
  its own and with no domain, laid out in two blocks: one for people and
  one for the app.
- **Hidden container**: a private drawer that only its group sees; family,
  guests and administrators of the inventory never see it, not even in the
  copy on their devices. It always has its group: whoever creates a
  container as hidden is its first administrator, and an existing container
  can be hidden only by an administrator of its group, once everything
  inside belongs to the group: put there by someone in the group, and
  assigned to no one outside it. Nothing inside can be assigned to anyone
  outside the group either: if someone leaves the group while others stay,
  what inside is assigned to them moves up to the container above. Moves
  into, inside or out of it appear only in its group's history. An inventory
  administrator cannot reassign it. If nobody is left in its group (the app
  warns the last one first), an inventory administrator can only delete it,
  unopened.

## How it is used

### Phone, tablet and computer

UbiThings runs in the browser and as native apps: Android and iOS on
phones and tablets, and desktop apps for Linux, macOS and Windows. The
phone serves everyday use and quick administration on the spot: search,
scan, move, register something new. A tablet or a computer serves
sustained, complex administration: building and reorganizing the tree,
registering many items, printing labels.

The MVP is the web UI, installable and usable offline. The native apps come
after it: Android first, then iOS, then the desktop apps. Until then, a
home install without HTTPS works in the browser only online and without
the camera.

### Administration

- Build the tree: create a container at the top or inside another one. The
  parent is preselected from where you are, and you can change it.
- Register items from inside a container, with their quantity, photo,
  notes, tags and home.
- Print labels for containers and, when useful, for items.
- Delete things. Deleting a container with things inside asks whether to
  move them elsewhere or to delete the whole branch; if the branch holds
  fixed containers, the app says so, and they can go elsewhere with the
  rest or be deleted with it. A deletion only marks things as deleted, so
  they can come back, and the app offers to undo it right after. While a
  thing's home is deleted, the thing shows no home.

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

### Without a connection

The app keeps a copy of the whole inventory on the device, with photos at a
reduced size, so search results can show pictures; full-size photos stay on
the server. With no connection it stays readable, and it says "offline"
only while it is offline. Changing anything needs a connection: there is no
offline editing in the MVP. Signing out deletes the copy from the device,
and so does losing access to an inventory, at the next sync.

## Principles

- **Rust server, one JSON API, several clients**: a light web UI in any
  browser that renders its views itself, online and offline, with no heavy
  SPA framework; native apps for Android and iOS; and desktop apps
  for Linux, macOS and Windows.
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
- Batch operations: print a sheet of labels at once, move many items
  together.
- Lots split across places, each part with its own quantity. Until then, a
  part that goes elsewhere is registered as another item.
- Fuzzy search that tolerates typos, with synonyms (one tool, two names).
- Offline editing.
- The screen to assign people to containers and items. The data model
  holds assignments from the first version.
- The trash: a screen to recover deleted things, and their automatic purge.
  Deletions are marked from the first version, and a deletion can be undone
  right after it is made.
- A read-only role, for guests or a shared tablet in the kitchen, and a
  guest role in a group, which only sees a hidden container.
- Requests: when someone else's thing stands in the way, ask an inventory
  administrator, who accepts, rejects or moves it, with notifications.
- The native apps for Android, iOS and the desktop.

## Next step

The data model on paper: entities, relations and fields, in
`data-model.md`.
