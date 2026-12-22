---
name: cloud-render
description: Use when rendering a song's video in the cloud instead of on the laptop, one song or many at once. Covers packing the song folder, render with run (your own Python, Node or HyperFrames build command on Modal), picking a machine size, fanning out up to 50 songs in one batch, waiting, the daily compute cap, marking the final and handing it to review.
---

# Cloud render

Sacred runs your song folder's own build command on a cloud machine and puts the output in the song's project. You
need no keys and no Modal account. Fifty songs can render at once, each on its own machine, so a round of finals takes
about as long as the slowest song.

## When to use it

- **Always for finals.** A final rendered in the cloud lands in the song's project with its lineage and cost, goes
  straight to Film review, and is the file Lahari sees. Never leave a final only on a laptop.
- **For any draft longer than about a minute**, and for every batch. The laptop is for snapshots and short checks.
- Not for a plain FFmpeg edit (subtitle burn, trim, loop): `render { spec }` or a document is faster and cheaper.

## 1. Pack the song folder

The command runs inside the extracted folder, so pack the folder that holds your build code:

```bash
cd productions/lahari-pop/14-yajamaana
tar --exclude renders --exclude review --exclude check --exclude .git -czf /tmp/14-yajamaana.tar.gz .
```

- Include: the code, the plan, fonts, the frames your build reads, small art. Keep it under 500 MB; under 100 MB
  uploads in seconds. Files of 25 MB or more go straight to storage (the CLI and `save` handle it).
- Do not pack big media you can fetch. The master audio, the song's music video and other Sacred assets come in
  through `assets: [{ assetId, as }]`: the machine downloads each into the folder at path `as` before the command
  runs, and lineage records them. `open { song }` gives the song's asset IDs.
- Write paths relative to the folder. The command cannot reach your laptop, and nothing outside the folder exists.
- Extra Python packages: put a `requirements.txt` in the folder. Extra npm packages: a `package.json`. They install
  before the command runs and are cached by the file's hash, so only the first run of a new list pays for it.

Upload it into the song's project:

```
save { projectId, file: { name: "14-yajamaana.tar.gz", size, sha256 }, kind: "composition_bundle" }
```

The reply is a PUT URL and the exact follow-up `save`. With the CLI, `sacred save` does both. Keep the `uploadId`.

## 2. Render

```
render {
  projectId,
  bundle: { uploadId },
  run: { command: ["python3", "code/build.py", "final", "1920x1080"], output: "renders/final.mp4", size: "large" },
  assets: [{ assetId: "<master audio asset>", as: "song/master.flac" }],
  final: true,
  label: "Yajamaana lyric video (final)",
  idempotencyKey: "yajamaana-final-v6",
  wait: false
}
```

- `command` is the program and its arguments, run without a shell: no pipes, `&&` or `cd`. For several steps write
  a small script in the folder (`code/render_all.sh`) and run `["bash", "code/render_all.sh"]`.
- `output` is the one file the command writes, relative to the folder: `.mp4`, `.mov`, `.webm`, `.m4a`, `.mp3`,
  `.wav`, `.png` or `.jpg`. It becomes the project asset. If it is missing when the command ends, the run fails and
  the log says so.
- `final: true` (videos only) marks it as the song's final main video; the previous final loses the mark.
- Lahari Pop: render a final only when `open { song }` shows `proofread`, from SRTs and word timings fetched after that date.
- `timeoutMin` (default 60, up to 100) stops a stuck command.
- The machine has Python 3.11 with opencv, numpy, pillow, scipy, scikit-image and fonttools; Node 22; HyperFrames
  (`hyperframes render ...` is on the path); Chromium; FFmpeg; Noto Sans and Serif in Kannada, Telugu, Tamil,
  Malayalam and Devanagari. No keys, no Sacred access from inside: the command only builds the file.

`render` with `wait: true` waits up to the client limit, then returns `next: { verb: "wait", ... }`. A full-length
song takes minutes, so use `wait: false` and come back.

## 3. Pick a size

| size | cores / memory | per minute | per hour | use for |
|---|---|---|---|---|
| small | 2 / 4 GB | $0.002 | $0.13 | checks, stills, short drafts |
| medium (default) | 4 / 8 GB | $0.004 | $0.25 | most drafts, a Short |
| large | 8 / 16 GB | $0.008 | $0.51 | full-length finals, HyperFrames with many workers |
| xl | 16 / 32 GB | $0.017 | $1.01 | heavy per-frame painting, 4K |
| + `gpu: "L4"` | adds one NVIDIA L4 | +$0.013 | +$0.80 | only WebGL, 3D or GPU encoders; Python and FFmpeg do not use it |

