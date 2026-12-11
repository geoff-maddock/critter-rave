# critter.rave

An interactive ASCII rave in a single HTML file. A crew of twelve animals (plus twelve unlockable dungeon monsters) dances under lasers, fog and strobes to chiptune music that changes style with the tempo, from dub at 82 BPM up to speedcore.

**Play it:** https://geoff-maddock.github.io/critter-rave/ (or open `index.html` in a browser). Click anywhere to start the sound.

## What's in it

- **Crew:** 12 animals, three on stage at a time. Click one to swap it.
- **Music:** chiptune tracks generated live with WebAudio. The genre follows the tempo: dub, house, techno, dubstep, hardstyle, jungle, gabber, breakcore and speedcore.
- **Scenes:** 9 one-press scene changes that set the tempo, crew, colours, lights and tone together, with slogans on screen. **B** goes back to the base scene.
- **Places:** the stage sits in one of 13 settings: warehouse, sound system yard, crypt, disco, bunker, festival field, jungle, hell factory, basement, deep space, rooftop, beach and underwater. Each scene picks its own, and **G** cycles through them.
- **Flybys:** clickable things that cross the screen, each with its own effect. A second set of **rave toys** flies past too: a binky, kandi, glowing gloves, a leaf (pass it left), a festival totem, a hula hoop, an inflatable banana, a rubber chicken, a glitter jar and somebody's lost phone. Catch all ten for TOY BOX.
- **Secret songs:** each tempo hides two extra songs, unlocked with special moves. The **?** help panel has the hints.
- **Colour palettes:** **K** cycles through 14.
- **Camera tour:** **T** sends the camera on a sweep through the scene, starting with an establishing shot of the place and zooming in on its landmark, each critter, the LED wall, the speakers, the lasers and the crowd. It can loop or run once.
- **VIBES:** a deeply unserious score. Dance moves, new crews, secret crew combos, flybys (the nan is worth 69, the error box 404), new places and scenes, tempo stunts and drops all score points, and quick actions chain into a combo up to x8. Ranks run from WALLFLOWER to ASCENDED BEYOND BPM, more than 25 glowsticks on the floor at once counts as littering and costs you (the count shows next to the beat light, and the crowd sweeps each stick up after 45 seconds), and **A** (or the `vibes` button in the top bar) opens a cabinet of 46 trophies. **Shift+A** turns scoring off and on. Collecting progress (places, scenes, flybys, moves, crews and so on) is saved between visits along with the trophies, and the cabinet shows how far along each one is, e.g. "visit all 13 places (9/13)".
- **The band:** every critter on stage plays its own part on top of the tune, in the same key and chords: SCRAPS punk guitar, KANDI sparkle arp, VESPER crypt organ, BUBBLES dub siren, RINSE breakbeat, WELLER tambourine, GRUMBO doom guitar, LILYPAD psy bass, HAKKUH hoover, MOPEY sad guitar, GLORIA disco strings and KRAH an acid 303. Swapping the crew changes what you hear, and each critter's instrument lights up over its head when it plays. **J** turns the instruments off and on, and the help panel (**?**) has sound settings: music, critter instruments, critter voices, and a switch for each critter. All of them are saved for next time.
- **Dance on the beat:** clicking a critter (or pressing 1 2 3) is judged against the music you hear: PERFECT!, GOOD, OFFBEAT (STYLISH) or SLOPPY. A perfect hit makes the critter hop and spin, and perfects in a row build a streak worth more each time (a double spin from 5 in a row). A beat light next to the crowd meter helps you find the one.
- **Drops that hit:** during the build-up the lasers switch on, spin faster and close in, and the strobe speeds up until it takes over on the last beat. On the drop, four flame jets and two CO2 cannons fire at the front of the stage, confetti cannons go off from the sides, the camera punches in and the first eight kicks flash. The flames keep firing in pairs every two beats, with a second CO2 blast halfway through.
- **Random events:** every minute or two something happens on its own (or press **Y**): a POWER CUT where only glowsticks and lighters stay lit and the music goes muffled; a NOISE COMPLAINT where you have to get the tempo down (or mute) before the cops arrive, or they cut the power; a CONGA LINE; a STAGE INVADER you can click to let them stay before security drags them off; and RAVE NAN crowd surfing (click her to say hi). Don't want them? Switch random events off under PARTY SETTINGS in the help panel (**?**); it's saved for next time, and **Y** still sets one off on demand.
- **On a phone:** narrow screens get bigger text, a two-row button dock at the bottom (drop, scene, tempo, flyby, lasers, fog, strobe, event, menu) and a MENU with every control. Pinch to zoom, swipe up or down with two fingers to change the tempo, hold a critter to swap it, and turn on the tilt camera in the menu to look around by tilting your phone. A perfect beat and the drop give a little buzz.
- **Share links:** press **U** (or the share button) to copy a link to your exact rave: scene, the three critters, place, colours, tempo and lights, all packed into the link's `#rave=` part. On a phone it opens the share sheet. Anyone who opens the link lands in the same rave.
- **Screensaver:** leave it alone for two minutes (or press **Z**) and the controls hide, the camera tour loops, and the rave drifts through scenes, crew swaps and flybys on its own. Any key, click or real mouse move brings you back, and that first input only wakes it. Nothing that happens while it runs counts toward vibes or trophies.
- **Grab and throw critters:** drag a critter along the stage and drop it on another spot to swap places. Fling it down off the front of the stage (or drop it over the crowd) for a STAGE DIVE: it flies into the pit, the crowd throws their arms up and passes it overhead, then tosses it back onstage. Two trophies: MUSICAL CHAIRS and STAGE DIVER.
- **DJ moves:** a DJ deck on the left edge. **Q** sweeps a filter down and back up over four beats, or press the slider and drag anywhere across the screen to ride the filter yourself. **W** throws the next beat into an echo while the mix dips, **D** stutters the mix in 16ths then 32nds, and **Backspace** is the REWIND: the tune cuts with a wiki-wiki spin-back, the crowd throws its hands up shouting WHEEL UP, and it comes back in at the top of the drop with an airhorn. On a phone they're in the MENU. Don't want the deck on screen? **Shift+D**, or the switch under PARTY SETTINGS in the help, hides it (the keys still work) and it stays hidden next time.
- **Dance battles:** press **shift+B** (or pick it in the MENU) to pit the left critter (you) against the right one. You don't have to know the key: about a minute into a party the right-hand critter calls you out with a speech bubble and a CHALLENGES YOU banner with an ACCEPT button (tap it on a phone). Ignore it for 14 seconds and it calls you a chicken, then tries again a few minutes later. The crowd sometimes shouts for a dance-off too. In the DUNGEON CRAWL the monster on the right is a **boss**: it calls you out soon after you arrive, with a taunt of its own, and the fight opens with a roll for initiative (each side rolls a d20, and the higher roll starts five points ahead for every point of difference, with a bonus for a natural 20). Bosses are tougher dancers. Beat one for BOSS SLAYER, and five different ones for DUNGEON MASTER. Don't want them? Untick **dance battles** under PARTY SETTINGS in the help panel (**?**): that stops the challenges and the crowd's dance-off requests, makes shift+B do nothing, and ends a battle that's running. They're on by default, and the choice is saved for next time. A HOW TO DANCE BATTLE card explains the rules during a two-bar countdown, then there are four 2-bar turns, rival first. A banner says whose turn it is, a NOW! pulse over your critter marks each beat, and a beat tracker shows what each beat scored (* perfect, + good, ~ offbeat, - sloppy, x too fast). At the end a results box shows the final score and every round. On your turns, click your critter on the beat to change moves: PERFECT, GOOD and stylish OFFBEAT hits score, a move you haven't used this turn adds a NEW MOVE bonus, and tapping faster than the beat costs you. The crowd cheers each round, leans toward whoever is ahead, and picks the winner. The rival gets better every time you beat it. Four trophies, including FLAWLESS.
- **Solo steps:** every so often one critter asks for the floor to themselves. Say yes (click YES or press Enter) and the other two leave the stage, the room dims, and arrows slide down four lanes on the stage floor toward a line at the front. Hit each as it reaches the line with the arrow keys (or D F J K), or tap the lane on a phone. The target arrow lights up in its lane colour when you hit it (rainbow for PERFECT) and flashes red when you miss or press with nothing there, with EARLY or LATE when you were close. There are three 8-bar levels, WARM UP, PEAK TIME and FINAL FLOOR, each graded S to D. Esc or QUIT stops. It can't be started on demand: it only comes as an offer, and you can say no.
- **In sync:** when your click puts all three critters on the same dance (the genre's own move works for everyone), they step in for a high-five, the crowd shouts CHOREOGRAPHY and you get a VIBES bonus, doubled during the drop. Two out of three gets a hint over the odd one out. Three trophies.
- **The dungeon (unlockable):** now and then a d20 rolls across the sky. Click it to roll; every miss adds +1 to your next roll, and a 20 opens a portal to the dungeon. Twelve monsters from the open D&D rules (the SRD) live down there, each with their own style, body, three moves, voice and instrument. They stay hidden until you earn them: the portal brings out the owlbear, and each of the others comes out when you earn a particular achievement (the crew panel lists the locked ones and what each needs):
  - **BRAMBLE the owlbear** (BARDCORE, lute): feathered bard's cap, lute solo, bear hug, a full owl head swivel
  - **GLOOP the gelatinous cube** (LIQUID DNB, liquid keys): a wobbling jelly cube with a skull, a sword and coins inside
  - **CHESTER the mimic** (MASKED DJ, treasure bells): a treasure chest on little legs whose lid is a mouth full of teeth
  - **SNIK the kobold** (TRAP, trap hats): makes trap music and actual traps, worships dragons
  - **EMBER the red dragon** (POWER METAL, power chords): wing flaps and real fire breath
  - **MORT the lich** (DUNGEON SYNTH, dungeon organ): skull, crown and robes, levitates
  - **VELVET the vampire** (DARKWAVE, harpsichord): fangs, slicked hair and a swirling red-lined cape
  - **GRIZ the goblin** (HYPERPOP, hyperpop synth): goblin mode, sneaking, and holding up a SHINY coin
  - **BRONK the minotaur** (HARD TECHNO, war drums): horns, a nose ring, charges and flexes
  - **GORGIA the medusa** (BALLROOM, vogue snaps): snake hair; vogue hands, death drops, and STONE GAZE, where she freezes into a new pose on every beat
  - **OAKLEY the treant** (ORGANIC HOUSE, kalimba): a walking tree with a leafy crown and a mossy beard
  - **FLICKER the will-o'-wisp** (TRANCE, trance supersaw): a floating ball of light whose hands are two little motes
  
  The DUNGEON CRAWL scene has a place of its own, THE DUNGEON: flagstones and straw, stone walls hung with banners, torches up both sides, a tavern bar on the left wall, jail cells with glowing eyes on the right, a candle chandelier, a dragon skull over the LED wall and a pile of treasure by the crowd. It brings a different party of three each time you pick it, from the monsters you've unlocked so far: the tavern, the dragon's lair, the crypt and the labyrinth. After the unlock the d20 still rolls by for bonus points. Five trophies, including NATURAL 20 and FULL BESTIARY.
- **Full night mode:** press **shift+N** (or pick it in the MENU) for doors at 22:00 and sunrise at 06:00, squeezed into about twelve minutes. A clock runs along the top while the night plays all nine scenes in order, from the dub yard at 82 BPM to speedcore doom at 250, the tempo creeping up the whole way (nudge it and the night keeps your nudge until the next set). At 06:00 everyone spills out onto the festival field, the music comes down to 100 BPM and the sun comes up. Then you get a score card for the night: vibes earned, peak times, crowd requests, perfect beats, syncs, battles won and how often you emptied the room, with up to five stars, a review, and your best night saved for next time. Three trophies, including ALL-NIGHTER.
- **The crowd:** a crowd meter at the bottom left fills with everything you do and cools off over time. Fill it for **PEAK TIME** (16 seconds of double points, confetti and a crowd surfer); let it drain and the crowd yawns, checks their phones and drifts away. Every so often someone shouts a request ("MORE FOG!", "WE WANT THE DUCK", "TAKE US TO THE BEACH!", "PLAY SOMETHING SAD") with a hint and a timer: do it for a bonus, ignore it and get booed. The crowd only runs while scoring is on, and sits at a calm middle during the tour or with the controls hidden.
- **The party:** a panel for the Baseck / Xanopticon night at Collapse.

- **Version:** the help panel (?) shows the version you're looking at in its top border, for example `v1.26 (2026-12-09)`. The number is the build (the commit count) and goes up with every release. A git pre-commit hook in `.githooks/` stamps it into `index.html` whenever the page changes; turn it on once per clone with `git config core.hooksPath .githooks`.

## Keys

| Key | Does |
|---|---|
| `?` | Help |
| `H` | Hide or show the controls |
| `V` / `Shift+V` | Next or previous scene |
| `B` | Back to base |
| `G` / `Shift+G` | Next or previous place around the stage |
| `K` / `Shift+K` | Next or previous colour palette |
| `N` | Next unlocked song |
| `T` | Camera tour: loop, then once, then off |
| `Shift+T` | Camera tour, one time through |
| `P` | Send a flyby |
| `Y` | A random event right now |
| `U` | Copy a share link to this exact rave |
| `Z` | Screensaver (also starts after 2 idle minutes) |
| `Q` `W` `D` | DJ: filter sweep, echo throw, stutter |
| `Backspace` | DJ: rewind (wheel up!) |
| `Shift+B` | Dance battle |
| `Shift+N` | Full night mode, 22:00 until sunrise (again to stop) |
| `Shift+D` | Show / hide the DJ deck |
| `J` | Critter instruments on or off |
| `A` | Trophy cabinet and score |
| `Shift+A` | Turn scoring on or off |
| `Esc` | Close panels |

No build step and no dependencies: everything is in `index.html`.
