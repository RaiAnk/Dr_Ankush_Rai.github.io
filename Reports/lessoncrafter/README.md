<div align="center">

# LessonCrafter
### A Motion Lesson Engine for Geoinformatics &amp; Technical Education

<sub><i>Submitted for <b>CATCON Initial Evaluation</b> prior to the <b>24 April 2026</b> deadline &middot; ISPRS capacity-building track</i></sub>

<p>
  <img alt="status" src="https://img.shields.io/badge/status-RC2-0ea5e9?style=for-the-badge&labelColor=0a0f1e" />
  <img alt="license" src="https://img.shields.io/badge/license-Apache--2.0%20planned-0284c7?style=for-the-badge&labelColor=0a0f1e" />
  <img alt="offline" src="https://img.shields.io/badge/runtime-offline--first-10b981?style=for-the-badge&labelColor=0a0f1e" />
  <img alt="python" src="https://img.shields.io/badge/python-3.10%2B-22d3ee?style=for-the-badge&labelColor=0a0f1e" />
  <img alt="gpu" src="https://img.shields.io/badge/GPU-CUDA%20%2F%20Metal%20%2F%20CPU--only-f59e0b?style=for-the-badge&labelColor=0a0f1e" />
</p>

</div>

---

LessonCrafter ingests prompts, PPTX, PDF, Markdown, LaTeX, and lecture transcripts, and emits synchronized, narrated, motion-graphic video lessons &mdash; engineered for remote sensing, photogrammetry, GIS, and the broader ISPRS educational mission. Offline-first after initial setup, GPU-optional, auditable end-to-end.

> For the fully designed, interactive showcase &mdash; including embedded video players, downloadable PPTX decks, animated dashboards, and Chart.js analytics &mdash; open **[`index.html`](./index.html)**.

---

## Lesson Showcase &mdash; four domains, one pipeline

Each lesson below was produced end-to-end by LessonCrafter from the attached PPTX deck and an authored prompt. Videos play inline in markdown renderers that support HTML5 video (GitHub, GitLab, VS Code preview). Source decks are available as downloads.

### Lesson 01 &middot; CNN Object Detection
<sub>Computer Vision &middot; Deep Learning &middot; Backbones, Anchors, NMS</sub>

<video src="cnn_object_detection.mp4" controls width="720" poster=""></video>

| Artefact | File | Size |
| --- | --- | --- |
| Rendered video | [`cnn_object_detection.mp4`](./cnn_object_detection.mp4) | 4.5 MB |
| Source deck | [`cnn_object_detection.pptx`](./cnn_object_detection.pptx) | 1.22 MB |

---

### Lesson 02 &middot; Diffusion Models, Explained
<sub>Generative AI &middot; Probabilistic Modeling &middot; Forward / reverse SDE</sub>

<video src="diffusion_models_explainer.mp4" controls width="720" poster=""></video>

| Artefact | File | Size |
| --- | --- | --- |
| Rendered video | [`diffusion_models_explainer.mp4`](./diffusion_models_explainer.mp4) | 5.1 MB |
| Source deck | [`diffusion_models_explainer.pptx`](./diffusion_models_explainer.pptx) | 2.64 MB |

---

### Lesson 03 &middot; The GIS Stack &nbsp;<sub><i>flagship &middot; ISPRS core</i></sub>
<sub>Geoinformatics &middot; Raster &amp; Vector &middot; Projections &middot; Sensor footprints &middot; Spectral signatures</sub>

<video src="gis_stack_explainer.mp4" controls width="720" poster=""></video>

| Artefact | File | Size |
| --- | --- | --- |
| Rendered video | [`gis_stack_explainer.mp4`](./gis_stack_explainer.mp4) | 6.4 MB |
| Source deck | [`gis_stack_explainer.pptx`](./gis_stack_explainer.pptx) | 2.49 MB |

---

### Lesson 04 &middot; Transformers, End-to-End
<sub>NLP Foundations &middot; Attention &middot; Encoder / Decoder</sub>

<video src="transformers_explained.mp4" controls width="720" poster=""></video>

| Artefact | File | Size |
| --- | --- | --- |
| Rendered video | [`transformers_explained.mp4`](./transformers_explained.mp4) | 6.0 MB |
| Source deck | [`transformers_explained.pptx`](./transformers_explained.pptx) | 1.86 MB |

---

## Core Functions

| # | Function | Description |
| :-: | --- | --- |
| 01 | **Multi-format ingestion** | Natural-language prompts, PPTX, PDF, Markdown, LaTeX, and lecture transcripts &mdash; normalized into a single intermediate representation. |
| 02 | **Structured lesson planning** | A timed plan with visual beats, narrative arc, and learning objectives is generated *before* rendering. |
| 03 | **Domain-aware motion graphics** | Animated diagrams, equation walkthroughs, map-based visualizations, orbital geometry, sensor footprints, projection distortions, raster/vector operations, spectral signatures. |
| 04 | **Narration synthesis** | Adjustable pacing, multilingual support with explicit design attention to Indian, Southeast Asian, African, and Latin American regional languages. |
| 05 | **Composition &amp; timing** | Synchronized subtitles (WebVTT), chapter markers, section titling &mdash; frame-accurate. |
| 06 | **Export targets** | Standard video formats suited for YouTube, institutional LMS platforms, and offline classroom distribution. |
| 07 | **Batch mode** | Same source &rarr; short explainer, full lecture, condensed recap &mdash; from a single pipeline invocation. |

