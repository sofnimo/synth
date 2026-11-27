# Techno Function Synth

Browser techno synth. Every sound is generated in code with the Web Audio API. No samples, no build step, no dependencies.

## Run

Open `index.html` in a browser, or serve the folder:

    npx serve .

## Use

- Click the graph to add or remove hits. One bar, 16 steps.
- Acid: the graph sets its rhythm only (one row). Click a note again for accent, again for slide, again to remove.
- Pick a voice to see its formula and sliders.
- Scenes: one, two, three and four. Hover a scene for its key and scale.
- Parts: under the voice buttons, the **part** row swaps the selected voice's pattern (kick, bass, clap, hat, open or acid) in the scene on screen for the same voice from one of the four scenes as first written, or from 11 genre styles: 150, detroit, berlin, minimal, dub, acid, hard, industrial, hypnotic, electro, ambient. The parts it matches are underlined. Acid parts are scale steps, so they play in the scene's own key and scale.
- One tempo for the whole song: the tempo slider moves every scene at once, so a sequence never changes speed. Each scene has its own swing, key and scale; the swing slider and the 1–5 keys change the scene on screen, and in a sequence every bar plays at its own scene's swing, key and scale.
- Swing: 50% is straight, 66% a triplet feel. It pushes every second 16th late by `(swing − 50%)·2·step`.
- With no keys held, the acid plays the scene's own line in its key (one to four sit on the root; a genre's acid part brings its melody) and the bass plays the root.
- Acid synth: with acid selected, pick 303, FM bell, pluck, stab, supersaw or square. Every synth plays one note at a time, so several held keys make a sequence (below); chords are their own layer.
- Chord layer: the **chord** voice is a layer like the others, with its own lane on the graph (click to add or remove hits) and its own part row. On each hit it plays a four-note chord from the scale in force (stacked thirds: scale steps n, n+2, n+4, n+6, voiced around G3), through a closing filter and into the echo. The chords follow the notes: with nothing held they sit on the scene's root; while keys are held or locked, each chord hit takes the next held key in the note order picked on Z–N (as played for the riff), so holding D, F and A in G dorian steps through Dm7, Fmaj7 and Am7. Sliders: cutoff, decay, echo, level.
- Everything saves itself in the browser and comes back after a reload: patterns, sounds, the acid synth, mutes, the tempo, each scene's swing and scale, and the sequence. Held and locked keys, loops and the vocoder's lines are left out.
- The round button plays and stops. (Space does not: it locks keys, see below.)
- Sequence: drag the graph up into the white bar at the top to add it to the sequence. Add it as many times as you like, and mix scenes. The sequence plays left to right, one bar per graph, on repeat. Each graph in the bar is the colour of its scene (one, two, three, four, shown by the swatches next to their names).
- Click a graph in the bar to edit that scene; every graph of that colour has a ring. Drag one sideways to move it, or off the bar to remove it. A `+` adds the scene you are editing at that spot. With a tile focused, Delete removes it and Shift + arrows move it.
- Double-click a graph in the bar to loop it, so you can focus on it: it gets a purple ring and a loop badge on its top-right corner, the other graphs dim, and from the next bar only that one plays, over and over. Double-click it again to let go; the sequence carries on from the graph after it. Removing a looped graph ends the loop.
- While the sequence plays, the big graph's dot takes the colour of the scene you are hearing. **loop one** (it names the scene you are editing) plays only that scene; click it again to go back to the sequence from the top.
- The keyboard plays the notes: hold a lit letter key and the acid and bass play that note instead; let go and they come back to the scene's root (G for one to four). The letters are laid out like a piano: A S D F G H J K L are the white notes (C D E F G A B C D), W E T Y U O P the sharps. The keycaps under the sliders show the map and can be clicked or touched too.
- Hold several keys and the acid plays them one per note, on the pattern's own rhythm, in the note order you pick on the bottom row, like GarageBand's arpeggiator: **Z** up, **X** down, **C** up and down (top and bottom notes repeat), **V** outside in (highest, lowest, next highest, ...), **B** random (never the same note twice running), **N** as played, **M** riff (a two-bar riff: the first key you press is home and starts most beats, the second answers it, beat 4 turns around; the same keys in the same order always give the same riff). **6 7 8 9** set the octave range, 1 to 4: with more than one, the order runs on through the octaves above before it starts again (a single held key then climbs its own octaves). The order and range stay pushed in until you pick another; new keys start the order from the top. They apply to every acid synth, and the chord layer steps through the held keys in the same order.
- How the notes work: with no keys held the acid plays the line written in the scene (the graph). While keys are held or locked, they take over its notes; the written rhythm, accents and slides stay. Let go (or unlock) and the written line comes back. **+** (the =/+ key) writes what the held keys are playing into the scene's acid line, one note per acid step, so it stays after you let go; an empty acid line takes the steps the held notes play on. Notes below the scene's root are written an octave up, since the acid lane spans one octave. **−** puts back the line from before the last write.
- The keys being played carry a dot: red when it is one note, and a colour each (blue, yellow, green, purple, ...) when several make a melody. The note sounding now has the bigger dot. The readout above the keyboard lists the same notes with the same colours.
- 1 to 5 pick the scene's scale, on its root: phrygian, minor, dorian, harmonic minor, pentatonic. Only the letter keys whose notes are in that scale stay lit; the rest go faint and do nothing. A locked note that isn't in the scale of the scene playing sits out until a scene that has it comes round.
- Hold keys and tap space to lock them in, so the note (or melody) stays after you let go. Holding other keys plays over the lock; letting go drops back into it. Tap space with nothing held (or hold the root and tap it) to unlock and come home. Changing scale drops locked notes that aren't in the new one.
- Vocoder: type words into the box to the right of the keyboard and press enter. A neural voice (Kokoro, running in the browser) speaks the line, and its speech plays a 24-band vocoder whose sound is the synth: saws on the song's note, its fifth and an octave down (held keys move it, like the bass). So the words come out as the synth, in key. The line starts on a bar line and loops in whole bars at the song's tempo; one that runs a little over a bar line is sped up (at most 15%) to fit. The word being spoken lights up.
- The first time the box gets the cursor, the voice downloads (about 92 MB, from Hugging Face; the label shows the progress), then loads from the browser's cache in about a second. Serve the folder (`npx serve .`) rather than opening the file, or the cache can't keep it. A new line takes a few seconds to be spoken (its bubble is dashed meanwhile); the line before it keeps looping until then, and the new one comes in on the next bar line. A line said before comes back at once. If the voice can't load (offline), the older formant robot sings instead, one syllable per eighth note, and the label says "(robot)".
- Earlier lines stay in the box: click one to loop it instead, click the one looping to silence it. While the box has the cursor, letters are words, not notes; press Escape (or click elsewhere) to play the keyboard again.

