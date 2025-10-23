# OmniMotion-X

This repository will contain the official implementation of the paper **"OmniMotion-X: Versatile Multimodal Whole-Body Motion Generation"**.


> [Guowei Xu](https://github.com/GuoweiXu368)<sup>1*</sup>, Yuxuan Bian<sup>2*</sup>, Ailing Zeng<sup>5†</sup>, Mingyi Shi<sup>3</sup>, Shaoli Huang<sup>4</sup>, Wen Li<sup>1†</sup>, Lixin Duan<sup>1</sup>, Qiang Xu<sup>2†</sup><br>
> <sup>1</sup>University of Electronic Science and Technology of China  
> <sup>2</sup>The Chinese University of Hong Kong  
> <sup>3</sup>The University of Hong Kong  
> <sup>4</sup>Tencent  
> <sup>5</sup>Independent Researcher  
> <sup>*</sup>Equal Contribution | <sup>†</sup>Corresponding Authors

<p align="center">
  <a href="https://arxiv.org/abs/2510.19789">📜 arXiv</a> |
  <a href="https://github.com/GuoweiXu368/OmniMocap-X">🗃️ Dataset</a>
</p>

---

## 📖 Table of Contents

- [OmniMotion-X](#omnimotion-x)
  - [🚧 TODO](#-todo)
  - [🧭 Overview](#-overview)
  - [🤝 Cite Us](#-cite-us)

---

## 🚧 TODO

> ⚠️ **Note**: Code release is **pending** the first-phase release of the [OmniMoCap-X dataset](https://github.com/GuoweiXu368/OmniMocap-X).  
> Please star/watch this repo for updates!

- [ ] Release inference & visualization scripts
- [ ] Release evaluation pipeline
- [ ] Release training code
- [ ] Release model checkpoints

---

## 🧭 Overview

OmniMotion-X is a **unified autoregressive diffusion transformer** for **versatile whole-body human motion generation**. It supports:
- Text-to-Motion (T2M)
- Music-to-Dance (M2D)
- Speech-to-Gesture (S2G)
- Global spatial-temporal controllable tasks (e.g., motion prediction, in-betweening, completion, trajectory-guided synthesis)
- **Reference motion conditioning** for clip-wise autoregressive generation

Key innovations:
- **Progressive weak-to-strong mixed-condition training**
- **Reference motion as a novel control signal**
- Built upon the largest unified MoCap dataset: **OmniMoCap-X** (286.2 hours, 28 datasets, SMPL-X format)

For more details, please read our [paper](https://arxiv.org/abs/2510.19789).

---

## 🤝 Cite Us

If you find this work useful, please cite:

```bibtex
@article{xu2025omnimotion,
  title={OmniMotion-X: Versatile Multimodal Whole-Body Motion Generation},
  author={Xu, Guowei and Bian, Yuxuan and Zeng, Ailing and Shi, Mingyi and Huang, Shaoli and Li, Wen and Duan, Lixin and Xu, Qiang},
  journal={arXiv preprint arXiv:2510.19789},
  year={2025}
}
