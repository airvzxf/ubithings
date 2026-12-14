# UbiThings prototype plan

Status: approved by the owner on 2026-12-14. The prototype is throwaway
(#99): it answers the eleven questions below, the answers go into the
[decision log](decisions.md) and the [data model](data-model.md), and then
it is deleted; version 1 is written from scratch. Numbers such as (#99)
point to the decision log.

## What gets built

- **Server:** Rust with Axum and SQLite: one file for the accounts and one
  per inventory (#36). Only the endpoints the questions need: sync, write
  an operation, keys, catalogue entries. Test accounts are made by the
  harness; no sign-up, no tokens (#40).
- **Client core:** TypeScript, one code base for the sync, the operations,
  the keys and the local copy. It runs in the harness under Node, with an
  in-memory IndexedDB, and in the browser pages with the real one, so both
  run the same code. Crypto is WebCrypto only; the prototype does not pick
  the algorithms of version 1.
- **Harness, with no interface (questions 1–6):** several people with
  several simulated devices each, all talking to a real server over HTTP.
  Between them sits a proxy that can drop a request, drop the answer after
  the server committed, delay, or cut an upload halfway. The server takes
  a test clock, so 30 days of purge pass in a second. The proxy also plays
  a hostile server for what the data model promises to catch: an older
  piece, an old public mark, a key no trusted member signed. The rest of a
  hostile server (withholding operations, telling two devices different
  stories) is a limit the data model already states, and goes to the
  cryptographic review. Scenarios come in two kinds: the
  [scenarios](scenarios.md) written as fixed scripts, and random sequences
  of operations (property-based testing, with a fixed seed and shrinking,
  so a failure comes down to the shortest sequence that shows it).
- **Three oracles,** checked after every step of every sequence:
  1. a reference model: a plain function, written straight from #89 and
     "What each person receives", that says what each person must hold;
  2. each device's copy, kept up to date step by step, must equal a fresh
     download for the same person at the same operation, and both must
     equal the reference model (two of them could agree and both be
     wrong);
  3. invariants: no row, key, name or container ID a person may not see is
     on their devices; every thing has a place; no place or home points to
     something purged; undo leaves what #73 says.
- **A real browser too:** a short run of the same sequences in headless
  Chromium catches what the in-memory IndexedDB hides, such as a
  transaction that closes by itself while it waits for the encryption.
- **Browser pages (questions 7–10):** minimal pages, one per question, on
  the owner's devices: the Motorola Edge 50 Neo, the Android tablet, this
  laptop (Linux) and the Windows virtual machines under KVM. Every page is
  served over real HTTPS from Cloudflare Pages, with a service worker so
  it opens with no connection. Each Pages project has an origin of its
  own, so the test storage and passkeys do not mix with other sites. A
  `localhost` origin would change how the browser installs the app, keeps
  its storage and names the passkey, so the results of 7 and 8 would not
  hold. The pages hold no data.
- **Left out:** any real interface, iOS, the native apps (except one tiny
  Android app for question 10), the visitors' catalogue page, real photos
  (random bytes of realistic sizes), label templates (#24), schema changes
  (#33), and the cryptographic review, which comes before version 1.

## A. The protocol, in the harness (on the laptop)

### 1. Sync after a change of circle, level or people

The open item of the data model's Sync section: what exactly a device
receives after someone joins or leaves a circle, a circle changes level,
or a thing changes circle.

- Cases: join and leave a private circle (scenario 14); a thing given a
  private circle, or taken out of one; a circle going from members to
  private and back; the things whose container belongs to such a circle,
  whose path changes (`place not visible` or the real name, #92); editing
  something whose container the person sees as `place not visible`, where
  neither the thing nor its changes may carry that container's ID.
- Also recorded: operation numbers are one counter for the whole
  inventory, so a person sees gaps where others did something they cannot
  see. The prototype shows how much that tells them; the owner decides
  whether it matters.
- Success: zero differences and zero leaks over 10 000 random sequences
  of 50 steps (4 people, 2 devices each, 3 circles); every scenario script
  passes. The rule that results is written into the data model.

### 2. Leaving and coming back

Member and Circle member hold one "joined" and one "left" each. The test
is whether one row is enough when someone leaves and comes back several
times.

- Carlos leaves, comes back and leaves again, with signatures made in each
  period. A device must refuse what his key signed while he was out and
  accept what he signed after coming back (#107); with one "left" that is
  emptied on return, it cannot tell the two apart.
- After returns: who has been in a circle the longest (#77), and whether
  he gets back the circles he left empty only if nobody changed them since
  (#88).
- His key stays the same across the periods, so a row alone may not be
  enough: a device sees the order in which things arrive, not when he
  signed them.
- Success: either one row passes every case, or the prototype shows the
  smallest change that does (for example, one row per period of
  membership, or a signature that names the period it was made in) and
  that change passes.

### 3. Deletion, undo and purge

- Trees 8 levels deep with mixed circles: private ones the person deleting
  is not in, members-level ones, and none. Each answer: another container,
  "I don't know", "gone with it" (#95), and a deletion where nothing
  visible was inside.
- Undo by whoever deleted and by an administrator, with moves and
  deletions in between, which must stay as they were left (#73). Undo of
  making private what everyone saw (#91): the trash copy comes back at the
  next content version, what was edited while private is lost, the photo
  comes back too.
- Purge on day 30, with one device offline for 29 days and another for
  31; homes emptied, "deleted place" in histories, deleted names (#96)
  still readable.
- Success: zero invariant violations; every device ends equal to a fresh
  download; undo by the deleter and by an administrator gives the same
  result.

### 4. Keys

- **Renewal with a device offline:** someone loses access, a device writes
  and makes the next version (#107); a device that was offline meanwhile
  comes back and must read pieces in both versions.
- **Two renewals at once:** two devices write in the same scope at the
  same moment and both make version n+1. The server must keep only one;
  the other device re-encrypts its write with the winner's key.
- **A private circle given to 100 things with photos, as one operation:**
  the device uploads every new piece first and then commits them in one
  request, so a cut leaves either all 100 changed or none. Cuts at random
  points, 1 000 times. Uploads never committed are removed after a while;
  a key renewal during the upload makes the commit fail, and the device
  must start again cleanly.
- **What it costs on the phone** (only measured, with no time limit):
  today the device downloads each full-size photo, encrypts it again and
  uploads it (#47): for 100 photos of about 3 MB, some 600 MB of traffic.
  The prototype measures it on the Motorola, and measures beside it an
  alternative: each photo has a key of its own, and only that key, wrapped
  with the circle's key, changes. The reason #108 gives fits it: whoever
  could read the photo had already seen it.
- Success: one key version after every race, every device reads
  everything, zero half-done operations; time and traffic measured for
  both ways on the Motorola over Wi-Fi.

### 5. Retries

Writes are online (#26), and Operation has no request ID. When the answer
is lost after the server committed, the device retries:

- a create is refused because the ID exists, and the app wrongly says the
  label belongs to something the person does not see (#113);
- a move is applied again after someone else moved the thing back;
- an edit fails on its own content version and looks like a conflict;
- a deletion or a batch runs twice.
- The prototype first shows these failures with the current model, then
  adds a request ID generated by the device and kept in Operation, so a
  retry gets back the first answer.
- Success: zero duplicates and zero wrong messages over 10 000 retried
  operations of every kind; the field goes into the data model.

### 6. The catalogue

- **Through a box nobody else sees** (scenario 5): a drill for sale inside
  Bea's private toolbox in bay 2. The entry must be the same whoever
  publishes it, Bea, who sees the toolbox, or Tomás, who does not:
  `place not visible → drill`, never the toolbox's ID or name.
- **The old name in clear after an edit:** when a name changes, the entry
  is published again. The old name must also leave the SQLite file, its
  WAL and its freed pages, and the old reduced photo is deleted. The test
  measures what that takes (`PRAGMA secure_delete`, a WAL checkpoint that
  may wait for readers, and what each costs in question 11), what the
  backups keep, and the window between the edit and the new entry. What
  the disk keeps in its freed blocks after a file is deleted is beyond the
  server's reach, and is written down as a limit.
- A public mark that the server forged or brought back from an older
  version: no device publishes under it (#93).
- Success: every case shows exactly what #93 says; the old name is not
  found anywhere in the server's files, byte for byte, once the new entry
  is in.

## B. The browser, on real devices

### 7. Passkey PRF with no connection (#105)

- Page: create a passkey with the PRF extension, derive from it the key
  that opens a test copy, install the page as an app, switch on airplane
  mode, restart the device, open it and unlock.
- Devices: Motorola and tablet (Chrome), laptop (Chrome and Firefox),
  Windows (Edge, Windows Hello with a virtual TPM). A phone cannot unlock
  the laptop with no connection: that link needs a relay on the internet,
  so a computer with no passkey of its own opens the copy with the phrase.
- Windows Hello in the virtual machines needs a virtual TPM (swtpm).
  On Linux, Chrome keeps the passkey in Google Password Manager; Firefox
  has no passkey store of its own there and there is no hardware security
  key, so Firefox on Linux opens with the phrase.
- Limit: each unlock comes shortly after the device was last online; a
  password manager that asks for the network after days offline is not
  covered.
- Success per device: 5 out of 5 unlocks offline after a restart, with
  browser and system versions written down; where PRF is missing, the
  phrase opens it instead.

### 8. The browser keeps the local copy

- Page: writes a 50 MB encrypted copy to IndexedDB, asks for persistent
  storage (`navigator.storage.persist()`), and shows what the browser
  granted. Installed and not installed, from two Pages projects: an
  installed app and a browser tab of the same origin share their storage,
  so one origin cannot test both. Firefox on Linux cannot install a page
  as an app, so there it runs only in a tab.
- Opened only on day 21: opening it earlier would reset the browser's
  count of days without use. Also checked after a browser update, and on
  the tablet with the disk filled to under 1 GB free.
- Devices: Motorola, tablet, laptop (Chrome and Firefox), Windows (Edge).
- Success: the copy is intact after 21 days on every device where the app
  is installed. This one starts first, since it takes three weeks.

### 9. Speed (#13, #66, #105)

- Data: 10 000 things, about 1 500 containers up to 8 levels deep and
  8 500 items, with names, codes and tags; 50 000 only to see where it
  breaks.
- Two ways to encrypt the copy: each row on its own, or rows in blocks
  (about 256 rows per block, rewritten whole on a change). The search
  index: built in memory when the copy opens, or kept encrypted beside it.
- Measured, with no targets set beforehand: the time from unlocking
  (once the key is available, after the passkey or the phrase) to the
  first search, from a keystroke to its results, and on the device to
  update the tree after moving a container holding 2 000 things within
  the same circles (#13), not counting the network.
- The numbers hold for WebCrypto's ciphers; if version 1 picks one that
  runs in WebAssembly, this question runs again. How long the phrase takes
  to open the copy depends on the algorithm chosen then, and is measured
  then.
- Devices: Motorola and tablet (the tablet is likely the slowest), laptop,
  Windows.
- Memory too: how much the copy and its index take when open, and whether
  the tablet's browser kills the page when the page's own scanner
  (question 10) opens the camera.
- Success: 10 runs of each way on every device, with the median and the
  slowest run, and a yes or no for the page surviving the camera. The
  owner picks the way with those numbers; if both are too slow, #66 is
  reviewed, as it says.

### 10. Scanning labels (#25)

- Page: the browser's barcode reader where there is one (Chrome on
  Android), a WebAssembly decoder elsewhere. A printed test sheet of QR
  codes (#25) with IDs of three lengths at label sizes from 10 to 25 mm,
  in good and in dim light, with the error correction level written down
  and 20 reads for each size, length and light. The camera needs a secure
  context, which the HTTPS page already is.
- The camera app: browsers do not let a page register a scheme such as
  `ubithings:` (only `web+` names), so a tiny Android app that registers
  it is built to check that the Motorola's camera and Google Lens open
  it. Also recorded: what they do with no app installed, since sending the
  ID to a web search would leak it.
- Success: 95% of reads within 1 s at the smallest size that still fits,
  on the Motorola and the tablet; a yes or no for the camera app.

### 11. Many inventories on one server (#36)

- 10 000 family inventories (300 things each) and 10 shop inventories
  (10 000 things), one SQLite file each; files opened on demand and the
  idle ones closed. 1 000 active devices syncing every 30 s.
- Where: the owner's rented server (2 dedicated cores, 8 GB). The server
  runs in a container limited to 4 GB of memory (the reference size), on
  the host's network, with the SQLite files on a mounted folder and a
  high limit of open files. The load comes from a second, temporary server
  in the same data center, also in a container, deleted at the end. The
  server's port opens in the provider's firewall only to that second
  server, and only during the test.
- Measured: memory per open inventory, time to open a cold file, time to
  answer a sync (95th percentile) with writes going on, open files, and
  how long a backup of every file takes while devices keep syncing (#43),
  made with SQLite's online backup (a plain copy of a file in use can be
  broken) inside the same container, so it counts against the same
  memory.
  Written down with the numbers: the share of reads and writes, how many
  inventories are active and how many idle, and the server type.
- Success: a number of inventories per server at a sync answer under
  200 ms. If SQLite falls short, the owner may change #36.

## Order

1. Question 8 first: it waits three weeks.
2. Questions 7 and 10: short pages that could change the design early
   (if offline unlock fails on Android, #105 changes).
3. Server, client core and harness, with question 5 first, since every
   other test retries through it; then 1, 2, 3, 4 and 6.
4. Question 9, with the client core in the browser.
5. Question 11, on the server.

## What it leaves behind

- For each question, a short result: the answer, the numbers, and the
  evidence ("verified on the Motorola Edge 50 Neo, Android <version>,
  Chrome <version>: ..."), with the change it brings to the decision log
  and the data model.
- One pull request to this repository with those changes. Then the
  prototype is deleted (#99).

## Decided by the owner

1. iOS stays out of the prototype. Safari is the strictest browser for
   storage and passkeys, so questions 7, 8 and the camera app of 10 stay
   open on iOS: the largest risk the prototype leaves.
2. The prototype's code lives in a separate private repository, deleted
   at the end.
3. The tiny Android app of question 10 is built.
4. Question 4 only measures the time on the phone; it sets no limit.
5. Question 11 takes a server of 2 cores and 4 GB as the stand-in for the
   hosted service.
6. Question 9 only measures; it sets no speed targets.