A machine is only as fast as your code lets it be: use all the cores (a process pool over frames, or HyperFrames
`--workers`). A single-threaded script gains nothing past `medium`. Quote first if unsure:
`render { ..., dryRun: true, durationSec: 900 }` returns `compute.usdPerMinute` and `compute.estimateUsd`.

## 4. Many songs at once

One `batch` submits up to 50 renders. Each item names its own song project:

```
batch {
  projectId: "<any one of the projects>",
  idempotencyKey: "round-2-finals-v1",
  items: [
    { verb: "render", input: { projectId: "<song A project>", bundle: { uploadId: "<A>" }, run: {...}, final: true } },
    { verb: "render", input: { projectId: "<song B project>", bundle: { uploadId: "<B>" }, run: {...}, final: true } }
  ]
}
```

- Upload every song's folder first, then submit one batch. Pilot one song first when the build is new.
- The batch returns one `runId` per item and `next: { verb: "wait", input: { projectId, runs: [{ projectId, runId }] } }`.
  Call that `wait`, and call it again with the `pending` list until nothing is pending.
- Retries: send the same `idempotencyKey` with the same items in the same order. Each item's run comes back as it
  is; nothing renders twice. Change the key only for new work (a new version).

## 5. Wait, check, never resubmit blindly

- `wait { projectId, runId }` (one), `wait { projectId, runIds }` (one project) or `wait { projectId, runs }` (many
  projects). Each finished run gives `assetId` and a 15-minute `downloadUrl`.
- `fetch` the output and look at it before anything else: first and last seconds, the busiest part, a few lines.
- A failed run carries `logTail`, the last lines of your command's output. Fix the folder, upload it again (a new
  `uploadId`) and render with a new key.
- If a render call errored or timed out, its outcome is unknown: `wait` on the returned run, or open it with
  `open { job: runId }`. Never send the same render again with a new key just because you did not see the answer.

## 6. The daily cap

Each workspace spends at most a set amount of cloud compute per UTC day ($300 unless the owner changed it). Every
run counts, failed runs included, at measured seconds times the size's rate. Over the cap, new renders are refused
with today's spend and the cap in the message; running ones finish. Do not split work across workspaces to get
around it: tell the human and wait for tomorrow or a higher cap.

## 7. Hand off to review

With `final: true` the video is the song's final. Then:

```
ask { projectId, assetIds: ["<final assetId>"], question: "Yajamaana final for review", idempotencyKey: "yajamaana-final-v6-review" }
```

Lahari reviews it in Film review in Sacred Home. Their notes come back to you through
`find { in: "feedback", projectId }` (each with its moment and screen area) and `wait { projectId, reviewId }`.
Fix, render the next version with `final: true` and a new key, `ask` again, and `reply` to each note with the new asset.

## Worked example: a full-length lyric video built by Python

Song folder `productions/lahari-pop/15-mutthu-nudi` builds with `python3 code/build.py v1 1920x1080`, writing
`renders/v1.mp4`, and reads the master from `song/master.flac`.

1. `open { song: "Mutthu Nudi", workspaceId: "lahari-pop" }` gives the project and the master audio asset ID.
2. Pack without `song/`, `renders/` or `review/`, and `save` the `.tar.gz` into the project as a `composition_bundle`.
3. Draft first, cheaply: `render { projectId, bundle, run: { command: ["python3","code/build.py","v1","1280x720"],
   output: "renders/v1.mp4", size: "medium" }, assets: [{ assetId: master, as: "song/master.flac" }],
   idempotencyKey: "mutthu-nudi-draft-v1", wait: false }`.
4. `wait` on the run, `fetch`, look. Show the human.
5. On their go: the same call with `["python3","code/build.py","final","1920x1080"]`, `output: "renders/final.mp4"`,
   `size: "large"`, `final: true`, a new key. Then `ask` for review.

## Worked example: a HyperFrames Short

A Short folder with `index.html` at its root, built from a template.

1. `npx hyperframes check` and a few snapshots on the laptop, as usual.
2. `save` the folder as a `.tar.gz` into the song's project.
3. `render { projectId, bundle, run: { command: ["hyperframes","render",".","--output","out/short-1.mp4","--workers","6"],
   output: "out/short-1.mp4", size: "large" }, assets: [{ assetId: master, as: "audio/song.wav" }],
   template: { name: "kinetic-hook", version: "1" }, idempotencyKey: "yajamaana-short-1-v1" }`.
   (`render { composition: { bundle } }` also works for a plain HyperFrames folder; `run` lets you pick the size and
   run your own steps around it.)
4. Three Shorts for one song, or Shorts for ten songs, are one `batch` with one item each.
