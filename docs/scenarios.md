# Scenarios

Real situations that UbiThings has to handle. Every decision in
[decisions.md](decisions.md) is walked through all of them before it is
adopted, not only through the case that raised it (#98): a rule that solves
one scenario and breaks another is not adopted. Later, each scenario becomes
an acceptance test.

Numbers such as (#64) point to the decision log.

## The people

- **The home inventory.** Dad and Ana, both administrators; their children
  Leo (14) and Sofi (7), members; and Ana's brother Carlos, who lives with
  them, a member too.
- **The shop inventory.** Bea runs a small hardware store; her employees
  Tomás and Luz are members. Customers open the public catalogue, with no
  account.

Circles (#89) are named after the people in them, not after places:

| Circle | Level | People |
|--------|-------|--------|
| Dad | members | Dad (administrator) |
| Dad's private things | private | Dad (administrator) |
| Family safe | private | Dad (administrator), Ana, Leo, Sofi |
| Ana, Leo, Sofi | private | one circle each, with that person as administrator |
| Carlos | private | Carlos (administrator) |
| Bikes | members | Carlos (administrator), Leo |

## 1. Sofi's three toys

Dad registers the closet in the children's room, a cube inside it, and
Sofi's doll, ball and puzzle, with the cube as their home.

1. Dad creates the cube from inside the closet: the closet is preselected
   as its parent. The house, the room and the closet are fixed; the cube is
   movable (#14).
2. Sofi takes the ball to the yard. Ana picks the yard as the destination,
   or scans its label (#34). The app shows the ball out of place: it is in
   the yard and its home is the cube (#16). The move is recorded (#19).
3. Dad, at the supermarket with no signal, opens the app with his
   fingerprint (#105), searches "ball" and finds it in the yard, with its
   photo at a reduced size (#26, #27).

Nothing here needs a circle: most things never have one (#89).

## 2. 150 things, then more people

Dad registers 150 things in five areas (tools, kitchen, documents, toys,
sport) while he is alone in the inventory. Later Ana joins as an
administrator and Carlos as a member; with the grandparents, seven people
end up sharing it.

1. The five areas are containers and tags, not circles. Only what someone
   needs to protect gets a circle.
2. Dad wants nobody else to edit his tools. He creates the circle "Dad" at
   the members level and gives it to his toolbox; the app offers to give it
   to what is inside too, and he accepts: the 40 tools join it (#91). His
   tools in the garage, outside the toolbox, he selects in one batch and
   gives them the circle at once (#97).
3. Carlos sees, searches and moves Dad's tools, but cannot edit or delete
   them (#57). He may put his tape measure in the toolbox, or create it
   there: it does not join "Dad", since he is not in it (#56). Ana, an
   administrator of the inventory, can change that circle or take things out
   of it (#58).
4. With seven people nothing changes: what each person sees depends only on
   the circle of each thing, never on walking the tree (#89).
5. To go faster, Dad prints a sheet of labels and sticks them on the boxes
   first. Scanning one, whose ID the inventory does not know yet, offers to
   register the box with it (#113).

## 3. The safe with four small boxes

The safe, fixed inside a bedroom wall, holds four small boxes: one each for
Ana, Leo, Sofi and Dad. Carlos must not learn that the safe exists.

1. Dad creates the circle "Family safe" as private, with himself as its
   first administrator, and adds Ana, Leo and Sofi (#59, #76). He creates
   the safe in that circle.
2. He creates the four small boxes inside the safe; each starts in "Family
   safe", because he belongs to it (#56). He creates a private circle for
   each child, adds them, makes each one its administrator, gives each box
   its circle (#91), and leaves those circles (#77). Only Sofi now sees
   Sofi's box; what she creates inside it takes her circle (#56).
3. Carlos's device never receives the safe, the boxes or what belongs to
   their circles (#60); only something with no circle kept inside them
   reaches him, as in steps 4 and 5. Ana, an administrator of the inventory,
   does not see Leo's box either: she is not in his circle (#60). Nor can
   Dad, who runs the server, read what it stores: since he left the circle,
   what Leo writes in it uses a key that only Leo's devices hold (#60,
   #107). Serving an altered web UI could get it; the signed native apps
   narrow that (#47). Were the home install without HTTPS, Carlos could
   alter the web UI on its way from the home network and get it too. The web
   UI would warn about that, though an altered one could hide the warning
   (#106).
   If the family uses the native apps, he cannot (#111).
4. The passports have no circle, and Dad keeps them in the safe. When he
   moves them in, the app offers "make them private too?" (#90). If he
   says no, Carlos still finds them, with the path `place not visible →
   passports`: he learns that they are in a place he cannot see, not which
   place or where (#92).
5. Dad also keeps the papers folder, with no circle, in the safe, and says
   no again: Carlos sees `place not visible → papers folder`. The birth
   certificate Dad later creates inside the folder starts in "Family
   safe", the closest circle around it that he belongs to (#56), so Carlos
   never sees it. Whatever Carlos creates in the folder starts in no
   circle: he belongs to no circle on the path he sees.

## 4. The seven-year-old

Sofi is a member: she may add, move, edit and delete whatever has no circle
(#41).

1. She hides the TV remote in her toy box, which is in her private circle.
   Moving it changes only its place (#90): the family still finds it, with
   the path `place not visible → TV remote`. The app offers to make it
   private too, and she can say yes, because she may edit it (#91). That is
   the price of letting every member edit what has no circle. Since the
   whole family saw the remote, the change goes to the trash, and Ana or Dad
   can undo it until the purge; only what they already saw comes back (#54,
   #91). If Sofi renamed it meanwhile, it comes back as the family saw it:
   they do not hold her circle's key (#73). The same goes if she makes the
   whole house private.
2. She deletes the children's room by mistake. The app lists the fixed
   closet inside (#71) and asks where what the room held is now, with no
   default answer (#64); she picks "gone with it". What she may delete is
   deleted; what belongs to circles she is not in goes to Unplaced (#95).
3. She closes the app without undoing. Later, Ana finds the deletion in the
   trash and recovers it: the room comes back with everything the deletion
   moved or deleted, except what someone moved or deleted since (#54, #73).
4. In her box she keeps a drawing for Ana, tagged "for mom". The tag is
   text inside the drawing's content, encrypted with her circle's key, so
   nobody else sees it, not even among the tags the app suggests (#114).

## 5. Bea's hardware store

The store has a sales floor with aisles and bays, and a warehouse whose
stock is not for sale.

1. Bea, an administrator, marks the sales floor as public (#93). The
   warehouse is not public.
2. A customer opens the catalogue link with no account and searches
   "drill": they see its name, code, photo, quantity, tags and place, with
   a path that starts at the public place: `sales floor → aisle 3 → bay 2`.
   They do not see notes, home, history or people (#93).
3. Tomás carries a box of drills from the warehouse to bay 2. The drills
   appear in the catalogue by themselves: his device, or the next one of the
   store to sync, publishes them, since the server cannot read them (#93).
   When the box goes back, the server takes them out. This is the one case
   where moving changes who sees (#90): the catalogue is a window on a
   place.
4. Bea keeps her own things in the back office, in her private circle.
   Even if she leaves one on the sales floor, it never appears in the
   catalogue (#93). If she leaves her private toolbox in bay 2 with a drill
   for sale inside, the drill appears as `place not visible → drill`, and
   the toolbox does not (#92, #93).
5. Tomás may edit the sales floor, so he could make it private, and what
   is on it too (#91). Until Bea undid that from the trash (#54), the
   catalogue would show what he left with no circle as `place not visible
   → drill`, and lose the rest (#92, #93).
6. A shop is welcome as long as it needs no business features: no
   invoicing and no suppliers (#9).
7. The catalogue is the one content the server holds in clear, and it is
   public on purpose (#93). Still open: its link, and what anonymous
   visitors may load (#48). A home install has to be reachable from outside
   the home (#52).
8. Bea runs the store's install on the back-office computer, with no
   HTTPS, and uses it there in the browser, at `localhost`. Tomás and Luz
   pair the Android app once, scanning the QR code that computer shows;
   from then on nobody on the store's Wi-Fi can read or change what their
   phones send (#111). From a browser on their phones they would get the
   warning (#106).

## 6. Carlos leaves the inventory

Carlos moves out. He is the only person in the circle "Carlos", where his
ring is; he is the administrator of "Bikes", with Leo; and he created
things that have no circle.

1. Before he leaves, the app warns him that "Carlos" still holds things and
   nobody else is in it (#63). He deletes the ring (it leaves with him), or
   takes it out of the circle.
2. Leo, the only one left in "Bikes", becomes its administrator (#82).
3. The things Carlos created with no circle stay as they are. Nothing moves
   anywhere (#90).
4. The copy of the inventory on his phone is deleted at the next sync, with
   its keys (#65); what the inventory writes from then on uses a new key,
   and what he already saw is not encrypted again (#107, #108). If he comes
   back and nobody changed "Carlos", he gets it back (#88).
5. Before leaving, he could export what he sees, to keep: an archive with
   a JSON file and the photos, which opens without the app. The app asks
   for his phrase and warns him that whoever gets the archive reads all of
   it (#100). It holds nothing of "Family safe", where he is not, and the
   passports appear in it as `place not visible → passports` (#92).

## 7. The broken plastic box

In the laundry room, a plastic box holds two small boxes (screws,
batteries), some loose things (tape, glue) and Carlos's ring, which Ana
cannot see.

1. The box breaks. Ana puts everything into a new box, registers it, and
   deletes the old one without moving anything in the app first. The app
   asks where what it held is now (#64); she answers "in another
   container: the new box". Had she first moved in the app what she sees,
   the old box would hold nothing she sees: the app would ask nothing, and
   the ring would go to Unplaced (#95).
2. Only what was directly inside moves: the two small boxes travel with
   what they hold (#15).
3. The ring follows her answer to the new box, though she does not see it
   (#95). She never learns it was there.
4. Carlos sees the ring in the new box, with "was in: plastic box, deleted
   by Ana" in its history (#96).
5. Had Ana answered "I don't know", everything would have gone to Unplaced,
   the ring included (#94). Had she undone the deletion, the plastic box
   would have come back with everything in it, the ring too, unless
   Carlos had moved it meanwhile (#73).

## 8. Ana throws away a drawer with Dad's things

A drawer in the hall holds batteries with no circle, Dad's multimeter in
the circle "Dad" (Ana sees it and may move it, but not delete it), and
Dad's watch in "Dad's private things", which Ana does not see.

1. Ana throws the drawer away and answers "gone with it" (#64). The drawer
   and the batteries are deleted.
2. The multimeter cannot be deleted by her: it goes to Unplaced, and the
   app lists it: "you cannot delete these; they stay in Unplaced" (#95).
3. The watch goes to Unplaced too, and the app never mentions it (#95).
4. Dad finds both in Unplaced, each with "was in: drawer, deleted by Ana"
   (#96), even once the purge has removed the drawer. Unplaced says the
   truth: nobody knows where they are now.
5. If Ana really wants the multimeter gone, she first takes it out of the
   circle "Dad", which she may do as an administrator of the inventory
   (#58), and then deletes it.

## 9. A duplicate container, deleted and undone

Leo registered "garage shelf" twice. He means to delete the empty one but
deletes the one with 12 things.

1. The app asks where its contents are now; he answers "I don't know", and
   the 12 things go to Unplaced (#64, #94).
2. He notices and undoes it right away: the shelf comes back, and the 12
   things go back into it (#73).
3. Had Dad moved one of them from Unplaced to the workbench before the
   undo, that one would stay on the workbench (#73).
4. Deleting the empty duplicate asks nothing: there is nothing inside that
   he sees.

## 10. Moving house

The family moves from the old house to a new one. Houses, rooms and
built-in closets are fixed; boxes and furniture are movable.

1. Dad creates the new house and its rooms. A fixed room cannot be moved
   into the new house (#14, #70): it is a different room.
2. He moves each box and each piece of furniture to its new room, and each
   carries what it holds (#15). A fixed shelf inside a cabinet on wheels
   goes with the cabinet (#70).
3. When the old house holds only what stays behind, Dad deletes it. The app
   lists the fixed containers inside that he sees (#71) and asks once where
   what it holds is now (#64); he answers "gone with it", true of all that
   is left: the built-in closets.
4. Leo's private box, forgotten in a closet, is not deleted: Dad does not
   see it, so it goes to Unplaced (#95). Leo finds it there with "was in:
   closet, deleted by Dad" and moves it to his new room. A fixed container
   that lands in Unplaced may leave it too (#70).
5. While unpacking, Ana creates the temporary place "boxes to unpack" in
   the new hall. Once it has held nothing for some days, the app deletes
   it, and it waits in the trash, where an administrator can undo it until
   the purge (#17). Had Leo's private box still been there, the place would
   not have been empty, though Ana could not see why.

## 11. A box given away

Ana gives her cousin a box of baby clothes, with everything in it.

1. She deletes the box and answers "gone with it" (#64).
2. Dad's old camera, in the circle "Dad", was in the box too. She cannot
   delete it, so it goes to Unplaced and the app lists it (#95). She takes
   it out of the box before giving the box away.
3. A "given away" state would say more than a deletion, but item states
   come after the MVP; until then, the deletion and its trace in the
   history (#96) tell the story.

## 12. Two devices with no connection

Dad is at a cabin with no signal; Ana is in the basement, also offline.

1. Both phones hold the whole inventory that each one may see, so both
   search and browse (#26, #27). The app says "offline" (#31).
2. Dad tries to move the lantern: the app does not save the move, because
   changing anything needs a connection (#26).
3. Back online, he moves it, and Ana's phone catches up at its next sync
   (#32). The two never diverge, and nobody resolves a conflict.
4. A move of a place Carlos does not see sends nothing to Carlos's phone
   (#92).

## 13. A label that outlives a change of server

Dad started on an old laptop at home and printed 60 labels. Two years later
he moves to the hosted service.

1. He copies the inventory's database file to the hosted service (#68).
   Its content is encrypted already, so Leo's private box moves too, and
   so do the keys shared with each of them, sealed to their own (#109).
   Each of them signs in there, and their phones prove they hold the keys
   the inventory keeps for them (#68); Leo's devices read his box on the
   new service. An export would not do: it is a copy to read, of what Dad
   sees (#100).
2. The labels carry only `ubithings:<ID>`, with no domain (#20, #25), and
   the IDs survive the move, so every label keeps working.
3. Later, a new major version redoes the data model. The server migrates
   the structure of the inventory's file, and each device the content it
   reads (#101), so the IDs, and the labels, survive again.
4. Had he stayed at home, the upgrade would have made a copy before
   migrating (#102).

## 14. A member joins and leaves a circle

Carlos joins the inventory; later he is added to "Family safe", and then
he leaves it.

1. When he joins, Dad's phone asks for Dad's phrase (#105) and checks
   Carlos's key in person, by scanning the QR code his phone shows, and the
   inventory's key goes into the copy of Carlos's keys (#107, #109). Then
   his device downloads everything he may see: all but the private circles
   he is not in (#27, #60).
2. Added to "Family safe" by someone in it, who types their phrase (#105),
   he receives what belongs to it, and its key, with its earlier versions,
   goes into his copy (#107); leaving it, that is deleted from his devices
   at the next sync (#89), and what the circle writes from then on uses a
   new key (#107). The things whose container belongs to it are sent again,
   since their path changes (`place not visible` or the real name, #92).
   Nothing else is sent or deleted, and nothing moves (#89, #90).
3. Removed from the inventory, his whole copy is deleted (#65).

## 15. Restoring a backup

The disk of the home server fails, and Dad restores last night's backup
(#43): the inventory comes back as it was then, and this morning's moves
are lost.

1. The phones hold a copy newer than the server. They must drop it and
   download it again instead of catching up.
2. Each phone notices it: the server no longer has the last operation the
   phone knew, so it drops its copy, downloads it again and says the server
   went back to an earlier copy (#32). Backup and restore in the MVP is
   still open (#46).
3. The backup does not hold the server's key (#111): the restored server
   has a new one. Each native app stops, says the server changed, and
   pairs again with the QR code on the server's computer.

## 16. A stolen phone

Ana's phone is stolen at the market, locked.

1. The copy of the inventory on it is encrypted, and opens only with Ana's
   fingerprint or her phrase (#105). Her phrase is long, since whoever
   copies the phone's storage can try phrases with no limit.
2. From her computer, Ana signs the phone out. If it ever connects again,
   its copy and keys are deleted (#65), and the keys the phone held get a
   new version (#107).
3. She signs in on a new phone. Her password only signs her in (#105): her
   computer scans the QR code the new phone shows, and the new phone opens
   the copy of her keys (#107, #109).
4. At home, someone takes Ana's phone while she sleeps and opens it with her
   finger, or with the phone's code if they know it. They can look at what
   she sees, screen by screen. Without her phrase they cannot export it, add
   a device to her keys, or add anyone to her private circles or to the
   inventory, and without it or her recovery key they cannot change it
   (#89, #100, #105, #107).
5. Afraid that someone saw her type her phrase, Ana changes it on her
   computer. Her tablet, offline at home, still opens with the old one; at
   its next sync it asks her for the new one, checks it and forgets the old
   one (#105).

## 17. A laptop in for repair

Leo takes his laptop in for repair, and the technician copies its disk,
browser profile included.

1. The copy of the inventory in the profile is encrypted, its search index
   and keys included (#105). Without Leo's passkey or his phrase, it says
   nothing: neither what he has nor where.
2. The technician can try phrases with no limit, which is why the phrase is
   long (#105).

## 18. A breach of the hosted service

Someone breaks into the hosted service and dumps its whole database.

1. The dump holds the structure: which thing is inside which, the circles,
   the marks, the dates, who belongs to each inventory and the accounts'
   emails. Every name, note and photo in it is encrypted (#47). It does not
   say what there is in a house, nor where, and it holds no address.
2. It still says how many things an inventory has and when they change. That
   is accepted, and said as it is (#47).
3. The copies of each person's keys are in it too, encrypted for their
   devices and their recovery key, which the app generated, so it cannot be
   guessed (#109).
4. If the intruder keeps control of the server for a while, they cannot slip
   in a key of their own, since keys go only to devices checked in person
   (#107), nor open a family's house to a catalogue, since the devices
   publish only under a public mark signed by an administrator (#93), nor
   hand a phone an old name or note in place of one it already saw (#47). In
   Bea's store, whose sales floor is open, it could move stock from the
   warehouse onto it, as it can move anything. They could serve an altered
   web UI that steals the keys of whoever opens it, or delete and move
   things. Encryption does not stop that; the signed native apps narrow the
   first, and backups the second (#43, #47).

## 19. The house burns

The house burns down at night. The family gets out unharmed, with nothing:
the phones, the tablet and the computer that runs the home install burn.
They need the inventory for the insurance.

1. Dad sets up a new computer and restores the last backup, kept outside the
   home (#43, #44). It holds the structure and the encrypted content (#47),
   not the server's key: the new computer is a new server, and each new
   device pairs with it once (#111). With the hosted service, this step is
   not needed: the data was never in the house.
2. He signs in on a new phone; recovering his account by email gives back
   the account, not the data (#109). His recovery key, on paper at the
   grandparents' house, opens his keys, and the inventory comes back whole.
   Had it been in a drawer at home, it would have burned with the house.
3. Ana lost her recovery key. She gets a new key of her own, which Dad's
   phone checks in person, and the keys they share come back into her copy:
   the inventory's and the one of "Family safe" (#107, #109). What only her
   own private circle held cannot come back: its things stay in their places
   and with their labels, shown as unreadable, until she writes them again
   or deletes them (#109).
4. Sofi, at 7, is a user like anyone else (#110): her private circle comes
   back with her recovery key, wherever she or her family keep it, or is
   lost like Ana's.
