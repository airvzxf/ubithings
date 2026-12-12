# UbiThings data model

Status: design, before implementation. This is the data model on paper:
the entities, their relations and their fields, and for each field whether
the server holds it in clear or only the devices of the inventory's people
read it (#47). Numbers such as (#64) point to the
[decision log](decisions.md), and the model was walked through every
[scenario](scenarios.md) (#98). The throwaway prototype (#99) tests it.

## Where the data lives

- **The accounts database**, one per server (#36): accounts, their
  devices and sessions, and each person's own key, wrapped for their
  devices and their recovery key (#109).
- **One database per inventory** (#36, #68), with everything that belongs
  to it, the keys shared with its people included, so an inventory moves
  to another server, or comes back from a backup, in its file. Its photos
  are encrypted files next to it, and a backup packs them together (#43).
- **The server's key** (#111), outside both, so it stays out of the
  backups.
- **The local copy** on each device (#27, #66), with what its person may
  see, encrypted whole (#105).

## Clear and encrypted

The server holds in clear only the structure: identifiers, references
between rows, marks, levels and roles, membership, dates, counters and
versions, and who did what in which operation (#47). Everything else is
content, which the device encrypts before it leaves.

- **Which key.** What belongs to a private circle, and that circle's name,
  uses the circle's own key; everything else uses the inventory's key
  (#47). A circle at the members level has no key of its own, so giving
  something such a circle encrypts nothing again.
- **A piece.** Each encrypted piece carries the version of its format and
  the version of its key, and is tied to the inventory, to its row, to the
  kind of piece and to the version of its content, which goes up by one
  with each change of it. The server cannot move a piece to another row or
  field, nor pass an old one off as new (#47, #101). Each device keeps the
  highest version it has seen of each piece and refuses an older one.
- **The last change.** Every row of the inventory's database records the
  operation of its last change, so the sync sends what changed after the
  last operation a device received (see Sync). The tables below show it
  only where another rule reads it too.
- **What the server cannot check.** It does not read the content, so it
  enforces nothing inside it, such as a manual code being unique. The app
  warns when a code repeats among what the person sees.

## The accounts database

### Account

| Field | Server holds | Meaning |
|-------|--------------|---------|
| id | clear | |
| email | clear | to sign in and to recover the account, never the keys (#109) |
| password | clear | its hash (#40); it only signs in (#105) |
| email verified | clear | date |
| created | clear | date |

### Person key

Each person's own key (#107), with one part to receive keys and one to
sign.

| Field | Server holds | Meaning |
|-------|--------------|---------|
| account | clear | |
| version | clear | a new one when a device is lost (#107), or after a recovery without the recovery key (#109) |
| public part | clear | the server finds the person's members in each inventory by it (#68) |
| signature | clear | by the previous version, so a renewed key needs no new check in person; a key made after losing every device and the recovery key has none, and is checked in person again (#109) |
| created | clear | date |

### Device

| Field | Server holds | Meaning |
|-------|--------------|---------|
| id | clear | |
| account | clear | |
| public key | clear | made on the device; its private part never leaves it |
| name | encrypted | sealed to the person's key: "Ana's phone", so she can sign it out from another device (scenario 16) |
| checked by | clear | the device that checked it in person, or the recovery key (#107) |
| created, last seen | clear | dates |
| signed out | clear | date (#65); the keys it held get a new version (#107) |

### Session

| Field | Server holds | Meaning |
|-------|--------------|---------|
| id | clear | |
| account, device | clear | |
| created, last seen | clear | dates |
| revoked | clear | date |

Whatever #40 chooses for the tokens, the server has to revoke a session
(#65), so it keeps them.

### The copy of each person's keys

Only the person's devices and their recovery key open it (#109). Here is
the person's own key; the keys shared with them are in each inventory's
database (see Shared key), so they travel with its file (#68).

**Key wrap**: the person's private key, encrypted for one of their devices
or for their recovery key.

| Field | Server holds | Meaning |
|-------|--------------|---------|
| account | clear | |
| person key version | clear | |
| for | clear | a device, or the recovery key |
| wrapped key | encrypted | |

### Phrase note

| Field | Server holds | Meaning |
|-------|--------------|---------|
| account | clear | |
| version | clear | goes up with each change of the phrase |
| check | encrypted | sealed to the person's key: lets a device check a typed phrase; it is never the phrase, nor anything the phrase opens |
| by device | clear | |
| created | clear | date |

The phrase is one per person (#105). The device where it changes writes a
note; each other device of the person, at its next sync, asks for the new
phrase once, checks it against the note and forgets the old one. Until
then, a device with no connection still opens with the old phrase. The
server holds nothing that the phrase opens: with a dump, phrases could be
tried without limit.

### Check in person

A check of a new member or a new device (#107) while it waits.

| Field | Server holds | Meaning |
|-------|--------------|---------|
| id | clear | |
| kind | clear | a new member or a new device |
| account | clear | the person being checked |
| inventory | clear | for a new member |
| public key | clear | the key being checked |
| created, expires | clear | dates |

The server only relays it. The check itself happens between two screens,
with a QR code, or with a short code compared over a call, and it proves
both keys at once: the checker's to the newcomer and the newcomer's to the
checker. The row is deleted once the check is done or expired.

## The inventory database

### Inventory

| Field | Server holds | Meaning |
|-------|--------------|---------|
| id | clear | random; every piece is tied to it |
| name | encrypted | |
| format | clear | the version of the structure, which a major version migrates (#101) |
| first key | clear | the member key of the first administrator, where every member key leads (see Member key) |
| catalogue link | clear | the secret part of the public catalogue's link; renewing it is #48 |
| created | clear | date |

### Member

| Field | Server holds | Meaning |
|-------|--------------|---------|
| id | clear | |
| account | clear | the account on this server; emptied when the file moves, and set again when the person signs in there and their device proves it holds their key (#68) |
| role | clear | administrator or member (#41, #50) |
| name | encrypted | the person's name in this inventory, written by them |
| joined, left | clear | dates; a member who left stays, for the history ("deleted by Ana") and to come back (#88) |

### Member key

| Field | Server holds | Meaning |
|-------|--------------|---------|
| member | clear | |
| version | clear | follows the person's key |
| public part | clear | |
| checked by | clear | the member who checked it in person (#107) and their signature; a later version carries the signature of the previous one |
| created | clear | date |

Each member key carries the signature of the member who checked it, and so
on up to the first administrator, who signs their own. A device trusts a
key whose signatures lead to the same first administrator as its own, so a
server in hostile hands cannot add a person nobody checked, nor swap the
key of one who was. It refuses what a key signed after the device saw that
member leave, or saw that key replaced by a newer version (#107).

### Shared key

One version of the inventory's key or of a private circle's key, sealed to
a member's key: the part of the copy of each person's keys (#109) that
belongs to this inventory, so it moves and comes back from a backup with
the file (#68, #43).

| Field | Server holds | Meaning |
|-------|--------------|---------|
| member | clear | |
| scope | clear | the inventory, or one of its private circles |
| key version | clear | |
| sealed to | clear | the version of the member's key |
| shared by | clear | the member key of whoever shared it, and their signature |
| sealed key | encrypted | |

A device uses a shared key only if a member key it trusts signed it (see
Member key), so a server in hostile hands cannot slip in a key of its own
(#107). A circle's key stays after its person leaves the circle or the
inventory, so they get it back if they return (#63, #88).

### Circle

| Field | Server holds | Meaning |
|-------|--------------|---------|
| id | clear | |
| level | clear | members or private (#89) |
| name | encrypted | with the inventory's key at the members level, with the circle's own key when private (#47) |
| created | clear | date |
| changed | clear | the operation of its last change, so whoever comes back gets it back only if nobody changed it since (#88) |

### Circle member

| Field | Server holds | Meaning |
|-------|--------------|---------|
| circle, member | clear | |
| role | clear | administrator or member (#76) |
| joined | clear | date; whoever has been in it longest becomes its administrator (#77, #82) |
| left | clear | date, so whoever comes back gets back the circles they left empty (#88) |

### Key version

The versions of the inventory's key and of each private circle's key. The
keys themselves are only in Shared key, sealed to each of their people.

| Field | Server holds | Meaning |
|-------|--------------|---------|
| scope | clear | the inventory, or a private circle |
| version | clear | |
| made by | clear | the member whose device made it |
| created | clear | date |
| to renew | clear | set when a person or a device loses access; the first device that writes in that scope afterwards makes the next version (#107) |

The server accepts a new piece only in the current version of its scope's
key.

### Thing

A container or an item (#112). The two kinds share their fields and every
rule: moving, deleting, circles, the label and the history. A few fields
belong to one kind only.

| Field | Server holds | Meaning |
|-------|--------------|---------|
| id | clear | random, and the ID its label carries (#113); its length is set when the label ID is frozen (#100), by measuring how big the QR code gets on a small label against the chance of two equal IDs |
| kind | clear | container or item |
| place | clear | the container it is in now (#16); empty only for a container at the top of the tree (#86) |
| home | clear | the container where it should be (#16, #67); never Unplaced (#94); a fixed container has none |
| circle | clear | at most one (#89) |
| fixed | clear | containers only (#14) |
| public | clear | containers only: the mark, on or off, its version and the signature of the administrator who set it (#93); taking it off is a new version too, so the server cannot bring an old mark back |
| temporary | clear | containers only (#17), with the date since which it holds nothing |
| Unplaced | clear | the container of the system (#94); it has no content, and the app names it in each person's language |
| deleted | clear | the operation that deleted it (#54) |
| created | clear | who and when |
| changed | clear | the operation of its last change, for the sync |
| content version | clear | goes up by one with each change of its content |
| content | encrypted | one piece, below |

The content piece holds:

| Field | Meaning |
|-------|---------|
| name | |
| code | the optional manual code, such as `CR-005` |
| notes | a container's description, or an item's notes |
| quantity | items only: a value, a unit and a level (#18). The unit is text: the app suggests the units it knows and those it sees in the local copy, and takes any other (#114). The level goes from empty to full, in the steps the app offers; "a quarter full" needs quarters. A field of free text (#18) can come later: the piece has a format version, so nothing migrates |
| tags | items only: a list of texts (#114). The app suggests the tags it sees; renaming one is a batch over what the person may edit (#97) |
| photo | the id of its photo and a hash of each of its two files, so the server cannot swap them |

The server enforces:

- No container goes inside itself or inside anything it holds; the tree
  tells (#14).
- A fixed container changes place only when the container that holds it
  is deleted, or to leave Unplaced (#70, #71).
- An item is always in a container and holds nothing (#86).
- Unplaced cannot be deleted, moved, given content or a circle, marked
  fixed or public, or be anyone's home (#94).
- Only containers are fixed, public or temporary; only items have a
  quantity or tags.

### Photo

| Field | Server holds | Meaning |
|-------|--------------|---------|
| id | clear | |
| thing | clear | so the server sends the reduced file to whoever sees the thing, and purges it with the thing |
| size | clear | full or reduced (#27) |
| key version, format | clear | |
| trash copy | clear | the change it belongs to, when it is the photo as the inventory saw it before it was made private; sent only to undo, and kept until the purge (#91) |

The files sit next to the inventory's database. The device that adds a
photo makes both sizes, removes their metadata (where and with what it was
taken, #48) and encrypts them, since the server cannot read them to do it.
A thing has one photo in the MVP; the table allows more later, with nothing
to migrate.

### Tree

The server builds a closure table from the containers' places, with every
ancestor of each container and its depth, and each device builds its own
from what it holds (#13). It is never synced. Items stay out of it: each
points to its container.

### Operation

Every write to the inventory is one operation: a batch (#97), an undo
(#73) and what the app does by itself, such as the purge, too.

| Field | Server holds | Meaning |
|-------|--------------|---------|
| number | clear | the next number of the inventory's counter; it orders every change, and the sync uses it |
| check | clear | random, so a device can tell that the server still has the operation it knew (see Sync) |
| kind | clear | create, edit, move, give a circle, change a level, delete, undo, purge, and the other writes |
| by | clear | a member, or the app |
| at | clear | date |
| answer | clear | for a deletion: another container, and which; "I don't know"; or "gone with it" (#64) |
| undone by | clear | the operation that undid it (#73) |
| purges | clear | for a purge, the operations whose trash it removed, so every device removes the same (#54) |

A deletion, or making private what the whole inventory saw (#91), stays
in the trash while nobody undoes it and the purge has not come (#54).
Whoever made it and the inventory's administrators see it there; what the
app did, only the administrators.

### Deleted name

| Field | Server holds | Meaning |
|-------|--------------|---------|
| operation | clear | |
| container | clear | a container the operation deleted, which something moved out of |
| circle | clear | that container's circle when it was deleted, so a device knows which key opens the name |
| name | encrypted | with that container's key |

The operation keeps, once for each such container, its name, so the cause
of a move outlives the purge: "was in: drawer, deleted by Ana" (#96).
Whoever does not see that container reads `place not visible` (#92).

### Change

One row for each change an operation makes to a thing, or to the level of
a circle. The move history (#19), undo (#73) and the trash (#54) all read
it.

| Field | Server holds | Meaning |
|-------|--------------|---------|
| operation | clear | |
| thing or circle | clear | the thing it changed, or the circle whose level it changed |
| what | clear | created, place, home, circle, a mark (fixed, public, temporary), deleted, restored, content, level |
| before, after | clear | the values on either side; for a move, the container it came from and the one it went to |
| trash copy | encrypted | only when it made private what the whole inventory saw: a thing's content as the inventory saw it, with its photo (see Photo), or a circle's name; with the inventory's key, kept until the purge (#73, #91) |

Moving a container records one change, the container's (#15). An undo is
a new operation that sets back every value the undone one changed, except
on a thing that a later operation moved or deleted, which stays as it was
left (#73). A trash copy comes back through the device that undoes, which
writes it at the next content version after the current one, which the
server gives it, since that device did not see what was written while the
thing was private; that is lost (#73).

### Catalogue entry

The one content the server holds in clear (#93), written by the devices
of the inventory.

| Field | Server holds | Meaning |
|-------|--------------|---------|
| thing | clear | |
| place | clear | the container above, or "not visible" (#92); paths start at the public place |
| name, code, quantity, tags | clear | |
| photo | clear | the reduced file (#27) |
| content version | clear | the one it shows; when the thing's content changes, it is published again |

The server lists what lies inside a public place at any depth, is neither
private nor deleted, and is not published at its current content version.
A device that may read it publishes it at its next sync, only under a
public mark it verified (#93). When a thing leaves a public place, becomes
private or is deleted, the server removes its entry by itself. Visitors
see only the entries, through the inventory's catalogue link.

## The local copy

Each device keeps, in IndexedDB in the browser (#66):

- the rows its person may see, as the server sent them, with the reduced
  photos (#27);
- its own tree table (#13) and its search index (#66);
- the keys it holds: its own, its person's and the shared ones (#107);
- the number and check of the last operation it received (see Sync);
- the highest version it has seen of each piece and of each public mark;
- in the native apps, the server's key (#111).

All of it is encrypted with a key of the copy, which a passkey or the
phrase opens (#105). Full-size photos stay on the server, and a trash copy
reaches a device only when it undoes.

## Sync

Writes happen online (#26), so the server orders them: each operation
takes the next number of the inventory's counter (#32). A device keeps the
number and check of the last operation it received and asks for what came
after.

- If the server has no operation with that number and check, it went back
  in time, as after restoring a backup (scenario 15): the device drops its
  copy, downloads it again and says so.
- A device offline for longer than the purge (#54) downloads its copy
  again, since what was purged meanwhile is gone.
- Which rows a device receives depends only on the circle of each thing
  and on the circles of its person (#89). What exactly it receives after a
  change of circle, level or people is a question for the prototype (#99).

## What each person receives

- A thing, its reduced photo and its changes: if it has no circle, if its
  circle is at the members level, or if the person is in its private
  circle (#60, #89).
- Its place, its home and the containers of its moves: the reference if
  the person sees that container, or "not visible" if not (#75, #92).
- The members, the circles at the members level and their people:
  everyone in the inventory. A private circle and its people: only its
  people; an administrator of the inventory sees that it exists only when
  nobody is left in it (#60).
- The operations of the changes the person sees; their deleted names open
  only with the key of that container (#96).
- The trash entries the person may undo (#54); the trash copy comes only
  to undo.
- Of the shared keys and the wrapped keys, only their own (#109).

## How the operations write

- **Create:** a thing, its content and a change "created". Its circle
  starts as #56 says. Its ID comes from the device, or from a pre-printed
  label (#113); if the server already has a thing with that ID, which the
  person does not see, it refuses, and the app says that the label belongs
  to something they do not see (#92).
- **Edit:** a new content piece with the next content version, and a
  change "content".
- **Move:** the place, and a change with the container it came from and
  the one it went to. Into or out of a public place, the catalogue follows
  (#93).
- **Give a circle:** the circle, and a change. At the members level
  nothing is encrypted again; into or out of a private circle, the device
  that does it encrypts the content and both files of its photo again with
  the new key, fetching the full-size one from the server (#47). Making
  private what the whole inventory saw keeps a trash copy, whether a
  private circle is given or a circle's level changes to private (#91).
- **Delete:** the server walks what is inside, also what the person does
  not see (#64, #95). What they may delete gets the deleted mark; what goes
  elsewhere gets a change of place; each deleted container that something
  moved out of leaves its deleted name (#96).
- **Archive a temporary place:** once it has held nothing for some days,
  the app deletes it, as an operation of the app; an administrator can
  undo it from the trash (#17).
- **Purge:** after 30 days in the trash, the server removes for good the
  things the operation deleted, with their photos, their changes and the
  trash copies, and every device does the same at its next sync, from the
  operations the purge names (#54). A home that pointed to a removed
  container is emptied, and a step of a history from or to it shows
  "deleted place".
- **Join, leave, lose a device:** the member or circle member, their
  shared keys, and the key versions to renew (#107).

## Limits

- A device refuses an older version of a piece it has seen, but a new
  device, or one that downloads its copy again after the server went back
  in time, cannot tell an old piece from the current one. A server in
  hostile hands could pretend to have been restored; the app says so each
  time it happens (#47).
- A server in hostile hands could move things into a place that is
  public, and the devices would publish them (#93).
- A server in hostile hands, helped by a member who left or by the keys of
  a lost device that someone opened, could still get a key of its own
  signed: a device refuses that only once it has seen the member leave or
  the key renewed, and a new device cannot tell. It could also hide that
  someone lost access, so that no key is renewed (#107).
- After the purge, a step through a private place that was deleted shows
  "deleted place" to whoever sees the thing, also to whoever saw that place
  only as "place not visible": they learn that it was deleted (#54, #92).
- The server sees how many things, containers and photos there are, how
  they nest, when they change and who did what (#47).

## Still open

- The free-text quantity (#18), the label templates (#24), the size of
  the reduced photos (#28), how a device follows a schema change (#33),
  the tokens (#40) and the catalogue link (#48).
- How many days a temporary place waits before the app deletes it (#17).
