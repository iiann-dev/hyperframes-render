# hyperframes-render

Heavy HyperFrames renders run on GitHub Actions, not on the laptop.
The laptop authors, checks and reviews. GitHub renders and hands back the file.

## Why this repo exists

HyperFrames has no Remotion-Lambda equivalent. There is no official GitHub Action and the docs
do not cover CI at all. What they do say is that the CLI is the path for "local or CI", so this
repo is the CI half: a workflow that installs the render browser, checks the composition, renders
it, probes the file and uploads it as an artifact.

## Layout

```
.github/workflows/render.yml   the only workflow
projects/<name>/               one HyperFrames project per folder
  index.html                   root composition
  compositions/                scenes, one per sub-composition
  assets/                      media and fonts
  hyperframes.json             registry and paths
```

## Run a render

Actions -> Render -> Run workflow:

- `project`: folder under `projects/`, for example `demo`
- `mode`: `draft` (quality `draft`, fast, for review) or `final` (quality `delivery` plus `--strict-all`, which fails on lint warnings too)
- `format`: `mp4`, `webm`, `gif` or `png-sequence`
- `fps`: `30` by default, accepts rationals such as `30000/1001`
- `start` / `end`: optional slice in seconds, audio included

Artifacts are kept for 3 days. Download with:

```
gh run download --repo iiann-dev/hyperframes-render --name demo-final-mp4 --dir out
```

## Local loop

Cheap and safe to run locally, because it does not render:

```
cd projects/demo
npx hyperframes@0.10.15 check
npx hyperframes@0.10.15 snapshot --at 1,5,9   # optional frame check
npx hyperframes@0.10.15 preview               # browser editor
```

Render locally only for a quick sanity check of one short scene. Anything long goes to Actions.

## Runner facts

- `ubuntu-latest` ships Node and FFmpeg, so the workflow only adds Node 22 and the render browser.
- Private repo runner: 2 vCPU / 8 GB, billed at $0.006 per minute, 2,000 free minutes a month on the Free plan.
- `chrome-headless-shell` is about 150 MB and cached on `~/.cache/hyperframes`, so only the first run downloads it.
- Renders run serially in one runner. There is no frame-level fan-out like Remotion Lambda, so a
  long film is limited by single-machine speed. Use `--start` / `--end` to render a long film in slices.
- Job timeout is 90 minutes. GitHub's hard cap is 6 hours.

## Rules

- Never commit `out/`, `.hyperframes/` or `node_modules/`.
- No secrets in this repo. Nothing here needs one; audio and media are committed files.
- Pin `HF_VERSION` in the workflow. An unpinned renderer is not reproducible.
- A render that fails `check` is not "almost done". Fix the composition first.
