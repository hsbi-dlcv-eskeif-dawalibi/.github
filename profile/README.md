<p align="center">
  <img src="https://raw.githubusercontent.com/hsbi-dlcv-eskeif-dawalibi/.github/main/profile/banner.png" alt="HSBI Deep Learning for Computer Vision: Vision Transformers on 25 dog breeds" width="100%">
</p>

We study how efficiently an ImageNet-pretrained **Vision Transformer** can be adapted to a fine-grained task with little data, and how far it can then be compressed. The task is recognising the **25 dog breeds of [Oxford-IIIT Pet](https://www.robots.ox.ac.uk/~vgg/data/pets/)** (about 2,250 training images).

**Repository:** [`hunderassen-vit`](https://github.com/hsbi-dlcv-eskeif-dawalibi/hunderassen-vit)

## Research questions

| Station | Question | Methods | Status |
|:--|:--|:--|:--|
| **1 · Adaptation** | How efficiently can a pretrained ViT be adapted to a new task? | Linear probing, self-implemented LoRA and full fine-tuning of ViT-B/16, compared with pretrained ResNet-50 and ConvNeXt-T | In the repository |
| **2 · Compression** | How far can a ViT be shrunk with knowledge distillation without losing much accuracy? | DeiT-Ti and DeiT-S students, with and without a teacher | In the repository |
| **3 · Generalization** | How well can CLIP replace a ViT without task-specific training? | CNN, ViT and zero-shot CLIP | To follow |

Two further analyses ask [why all models exceed 90 %](https://github.com/hsbi-dlcv-eskeif-dawalibi/hunderassen-vit/blob/HEAD/results/why/REPORT.md) and [which image regions drive a decision](https://github.com/hsbi-dlcv-eskeif-dawalibi/hunderassen-vit/blob/HEAD/results/explain/REPORT.md).

## Headline results

Test split, mean ± standard deviation over 3 seeds. Model selection uses the validation split only.

**Station 1: adaptation** ([full report](https://github.com/hsbi-dlcv-eskeif-dawalibi/hunderassen-vit/blob/HEAD/results/ms1/REPORT.md))

| Method | Test accuracy (%) | Trainable parameters |
|:--|--:|--:|
| ViT-B/16, LoRA r=8 | 96.21 ± 0.24 | 0.314 M (0.36 %) |
| ViT-B/16, LoRA r=4 | 96.11 ± 0.21 | 0.167 M (0.19 %) |
| ViT-B/16, linear probing | 96.03 ± 0.12 | 0.019 M (0.02 %) |
| ViT-B/16, full fine-tuning | 95.39 ± 0.39 | 85.818 M (100.00 %) |
| ConvNeXt-T | 94.78 ± 0.46 | 27.839 M (100.00 %) |
| ResNet-50 | 94.22 ± 0.85 | 23.559 M (100.00 %) |

The gaps between LoRA r=8, LoRA r=4 and linear probing lie within the seed spread, so they are not interpreted as a ranking.

**Station 2: compression** ([full report](https://github.com/hsbi-dlcv-eskeif-dawalibi/hunderassen-vit/blob/HEAD/results/ms2/REPORT.md)). Test accuracy (%); the ViT teacher (LoRA r=4) reaches 96.11 ± 0.21.

| Student | Parameters | No distillation | ViT teacher | CNN teacher |
|:--|--:|--:|--:|--:|
| DeiT-S | 21.7 M | 92.73 ± 0.36 | 93.31 ± 0.19 | 93.63 ± 0.62 |
| DeiT-Ti | 5.5 M | 90.06 ± 0.59 | 90.61 ± 1.00 | 90.53 ± 0.91 |

Paired by seed, the gain from the ViT teacher exceeds two standard errors for both students; the gain from the CNN teacher stays within the noise.

## Explore

- [README](https://github.com/hsbi-dlcv-eskeif-dawalibi/hunderassen-vit#readme): overview and quick start
- [Architecture](https://github.com/hsbi-dlcv-eskeif-dawalibi/hunderassen-vit/blob/HEAD/docs/ARCHITECTURE.md) and [technical documentation](https://github.com/hsbi-dlcv-eskeif-dawalibi/hunderassen-vit/blob/HEAD/docs/TECHNICAL.md)
- Papers (LaTeX sources): [Station 1](https://github.com/hsbi-dlcv-eskeif-dawalibi/hunderassen-vit/tree/HEAD/paper/ms1) and [Station 2](https://github.com/hsbi-dlcv-eskeif-dawalibi/hunderassen-vit/tree/HEAD/paper/ms2)
- [How to contribute](https://github.com/hsbi-dlcv-eskeif-dawalibi/hunderassen-vit/blob/HEAD/CONTRIBUTING.md) and [how to cite](https://github.com/hsbi-dlcv-eskeif-dawalibi/hunderassen-vit/blob/HEAD/CITATION.cff)

Documentation, code and commit messages are in English; the two papers are written in German.

## Team

| Name | GitHub |
|:--|:--|
| Wael Eskeif | [@weski17](https://github.com/weski17) |
| Mohammad Tarek Dawalibi | [@Tareq1337](https://github.com/Tareq1337) |

## Academic context

Project work in the module *Deep Learning for Computer Vision* (Prof. Dr.-Ing. Jan Rexilius), M.Sc. Computer Science (Informatik), Hochschule Bielefeld (HSBI), Campus Minden, winter semester 2026/27.

Code is released under the [MIT License](https://github.com/hsbi-dlcv-eskeif-dawalibi/hunderassen-vit/blob/HEAD/LICENSE). The Oxford-IIIT Pet dataset (Parkhi et al., CVPR 2012) is licensed CC BY-SA 4.0 and is not part of the repository.
