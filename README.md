# Zero OS · Zero · Ezero

An experimental operating system, an original self-hosted language and compiler,
and an easier language built on Zero. Project implementations are written in
**Zero or Ezero**, with original internal formats and tools.

**License: GNU GPL version 3 only (GPL-3.0-only).** The project owner has licensed
the original project source and distributed programs under GPLv3. See [LICENSE](LICENSE).
The official license text is also available in our own [LICENSE.ztext](LICENSE.ztext).

## Zero OS 0.44.67

Rehearse a SATB score with any one part emphasized. The native SDK command zero-choir-practice renders the selected part at four times the backing amplitude. The guest kit includes four recordings of the same chord. Load alto.wav or bass.wav with rhythm track, then enter mic play.

[Choir rehearsal example](verification/zero-0.44.67.ztext) · [Download 0.44.67](distributions/0.44.67/)

## Zero OS 0.44.66

Write a time-signature change such as `@meter 3/4` between measures, then use `score-part` to read the change in each player's part. For repeat playback, run `zero-repeat order verification/repeat1080/sample.zrpt`. The sample plays bars 1, 2, 2, 3. Render it with `zero-repeat wav` or listen in Zero OS with `rhythm track` and `mic play`.

[Worked examples](verification/zero-0.44.66.ztext) · [Download 0.44.66](distributions/0.44.66/)

## Zero OS 0.44.65

Find a G-major chord in standard tuning and open G with `chord-shapes G major 3 standard open-g`. To see the open-G result as tablature, run `guitar-tab 3 0 x,0,0,0,x,x`. The tab editor can save a piece and checks each string against the capo and its physical fret limit.

[Worked example](verification/zero-0.44.65.ztext) · [Download 0.44.65](distributions/0.44.65/)

## Zero OS 0.44.64

Extract one instrument from a score with `score-part`, then use `concert-part Bb-clarinet written.page concert.page` to read it at sounding pitch. In the example, a written D5 pickup becomes C5. Zero OS can send either part to LPT1 with `print FILE` or `read FILE print`.

[Worked examples](verification/zero-0.44.64.ztext) · [Download 0.44.64](distributions/0.44.64/)

## Zero OS 0.44.63

Arrange a chord for four voices and print an individual part. From the Linux SDK root, `./apps/choir-split Eb G Bb Db seventh.score` assigns Bb4, Db4, G3 and Eb3 to soprano, alto, tenor and bass. Run `./apps/score-part seventh.score Alto alto.page` to extract the alto part. Scores can also begin with a written pickup while keeping bar one full.

[Worked examples](verification/zero-0.44.63.ztext) · [Download 0.44.63](distributions/0.44.63/)

## Zero OS 0.44.62

Set a slower tempo for the final repetitions of a four-bar exercise. At the Zero OS terminal, `seq 240 ................ 200 160` plays two bars at 240 BPM, then one at 200 and one at 160. The Linux and Windows SDKs can check a recording of the exercise sample by sample.

[Run the exercise](verification/slow1089/reproduce.ztext) · [Download 0.44.62](distributions/0.44.62/)

## Zero OS 0.44.61

Move the lowest note of a chord above the others and see how its inversion changes. From the Linux SDK root try `./apps/chord-turn B3 D4 F4 G4`. The result is `D4 F4 G4 B4`, a G seventh chord in second inversion. The Windows SDK and the Zero OS terminal support the same exercise.

[Example and checks](verification/zero-0.44.61.ztext) · [Download 0.44.61](distributions/0.44.61/)

## Zero OS 0.44.60

Practise naming an interval by ear. Open the supplied two-tone exercise with `./apps/intervals hear verification/interval1086/pair.zrpt` from the Linux SDK, play the matching WAV, then enter a direction and interval with `intervals answer`. Zero OS can play the exercise through its audio device. Both native SDKs include the teacher's WAVE renderer.

[Exercise and checks](verification/zero-0.44.60.ztext) · [Download 0.44.60](distributions/0.44.60/)

## Zero OS 0.44.59

Add fingering above individual notes in a written or concert-pitch part. From a fresh Linux SDK directory, run `./apps/score-fingers verification/finger1088/written.ztext P:1=2,1:3=4,2:1=1 marked.page`. Open the resulting page with `./zero-text read marked.page`, or print the guest edition over LPT1.

[Example and checks](verification/zero-0.44.59.ztext) · [Download 0.44.59](distributions/0.44.59/)

## Zero OS 0.44.58

Print a museum label with the object's title, inventory number and year. In a fresh native SDK directory, run `apps/museum-label "Pocket sundial" "AC.1894/012" 1894 exhibit.page`. Preview the label with `zero-text read exhibit.page`. In Zero OS, `print exhibit.page` sends the page to LPT1.

[Example and checks](verification/zero-0.44.58.ztext) · [Download 0.44.58](distributions/0.44.58/)

## Zero OS 0.44.57

Run `apps/round-draw names Ada Bo Cy Dee Eve` to draw a tournament for five entrants. The last unpaired entrant advances each round. The same draw can be opened from a roster file in the native SDKs or on a Zero OS data volume.

Use `zero-rhythm replay` to compare a saved take with its chart and see hits, misses and extra taps. The timing fixtures include the exact scoring boundaries for early and late taps.

[Examples and checks](verification/zero-0.44.57.ztext) · [Download 0.44.57](distributions/0.44.57/)

## Zero OS 0.44.56

Practice a polyrhythm with separate cues for each hand. Run `zero-rhythm poly 3 2 120 2` in a native SDK, or `rhythm poly 3 2 120 2` at the guest terminal. Each 1.5-second cycle contains three left-hand beats and two right-hand beats. Both hands start together.

Use `apps/rehearsal-sheet` to print a running order with timed handoffs and pauses. Use `apps/tempo-log` to record takes and see the latest tempo and the best clean tempo for a piece.

[Examples and checks](verification/zero-0.44.56.ztext) · [Download 0.44.56](distributions/0.44.56/)

## Zero OS 0.44.55

Compare how much of a voxel part touches a flat table in six placements. From the SDK root, run `apps/seat-area 10 --model verification/seat1068/part.vox`. The sample rests on four 10 mm square faces with its low Y side down, giving 400 mm² of contact. Turn it over and only one face touches, giving 100 mm².

[Sample report](verification/seat1068/sample.out) · [Reproduce the measurement](verification/zero-0.44.55.ztext) · [Download 0.44.55](distributions/0.44.55/)

## Zero OS 0.44.54

Make a full-size paper pattern from a rectangular box. Run `apps/box-size save measured.dims verification/net1064/box.obj`, then `apps/box-net save cut.svg --dims measured.dims a4` from a writable SDK root. Print the SVG at 100%, cut the solid outline and fold the five dashed lines.

[Sample pattern](verification/net1064/sample.svg) · [Reproduce the example](verification/zero-0.44.54.ztext) · [Download 0.44.54](distributions/0.44.54/)

## Zero OS 0.44.53

Remove zero-area triangles from an OBJ mesh. From the SDK root, run `apps/mesh-clean verification/clean1063/mixed.obj` to see the original face number of each removed triangle and preview the cleaned geometry. Use `save` to write the result to a fresh file.

[Try the mixed mesh](verification/zero-0.44.53.ztext) · [Download 0.44.53](distributions/0.44.53/)

## Zero OS 0.44.52

Find the open edges of an OBJ mesh. From the SDK root, run `apps/mesh-edges xy verification/edges1061/opened.obj`. The `#` marks trace the boundary left by a missing triangle. Under the view, the program lists the three edges by vertex number.

[Inspect the two example meshes](verification/zero-0.44.52.ztext) · [Download 0.44.52](distributions/0.44.52/)

## Zero OS 0.44.51

Inspect the inside of a voxel part one plane at a time. `apps/cutplane diff z 1 2 3 2 ".#./#.#" "#.#/#.#"` moves from the first layer to the second. A plus sign marks material that appears and a minus sign marks material that disappears. The command also reads models saved by `mirror-half`.

[Inspect the example part](verification/zero-0.44.51.ztext) · [Download 0.44.51](distributions/0.44.51/)

## Zero OS 0.44.50

Build both sides of a symmetric voxel part from one half. Try `apps/mirror-half high x odd 2 2 "#./.#"` to complete a three-column model around its middle column. Save the result to a fresh file and open it with `apps/orthoview` to see the front, top and right views.

[Mirror and view the example](verification/zero-0.44.50.ztext) · [Download 0.44.50](distributions/0.44.50/)

## Zero OS 0.44.49

Run `apps/extrude 5 0 0 3 0 3 2 1 1 0 2` to turn a concave five-vertex contour into a closed prism five units high. The command prints a Wavefront OBJ mesh. Add `tri` before the height for a mesh made entirely of triangles, or use `save` and a fresh filename to export it.

[Build and save the example](verification/zero-0.44.49.ztext) · [Download 0.44.49](distributions/0.44.49/)

## Zero OS 0.44.48

Use `apps/orthoview` to print the front, top and right views of a part made from occupied grid cells. The default output uses a filled silhouette for each view. Add `depth` to see how far into the grid each line of sight first meets material. A value of 1 means the surface touches the side facing the viewer.

[Compare both views of one part](verification/zero-0.44.48.ztext) · [Download 0.44.48](distributions/0.44.48/)

## Zero OS 0.44.47

Use `apps/tool-hours` to keep a maintenance log for a tool. Enter each period of actual use. For a drill with a two-hour service interval, 2 hours 15 minutes of use makes service 15 minutes overdue. Recording maintenance starts the next service interval at the same lifetime meter reading. Earlier logs remain available by filename.

[Run the tool log example](verification/zero-0.44.47.ztext) · [Download 0.44.47](distributions/0.44.47/)

## Zero OS 0.44.46

Use `apps/enclosure` to choose a case for a populated circuit board. An 80 × 50 × 18 mm board with a plug that needs 12 mm of space on the right requires an interior of at least 92 × 50 × 18 mm in that orientation. The program lists the cases that fit and recommends the one with the smallest usable interior volume. Enable `turn` to also try a horizontal quarter-turn.

[Run the enclosure example](verification/zero-0.44.46.ztext) · [Download 0.44.46](distributions/0.44.46/)

## Zero OS 0.44.45

Count components for three copies with `apps/parts 3 M3-8 4 "Socket 2x3" 1 M3-8 2`. The two rows for M3-8 combine to 18 pieces. The three sockets bring the total to 21.

Compare two cutting plans for the same sheet with `apps/cut-plan 100 80 2 V1:30 H1:20 P1 vs H1:20 V1:30 P1`. Both yield a 30 × 20 mm part. The first plan leaves 20 mm² more material, while the second leaves the largest single offcut.

[Run both examples](verification/zero-0.44.45.ztext) · [Download 0.44.45](distributions/0.44.45/)

## Zero OS 0.44.44

Run `apps/assembly top:base,rail rail:base base feet` to list the parts in assembly order. Each prerequisite comes before the part that uses it. When several parts are ready, the program chooses the earliest one in the input. A cycle or missing part produces a diagnostic before the list is printed.

[Try the example](verification/zero-0.44.44.ztext) · [Download 0.44.44](distributions/0.44.44/)

## Zero OS 0.44.43

Make matching labels for both ends of a cable with `apps/cable-label "J12 to P4" rig.page`. In Zero OS, `print rig.page` sends both rows to the parallel printer. For a 1200 mm shelf board, `apps/shelf split 1200 3.2 3` allows for two 3.2 mm cuts and gives piece lengths of 397.9, 397.9 and 397.8 mm.

[Try both commands](verification/zero-0.44.43.ztext) · [Download 0.44.43](distributions/0.44.43/)

## Zero OS 0.44.42

Compare an oscillator's measured period with its nominal period. Run `apps/period 19.998 us 1 us 20` from the Linux SDK. Over 20 complete cycles the average is 999,900 ps, which is 100 ps shorter than the nominal period of 1 µs. Zero OS runs the same source using the measurements in `period.in`.

[Reproduce the comparison](verification/zero-0.44.42.ztext) · [Download 0.44.42](distributions/0.44.42/)

## Zero OS 0.44.41

Draw a digital timing diagram for one node from a sequence of equally spaced samples. From the Linux SDK root, run `apps/timing 001101` to see the rising edges at samples 3 and 6 and the falling edge at sample 5. The guest runs the same Ezero source and reads the levels from `timing.in` on the current volume.

[Draw the six-sample trace](verification/zero-0.44.41.ztext) · [Download 0.44.41](distributions/0.44.41/)

## Zero OS 0.44.40

Read a resistor's color bands in either direction or generate them from its nominal resistance. The native SDK command `apps/bands read yellow violet red gold` gives 4700 ohms with 5% tolerance. Use `apps/bands reverse gold red violet yellow` when reading the same part from the opposite end. Zero OS runs the same Ezero source with its input in `bands.in`.

[Try the color code](verification/zero-0.44.40.ztext) · [Download 0.44.40](distributions/0.44.40/)

## Zero OS 0.44.39

Choose standard resistors for an unloaded voltage divider. From the Linux SDK root, run `apps/units divider 1 3 E24` for one third of the input voltage. The calculator selects 3600 ohms from the input to the output and 1800 ohms from the output to ground. On Windows use `apps/units.exe`. The same Ezero source reads a `units.in` file in Zero OS.

[Try both resistor series](verification/zero-0.44.39.ztext) · [Download 0.44.39](distributions/0.44.39/)

## Zero OS 0.44.38

Read a mono, 48 kHz, 16-bit AIFF recording in Zero Media, Wave Edit or Rhythm. Run `zero-media audio-info track.aiff` in the native SDK to see its frame count. In the guest, place the recording in the root of an ext4 disk and use `rhythm track A:|track.aiff` with that disk's letter.

[Try the seven-sample recording](verification/zero-0.44.38.ztext) · [Download 0.44.38](distributions/0.44.38/)

## Zero OS 0.44.37

Extract a single frame from a Windows icon with either native SDK. Run `zero-picture extract-ico icons.ico selected.ico 32` to request a 32 × 32 frame. Choose a new output path. The selected frame keeps its original dimensions, colors and transparency. On Windows use `zero-picture.exe`.

[Try a four-frame icon](verification/zero-0.44.37.ztext) · [Download 0.44.37](distributions/0.44.37/)

## Zero OS 0.44.36

Inspect a Windows executable or a UEFI loader from either native SDK. Run `zero-image-map --pe BOOTIA32.EFI` in the release directory with the SDK on your path. On Windows use `zero-image-map.exe`. The IA32 loader reports x86 and the X64 loader reports x86-64. Each section appears in file-table order with its name and its size on disk.

[Commands and expected output](verification/zero-0.44.36.ztext) · [Download 0.44.36](distributions/0.44.36/)

## Zero OS 0.44.35

