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
but not everyone can change everything.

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
  a description, a photo and a QR label. Some containers never move (a
  house), others do (a toolbox); whether the app tells them apart is still
  open.
- **Item**: a thing you own. It has a name, an optional manual code, notes,
  a quantity, a photo, tags, an optional QR label, and two places: its home
  container and the container it is in now.
- **Assignment**: a person can be assigned to a container or an item (dad's
  toolbox). The assignment reaches everything inside, unless something
  inside has its own. The other members can see it, search it and move
  things in or out, but not edit or delete it; an administrator can always
  change or remove it, except on a hidden container. Most things have no
  one assigned and follow the inventory's roles.
- **Quantity**: a number, a unit from an open catalogue and a level (full,
  half, empty). Examples it must handle: "50 M5 screws", "3 drill bits of
  ½ inch", "a bottle of oil a quarter full".
- **Temporary place**: a zone such as "working in the yard". It archives
  itself once it has been empty for some days, so the tree does not fill up
  with old places.
- **Label**: a printed QR code that carries only an ID, under a scheme of
  its own and with no domain, laid out in two blocks: one for people and
  one for the app.
- **Hidden container**: a private drawer that only the person assigned to
  it sees; family, guests and administrators never see it, not even in the
  copy on their devices. An administrator cannot reassign it; if its person
  loses their account, an administrator can only delete it, unopened.

## How it is used

### Phone, tablet and computer

UbiThings runs in the browser and as native apps: Android and iOS on
phones and tablets, and desktop apps for Linux, macOS and Windows. The
phone serves everyday use and quick administration on the spot: search,
scan, move, register something new. A tablet or a computer serves
sustained, complex administration: building and reorganizing the tree,
registering many items, printing labels.

### Administration

- Build the tree: create a container at the top or inside another one. The
  parent is preselected from where you are, and you can change it.
- Register items from inside a container, with their quantity, photo,
  notes, tags and home.
- Print labels for containers and, when useful, for items.

### Everyday use

- **Search** for an item, in the current container or everywhere, and see
  where it is and where it belongs.
- **Scan** a label: a container's label opens its contents, an item's label
  opens its details. The app's own scanner reads it; since the native apps
  register the label's scheme, the phone's camera app can open them too
  (still to be checked on Android and iOS).
- **Browse** the tree, for example `house → study → closet → box CR-005`.
- **Move** things: pick the destination container in the app, or scan its
  label. Scanning is one way, not the only one. Every move is recorded:
  what moved, from where, to where, who and when.

### Without a connection

The app keeps a copy of the whole inventory on the device, with photos at a
reduced size, so search results can show pictures; full-size photos stay on
the server. With no connection it stays readable, and it says "offline"
only while it is offline. Changing anything needs a connection: there is no offline
editing in the MVP.

## Principles

- **Rust server, one JSON API, several clients**: a light web UI in any
  browser that renders its views itself, online and offline, with no heavy
  SPA framework; native apps for Android and iOS; and desktop apps
  for Linux, macOS and Windows.
- **Runs anywhere**: no mandatory third-party service and no dependency
  with an AGPL-incompatible license, so the same software runs at home, on
  a VPS and as the hosted service.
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

## Next step

The data model on paper: entities, relations and fields, in
`data-model.md`.
