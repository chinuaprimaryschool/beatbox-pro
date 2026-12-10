# BEATBOX PRO – AI Music Studio

A music studio that runs in your browser. Record your voice, beatbox, guitar and claps as separate tracks, add beats and instruments, mix, and export your song. Created by **Laban Chishala**.

## How to run
1. Open `index.html` in a modern browser (Chrome, Edge, Firefox or Safari), or use the GitHub Pages link for this repository.
2. Allow microphone access when asked.
3. Use headphones when recording over playing tracks, to avoid feedback.

## Quick start
1. Open **Recording Studio** and press the red **REC** button. Make a sound, then press **STOP**.
2. Press **REC** again and record the next layer (guitar, claps, vocals, bass).
3. Press **PLAY** to hear every layer together.
4. Open **Export** to save your song as MP3 or WAV.

## Features
- **Multitrack recording:** every recording is its own track with mute, solo, loop, duplicate, redo and delete, plus volume, pan and trim.
- **Per-track Play and Edit:** each track has its own ▶ Play button (plays that track alone) and ✏️ Edit button (opens the editor on that track).
- **Editor:** set a selection, then cut, split, copy, paste, reverse, silence, make louder or fade, with undo and redo.
- **Tempo buttons everywhere:** −5, −1, +1, +5 and Tap tempo in every music section, plus a tempo control in the bottom bar (40–220 BPM).
- **Beat Maker:** drum pads, a 16-step sequencer, and bounce to a track.
- **Music styles:** Hip-hop, Afrobeat, Amapiano, Zambian Kalindula, Gospel, R&B, Reggae, Dancehall, Zambian traditional, Pop, Worship, EDM, **Rumba**, **SDA Church / Choir & Chorale / Soloist** and **NAC (New Apostolic Church) Church / Choir & Chorale / Soloist**.
- **Instruments:** piano, keyboard, bass, guitar, African drums, acoustic drums, synthesizer, traditional percussion, strings, organ, marimba, kalimba, harp, flute, brass and choir. The piano is labelled C1 to C7 with long-press sustain.
- **Melody Maker:** many melody types, including SDA hymn, NAC chorale, Soloist ballad and Rumba guitar.
- **Jam Station and Mouth Studio:** bass, chord and melody loops over the drums; voice layers, hum to instrument, beatbox to drums.
- **Mixer, effects and DJ:** channel-strip mixer, reverb, echo, distortion, EQ, pitch, compression, fades, F999 soundcard panel, amplifier and two DJ decks.
- **AI Assistant:** detects tempo and key, suggests drum patterns, basslines, harmonies and arrangements. Suggestions are optional and can be undone.
- **My Projects:** save projects, **Edit** (open) them, and **Rename** them from the list.
- **Export:** full mixdown or each track, as MP3 or WAV.

## Notes
- Projects are saved in your browser on your device (IndexedDB), not in this repository. Clearing browser data deletes them.
- MP3 export loads the lamejs encoder from cdnjs, so it needs an internet connection.
- Changing the tempo changes the sequencer, metronome and new beats. Recorded audio is not time-stretched when the BPM changes.
- Press **ENTER** to add what you play into the running music, and **SAVE** to keep the project.
