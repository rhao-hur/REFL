# Rectified Embedding Flow Learning for Aerial Multi-view Geo-localization (ECCV 2026)

[![ECCV](https://img.shields.io/badge/ECCV-2026-blue.svg)](#)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)

This is the official code repository for the ECCV 2026 paper: **"Rectified Embedding Flow Learning for Aerial Multi-view Geo-localization"**.

## 🚀 News / Updates
- **[2026-06-29]** The paper has been accepted by **ECCV 2026**!
- **[Coming Soon]** 🚧 The code, pre-trained models, and the **Aerial MVGL Benchmark** are currently being cleaned up for public release. Please stay tuned! 

## 📖 Abstract

Aerial geo-localization is increasingly essential for large-scale spatial retrieval. To overcome the limitations of single-retrieval systems caused by modality-specific uncertainty in open environments, this paper introduces the unified Aerial Multi-view Geo-localization (AMGL) task. However, when applying universal multimodal retrieval paradigms to this task, the semantic bias introduced solely by textual instructions fails to resolve and reconstruct the differentiated distribution structures necessary for cross-view alignment. Consequently, this paper proposes the Rectified Embedding Flow Learning (REFL) framework, formulating cross-domain alignment as a directed conditional distribution transport process. Initially, REFL employs velocity-prior flow learning to fit continuous ordinary differential equation trajectories, deriving transformation priors that map single-view distributions to a latent shared manifold. Subsequently, a trajectory-guided embedding rectification mechanism continuously transports query features to the target view distribution, explicitly compensating for distribution shifts. Extensive evaluations on the Aerial MVGL benchmark demonstrate that REFL achieves state-of-the-art performance, yielding an average R@1 of 44.83% and R@10 of 65.85%.

## 📝 Citation

If you find our work useful in your research, please consider citing our paper (BibTeX will be updated soon):

```bibtex
@inproceedings{ruan2026rectified,
  title={Rectified Embedding Flow Learning for Aerial Multi-view Geo-localization},
  author={Ruan, Hao and Lin, Jinliang and Lai, Yingxin and Luo, Zhiming and Li, Shaozi and Zang, Yu and Wang, Cheng},
  booktitle={European Conference on Computer Vision (ECCV)},
  year={2026}
}