Convert a Windows bitmap to a Zero picture in either native SDK. Run `zero-picture import-bmp drawing.bmp drawing.zpix` with a new output filename, then `zero-picture verify drawing.zpix`. On Windows use `zero-picture.exe`. The importer reads uncompressed 24-bit BGR and 32-bit BGRX rows in either order and preserves their colors when the BMP includes row padding.

[Try the six-pixel example](verification/picture-bmp-980.ztext) · [Download 0.44.35](distributions/0.44.35/)

## Zero OS 0.44.34

Import a 48 kHz, 16-bit mono PCM WAV recording with extra RIFF chunks. In Zero OS, place the file in the root of a mounted ext4 volume, then enter `rhythm track A:|extra.wav`. Try `mic sample 193` on the sample in `verification/wav984/extra.wav`. On Linux or Windows, `zero-wave-edit` can open the same file and save a selected range.

The native SDKs also provide Ezero function renaming across modules, exact captured-output comparisons, UTF-16 import, external UTF-8 line-ending conversion and primary ISO 9660 root listings. Run `zero-image-map --root zero-os.iso` to list the five files in the boot image.

[WAV example](verification/wav984/extra.wav) · [Commands and checks](verification/zero-0.44.34.ztext) · [Download 0.44.34](distributions/0.44.34/)

## Zero OS 0.44.33

Play a four-bar drum pattern in the Zero OS terminal. Enter `seq 120 x...x...x...x...` to put a drum hit on every quarter note. Move a hit one character to the right to delay it by one sixteenth. The metronome keeps the beat. Use `seq stop` to stop playback.

