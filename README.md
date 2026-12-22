<div align="center">

# QVR3D: Query-Guided Visual Reasoning for Training-Free 3D Grounding

**WACV 2027**

Jung-Hao Kao<sup>1,3\*</sup>, [Jing-En Huang](https://jing-en-huang.github.io/)<sup>2,3\*</sup>, [Jia-Wei Liao](https://jwliao1209.github.io/)<sup>1,3\*†</sup>, Tzuhsuan Huang<sup>3</sup>,<br>
[Yu-Lun Liu](https://yulunalexliu.github.io/)<sup>2</sup>, [Cheng-Fu Chou](https://www.csie.ntu.edu.tw/~ccf/)<sup>1</sup>, [Jun-Cheng Chen](https://homepage.citi.sinica.edu.tw/pages/pullpull/index_en.html)<sup>3‡</sup>

<sup>1</sup>National Taiwan University &nbsp; <sup>2</sup>National Yang Ming Chiao Tung University<br>
<sup>3</sup>Research Center for Information Technology Innovation, Academia Sinica

<sub>\* Equal contribution &nbsp; † Project leader &nbsp; ‡ Corresponding author</sub>

[![Project Page](https://img.shields.io/badge/Project-Page-2f6fb0)](https://jwliao1209.github.io/QVR3D/)
[![arXiv](https://img.shields.io/badge/arXiv-2611.01084-b31b1b)](https://arxiv.org/abs/2611.01084)
[![Video](https://img.shields.io/badge/YouTube-Video-red)](https://youtu.be/kULbJWjnkQg)

</div>

<p align="center">
  <img src="docs/static/images/teaser.webp" alt="QVR3D teaser" width="100%">
</p>

## Overview

**QVR3D** is a training-free framework for 3D visual grounding: given an RGB-D scan and a natural language description, it finds the described object(s) in 3D. Instead of covering the whole scene, QVR3D spends the limited number of frames a vision-language model can read on the objects the query actually talks about.

- **Query-Guided Maximum Coverage (QGMC).** Selects a small set of complementary frames that cover the candidate target and anchor objects named in the query.
- **Grounding Probability Estimation (GPE).** Scores each candidate by combining instance confidence, attribute consistency, and relationship consistency.
- **VLM target selection.** A vision-language model reads the selected frames, the query, and the GPE scores, then returns zero, one, or multiple targets.

Everything runs with off-the-shelf models (Mask3D, X-VLM, InternVL, Qwen-VL), without task-specific training.

<p align="center">
  <img src="docs/static/images/pipeline.webp" alt="QVR3D pipeline" width="100%">
</p>

## Highlights

| Benchmark | Metric | QVR3D (Qwen3-VL-8B) |
| :-- | :-- | :-: |
| ScanRefer | Acc@0.25 / Acc@0.5 | **56.9 / 51.0** (best zero-shot) |
| Nr3D | Overall Acc@0.25 | **53.6** (best zero-shot) |
| Multi3DRefer | F1@0.25 / F1@0.5 | 54.9 / 50.6 |

- Compared with scene-level sampling, QGMC uses **52.8% fewer frames** (21.52 → 10.16) and improves ScanRefer Acc@0.25 by **13.5 points** (42.6 → 56.1).
- As a plug-and-play sampler for Video-3D LLM, QGMC improves grounding, dense captioning, and question answering while reading fewer frames.

See the [project page](https://jwliao1209.github.io/QVR3D/) for full results and qualitative examples.

## Code

🚧 The code is being cleaned up and will be released in this repository. Stay tuned!

- [ ] Inference code
- [ ] Evaluation scripts for ScanRefer, Nr3D, and Multi3DRefer
- [ ] QGMC as a standalone frame sampler
- [ ] Prompt templates

## Citation

If you find this work useful, please consider citing:

```bibtex
@inproceedings{kao2027qvr3d,
  title     = {QVR3D: Query-Guided Visual Reasoning for Training-Free 3D Grounding},
  author    = {Kao, Jung-Hao and Huang, Jing-En and Liao, Jia-Wei and Huang, Tzuhsuan
               and Liu, Yu-Lun and Chou, Cheng-Fu and Chen, Jun-Cheng},
  booktitle = {Proceedings of the IEEE/CVF Winter Conference on Applications of Computer Vision (WACV)},
  year      = {2027}
}
```