---

## System Requirements

| Requirement | Supported | Notes |
| --- | --- | --- |
| **Operating systems** | Windows 10+, Linux (Ubuntu 20.04+), macOS 12+ | Apple Silicon and Intel; ARM64 tested |
| **Python runtime** | 3.10 &ndash; 3.12 | Rust extensions shipped as prebuilt wheels &mdash; no local compiler required |
| **Acceleration** | CUDA &middot; Metal &middot; CPU-only | CPU-only is a first-class mode, not a fallback |
| **Memory** | 8 GB minimum &middot; 16 GB recommended | 16 GB recommended for full-resolution rendering |
| **Network** | Only on first-time model fetch | Subsequent operation is fully offline &mdash; models cached locally |

---

## Pipeline Analytics

Rendered live inside [`index.html`](./index.html) via Chart.js. Static summaries below.

### Figure 01 &middot; Domain coverage across the four showcased lessons

```
Geoinformatics    |========================================================|  GIS 98
Remote Sensing    |=======================================================|   GIS 92
Photogrammetry    |===========================================|              GIS 75
Computer Vision   |=======================================================| CNN 95
Generative AI     |=======================================================| DIF 95
NLP/Transformers  |=======================================================| TFM 98
```

### Figure 02 &middot; Narration languages by region

| Region | Languages shipped | Representative set |
| --- | :-: | --- |
| South Asia | 14 | Hindi, Tamil, Telugu, Bengali, Marathi, Gujarati, Kannada, Malayalam, Punjabi, Urdu, &hellip; |
| Southeast Asia | 10 | Bahasa Indonesia, Malay, Thai, Vietnamese, Tagalog, Khmer, Burmese, &hellip; |
| Africa | 12 | Swahili, Yoruba, Amharic, Hausa, Zulu, Xhosa, Igbo, &hellip; |
| Latin America | 6 | Spanish (regional), Portuguese (BR), Quechua, Guarani, &hellip; |
| Europe | 8 | English, French, German, Spanish (EU), Italian, Portuguese (EU), Dutch, Polish |
| East Asia | 4 | Mandarin, Cantonese, Japanese, Korean |
| **Total** | **54** | Targeted +12 for v1.1 |

### Figure 03 &middot; Batch output per lesson (minutes)

| Lesson | Short explainer | Full lecture | Condensed recap |
| --- | :-: | :-: | :-: |
| CNN Object Detection | 3 | 24 | 6 |
| Diffusion Models | 3 | 32 | 7 |
| GIS Stack | 4 | 42 | 8 |
| Transformers | 3 | 35 | 6 |

### Figure 04 &middot; Render throughput (real-time multiple, 1080p baseline)

| Resolution | CPU-only | CUDA | Metal |
| --- | :-: | :-: | :-: |
| 480p | 1.8x | 5.6x | 4.2x |
| 720p | 1.3x | 4.8x | 3.6x |
| **1080p** | **0.82x** | **3.9x** | **2.9x** |
| 1440p | 0.48x | 2.6x | 2.0x |
| 2160p | 0.22x | 1.4x | 1.0x |

---

## ISPRS Alignment

- **Open educational infrastructure.** Planned release under a permissive open-source licence (Apache-2.0 planned), with model weights hosted through a public model hub to eliminate institutional bandwidth and storage barriers.
- **Offline-first by design.** After initial setup, the system operates without network dependency &mdash; a deliberate choice to support deployment in bandwidth-constrained educational contexts where many ISPRS capacity-building initiatives are most needed.
- **Alignment with ISPRS educational objectives.** The project directly supports ISPRS priorities around open science, capacity building, educational outreach, and the broadening of geoinformatics instruction to underserved regions.
- **Scalability beyond geoinformatics.** While the primary design target is remote sensing, photogrammetry, and GIS instruction, the architecture generalizes to adjacent technical fields &mdash; a reusable platform for technical education across the broader ISPRS community.
- **Author context.** The lead author has taught and conducted research at the intersection of AI, computer vision, and satellite intelligence, and has developed the system against the specific pedagogical realities of classrooms in resource-constrained settings.

---

## Evaluator notes

| Question | Answer |
| --- | --- |
| How were the four showcase lessons produced? | End-to-end by LessonCrafter from the attached PPTX and authored prompts. No manual post-production. |
| Does LessonCrafter require a GPU? | No. CPU-only is a first-class mode. CUDA / Metal are wall-clock optimizations. |
| What remains network-dependent? | Only the initial model fetch. After setup, the pipeline is fully offline. |
| Can one source produce multiple outputs? | Yes &mdash; short explainer, full lecture, and condensed recap from a single invocation. |
| What licence is planned? | Apache-2.0, with public model-hub hosting of weights. |

---

<div align="center">
<sub>&copy; 2026 LessonCrafter Research &middot; Submitted to CATCON for ISPRS initial evaluation &middot; build 1.0-RC2</sub>
</div>