## Visuals screen

Start `node ../visuals/server.js` and click **screen**. The synth links to it on its own (the button goes solid when linked) and streams its pattern, formula, playhead, spectrum and every hit ahead of time, so the screen lands on the beat. See `../visuals/README.md`. To point at another machine: `index.html?visuals=192.168.1.20:5180`.

## Key map

    W  E     T  Y  U     O  P        C♯ D♯    F♯ G♯ A♯    C♯ D♯
   A  S  D  F  G  H  J  K  L        C  D  E  F  G  A  B  C  D
                                   -7 -5 -3 -2  0 +2 +4 +5 +7  semitones from G

## Code map (all in index.html)

- `SCALES` `mode` `rootK` `inScale` - the five scales and the root in force, which decide the letter keys that can be played
- `KEYMAP` - letter to semitones from G
- `ARPS` `arpNote` - the note orders on Z-N (GarageBand's: up, down, up and down, outside in, random, as played) over `octR` octaves; M uses `riff`
- `writeLine` `undoLine` - + and −: the held keys' sequence into the acid line (as scale steps of the scene on screen), and back
- `GENRES` `ORIG` `renderParts` - the genre styles and the four scenes as written, as a library of parts per voice
- `riff` - turns the held keys and the pattern's rhythm into the two-bar sequence (seeded by the keys, so it repeats)
- `seq` `arp` `retune` `setMode` `space` `showKey` - held/locked keys, the note for each step, instant moves, scale change, the lock, and the keycap display (which follows the note being heard)
- `N.tr` `N.tb` - constant signals in cents feeding the detune of the acid and of every bass note; both sit on G and the held keys move them (the acid's includes the riff's octave jumps, the bass's does not)
- `DEF` - parameters and ranges per voice
- `SCENES` - patterns, colours, swing, key (`root`, semitones from G) and scale (`mode`) per scene; `bpm` - the song's one tempo (`setBpm`); `swing` - the scene being heard's, set by the clock every step
- `useKey` `heard` `home` `lineNote` `degK` - the key and scale in force follow the scene being heard; with no keys held the acid plays the scene's line
- `initAudio` - master bus, sidechain duck, delay, reverb, rumble chain, acid voice
- `kick` `bass` `clap` `hat` `acid` - one function per voice; `polyNote` `SYNTHS` - the acid's other synths, one fresh voice per note, one note at a time
- `chordHit` `chordRoot` `chordKs` `CHORDS` - the chord layer: its hits per scene, the held note each chord is built on, the chord's notes
- `swing` - the one swing, applied in `tick`; `save` `load` - the autosave (its own storage key, every value checked on load)
- `tick` - lookahead scheduler (25 ms timer, 100 ms window on the audio clock). At each bar it asks `nextTile` which scene to play
- `cursor` - the queued step the speakers are on now, with its scene and tile
- `plot` - draws one scene's pattern into any box; `draw` uses it for the big graph and playhead, `mini` for the small graphs
- `loopT` - the tile looped by double-click; `nextTile` returns it every bar while it is set
- `song` `renderSong` `songUI` `drawSong` - the sequence bar: tiles `{id, s}` that point at a scene, so editing a scene changes every tile of it
- `liftTile` `hover` `drop` - dragging the graph or a tile into, along, or off the bar
- `FORM` - formula text per voice
- `sounds` `lyric` `LEX` - the vocoder's spelling to sound: a few English rules and a short word list (add a word to `LEX` to fix how it is said); `lyric` lays a line out as eighth-note slots in whole bars
- `ttsLoad` `clip` `trim` - the neural voice: kokoro-js 1.2.1 (`KOKORO`, voice `VOICE`, 8-bit model) in a Web Worker so it never stalls the clock; `clip` asks for one line at a time and keeps each spoken line, `trim` cuts its silence and sets its level
- `vocoder` `VEQ` `say` `hush` `fit` - the 24-band channel vocoder (speech bands' loudness opens the same bands of a saw carrier on the song's note), its per-band gain measured so its tone matches the speech, playing and stopping a clip, and fitting a line to whole bars
- `voice` `vpend` - which line loops; a new one waits in `vpend` while it is spoken and the old one plays on
- `initVox` `speak` `sing` - `sing` is called by the clock every step and starts the line on a bar line; `initVox` `speak` are the fallback formant robot: two saws through three formant band-passes plus band-passed noise, one syllable at a time
- `link` `cue` and the 16 ms timer at the end - the visuals link: state when it changes, `cue` sends each step's hits with how far ahead they sound, the timer sends playhead and four spectrum bands from `N.an`

## The sounds

From the research in `docs/RESEARCH.md` (circuit analyses, genre tables and about 50 sources):

- Kick: `y = tanh(k·sin 2π∫f dt)·e^(−5t/d)`, the pitch dropping fast from 6× to its base, which stays on 49 Hz, the song's G.
- Hats: six square waves at the TR-808 frequencies 205.3, 304.4, 369.6, 522.7, 540 and 800 Hz, bandpassed at the tone and at 3.44 kHz. A closed hat cuts off a ringing open hat.
- Clap: four noise bursts 11 ms apart plus a tail, through a 1.1 kHz bandpass, as in the 909 circuit.
- Rumble: the kick through a reverb, a 48 dB lowpass, distortion and another 48 dB lowpass.
- 303 accents force a 0.2 s filter decay and stack when they come back to back.

## References

- Research behind the sounds: `docs/RESEARCH.md`
- Kick, snare, hat recipes: https://dev.to/sendotltd/sample-free-drum-synthesis-in-web-audio-building-kick-snare-and-hi-hat-from-oscillators-in-60-2c0k
- 303 signal chain, accent, slide: https://tnn1t1s.github.io/day-303/about.html
- Rumble kick technique: https://www.attackmagazine.com/technique/beat-dissected/dark-techno-rumble/
- Scheduling: https://web.dev/articles/audio-scheduling
