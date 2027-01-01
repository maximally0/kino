![Kino by Paramam One](brand/banner.svg)

**Kino** is the film and motion design skill for Paramam One. Give it a product, an audience and a moment worth showing. It directs the sequence, animates the shots, scores the cut and checks the exported film.

## VEKTOR

![Selected shots from the VEKTOR campaign](examples/vektor/sequence.gif)

[Watch widescreen](examples/vektor/Paramam-One-VEKTOR.mp4) · [Watch vertical](examples/vektor/Paramam-One-VEKTOR-Vertical.mp4) · 18 seconds · 60 fps

A fictional running brand gives One a Friday deadline. Follow the blue cursor from the attached brief to the creative workspace, through approval and into a field of spinning app marks. The two cameras share one original stereo mix.

Launching a product? [Have Paramam Works produce your launch films ↗](https://paramam.works/contact/?service=kino&utm_source=github&utm_medium=referral&utm_campaign=kino)

## Direct a film

> $kino Make an 18-second launch film for our running brand. Open on the shoe. Fold the campaign poster into a launch brief, follow the cursor through approval and end on the Paramam One signature. Deliver widescreen and vertical edits with editable source.

| Department | Direction |
| --- | --- |
| [Product](references/launch.md) | Plan the reveal, frame the product and light the materials. |
| [Motion](references/motion-design.md) | Shape the rhythm with animated type, transitions and camera moves. |
| [Interface](references/directing.md) | Show a real workflow and keep its state consistent across cuts. |
| [Effects](references/effects.md) | Build and compare transitions, particles and optical treatments. |
| [Finish](references/tools.md) | Sync effects to frames, compare mixes and inspect the final export. |

## Install locally

Clone this private repository into the skills directory of the Codex environment used by One. Start a fresh session to discover `$kino`.

```sh
git clone https://github.com/maximally0/kino.git ~/.codex/skills/kino
cd ~/.codex/skills/kino
uv venv --python 3.12
uv pip install --python .venv/bin/python -r requirements.txt
.venv/bin/python -m playwright install chromium
```

Make FFmpeg and ffprobe available on PATH. Use the project workspace for generated media. Image and sound generation depend on the host's configured tools.

## Check the installation

```sh
mkdir -p work
.venv/bin/python scripts/canvas_movie.py --study palette --range 0 36 --width 640 --movie work/test.mp4
.venv/bin/python scripts/review.py examples/vektor/Paramam-One-VEKTOR.mp4 --web --strict-cadence --seconds 18 --fps 60 --html --out work/review
```

Open `work/review/index.html` for playback, timing and frame sheets. For a custom canvas film, expose `window.kino` when the URL includes `?kino=render`. See the [renderer contract](references/tools.md#export-a-canvas-by-frame).

[Skill instructions](SKILL.md) · [Tools](references/tools.md) · [License](LICENSE.txt)
