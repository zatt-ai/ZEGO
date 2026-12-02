# ZEGO：源于开放互联网视频的大规模第一人称人类操作数据集

[![arXiv](https://img.shields.io/badge/arXiv-2611.37282-b31b1b.svg)](https://arxiv.org/abs/2611.37282) [![ZEGO-Core](https://img.shields.io/badge/ZEGO--Core-39%2C400_h-0f766e.svg)](#数据集分层规模统计) [![ZEGO-Clean](https://img.shields.io/badge/ZEGO--Clean-21%2C019_h-15803d.svg)](#数据集分层规模统计)

[English](./README.md) &nbsp;|&nbsp; **中文说明** &nbsp;|&nbsp; [arXiv 论文](https://arxiv.org/abs/2611.37282) &nbsp;|&nbsp; [Hugging Face](https://huggingface.co/datasets/zatt-ai/ZEGO) &nbsp;|&nbsp; [样例数据 (`./example/`)](./example/)

**Qiushen Pan, Haoming Zhao, Chen Lin, Song Ran, Ruicheng Zhong\***  
[Zetta Tech ↗](https://zego.zatt.ai/)  
\*通讯作者邮箱：`contact@zatt.ai`

![ZEGO 样例展示 — 电子拆装与手作](./assets/zego_strip_1_dark.gif)
![ZEGO 样例展示 — 烘焙揉面与折纸熨烫](./assets/zego_strip_2_warm.gif)
![ZEGO 样例展示 — 电子焊接与布艺裁剪](./assets/zego_strip_3_cool.gif)

*上图为选自 **ZEGO-Clean**（均经核验为 `CC-BY` 知识共享许可）的真实第一人称操作片段示例，涵盖五金拆修、烘焙折纸与布艺焊接等场景，叠加展示了 21 关键点手部姿态骨架及结构化 `动作 · 工具` 与机位视角（`1st-person` / `overhead`）标签。*

---

## 数据集简介

**ZEGO** 是面向具身智能表征学习、视觉—语言—动作（VLA）策略预训练与物理视频世界模型构建的大规模第一人称人类操作视频数据集。

数据源自约 **90 万个**多语种任务检索关键词在公开平台查询所得的约 **2.3 亿条**候选视频，经三阶段级联提纯构建而成：（1）跨词去重与稀疏预览帧异构投票准入（淘汰约 96% 低相关候选，保留 **665.98 万条 / 207.44 万小时**全量源视频），配合解码级媒体完整性验证与 TransNet V2 无切长镜头划分（> 10.0 s）；（2）1 Hz 级联掌框回归与全图手部检测异构二维 21 关键点互补融合、人脸关联手剥离、2 s / 5 s 双轨遮挡容忍及手掌尺度归一化运动学修剪（提取 **31.45 万小时**动态候选，统一第一人称真操作准确率达 **89.71%**）；（3）多模态大模型时序真伪与视角终审及开放词汇英文结构化标注。

最终 **ZEGO 核心集（ZEGO-Core）** 涵盖源自 **686,914** 条独立源视频的 **5,117,314** 条高清（短边 ≥ 1080p）连续操作片段，累计有效时长 **39,400.16 小时**；同时针对视频生成与世界模型对无干扰画面的需求，配套提供零角标水印、零硬编码字幕的单机位洁净子集 **ZEGO-Clean**（**2,583,138** 条片段，**21,018.85 小时**，端到端净留存率约 **0.54%**），且该工业级提纯管线具备日均 **40,000 小时/天（40,000 h/day）** 的 **ZEGO-Clean** 标准洁净数据持续生产能力。

> [!IMPORTANT]
> **公开分发形式与单视频片段抽选说明：**
> 1. **仅提供切分元数据与标注，不托管原始视频文件**：**本公开仓库不提供、不二次分发 `.mp4` 视频片段文件**，而是按唯一 `<clip_id>` 提供原始视频所在平台（`source_platform`）、源视频 ID（`source_video_id`）、微秒级精确起止切分时间戳（`source_interval_us`）与目标编码规格（`.meta.json`），以及配套的 1 Hz 手部/人脸感知记录（`.hands.json`）与开放词汇英文标注（`.annotation.json`），供研究者自行从源平台获取原片并按统一时间戳精确切分复现。
> 2. **单视频片段抽选与分批发布快照说明（`_segNNN` 序号说明）**：一条长源视频（`source_video_id`）在前端镜头与运动学切分阶段可能产生数十乃至上百个候选切分片段（`seg001`、`seg002`……），**公开数据集中针对某条源视频可能仅收录其中经筛选或抽选的部分片段**（例如仅出现 `ytb_a75GjPVmRi0_seg048`，而不包含 `seg001`～`seg047`）。因此，文件名后缀 `_segNNN` 与 `segment_index` 反映的是该片段在原视频切分序列中的原始索引号而非连续编号；**某条源视频出现在公开集中，并不意味着该视频切出的全部片段均包含在内**。此外，公开仓库按分批快照持续更新，单次公开归档中的实际片段数可能为论文全量统计规模的子集，请以当前仓库文件清单为准。

---

## 数据集分层规模统计

| 数据集层级 / 子集 | 唯一片段数 | 独立源视频数 | 累计时长（h） | 均长（s） |
| :--- | ---: | ---: | ---: | ---: |
| 多模态已核验候选池（含第三人称） | 5,698,502 | 820,454 | 43,620.04 | 27.56 |
| 统一第一人称全集（`first_person` + `overhead`） | 5,323,702 | 717,236 | 40,957.60 | 27.70 |
| **ZEGO-Core 核心集（单机位真实操作）** | **5,117,314** | **686,914** | **39,400.16** | **27.72** |
| 覆盖物标注统一第一人称集 | 3,291,270 | 621,408 | 26,150.79 | 28.60 |
| 覆盖物标注单机位操作集 | 3,093,438 | 595,596 | 24,648.06 | 28.68 |
| **ZEGO-Clean（无水印、无硬字幕、单机位洁净集 · 40,000 h/day 产能）** | **2,583,138** | **430,867** | **21,018.85** | **29.29** |

---

## 仓库目录结构与分包流式读取说明

Git 仓库包含中英文说明文档、许可协议与解压后的样例三元组（`./example/`），全量 **46 个 Zstandard 压缩归档分包**（`./data/0001.tar.zst` ～ `./data/0046.tar.zst`，单包约 1.1～5.7 GB，总计约 210 GiB）托管在 **[Hugging Face（`zatt-ai/ZEGO`）](https://huggingface.co/datasets/zatt-ai/ZEGO)**：

```text
zatt-ai/ZEGO/
├── README.md                    # 英文说明文档 / Dataset Card
├── README_zh.md                 # 中文说明文档
├── LICENSE                      # ZEGO 数据集许可协议（非商业研究用途）
├── assets/                      # 顶部动态样例展示图
├── example/                     # 样例三元组 JSON（可直接在线浏览）
│   ├── <clip_id>.meta.json
│   ├── <clip_id>.annotation.json
│   └── <clip_id>.hands.json
└── data/                        # 托管于 Hugging Face（0001.tar.zst ~ 0046.tar.zst）
    ├── 0001.tar.zst
    ├── 0002.tar.zst
    ├── ...
    └── 0046.tar.zst
```

在每个 `data/NNNN.tar.zst` 分包内部，每条片段按 `<clip_id>/` 独立子目录顺序存放对应的三个 JSON 文件：

```text
<clip_id>/
├── <clip_id>.annotation.json
├── <clip_id>.meta.json
└── <clip_id>.hands.json
```

> [!TIP]
> **流式读取与 `ZEGO-Clean` 子集筛选说明：**
> 1. **避免全量解压耗尽 inode**：全量解压数百万个小 JSON 文件极易耗尽文件系统 inode（`df -i`），建议直接流式读取 `.tar.zst` 分包（或按需解压单条：`zstd -dc data/0001.tar.zst | tar -xf - <clip_id>/`）。
> 2. **`ZEGO-Core` 与 `ZEGO-Clean` 筛选**：`data/0001.tar.zst` ～ `data/0046.tar.zst` 中的每一条记录均已严格满足 **ZEGO-Core** 标准（`status == "annotated"`、`view in {"first_person", "overhead"}`、单机位且短边 ≥ 1080p）。如需进一步筛选零水印、零硬字幕的 **ZEGO-Clean** 子集，调用下方 `is_zego_clean(record["annotation"])` 即可：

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
            # 分包内全量为 ZEGO-Core；如需洁净集可判 is_zego_clean(record["annotation"])
            break
proc.terminate()
```

---

## 文件命名与三元组 JSON 格式说明

每条公开片段以唯一 `<clip_id>` 命名（格式为 `<平台前缀>_<源视频ID>_seg<序号>`，如 `ytb_B5qnxGiATGY_seg001`），由三个同名 JSON 文件组成：

```text
<clip_id>.meta.json         # 原始视频平台、源视频 ID、微秒级切分起止时间与目标视频规格
<clip_id>.annotation.json   # 英文描述、动作/物体/工具、视角、水印字幕标记与模型溯源信息
<clip_id>.hands.json        # 1 Hz 双分支 21 点手部关键点、同帧人脸框与操作候选状态记录
```

---

### 1. `<clip_id>.meta.json` —— 源视频定位与切分规范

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

| 字段名 | 类型 | 含义说明 |
| :--- | :--- | :--- |
| `source_video_id` | `string` | 原始视频在源平台上的唯一 ID（如 `"B5qnxGiATGY"`） |
| `source_platform` | `string` | 原始视频所在平台标识（如 `"youtube"`） |
| `source_interval_us` | `object` | 该片段在原视频中的精确切分起止位置（单位：**微秒**，`start_us` 与 `end_us`，1,000,000 μs = 1 s） |
| `duration_ms` | `int` | 重切目标片段时长（毫秒） |
| `width`, `height` | `int` | 参考高清重切分辨率（像素，短边 ≥ 1080） |
| `frame_rate` | `string` | 参考视频流帧率分数表示（如 `"30/1"`） |
| `video_codec`, `audio_codec` | `string` | 参考重切视频编码（`"h264"`）与音频编码（`"aac"`） |

---

### 2. `<clip_id>.annotation.json` —— 结构化语义与画面纯净度标注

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

| 字段名 | 类型 | 含义说明 |
| :--- | :--- | :--- |
| `status` | `string` | 核验标注状态（准入样本均为 `"annotated"`） |
| `view` | `string` | 观察机位类别：`"first_person"`（穿戴式第一人称）或 `"overhead"`（近距顺视线无遮挡俯拍） |
| `caption` | `string` | 按时间顺序描述可见手物交互过程的单句英文摘要 |
| `action` | `string` | 单一核心动作动词或动词短语 |
| `object` | `string \| null` | 单一主要受控目标物体（与工具严格区分） |
| `tool` | `string \| null` | 执行动作所借助的主要外部工具（徒手操作为 `null`；人手本身永不标为工具） |
| `has_watermark` | `bool \| null` | 画面是否含角标水印或频道台标（`ZEGO-Clean` 中恒为 `false`；早期无覆盖物标注批次不含此键） |
| `has_hardcoded_subtitles` | `bool \| null` | 画面是否含硬编码烧录字幕或文字贴片（`ZEGO-Clean` 中恒为 `false`；早期无覆盖物标注批次不含此键） |
| `has_multiple_views` | `bool \| null` | 画面是否为分屏或画中画多视角拼接（`ZEGO-Clean` 及覆盖物标注单机位集中恒为 `false`） |
| `model`, `prompt_sha256` | `string` | 标注模型标识（`"gpt-6-astra"`）与核验提示词 SHA-256 哈希 |
| `annotated_at` | `string` | 标注完成 UTC 时间戳（ISO-8601） |
| `usage`, `elapsed_seconds` | `object`, `float` | 批次级请求 Token 统计（多片段并发请求共享同批次计数）与请求耗时（秒） |
| `rejection_code`, `error` | `string \| null` | 准入有效片段中均为 `null` |

---

### 3. `<clip_id>.hands.json` —— 1 Hz 双分支手部与人脸感知轨迹

记录片段内每秒一帧（`1fps`）的级联手部关键点分支（`mediapipe`）、全图二维手部检测分支（`wilor`）、同帧人脸检测（`face`）及单帧操作判别结果（`operation`）：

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
            "... (共 21 个关节)"
          ],
          "world_landmarks": [
            [-0.0072952695, 0.04484879, -0.018075168, 0.0, 0.0],
            "... (共 21 个关节)"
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
            "... (共 21 个关节)"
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

| 字段名 | 类型 | 含义说明 |
| :--- | :--- | :--- |
| `segment_index` | `int` | 该片段在源视频原始切分序列中的从 0 起始序号（如 `seg001` 对应 `0`；因单视频仅挑选部分片段公开，序号无需连续） |
| `source_interval_us` | `object` | 片段在原视频中的起止微秒区间（`start_us`, `end_us`） |
| `sample_rate` | `string` | 感知帧采样率（`"1fps"`） |
| `hand_presence_intervals` | `array` | 原视频坐标系下的连续有效手部出现微秒区间列表 |
| `frames[].n` | `int` | 原视频秒级采样帧序号 |
| `frames[].timestamp_us` | `int` | 当前采样帧在原视频中的微秒时间戳 |
| `frames[].clip_timestamp_us` | `int` | 当前采样帧相对于切分片段起点的微秒偏移 |
| `frames[].mediapipe[]` | `array` | 级联掌框关键点分支输出：`handedness`（`"Left"`/`"Right"`）、置信度 `score`、归一化图像平面 21 关节 `landmarks`（`[x, y, z, visibility, presence]`）及局部三维 `world_landmarks` |
| `frames[].wilor[]` | `array` | 单阶段全图手部分支输出：`handedness`（`"left"`/`"right"`）、检测 `score`、归一化检测框 `bbox`（`[x1, y1, x2, y2]`）及 21 关节二维 `keypoints`（`[x, y, confidence]`） |
| `frames[].face[]` | `array` | 同帧人脸检测输出（`bbox`、`keypoints`、`score`），用于剥离出镜讲解者手部 |
| `frames[].operation` | `object` | 单帧物理几何判别摘要：是否构成有效操作帧 `candidate`、有效操作手索引 `hands` 及几何视角判别 `viewpoint` |

---

## 本地复现切分视频示例

获取原始平台高清视频（如 `<source_video_id>.mp4`）后，直接读取 `<clip_id>.meta.json` 中的 `source_interval_us` 即可用 `ffmpeg` 精确切出对应片段：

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

## 创作者移除通道

如您为相关视频创作者或权利人，希望从 ZEGO 元数据集中移除特定 `source_video_id` 或 `clip_id`，请发送邮件至 **`contact@zatt.ai`** 并附上对应视频链接或 ID，我们将在核实后及时永久移除。

---

## 许可协议

ZEGO 依据 [ZEGO Dataset License](./LICENSE) 发布，**仅限非商业研究用途**。商业授权或定制 PB 级 / **40,000 小时/天**洁净第一人称数据管线合作，请联系 **`contact@zatt.ai`**。

本仓库只包含元数据和标注。源视频归各自的权利人所有，不在本许可的授权范围内。访问或使用源视频时，须遵守所在平台的服务条款和视频作者选择的许可。

手部感知记录由 MediaPipe（Apache 2.0）和 WiLoR（CC BY-NC-ND 4.0，另含 MANO 与 Ultralytics 的许可）生成。

---

## 引用格式（Citation）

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
