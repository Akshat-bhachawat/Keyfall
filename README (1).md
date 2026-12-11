# Keyfall

Falling-notes piano trainer. One file, no build step.

## Put it on GitHub Pages

1. Create a new public repository on GitHub, for example `keyfall`.
2. Upload `index.html` (and this README) to the root of the repository.
3. Open Settings, then Pages. Under "Build and deployment" choose "Deploy from a branch", pick `main` and `/ (root)`, and save.
4. After a minute the page is live at `https://YOUR-USERNAME.github.io/keyfall/`.

GitHub Pages serves over https, which the browser requires for microphone access. MIDI needs Chrome or Edge on a computer.

## Adding songs

Put `.mid` or `.midi` files in the `songs/` folder of the repository. On GitHub, open the `songs` folder, choose Add file, then Upload files, and drop your MIDI files in. After a minute or two, reload the page and they appear in the Song list. No other edit is needed on github.io addresses, because the page asks GitHub for the folder contents. On a custom domain, also list the file names in `songs/index.json`, for example `["Moonlight Sonata.mid"]`.

You can also press "Open MIDI file" to try a file from your computer without uploading it. It lasts until you reload.

Use "From bar" and "To bar" to practise one section of a long song.

How MIDI files are read: if the file has two or more tracks with notes, the first is drawn blue and the others orange. A single-track file is split by pitch around G3. Tempo changes are followed. Sustain pedal is ignored.

## Using it

- MIDI piano: press "Connect MIDI keyboard", allow access, play. Untick "Play sound from this page" if your piano makes its own sound.
- Microphone: press "Use microphone" and allow access. Keys light up when the page hears a note from the song. Check this with single notes first, then adjust Mic sensitivity. If your timing score is always early or late, adjust Mic delay.
- No keyboard: click the on-screen keys. Songs with 10 pitches or fewer also work on the computer keys.
- Start with "Wait for me" on and 50% tempo. Turn Wait off for a graded run.

## Song format

`E4` one beat, `E4:2` two beats, `G#3:1/3` a third of a beat, `C#2+C#3:4` two notes together, `R:1` a rest, `(G#3:1/3 C#4:1/3 E4:1/3)*4` repeat a group. A line of `---` starts the next hand. Edits are saved in your browser.

## Known limits

- The built-in Moonlight Sonata text covers bars 1 to 4 only and is a draft. A correct MIDI file in `songs/` is better.
- Microphone judging is approximate. It checks that the expected pitch sounds near the right time. It does not score how long you hold a note, cannot spot wrong notes, and is weakest on low bass notes. A MIDI keyboard is accurate and should be your main input.
- The microphone detector was tested only on synthetic audio, not on a real piano.
