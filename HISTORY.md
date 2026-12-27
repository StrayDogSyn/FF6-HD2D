# Development history

**[Final Fantasy VI HD-2D](README.md)** by saieno / Saieno Studios

Development began around **September 2018**. The original notes cover
nine milestones, **0.1.0** through **0.9.0**, and the first public release,
**1.0.0**. Each series below starts with its most recent changes.

The code, tests and development notes helped reconstruct the early
experiments and individual fixes. Prototype numbers (**0.0.1** onward)
and patch numbers were assigned for this history. Each milestone
starts a new sequence, so **0.1.1** follows **0.1.0**.

*Italic dates* estimate when each version came together. The two dates
in **bold** come from project records for the scripted playthrough and
the town map audit.

| Versions | Approximate date range | Highlights |
| --- | --- | --- |
| [1.0.0](#100--first-public-release) | *26 December 2026* | First public release |
| [0.9.0–0.9.19](#versions-0900919--3-october-2026--22-december-2026) | *3 October 2026* – *22 December 2026* | Opening, airships, weather and packaging |
| [0.8.0–0.8.21](#versions-0800821--6-june-2026--28-september-2026) | *6 June 2026* – *28 September 2026* | Dialogue, menus, camera and performance |
| [0.7.0–0.7.19](#versions-0700719--26-february-2026--30-may-2026) | *26 February 2026* – *30 May 2026* | Windows, town repairs and night lighting |
| [0.6.0–0.6.16](#versions-0600616--15-november-2025--17-february-2026) | *15 November 2025* – *17 February 2026* | Battle magic, the factory and airship decks |
| [0.5.0–0.5.22](#versions-0500522--28-march-2025--11-november-2025) | *28 March 2025* – *11 November 2025* | Save recovery, music import and the opera |
| [0.4.0–0.4.20](#versions-0400420--26-july-2024--12-march-2025) | *26 July 2024* – *12 March 2025* | Widescreen battles, effects and cinematics |
| [0.3.0–0.3.30](#versions-0300330--13-may-2023--12-july-2024) | *13 May 2023* – *12 July 2024* | Towns, caves, the Phantom Train and battle tests |
| [0.2.0–0.2.25](#versions-0200225--4-june-2022--24-april-2023) | *4 June 2022* – *24 April 2023* | Options, controls, ROM checks and town tests |
| [0.1.0–0.1.25](#versions-0100125--13-march-2021--28-may-2022) | *13 March 2021* – *28 May 2022* | First playable build, battles, world map and test tools |
| [0.0.1–0.0.21](#planning-and-prototypes-0010021--15-september-2018--26-february-2021) | *15 September 2018* – *26 February 2021* | Map tests, first renders and frame timing |

## 1.0.0 — First public release

*26 December 2026*

* Animated the Phantom Train’s wheels and connecting rods during the boss
  fight. The wheels make one full turn every 24 frames.
* Fixed the train’s defeat animation on widescreen displays. The section
  beyond the right edge of the original picture now fades with the engine.
* Tuned cloud shadows and wind-blown dust across 65 daylight maps. Removed
  light beams from these scenes and made the wind die down as rain sets in.

### Playing 1.0.0

* Choose your own SNES ROM on first launch. The player remembers it and
  checks it again if the file changes. Press **F1** to switch between HD-2D
  and the original picture during play.
* US 1.0 has full HD-2D support. US 1.1, Japan 1.0, Day Night Cycle and
  RoSE 1.13 have partial support. Unrecognised scenes
  fall back to the original picture.
* The Linux and Windows players require OpenGL 4.5. The Windows build was
  tested under Wine on Linux before release and on a Windows PC afterwards.

### Development through 1.0.0

| Project history | Count |
| --- | ---: |
| Commits on `main` | 2,216 |
| Additional commits on side branches | 913 |
| Total commits across all branches | 3,129 |
| Automated tests in the default Linux suite | 194 |
| Build commands | About 5,900 |
| Test suite runs | About 780 |
| Commands that launched the game for screenshots or checks | About 4,000 |

The last three figures are estimates from the development machine’s logs.
Some logs are missing, and a few commands counted as builds may never have
started one. A single test run can launch the game several times.

## Versions 0.9.0–0.9.19 — *3 October 2026* – *22 December 2026*

The opening march and world map flights gained new models. The
scripted playthrough supplied saved scenes for
checking changes before release.

### 0.9.19 — Fixes to the automated playthrough

*22 December 2026*

* Retried conversations with moving characters until the dialogue
  actually opened.
* Taught the runner to read the current party leader after a switch and
  recalculate its path after a jump across the same map.
* Kept the Lete River choice active throughout the raft ride. The runner
  now answers the same junction again if the raft loops back.
* Fixed the RoSE route in South Figaro. It now checks that Locke stole
  the uniform and the passage guard actually left.

### 0.9.18 — One turn of the Phantom Train’s wheels

*19 December 2026*

* Compared the moving wheels with the outline of the Phantom Train in
  battle. The track still had to show through the gaps.
* Checked the brass linkage for gaps through
  one full turn. Every frame had to be
  distinct and the next turn had to start on the same picture.
* Extended the roof and body separately on widescreen displays.
  The roof repeats every 16 pixels and the lower section every 64.
  Using the same spacing for both left a seam at the right edge.
* Darkened the far end of the train
  gradually. Kept the first column beyond the original picture at
  full brightness so the join stays hidden.

### 0.9.17 — Player packages

*14 December 2026*

* Split the player and developer executables. The player uses the ROM you
  select and ignores developer overrides left in a settings file.
* Resolved paths to shaders, fonts and tables from the executable’s
  folder. Moving the package to another drive no longer broke those
  paths.
* Kept saves, settings and cached programs in the user’s data folder so
  the installation could stay read-only.
* Added a low video memory warning with a retry option so players could
  close other applications. Skipped the warning if the driver couldn’t
  report free memory.
* Added a packaging test that installs the player in a clean folder,
  checks the Linux file hashes and tries a developer-only command.

### 0.9.16 — First launch and older settings files

*12 December 2026*

* Rejected quick-save slot numbers with stray letters after them.
  The setting now accepts only whole numbers from 1 to 8.
* Ignored impossible window sizes while keeping valid controller
  names and bindings from the same file.
* Added a first-launch check that starts
  with no ROM loaded and verifies that the game reads the same
  file the player selects.

### 0.9.15 — Dust in the shade

*4 December 2026*

* Let smaller clouds drift faster than the broad banks of cloud.
  Their shadows now change shape as they cross a street.
* Dimmed airborne dust as it passes into the shadow of a building.
  Bright specks had been visible all the way under the eaves.
* Let leaves tumble as they fall and fade near the end of their
  flight. A leaf could disappear in mid-air at full brightness.
* Stopped the wind dropping whenever the game drew foreground
  scenery on the layer it also uses for rain. Added a
  test for both cases.

### 0.9.14 — Outdoor light and weather

*2 December 2026*

* Made cloud shadows drift across the ground as the camera scrolls.
* Added short gusts to the steady movement of the grass. Greener maps
  pick up more loose leaves, while bare ground gets mostly dust.
* Limited how far a passing cloud can dim a scene when it fills the view.
* Kept daylight effects out of interiors, the opening walk through
  Narshe and the Phantom Train carriages. Skipped cloud shadows and dust
  in Performance mode.
* Faded the weather out during scripted flashes and fades to black.

### 0.9.13 — The Falcon’s tail and propellers

*29 November 2026*

* Shaped the upper and lower rudders separately and picked out
  their leading edges so the two outlines stay clear in side view.
* Ran a thin wire from each side of the hull to the top of the tail.
  Added braces between the hull and the engine housings.
* Put the two sets of blades behind each housing on a common shaft.
  The rear blades now turn with the ones in front.

### 0.9.12 — The Blackjack and Falcon

*24 November 2026*

* Replaced the airship sprites in flight with separate 3D models of the
  Blackjack and Falcon, matching their original outlines and colours.
* Gave the parked Blackjack its own model and separated the propellers
  from the hull so they can spin around their hubs.
* Blended banking and climbing poses so the ship can turn while gaining
  altitude.
* Matched the Falcon in the ending to the new world map model. Kept the
  timing of the existing flight sequence.
* Checked the colours of the propeller blades, dark edges and gold hubs
  separately. Fixed stray railing pixels on the deck planks.

### 0.9.11 — Fitting the Blackjack’s gondola

*20 November 2026*

* Used the Blackjack’s world map sprite as a guide for the cabin and
  hull. Rounded the wooden cabin, ran a strip of trim around it and
  fitted struts on both sides.
* Tilted the lifting rotors and mounted the smaller propellers on
  short arms lower down the hull.
* Built the little lights on either side from two crossing strips.
  A single bright point tended to vanish when the ship banked.

### 0.9.10 — Snow between the camera cuts

*15 November 2026*

* Filled the space around the camera as well as the three machines.
  The foreground had cleared whenever the view pulled back.
* Drew the snow only once where the two areas overlap. Added a
  thinner layer of loose snow blowing just above the ground.
* Drew the moonlit shadows near the machines in finer detail than
  those on the distant snowbanks. Aligned both sets to a grid to
  stop the edges shimmering as the party walked.
* Extended the headlamp check to isolate
  each beam with the snow switched off. Excluded cuts and deep fades so
  a change of shot couldn’t register as a flicker.

### 0.9.9 — Picking up a failed playthrough

*13 November 2026*

* Marked which checkpoints the runner reached with controller input
  alone, which took a shortcut along the way and which it jumped
  to directly.
* Set a 15-minute limit for each stretch of the route. On a stall,
  the runner reloads the starting save and varies the timing of
  the inputs.
* After the last retry, continued from a verified copy of the next
  checkpoint and logged the skipped section. Stopped if no verified copy
  was available.
* Recorded the map, position and frame in each
  bug report. Saved the state
  alongside it for side-by-side comparisons of the same moment.

### 0.9.8 — Through the snowfield

*5 November 2026*

* Built up the snowbanks along the march route and extended the distant
  scenery to the sides of the widescreen picture.
* Added falling snow that catches the light from each machine’s headlamp.
* Gave the close shots and the distant view of the march separate focus
  settings.
* Added a 170-frame check for the beams across the snow.

### 0.9.7 — The last credit over the snow

*31 October 2026*

* Put the localisation and translation credits together in the US
  opening, leaving the final card for Saieno Studios.
* Reused the opening lettering for the studio credit in the
  Japanese version.
  Waited for the last original credit to clear before fading it in.
* Cleared the saved lettering and timing when loading an earlier
  state. The studio credit could come back too soon on a replay.

### 0.9.6 — Feet, claws and exhaust

*28 October 2026*

* Adjusted the stride so a foot stays on its print while the body moves
  forward over it.
* Raised the claws clear of the snow at the bottom of the arm swing.
* Matched footprints to the shape of the soles and let older prints fill
  with snow during the blizzard.
* Attached smoke and headlamps to the moving armour. The riders follow
  the movement of their seats.
* Added a test that steps through 960 poses, including the transition to
  standing still, and checks for slipping feet and sunken parts.

### 0.9.5 — Giving each suit a different stride

*18 October 2026*

* Varied the weight shift and arm swing of the three suits. They
  had rocked from side to side in unison.
* Let the cockpit dip as each foot takes the weight, then settle
  after a small rebound. Kept a slight sway at a standstill.
* Delayed the forearm a little behind the shoulder and the claw
  behind the forearm. The whole arm had swung as one rigid piece.
* Fitted the sliding rods between the hips and feet so they stay
  attached when the knees bend.

### 0.9.4 — Title screens

*16 October 2026*

* Matched the rise of the US title lettering to the scroll of the original
  picture, including the last step where the scroll counter wraps.
* Gave the Japanese title its own lettering and redrawn emblem.
* Tied the cloud fade and the glow of the title to the game’s opening
  sequence.
* Stopped the clouds jumping ahead when leaving the title early.
* Kept the original staff credits over the march, with separate layouts
  for the US and Japanese versions.

### 0.9.3 — Towns covered by the shared builders

**14 October 2026**

* The map audit
  counted 148 conifers and five barrels in Kohlingen alone.
* The shared stair builder could already draw diagonal flights. The
  audit found gaps in how individual town plans specified them and
  how the tile catalogue identified tree stumps.

### 0.9.2 — From the storm to the title

*12 October 2026*

* Drew the lettering after the camera blur. The title stays sharp
  as the view moves in towards the armour.
* Checked the title margins on both
  US title designs. A centred logo could still leave the bottom
  line too close to the edge.
* Let **Start** confirm the US title screen. Kept the shortcut out of
  the rest of the opening so it couldn’t send an extra **A** press.

### 0.9.1 — A scripted run through the ending

**9 October 2026**

* The recorded run went from power-on to
  **THE END** in 1.43 million frames, with 162 checkpoints. The
  route used shortcuts, particularly
  after the party acquired the Falcon in the World of Ruin.
* Each stop had a saved state and an original screenshot. A section
  could be replayed from the preceding checkpoint.

### 0.9.0 — Magitek Armor

*3 October 2026*

* Rebuilt the three suits for the march on Narshe with articulated legs,
  arms and claws.
* Shaped the curved armour plates, straps and rivets around the cockpit.
* Used the same articulated models on the title screen.

## Versions 0.8.0–0.8.21 — *6 June 2026* – *28 September 2026*

The interface had to stay sharp as the camera moved and
the resolution of the 3D scene changed. Dialogue, menus and battle
windows got separate layout checks.

### 0.8.21 — Keeping the cast in shot

*28 September 2026*

* Lowered the view just enough to keep a stationary actor’s feet
  in shot. Stopped passers-by in the foreground pulling the camera
  down as they walked past.
* Ignored corrections of a single pixel. Waited half a second
  before moving the camera for a larger adjustment, in case the
  actor was only stopping between steps.
* Added a camera test that waits
  400 frames after a scene ends, then scrolls away and reverses
  direction. It checks for drift during the wait and a jump on
  the first step.

### 0.8.20 — Back from a cutscene

*27 September 2026*

* Stopped the camera shifting as soon as a script hands control back to
  the player. It now eases into position as the party starts walking.
* Kept the camera free to reset behind a black frame or a large jump to
  another part of the map.

### 0.8.19 — Returning to the same battlefield

*19 September 2026*

* Split the shared battle setting by backdrop. An indoor fight could
  otherwise inherit the scale from a much busier outdoor stage.
* Kept separate results for monitors running at different refresh
  rates, even when both use the same resolution.
* Cleared outstanding timing samples on leaving a scene. The last
  few frames of a fight could count towards the first measurements
  back in town.
* Added a line to the performance log showing the scale chosen when
  the picture appears and whether it came from a previous visit.

### 0.8.18 — Remembering performance settings

*16 September 2026*

* Saved the render scale for each scene and display mode. Returning to a
  demanding map now starts at the size that worked on the previous visit.
* Cleared those measurements after a graphics card, driver or build change.
* Required a sustained improvement in frame times before raising the
  resolution again.
* Kept screenshot comparisons and benchmarks at full resolution unless
  the test explicitly requests automatic scaling.

### 0.8.17 — How far Auto can drop the resolution

*8 September 2026*

* Kept the scene at full size through 1080p. At 1440p, stopped at
  80% so the picture still has more than 1,080 lines.
* Sorted 30 frame times at a time
  and set aside the three slowest. A single hitch could otherwise
  push the next visit down a whole step.
* Left about a tenth of each refresh interval free. On a 60 Hz
  display that gives the renderer roughly 15 milliseconds per frame.

### 0.8.16 — Automatic render scale

*6 September 2026*

* Made **Auto** the default for new players. Kept existing choices of
  Off, Balanced, Quality or Performance.
* Estimated the cost of a new scene from its geometry and lights, then
  refined the estimate using GPU timings.
* Moved scale changes to scene transitions and black frames to avoid a
  visible jump in sharpness halfway down a street.
* Kept text, windows and the hand cursor at display resolution even when
  the 3D scene renders at a smaller size.
* Allowed **Auto** to drop to half the width and height on a 4K display.

### 0.8.15 — Getting to the title screen sooner

*29 August 2026*

* Moved the opening, menus and lettering ahead of the streets of Narshe
  in the preparation list. Ordered the remaining shaders by when the
  player was likely to need them.
* Added a progress bar and an estimate of the time left. Waited
  until the first few programs were ready before showing a figure.
* Let **Esc** or **Start** skip the wait. Waited for the player to
  release the button before passing input to the game.

### 0.8.14 — First-launch preparation

*24 August 2026*

* Added a preparation screen on first launch to compile the programs on
  the list. Later launches skip the wait when the cache is still valid.
* Included the different anti-aliasing settings. Drivers that can’t save
  compiled programs skip preparation and compile on demand.
* Added a replay check that reports
  any shader the game still has to link along a recorded route.
* Measured frame times after the scene appears and compilation settles.
  Added a separate timeout for scenes that never appear.

### 0.8.13 — Reusing shaders after a restart

*20 August 2026*

* Saved compiled programs between runs. Checked each
  cached program against the driver and
  its shader sources, including any shared files.
* Rebuilt incomplete files after an interrupted run. Kept the
  programs that were already intact.

### 0.8.12 — Finding the shaders used in play

*9 August 2026*

* Recorded which shaders each saved scene used. Listed the streets of
  Narshe and their shadows near the start of the
  route.
* Combined identical programs requested by different graphics
  settings. A shader shared by three modes only needs compiling once.
* Added a check for missing shaders
  that runs without a graphics card. It also flags entries left in
  the route after a shader has been renamed or removed.

### 0.8.11 — Tracking down long frames

*5 August 2026*

* Allowed 60 frames for the renderer to warm up before calculating
  averages. Reset the count between runs so the second scene gets
  the same allowance.
* Reported the 95th and 99th percentiles alongside the average and
  worst frame. A short hitch barely showed up in a long run.
* Added the active renderer, triangle count and drawing commands to
  the frame log. A spike could now be
  traced to the exact picture that produced it.

### 0.8.10 — The horizon during take-off

*30 July 2026*

* Followed the horizon through the first part of the climb, while
  it is still above the top of the picture. The camera had waited
  for the first strip of sky before tilting.
* Eased the camera into the climb and let it settle more quickly
  on landing. The view had kept drifting after the ship touched down.
* Kept a separate horizon colour for each world. The distant haze
  could briefly pick up the colour of the sky from the other map.

### 0.8.9 — Swimming through a tight turn

*19 July 2026*

* Staggered the swimmers to either side of the leader and offset
  their strokes so the whole party no longer bobs in unison.
* Held the side view through the end of a bend. The swimmers could
  flick back and forth between poses as the current straightened.
* Carried the party’s trail across the edge of the repeating map.
  The last swimmer could swing across the screen as the leader
  crossed the join.
* Added a figure-eight test that follows
  three swimmers for 900 frames and checks for sudden jumps.

### 0.8.8 — Camera and focus

*18 July 2026*

* Smoothed the camera while riding a chocobo. In flight, eased the view
  over changes in terrain height beneath the Blackjack and Falcon.
* Made the party follow the leader’s path around bends in the Serpent
  Trench. Swimmers rise and dip more gently over ledges.
* Eased changes in the focus plane during movement and reset it immediately
  at a camera cut.
* Fixed a white band across the horizon in flight. An old strip of haze
  was drawing a second copy of the terrain over the new sky.

### 0.8.7 — Choosing a weapon in battle

*8 July 2026*

* Put the weapon choice and the summon prompt over the list beneath
  them. Opening either one had displaced the first row of the list.
* Stopped the short command window at the edge of its own panel.
  It could cover the HP display and the ends of the gauges.
* Kept both side panels in place for the brief gap between commands.
  Checked the window changes partway through
  the wipe as well as at either end.
* Restored the letters hidden under the hand when it moves to
  another row. The first letter of a command could stay partly
  covered after the hand had gone.

### 0.8.6 — The hand cursor and battle windows

*3 July 2026*

* Kept the hand inside the window at the left edge of a list. Its
  fingertip determines the column, even on an empty row.
* Fixed a gap between the two hands of a double cursor.
* Shortened vertical glides to three frames at most. Sideways moves and
  long jumps now land immediately so the hand never sweeps across text.
* Removed partial rows of commands during the wipe between battle menus.
* Let the Row and Def. boxes cover commands without pushing the names
  underneath out of position.

### 0.8.5 — The picture behind the menu

*28 June 2026*

* Kept the last fully lit view when opening a menu during a fade.
  A nearly black frame could replace the street behind the menu.
* Used a plain gradient when loading a state directly into a menu
  with no previous view. Discarded an old picture if the window
  had changed size.
* Reduced the background to a quarter of its width and height
  before blurring it. Turning off blur keeps the full-size picture.

### 0.8.4 — Shop, equipment and item screens

*26 June 2026*

* Gave item counts, prices and battle commands fixed columns. A longer item
  name no longer moves the figures to its right.
* Kept prices lined up when switching from the shop list to the quantity
  prompt.
* Anchored the equipment list and character stats to opposite sides of
  the Equip and Relic screens while changing gear.
* Moved text and frames together when sliding to the item details or
  Order page.
* Reused the blurred scene behind an open menu until the view or blur
  setting changes.

### 0.8.3 — The pause between dialogue pages

*18 June 2026*

* Held the frame open for 20 blank frames between pages, then
  faded the border over the next eight. A short pause had made the
  box blink shut between two lines of the same conversation.
* Kept the previous caption in place while the game waited for a
  button press at a page break. The next page could appear early.
* Checked two-line captions at the top
  and bottom of the picture. Centred each line by its visible
  letters so a short line can sit over a much longer one.

### 0.8.2 — Dialogue and captions

*17 June 2026*

* Laid out each dialogue page before revealing the first letter. Words
  no longer jump to the next line as the sentence fills in.
* Preserved line breaks written into the script and measured names using
  the player’s chosen spelling.
* Kept centred introductions, place names, lyrics and march credits still
  through letter reveals and fades.
* Joined the top and bottom halves of each letter so a scrolling line
  can’t pull them apart.
* Kept the native line breaks from the start of a page when its script
  cannot be read. Added a frame-by-frame test for moving letters.

### 0.8.1 — Patterns and portraits in the party menu

*9 June 2026*

* Smoothed the bands of colour in the first window design. Kept the
  small repeating patterns sharp on the other seven designs.
* Moved a character’s name with the portrait wherever the original
  lettering overlaps the picture. Widening the window had left a
  cutout beside the face.
* Kept current and maximum HP together on the same line. Left the
  Time label at the top of its box with the clock below it.

### 0.8.0 — HD windows

*6 June 2026*

* Redrew window borders at display resolution and kept the game’s own
  lettering, portraits and gauges on a whole-pixel grid.
* Made the HD wallpaper follow changes to the pattern and colours in
  Config as soon as the player adjusts them.
* Gave the countdown a compact frame only when the game loads the timer
  font.
* Added pixel comparisons at 720p, 1080p and
  1440p to catch missing or duplicated artwork.

## Versions 0.7.0–0.7.19 — *26 February 2026* – *30 May 2026*

With the first Windows build, testing expanded to cover differences
between graphics drivers. Tests in the rebuilt towns
followed the party along streets, over bridges and up stairs.

### 0.7.19 — Changing languages with a menu open

*30 May 2026*

* Switched the labels on the open menu as soon as the player chose
  a language. Kept that choice on the next launch, even with a
  different ROM.
* Fixed quick-save messages that stayed in English when they included
  a slot number. Kept the number in the Japanese overwrite prompt.
* Kept the controller name and the current button assignments in
  translated connection notices and control prompts.
* Wrapped long save prompts between whole
  Japanese characters. A line without spaces could run into the
  preview picture.

### 0.7.18 — English and Japanese menus

*27 May 2026*

* Added a choice of English or Japanese for the
  launcher and options. The ROM region sets the initial
  language. Changing it leaves in-game dialogue alone.
* Used PixelMplus for the Japanese interface and added a startup check
  that the font contains every character the menus need.
* Preserved the original spacing of Japanese and RoSE windows when
  widening them. Only columns common to both layouts move apart.
* Fixed the battle layout in RoSE 1.13, which combines Japanese cutscenes
  with US battle code.

### 0.7.17 — Night battles and dawn reloads

*17 May 2026*

* Recovered the three original backdrop palettes from the Day Night
  Cycle ROM on entering battle. The patch had already darkened the
  copy in memory, so the stage could get the night tint twice.
* Kept the night tint off spell flashes, characters and command
  windows. Preserved the sepia tones in flashbacks.
* Fixed a brief return to night when loading a save near dawn. The
  game can show an all-blue palette for a frame while the sun is
  coming up.

### 0.7.16 — Night lighting and ROM variants

*15 May 2026*

* Matched outdoor lighting to the clock in the
  Day Night Cycle patch.
  Sunset warms the walls, then moonlight picks out roofs, snow and water.
* Kept the opening in Narshe dark even when the patch’s clock reads day.
* Stopped bright decorative trim acting as a lamp at night.
* Fixed a one-frame colour jump at sunrise when the game updates its
  palettes in two passes.
* Faded the longest shadows before switching which side the light comes
  from overnight.
* Prepared the night shader on entering an outdoor map to avoid a pause at
  the first sunset.

### 0.7.15 — Windows and lanterns at dusk

*8 May 2026*

* Tried the same street at noon and at dusk for
  lighting comparisons.
  Held the game on one frame to keep the party, water and flames in
  place.
* Narrowed the pools of light under windows and street lamps. A
  single warm window could light the whole front of a house.
* Tested the party’s lantern at dusk. It brightened gradually as the
  street darkened and kept the player’s chosen brightness when switched
  on by hand.

### 0.7.14 — Looking back from the stage

*2 May 2026*

* Continued the rows of spectators a short way behind the pillars.
  Turning the camera had exposed gaps at the ends of the rows.
* Trimmed the carpet at the back row and restored the black margins
  beside the aisles. Removed partitions that had appeared among
  the rear seats.
* Added an auditorium check at six
  scroll positions. The scenery can move at a different speed
  without pulling the audience along with it.

### 0.7.13 — Celes in the turret doorway

*28 April 2026*

* Fixed a hole in the castle wall as Celes steps out of the west
  turret. The wall used to disappear behind her and show the sky.
* Lowered the balconies beneath the castle walk and joined the
  crossing with a short ramp. The light around Celes now reaches
  the floor during the aria.
* Kept the rats and stagehands level with the catwalks. The renderer
  had mistaken the wall visible between the planks for a lower floor.

### 0.7.12 — The Opera House

*25 April 2026*

* Extended the original balconies into two galleries. Connected them to
  the foyer with staircases and added arches, folded curtains and
  handrails down the aisles.
* Removed a duplicate audience behind the stage. The scenery now follows
  the performance as the game reveals or hides it.
* Fixed actors standing at the wrong height where the floor belongs to
  the back layer of the map.
* Rebuilt the castle set for the aria, including the open arches, turret
  and the parapet above the stairs.
* Matched the appearance of the rafters to the original scene change.

### 0.7.11 — The banners over Vector’s streets

*19 April 2026*

* Fixed four banner tiles that the Vector review build had mistaken
  for tree clumps. Hung the banners just clear of the stonework.
* Added a banner test that
  removes the centre tile of one banner and checks that only
  three banners remain.
* Kept the two rows of paving below the ribbed metal panels flat.
  They had folded up against the wall with the rest of the panel.

### 0.7.10 — Vector, Tzen and Doma

*16 April 2026*

* Reworked the Imperial base and the joins between sections of the camp.
* Built a three-level version of Vector for review, with stair flights,
  steel beams and open machinery bays. The town, escape and burning maps
  share the same street heights.
* Kept narrow openings visible between the machinery and carried pipes
  back into the scene.
* Fitted Tzen’s retaining wall to the terrace and brought the stairs,
  fence and deck onto the same level.
* Joined Doma’s gatehouse to the adjoining walls and capped the towers.

### 0.7.9 — Sandbags at the Imperial camp

*12 April 2026*

* Separated the last dark row under the sandbags from the bags
  themselves. The painted shadow now stays on the ground.
* Left open space between the posts beneath the raised platforms.
  The ground behind the supports had filled in like a solid wall.
* Joined crate tops to the boxes below them. Raised the barricades
  and mortar emplacements to twice the height of a single crate.

### 0.7.8 — Nikeah market

*4 April 2026*

* Fixed dark seams where adjoining roof panels met the eaves.
* Removed a second copy of the roof ridge that could appear on the
  ground below a house.
* Replaced blue roof tiles on the vertical ends of the eaves with the
  building’s own wall art.
* Rejoined the lids to the barrels in Nikeah market. Some lids had
  stayed on the paving when the barrels stood up.
* Rebuilt the three market signs and five displays. Jugs sit on the
  tables, and the baskets and barrels stand on the lower street.
* Skipped sections of the market outside the camera view and removed
  hidden faces where stacked crates touch.

### 0.7.7 — Along the canal in Nikeah

*31 March 2026*

* Extended the canal water under the foot of the west retaining
  wall to close a narrow gap along the bank.
* Levelled a recessed threshold with the paving on three sides.
  Added a movement check to
  make sure the party still stops at the closed doorway.
* Raised the stack of crates by the west house to the upper street.
  Kept the box against the foot of the wall on the lower level.

### 0.7.6 — Narshe, from the street to the mines

*23 March 2026*

* Rebuilt the cliffs around the mine entrance and fitted the western
  scaffolding to the canyon wall.
* Shared the main street plan between the night, daytime and World of
  Ruin maps. Each map keeps its own events and passages.
* Fitted the individual stair treads to the new cliff heights and left
  the ladders on the west side open between the rungs.
* Restricted footprints to exposed, walkable snow. Covered tiles no
  longer pick up prints through the scenery.
* Added a walk across the northern bridge to the town checks, using
  controller input to test the route.

### 0.7.5 — Checking the paths through Narshe

*20 March 2026*

* Added walks through Narshe past
  the inn, along the covered southern street and down the western
  flights. Saved the original and rebuilt views side by side.
* Checked the height under the leader’s feet between steps. A jump
  halfway across a tile could go unnoticed in pictures taken at
  either end.
* Marked the steps where the party can leave a flight sideways. The
  outside corners needed to meet the landing at the same height.

### 0.7.4 — Boilers and pipework in Narshe

*15 March 2026*

* Gave the boilers curved sides and domed tops. Turning the camera
  had exposed the flat edges of the tanks.
* Joined short pieces of pipe where they meet at an elbow. Kept the
  pipes over each boiler at the same depth as the tank.
* Adjusted the light from the sky on metal fittings separately from
  the snow on the roofs.

### 0.7.3 — Replaying the guard battle

*11 March 2026*

* Gave both runs of the graphics check
  the same sequence of button presses. The guards and the party
  now reach the same point in the fight for each picture.
* Checked the first frame as well as the later shots. Stopped the
  comparison if the driver reported an error or the test pattern
  never switched on.
* Wrote screenshots to temporary files and renamed them only on
  completion. This kept half-written pictures out of the review folder.
* Counted separate requests for pictures of the same frame. If the
  run ends early, the report lists the completed and expected totals.

### 0.7.2 — Graphics drivers

*7 March 2026*

* Fixed differences in the opening storm across graphics drivers. The
  renderer had relied on the initial contents of graphics memory.
* Added a check that fills new textures with a test pattern and compares
  the resulting frames with an ordinary run of the opening and the
  Narshe guard battle.
* Added a check that compares the first frame of the rapids with and
  without a forced wait for the water simulation.
* Made the capture job report a failed screenshot write. A missing
  picture could previously pass unnoticed.

### 0.7.1 — Windows startup and filenames

*27 February 2026*

* Removed the extra console window on startup. If the player can’t
  open the ROM, a dialogue box now shows the error.
* Set the Windows player to use UTF-8 so it could read paths with
  Japanese characters in the folder name.
* Linked FreeType and libepoxy into the executable. The Windows
  package now needs just one extra DLL for SDL3.

### 0.7.0 — Windows player

*26 February 2026*

* Cross-compiled the first 64-bit Windows player with MinGW-w64.
* Bundled SDL3, the fonts, shaders and notices with the Windows
  executable.
* Added an OpenGL 4.5 startup message for machines that cannot create
  the required graphics context.
* Checked the Windows package contents, checksums and DLL imports on
  Linux, then launched it under Wine.

## Versions 0.6.0–0.6.16 — *15 November 2025* – *17 February 2026*

The battle effects took their timing from the
running game. On field maps the focus shifted to the airship decks and
the route through the Magitek Factory.

### 0.6.16 — Pauses in the climb to the final sky

*17 February 2026*

* Fixed the sky opening too soon during a pause in the climb. The
  backdrop now has to stay still for 40 frames before the switch.
* Widened the view gradually over 90 frames. The edges of the sky
  had jumped outwards all at once on widescreen displays.
* Added a slow climb test that moves
  the backdrop just one pixel every 16 frames. It checks that the
  previous tier stays in view all the way up.

### 0.6.15 — The last battle

*15 February 2026*

* Held the third tier’s backdrop during the climb. Switched to the final
  sky when the scrolling stopped.
* Loading a state directly into the final fight no longer replays the
  transition from the previous tier.
* Eased the return to normal stage colours after an effect takes over
  the background.
* Kept a single bright spell flash from changing the exposure of the
  whole battle for the frames that follow.

### 0.6.14 — Hit flashes on large monsters

*8 February 2026*

* Matched each flashing tile to the monster’s position and palette.
  Where two enemies overlap, the smaller one now gets the flash if
  the tile fits both.
* Checked the last tile on the right of the Phantom Train. The test
  shifts it one pixel to make sure the flash stays on the engine.
* Fixed a double flash when two targets reflected the same spell
  back at one enemy.
* Kept the colour of a hit steady when drawing the same frame twice.
  Repeated draws could make the tint build up too quickly.

### 0.6.13 — Spell timing and targeting

*4 February 2026*

* Followed the redirected target when a spell reflects.
* Kept tools and held weapons at the caster’s depth during the swing.
* Bridged a one-frame gap in spell data that could interrupt a cast.
  Loading a state clears the previous cast.
* Let dust settle after an impact and eased the light down as the last
  sparks disappeared.
* Added spell comparisons for a single
  target, a spread cast, reflections and attacks from behind.

### 0.6.12 — The Drill and the Chain Saw

*30 January 2026*

* Took the timing for both tools from the character using them.
  The two attacks now shake the target for different lengths of time.
* Split the Drill’s impact across the front and back of the enemy.
  Kept the light close to the point of contact.
* Checked the attack animation in
  all four party slots and six enemy slots. If none is active, the
  tool effect now stays off.

### 0.6.11 — Summons and status effects

*23 January 2026*

* Matched each of Mega Flare’s five bursts to its own flash, shock wave
  and shower of embers.
* Kept the original reaper and scythe rising through the embers in Doom.
* Restored the pieces of the moon in Sleep and both frames of the wings
  circling the target in Muddle.
* Staggered healing effects across party members to match their individual
  cues. Drain travels back towards the caster.
* Restored the original animation for spell scripts the renderer cannot
  identify.

### 0.6.10 — Lighting the Espers

*18 January 2026*

* Made Ramuh’s lightning start at his sprite. The bolt lights both
  Ramuh and his target, with a ring of sparks where it strikes.
* Let the first embers rise before Ifrit’s flames reach the enemies.
  Held the screen shake until the flames hit.
* Moved the ice shards behind the targets during Shiva’s summon.
  The blue light reaches the whole stage before it brightens around
  each enemy.

### 0.6.9 — Riding through a bend

*10 January 2026*

* Centred a lone rider in the cart. With three aboard, the third
  party member now sits between the two in front.
* Let the riders lean into turns and settle back as the track
  straightens. The back row moves a little less than the front.
* Made the wheels throw more sparks on tight bends and downhill
  stretches. Fixed the cart jolting and throwing fresh sparks while
  stopped for a battle.
* Softened the change in the cart’s shadow as it passes from one
  overhead lamp to the next.

### 0.6.8 — The mine-cart escape

*7 January 2026*

* Switched to a 3D view of the ride between battles. If the ROM check
  found more than one match for the course data, the ride kept the
  original picture.
* Built the tunnel lining from the original machinery artwork and added
  crossbeams over the track.
* Put the party in the cart, with sparks coming off the wheels and
  flickering lamps overhead.
* Added continuous comparisons of the ride against the original frames.
  The checks keep cuts between test clips out of the flicker report.

### 0.6.7 — Following the track through the tunnel

*2 January 2026*

* Read the bends and gradients from the game’s course script for a test
  run through the tunnel.
* Tracked the cart’s position as the game
  reused its 64 track entries. The camera had jumped back in the middle
  of a bend.
* Smoothed the crest of each hill using the slope on either side.
  The view now tips down gradually as the cart goes over the top.
* Cleared the old track when loading an earlier point in the ride.
  The first bend after a reload could still belong to the later
  part of the course.

### 0.6.6 — Factory and research rooms

*27 December 2025*

* Rebuilt the Magitek Factory entrance and conveyor rooms from floor plans.
  Belts now slope between the platforms they connect.
* Added the supports below the belts, the drums beside them and the pipes
  over the lower platforms.
* Fitted the rails to the slope of the metal stairs. Added a test for
  gaps along the top of a rail.
* Separated the laboratory glass from the solid walls and machinery.
* Matched the positions of all five glass tubes across the different
  versions of the research room.
* Added a frame comparison for
  three visits to the laboratory, including the changing pictures behind
  the glass.

### 0.6.5 — Six flights down to the laboratory

*18 December 2025*

* Laid out the six flights in a zigzag. Set each landing level with
  the last step before the turn.
* Extended the wall behind each landing to close a gap visible
  on the outside of the turn.
* Fixed the corridor appearing beyond the laboratory wall on visits
  that only show the tanks. Checked the room with the corridor and
  tanks together as well.

### 0.6.4 — Crates and shafts at the factory entrance

*5 December 2025*

* Picked out pairs of crate tiles on the factory floor and set each
  crate on its own platform. Crates on the upper walkways had sunk
  into the floor.
* Kept the original artwork inside the shafts. A solid face across
  the opening had hidden the machinery below.
* Added height checks on both
  sides of the lower platform. Lining up one end had left a small
  step at the other.

### 0.6.3 — The front edge of the airship

*30 November 2025*

* Checked the two halves of each front tile separately. Where a
  plank and an upright share a tile, the end of the plank now lies
  flat on deck.
* Filled the narrow openings where the side of the hull steps in
  towards the deck.
* Rounded off both ends of the balloon and repeated the cloth panels
  around the curve to keep the pattern from stretching.

### 0.6.2 — On deck

*26 November 2025*

* Modelled the walkable airship decks in 3D, with the curve of the
  balloon overhead.
* Raised the railings along the deck edges and fitted the planks around
  their bases.
* Softened the shadows on deck and set a wider band of focus so the
  party stays sharp from one end to the other.

### 0.6.1 — Ice crystals and the last flicker of Bolt

*17 November 2025*

* Staggered the falling shards in Ice. A second cluster of crystals
  grows up from the target’s feet as the first shards break up.
* Let the ring of light around the target linger for a few frames
  after the main lightning bolt disappears.
* Narrowed the flame on Fire and sent the embers upwards. Fire 2
  lights a wider patch of ground.

### 0.6.0 — Magic on the battle stage

*15 November 2025*

* Added coloured light around the targets of Fire, Ice and Bolt. Sparks
  and embers follow the hit frames of the original attacks.
* Split Meteor into individual flights and impacts. Each rock leaves a
  trail, kicks up dust and briefly lights the ground.
* Broke the floor into slabs for Quake, with debris and dust between them.
* Drew effects both behind and in front of the fighters. Damage figures,
  combat timing and sound still come from the running game.

## Versions 0.5.0–0.5.22 — *28 March 2025* – *11 November 2025*

The save tests covered battery files and quick
slots. With the optional remastered score, a quick load
also had to resume the right track.

### 0.5.22 — Timing a spell against the original battle

*11 November 2025*

* Started a test battle with Fire already queued. Replaying the same
  cast made it possible to check the instant the flame reached the
  enemy without waiting for the command menu each time.
* Recorded the caster, target and position of the effect
  frame by frame. The first change
  to the background and the first hit on the target could occur on
  different frames.
* Used the original damage numbers and sound as timing references
  while trying out the new flash on the ground.

### 0.5.21 — Reusing a quick slot

*2 November 2025*

* Fixed a stale playback position when a slot was reused with the SNES
  score. The matching music file now goes into the
  backup with the old save.
* Made a state load normally when its music file is damaged or belongs
  to another slot. Added a test that pairs a save with the wrong file.

### 0.5.20 — Music across battles and saves

*29 October 2025*

* Resumed the field music at the point where an ordinary encounter
  interrupted it.
* Saved the playback position beside a quick slot while Remastered is
  active. An older save still loads without the extra file.
* Checked the music library, timing mode and vocal language before
  restoring a position. A mismatch uses the SNES score until the next
  reliable cue.
* A failed quick load now leaves the current track playing.
* Crossfaded between imported tracks while the game loads the next song.

### 0.5.19 — The opera and the ending

*18 October 2025*

* Added a choice of English, Japanese, German, French, Italian, Spanish
  and Korean vocals from the imported score. Changing singers leaves
  dialogue and choices in place.
* Kept the accompaniment playing across lyric pages and let the last chord
  ring out after the game ends the phrase.
* Fixed the wrong-lyric branch. The SNES score takes over on a mistake
  and the singer returns on a correct retry, even on the same phrase.
* Kept the vocals in Draco’s scene and the duel playing across dialogue
  changes.
* Added **Scene Music Timing** for the overture, aria and both halves of
  the ending. The setting takes effect on restart and defaults to off.

### 0.5.18 — The pause between lyric pages

*7 October 2025*

* Compared an imported vocal track with the English lyric pages. Fixed
  the cue timing where the game stores two letters in one byte.
* Took the start of each phrase from the game’s sound driver. In
  places the next phrase begins while the text box is still opening.
* Checked the pauses in both stereo and mono. Flagged a gap of a
  tenth of a second if the original was still playing, and left the
  rests shared by both performances alone.
* Replayed a mistaken choice and retry
  with ordinary controller input, including the walk back into the
  theatre.

### 0.5.17 — Two soundtracks, one battle

*26 September 2025*

* Recorded the streets of Narshe and the guard battle with each
  soundtrack. Both runs began
  from the same saved states.
* Compared the game state and sound effects from the two runs.
  Checked that the music actually changed as well. A missing track
  could otherwise make both runs pass using the original score.
* Kept the wind and the sound of running chocobos on the effects
  slider when the player switched soundtracks.

### 0.5.16 — Updating an existing music library

*14 September 2025*

* Checked the installed music in the background when the import
  screen opened. A Steam update could change the files without
  changing the name of the installation folder.
* Reused verified tracks from the previous import when only part of
  the library needed updating. Left the old files in place for any
  tracks that still used them.
* Stopped two running copies of the player from updating the same
  library at once.

### 0.5.15 — Starting a track before it finishes loading

*5 September 2025*

* Started playback as soon as the first part of a track was ready.
  A background task continued marking places the decoder could
  return to when the track looped.
* Gave the current song priority over work in the background. The
  battle music could start while the decoder was still indexing
  the field music.
* Kept the original score playing until the next cue if the new
  track missed its entrance. This avoided cutting into a phrase
  partway through.

### 0.5.14 — Importing the Pixel Remaster score

*30 August 2025*

* Enabled music import from the player’s own Pixel
  Remaster installation. Kept the SNES score as the default.
* Found Steam libraries on removable Steam Deck storage and in Flatpak
  installations. Added folder browsing and drag and drop for other copies.
* Matched track volumes to the selected ROM and read loop points from
  the imported tracks.
* Smoothed noisy loop joins without changing the length of the repeat.
* Kept the previous library active if an import fails or the player
  cancels. An unchanged library can be reused without a full import.
* Restored the SNES score when an individual track is missing or damaged.

### 0.5.13 — Importing music from the Audio page

*12 August 2025*

* Tested the import screen with an automatically detected installation
  and a folder chosen by hand. Showed the path before starting and
  remembered the manual choice.
* Showed separate progress messages for reading files and matching the
  volume. The menu test waited for
  each stage before taking a picture.
* Added **Later** beside **Remastered** so finishing an import
  didn’t have to change the music in the current game.

### 0.5.12 — Balancing music and sound effects

*4 August 2025*

* Used a separate copy of the SNES sound driver to measure the
  original tracks from the loaded ROM. The game being played could
  stay paused on the Audio page.
* Compared the first minute of each recording, or the whole track
  for shorter pieces. Left the game in control of fades so the
  volume adjustment wouldn’t apply them twice.
* Limited peaks in the music to leave room for effects. The brakes
  on the Phantom Train could still cut through a loud passage.
* Added a mixing test that
  pushed the music to eight times its usual level and checked for
  distortion from clipping. Quiet passages kept their original level.

### 0.5.11 — Muting the volume preview

*21 July 2025*

* Stopped the preview feeding more sound to the device after the
  game faded to silence in the background.
* Tested the left and right channels separately. A sound on just
  one side should give the same reading on the meter whichever
  speaker it comes from.

### 0.5.10 — Sound devices and playback

*19 July 2025*

* Kept the game running on a timer if the audio device disappears or
  stops accepting samples.
* Retried the default output after two seconds. Play can also start
  without an audio device.
* Faded the sound during fast-forward while the music clock continues
  to follow the game.
* Added automated checks for both startup and mid-game failures. The
  game clock had to keep advancing while sound was unavailable.

### 0.5.9 — When the speakers go quiet

*6 July 2025*

* Traced a freeze before the title screen to a device that opened
  successfully but refused the first block of sound.
* Paused a test device with sound still queued. Used a quarter of
  a second without any progress to distinguish a stalled device
  from a short delay.
* Added a timing check for a
  long pause. The game had tried to catch up by running several
  frames in quick succession.

### 0.5.8 — Terra’s name and the Colosseum wager

*11 June 2025*

* Kept the marker under the name being edited while the hand moved
  around the letter grid. Checked both positions together on
  Terra’s naming screen.
* Made room for a tall opponent on the Colosseum wager screen.
  The top of the sprite could overlap the window above the arena.
* Ran the menu checks at four aspect ratios
  and heights from 720 to 2160 pixels using the same saved screens.

### 0.5.7 — Blank save files and interrupted writes

*6 June 2025*

* Stopped a change to the game’s preferences alone from creating
  a battery save before the player had saved any progress.
* Recognised both common patterns for empty save memory, with every
  bit set or every bit cleared. Neither could replace a saved game
  on disk.
* Checked all three save records. A valid first slot could hide an
  interrupted write to the second or a bad checksum in the third.
* Added battery tests for files one byte shorter
  or longer than the expected 8,192 bytes.

### 0.5.6 — Sorting through the backups

*28 May 2025*

* Included older backup filenames in Save Recovery and left blank
  battery files out of the list.
* Showed the size of the selected copy alongside the total space
  used by backups. Marked incomplete copies as unverified.
* Kept the original date on an exported copy. Cancelling the file
  picker returned to the same backup in the list.

### 0.5.5 — A picture from the wrong save

*19 May 2025*

* Refreshed a quick slot’s thumbnail if its contents changed, even
  when the replacement file carried the same date.
* Cleared the old picture and showed a question mark when the slot
  failed its check. An unreadable slot could look empty and invite
  the player to save over it.
* Rechecked the slot when the player confirmed an overwrite. If a
  second copy of the game had saved there while the prompt was open,
  the newer save stayed in place.

### 0.5.4 — Finding a home for older saves

*1 May 2025*

* Checked both `game.srm` and `game.sfc.srm` beside `game.sfc`. Skipped
  the file already in use.
* Offered the matching quick slot first. If slot eight was occupied,
  the search wrapped round to slot one and continued until it found
  a free slot.
* Remembered which copies had already been imported for each ROM.
  An unchanged file stopped triggering the prompt on every launch.
  A newer save at the same path could still be offered.

### 0.5.3 — Moving older saves

*27 April 2025*

* Looked for battery saves beside the ROM and for the older loose
  `quick.state` files at startup.
* Added **Trust and copy** with the source path, revision, date and a
  preview when one is available. Skipping leaves the files in place.
* Refused an import into an occupied slot. The
  offline importer also checks the
  supplied ROM checksum.
* Copied the matching screenshot with an older quick save and kept
  the source files untouched.

### 0.5.2 — Interrupted writes

*16 April 2025*

* Wrote changed battery records as soon as their checksums validated,
  with a final check on exit.
* Kept the previous file as a backup when replacing a save.
* Stopped a second running copy from silently overwriting newer progress.
  Its pending version stays beside the save for recovery.
* Added choices to retry, pick a new destination or continue without
  battery saving when the original file cannot be read.
* Kept the game open after a failed save on exit so the player can
  retry or write a separate copy.
* Added **Game → Save Recovery** to list backups by date and export a
  copy to another folder.

### 0.5.1 — Quick slots

*5 April 2025*

* Replaced loose quick saves with eight slots per ROM. Each slot keeps
  the state, preview and checksum in one file.
* Kept the current battery saves intact when loading an earlier quick
  slot.
* Set the overwrite prompt in the menu to open on Cancel. **F5** still
  saves directly to the selected slot and **F9** loads it.

### 0.5.0 — Battery saves and menu fixes

*28 March 2025*

* Separated battery saves by ROM checksum so different revisions no
  longer share a save just because the filenames match.
* Added `--sram` to select a separate battery file. With
  `--no-sram-save`, the cinematic checks could reload old states without
  writing back to disk.
* Aligned menu rows by their position in the text grid. Tall letters
  no longer change the height of a row.
* Reserved space for the portrait beside the name-entry grid.
* Reworked the sand floor and background depth of the Colosseum stage.

## Versions 0.4.0–0.4.20 — *26 July 2024* – *12 March 2025*

The wider battle stages needed scenery
beyond the edges of the SNES picture. Fleeing fighters and characters
falling from the Blackjack also had farther to travel before they left
the screen.

### 0.4.20 — Picking up halfway through a scene

*12 March 2025*

* Checked the camera immediately after loading a state at two points in
  the same shot. A mid-shot load could send the camera back to its
  starting position.
* Compared the original SNES picture from both runs, pixel for pixel,
  before looking for differences in the HD view. This caught comparisons
  that started a frame apart.
* Checked the battery file after each comparison. Reloading an old test
  state could put an earlier set of saves back on disk.

### 0.4.19 — Farewells and credits

*8 March 2025*

* Set up the ending’s character shots, portraits and camera paths using
  the game’s scene timing.
* Arranged the modelled keepsakes on the table and lined up the camera
  with each one, from the music box to the paintbrush.
* Kept the camera on the same shot across a brief black frame during
  the ending flight.
* Added a comparison between uninterrupted playback and a saved state
  loaded halfway through a cinematic.

### 0.4.18 — Portraits and lettering

*24 February 2025*

* Checked for four 32 × 32 squares in the right order before drawing
  a farewell portrait. The game reused those sprite slots for other
  artwork between portraits.
* Compared the solid pixels of the lettering with the original frame
  to catch a missing stroke against the new backgrounds.

### 0.4.17 — Small objects on the table

*13 February 2025*

* Separated Locke’s quill from the letter beneath it. The paper
  could lie flat while the feather rose above the writing.
* Kept the moving glint on Cyan’s sword. Cropping the blade to its
  outline in a single frame clipped the highlight as it travelled.
* Split the two glasses in Terra’s scene down the middle of the
  original drawing so each glass had its own rim and base.
* Compared the proportions of the diving helmet and bouquet in the
  original ending. Tilting an object on the table changed how tall it
  looked in the shot.

### 0.4.16 — Falling clear of the Blackjack

*2 February 2025*

* Followed each falling figure until the game stopped supplying its
  position. Continued the fall from the last visible point so the
  figure could leave the wider picture naturally.
* Kept the pieces of each sprite together as the fall gathered speed.
  A character’s head and body could otherwise start falling a frame
  apart.

### 0.4.15 — The Floating Continent and the collapse

*25 January 2025*

* Built the rising land, forests, houses and waterfalls for the Floating
  Continent sequence. The opening fade follows the game’s own counter.
* Animated the fissures opening across the village and added falling
  debris.
* Joined the village streets to their retaining walls so cracks only open
  where the terrain is meant to break.
* Rebuilt the breakup of the Blackjack and the fall of its separate parts.
* Added a cinematic review tool to inspect
  the same frame from six angles and compare it with the original shot.

### 0.4.14 — A crack through the village

*14 January 2025*

* Marked the two levels where the characters stand in the village quake.
  Used the street height under their feet, even at the lip of the
  fissure.
* Kept a shallow furrow in the grass separate from the main break
  in the ground. The two marks looked much alike from above.
* Repaired a patch of paving where the visible street sat above the
  path the game used for movement.
* Checked the ground under each character’s feet in the
  quake tests
  as the crack spread past them.

### 0.4.13 — The first view of the rising island

*8 January 2025*

* Read the centre and scale of the Floating Continent from the
  original picture as the island rose. The same shot now lined up
  whether the game had just loaded or had run from the start.
* Waited for the island artwork to finish loading before switching
  views. An early frame could still contain tiles from the previous
  scene.
* Kept the original picture when the map or camera values fell
  outside the range used by the sequence.

### 0.4.12 — A flash in a single window

*6 December 2024*

* Split the lighting report into changes
  across the whole picture and flashes in small patches. A single
  window could brighten without moving the average for the street.
* Measured the partial blocks along the edge of the picture by their
  actual size. A flash there had been harder to spot than one near
  the centre.
* Replayed the walks through Mobliz and Kohlingen at two fields of
  view. Checked the original frame when a passing sprite or an
  animated tile tripped the same test as a flickering lamp.

### 0.4.11 — Light through a moving scene

*27 November 2024*

* Stopped nearby lamps swapping in and out as the camera crossed a street.
  A new light has to be noticeably stronger to displace one already in view.
* Faded lights in and out over a quarter of a second at the edge of the
  active area.
* Stopped fog, fire and water glowing after an event fades the scenery
  to black but leaves the characters visible.
* Added flicker checks over nine recorded
  walks. The report shows the matching SNES frames so a palette animation
  can be distinguished from a fault in the lighting.

### 0.4.10 — Rain on the roofs of Zozo

*17 November 2024*

* Placed each splash on the surface the drop struck. Rain hitting
  the upper walkways had been splashing on the street far below.
* Ruled out steep surfaces when placing splashes. Rings of water
  had appeared halfway up the walls of the tower.
* Flattened the rings left by drops to match the angle of the ground.
  Let a few bright flecks break away at the edge of each splash.
* Took the tint of the rain from the game’s palette so the streaks
  kept the blue of the original scene.

### 0.4.9 — Fire, steam and rain

*4 November 2024*

* Attached Narshe’s steam jets to their outlets and added drifting smoke
  above the buildings.
* Gave hearths sparks and ash, campfires hot coals and burning buildings
  flames that climb the walls.
* Added a glowing edge where lava meets rock and smoke above the burning
  house battle stage.
* Added rain in front of and behind the party, mist in caves and moving
  cloud layers below the summit of Kefka’s Tower.

### 0.4.8 — Dust, spores and fireflies

*24 October 2024*

* Tried pale drifting spores in caves and warmer specks of dust in
  interiors. Placed them above the local floor so they followed the
  changes in height from one room to the next.
* Stopped particles appearing in the black space outside a room.
  This was easiest to see at the open edge of a cutaway wall.
* Added fireflies to forest scenes at night. Varied their starting
  positions and drift so they didn’t move in a single group.

### 0.4.7 — Rapids and the Serpent Trench

*19 October 2024*

* Added separate water effects for ponds, canals, moats and the open
  coast. Waves now break along the shore.
* Followed the bends of the Lete River with white water and spray at the
  drops.
* Built the Serpent Trench in 3D from the surveyed seabed. Raised the
  camera where a ridge would otherwise hide the party.
* Made the party visible in the current. Added bubbles and moving
  patterns of light on the sand.
* Prevented the current advancing twice when the renderer draws the same
  game frame again.

### 0.4.6 — Finding the bottom of the Serpent Trench

*6 October 2024*

* Separated sand, rock faces and the narrow rims of ledges on the
  underwater map. A bright strip along
  the top of a wall had been turning into a second step.
* Stood the kelp and coral up from the seabed. Gave the kelp a
  sideways sway while the coral and loose stones stayed fixed.
* Traced the original route through the canyon. A nearby ridge could
  hide the party from a low camera angle.

### 0.4.5 — Where the river drops

*26 September 2024*

* Followed the top and bottom of each waterfall across its width.
  A single height for the whole lip left daylight under one end
  where the rock stepped down.
* Stretched the water pattern in the direction of the drop and
  gathered the foam at the foot of the falls. Kept the calmer water
  beyond the landing pool clear.

### 0.4.4 — Reflections along the bank

*7 September 2024*

* Used the colours already in the water tiles to shade the ripples.
  A common blue had washed out the difference between a shallow
  canal and a dark stretch of river.
* Turned the streaks in the water with the local current. A bend in
  the bank could otherwise send them straight into the stonework.
* Gave the water beside the Imperial Camp a faster current than the
  canals in town. Softened the glints on the faster water.

### 0.4.3 — Checking the battle scenery in isolation

*25 August 2024*

* Captured the fighters, attack effects and command windows separately
  with the raised scenery switched on and off.
* Compared the fighters’ outlines in both pictures. This picked up
  small changes around boots and weapon tips that were easy to miss
  against a different background.
* Rechecked which parts of the floor were solid after a palette
  change. The floor test also checks
  the same spot one screen width away where the tiles repeat.

### 0.4.2 — The last few steps of an escape

*13 August 2024*

* Kept track of each party member’s last step separately. One
  character finishing an escape could no longer carry a stationary
  companion along with them.
* Fixed a second draw of the same frame moving a fleeing character
  another step towards the edge.
* Checked escapes to both sides and
  cleared the extra movement as soon as the game placed the fighter
  back on the stage.

### 0.4.1 — Beyond the edge of the battle screen

*4 August 2024*

* Continued the movement of fleeing characters until they clear the
  widescreen picture. They could stop at the old screen boundary.
* Tracked enemies drawn into the background across scrolling seams,
  including enemies whose artwork is flipped.
* Kept the pieces of a moving monster together when part of its sprite
  extends past its usual position.
* Extended the outlines of screen-shaped attacks into the sides of the
  picture. Force Field and Quadra Slam still use the original image.

### 0.4.0 — Widescreen battle stages

*26 July 2024*

* Matched the mosaic at the start of an encounter to the block sizes
  and timing of the original screen.
* Extended battle scenery to 16:9 while keeping the fighters in their
  original positions.
* Gave each backdrop its own floor and horizon. Snow in Narshe, the
  wooden Opera House stage and the metal train roof use different surfaces.
* Applied the raft measurements to the Lete River fight. Kept the mine
  cart under the party in its battle backdrop too.
* Added a panorama test covering all 56 background slots at three widths.

## Versions 0.3.0–0.3.30 — *13 May 2023* – *12 July 2024*

The town surveys put whole streets on a
common scale. Walking the party up a flight of stairs revealed small
gaps that a still picture could hide.

### 0.3.30 — Keeping the raft under the party

*12 July 2024*

* Tried widening the Ultros battle on the Lete River. Stretching the
  background evenly moved the raft sideways under the party’s feet.
* Measured how much room the picture needed on either side of a fixed
  point on the planks. The raft sat off centre, so the two sides needed
  different amounts of stretch.

### 0.3.29 — Looking past the battle screen

*9 July 2024*

* Lined up the original battle picture inside a wider test window.
  Kept the area occupied by the command box visible while judging
  how much of the floor to extend.
* Marked the line where the ground meets the scenery in a meadow,
  the Narshe mines and the Opera House. A single dividing line cut
  into the distant mountains in one scene and the stage in another.
* Compared the train roof with the inside of a carriage. The roof
  could continue past the edge of the picture, while the carriage
  needed to keep the spacing of its seats and windows.
* Checked the background columns
  from left to right. A column sampled out of order made a narrow
  strip of scenery run backwards near the edge.

### 0.3.28 — Trees just outside the picture

*22 June 2024*

* Skipped distant trees as the camera scrolled through town. Kept
  a wider margin for shadows so a tree just off screen could still
  cast a shadow across the road.
* Left eight pixels of space around the visible area for moving
  branches. A crown swaying into view could otherwise appear all at
  once along the edge.
* Cut the number of drawing calls for shadows by sending a whole
  crown to the graphics card at once. Left out the extra leaves
  tucked inside the tree.

### 0.3.27 — A shadow across the whole map

*2 June 2024*

* Fixed a one-frame shadow that could cover
  the town during a camera pan. A tree just behind the camera was
  stretching to many times its size.

### 0.3.26 — Where the forest meets town

*27 May 2024*

* Fitted individual conifers into the groves in Maranda and Tzen,
  including clumps cut off by roofs or the edge of the map.
* Stopped grass poking through the base of a trunk. Footprints and
  flowers now respect the same boundary.
* Fixed a fence disappearing when a tree occupied part of the same tile.

### 0.3.25 — Houses, counters and doors

*16 May 2024*

* Fixed disappearing walls on ruined houses. A gap in the roof used to
  hide the wall below it.
* Kept open ground clear between buildings even when their roofs touch.
* Cut doorways down to the height of the floor outside. Opening a
  double door now leaves the wall on either side intact.
* Joined shop counters to the back wall and made the objects on them
  follow the height of the counter.
* Filled missing floor tiles under raised furniture with the nearest
  matching boards or paving when both map layers were obscured.

### 0.3.24 — Turning the corner of a house

*5 May 2024*

* Matched the courses of stone on a side wall to the rows on the
  front. They had drifted apart on buildings with taller façades.
* Ran the corner trim down the exposed edge. Used a neighbouring
  strip of plain masonry to fill the wall behind it.
* Fixed hanging signs drifting away from the wall when its height
  changed. Replaced the flat copy of each sign with clean wall tiles.

### 0.3.23 — Trees, fences and small props

*30 April 2024*

* Separated neighbouring trees by their trunks, even when their crowns
  touch. Dry branches stay rigid while the leaves move.
* Corrected roof trim and garden tiles that were sprouting conifers.
* Cut out the gaps between fence rails in both the fence and its shadow.
* Gave wells a rim and an upright frame. Kept gaps between gear teeth
  open as the machinery turns.
* Stopped door and window artwork repeating along the sides of buildings
  when the renderer fills in a missing wall.

### 0.3.22 — One barrel on top of another

*12 April 2024*

* Looked for the rim of each barrel in a stack. The bottom of one
  barrel and the lid of the next sometimes shared a single tile.
* Joined a loose lid to the body below it. Kept the curve of each
  rim even where two barrels stood side by side.
* Left small fragments of cropped barrels on their original surface.
  A few pixels of wood could otherwise become a full barrel.

### 0.3.21 — Wells, pipes and gear wheels

*7 April 2024*

* Used the stone basin to identify a well. The same wooden uprights
  also appear beside doors and along fences.
* Rounded the long straight runs of pipe and kept the original
  outlines at elbows and valves.
* Checked the gears at several points in their animation. A gap
  between two teeth in one frame could contain a tooth in the next.

### 0.3.20 — The floor beneath a table

*23 March 2024*

* Built a test table with separate legs and a top. Looking through the
  legs exposed a patch of the original tabletop on the floor.
* Tried filling the gap with the floor from the lower map layer. Some
  rooms had no floor tiles there either.
* Kept wall fittings out of that search. A fixture could otherwise
  end up on the floor in front of the wall that held it.
* Removed a second counter that appeared inside the first one at
  the timber inn. The room plan and the furniture catalogue had
  both supplied the same piece.

### 0.3.19 — The ledges at Crescent Mountain

*28 February 2024*

* Cut narrow shelves into the cliff where the original map showed
  green ledges. The renderer had mistaken the green strips for trees.
* Kept the riverbank fixed while the water changed underneath it.
  A transparent patch in the moving layer could open a hole along
  the shore.

### 0.3.18 — Caves and the Veldt riverbank

*13 February 2024*

* Rebuilt mine passages and cave chambers from surveyed floor and wall
  heights. Kept the visible ledges separate from the party’s walking level.
* Closed the exposed ends of the rock faces on the Veldt riverbank.
* Joined the water across the whole channel. A break in the SNES overlay
  had split the river into two surfaces.
* Removed diagonal dark streaks that appeared as the grass swayed on the
  riverbank.

### 0.3.17 — Timber paths in the mines

*3 February 2024*

* Followed each timber walkway through the rock before raising the
  walls. Kept the boards level where they crossed a join between
  two sections of the cave.
* Joined neighbouring sections of rock at the top and bottom.
  This closed the cracks visible when looking along a passage.
* Kept the black space outside the chamber behind the rock. Raising
  the whole tile had filled in parts of the curved cave mouth.

### 0.3.16 — The Phantom Forest and the Opera House

*29 January 2024*

* Joined the T-shaped station platform to its entrance and added the
  iron rails. The second lamp follows the story version of the station.
* Built the train’s carriage shells, couplers and ladders. The boiler,
  cab and chassis form separate parts of the engine.
* Closed the notches in the curved carriage roofs and hooked the ladder
  rails over the eaves.
* Built the first Opera House balconies and mounted the stage artwork on
  upright panels.

### 0.3.15 — The view from the Opera House stalls

*18 January 2024*

* Split a test view of the theatre into the audience, balcony fronts
  and painted scenery. Checked the height of each row against the
  original picture before changing the camera angle.
* Marked the two levels of the stage and the steps between them.
  Used the columns at either side to check where the upper floor
  should meet the backdrop.

### 0.3.14 — Following the rails past the carriages

*6 January 2024*

* Placed the two rails and their sleepers on the scrolling background
  beneath the Phantom Train. The carriages could stay in place while
  the track moved past.
* Continued the sleepers beyond both ends of the view. Kept the
  spacing even when the background wrapped to the start of the map.
* Rounded the front of the boiler and checked the outline of the
  chimney and cowcatcher against the locomotive in the field view.

### 0.3.13 — The curve of a carriage roof

*15 December 2023*

* Compared the three train maps and
  marked the eaves and crest on each carriage. The roof rose another
  16 pixels above the eaves.
* Tried the same curved section on carriages of different lengths.
  The ends needed a curved face of their own to close the gap above
  the doors.
* Switched off the blur for the walk along the roof. The top of a ladder
  stopped just short of the eaves.

### 0.3.12 — The empty station

*25 November 2023*

* Used the empty Phantom Forest station to trace the platform edge
  without the party or train covering it.
* Measured the retaining wall from the lip of the platform to the
  foot of the stonework. The same 32-pixel drop continued around
  the turn into the entrance.
* Trimmed the forest backdrop at the undergrowth. A second strip
  of branches had appeared above the treetops where the background
  repeated.

### 0.3.11 — Climbing through Zozo

*8 November 2023*

* Laid out the tower and its flat roof in a test model. Kept a
  separate record of which doors led to which floors. Two rooms
  stored side by side on the map could be several storeys apart.
* Traced the diagonal stairs in both directions and checked the
  short bridges by the east and west buildings from street level.
* Separated five wall plaques from the masonry. Gave the two
  barrels their own outlines so they stood clear of the crates.

### 0.3.10 — From the pub to the landing

*12 October 2023*

* Followed the stairs in South Figaro’s pub up to the opening in
  the balustrade. Continued the landing through the gap at the
  same height as the top step.
* Shortened the rail at the front of the landing by one tile.
  The last square belongs to the floor and needed to stay clear.
* Reused the staircase in a house in Kohlingen, adjusting the rise
  from 48 pixels in the pub to 32 in the house.

### 0.3.9 — Every fork of the Lete River

*24 September 2023*

* Traced all three paths from the first fork in the
  raft route. Checked the outside
  of each bend where the raft came closest to the rock.
* Marked the entrances to the tunnels separately from the cliffs
  above them. This kept the route open under the north arch.
* Followed the upstream loop at the second fork back to the choice
  point. The water and both banks had to meet at the same height
  on the way round.
* Checked the route from the second rest stop down to Ultros and
  the stretch that carries Terra and Banon towards Narshe.

### 0.3.8 — South Figaro and the Lete River

*5 September 2023*

* Connected South Figaro’s streets at three heights and kept one water
  level below the town.
* Opened the passage under the front arch and matched the railings to
  the upper walk.
* Levelled both ends of the gangplank. Separated the stack of crates
  from the winch on the deck.
* Shaped the Lete River canyon from its rock faces. A tall cliff behind
  a tree can no longer pull the nearer riverbank up to its height.

### 0.3.7 — The quay at South Figaro

*26 August 2023*

* Tapered the ship’s hull towards the bow. A rectangular deck left
  corners of planking hanging over the water.
* Measured a 48-pixel rise from the water to the deck and quay. Followed
  the party across the gangplank to check the height at each end.
* Stood the mast and barrels on the deck before placing the smaller
  pieces of cargo. Checked the winch against a close-up of the
  original ship.

### 0.3.6 — Figaro Castle

*18 August 2023*

* Rounded the castle towers and opened up their crowns between the
  battlements.
* Connected the grand staircase to the upper walk and rebuilt the
  throne hall separately from the adjoining rooms.
* Animated the side towers moving in as the castle sinks and out again
  when it rises.
* Added sand spilling off the castle and dust at the moving edges.

### 0.3.5 — Above Figaro Castle

*7 August 2023*

* Gave the high walkway above the clouds its own plan. The sky fills
  unused space on this map and had been mistaken for another floor.
* Marked where the north bridge would meet the curve of each tower. Cut
  the rail back where it passed through the stonework.
* Checked the bridge from above and below, then followed the party
  along the wall walk using ordinary movement controls.

### 0.3.4 — Banisters and stair landings

*16 July 2023*

* Gave each end of a banister the height of the step beneath it.
  A level rail had buried the upper end in the landing.
* Fixed rails running away from the camera that looked like tall
  posts. Most of the painted strip represents the length of the
  rail, with only the last few pixels giving it height.
* Split runs at corners and kept one post at the join. Left out
  the second fence where the town already supplied a railing.

### 0.3.3 — Stairs and bridges

*27 June 2023*

* Used the party’s level to draw a bridge above or below the characters
  as they walked. Checked both routes against the saved views in Narshe.
* Built treads and risers for straight and diagonal stairs while the
  party follows a continuous slope.
* Fixed a step at the join between a stair flight and a wooden landing.
* Introduced shared builders for stairs,
  railings, trees, fences and props so fixes carry over to other towns.

### 0.3.2 — The paving under a railing

*2 June 2023*

* Corrected two Albrook paving tiles that
  had taken their label from a small piece of railing. The paving
  stayed flat when the rail stood up.
* Let a single tile carry several labels so a post, a stretch of
  rail and the ground below it could each keep their own shape.
* Reloaded corrections when the tile list changed. A fix could be
  checked in every street that used the same drawing.

### 0.3.1 — Finding the same fault in two views

*21 May 2023*

* Put pixel rulers beside the original picture and the HD render.
  A fault report could point to the
  same window or patch of paving in both pictures.
* Sorted the list of test scenes by how much of the picture changed.
  A fix to one roof could then be checked for changes in other towns
  that used the same tiles.

### 0.3.0 — Building from room surveys

*13 May 2023*

* Measured whole rooms and streets before placing individual parts.
  Neighbouring houses, caves and castle walls could now share edges.
* Separated roofs, walls, ground and props using tile identities. A
  change of palette no longer changes the shape of a building.
* Added town comparisons that capture
  the same walk in two builds and highlight the pixels that changed.

## Versions 0.2.0–0.2.25 — *4 June 2022* – *24 April 2023*

The options menu brought player controls and
display settings into the game. ROM checks determined which scenes could
use the new renderers.

### 0.2.25 — Two views of the same bridge

*24 April 2023*

* Saved a pair of test positions at the north
  bridge in Narshe. Both put the party on the same map square, once
  on the deck and once on the street below.
* Repeated the check at Jidoor’s gate. The arch should hide a character
  walking underneath it while leaving someone on the upper walk in view.
* Stopped the test setup from moving the party to the nearest walkable
  square for these shots. Even a step to one side could hide the fault.

### 0.2.24 — Returning to the same street

*8 April 2023*

* Picked fixed views of South Figaro’s west entrance, canals and dock.
  Seeing the same houses from several positions helped locate gaps
  that disappeared as soon as the camera moved.
* Set the world before loading each test scene. Jidoor shares a map
  between the World of Balance and the World of Ruin, and the town
  checks which one to show as the party enters.
* Extended the reload check to
  reject an unfinished fade or a dialogue box left open in front of the
  street.

### 0.2.23 — Unplugging the active controller

*30 March 2023*

* Passed control back to the most recently used pad still connected
  when the active one was unplugged.
* Cancelled a button assignment if the pad disconnected.
  Pressing a button on a second pad could no longer change the
  first pad’s layout.

### 0.2.22 — Getting out of a bad controller layout

*13 March 2023*

* Made the recovery gesture interrupt a button assignment. A player
  stuck at the prompt could get back to the Controls page.
* Waited for the buttons to come up before accepting another command.
  On a small pad the two buttons used for recovery could also confirm
  a choice or close the menu.
* Added a warning when Reset Controller would change the bindings on
  every pad sharing the same profile.

### 0.2.21 — Controllers with fewer buttons

*1 March 2023*

* Added an alternative reset gesture for pads without shoulder buttons.
  Hold the bottom and right face buttons with Start. Pads without Start
  use just the two face buttons.
* Fixed the recovery prompt asking for buttons the pad doesn’t have.

### 0.2.20 — Regional differences and ROM checks

*25 February 2023*

* Added separate layouts for US 1.0, US 1.1 and Japan 1.0. Adjusted the
  battle graphics reader for the shorter Japanese status-name buffer.
* Rejected empty images that still had a recognisable title in the
  cartridge header.
* Looked for a unique copy of a game table when a patch moved it. If two
  copies matched, the affected scene kept the original picture.
* Rechecked cached ROM information against the selected file at startup.
  A saved address could no longer override a change in the game code.

### 0.2.19 — When only part of a ROM matches

*4 February 2023*

* Checked which part of the game was running before choosing a
  renderer. A modified battle routine could use the original picture
  while the field maps still appeared in HD-2D.
* Used a fallback font
  for the English options menu when the ROM’s font couldn’t be verified.
  In-game dialogue kept its original lettering.
* Explained the restriction on the Video page when a ROM could only
  use the original picture. Selecting HD-2D left that picture intact.

### 0.2.18 — A sharper original picture

*27 January 2023*

* Added whole-number scaling for the SNES picture. Black borders
  took up the space left over at the edges of the window.
* Gave the original view and the 2D overlays in HD-2D a common
  sharpness setting. Switching views with **F1** kept the same
  treatment on the lettering.

### 0.2.17 — The same cartridge in different files

*18 January 2023*

* Compared the revision reported for a plain ROM, a copy with a
  copier header and a copy inside a ZIP. All three had to identify
  the same game before the renderer read its tables.
* Fixed loading a ROM from a ZIP that records the compressed size
  after the file data. Some archive writers leave the size blank
  at the start of the file.
* Accepted a ZIP with a readme at the top and a single ROM tucked
  inside a folder. A second game anywhere in the archive still
  triggered a warning.
* Added loader tests for a cut-off
  archive, an incorrect file size and a damaged game image.

### 0.2.16 — Browsing a long ROM folder

*11 December 2022*

* Listed folders before games and left the parent folder at the top.
  Hid dotfiles and skipped files the player couldn’t open as ROMs.
* Made the page buttons move ten entries at a time. On the ROM check
  screen the same buttons scroll through the compatibility notes.
* Corrected the mouse position in a scaled window. Clicking a file
  near the bottom of the list could select the row above it.
* Moved the hand to the option to choose another file when a ROM
  failed its check. Pressing confirm again went back to the picker.

### 0.2.15 — Selecting a ROM

*7 December 2022*

* Added the system file picker, drag and drop and a file browser that
  works from a controller.
* Remembered the last folder and rechecked a selected ROM if the file
  changed between launches.
* Accepted both `.sfc` and `.smc` files, including uppercase extensions.
  A 512-byte copier header no longer changes the detected revision.
* Added in-memory ZIP support on Linux. Archives with more than one ROM,
  damaged contents or an incomplete directory are rejected.
* Let players choose another ROM without losing their place. The new
  selection takes effect on restart.

### 0.2.14 — Returning to a window

*21 November 2022*

* Remembered the size of a manually resized window. Maximising or
  minimising it no longer overwrote the dimensions used on return
  from fullscreen.
* Fell back to the primary display if the saved monitor was unplugged
  and no other display matched its name.
* Added a second way back from a failed mode change. If the previous
  fullscreen mode was also unavailable, the player opened a window.

### 0.2.13 — Display modes

*13 November 2022*

* Added windowed, borderless and exclusive fullscreen modes, with
  monitor, resolution and refresh-rate selection.
* Added a ten-second countdown that restores the previous display mode
  unless the player confirms the change.
* Fixed a fullscreen setting that could stick after the driver denied
  the switch or timed out. The next launch now uses the last working mode.
* Made **F11** and the Display page share the same fullscreen setting.

### 0.2.12 — Two monitors with the same name

*3 November 2022*

* Tested the display list with two identical monitors. Their positions
  on the desktop supplied the left and right labels.
* Grouped identical resolutions into one row and listed the available
  refresh rates for that size, fastest first.
* Corrected the sizes shown on scaled desktops. A 1920 × 1080 mode
  could appear half as wide when the desktop used double scaling.

### 0.2.11 — Frame limits and V-Sync

*26 October 2022*

* Let the player cap the frame rate with V-Sync off. At a limit of
  30 frames per second, the game and its audio continued at their
  usual speed.
* Added a fallback to ordinary V-Sync when the driver declined
  adaptive V-Sync.

### 0.2.10 — Comparing video settings

*8 October 2022*

* Left the paused scene visible behind the Video page so changes to
  the picture could be judged against the same frame.
* Split the strength of the depth of field from the quality of the
  blur. Turning the strength down to zero switched the effect off.
* Gave the glow around lamps and the shading under objects separate
  controls. The Narshe mines made it easy to compare the two.

### 0.2.9 — A controller at rest

*5 September 2022*

* Stopped a slight drift on a spare controller from taking control
  away from the active pad. A deliberate stick movement still worked.
* Measured how far the stick moved from its centre in any direction.
  Diagonals now crossed the deadzone at the same distance as a
  straight push.
* Stopped a stick direction assigned to a shortcut from also moving
  the party through the default D-pad controls.

### 0.2.8 — A menu shortcut for pads without a Guide button

*25 August 2022*

* Added a choice of the Guide button, holding Select and Start
  together, or either method. Pads without a Guide button kept
  the two-button shortcut.
* Made the hold time adjustable from 0.2 to 1.5 seconds, with half
  a second as the default.
* Kept the button pair out of the game while it opened the menu.
  Using the shortcut no longer sent a stray Start press to the game.

### 0.2.7 — Controller profiles

*14 August 2022*

* Added default layouts and button labels for Xbox, PlayStation and
  Nintendo controllers. Players could swap A with B and X with Y on the
  selected pad.
* Let a newly connected pad take over with a button press. The keyboard
  stays active alongside it.
* Saved separate bindings for pads with serial numbers. Identical pads
  without serial numbers share a profile.
* Added a live input test, stick deadzone and trigger threshold.
* Added a way back into the menu after a bad remap. Holding Start and
  both shoulders for two seconds temporarily restores the defaults.

### 0.2.6 — Where the confirm button belongs

*6 August 2022*

* Tried the same menu on different pads. The A button sits at the
  bottom of an Xbox pad and on the right of a Nintendo pad.
* Separated the names shown in the prompts from the actual bindings.
  Changing the labels left a custom layout alone.
* Plugged in a Nintendo pad and an Xbox pad together. Changing the
  layout on one had to leave the other alone.

### 0.2.5 — Letting go of a key

*22 July 2022*

* Cleared held directions when the window lost focus. Releasing an
  arrow key in another application could leave the party walking
  when the game came back.
* Cancelled a key assignment if the player switched windows in the
  middle of it. Returning to the game left the old binding intact.
* Allowed held arrows to scroll a list. Holding the screenshot key
  now took a single picture until the key was released.

### 0.2.4 — Smoothing out the volume preview

*19 July 2022*

* Waited a quarter of a second before starting the preview. Moving
  past the volume sliders on the way to another setting no longer
  played a burst of sound.
* Blended the end of the preview into the beginning to soften the
  click each time the clip repeated.
* Smoothed the change in level between slider positions and faded
  the preview out when leaving the page.

### 0.2.3 — Keyboard shortcuts and menus

*2 July 2022*

* Allowed two bindings per action. Assigning an occupied key swaps it
  with the previous binding.
* Kept essential menu controls available when clearing bindings or
  loading an incomplete older layout.
* Stopped a held confirm button from accepting the first choice in a
  newly opened menu or prompt.
* Added remappable shortcuts for pause, fast-forward and screenshots.
* Bound **F5** and **F9** to save and load a single `quick.state` file.

### 0.2.2 — Music and sound effects

*27 June 2022*

* Split master, music and sound-effect volume using the voices assigned
  by the game’s sound driver.
* Routed wind, waterfalls and the Phantom Train’s brakes through Sound
  Effects. The train’s melody follows Music.
* Looped the last few seconds of game audio as a preview while adjusting
  a slider.
* Added background muting and a separate option to pause when the game
  loses focus.

### 0.2.1 — Moving between the options pages

*16 June 2022*

* Added **Page Up** and **Page Down** alongside **Q** and **W**.
  Moving past Display returned to Game, and going back from Game
  opened Display.
* Remembered the selected row on each page. The hand skipped
  headings and information rows as it moved down the list.
* Added confirmation prompts for Reset and Quit so an accidental
  press could be cancelled without losing progress.

### 0.2.0 — Options and ROM identification

*4 June 2022*

* Built an options menu from the game’s window patterns, colours, font
  and hand cursor. Opening it pauses the game and fades the audio.
* Added Game, Controls, Gamepad, Audio, Video and Display pages.
* Saved changes as they were made and restored them at startup.
* Read the ROM from the path supplied at launch. Used its checksum to
  identify the game and showed the title, revision, size and support
  level before play.

## Versions 0.1.0–0.1.25 — *13 March 2021* – *28 May 2022*

The first build could switch between the SNES and HD views in the middle
of a walk. Battles and world travel followed, along with
repeatable test scenes.

### 0.1.25 — Camera settings and the first menu tests

*28 May 2022*

* Added a command-line override for individual settings. Used
  `field.pitch` to compare camera angles at the same doorway without
  rebuilding the player.
* Compared the original picture and the HD view at several window
  sizes. Kept the centre of the 4:3 picture in the same place when
  switching views.
* Checked the game’s window patterns, text colours and pointing hand
  together in a shop menu as a reference for the new options screen.

### 0.1.24 — Finding slow frames

*13 May 2022*

* Made benchmark runs draw every frame.
  A pair of screenshots could look identical even when the game
  paused between them.
* Logged individual frames over 16 milliseconds alongside the average
  time for a run. This made a single long pause easy to find.
* Compared a walk through South Figaro with a fixed view of the same
  street to separate the cost of scrolling from drawing the town.

### 0.1.23 — Rebuilding the test scenes

*26 April 2022*

* Saved the steps used to reach a scene alongside its picture and
  game state. A change to the starting state could then be carried
  through the whole set of scenes.
* Allowed more time for the world map to fade in. At the point where
  a field map was ready for a picture, the world could still be black.
* Reloaded each state and ran it for five frames to check that the
  game was still in the expected scene.
* Added a map atlas with several rooms on each
  sheet. A missing floor or a misplaced party stood out at a glance.

### 0.1.22 — Repeatable test scenes

*9 April 2022*

* Added headless runs with button presses
  scheduled by frame number. A run can start at power-on or from a state.
* Saved the HD view and the original picture at a chosen frame so small
  changes can be compared side by side.
* Added scene tools to jump to a map, start a battle
  or open a particular shop or dialogue box.
* Added CPU and GPU frame timings and a log of changes between renderers.
* Bound **F2** to reload shaders during testing without restarting the
  game.

### 0.1.21 — Keeping the text sharp

*30 March 2022*

* Drew dialogue and battle windows after the camera effects. This
  stopped the bottom row of commands blurring along with the floor
  under the party.
* Preserved the game’s brightness on each line of the window so the
  lettering still faded out with the scene.
* Adjusted the near and far blur separately. A roof close to the
  camera could soften without losing the road in the distance.

### 0.1.20 — Light and focus

*12 March 2022*

* Added shadows beneath characters and props to show where they meet
  the floor.
* Placed local lights at windows, torches and lamps. Warm light can
  reach a character as they walk past.
* Added tilt-shift depth of field and kept the party sharp when a nearby
  object falls into the blurred foreground.
* Applied bloom and colour grading before the game’s fade to black so
  bright areas disappear with the rest of the scene.

### 0.1.19 — Light in the mines

*6 March 2022*

* Tried small pools of light around the lamps in the Narshe mines.
  Used the rails to judge how far the light should reach before the
  next pool began.
* Compared the lamps with the hearth in Arvis’s house. The fire
  needed to light a broad patch of floor while the lamps picked out
  individual posts along the track.

### 0.1.18 — Checking the palette under different light

*23 February 2022*

* Set up a neutral view with fog, grain and colour tints switched off.
  This made it easier to tell whether a colour had changed while
  reading the SNES palette or while lighting the scene.
* Corrected the conversion from palette colours to the values used
  for lighting. An evenly lit surface now matched the original tile.

### 0.1.17 — Travelling on foot and by chocobo

*4 February 2022*

* Kept the minimap and position marker in the corner of the screen
  as the ground moved beneath the party.
* Let the party leader’s silhouette show through dense trees. It
  was easy to lose sight of the party under the canopy.
* Checked the change from walking to riding a chocobo. Kept the rider
  and mount together as they turned at the edge of the forest.

### 0.1.16 — The world map in miniature

*27 January 2022*

* Switched to the new terrain as the party left town. Raised the desert
  dunes and added a sky and reflections on the sea.
* Gave the two worlds separate tile records.
  The same tile number can mean a waterfall in the World of Balance and
  a tower in the World of Ruin.
* Separated neighbouring houses that merged into one tall floating
  building when a roof touched the next house.
* Kept town and castle icons together as the camera crossed the point
  where the world map wraps around.
* Joined conifers split across tile boundaries and kept grass off the
  rocks and water along the coast.
* Made ripples travel along narrow rivers that share their tile with
  the open sea.

### 0.1.15 — Mountain passes

*17 January 2022*

* Split the mountains into foothills, slopes and summits. A single
  height for every rock tile had turned a long ridge into a plateau.
* Rounded the foot of each slope within the outline of the rock.
  This kept the grass path between the peaks near Narshe clear.
* Followed the river above Baren Falls to check that the raised banks
  left a continuous channel all the way to the waterfall.

### 0.1.14 — Putting towns back on the ground

*4 December 2021*

* Stood town and castle icons upright. Filled in the ground underneath
  to remove the flat copy of each building still visible on the map.
* Restored sand under Figaro Castle using a neighbouring desert tile.
* Fixed buildings picking up a strip of sea along the coast. Where
  neither side supplied matching terrain, the tile in front provided
  the ground. Doma Castle’s narrow peninsula made a useful check.

### 0.1.13 — Drawing the shoreline

*28 November 2021*

* Split mixed coastal tiles into land and water a pixel at a time.
  Marking a whole square as sea had cut corners off small islands.
* Used the coastline around Thamasa to check the shallows and the
  width of the strip of surf.
* Tried a stretch of the World of Ruin coast with the same shoreline
  code. Kept the red-brown tint of its water.

### 0.1.12 — A continuous map

*25 October 2021*

* Read the full 256 × 256 world map and assembled each square from
  four smaller tiles. This gave the camera a view beyond the strip
  of terrain visible on the original screen.
* Joined opposite edges in both directions. Fixed a jump at the seam
  by treating scenery in the first column as one step away from the
  last column.

### 0.1.11 — Leaving Narshe

*9 October 2021*

* Followed Terra and Locke from the south end of town onto the
  plains. Switched from street coordinates to the party’s position
  on the world map as the new map loaded.
* Loaded a separate scene at the town entrance to check the reverse
  transition. Matched the party’s first step back in town to the
  original picture.
* Compared a walk on the plains with a view from the Blackjack. In
  flight, the camera needed to tilt up enough to bring the horizon into
  view.

### 0.1.10 — Whelk and the return to the mines

*22 August 2021*

* Tracked Whelk’s head and shell separately. When the head withdrew,
  the shell stayed on the stage and the head could reappear in place.
* Kept the scripted warning at the top of the battle screen visible
  while the command window was open below.
* Cleared the battle positions when the fight ended. Checked that
  the party reappeared by the gate as the field faded back in.

### 0.1.9 — Movement during an attack

*6 August 2021*

* Separated a fighter’s place in the formation from the small steps
  forward and back during an attack.
* Fixed a fighter sliding towards the back of the stage during a leap.
  Measured the jump from the landing spot so the figure rose straight
  up from the floor.
* Applied screen shake to the battlefield and its occupants together.
  The command window stays steady during a hit.

### 0.1.8 — Damage numbers and target markers

*11 July 2021*

* Drew damage numbers over the fighters so a tall monster in front
  could no longer hide a hit on the creature behind it.
* Handled attacks that hit several enemies at once. The game uses a
  different set of digit tiles for the separate totals.
* Kept the targeting hand out of the monster cut-outs. Moving the
  hand to a new target left the previous figure intact.
* Drew status symbols with the interface so a flash on a fighter
  left the symbols in their usual colours.

### 0.1.7 — First battles

*3 July 2021*

* Built a floor and backdrop from the current battle background.
* Stood the party and monsters up as lit cut-outs and followed the
  positions supplied by the game.
* Separated commands, names, hit points and gauges from the scenery so
  the camera and lighting leave them readable.

### 0.1.6 — From the street to the battle screen

*29 June 2021*

* Logged the game mode during the first guard encounter in Narshe. It
  switched to battle well before the command window opened.
* Read each fighter’s position and visibility separately. A monster
  could already have a place in the formation while the game was
  still holding it off screen.
* Compared the two guards in town with a pack of Lobos on the snowfield.
  The enemies shared artwork within each group but needed separate
  positions and targets.

### 0.1.5 — Windows that open over a moving map

*3 June 2021*

* Checked the rows of the screen occupied by dialogue as the box
  opened and closed. Reserving the full height too soon hid a strip
  of the scenery above the border.
* Kept the countdown digits in the corner while the camera scrolled.
  Released those sprite slots back to the scene when the timer ended.

### 0.1.4 — Field maps

*26 May 2021*

* Extended the street experiment to other field maps. Changes in
  walkable ground became terraces and cliff faces, with the game still
  deciding where the party could go.
* Stood up signs, lamps and characters and followed the game’s scroll
  position with the camera.
* Drew dialogue over the completed scene. A text window can open at
  either end of the screen without passing behind a roof.
* Kept animated tiles and palette changes in step with the game by
  reading their current values each frame.

### 0.1.3 — Walking through the gate

*2 May 2021*

* Held back changes to the scenery until the game displayed the new
  tiles. A doorway could otherwise open a frame early.
* Compared the gate in the Narshe mines before and after it broke open.
  Checked that the gap lined up with the party’s route.
* Skipped hidden party members during scripted movement. A character
  waiting off screen could otherwise appear beside the leader.

### 0.1.2 — Backgrounds that scroll at different speeds

*19 April 2021*

* Read the starting position and scroll rate of each background as
  the game ran. A distant layer could slide past a stationary wall.
* Kept details attached to the street when the game scrolled two
  layers together, even if their starting positions were different.
* Corrected a repeat at the edge of a small map. Each layer now wraps
  at its own width and height.

### 0.1.1 — Keeping pace with the game

*21 March 2021*

* Moved the running game and the renderer onto separate threads.
  The amount of audio waiting to play set the pace of the game.
* Let the renderer pick up the latest complete picture after a slow
  frame. This stopped a queue of old pictures building up behind
  the player’s input.
* Held a direction while switching views. The party kept walking without
  losing a step or waiting for another key press.

### 0.1.0 — First playable renderer

*13 March 2021*

* Connected the renderer to the running
  SNES game, leaving movement, encounters and events under its control.
* Captured the map, sprites and palettes from the same displayed frame.
  This kept the renderer from reading a character’s next position while
  still drawing the previous frame.
* Drew the streets of Narshe in 3D. Battles, the world map and menus
  still used the original picture, so play could continue beyond the
  test area.
* Added **F1** to switch views without resetting the game.

## Planning and prototypes (0.0.1–0.0.21) — *15 September 2018* – *26 February 2021*

The original notes begin with the
[first playable build](#010--first-playable-renderer). The
engine design and scenes along the
test route suggest how the early experiments
led up to it.

### 2021 — Preparing for live play

#### 0.0.21 — From the streets of Narshe into battle

*26 February 2021*

* Traced the change from the street to the first guard battle and back
  in a sequence of SNES frames. Marked where the street view had to
  give way, even while the old map was still in memory.
* Compared the last street frame with the first view of the plains
  outside Narshe. The change of scale called for a separate camera.
* Planned to show the original picture whenever the new renderer had
  nothing ready for the current scene. That left a way through menus,
  transitions and battles while work on the field continued.

#### 0.0.20 — One frame out of step

*3 February 2021*

* Compared consecutive frames of a walking character. On the frame
  where the camera began to scroll, the sprite and the paving beneath
  it appeared to slip apart by a pixel.
* Traced the slip to the timing of the two readings. The game could
  already be preparing the next step while the screen still showed
  the previous one.
* Listed what had to travel together for each picture, including the
  map, scroll offsets, character positions, tile graphics and palettes.

#### 0.0.19 — Animated tiles and palette changes

*23 January 2021*

* Stepped through captures with the party standing still. A patch of
  water could change colour even when every tile number stayed the same.
* Compared a palette change with an animation that replaced the pixels
  in a tile. Saving the map and its colours alone missed the second case.
* Stepped through a fade to black to check that the characters and
  scenery darkened at the same rate.

### 2020 — First renders

#### 0.0.18 — The opening conversation

*11 December 2020*

* Tried drawing the dialogue window on the same plane as the cliff
  overlooking Narshe. The top line of text came out smaller than the
  bottom one.
* Kept the window square to the screen in the mock-up. Tried it at
  both ends of the picture to check the space around the speakers.

#### 0.0.17 — Colour and fine detail

*16 October 2020*

* Compared an evenly lit render with the SNES picture. Used the snow
  in Narshe to check the highlights and the mine entrance to check how
  many shades were still visible in the dark.
* Sampled the centre of each source pixel. This kept the colour of a
  neighbouring tile out of thin outlines along the edges of walls.

#### 0.0.16 — A step behind a railing

*27 September 2020*

* Placed the same figure on either side of a railing in two test views.
  Drawing the character last in both views left the boots visible
  through the rail on the far side.
* Checked which parts of the original foreground covered the figure.
  A rail could hide the lower half of a character while leaving the
  head and shoulders in view.
* Repeated the check at a bridge with the figure on the lower path.
  The deck had to cover the figure even where both paths shared a
  square on the map.

#### 0.0.15 — Scrolling past the edge of the picture

*7 September 2020*

* Offset the view a pixel at a time across a row of tiles. Corrected
  a jump at the point where the next column came into view.
* Tried a character entering from the left. Kept the visible part of
  the sprite on screen while its centre was still outside the frame.
* Compared two views during a screen shake to separate the brief
  displacement of the picture from a change in the party’s position.

#### 0.0.14 — Steps and jumps

*19 May 2020*

* Placed a figure at the foot of a staircase, halfway up and on the
  landing. A single height for the whole flight left the middle pose
  standing in mid-air.
* Tried the same poses with the figure’s feet following the rise of
  the steps. Checked the join at the landing from a shallower angle.
* Kept the extra height of a jump separate from the ground beneath
  the character so a landing returned the feet to the same spot.

#### 0.0.13 — Standing the characters up

*4 April 2020*

* Assembled the pieces of a character sprite on an upright cut-out
  and used the feet as its point of contact with the floor.
* Lined up successive walking poses over one paving stone. Anchoring
  each pose to its visible outline made the figure bob as the arms
  and legs moved.
* Used the character’s position on the map for the anchor. This also
  let a taller Magitek suit stand on the same mark as a person.

#### 0.0.12 — Camera angles and doorways

*29 March 2020*

* Compared the angled view with the original picture to check the
  width of streets and the height of walls.
* Lowered the camera in small steps until the roof in front began to
  hide the next doorway. Used the threshold as a check on how much of
  the route through town remained visible.
* Tried a narrower field of view to keep the far end of the street
  from shrinking too much.

#### 0.0.11 — The first raised street

*8 February 2020*

* Built a still scene from a strip of road, a wall and the ground
  above it. Folded the painted front of the wall up from its base.
* Extended the test to a cliff several tiles high. Matched the top
  edge of the rock face to the edge of the upper path to close a
  strip of daylight between them.
* Checked the result from the 45° reference view before tilting the
  camera. A visible seam at 45° meant the pieces already disagreed
  on the original map.

### 2019 — Map tests

#### 0.0.10 — Giving a flat wall height

*25 November 2019*

* Worked out how to turn the painted front of a wall into height
  without moving its base.
* Calculated where a ledge one tile high would appear in the 45°
  reference view. Its top edge would move up the picture by one tile.
* Used the same rule for taller walls.
  Each tile of height called for moving the upper floor one tile towards
  the camera.

#### 0.0.9 — A common scale for maps and sprites

*12 October 2019*

* Tested a scale of one world unit per SNES pixel. A 16-pixel doorway
  and a character standing in it could now be measured on one grid.
* Marked the centre of the square under a character’s feet, eight
  pixels in from each edge. Used that point to compare the position
  stored by the game with the sprite in the picture.

#### 0.0.8 — Two paths through one square

*28 August 2019*

* Compared the map layers with the tiles the party could walk on.
  Bridges made a useful test because two paths could cross on screen
  and still be a storey apart.
* Traced the upper and lower routes separately. The walkable squares
  showed where a character could go, but the character’s level
  determined whether the bridge went in front or behind.

#### 0.0.7 — Finding the edge of a street

*18 June 2019*

* Laid the game’s movement restrictions over the street tiles. The
  outline picked out the foot of a building even where the roof
  extended across the path.
* Checked blocked squares individually. A wall, a tree and a fence
  could all stop the party, but raising every one into a solid wall
  would close off the view between the fence posts.
* Marked entrances separately so a lintel painted above a door could
  span the opening without filling it in.

#### 0.0.6 — Separating the background layers

*25 April 2019*

* Drew the three field layers separately to see which one supplied
  the ground, which added detail and which covered the party.
* Compared two pictures after the map had scrolled. A distant
  backdrop could move at a different rate from the street below it.
* Gave each layer its own starting point. This lined up the details
  again on maps where the layers began several tiles apart.

#### 0.0.5 — Missing outlines and reversed tiles

*6 April 2019*

* Corrected corner pieces that faced the wrong way when a map reused
  the same tile with a horizontal or vertical flip.
* Treated palette index zero as transparent. Using the colour black
  instead had punched holes in dark outlines.

#### 0.0.4 — Rebuilding a patch of map

*17 February 2019*

* Reassembled a 16 × 16 field square from its four 8 × 8 tiles and
  compared it with the same patch in the original picture.
* Joined neighbouring squares into a strip of street. Repeated paving
  made it easy to spot a tile read from the wrong row.
* Tried the same drawing with different palettes so each square could
  keep the colours selected by the map.

### 2018 — Project start

#### 0.0.3 — A reference picture

*7 December 2018*

* Used the original 256 × 224 picture for pixel measurements and a
  centred 4:3 view to judge the proportions on screen.
* Picked out the edges of doors, paving stones and steps as points
  that should still line up when the scene gained depth.

#### 0.0.2 — Streets, cliffs and cut-outs

*4 November 2018*

* Sketched the street in Narshe as a cross-section. The road would
  lie flat, the cliff would rise from its edge and the upper path
  would sit on top.
* Tried a paper cut-out approach for people, lamps and signs so their
  original silhouettes would still read from the game camera.
* Set aside the dialogue window and cursor as parts of the picture
  that should stay fixed when the camera moved.

#### 0.0.1 — Scope of the project

*15 September 2018*

* Began planning a pop-up book version of Final Fantasy VI. The scenery
  would have depth and the original pixel art would cover its surfaces.
* Set the scope around the fixed game camera, with the SNES game still
  responsible for story events, combat and saves.