[Sequencer guide](audio/SEQUENCER.ztext) · [Reproduce the recording check](verification/seq77/reproduce.ztext) · [Download 0.44.33](https://github.com/newmokee-gif/Zero/releases/tag/v0.44.33)

## Zero OS 0.44.32

Draw a 5 by 7 bitmap letter and see the spacing change in a word. Run `fontstudio` in a graphical Zero OS terminal or `zero-font-studio` in a native SDK, press Tab and Delete, type AAB and press Tab again. With A selected, press Page Up twice. The B moves from column 13 to column 17 as both copies of A get wider.

[Font Studio guide](learn/font/GUIDE.ztext) · [Reproduce the check](verification/font76/reproduce.ztext) · [Download 0.44.32](https://github.com/newmokee-gif/Zero/releases/tag/v0.44.32)

## Zero OS 0.44.31

Calibrate the left and right speakers in the Zero OS terminal. Run `channels test` to hear 375 Hz on the left, a pause and 750 Hz on the right. If the tones come from the opposite speakers, run `channels swap` and repeat the test. Use `channels save A:|speakers.ztext` on a writable ext4 volume and `channels load A:|speakers.ztext` to restore the profile after a cold boot. The guest supports the Intel 82801AA AC97 output.

[Channel guide](audio/CHANNELS.ztext) · [Reproduce the audio check](verification/channels131/reproduce.ztext) · [Download 0.44.31](https://github.com/newmokee-gif/Zero/releases/tag/v0.44.31)

## Zero OS 0.44.30

Create an Ezero console program or a window from a working example. In a native SDK, run `ezero --new hello.ezero` and choose a template. On a writable ext4 volume in Zero OS, enter `newapp A:|hello`, then type `1` for a console or `2` for a window and press Enter. The console program prints a greeting. The window lets you edit a message and submit it with **Say hello**.

[Wizard guide](ezero/NEW-APP.ztext) · [Console example](verification/newapp110/console.ezero) · [Window example](verification/newapp110/window.ezero) · [Download 0.44.30](https://github.com/newmokee-gif/Zero/releases/tag/v0.44.30)

## Zero OS 0.44.29

Ezero programs can handle a missing file and a refusal to read it separately. The compiler points to the omitted branch and its source line. Try `./apps/open-result FILE` from the Linux SDK or `apps\open-result.exe FILE` from the Windows SDK. In Zero OS, run the installed `open-result.ezero` example with a text file named `A:|present`.

[Language guide](ezero/OPEN-RESULT.ztext) · [Example source](ezero/examples/catalogue/open-result.ezero) · [Download 0.44.29](https://github.com/newmokee-gif/Zero/releases/tag/v0.44.29)

## Zero OS 0.44.28

**Play Duo Crossing with two players on one keyboard.** Enter `duo` in Zero OS. Try both players' keys together on the setup screen. Amber uses WASD. Blue uses the arrows, or IJKL after pressing `2`. Press Enter to play and move both pieces to their matching outlines.

The native kits include the same game as `zero-duo` on Linux x64 and `zero-duo.exe` on Windows x64. [Guest controls](learn/DUO-GUEST.ztext) · [Desktop controls](learn/DUO.ztext) · [Download 0.44.28](https://github.com/newmokee-gif/Zero/releases/tag/v0.44.28)

## Zero OS 0.44.27

**Reorder a six-scene storyboard and play the new cut.** Enter `storyboard` in a graphical Zero OS terminal. Select scene 2 with `G` then `2`, press `=` to extend it by 250 ms, then `S` and `5` to swap it with scene 5. Press `P` to preview. The timing moves with the drawing.

Press Esc, then enter `storyboard save B:|cut.zpack` on a writable ext4 volume. After a reboot, enter `storyboard open B:|cut.zpack`. The desktop editor opens the same file on Linux x64 and Windows x64. [Guest guide](learn/STORYBOARD-GUEST.ztext) · [Desktop guide](animation/STORYBOARD.ztext)

[Download 0.44.27](https://github.com/newmokee-gif/Zero/releases/tag/v0.44.27) · [Example storyboard](verification/storyboard83-example.zpack) · [Guest checks](verification/zero-0.44.27.ztext) · [Desktop checks](verification/zero-0.44.27-hosts.ztext)

## Zero OS 0.44.26

**Add subtitles to a recording and seek between lines.** For a seven-frame `range.zmedia` on a writable ext4 root, enter `captions make B:|range 1-2 Tide in|5-7 Tide out` in Zero OS. Open `media-player B:|range 4`. Frame 4 has no subtitle. Press E to jump to frame 7 and see “Tide out”, or H to return to “Tide in”.

On Linux x64 and Windows x64, run `zero-captions range.zmedia range.zcues 1 2 "Tide in" 5 7 "Tide out"`, then `zero-media-player range.zmedia range.zcues`. The same movie and subtitle file can move between the guest and desktop players. [Guest commands](media/CAPTIONS-GUEST.ztext) · [Desktop player](media/MEDIA-PLAYER.ztext) · [Caption format and authoring](media/CAPTIONS.ztext)

[Download 0.44.26](https://github.com/newmokee-gif/Zero/releases/tag/v0.44.26) · [Guest verification](verification/zero-0.44.26.ztext) · [Desktop verification](verification/zero-0.44.26-hosts.ztext) · [Interoperability check](verification/captions82-interop.ztext) · [Example movie](verification/captions82-example.zmedia) · [Matching subtitles](verification/captions82-example.zcues)

## Zero OS 0.44.25

**Record one window while another covers it.** In a graphical Zero OS terminal, use `windows` to find the terminal ID. Enter `window record 1 B:|take.zmedia` with that ID and a fresh ext4 root filename. Check `window status` after capture. The result contains three frames at two frames per second. [Guest commands and limits](media/WINDOW-GUEST.ztext)

On Linux, select an X11 window with a Composite backing pixmap. On Windows, launch `zero-wave-studio.exe --share-window` to make its client image available for recording. The writer saves indexed Zmedia files on both desktops. [Desktop commands](media/WINDOW-RECORD.ztext) · [Window picker](media/PICK-WINDOW.ztext) · [Windows recording](media/WINDOW-WIN.ztext)

[Download 0.44.25](https://github.com/newmokee-gif/Zero/releases/tag/v0.44.25) · [Guest verification](verification/zero-0.44.25.ztext) · [Desktop verification](verification/zero-0.44.25-hosts.ztext) · [Sample recording](verification/window81-example.zmedia)

## Zero OS 0.44.24

**Draw a wave and play an octave.** Enter `synth` in a graphical Zero OS terminal with AC97 audio. Use the arrow keys to edit a 64-point period. Z plays it at 187.5 Hz and X at 375 Hz. Press Esc to return to the terminal. [Guest controls](audio/SYNTH-GUEST.ztext)

On Linux or Windows, open `zero-wave-studio my-period.zwave`, drag to draw, play Z and X, and press S to save to a new file. The command-line tool `zero-synth` can verify the saved period and render either note as PCM. [Desktop controls](audio/WAVE-STUDIO.ztext) · [Period format](audio/SYNTH.ztext)

[Download 0.44.24](https://github.com/newmokee-gif/Zero/releases/tag/v0.44.24) · [Guest audio checks](verification/zero-0.44.24.ztext) · [Desktop audio checks](verification/zero-0.44.24-hosts.ztext)

## Zero OS 0.44.23

**Save a section of a waveform.** Record a take with `mic start` and `mic stop`, or open an existing recording with `rhythm track B:|short.zvoice`. Type `wave` to see it. Move the cursor with the arrow keys, press `A` and `B` to set the first and last frame, and confirm with Enter. `wave save B:|clip.zmedia` writes the selection to a new file. [Guest controls](audio/WAVE-EDIT.ztext)

On Linux or Windows, run `zero-wave-edit INPUT OUTPUT` to drag across the waveform and save the selected frames. For a scripted selection, use `zero-media audio-cut INPUT FIRST LAST OUTPUT`. Both endpoints are included. [Desktop controls and example](media/WAVE-EDIT.ztext)

[Download 0.44.23](https://github.com/newmokee-gif/Zero/releases/tag/v0.44.23) · [Guest checks](verification/zero-0.44.23.ztext) · [Desktop checks](verification/zero-0.44.23-hosts.ztext)

## Zero OS 0.44.22

Edit a room built from shared tiles

Type `brush tiles` in a Zero OS terminal. Move to a cell, press `E` to edit its tile, select an ink and paint with Space. Press `M` to see every copy of that tile update in the room. Linux and Windows kits include `zero-tile-room` to export a room as a Zero picture. [Tile editor controls](learn/brush/GUIDE.ztext)

Record a marked take and play a rhythm game

With an AC97 input device, enter `mic start`, `mic mark verse` and `mic stop`. Use `mic play mark 1` to hear the take from the first mark. To turn your own recording into a rhythm game, enter `rhythm mark`, tap Space to place the notes, then use `rhythm play` to play along. `rhythm replay` scores the saved presses again. The guest and Linux/Windows tools can exchange the recording, chart and take. [Recorder](audio/MICROPHONE.ztext) · [Guest rhythm game](rhythm/guest/GUIDE.ztext) · [Desktop rhythm game](rhythm/GUIDE.ztext)

[Download 0.44.22](https://github.com/newmokee-gif/Zero/releases/tag/v0.44.22) · [Guest checks](verification/zero-0.44.22.ztext) · [Desktop checks](verification/zero-0.44.22-hosts.ztext)

## Zero OS 0.44.21

**Find the active harbor signal.** Type `pathgame` in a Zero OS terminal, or run `zero-pathgame` on Linux or Windows. Read the brief, search for `signal.ztext` and follow the harbor chart. The archive and the beacon contain different signals. After reading the beacon, enter `answer` followed by its exact contents to solve the lesson.

The game uses a read-only teaching drive, `Q:|`. Each guest terminal has its own game. Type `restart` to replay or `quit` to return to the directory where you started. The native program also accepts a compatible lesson archive. [Path Game guide](learn/pathgame/GUIDE.ztext)

[Download 0.44.21](https://github.com/newmokee-gif/Zero/releases/tag/v0.44.21) · [Guest checks](verification/zero-0.44.21.ztext) · [Desktop checks](verification/zero-0.44.21-hosts.ztext)

## Zero OS 0.44.20

**Build a maze and find its shortest route.** Type `maze` in a Zero OS terminal or run `zero-maze` on Linux or Windows. Enter these commands one per line.

```text
new 12 5
start 1 3
exit 12 3
wall 10 1 10 5
erase 10 5
```

The wall cuts off the exit. Erasing its bottom cell opens a 15-step route, marked with stars. Move either endpoint to try another route. Each side of a maze can have 1 to 16 cells. Coordinates start at 1. Each editor session keeps its own board in memory. On a small screen, enter `show 1 1 8 8` to see the top-left eight rows and columns. The step count still covers the whole maze. [Maze commands](learn/maze/GUIDE.ztext)

[Download 0.44.20](https://github.com/newmokee-gif/Zero/releases/tag/v0.44.20) · [Guest checks](verification/zero-0.44.20.ztext) · [Desktop checks](verification/zero-0.44.20-hosts.ztext)

## Zero OS 0.44.19

**Draw and play a three-frame pixel animation.** Type `brush animation` in the Zero OS terminal. Draw on the canvas with the mouse or the arrow keys and Space. Use the bracket keys to change frames and the plus and minus keys to set each duration. Press O to see the previous drawing at half intensity, then P to play or pause the loop. Your frames stay in memory until the next boot. [Brush Studio controls](learn/brush/GUIDE.ztext)

On Linux and Windows, the supplied `animation/sail.zpack` contains a timed three-frame example. Use `zero-timeline index animation/sail.zpack 220` to select frame 3 at 220 ms, or `zero-timeline frame` to export it. Use `zero-picture onion` to overlay two frames. [Native tools and sample](animation/GUIDE.ztext)

[Download 0.44.19](https://github.com/newmokee-gif/Zero/releases/tag/v0.44.19) · [Guest checks](verification/zero-0.44.19.ztext) · [Desktop checks](verification/zero-0.44.19-hosts.ztext)

## Zero OS 0.44.18

**Open a day's address, timetable and route map offline.** Copy the supplied `harbor.zpack` to the root of a supported ext4 disk B. In the guest terminal enter `trip B:|harbor.zpack` to list dates. Open `trip B:|harbor.zpack 2028-03-01` to see 7 Park Lane, the museum at 10:30 and the tram at 15:00. Tab switches to the route map. Escape closes the card. [Guest guide](trip/guest/GUIDE.ztext)

On Linux or Windows, run `zero-trip open trip/harbor.zpack 2028-03-01` from the installed kit. Use `zero-trip day` with the same file and date for a text timetable. The guest and both desktop programs read the same trip file. [Desktop guide and sample creation](trip/GUIDE.ztext)

[Download 0.44.18](https://github.com/newmokee-gif/Zero/releases/tag/v0.44.18) · [Guest checks](verification/zero-0.44.18.ztext) · [Desktop checks](verification/zero-0.44.18-hosts.ztext)

## Zero OS 0.44.17

**Reopen a chapter at the sentence you were reading.** In the guest, open the sample with `chapter small B:|chapter.ztext`. Press Space or Enter to read on and Q or Escape to save. Reopen with `chapter large B:|chapter.ztext` to continue at the saved sentence in larger type. Keep the writable ZeroFS disk A across restarts. [Guest reader guide](reader/guest/GUIDE.ztext)

On Linux and Windows, copy `reader/host/samples/chapter.ztext` to a writable directory. Run `zero-web --reader chapter.ztext normal`, scroll and close the window. Run it again with `large` to see the saved sentence highlighted. The position is stored next to the document. [Desktop reader guide](reader/host/GUIDE.ztext)

[Download 0.44.17](https://github.com/newmokee-gif/Zero/releases/tag/v0.44.17) · [Guest checks](verification/zero-0.44.17.ztext) · [Desktop checks](verification/zero-0.44.17-hosts.ztext)

## Zero OS 0.44.16

**Find an item and see its photograph and drawer.** On Zero OS, type `items B:|ru.zitems` with the example program disk attached. Enter `кабель` in the search field and press Enter. The card shows the cable and its label `Ящик Б-12`. To save your own photographed items on a writable ext4 volume, use `items new` and `items add`. Both commands create a new file and check what was written. [Guest examples](items/guest/GUIDE.ztext)

On Linux and Windows, `zero-items show` opens full-size source catalogues. `zero-items-compact` prepares a compact guest edition, and `zero-item-view` displays an exported card. Zero Notes also handles repeated picture drops from one file manager window. [Desktop examples](items/GUIDE.ztext) · [Compact books](items/COMPACT.ztext)

[Download 0.44.16](https://github.com/newmokee-gif/Zero/releases/tag/v0.44.16) · [Verification](verification/zero-0.44.16.ztext)

## Zero OS 0.44.15

**Choose a contact and a delivery address.** In the guest terminal, type `help contacts` to create a contact card. Use `contacts find north` to list matching people and their two addresses. With a local mailbox link active, `contacts pick 1 2 Meet at noon` saves a pending note addressed to the first person's second address. Open it with `mail out`. [Guest guide](contacts/GUEST.ztext)

On Linux and Windows, `zero-contacts` creates contact books and searches Unicode names. Choose a person and address from the saved result, then pass the recipient file to `zero-outbox enqueue-from`. [Desktop examples](contacts/GUIDE.ztext)

Ezero now provides `scalars(text)` to read Unicode code points and `73 => exit()` to end a program with a status code. Existing variables and functions named `exit` retain their meaning. [Unicode scalars](ezero/SCALARS.ztext) · [Exit status](ezero/EXIT.ztext)

[Download 0.44.15](https://github.com/newmokee-gif/Zero/releases/tag/v0.44.15) · [Verification](verification/zero-0.44.15.ztext)

## Zero OS 0.44.14

**Move a task and keep its note.** Enter `taskboard new B:|work.ztboard` in the graphical guest terminal on a writable ext4 volume. Drag **Bind the booklet** from **Today** below **Choose the paper** in **Done**. Press Escape, then open `taskboard B:|work.ztboard` to see the saved order. [Guest guide](taskboard/guest/GUIDE.ztext)

On Linux and Windows, run `zero-taskboard --new work.ztboard` followed by `zero-taskboard work.ztboard`. Use `zero-taskboard --show work.ztboard` to print both columns with their notes. To transfer a board, copy its base file and its numbered revisions together. [Native guide](taskboard/GUIDE.ztext)

[Download 0.44.14](https://github.com/newmokee-gif/Zero/releases/tag/v0.44.14) · [Verification](verification/zero-0.44.14.ztext)

## Zero OS 0.44.13

**Run three labelled timers.** On a supported PC with a 64-bit HPET, open a guest terminal and enter `timers start tea 3`, `timers start notes 5` and `timers start bread 8`, then `timers pause notes`. The other timers keep counting. Use `timers status` to see which have elapsed, and `timers resume notes` to continue from its remaining time. [Guest guide](apps/timers/GUEST.ztext)

The Linux and Windows kits include `zero-timers`. Start the program and type `start tea 3`. It announces expiry while its input line is idle. [Native guide](tools/timers.ztext)

[Download 0.44.13](https://github.com/newmokee-gif/Zero/releases/tag/v0.44.13) · [Verification](verification/zero-0.44.13.ztext)

## Zero OS 0.44.12

**Watch a folder change in a second terminal.** In the first terminal enter `watch changes B:|`. Press F4 to reach the second terminal, enter `GO B:|`, then create a new file and rename it on an ext4 test disk. The first tile shows both operations in order while you work. Switch back with F3 and enter `watch changes next` for the full names. You can subscribe to a nested ext4 directory by giving its path. [Guest guide](watch/GUEST.ztext)

On Linux or Windows, run `zero-watch changes DIRECTORY 2`. Create a file and rename it in that directory from another process. The program prints the two event rows, then exits. [Native guide](tools/watch.ztext)

[Download 0.44.12](https://github.com/newmokee-gif/Zero/releases/tag/v0.44.12) · [Verification](verification/zero-0.44.12.ztext)

## Zero OS 0.44.11

**Find a line across documents and open it in Zero Studio.** With the guest programs installed on disk B, enter `GO B:|` and `search text tidepool depth 1`. The two sample logs contain the word on different lines. Each result shows its full path, line number and an excerpt. Type `search open NUMBER` with the number next to `ridge-log.ztext` to put the cursor on line 12. On a writable volume, F6 saves supported files at its root in the original Zero Text edition. [Guest commands and storage limits](search/GUEST.ztext)

On Linux and Windows, run `zero-studio search tidepool shore-log.ztext ridge-log.ztext` in the folder containing the samples. To scan all eligible documents in one folder, use `zero-studio search-folder tidepool DIRECTORY`. Select a result with the arrow keys and press Enter. Both Zero Text editions and ordinary source files are supported. [Desktop guide](editor/host/SEARCH.ztext)

[Download the ISO, programs and source](https://github.com/newmokee-gif/Zero/releases/tag/v0.44.11) · [Verification](verification/zero-0.44.11.ztext)

## Zero OS 0.44.10

**Undo a rename and a move.** In the guest, open a folder on a writable ext4 disk with `GO B:|projects|One`. Type `rename report draft`, then `move draft B:|projects|Two`. The first `undo` returns the document to the first folder. The second restores its original name. You can issue either undo from another terminal. The guest remembers two actions until restart for regular files of up to 400 bytes. [Guest commands](fs/JOURNAL.ztext)

The Linux and Windows kits include `zero-history`. Each command can run in a fresh process. Use `zero-history --help` for the supported commands and paths. [Host guide](tools/history.ztext)

[Download the ISO, native kits and source](https://github.com/newmokee-gif/Zero/releases/tag/v0.44.10) · [Verification](verification/zero-0.44.10.ztext)

## Zero OS 0.44.9

**Restore a deleted file to its original folder.** In the guest terminal, type `del B:|projects|One|report`. Enter `trash B:|projects|One` to see the saved path, then `restore B:|projects|One|report` to bring it back. If the name is occupied, both files are preserved. Nested folders are supported on the guest ext4 profile. ZeroFS, NTFS and Btrfs accept root-level files within their writable profiles. [Guest commands and limits](fs/TRASH.ztext)

The Linux and Windows kits include `zero-trash`. Run `zero-trash --help` for commands that use a directory on a local volume as their root. [Host guide](tools/trash.ztext)

[Download the ISO, native kits and source](https://github.com/newmokee-gif/Zero/releases/tag/v0.44.9) · [Verification](verification/zero-0.44.9.ztext)

## Zero OS 0.44.8

**Copy a folder between two disks.** In the guest terminal enter `panels A:|in B:|out`. Select a directory and press `F5`. Both panels keep their paths, the destination selects the verified copy, and an existing destination is preserved. The writable guest profile supports a tree of 24 entries, files up to 4 KiB and up to 16 KiB of file data per copy. [Guest controls and supported disks](files/PANELS.ztext)

The Linux and Windows kits include `zero-panels`. Start it with the two host directories to display, use Tab to switch between panes and F5 to copy. [Linux guide](tools/panels.ztext) · [Windows guide](tools/panels-windows.ztext)

[Download the ISO, native kits and source](https://github.com/newmokee-gif/Zero/releases/tag/v0.44.8) · [Guest and host checks](verification/zero-0.44.8.ztext)

## Zero OS 0.44.7

**Attach several files to a note.** In the guest, type `shelf B:|note-coast.ztext` and add files from up to three folders. Press Enter on an empty path field to attach the group. On Linux or Windows, press S in Zero Notes, drag files from the file manager and press Enter. Reopen the note to see the saved paths and snapshot contents. [Guest controls](notes/guest/FILE-SHELF.ztext) · [Desktop controls](notes/canvas/FILE-SHELF.ztext)

**Jump to a saved directory.** Type `GO mark lab A:|projects|zero`, then `GO lab`. Each terminal keeps its own directory. The bookmark survives a cold restart. [Commands and storage limits](fs/GO.ztext) · [Verification](verification/go-bookmark.ztext)

[Download the ISO, native programs and corresponding source](https://github.com/newmokee-gif/Zero/releases/tag/v0.44.7) · [Release checks](verification/zero-0.44.7.ztext)

## Zero OS 0.44.6

On Linux/X11 you can open a note first and start Thunar afterwards. Drag a Zpix onto the note, move the original file, then reopen the note to see the saved copy at the drop position. The fix also covers a second drop in the same window. [Startup-order checks](verification/note-canvas-x11-startup.ztext) · [Live capture](verification/host-note-x11-startup.zpix)

The Linux and Windows kits include the rebuilt Notes canvas. Two clean builds reproduced all 141 products. The bootable ISO is byte-identical to 0.44.5. [Download the release](https://github.com/newmokee-gif/Zero/releases/tag/v0.44.6) · [Release checks](verification/zero-0.44.6.ztext)

## Zero OS 0.44.5

**Drop a picture into a note.** In the guest, open a note on a writable ext4 volume with `notes B:|note-coast.ztext`. Drag a Zpix from the folder pane and release it on the page. The placement keeps a copy of the picture and its coordinates. On Linux or Windows, open an existing notebook with `zero-notes canvas ID` and drag a local Zpix from the file manager. [Guest guide](notes/guest/GUIDE.ztext) · [Linux and Windows guide](notes/canvas/GUIDE.ztext)

**Choose an earlier clipboard item.** In `files`, choose a filename and type `copy` for its path. Copy selected text in Studio and a picture from the guest viewer. Enter `clip 1` to select the oldest entry and press Ctrl+V in Studio to paste its path. Zero Web on Linux and Windows provides eight entries per running browser. [Guest controls](clipboard/GUEST.ztext) · [Browser controls](verification/clipboard-history.ztext)

**Adjust music and game volume separately.** With an Intel 82801AA AC97 device, enter `player play`, `game play` and `mix panel`. Use Up and Down to choose a program and Left and Right to adjust its volume. Closing Tone Hunt leaves the player's level intact. [Audio controls](audio/GUIDE.ztext)

[Download the ISO, native programs and corresponding source](https://github.com/newmokee-gif/Zero/releases/tag/v0.44.5) · [Release checks](verification/zero-0.44.5.ztext)

## Zero OS 0.44.4

Two Zero OS guests can transfer a file over a trusted local Ethernet segment. Enter `pair open` and `pair status` in both terminals. The sender offers a ZeroFS file, both users confirm the same six-digit hexadecimal code, and the receiver chooses a free filename. Both terminals show the SHA-256 once the receiver saves the file. The guest supports files of up to 400 bytes containing printable ASCII, tab, CR or LF. [Pairing commands](pair/GUEST.ztext)

Type `files` in the guest to rename a file. Choose its displayed number, type `rename`, press Enter and give it a new name. An existing destination is preserved. [File manager controls](fs/ACTION-PALETTE.ztext)

[Download the ISO and corresponding source](https://github.com/newmokee-gif/Zero/releases/tag/v0.44.4) · [Guest and compiler checks](verification/zero-0.44.4.ztext) · [File transfer and rename on two guests](verification/guest-file-workflow.ztext)

## Zero OS 0.44.3

On two Zero OS guests with PCnet and writable ZeroFS disks, type `mail open` to see their Ethernet addresses. A note stays in the sender's outbox if the recipient closes the mailbox before acknowledging it. After the recipient saves the acknowledgement, the sender can see it with `mail out`. [Guest commands and limits](mailbox/GUEST.ztext)

In Zero Web for Linux and Windows, a loopback site can request the microphone. The prompt displays the site's address and port. Press **Y** to allow capture in that tab or **N** to deny it. **F8** stops the stream and revokes access. A reopened tab asks again. [Microphone setup and controls](browser/engine/MICROPHONE.ztext)

[Current ISO, tools and corresponding source](https://github.com/newmokee-gif/Zero/releases/tag/v0.44.3) · [Verification](verification/zero-0.44.3.ztext)

## Zero OS 0.44.2

Drag a terminal title to a screen edge to snap it, then drag the divider to resize both windows. In `brush`, press **L** to draw a pattern in Conway's Game of Life, **N** to advance one generation or **R** to run and pause.

The Linux and Windows picture tool offers a keyboard palette with `zero-picture gallery FOLDER`. Pick blue to find pictures with a majority of visible blue pixels. The matching Zero Web builds isolate script storage by the origin that loaded the page. After a crash, the browser offers to reopen ordinary local pages and HTTP paths. The HTTP retry sends a fresh GET and omits form values and query strings.

[0.44.2 image, tools and corresponding source](https://github.com/newmokee-gif/Zero/releases/tag/v0.44.2) · [Verification](verification/zero-0.44.2.ztext)

## Zero OS 0.44.1

The 0.44.1 ISO boots to **ZERO OS 0.44.1**. Use `read NAME print` to paginate a document on LPT1, or try `ezero 1_250 + 3_750 => show` in the guest. The matching Linux and Windows kits can transpose a Ztable, locate a mismatched bracket in a paragraph and show the stored bytes of a Zpack header field.

The released optical image has SHA-256 `fd39dd79ffc5b83bb4107e6434891030b5b33e43a6e21ac35ce1fcba846fbb1d`. It passed application and boot checks under QEMU with BIOS and UEFI in 32-bit and 64-bit guests.

[Download the image, tools and corresponding source](https://github.com/newmokee-gif/Zero/releases/tag/v0.44.1) · [Verification](verification/zero-0.44.1.ztext) · [Catalogue progress](IDEAS.ztext)

## Zero Files for iPhone

Zero Files opens original Zero documents from the iOS Files picker. Tap a cell grid, table or picture to view it. Open a Zpack or a ZeroFS disk copy to browse its entries, export a file or extract the directory. Six examples are bundled, including an original landscape in Zpix. The native app, ARM64 compiler and packaging tools are written in Zero.

The preview targets iPhones running iOS 15 or later. The release includes a ready-made Xcode project for personal signing on a Mac. Both packaged executables were exercised in ARM64 CPU emulation with a model of the Apple frameworks. Installation on an iPhone and execution in Apple's Simulator still need testing.

[Download Zero Files for iPhone](https://github.com/newmokee-gif/Zero/releases/tag/zero-files-ios-0.1-preview.1) · [User guide](mobile/ios/GUIDE.ztext) · [Verification record](verification/zero-files-ios-0.1.ztext)

## Development snapshot · 29 November 2026

This build adds three editable cursor zones, a Pointer Lab timing ring, typed Windows path conversions in Ezero, checked insertion hints in Zero CLI and Studio, and an outline for missing glyphs in Zero Web. In a graphical guest enter `zones`, or enter `settings pointerlab` and press `6` to try the timing ring. The optical image boots with BIOS or IA32/x64 UEFI. Its startup banner reads 0.44.0.

[Development downloads](https://github.com/newmokee-gif/Zero/releases/tag/development-2026-11-29.1) · [Verification](verification/development-2026-11-29.ztext) · [Cursor zones](mouse/ZONES.ztext) · [Ezero paths](ezero/PATHS.ztext)

## Download

The 0.44 preview includes the system image, native Linux and Windows kits,
guest programs and their corresponding source. [What changed in 0.44](#version-044) · [Download the release](https://github.com/newmokee-gif/Zero/releases/tag/v0.44.0-preview.1)

| Download | Purpose |
| --- | --- |
| `zero-os-0.44.zmedia` | Own system-media container, written with Zero Flash |
| `zero-os-0.44.iso` | BIOS/UEFI optical compatibility image for a virtual machine |
| `zero-native-linux-x64-0.44.zpack` | All native Linux programs, Zero/Ezero compilers and libraries |
| `zero-native-windows-x64-0.44.zpack` | All native Windows programs, Zero/Ezero compilers and libraries |
| `zero-programs-0.44.zpack` | 211 entries including guest programs, sources, sample data and utilities |
| `zero-source-0.44-preview.zpack` | Complete corresponding source, seed and own tests |
| `window-edge.zpix` | The offset cursor at the edge of a window |
| `window-corner.zpix` | The offset arrow touching the upper-left corner of a window |
| `compiler-limits.zpix` | The native compiler distinguishing program, capacity and target errors |
| `text-return.zpix` | The first lost Unicode character after a real text conversion |
| `booklet-outer-sheet.zpix` | The outer sheet of an eight-page booklet reconstructed from a running guest printer stream |
| `build-profiles.zpix` | The native builder compiling current and earlier source profiles |
| `native-kits.zpix` | The compiler and booklet programs running from the extracted native kits |
| `zero-archive` / `zero-archive.exe` | Standalone original unpacker for the `.zpack` downloads |
| `zero-text` / `zero-text.exe` | Standalone original reader for `.ztext` documentation |

On Linux, make the downloaded unpacker executable. Extract into a **new single
directory name in the current directory**, preserving its `lib` subdirectory:

```console
chmod +x zero-archive
./zero-archive read zero-native-linux-x64-0.44.zpack zero-tools
cd zero-tools
./zero-text read README.ztext
./zero examples/hello.zero hello
./hello
./ezero examples/hello.ezero easy-hello
./easy-hello
```

On Windows, use the corresponding `.exe` programs and Windows kit:

```console
zero-archive.exe read zero-native-windows-x64-0.44.zpack zero-tools
cd zero-tools
zero-text.exe read README.ztext
zero.exe examples/hello.zero hello.exe
hello.exe
ezero.exe examples/hello.ezero easy-hello.exe
easy-hello.exe
```

The packaged `zero` is a file-to-file compiler CLI. The `zero` emitted by a raw
project build is a different entry point that reads source from standard input;
the kits include it separately as `zero-native-compiler` (`.exe` on Windows).
Keep the companion libraries together with the packaged compilers.

## Current scope

The system has original x86 BIOS/UEFI32/64 boot paths, a monolithic kernel,
terminal and bounded disk files, bundled Zero/Ezero compilers, a graphical
desktop, an editor and a bounded HTTP text reader. The media tools use the own
`.zmedia`, `.zpack`, `.ztext` and `.zpix` formats and original implementations.

The **Zero Web preview** is a Linux/Windows local-document viewer with
an HTML tree, a CSS subset, a bounded JavaScript interpreter, own pixel renderer
and a native window. Run `zero-web demo.ztext` inside the native kit. It is not
yet installed into the running Zero OS kernel. The guest includes its own HTTP text reader.

Version 0.16 adds `zero-web --about`, a built-in graphical capabilities page,
and headless `--help` / `--capabilities`. The original diagnostic document at
`browser/engine/capabilities-demo.ztext` exercises CSS priority, hidden elements,
line breaks and script text replacement.

The new `zero-inspect FILE` prints a header card for Ztext, Zpix, Zpack, Zmedia
and Zero applications. It detects signatures independently of extensions,
reads at most 4096 bytes, checks header/length consistency and never executes
or extracts input. Payload integrity is explicitly **not checked** by this card;
use the respective format verifier for that. Both additions are native tools,
not new guest OS features.

Version 0.17 adds `zero-picture-diff FIRST.zpix SECOND.zpix THRESHOLD NEW.zpix`.
It validates both images and writes an absolute RGB difference map, treating
a pixel as changed when its largest channel difference exceeds the threshold
(0–255). It reports counts and the location of differences. Output creation
preserves existing files; images must have the same dimensions.

Native Zero Studio now compares an opened file against its original bytes
before saving. Detected external changes or read failures preserve both the
disk file and unsaved buffer. Save As never replaces an existing destination.
The final check and rename are separate operations: this is not a filesystem
lock or a guarantee against every concurrent writer. Windows saves use Unicode
paths; Windows F5 currently requires an ASCII source path. Use the native
compiler CLI for Unicode build paths.

Version 0.18 adds four native tools. Commands and worked examples are in
[tools](tools).

| Command | What it shows |
| --- | --- |
| `zero-build-sizes OLD_BUILD NEW_BUILD` | Size changes grouped by source module |
| `zero-size-bands FOLDER` | Distribution of immediate files by size |
| `zero-column-sort INPUT.ztext FIRST LAST NEW.ztext` | Stable ordering by one-based Unicode columns |
| `zero-text-patterns period LINE` | Shortest repeating unit. The same tool traces search and maps palindromes |

In native Zero Studio, **F6** highlights the token at the caret and opens
the stack of syntax constructs. **F7** pages through a deep stack. The
[Ezero examples](ezero/examples/catalogue) include an island editor that
measures coastline, a clock accuracy trainer and a printable riddle wheel.

Version 0.19 adds numbered lines to the **guest terminal**. Use `read note #`
to see the numbers, then `read note 2-4` to show lines 2 through 4. It works
on ordinary guest text files and validated Ztext files on supported volumes.

The native kits include the following new commands and examples.

| Command | Result |
| --- | --- |
| `zero-duplicates FOLDER` | Group files by byte-for-byte identity |
| `zero-archive read backup.zpack recovered chapters/one` | Restore the selected folder into a new directory |
| `zero-archive check-files backup.zpack recovered chapters/one` | Count missing, different and unreadable archived members |
| `zero-column-sort in.ztext 1 2 5 8 ordered.ztext` | Sort by columns 1–2, then 5–8, preserving ties |
| `zero-text-patterns edits FIRST SECOND` | List a shortest sequence of insertions and deletions. Use `table` for prefix distances or `common` for the longest shared contiguous text |
| `apps/units 1 m + 25 cm` | Print `1.25 m` |
| `apps/fractions 1 6 add 1 3` | Print `1/2` |

In **0.20**, the guest shell compiles Ezero source directly from a disk
file. Use `GO B:|` and then `run units.ezero` for a source on a supported ext4
volume. The calculator reads `units.in` from the active drive. The command
accepts ASCII Ezero source files up to 8192 bytes. The shipped ISO and USB
image for that release display `ZERO OS 0.20.0` at startup. Full calculator inputs and the
format of `fractions.in` are in [the math guide](ezero/examples/catalogue/math.ztext).

In native Zero Studio, **Ctrl+G** jumps to a one-based logical line. The
header shows the character position and the screen column separately, so
tabs and wrapping stay visible. The new native programs include these examples.

| Command | Result |
| --- | --- |
| `zero-rename-preview drawings .zpix 'frame-{n}.zpix'` | Show proposed names in order and report collisions before any change |
| `zero-word-lab anagrams "её" ёлка елка лаке` | Group anagrams with user-specified letter equivalences |
| `zero-word-lab merge 2 ant eel bee cat` | Trace where each word comes from while merging two sorted lists |
| `zero-word-lab save case.ztext "Matches never overlap" aaaaa aaa 1` | Save the predicted and observed match counts in a new Ztext record |
| `apps/sort-cards print` | Print a real sorting trace showing equal surnames, comparisons and exchanges |

### Version 0.21

On the guest terminal, `search B:|paper? size 5 modified 2025-01-01` finds
five-byte files whose modification time falls on that UTC date. Both filters
work independently or together on supported ext4 volumes. ZeroFS supports
size filtering. Its current on-disk format carries no modification time.
[Guest checks](verification/catalogue-search-0.21.ztext)

The following programs ship with both native kits.

| Try it | Result |
| --- | --- |
| `zero-web browser/engine/button-demo.ztext` | Click **Add one** twice to change the count from 0 to 2 in the window |
| `zero-web --color browser/engine/css-inspect-demo.ztext swatch` | Inspect a local element's computed color and the winning CSS declaration |
| `zero-web --rules browser/engine/css-inspect-demo.ztext` | See how many elements each supported CSS rule matches and where it wins |
| `zero-notes follow routes stops` in `examples/notebook` | Follow a note link even after renaming the target file. The target shows its backlinks |
| `zero-picture-atlas pack 256 icons first.zpix second.zpix` | Put two images in a new atlas with a one-based rectangle map. Use `unpack` to extract the original pixels |

The Ezero [recipe book](ezero/examples/catalogue/recipe.ztext) adjusts
fractional ingredients to a new number of servings. The [spending planner](ezero/examples/catalogue/spending.ztext)
checks the monthly total of purchases, split categories and refunds against
the amount you expect, down to one cent. Both applications also run from
source with `run recipe.ezero` and `run spending.ezero` inside Zero OS.

### Version 0.22

In the guest, `search B:|doc* depth 3` lists matching files from the root
and the next two levels. Supported ext4 volumes accept depths from 1 to 8,
including combinations with the size and UTC date filters. Results include
relative paths so like-named files remain distinguishable. [Guest tests](verification/catalogue-depth-0.22.ztext)

| Try it | Result |
| --- | --- |
| `zero-web browser/engine/guide-start.ztext` | Press End, click **Read the next chapter**, then press Backspace to return to the same paragraph |
| `zero-revisions show examples/revisions/first.ztext examples/revisions/second.ztext` | Read paragraphs side by side. Use `take` with base and donor paragraph numbers to save a new edition |
| `zero-text rotate-cw tools/text-grid-sample.ztext 1 2 2 4 cw.ztext` | Turn the selected rectangle clockwise. The reader can also copy a diagonal or mark every third cell |

The [weekly menu application](ezero/examples/catalogue/market-week.ztext)
checks meals against pantry quantities and organizes the shopping list by
store department. The [package price comparison](ezero/examples/catalogue/price-tags.ztext)
ranks offers by the exact price per kilogram and shows ties. Both are Ezero
programs for the guest, Linux and Windows.

### Version 0.23

In the guest, `create dir B:|books|notes` creates the missing components of
a branch on the supported writable ext4 profile. Repeating the command for
an existing branch preserves its contents. Up to eight components of 1 to
31 ASCII characters are supported. If writing is interrupted, the volume
can require an offline ext4 repair. The tested recovery used external
`e2fsck`. [Guest acceptance checks](verification/catalogue-mkdir-0.23.ztext)

| Try it | Result |
| --- | --- |
| `zero-web browser/engine/responsive-demo.ztext` | Resize the window. Two cards become a single column and the wrapped link remains clickable |
| `zero-export-paths examples/export-list.ztext "D:\|Saved" 35 utf16` | Preview which selected names exceed the target's full path length |
| `zero-archive verify FILE.zpack` | For damaged file contents, show the archived member name before extracting |
| `zero-text number-column`, `align-comma`, `fill-down`, `trim-after` | Number selected rows, align decimal commas, fill cells down or trim trailing spaces beyond a chosen column |

The [Ezero spreadsheet](ezero/examples/catalogue/sheet.ztext) recalculates
integer formulas, marks cycles in the affected cells and compares two
saved parameter scenarios. The [photo exhibition](ezero/examples/catalogue/photo-show.ztext)
gives each print a permanent display number. Questions stay attached to the
number after removal. A print marked for exchange becomes available when
the exhibition closes. Both programs run on Zero OS, Linux and Windows.

The browser was exercised in actual Linux windows and with the Windows PE
under Wine. The full frames were captured from both hosts and their RGB
bytes matched. [1920×1080 Zpix](distributions/zero-web-0.23-1080p.zpix)
· [421×481 Zpix](distributions/zero-web-0.23-narrow.zpix)
· [Layout checks](verification/catalogue-layout-0.23.ztext)

### Version 0.24

**In Zero OS**, each terminal shows its current drive letter and color. In a
two-window session, `GO B:|` changes the focused terminal. The other terminal
keeps its own drive. The framebuffer has 26 distinct drive colors. The VGA
text display uses seven backgrounds and a letter. [Guest checks](verification/catalogue-drive-colors-0.24.ztext)
· [1920×1080 guest capture](distributions/terminal-volumes-1080p.zpix)

**To copy from a FAT32 USB volume in the tested UEFI guest**, attach one
32–64 MiB raw FAT32 volume labelled `ZEROFAT` before boot. Use `fatfiles` to
list root files by number, `GO B:|` to select a supported writable ext4
destination and `fatcopy #2` to copy the second file with its original long
name. The guest reads a boot-time snapshot and verifies the copied bytes.
The profile accepts 512-byte sectors, names through 255 UTF-8 bytes and files
through 4,096 bytes. Both UEFI architectures were exercised in QEMU with
256 MiB of RAM and a virtual xHCI USB device. BIOS loading, live insertion
and FAT32 writes remain outside this USB import path. [Guest FAT32 verification](verification/catalogue-fat-guest-0.24.ztext)

**In the native browser**, open `zero-web browser/engine/unicode-demo.ztext`
and drag across the first **ёжик**. Press Ctrl+C to copy it to the system
clipboard and F3 to select the next occurrence. The separate accent example
keeps a combining acute with its base even across two inline elements.
The Linux and Windows-under-Wine captures matched pixel for pixel.
[800×600 selection capture](distributions/unicode-selection.zpix) · [Browser checks](verification/catalogue-unicode-0.24.ztext)

| Native command | What it does |
| --- | --- |
| `zero-ruler split` | Split each row at the positions on a supplied ruler. The tool also draws guides, previews overlays and reports glyphs cut by a boundary. |
| `zero-image-map project build 65535 65538` | Inspect an inclusive range of ISO bytes. The report gives the component, source module, creator and build stage for each interval. |
| `zero-fat32-import volume.zfixture "Archive garden optical preview 2026.bin" copies` | Copy the named root file from a raw FAT32 or supported primary MBR image into an existing host directory. An existing destination file is preserved. |

Both native kits contain 56 commands in 167 files each, including the
12 Ezero applications. The two last self-build generations of the Zero
compiler matched byte for byte for each host target. [Compiler verification](verification/catalogue-generations-0.24.ztext)
· [Ruler guide](tools/ruler.ztext)
· [Image map guide](tools/image-map.ztext) · [Native FAT32 guide](tools/fat32-import.ztext)

### Version 0.25

**Submit a form to your own local server.** Run the first command in one
terminal and the second in another. Use Tab to reach the name field, type a
name, move to the checkbox and press Space. Move to Submit and press Enter.
Open the new receipt with `zero-text read lesson.ztext` to see the two values.

```console
zero-form-server 18080 lesson.ztext
zero-web browser/engine/form-demo.ztext
```

Both the Linux programs and the Windows programs under Wine completed this
exchange in separate processes. Opening the page or editing the controls
sends no request. GET and POST use UTF-8 form encoding. The supported
destination is HTTP on `127.0.0.1` with an explicit port. [Form guide](browser/engine/FORMS.ztext)
· [Server guide](tools/form-server.ztext) · [Filled form](distributions/web-form.zpix) · [Verification](verification/catalogue-forms-0.25.ztext)

**In the guest**, an early boot failure can show the failing stage and
expected file before the desktop starts. The example uses a test copy of
the optical medium with the x64 kernel deliberately removed. Booting the
intact read-only ISO also lets you enter `edit`, type a RAM draft, then
press F6 to save explicitly to a writable volume such as `B:|draft.zero`.
[Early boot checks](verification/catalogue-early-boot-0.25.ztext) · [UEFI screen](distributions/missing-kernel-uefi-x64.zpix)
· [Draft and persistence checks](verification/catalogue-readonly-draft-0.25.ztext)

The guest command `run B:|lesson-cycle.ezero` can load an ASCII Ezero source
of up to 16,384 bytes from the root of a supported ext4 volume. Files larger
than 4 KiB must occupy one contiguous, initialized extent. Ordinary
guest editing and file updates retain a 400-byte limit. [Guest execution checks](verification/catalogue-run-16k-0.25.ztext)

| Try it in the native kit | Result |
| --- | --- |
| `zero-record-layout show uefi-x64 examples/layout/queue.ztext` | Show the alignment, size and byte offsets of a record's fields. The `check` command compares them with an independent UEFI table. |
| `zero-studio editor/host/columns.zero` | Press F8 for unwrapped source with a fixed numbered gutter. Use Ctrl+Left or Ctrl+Right to pan across a long line. |
| `apps/book-club chain examples/catalogue/meeting.zbooks` | Find a three-reader book exchange where each person receives a requested title. |
| `apps/lesson-cycle joint examples/catalogue/spring.zlesson 2 3` | In the spring example the cycles coincide on April 22, at the sixth held meeting. |
| `apps/club-start 28 2 6 8` | Compare seven possible starting weekdays. In this example Tuesday has two conflicts and Monday has none. |

Each native x64 kit contains 61 commands in 192 files, including 15 Ezero
applications. Three additions are book-club, lesson-cycle and club-start.
[Record-layout checks](verification/catalogue-record-layout-0.25.ztext) · [Studio evidence](verification/catalogue-column-view-0.25.ztext)
· [Book exchange evidence](verification/catalogue-book-club-0.25.ztext) · [Lesson scheduling evidence](verification/catalogue-lesson-cycle-0.25.ztext)

Version 0.25 brought the catalogue to 103 verified entries. [0.25 verification](verification/catalogue-0.25.ztext) · [0.25 release passport](verification/release-passport-0.25.ztext)

### Version 0.26

**Keep two chapters open in Zero Web.** Start the native viewer with
`zero-web --tabs browser/engine/tabs-start.ztext`. Press F6 to focus *Field
guide* and Ctrl+Enter to open it in a second tab. Ctrl+1 returns to the
first. Scroll the chapters independently and use Alt+Left to go Back in the
active tab. The viewer keeps up to eight tabs and eight previous chapters
per tab. The Linux window and the Windows window under Wine produced identical full
frames. [Tab guide](browser/engine/TABS.ztext) · [1920×1080 capture](distributions/web-tabs.zpix)
· [Tab checks](verification/catalogue-tabs-0.26.ztext)

**In the guest**, `devices` lists PCI functions, vendor and device IDs,
and the driver bound to each supported device. `print B:|note` sends the
file to the LPT1 parallel printer with CRLF line endings and a final form
feed. In QEMU, the guest printed a bookmark and a dice worksheet generated
from the programs kit. [PCI inventory](net/DEVICES.ztext) · [Print command](PRINT.ztext)
· [Device checks](verification/catalogue-devices-0.26.ztext) · [Printer checks](verification/catalogue-lpt-0.26.ztext)

**Before producing UEFI loaders**, the builder now checks its published
Block I/O layout and calling conventions against a baseline. A mismatch
identifies the target, public name, property and old and new values. To
compare against a previous build, use its ABI snapshot as follows.
[ABI guide](tools/abi-check.ztext) · [ABI checks](verification/catalogue-driver-abi-0.26.ztext)

```console
zero-build project first-build
zero-build project next-build --abi-baseline first-build/uefi-abi.ztext
```

| Try it in the native kit | Result |
| --- | --- |
| `zero-studio editor/host/report.zero` | F9 swaps two column groups by dragging their frame. F10 places multiple carets, then fills them from a list. Ctrl+Z undoes the edit. |
| `apps/dice-lab order examples/catalogue/workshop.zdice` | Read each roll in recorded order by participant and by die. A missing roll keeps its place as a question mark. |
| `apps/book-table plan examples/catalogue/atlas.zbooks examples/catalogue/hall.zroom` | Choose a meeting table for the readers’ requested genres. The other book programs record private notes, return bookmarks and items enclosed with an atlas. |
| `zero-book-print coast.zmark > coast.prn` | Validate a saved return bookmark, then write one printer-ready page to the selected output. The book desk guide explains direct printer ports on Linux and Windows. |

Each x64 kit contains 67 commands in 218 files, including 20 Ezero
applications. [Studio capture](distributions/studio-rectangles.zpix) · [Studio checks](verification/catalogue-column-edits-0.26.ztext) · [Dice lab checks](verification/catalogue-dice-0.26.ztext)
· [Book desk guide](ezero/examples/catalogue/book-desk.ztext) · [Book exchange checks](verification/catalogue-book-desk-0.26.ztext)

Version 0.26 brought the catalogue to 124 verified entries. [0.26 verification](verification/catalogue-0.26.ztext) · [0.26 release passport](verification/release-passport-0.26.ztext)

### Version 0.27

**Return to a passage after editing an article.** Drag over words in one
paragraph of a local article and press Ctrl+D. Zero Web saves a new
`.zpmark` file beside it. Close the browser and run
`zero-web --bookmark ARTICLE.zpmark` with the name of that saved file.
The native browser highlights the words even after an earlier paragraph
moves them. Surrounding text distinguishes repeated phrases. If two
places fit equally well, the browser reports the ambiguity.
[Two-edition exercise](browser/engine/BOOKMARKS.ztext) · [1920×1080 capture](distributions/web-bookmark.zpix) · [Window checks](verification/catalogue-bookmark-0.27.ztext)

**Wired networking in the guest.** The PCnet driver renewed its DHCP
lease, removed the address after expiry, and regained a lease when the
server returned. A second test changed a DNS A record between requests.
The guest reused its cached answer while valid and obtained the new
address after expiry. The tests used isolated QEMU Ethernet services on
BIOS x86, BIOS x86-64, UEFI IA32 and UEFI X64.
[DHCP checks](verification/catalogue-dhcp-0.27.ztext) · [DNS checks](verification/catalogue-dns-0.27.ztext)

| Try it in the native kit | Result |
| --- | --- |
| `apps/flashcards front examples/catalogue/harbor.zdeck` | Show one side of a study card. Reveal the answer and grade it to determine its place in the saved queue. |
| `apps/clue-desk trace examples/catalogue/cabinet.zclues yes1 no3` | Follow which candidates survive each answer. The workshop can compare two pupils' paths through the same clues. |
| `apps/radix-lab carry 3 14` | Trade fourteen objects into base-three places. The result is one nine, one three and two singles. |
| `zero-image-map --growth OLD_PROJECT OLD_BUILD NEW_PROJECT NEW_BUILD` | Compare code, data, resources, optical layout and remaining capacity between two builds. |

The native kits contain 72 commands in 238 files per platform,
including 25 Ezero applications. The guest programs archive contains 42
entries. [Study cards](ezero/examples/catalogue/flashcards.ztext) · [Clue desk](ezero/examples/catalogue/clue-desk.ztext) · [Place values](ezero/examples/catalogue/radix-lab.ztext) · [Guest capture](distributions/radix-digits.zpix)

**Rebuild after a change.** Run `zero-build PROJECT first --state first-state`
to create a reusable build record. Use the printed SHA-256-named
`.zstate` file in `zero-build PROJECT second --reuse PATH`. Both output
directories must be new. In the tested desktop-color edit, the builder reran four stages and reused
116. The UEFI ABI check still ran. Compact frame accesses saved 4,638 bytes in
the tested x86 kernel. [Build state guide](tools/build-state.ztext) · [Rebuild checks](verification/catalogue-incremental-0.27.ztext) · [Image measurements](verification/catalogue-image-growth-0.27.ztext) · [Compiler checks](verification/codegen-0.27.ztext)

Version 0.27 brought the catalogue to 150 verified entries. [0.27 verification](verification/catalogue-0.27.ztext) · [0.27 release passport](verification/release-passport-0.27.ztext)

### Version 0.28

**Read an illustrated article.** Run
`zero-web --tabs browser/engine/reading-demo.ztext`. Choose **Read** or
press F9. The heading, article text, tidal-channel illustration and caption
stay on screen while the guide menu and side notices disappear. Choose
**Page** to return to the earlier scroll position, selection and form focus.
The diagram is a local Zpix image. At 421 pixels wide, the viewer scaled it
to 289×76. At 1920×1080, it showed all 107,520 original pixels in a
centered reading column. [Reading guide](browser/engine/READING.ztext) · [1920×1080 frame](distributions/reading-mode.zpix) · [Window checks](verification/catalogue-reading-0.28.ztext)

**Check a wired connection in the guest.** Enter `net check HOST:PORT/PATH`
with the address of an available HTTP service. The report walks through the
adapter, link, IPv4 configuration, name resolution, TCP connection and HTTP
response. If DNS fails, the report identifies that step and skips TCP and
HTTP. Tests covered PCnet and missing-adapter VMs in four x86 BIOS/UEFI
profiles. [Command guide](net/CHECK.ztext) · [Guest frame](distributions/net-check.zpix) · [Network checks](verification/catalogue-diagnostics-0.28.ztext)

**Build paths in Ezero.** The expression `path(b | guides | start)` constructs
a managed path that prints as `B:|guides|start`. It can be passed to a
function or a file command. The language rejects a separator inside a
single path component before filesystem access.
[Path examples](ezero/PATHS.ztext) · [Host and guest checks](verification/catalogue-path-type-0.28.ztext)

| Try it in the native kit | Result |
| --- | --- |
| `apps/agenda free 2024 3 4 9 0 13 0 examples/catalogue/team.zagenda examples/catalogue/hall.zagenda` | Find common free intervals in the two local calendars. Agenda also moves a single weekly occurrence and shows one meeting in two supplied UTC offsets. |
| `apps/garden-grid fence 22` | Find the rectangle enclosing the most unit beds with 22 fence edges. The 6×5 garden holds 30 beds. |
| `zero-web-check --reading` | Run six original checks of the reading selection and return to the full page. |

The guest and host kits include three new Ezero programs, agenda,
garden-grid and garden-tiles. Each native x64 kit contains **75 commands
in 258 files**, including 28 Ezero applications. The guest archive contains
55 entries. [Calendar guide](ezero/examples/catalogue/agenda.ztext) · [Garden guide](ezero/examples/catalogue/garden.ztext) · [Calendar checks](verification/catalogue-agenda-0.28.ztext) · [Garden checks](verification/catalogue-gardens-0.28.ztext)

The compiler used shorter encodings for raw x86-64 integer literals whose
upper 32 bits are zero. On the combined guest source this reduced the
x86-64 kernel from 475,342 to 399,837 bytes. The 507,521-byte x86 kernel
matched the output of the previous compiler. [Compiler measurements](verification/codegen-0.28.ztext)

Version 0.28 brought the catalogue to 166 verified entries. [0.28 verification](verification/catalogue-0.28.ztext) · [0.28 release passport](verification/release-passport-0.28.ztext)

### Version 0.29

**Take an article to an offline computer.** Open
`zero-web browser/engine/portable-demo.ztext`, press **Ctrl+S** and use
**2** to leave just the channel diagram selected. **Enter** saves
`portable-demo.ztext.zpack` beside the article. Copy that single file to
another computer and open it with `zero-web --offline portable-demo.ztext.zpack`.
The article keeps the selected diagram, and the second illustration shows
its alternative text. A separate Linux VM with its network adapter removed
opened a package created by the Windows browser under Wine.
[Browser guide](browser/engine/PORTABLE.ztext) · [Picker screenshot](distributions/portable-page.zpix) · [Offline checks](verification/catalogue-portable-0.29.ztext)

**Find the pointer or change a setting from the keyboard.** Press F12 on
the graphical guest desktop to outline the pointer briefly. Type
`settings`, use an arrow key to move the visible focus marker, and press
Enter to toggle the terminal caret or change the desktop theme. Escape
returns to the terminal. [Pointer screenshot](distributions/pointer-locator.zpix) · [Settings screenshot](distributions/keyboard-settings.zpix) · [Guest desktop checks](verification/catalogue-desktop-0.29.ztext)

**Switch between wired networks.** In Zero OS, `net profile home.znet`
applies a saved address, subnet mask, gateway and DNS server together.
`net auto` returns the PCnet adapter to DHCP. The guide includes example
profiles for two networks. [Network guide](net/PROFILES.ztext) · [Profile screenshot](distributions/net-profiles.zpix) · [Guest checks](verification/catalogue-profiles-0.29.ztext)

| Try it in a native kit | Result |
| --- | --- |
| `apps/head-log examples/journal.zlog` | Read up to ten rows from a file through an Ezero sequence and close it at that point. |
| `apps/dayplan examples/catalogue/workshop.ztasks 09:00 10:00` | Schedule the second and third tasks from the example, filling one hour with two 30-minute sessions. |
| `apps/print-desk plan examples/catalogue/club.zprint none` | Inspect the print plan for the classroom queue. |
| `apps/print-pages proof examples/catalogue/club.zprint 4 proof` | Prepare and identify a proof page before printing the full job. |

The native kits now include 79 commands in 275 files per platform,
including 32 Ezero applications. The guest archive contains 68 entries.
[File sequences](ezero/STREAMS.ztext) · [Stream checks](verification/catalogue-streams-0.29.ztext) · [Day planner](ezero/examples/catalogue/dayplan.ztext) · [Print desk](ezero/examples/catalogue/print-desk.ztext) · [Planner checks](verification/catalogue-dayplan-0.29.ztext) · [Printer checks](verification/catalogue-print-desk-0.29.ztext)

On the same 0.28 guest source, the compiler shortened the raw IA32 kernel
from 507,521 to 463,865 bytes. The x64 result on that source stayed at
399,837 bytes. [Compiler measurements](verification/codegen-0.29.ztext)

Version 0.29 brought the catalogue to 182 verified entries. [0.29 verification](verification/catalogue-0.29.ztext) · [0.29 release passport](verification/release-passport-0.29.ztext)

### Version 0.30

**Inspect a button while the page is open.** Run `zero-web browser/engine/inspector-demo.ztext` in a native kit. Press F12 and click the green lamp-test button. The panel shows DOM node 15, its measured size, its colors and its padding. Type `20` and press Enter. The button grows from 224×34 to 224×58 pixels. Escape restores the original page. [Inspector guide](browser/engine/INSPECTOR.ztext) · [Inspector screenshot](distributions/inspector.zpix) · [Linux and Windows checks](verification/catalogue-inspector-0.30.ztext)

**Page through a large log in Zero OS.** Use `read B:|large page` with your own filename. Space or Enter shows the next page. Q or Escape returns to the prompt. The pager fits the active terminal tile and reads the file a sector at a time. A guest with 64 MiB of RAM opened a 96 MiB ext4 journal. [Pager guide](fs/pager.ztext) · [Guest screenshot](distributions/read-page.zpix)

**Use keyboard shortcuts one key at a time.** Open `settings` and enable **One-handed keys**. In Zero Studio tap and release Ctrl, then press S to open Save. The desktop header shows which modifier will apply. On a supported display, F11 switches the open Save As dialog between 100% and 200% while preserving the typed filename and focus. [Settings](apps/SETTINGS.ztext) · [Pending Ctrl](distributions/one-hand.zpix) · [Save As at 100%](distributions/save-100.zpix) · [Save As at 200%](distributions/save-200.zpix)

**Follow redirects in the guest browser.** The Zero OS HTTP client resolves relative destinations against the current address and identifies repeated destinations. The PCnet TCP client retains out-of-order response bytes within its receive window and handles overlaps and an early FIN. [Browser navigation](browser/NAVIGATION-CHECKS.ztext) · [Guest redirect checks](verification/catalogue-redirects-0.30.ztext) · [Guest TCP checks](verification/catalogue-tcp-order-0.30.ztext) · [Loop screenshot](distributions/relative-loop.zpix)

**Check replies and borrowed items.** Run `apps/followup due examples/catalogue/club.zfollow 2028 2 29` in a native kit. The room key is overdue and the workshop reply is due that day. Use the stable entry number to reschedule a reminder or record a return. [Register guide](ezero/examples/catalogue/followup.ztext) · [Host and guest checks](verification/catalogue-followup-0.30.ztext)

The native kits include 80 commands in 281 files per platform, including 33 Ezero applications. The guest archive contains 74 entries.

Version 0.30 brought the catalogue to 190 verified entries. [0.30 verification](verification/catalogue-0.30.ztext) · [0.30 release passport](verification/release-passport-0.30.ztext)

### Version 0.31

The graphical Zero OS guest includes its terminal and Studio. Its pointer measures 16 × 24 pixels. F11 doubles its size to 32 × 48 with the display scale. F12 marks its position. [Pointer detail](distributions/cursor-detail.zpix) · [Guest desktop](distributions/zero-desktop.zpix) · [Guest Studio](distributions/zero-studio.zpix)

**Read a build log after its notification has gone.** In a native kit, open `zero-studio examples/hello.ezero` and press F5. Press F11 later, select a numbered build and press Enter. Each event keeps its own source name, compiler stages, diagnostic and published size. Left and Right switch between the last 16 builds in the current session. [Studio guide](editor/host/HISTORY.ztext) · [Actual window](distributions/build-history.zpix) · [Window and compiler checks](verification/catalogue-notifications-0.31.ztext)

**Read a shared folder from Zero OS.** On the host start `zero-share net/examples 127.0.0.1 8310`. In a QEMU guest using its default user network, run `fetch 10.0.2.2:8310/canal.zlog`. The first entry reads `01 Amber lamp at the canal gate`. For another computer on the LAN, use the server's assigned private address. The read-only publisher runs on Linux or Windows. [Sharing guide](tools/share.ztext) · [Host and guest checks](verification/catalogue-share-0.31.ztext) · [Guest reading the file](distributions/share-read.zpix)

**Replace the contents of a ZeroFS file.** At the guest prompt, run `create meeting`, then `write replace A:|meeting Tuesday at 15:30`. The guest flushes the inactive copy and reads it back before publishing a new generation. After a restart it opens the newest valid copy. The replacement supports up to 400 text bytes. [ZeroFS guide](fs/write-replace.ztext) · [Recovery checks](verification/catalogue-write-replace-0.31.ztext)

**Find the largest folders.** In Zero OS, `space B:|` ranks entries on a supported ext4 volume by allocated bytes and also shows file lengths. Open a folder with `space B:|albums`. Use `space #2 B:|stacks` for its second page. Folder totals include their descendants. [Space guide](fs/space.ztext) · [Guest checks](verification/catalogue-space-0.31.ztext) · [Space map](distributions/disk-space.zpix)

**See a reminder when you start its project.** `apps/followup defer examples/catalogue/club.zfollow 1 PROJECT` attaches the workshop reply to the next launch of an Ezero executable compiled with this release. Substitute the executable's path for `PROJECT`. The first launch shows the reminder before the program output. The second launch resumes normal output. [Journal guide](ezero/examples/catalogue/followup.ztext) · [Startup checks](verification/catalogue-project-reminder-0.31.ztext) · [Reminder screenshot](distributions/project-reminder.zpix)

The optical and USB images reserve more space for the kernels. The installer recognizes the previous and expanded optical layouts. [Media layout checks](verification/media-layout-0.31.ztext) · [Installed layout checks](verification/installed-layout-0.31.ztext)

Each native kit includes 81 commands in 285 files, including 33 Ezero applications. The separate guest archive contains 78 entries.

Version 0.31 brought the catalogue to 195 verified entries. [0.31 verification](verification/catalogue-0.31.ztext) · [0.31 release passport](verification/release-passport-0.31.ztext)

### Version 0.32

**Open a note, picture or program in Zero OS.** At the guest terminal, enter `create picture B:|lake` and then `open B:|lake.zpix`. The 16 × 12 landscape opens in the picture viewer. Press Escape to return. Use `create note B:|memo Hello` for a text note or `create program B:|demo` for an Ezero source. [File templates](fs/templates.ztext) · [Guest picture](distributions/picture-view.zpix) · [Guest checks](verification/catalogue-templates-0.32.ztext)

**Keep both people’s edits.** Start with identical copies of `note` in sibling folders `left` and `right`. From their parent, use the native kit commands below. After independent edits, bring both folder copies together and prepare the plan. If it reports a conflict, `keep` saves both chosen names in both folders and preserves the original notes. The tool works with one selected document of up to 65,536 bytes. [Sync guide](tools/sync.ztext) · [Two-machine check](verification/catalogue-sync-peers-0.32.ztext) · [Actual terminal](distributions/folder-sync.zpix)

```console
zero-sync base left right note common.zbase
zero-sync plan left right note common.zbase review.zsync
zero-sync keep review.zsync from-left from-right
```

**Draw on a shared board.** Open two native views with the same session number and reciprocal local UDP ports. Drag with the pointer to add strokes. Press M to magnify a pixel eightfold. The two views recover missed strokes after a short disconnection. The guide includes the local two-window commands and a setup for two private IPv4 addresses. [Zero Board guide](board/BOARD.ztext) · [Shared drawing](distributions/board-session.zpix) · [Peer checks](verification/catalogue-board-0.32.ztext)

**Capture the selected browser area.** Run `zero-web --capture browser/engine/signal-colors.ztext selected.zpix`, drag across the color patches and release. Run `zero-picture corners selected.zpix` to read the resulting dimensions and four corner colors. [Capture guide](browser/engine/CAPTURE.ztext) · [Live selection](distributions/area-selection.zpix) · [Saved area](distributions/area-saved.zpix) · [Pixel checks](verification/catalogue-capture-0.32.ztext)

**Explore divisibility.** `apps/divisibility floor 12 18` finds the square tile sizes 1, 2, 3 and 6. `apps/divisibility-cards solve 4 2 5 3 22` returns 18. The exercises run on the native kits and in Zero OS. The existing Ezero loan journal also retained the lending and return histories of display stands and borrowed originals. [Activity guide](ezero/examples/catalogue/divisibility.ztext) · [Guest ruler](distributions/pattern-ruler.zpix) · [Arithmetic checks](verification/catalogue-divisibility-0.32.ztext) · [Loan registers](verification/catalogue-loan-registers-0.32.ztext)

Each native kit includes 85 commands in 296 files, including 35 compiled Ezero programs. The guest archive contains 82 entries. The fixed 28 November catalogue contains **85,148 proposals in 86 documents**. **212** have verified implementations, including **17** accepted in 0.32. **84,936** await full confirmation. [Catalogue ledger](IDEAS.ztext) · [0.32 verification](verification/catalogue-0.32.ztext) · [Release passport](verification/release-passport-0.32.ztext)

### Version 0.33

The pointer's lavender and mint face has an outline that changes over each pixel of text or background. At the desktop F11 switches between 100% and 200% on a supported display. F12 shows the location of the tip. [Pointer checks](verification/cursor-contrast-0.33.ztext) · [Guest screenshot](distributions/cursor-studio-1080p.zpix)

Open an existing source in a three-pane working set with `workspace new EHT B:|demo.ezero`. F3 and F4 switch among the editor, help and terminal. F5 switches between tiles and a scrolling strip. Save edits with F6. From the terminal, enter `workspace save lesson`. After reboot, `workspace open lesson` restores the panes, their order and focus, the saved source and the selected help page. [Working sets](wm/WORKING-SETS.ztext) · [Guest desktop](distributions/working-set.zpix) · [Interrupted-save tests](verification/workspace-durability-0.33.ztext)

Rank Bench's two quartile rules give upper quartiles of 5 and 6 for the same sample. See which observations each rule selected with `apps/rank-bench quartiles examples/catalogue/span.zrank`. The Ezero program also compares ranked properties from two tables, explores measurement uncertainty and prints paper exercises. [Rank Bench](ezero/examples/catalogue/rank-bench.ztext)

Follow a row through five updates of a cellular automaton with `apps/cells history 204 wrap examples/catalogue/corner.zcells 1 5 evolution`. Then run `zero-picture cellmap evolution result.zpix 8` for a 32 × 48 image to open in the guest. [Cell laboratory](ezero/examples/catalogue/cells.ztext)

The fixed Drive catalogue contains 85,148 proposals in 86 documents. 234 have verified implementations, including 22 added in 0.33. 84,914 await full confirmation. Each native x64 kit has 309 files and 88 commands, including 38 compiled Ezero applications. The guest archive has 92 entries. [Catalogue](IDEAS.ztext) · [Evidence](verification/catalogue-0.33.ztext) · [Release passport](verification/release-passport-0.33.ztext)

### Version 0.34

**Choose a comfortable pointer.** Enter `settings pointer` at the Zero OS terminal. Press **1**, **2** or **3** to compare Fine, Standard and Bold on three textures. Enter applies the choice for this boot. Escape restores the previous shape. Two clicks on a swatch, before and after a shape change, show whether the tip landed on the same physical pixel. [Pointer controls](mouse/WEIGHTS.ztext) · [Settings screen](distributions/pointer-weights.zpix)

**Resume a download.** The native Zero Web command `zero-web --download URL JOB NEW_FILE` keeps completed 65,536-byte blocks in a new checkpoint directory. After a connection loss, `zero-web --resume URL JOB NEW_FILE` requests the remainder. The server must return a matching strong ETag and the exact requested range. The supported profile uses HTTP with an explicit IPv4 address and accepts files through 64 MiB. [Download guide](browser/engine/DOWNLOADS.ztext) · [Transfer and byte comparison](distributions/download-resume.zpix)

**Exchange CSV.** Try `zero-table export tools/harbor.ztable harbor.csv` followed by `zero-table import harbor.csv again.ztable`. The table preserves UTF-8, commas, literal quotes and line breaks inside cells. [Table format and commands](tools/table.ztext) · [Native terminal](distributions/table-exchange.zpix)

**Inspect the four reference formats.** Run `zero-inspect --card` for the list. Each card names its version, reader, specification and example. Open `zero-inspect --card zpack` to read a known archive and test three damaged headers in memory. [Format cards](tools/inspect.ztext) · [Corpus and checks](verification/catalogue-format-cards-0.34.ztext)

The fixed Drive catalogue contains 85,148 proposals in 86 documents. 241 have verified implementations, including 7 added in 0.34. 84,907 await full confirmation. Each native x64 kit has 320 files and 89 commands, including 38 compiled Ezero applications. The guest archive has 94 entries. [Catalogue](IDEAS.ztext) · [Evidence](verification/catalogue-0.34.ztext) · [Release passport](verification/release-passport-0.34.ztext)

### Version 0.35

**Measure pointer accuracy.** At the guest terminal enter `settings pointerlab`. The Tip page measures a physical hotspot offset. The Grip page shows the coordinates of every press on the canvas and lets you drag a five-by-five marker right to the edge. The Gesture page records the original positions for movement at 100% and 200%. [Controls](mouse/LAB.ztext) · [Tip measurement](distributions/pointer-tip.zpix) · [Marker and last click](distributions/pointer-click.zpix)

**Find which way a click missed.** The Ezero command `pointer-report examples/catalogue/grip.zhits` shows eight actual presses on the guest marker. Two hit the target and six missed. The report groups misses into eight directions and gives the greatest horizontal and vertical overruns in pixels. You can print the page through the guest terminal. Ezero now includes `decimal32(text | fallback)` for reading portable decimal fields. The guest can run UTF-8 Ezero sources from a supported ext4 volume. [Measured input and usage](ezero/examples/catalogue/pointer-report.ztext) · [Report](distributions/pointer-report.zpix)

**Read older documents and recordings.** `zero-text upgrade OLD NEW` creates a new Ztext V2 document, checks its length and text checksum, and stores its logical line count. `zero-text legacy INPUT NEW` recreates V1. An indexed frame recording can be opened with `zero-media recording-info FILE` or `zero-media frame FILE NUMBER NEW.zpix`. Direct seeking reads the selected index record and frame payload. [Ztext guide](tools/text.ztext) · [Recording guide](media/recording.ztext)

**Inspect files and removable volumes.** `zero-picture point FILE.zpix X Y` gives the selected pixel’s physical byte positions, RGB values and the opacity rule for ZPIX0001. The UEFI guest command `fatfiles capacity` compares a FAT32 volume’s declared size with the capacity reported by its block device. The matching native image command is `zero-fat32-import capacity IMAGE`. [Pixel inspector](tools/picture.ztext) · [Capacity evidence](verification/catalogue-fat-capacity-0.35.ztext)

The fixed Drive catalogue contains 85,148 proposals in 86 documents. 253 have verified implementations, including 12 added in 0.35. 84,895 await full confirmation. Each native x64 kit has 333 files and 90 commands, including 39 compiled Ezero applications. The guest archive has 103 entries. [Catalogue](IDEAS.ztext) · [Evidence](verification/catalogue-0.35.ztext) · [Release passport](verification/release-passport-0.35.ztext)

### Version 0.36

The system pointer has a mint wing, a lavender stem and an outline that adapts to the underlying pixels. Its top-left tip remains the click position at 100% and 200%. The pointer laboratory now lets you switch between keyboard and mouse input and records the path of your clicks across six targets. [Desktop capture](distributions/desktop-cursor.zpix) · [Pointer controls](mouse/LAB.ztext)

During a full desktop tile repaint the compositor temporarily removes the pointer. On a heavily loaded emulated CPU, a blinking text caret can make this visible. The pointer appears without an initial movement on all four tested boot profiles.

Ezero has typed durations and file sizes. The expression `seconds(2) + milliseconds(350)` gives `2350 ms`. Adding a duration to a known file size reports the source line during compilation. Values obtained dynamically retain their units at runtime. [Example](ezero/examples/measure.ezero) · [Language reference](ezero/LANGUAGE.ztext)

The native PNG reader imports noninterlaced 8-bit RGBA pictures into ZPIX0002. ZPIX0002 retains the original RGB and alpha channels, including the RGB under a fully transparent pixel. The guest picture viewer displays transparency over a checkerboard. [Format](media/ZPIX.ztext) · [Sample](tools/formats/alpha.zpix)

Type `ezero` at the guest terminal or `ezero --console` in a native kit. Each successful input remembers its values. A failed calculation leaves the previous values available. [Console guide](ezero/CONSOLE.ztext)

The Ezero installer stages an application's modules under a new release, verifies them, and then changes the active selection. The demonstration uses two releases of a document reader and lets you roll back while keeping a personal document. [Installer guide](ezero/examples/catalogue/app-deploy.ztext)

The native sector lab shows named regions and their one-based boundaries. Compare your answers with a teaching image and print the supplied sheet from the guest. [Sector lab](tools/sector-lab.ztext)

The fixed Drive catalogue contains 85,148 proposals in 86 documents. 264 have verified implementations, including 11 added in 0.36. 84,884 await full confirmation. Each native x64 kit has 351 files and 93 commands, including 40 compiled Ezero applications. The guest archive has 110 entries. [Catalogue](IDEAS.ztext) · [Evidence](verification/catalogue-0.36.ztext) · [Release passport](verification/release-passport-0.36.ztext)

### Version 0.37

**Run an Ezero example from help.** Open the lantern lesson in Zero Studio. The original page stays on screen while you change the number of trays in the editable copy. Running it with three trays prints 12. Five trays prints 20. Use F8 in Zero OS or F5 in a native kit. [Lesson](ezero/examples/lanterns.ztext) · [Controls and limits](editor/WORKSHOP.ztext) · [Guest screen](distributions/ezero-lesson-guest.zpix)

**Compare two versions before you switch.** The guest can open two complete Ezero applications in neighbouring windows and give both the same sample document. The old application stays selected. Preview-mode writes are blocked by the guest file service. The same application can write again on normal launch. [Tide example and invocation](ezero/examples/catalogue/app-compare.ztext) · [Comparison](distributions/app-compare.zpix)

**Keep a game on disk.** In Lantern Room a brass key opens a blue door. Take the key and open the door, each into a new save. Look at the last save after a cold boot to see the key still in inventory and the door still open. [Ezero source](ezero/examples/catalogue/lantern-room.ezero) · [Guide](ezero/examples/catalogue/lantern-room.ztext)

**Inspect pixels and the pointer.** `zero-picture flatten INPUT.zpix NEW.zpix 7bffc0` composites over a chosen RGB background with integer nearest rounding. In the guest, open `settings pointerlab`, select Trail with 5, and click a target. Then save the physical click, centre, zoom, weight and observed colours with `settings sample A:|aim.ztext`. The separate terminal-caret repaint keeps the pointer visible while the underline blinks. [Pixel guide](tools/picture.ztext) · [Pointer profile](mouse/PROFILE.ztext) · [Sample from disk](distributions/pointer-profile-file.zpix)

**Reserve space for recordings.** The sector lab places audio samples in nonoverlapping, aligned regions of a teaching image. Its compact map shows each recording and its one-based sectors. [Sector lab guide](tools/sector-lab.ztext) · [Reeds plan](tools/lessons/reeds.zblocks) · [Recording map](distributions/audio-banks.zpix)

The original compiler can emit raw kernels up to 896 KiB, using space left after the final lexer token. At the maximum token count it still gives the former 640 KiB bound. Both limit-sized kernels were loaded and compared with physical guest RAM after boot. [Compiler boundary tests](verification/compiler-capacity-0.37.ztext)

The fixed Drive catalogue contains 85,148 proposals in 86 documents. 270 have verified implementations, including 6 added in 0.37. 84,878 await full confirmation. Each native x64 kit has 368 files and 94 commands, including 41 compiled Ezero applications. The guest archive has 121 entries. [Catalogue](IDEAS.ztext) · [Evidence](verification/catalogue-0.37.ztext) · [Release passport](verification/release-passport-0.37.ztext)

### Version 0.38

**Build a window from Ezero.** Start an Ezero source with `use forms`. Describe a label, a text field and a button. The field grows with the window and the button keeps its size. Add a slider and number field bound to the same quantity. Either control updates the other, and entering the current value again leaves the change count unchanged. Compile `examples/lantern.ezero` with `ezero` in a Linux or Windows kit. In Zero OS run `run B:|lantern.ezero` from the example volume, or open it in the editor and press F8. This version accepts one text field and one optional integer range per form. [Ezero source](ezero/examples/lantern.ezero) · [Syntax and current limits](ezero/forms/GUIDE.ztext) · [Resized guest window](distributions/ezero-forms-applied.zpix) · [Native window at two sizes](distributions/ezero-forms-native.zpix)

**Replay a game or step through a program.** Beacon Walk stores the initial position and each move. Replaying recomputes the score on each turn. Desk Core shows two registers and four memory cells after a chosen instruction. In the supplied program, the third step adds 7 and 9, and the fourth stores 16 in memory. [Beacon Walk](ezero/examples/catalogue/beacon-walk.ztext) · [Desk Core](ezero/examples/catalogue/desk-core.ztext) · [Step-by-step trace](distributions/desk-core.zpix)

**Measure the beat between two tones.** Beat Lab adds sampled sine waves. At 128 and 132 Hz its envelope peaks are 250 milliseconds apart. A saved trace can be reopened and drawn. The chart distinguishes constant amplitude from a varying curve with too few peaks for a period measurement. [Experiment](ezero/examples/catalogue/beat-lab.ztext) · [Measured envelope](distributions/beat-scope.zpix)

**Keep an editable copy of a bundled example.** Opening an example in Study Desk registers a copy in the selected project. Returning to it retains the student's changes. The bundled source and copies in other projects remain intact. [Study Desk](ezero/examples/catalogue/study-desk.ztext) · [Study project](distributions/study-project.zpix)

**Read where an installed application came from.** The Ezero installer can record the package, supplying medium's declared identity and original volume letter. Reopening the card works after the source disk is disconnected or moved. [Origin cards](ezero/examples/catalogue/app-origin.ztext) · [Source card on disk](distributions/application-origin.zpix)


The Linux kit was exercised on Debian 13 and an isolated Arch Linux rolling x86-64 environment. The Windows PE compiler and programs were exercised under Wine.

The fixed Drive catalogue contains 85,148 proposals in 86 documents. 277 have verified implementations, including 7 added in 0.38. 84,871 await full confirmation. Each native x64 kit has 399 files and 100 commands, including 45 compiled Ezero applications. The guest archive has 142 entries. [Catalogue](IDEAS.ztext) · [Evidence](verification/catalogue-0.38.ztext) · [Release passport](verification/release-passport-0.38.ztext)

### Version 0.39

**Draw your own cursor.** Enter `settings pointerlab` in Zero OS and press **7**. Paint an 8 × 8 arrow with mint, violet and frost over a transparent grid. Press **H** and click the cell that should land on the target. Move into the practice canvas and try to hit its single amber pixel. The canvas reports a hit or a miss at both display scales. To save the drawing, leave the lab and enter `create cursor B:|arrow` on a writable ext4 volume, using a new name and the letter assigned to your drive. The .zpix file stores the RGBA image. The hotspot belongs to the current practice session. [Editor controls](mouse/CURSOR-EDITOR.ztext) · [Saved transparent arrow](mouse/examples/arrow.zpix) · [Exact hit in Zero OS](distributions/cursor-editor.zpix)

**Measure a pointer press.** In Zero OS enter `settings pointerlab` and press **6**. Press Space to mark a moment, then click inside the grid. The lab reads the guest timer when the mouse button arrives, when the orange trail first appears in the framebuffer and when the compositor finishes that frame. D adds a known delay for comparison. These readings cover the guest software path. [Pointer timing guide](mouse/TIMING.ztext) · [Measured trail](distributions/pointer-timing.zpix)

**Practice typing Zero.** Enter `typing` in Zero OS or run `./zero-typing` from the extracted Linux kit or `zero-typing.exe` on Windows. Type the three short expressions. If you miss a symbol, the tutor shows its position and offers another valid Zero expression using the characters that gave you trouble. [Typing guide](learn/typing/GUIDE.ztext) · [Completed exercise](distributions/typing-tutor.zpix)

**Build a half adder.** In Logic Desk, connect switches 1 and 2 to an XOR gate and an AND gate. Wire the two new nodes to the outputs. From the unpacked Linux kit, run `./apps/logic-desk table examples/catalogue/half.zlogic` on the supplied circuit to see how inputs 00, 01, 10 and 11 produce 00, 10, 10 and 01. Editing a gate writes a new version of the circuit. You can test both versions. [Commands for Zero OS and native kits](ezero/examples/catalogue/logic-desk.ztext) · [Circuit and truth table](distributions/logic-desk.zpix)

**Print a filled Ezero form.** Press Ctrl+P inside the running Zero OS form. Its current text, selected slider value and number as typed are sent to LPT1 in keyboard focus order. Printing leaves the form open at the same field. If the printer is disconnected, the footer reports it. [Form controls](ezero/forms/GUI.ztext) · [A printed form with an uncommitted number](distributions/form-print-draft.zpix) · [Disconnected printer](distributions/form-print-detached.zpix)

**Choose which lessons to install.** The Ezero installer offers Core and Learning. Both install the same required program. The Learning choice shows the optional pages before you apply it and keeps a local copy you can read after removing the source disk. [Choose, inspect and apply a profile](ezero/examples/catalogue/app-profile.ztext) · [Installed lessons](distributions/installation-profiles.zpix)

**Inspect a disk error.** Enter `disks errors` in the guest to see the most recent failed ATA data request, its disk, sector and phase. `disks errors probes` shows errors seen while discovering devices. Both commands can be used while the disk's write protection is active. [ATA diagnostics](fs/ATA.ztext) · [Failed multi-sector read](distributions/ata-error-read.zpix)

The fixed Drive catalogue contains 85,148 proposals in 86 documents. 283 have verified implementations, including 6 added in 0.39. 84,865 await full confirmation. Each native x64 kit has 417 files and 103 commands, including 47 compiled Ezero applications. The guest archive has 155 entries. [Catalogue](IDEAS.ztext) · [Evidence](verification/catalogue-0.39.ztext) · [Release passport](verification/release-passport-0.39.ztext)

### Version 0.40

**Pointer Lab.** Enter `settings pointerlab` and press `7`. Paint an 8 by 8 arrow or keep the supplied shape. Press `A` to add a mint plus, `D` for a violet minus, or `N` for the base alone. The badge sits beside the drawing. The selected hotspot still clicks the same physical pixel at both desktop scales. Exit and run `create cursor B:|arrow` to save the visible sprite with its transparency. [Add and remove at 10×](distributions/cursor-actions-detail.zpix) · [Full guest screen](distributions/cursor-action-add.zpix)

**Mandelbrot workshop.** Run `fractal`, click the point to magnify and press Esc to return to the terminal. Use `fractal save A:|coast.zmand` and `fractal open A:|coast.zmand` to keep and reopen the view. The 31-byte record reconstructs every one of its 6,144 color samples. Eight levels run from 1× to 128×. [Initial view](distributions/fractal-workshop.zpix) · [Reopened coastline](distributions/fractal-coast.zpix)

**Logic Desk and the adder board.** Give Logic Desk the output bits for the input rows 00, 01, 10 and 11. For example, `logic-desk synth 0110 0001 half` builds a half adder and saves its gates. All 256 pairs of truth columns ran through the native table command. In the guest, enter `adder` to wire and operate a half or full adder. The carry lamp flashes as the signal rises. Open a saved circuit with `open B:|half.zlogic`. [Gate synthesis](distributions/logic-synthesis.zpix) · [Full adder](distributions/adder-carry.zpix)

**Restarting a local installation.** The Ezero application `app-resume` reopens the selected package, checks the stored components and lets the user continue from the displayed last verified component. Each saved component is checked again before the application is assembled. An interruption leaves the currently installed version available. [Install and resume](distributions/installation-resume.zpix)

**Files and archives.** The guest can run an Ezero text source of up to 16 KiB split across supported ext4 leaf extents. The terminal and Ezero can list and search the complete 165-file guest program volume. The volume used to exceed a 2,044-byte internal directory buffer. The native Zero archiver uses ZPACK002 for 4,097 through 16,384 files. Smaller archives keep their previous encoding. Use the unpacker supplied with this release for the complete source download. [Large directory](distributions/large-directory.zpix) · [Fragmented source](distributions/ext4-source.zpix) · [Archive verification](distributions/archive-capacity.zpix)

The fixed Drive catalogue contains 85,148 proposals in 86 documents. 288 have verified implementations, including 5 added in 0.40. 84,860 await full confirmation. Each native x64 kit has 429 files and 104 commands, including 48 compiled Ezero applications. The guest archive has 165 entries. [Catalogue](IDEAS.ztext) · [Evidence](verification/catalogue-0.40.ztext) · [Release passport](verification/release-passport-0.40.ztext)

### Version 0.41

**Desktop cursor.** Open `settings pointer`, move the mouse over the sample, and press `O` to compare Auto, Ink and Frost. Press Enter to keep your choice for this session or Esc to cancel. The outline works on the running desktop at both 100% and 200% scale. [Desktop at 1080p](distributions/desktop-cursor.zpix) · [Pointer close-up](distributions/desktop-cursor-detail.zpix) · [Three backgrounds and outlines](distributions/outline-comparison.zpix)

**A shared color for the whole sprite.** In `settings pointerlab`, press `7` to edit the cursor. Select a swatch, press `P`, enter six hex digits such as `FF2086` and press Enter. The new color appears in every drawing or badge pixel that uses that swatch. Transparent pixels keep their alpha. For the complete guest instructions, enter `read B:|palette.ztext` and open the pages it lists. [Entering a color](distributions/sprite-palette-input.zpix) · [The recolored cursor](distributions/sprite-palette-rose.zpix)

**Hotspot and badge.** In the same editor, `A` adds a plus badge and `D` selects a minus. Press `T` to move the badge over the arrow or back beside it. Use `H` and click the grid to choose the pixel that registers a click. The editor reports whether an opaque badge pixel covers it. [Transparent at the hotspot](distributions/cursor-badge-clear.zpix) · [Opaque at the hotspot](distributions/cursor-badge-covered.zpix)

**Ripple-carry timing.** Run `run B:|ripple.ezero` with the guest program disk attached. The default input sends a carry through every stage. Watch the two-bit adder settle in four gate ticks and the eight-bit adder in sixteen. Put widths and operands on separate lines in `ripple.in` to try a different carry path. The native kits include the same Ezero program. [The running lesson](distributions/ripple-full.zpix) · [Input and timing guide](learn/adder/RIPPLE.ztext)

**Guest program disk.** The archive contains 189 files. The tested ext4 disk places the 170 programs and resources at the root and 19 host and support files in `tools`. From the guest, `space B:|tools`, `space #2 B:|tools` and `space #3 B:|tools` list those files. On Linux or Windows after extraction, open the complete kit guide with `zero-text read tools/README.ztext` once the files have been placed in this layout. The supported ext4 profile has room for one 4096-byte directory block. A flat directory containing all 189 names exceeds that limit.

The fixed Drive catalogue contains 85,148 proposals in 86 documents. 292 have verified implementations, including 4 added in 0.41. 84,856 await full confirmation. Each native x64 kit has 439 files and 105 commands, including 49 compiled Ezero applications. The guest archive has 189 entries. [Catalogue](IDEAS.ztext) · [Evidence](verification/catalogue-0.41.ztext) · [Release passport](verification/release-passport-0.41.ztext)

### Version 0.42

**Find out why the cursor changed.** Enter `settings pointer why` to see what the compositor drew and the last different choice it made. The desktop reports its weight and outline. After using the right-hand canvas in Pointer Lab, the previous entry identifies the painted cursor and its Add or Remove badge. [The live diagnostic](distributions/pointer-reason.zpix) · [Controls](mouse/WHY.ztext)

**Read a complete guide in the guest.** `read B:|tools|README.ztext` opens the kit guide in the terminal. Space or Enter advances a page, and Q or Esc returns to the prompt. Files within the supported ext4 profile can be read across multiple physical extents. The reader checks a Ztext document before displaying its first page and accepts up to 65,536 bytes. The guest terminal displays printable ASCII text. It reports a document with unsupported glyphs before opening it. Ezero programs can stream UTF-8 data from fragmented files. The supplied test compares all 418 lines against a third file. [Interleaved Ezero streams](distributions/ezero-stream-extents.zpix) [The open guide](distributions/checked-guide.zpix)

**Watch a latch hold a bit.** Enter `latch`. Press `1` to flip the data input, `2` to toggle its enable signal, then Enter to record one tick. With enable low, changing the input leaves the output where it was. Select a tick with the arrows or mouse and press `M` to mark when the output was captured. [Recorded capture](distributions/latch-capture.zpix) · [Reviewing a mark](distributions/latch-review.zpix)

**Keep a quotation with its source.** Run `run B:|quotation.ezero` to work with a paginated manuscript. The `mark` action saves a printed page number, a line range, the quoted text and source details to a new card. The `card` action reopens it. The `check` action compares it with the current edition when that source is available. [Notebook and manuscript](distributions/quotation-notebook.zpix) · [Example commands](ezero/examples/catalogue/quotation-quick.ztext)

**Move an application and the files you choose.** The Ezero application `app-transfer` lets the sender select an installed Ezero application, its text settings and documents. On the receiving system, `inspect` checks the selected parts, then `restore` creates an installation that can run with the transfer volume disconnected. [Transfer on two systems](distributions/application-transfer.zpix) · [Pack and restore commands](ezero/examples/catalogue/app-transfer.ztext)

**Guest program disk.** The tested disk holds 203 archive members. Place 169 at the root, 15 in `guides` and 19 in `tools`, following the guide in the archive. Use `read B:|tools|README.ztext` to open that guide inside the guest and `space B:|guides` to browse the full manuals.

**Storage test observation.** One unattended UEFI x64 run reported a file error when saving the six-byte file `study.in` on ZeroFS. A cold boot recovered all four previously committed files. The new file became readable after the save was repeated. The original session ended before the ATA error report was captured. Separate tests showed that a flush failure and a write failure at the new bank header can leave the same disk contents. In the complete repeated BIOS32 and UEFI64 runs and 16 targeted cycles, the original failure did not recur. [A controlled failure](distributions/zerofs-commit.zpix) · [Transaction and recovery evidence](verification/zerofs-commit-0.42.ztext)

The fixed Drive catalogue contains 85,148 proposals in 86 documents. 296 have verified implementations, including 4 added in 0.42. 84,852 await full confirmation. Each native x64 kit has 456 files and 107 commands, including 51 compiled Ezero applications. The guest archive has 203 entries. [Catalogue](IDEAS.ztext) · [Evidence](verification/catalogue-0.42.ztext) · [Release passport](verification/release-passport-0.42.ztext)

### Version 0.43

**See your pointer on the picture you are working with.** Open a Zpix file such as `open B:|cove.zpix` and press `V`. The viewer shows your current desktop arrow over three parts of the same picture. Use `1`, `2` or `3` to select a crop and move it with the arrow keys. The percentages show the share of pointer pixels with at least 3:1 contrast against the source pixels beneath them. Press `V` or Esc to return to the picture. You can change the arrow's weight and outline in `settings pointer`. [Cove comparison](distributions/cove-comparison.zpix) · [Fine weight with Frost outline](distributions/cove-frost.zpix)

**Paint and erase at the actual point of contact.** Enter `brush` to open the drawing surface. The stamp panel shows which cells the tool changed. At full width a dab covers 21 cells. At a corner it covers eight. Switching to the eraser marks both the old and the new contact points. The canvas retains your work when reopened during the same boot. Brush has no disk save command in this release. [Brush drawing](distributions/brush-studio.zpix) · [Contact marks](distributions/brush-contact.zpix)

**Check what survived a spreadsheet exchange.** After exporting a Zero table to CSV and importing it again, run `zero-table compare-tails ORIGINAL.ztable RETURNED.ztable`. The result identifies the first row where the column count or number of empty final fields changed. Rows are counted from one. A valid match exits with 0, a difference with 1 and a damaged table with 65. The command reads both tables in full. [Table comparison](distributions/table-tails.zpix)

**Open a larger ext4 program disk.** The guest reads flat ext4 roots spanning up to eight directory blocks, including fragmented layouts. The 207-file program kit was checked in a flat root that spans two blocks. To make and edit files, the tested writable layout uses 173 root entries, 15 entries under `guides` and 19 under `tools`. Writing into a multiblock root is refused before any bytes are changed. [Directory checks](distributions/ext4-directory.zpix) · [Picture opened from the program disk](distributions/media-cove.zpix)

The fixed Drive catalogue contains 85,148 proposals in 86 documents. 300 have verified implementations, including 4 added in 0.43. 84,848 await full confirmation. Each native x64 kit has 462 files and 107 commands, including 51 compiled Ezero applications. The guest archive has 207 entries. [Catalogue](IDEAS.ztext) · [Evidence](verification/catalogue-0.43.ztext) · [Release passport](verification/release-passport-0.43.ztext)

### Version 0.44

**Find the first character that disappeared.** Run `zero-text compare-return original.ztext returned.ztext` after a text conversion. It identifies the first original occurrence missing from the returned document and prints its Unicode code point and one-based position. An inserted word or a reordered passage alone does not count as a lost occurrence. Both files are checked completely, including UTF-8, checksums and the line count in edition two. [Text comparison](distributions/text-return.zpix)

**See what stopped a compilation.** Compile a Zero file with the native Linux or Windows command. A rejected program returns 1. A source, token, variable, parser or target-output limit returns 2 and the message identifies the limit. A misspelled target returns 64 and lists its accepted names. A source file may now be up to 1,048,576 bytes. The native builder can also rebuild older source trees. [Build profiles](distributions/build-profiles.zpix) The self-hosted compiler fits its text, tokens and output in its existing workspace. Very dense input can reach its token limit before its byte limit. [Compiler in use](distributions/compiler-limits.zpix)

**Try the visible edge of a window.** Press 8 in Pointer Lab to test the white and turquoise arrow against each side and corner of a window. The image may extend beyond the window before its contact point reaches the border. The capture shows the contact, pointer outline and edge at the same time. [Window edge](distributions/window-edge.zpix) · [Window corner](distributions/window-corner.zpix)

**Print a booklet ready to fold.** In Zero OS enter `print booklet B:|fold.zpages`. For a manually fed printer, request the front and back of one numbered sheet separately. On Linux or Windows, `zero-booklet save fold.zpages shadow.zprint` creates a print stream at a new path. An eight-page booklet places pages 8 and 1 on its outer front and pages 2 and 7 on the back. Short books receive blank panels as needed. [Outer sheet](distributions/booklet-outer-sheet.zpix)

The fixed Drive catalogue contains 85,148 proposals in 86 documents. 304 have verified implementations, including 4 added in 0.44. 84,844 await full confirmation. Each native x64 kit has 472 files and 108 commands, including 51 compiled Ezero applications. The guest archive has 211 entries. [Catalogue](IDEAS.ztext) · [Evidence](verification/catalogue-0.44.ztext) · [Release passport](verification/release-passport-0.44.ztext)

The local browser covers a subset of HTML, CSS and JavaScript. Its original
font draws ASCII, Russian Cyrillic and selected combining marks. Other base
characters use a fallback glyph while retaining their UTF-8 when selected.
URL fetching, TLS, full HTML5 and ECMAScript, full CSS Flexbox and Grid,
external scripts and styles, and multimedia remain open. A site may use
Python on its server independently of the browser's implementation.

Full physical Wi-Fi support, general Btrfs/NTFS/ext4 read/write, process isolation,
SMP and broad hardware compatibility must not be inferred from plans or historical
notes. Current limitations are documented in `WORKSTATE.ztext` and module docs.

## Build and verify

From a native kit, the original builder consumes this repository and writes a
new output directory:

```console
zero-build PROJECT_DIRECTORY NEW_BUILD_DIRECTORY
```

It uses the included original compiler seed and checks its self-hosted fixed
point. The current build produces **125 artifacts in 128 stages**. It does not
invoke a foreign compiler, assembler, linker or shell. Read `tools/build.ztext`
with `zero-text` for the raw compiler entry point and full build contracts.

The implementation and distributed tests use Zero and Ezero. The native tool
manuals describe inputs, format boundaries and error conditions. Platform
checks exercise Linux x86-64 and Windows x64 through Wine. The compiler
fixed point and full output set can be checked from the source package by
rebuilding into another empty directory and comparing the files.

The 0.44 ISO and the disk extracted from Zmedia each passed three cold boots
per guest mode in QEMU, covering x86 BIOS, x86-64 BIOS, UEFI IA32 and UEFI
X64. The suite checked the shell, compilers and files across restarts. Four
additional QEMU boots used genuine VirtualBox BIOS firmware. This host lacks
the kernel device and hardened launcher required to run VirtualBox itself.
Physical hardware remains unverified. [Media tests](verification/media-0.44.ztext)
· [VirtualBox firmware test](verification/virtualbox-0.44.ztext) · [0.43 firmware test](verification/virtualbox-0.43.ztext) · [0.42 firmware test](verification/virtualbox-0.42.ztext) · [0.41 firmware test](verification/virtualbox-0.41.ztext) · [0.40 firmware test](verification/virtualbox-0.40.ztext) · [0.39 firmware test](verification/virtualbox-0.39.ztext) · [0.38 firmware test](verification/virtualbox-0.38.ztext) · [0.37 firmware test](verification/virtualbox-0.37.ztext) · [0.36 firmware test](verification/virtualbox-0.36.ztext) · [0.35 firmware test](verification/virtualbox-0.35.ztext) · [0.34 firmware test](verification/virtualbox-0.34.ztext) · [0.33 firmware test](verification/virtualbox-0.33.ztext) · [0.32 firmware test](verification/virtualbox-0.32.ztext) · [0.31 firmware test](verification/virtualbox-0.31.ztext) · [0.30 firmware test](verification/virtualbox-0.30.ztext) · [0.29 firmware test](verification/virtualbox-0.29.ztext) · [0.28 firmware test](verification/virtualbox-0.28.ztext) · [0.27 firmware test](verification/virtualbox-0.27.ztext) · [0.26 firmware test](verification/virtualbox-0.26.ztext)
· [0.25 firmware test](verification/virtualbox-0.25.ztext) · [0.24 firmware test](verification/virtualbox-0.24.ztext) · [Previous 0.23 firmware test](verification/virtualbox-0.23.ztext)

Development rules: [AGENTS.md](AGENTS.md). Detailed documentation uses the own
`.ztext` format; use `zero-text read FILE.ztext`. The Markdown README and official
license are publication metadata, not additional implementation languages.
