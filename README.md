# ZEGO: Large-Scale Egocentric Human Manipulation Video Curation from Unconstrained Web Videos

[![arXiv](https://img.shields.io/badge/arXiv-2611.37282-b31b1b.svg)](https://arxiv.org/abs/2611.37282) [![ZEGO-Core](https://img.shields.io/badge/ZEGO--Core-39%2C400_h-0f766e.svg)](#corpus-statistics) [![ZEGO-Clean](https://img.shields.io/badge/ZEGO--Clean-21%2C019_h-15803d.svg)](#corpus-statistics)

**English** &nbsp;|&nbsp; [中文说明](./README_zh.md) &nbsp;|&nbsp; [Paper (arXiv)](https://arxiv.org/abs/2611.37282) &nbsp;|&nbsp; [Hugging Face](https://huggingface.co/datasets/zatt-ai/ZEGO) &nbsp;|&nbsp; [Sample JSONs (`./example/`)](./example/)

**Qiushen Pan, Haoming Zhao, Chen Lin, Song Ran, Ruicheng Zhong\***  
[Zetta Tech ↗](https://zego.zatt.ai/)  
\*Corresponding Author: `contact@zatt.ai`

![ZEGO Showcase — Hardware & Craft](./assets/zego_strip_1_dark.gif)
![ZEGO Showcase — Kitchen & Paper](./assets/zego_strip_2_warm.gif)
![ZEGO Showcase — Studio & Textiles](./assets/zego_strip_3_cool.gif)

*Sample verified Creative Commons (`CC-BY`) clips from **ZEGO-Clean** across hardware repair, culinary & craft manipulation, and studio fabrication, visualized with 21-keypoint hand pose skeletons and structured `action · tool` + viewpoint (`1st-person` / `overhead`) labels.*

---

## Dataset Summary

**ZEGO** is a large-scale egocentric human manipulation dataset curated from open web videos for embodied representation learning, Vision-Language-Action (VLA) policy pretraining, and physical video world modeling.

Distilled through a three-stage physical-to-semantic cascade—starting from **\~230M** candidate videos surfaced across **\~900K** multilingual task queries, narrowed via sparse preview voting (\~4% admission into **6.66M** deduplicated full streams / **2.07M hours**), 1 Hz heterogeneous 2D hand perception fusion with palm-scale-normalized kinematic trimming (**314.5K hours** of dynamic candidates at **89.71%** unified first-person precision), and multimodal large-model verification—the **ZEGO-Core** corpus comprises **5,117,314** cut-free, high-definition (≥ 1080p) manipulation clips totaling **39,400.16 hours** across **686,914** unique source videos. For overlay-sensitive video generation and world-action models, we additionally define **ZEGO-Clean**, a **2,583,138-clip (21,018.85-hour)** single-view subset verified to be free of corner watermarks and hardcoded subtitles (\~0.54% net end-to-end yield), backed by an industrial curation pipeline sustaining **40,000 hours/day** of verified **ZEGO-Clean** production capacity.

> [!IMPORTANT]
> **Distribution Format & Per-Video Segment Selection Notes:**
> 1. **Metadata & Annotations Only (No Raw Video Files Hosted):** **This repository does NOT host or redistribute `.mp4` video files**. Instead, for every `<clip_id>`, we release the exact origin platform (`source_platform`), source video ID (`source_video_id`), microsecond cut boundaries (`source_interval_us`), and target encoding specs (`.meta.json`), alongside 1 Hz hand/face perception records (`.hands.json`) and structured English + visual-overlay annotations (`.annotation.json`), so researchers can deterministically trim clips from the original platform streams.
> 2. **Selective Segment Inclusion & Rolling Release Snapshots (`_segNNN`):** A single long source video (`source_video_id`) may be sliced into dozens or over a hundred raw candidate segments (`seg001`, `seg002`, …) during front-end shot and kinematic partitioning, out of which **only a subset of qualified or sampled segments may be included in a public release** (for example, `ytb_a75GjPVmRi0_seg048` may be present without `seg001`–`seg047`). Therefore, `_segNNN` and `segment_index` reflect the segment's original index in the parent stream rather than contiguous `1..K` numbering, and **the presence of a source video in the release does not mean all segments cut from that video are included**. In addition, repository snapshots are published in rolling waves, so the exact clip count in a given release archive may represent a subset of the full corpus statistics reported in the paper.

---

## Key Highlights

- **Scale & Real-World Diversity:** **39,400.16 hours** (**5.12M** non-overlapping clips from **686,914** independent source videos)—exceeding dedicated wearable manipulation benchmarks such as Ego4D (10.7×) and EgoDex (47.5×) in continuous manipulation duration while spanning open-world kitchens, workshops, electronics benches, gardens, and craft tables.
- **Strict Visual & Kinematic Quality:** **100%** target short-side ≥ 1080p (`1920×1080`: 85.99%, `3840×2160` 4K: 9.25%, `2560×1440` 2K: 1.83%), cut-free intervals > 10.0 s (median **19.00 s**, mean **27.72 s**, P90 = **52.00 s**; **388,959** long-horizon clips ≥ 60 s), verified monotonic PTS, ≥ 24 fps, and anti-duplication motion checks.
- **Unified First-Person Viewpoint:** Includes wearable head/chest-mounted egocentric views (`first_person`) and close-range unobstructed torso-aligned top-down workbench mounts (`overhead`), while strictly excluding all third-person spectator angles, multi-view split-screen composites, virtual/CG scenes, vehicle driving, and empty-handed conversational gestures.
- **Dual-Branch 1 Hz Hand & Face Perception Logs:** Every clip includes 1 Hz (`1fps`) frame-level outputs from both cascaded palm-landmark regression (`mediapipe`) and single-stage full-frame 2D hand detection (`wilor`), plus in-frame `face` detections and `operation` viewpoint states (+30.7% to +238.5% continuous episode yield over single detectors in controlled ablations).
- **Open-Vocabulary English Semantics & 40,000 h/day Clean Capacity:** Chronological single-sentence English captions (mean **16.1 words**) paired with **401,576** unique action phrases, **404,440** manipulated object expressions (99.92% coverage), and **21,124** external tool types (**61.23%** bare-hand dexterous manipulation, **38.77%** tool-assisted manipulation), plus explicit boolean flags for watermarks and hardcoded subtitles (**ZEGO-Clean**: **21,018.85 hours** released; **40,000 hours/day** sustained **ZEGO-Clean** production capacity).

---

## Corpus Statistics

| Dataset Tier / Subset | Unique Clips | Source Videos | Total Duration (h) | Mean Clip Length (s) |
| :--- | ---: | ---: | ---: | ---: |
| Multimodal-evaluated candidate pool (incl. 3rd-person) | 5,698,502 | 820,454 | 43,620.04 | 27.56 |
| Unified 1st-person pool (`first_person` + `overhead`) | 5,323,702 | 717,236 | 40,957.60 | 27.70 |
| **ZEGO-Core (single-view manipulation)** | **5,117,314** | **686,914** | **39,400.16** | **27.72** |
| Overlay-annotated unified 1st-person set | 3,291,270 | 621,408 | 26,150.79 | 28.60 |
| Overlay-annotated single-view set | 3,093,438 | 595,596 | 24,648.06 | 28.68 |
| **ZEGO-Clean (zero-watermark, zero-subtitle, single-view · 40,000 h/day capacity)** | **2,583,138** | **430,867** | **21,018.85** | **29.29** |

---

## Repository Layout & Archive Streaming

Documentation, license terms, and unpacked sample triplets (`./example/`) are included in Git, while the full **46 Zstandard-compressed tar shards** (`./data/0001.tar.zst` – `./data/0046.tar.zst`, \~1.1–5.7 GB each, \~210 GiB total) are hosted on **[Hugging Face (`zatt-ai/ZEGO`)](https://huggingface.co/datasets/zatt-ai/ZEGO)**:

```text
zatt-ai/ZEGO/
├── README.md                    # English documentation / Dataset Card
├── README_zh.md                 # Chinese documentation (中文说明)
├── LICENSE                      # ZEGO Dataset License (Non-Commercial Research)
├── assets/                      # Animated showcase GIF strips
├── example/                     # Sample unpacked JSON triplets for quick inspection
│   ├── <clip_id>.meta.json
│   ├── <clip_id>.annotation.json
│   └── <clip_id>.hands.json
└── data/                        # Hosted on Hugging Face (0001.tar.zst – 0046.tar.zst)
    ├── 0001.tar.zst
    ├── 0002.tar.zst
    ├── ...
    └── 0046.tar.zst
```

Inside each `data/NNNN.tar.zst` archive, every clip is stored in its own `<clip_id>/` directory containing the three companion JSON files sequentially:

```text
<clip_id>/
├── <clip_id>.annotation.json
├── <clip_id>.meta.json
└── <clip_id>.hands.json
```

> [!TIP]
> **Stream Directly & Isolate `ZEGO-Clean`:**
> 1. **Avoid Full Disk Extraction:** Unpacking millions of small JSON files onto disk can exhaust filesystem inodes (`df -i`). Stream entries directly from `.tar.zst` shards in Python (or extract individual clips via `zstd -dc data/0001.tar.zst | tar -xf - <clip_id>/`).
> 2. **`ZEGO-Core` & `ZEGO-Clean` Selection:** Every triplet in `data/0001.tar.zst` – `data/0046.tar.zst` already satisfies all **ZEGO-Core** criteria (`status == "annotated"`, `view in {"first_person", "overhead"}`, single-view, short side ≥ 1080p). To further isolate the overlay-free **ZEGO-Clean** subset, check `is_zego_clean(record["annotation"])` below:

```python
import json
import subprocess
import tarfile


def is_zego_clean(ann: dict) -> bool:
    return (
        ann.get("has_watermark") is False
        and ann.get("has_hardcoded_subtitles") is False
        and ann.get("has_multiple_views") is False
    )


proc = subprocess.Popen(["zstd", "-dc", "data/0001.tar.zst"], stdout=subprocess.PIPE)
with tarfile.open(fileobj=proc.stdout, mode="r|") as tf:
    triplet = {}
    for member in tf:
        if not member.isfile():
            continue
        clip_id, filename = member.name.split("/", 1)
        suffix = filename.rsplit(".", 2)[-2]  # "annotation" | "meta" | "hands"
        triplet.setdefault(clip_id, {})[suffix] = json.load(tf.extractfile(member))
        if len(triplet[clip_id]) == 3:
            record = triplet.pop(clip_id)
            # Every record is in ZEGO-Core; optionally filter is_zego_clean(record["annotation"])
            break
proc.terminate()
```

---

## File Naming & JSON Triplet Schema

Each released clip is identified by `<clip_id>` (formatted as `<platform_prefix>_<source_video_id>_seg<NNN>`, e.g., `ytb_B5qnxGiATGY_seg001`) and consists of three companion JSON files:

```text
<clip_id>.meta.json         # Source platform, video ID, exact microsecond cut interval & target media specs
<clip_id>.annotation.json   # Structured English semantics, viewpoint, overlay flags & model provenance
<clip_id>.hands.json        # 1 Hz dual-branch 21-joint hand keypoints, face boxes & operation intervals
```

---

### 1. `<clip_id>.meta.json` — Source Video & Clipping Specification

Specifies which source video to fetch and the exact microsecond interval (`source_interval_us`) to trim:

```json
{
  "source_video_id": "B5qnxGiATGY",
  "source_platform": "youtube",
  "source_interval_us": {
    "start_us": 552000000,
    "end_us": 583633333
  },
  "duration_ms": 31676,
  "width": 3840,
  "height": 2160,
  "frame_rate": "30/1",
  "video_codec": "h264",
  "audio_codec": "aac"
}
```

| Field | Type | Description |
| :--- | :--- | :--- |
| `source_video_id` | `string` | Original video identifier on the source platform (e.g., `"B5qnxGiATGY"`) |
| `source_platform` | `string` | Origin video platform identifier (e.g., `"youtube"`) |
| `source_interval_us` | `object` | Exact trim boundaries in the parent video in **microseconds**: `start_us` and `end_us` (1,000,000 μs = 1 s) |
| `duration_ms` | `int` | Re-encoded clip duration in milliseconds |
| `width`, `height` | `int` | Reference high-definition clip resolution in pixels (short side ≥ 1080) |
| `frame_rate` | `string` | Rational frame rate of the reference stream (e.g., `"30/1"`) |
| `video_codec`, `audio_codec` | `string` | Reference video (`"h264"`) and audio (`"aac"`) codec identifiers |

---

### 2. `<clip_id>.annotation.json` — Semantic & Visual-Overlay Annotation

Provides multimodal verification results, open-vocabulary English descriptions, visual-cleanliness flags, and full model provenance:

```json
{
  "tool": "hot glue gun",
  "view": "overhead",
  "error": null,
  "model": "gpt-6-astra",
  "usage": {
    "total_tokens": 6383,
    "prompt_tokens": 6135,
    "completion_tokens": 248
  },
  "action": "Attach flower center",
  "object": "black flower center",
  "status": "annotated",
  "caption": "Position a black center on a yellow artificial flower, then apply hot glue and press the center into place.",
  "annotated_at": "2026-11-23T18:51:32+00:00",
  "has_watermark": false,
  "prompt_sha256": "4c22aeb4eb6337720f32076f2aac3ff8ff3858109f74886017e7c9ccc198f47e",
  "rejection_code": null,
  "elapsed_seconds": 7.545,
  "has_multiple_views": false,
  "has_hardcoded_subtitles": false
}
```

| Field | Type | Description |
| :--- | :--- | :--- |
| `status` | `string` | Verification status (`"annotated"` for all accepted manipulation clips) |
| `view` | `string` | Verified camera viewpoint: `"first_person"` (wearable ego) or `"overhead"` (close-range torso-aligned top-down) |
| `caption` | `string` | Concise chronological single-sentence English description of visible hand-object interactions |
| `action` | `string` | Primary verb or verb phrase describing the core manipulation |
| `object` | `string \| null` | Primary manipulated target object (strictly distinguished from tools) |
| `tool` | `string \| null` | Primary external tool used (`null` for bare-hand manipulation; human hands are never labeled as tools) |
| `has_watermark` | `bool \| null` | Whether corner watermarks or channel logos are present (`false` in `ZEGO-Clean`; omitted in pre-overlay batches) |
| `has_hardcoded_subtitles` | `bool \| null` | Whether burned-in subtitles or text overlays appear (`false` in `ZEGO-Clean`; omitted in pre-overlay batches) |
| `has_multiple_views` | `bool \| null` | Whether split-screen or picture-in-picture layouts appear (`false` across `ZEGO-Clean` / overlay-annotated single-view sets) |
| `model` | `string` | Vision-language model identifier (`"gpt-6-astra"`) |
| `prompt_sha256` | `string` | SHA-256 digest of the structured verification prompt |
| `annotated_at` | `string` | ISO-8601 UTC timestamp of annotation completion |
| `usage` | `object` | Request-level API token usage telemetry (`prompt_tokens`, `completion_tokens`, `total_tokens`; batched requests share batch totals) |
| `rejection_code`, `error` | `string \| null` | `null` for valid `"annotated"` clips |
| `elapsed_seconds` | `float` | Wall-clock API request latency in seconds |

---

### 3. `<clip_id>.hands.json` — 1 Hz Dual-Branch Hand & Face Perception Trajectory

Stores 1 Hz (`1fps`) observations across the clip span, preserving raw detections from both heterogeneous hand branches (`mediapipe` and `wilor`), in-frame `face` detections, and frame-level `operation` flags:

```json
{
  "segment_index": 0,
  "source_interval_us": {
    "start_us": 552000000,
    "end_us": 583633333
  },
  "sample_rate": "1fps",
  "hand_presence_intervals": [
    {
      "start_us": 552500000,
      "end_us": 584500000
    }
  ],
  "frames": [
    {
      "n": 552,
      "timestamp_us": 552500000,
      "clip_timestamp_us": 500000,
      "mediapipe": [
        {
          "handedness": "Right",
          "score": 0.96574557,
          "landmarks": [
            [0.7504302, 0.87407464, -8.409519e-07, 0.0, 0.0],
            "... (21 joints total)"
          ],
          "world_landmarks": [
            [-0.0072952695, 0.04484879, -0.018075168, 0.0, 0.0],
            "... (21 joints total)"
          ]
        }
      ],
      "wilor": [
        {
          "handedness": "right",
          "score": 0.80316097,
          "bbox": [0.5421875, 0.34305555, 0.9007813, 0.9361111],
          "keypoints": [
            [0.72037196, 0.85987854, 0.97660714],
            "... (21 joints total)"
          ]
        }
      ],
      "face": [],
      "operation": {
        "candidate": true,
        "hands": [0],
        "viewpoint": "first_person"
      }
    }
  ]
}
```

| Field | Type | Description |
| :--- | :--- | :--- |
| `segment_index` | `int` | Zero-based segment index in the parent source video (`seg001` corresponds to `0`; non-contiguous across released clips of the same video) |
| `source_interval_us` | `object` | Clip start and end timestamps (`start_us`, `end_us`) in parent-video microseconds |
| `sample_rate` | `string` | Temporal perception sampling rate (`"1fps"`) |
| `hand_presence_intervals` | `array` | Continuous active hand interval(s) (`start_us`, `end_us`) within the parent stream |
| `frames[].n` | `int` | 1 Hz frame index in parent-stream seconds |
| `frames[].timestamp_us` | `int` | Frame timestamp in parent-video microseconds |
| `frames[].clip_timestamp_us` | `int` | Frame timestamp relative to the trimmed clip start in microseconds |
| `frames[].mediapipe[]` | `array` | Cascaded palm-landmark branch detections: `handedness` (`"Left"`/`"Right"`), palm `score`, 21 normalized image `landmarks` (`[x, y, z, visibility, presence]` in `[0, 1] × [0, 1]`), and 21 metric-scale `world_landmarks` |
| `frames[].wilor[]` | `array` | Single-stage full-frame 2D hand detections: `handedness` (`"left"`/`"right"`), detection `score`, normalized `bbox` (`[x1, y1, x2, y2]` in `[0, 1] × [0, 1]`), and 21 `keypoints` (`[x, y, confidence]` in `[0, 1] × [0, 1]`) |
| `frames[].face[]` | `array` | In-frame BlazeFace detections (`bbox`, `keypoints`, `score`) used for presenter-hand spatial detachment |
| `frames[].operation` | `object` | Per-frame physical-geometric screening result: `candidate` (`bool`), active non-presenter hand indices `hands` (`int[]`), and geometric `viewpoint` |

*(Both `mediapipe.landmarks` and `wilor.keypoints` follow the standard 21-joint hand topology: `0` = wrist, `1..4` = thumb, `5..8` = index, `9..12` = middle, `13..16` = ring, `17..20` = pinky.)*

---

## Reproducing Trimmed Video Clips Locally

Given a downloaded full source video (e.g., `<source_video_id>.mp4` at ≥ 1080p) and `<clip_id>.meta.json`, trim the exact segment with `ffmpeg`:

```python
import json
import subprocess

meta = json.load(open("ytb_B5qnxGiATGY_seg001.meta.json", "r", encoding="utf-8"))
start_sec = meta["source_interval_us"]["start_us"] / 1_000_000
end_sec = meta["source_interval_us"]["end_us"] / 1_000_000

subprocess.run([
    "ffmpeg", "-y",
    "-ss", f"{start_sec:.6f}",
    "-to", f"{end_sec:.6f}",
    "-i", f"{meta['source_video_id']}.mp4",
    "-c:v", "libx264", "-pix_fmt", "yuv420p",
    "-c:a", "aac",
    "ytb_B5qnxGiATGY_seg001.mp4",
], check=True)
```

---

## Creator Opt-Out & Takedown Requests

Content creators or rightsholders who wish to have specific `source_video_id` or `clip_id` entries removed from ZEGO metadata releases may contact **`contact@zatt.ai`** with the relevant video URL(s) or ID(s). Verified requests are processed promptly and permanently excluded from subsequent releases.

---

## License

ZEGO is released under the [ZEGO Dataset License](./LICENSE) for **non-commercial research purposes only**. For commercial licensing or custom PB-scale / **40,000 hours/day** clean egocentric data pipelines, contact **`contact@zatt.ai`**.

This repository contains metadata and annotations only. The source videos belong to their respective owners and are not covered by this license. When you access or use a source video, you must comply with the hosting platform's terms of service and the license chosen by the video's owner.

Hand perception records were produced with MediaPipe (Apache 2.0) and WiLoR (CC BY-NC-ND 4.0, with the MANO and Ultralytics licenses).

---

## Citation

If you find ZEGO or our curation methodology useful in your research, please cite:

```bibtex
@article{pan2026zego,
  title         = {ZEGO: Large-Scale Egocentric Human Manipulation Video Curation from Unconstrained Web Videos},
  author        = {Pan, Qiushen and Zhao, Haoming and Lin, Chen and Ran, Song and Zhong, Ruicheng},
  journal       = {arXiv preprint arXiv:2611.37282},
  year          = {2026},
  eprint        = {2611.37282},
  archivePrefix = {arXiv},
  primaryClass  = {cs.CV},
  url           = {https://arxiv.org/abs/2611.37282}
}
```
