<img width="2218" height="1132" alt="Screenshot 2026-12-26 214227" src="https://github.com/user-attachments/assets/4f859496-098e-49e0-a314-f8c28a0606eb" />
# My own audio visualizer

A tiny browser-based audio visualizer, built as a single `index.html` file while following the Hack Club audio visualizer tutorial (.

## How to use

1. Open `index.html` in your browser (double-click it, or drag it into a tab).
2. Click **Choose File** and pick an audio file (`.mp3`, `.wav`, `.ogg`, `.m4a`, `.flac`, etc.).
3. Press **Play** on the audio controls.

The bars react to the music in real time. 

## What it does

- 128 frequency bars (`fftSize = 256`) with smooth motion (`smoothingTimeConstant = 0.8`)
- Mirror-symmetric bars centred vertically on the canvas
- Colours cycle cyan → blue → purple → pink, with brightness following the amplitude of each frequency
- Bass frequencies are boosted, treble bars are shorter
- Semi-transparent trail fade gives the bars a soft motion-blur look
- Dark rounded canvas styling

## Files

- `index.html` — the whole project (HTML, a little CSS, and the audio/visualizer script)

## Built with

My brain, Hackclub tutorial, and a lot of time (js,html,css)
