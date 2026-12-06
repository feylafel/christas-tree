# ASCII Christmas Tree & Split-Screen Reel Generator (Single-File Edition)

All-in-one Python script ([christmas_tree.py](christmas_tree.py)) combining an interactive 3D ASCII Christmas tree window (`pygame` + `numpy` + `opencv`), a synthesized soundtrack, and a vertical 9:16 split-screen MP4 reel exporter (`1080×1920` at 30 fps) with scrolling syntax-highlighted source code.

## Features

- **3D point-cloud ASCII tree**
  - 25 whorls of drooping pine branches, snow on the tips, and a dark inner cone so the middle does not show through.
  - Textured bark trunk, a 3.6-turn gold streamer, and 34 red, gold, and silver baubles.
  - 140 colored bulbs on a second spiral: red, amber, blue, pink, and warm white. A dim bulb is `o`, a lit one is `O`, and a fully lit one is `@`. The gold streamer uses `o`, `O`, and `0`.
  - 6 wrapped gift boxes with crossed ribbons and bows around the base.
  - A 5-pointed star with 8 rays and a gold halo. It lights at `t = 11.8s`.
  - Starry sky, falling snow, a ground grid, a soft glow, and the greeting `M E R R Y   C H R I S T M A S`.
  - A left click sends a firework to that spot and briefly brightens the streamer and the bulbs.
- **Sound**
  - Default theme is Jingle Bells (public-domain melody, synthesized, about 53 seconds). It repeats. The tree stays up and keeps turning. It does not grow again unless you pass `--loop`.
  - `--theme last_christmas` is an original 80s-style sketch in D major at 108 BPM. `--theme traditional` is a music-box carol.
  - `--audio` plays your own file instead, with `--audio-start` to skip into it.
- **9:16 reel (`--export`)**
  - Top half: the tree.
  - Bottom half: `christmas_tree.py` scrolling in time with the animation (`H.264` + `AAC`).

## Setup

Open PowerShell in this folder, then run these three commands in order. The first makes a private Python environment named `.venv` (a copy of Python plus the packages for this project only). The second turns that environment on. The third installs the packages listed in `requirements.txt`.

```powershell
python -m venv .venv
.\.venv\Scripts\activate
pip install -r requirements.txt
```

When the environment is on, the prompt starts with `(.venv)`.

## Usage

### 1. Run the window, with music

```powershell
python christmas_tree.py
```

Other built-in songs (they don't sound as good and I may or may not make it any better:

```powershell
python christmas_tree.py --theme last_christmas
python christmas_tree.py --theme traditional
```

Your own track, starting 18 seconds into the file:

```powershell
python christmas_tree.py --audio path\to\song.mp3 --audio-start 18.0
```

Controls:

- Left click: firework, and the streamer and bulbs flare
- `Space`: pause or resume the picture and the music
- `R`: start the grow again and clear fireworks
- `Left` / `Right`: jump backward or forward 1 second
- `S`: save a screenshot into `output/`
- `Esc` or `Q`: quit

`--loop` makes the grow and the song start over when the 26-second grow clock ends. Without it, the finished tree keeps turning. Jingle Bells keeps playing either way.

### 2. Export a vertical reel

```powershell
python christmas_tree.py --export output/christmas_tree_reel.mp4
```

Options:

- `--export [MP4]`: write a 9:16 reel. If you omit the path, it uses `output/christmas_tree_reel.mp4`.
- `--res 1080p|720p`: `1080×1920` or `720×1280`. Default is `1080p`.
- `--fps 30`: frames per second. Default is `30`.
- `--duration 26`: length of the reel in seconds. Default is `26`.
- `--author "@your.handle"`: signature in the bottom-left. Default is blank.
- `--message "M E R R Y   C H R I S T M A S"`: the greeting along the bottom.
- `--audio path/to/song.mp3`: your own music or video file (`.mp3`, `.m4a`, `.wav`, `.mp4`).
- `--audio-start 0.0`: how many seconds to skip into `--audio`.
- `--theme jingle|last_christmas|traditional`: built-in song. Default is `jingle`.
- `--no-audio`: silence in the window, or a silent reel.
- `--loop`: in the window, restart the grow when the clock passes 26 seconds.
- `--no-loop`: keep the finished tree turning. This is already the default, and it cancels `--loop` if you pass both.
