# critter.rave

An interactive ASCII rave in a single HTML file. A crew of twelve animals dances under lasers, fog and strobes to chiptune music that changes style with the tempo, from dub at 82 BPM up to speedcore.

**Play it:** https://geoff-maddock.github.io/critter-rave/ (or open `index.html` in a browser). Click anywhere to start the sound.

## What's in it

- **Crew:** 12 animals, three on stage at a time. Click one to swap it.
- **Music:** chiptune tracks generated live with WebAudio. The genre follows the tempo: dub, house, techno, dubstep, hardstyle, jungle, gabber, breakcore and speedcore.
- **Scenes:** 9 one-press scene changes that set the tempo, crew, colours, lights and tone together, with slogans on screen. **B** goes back to the base scene.
- **Places:** the stage sits in one of 13 settings: warehouse, sound system yard, crypt, disco, bunker, festival field, jungle, hell factory, basement, deep space, rooftop, beach and underwater. Each scene picks its own, and **G** cycles through them.
- **Flybys:** clickable things that cross the screen, each with its own effect.
- **Secret songs:** each tempo hides two extra songs, unlocked with special moves. The **?** help panel has the hints.
- **Colour palettes:** **K** cycles through 14.
- **Camera tour:** **T** sends the camera on a sweep through the scene, starting with an establishing shot of the place and zooming in on its landmark, each critter, the LED wall, the speakers, the lasers and the crowd. It can loop or run once.
- **The party:** a panel for the Baseck / Xanopticon night at Collapse.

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
| `Esc` | Close panels |

No build step and no dependencies: everything is in `index.html`.
