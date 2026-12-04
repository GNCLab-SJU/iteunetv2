# ITE-UNetv2: Adaptive Identity Token Mixing for Efficient UAV Target Segmentation


## Overview

ITE-UNetv2 is a lightweight network for binary UAV target segmentation, extending [ITE-UNet](https://ieeexplore.ieee.org/document/11271203).

- **Adaptive token mixing:** each encoder block learns softmax-normalized weights for an identity branch and a 3×3 depthwise convolution branch.
- **ASPP bottleneck:** replaces SPP, with dilation rates 1, 2, 4 and 6.
- **Shallower encoder:** four levels (24, 48, 96, 192 channels).

<!-- Add the architecture figure (Figure 2) -->
![Architecture](assets/ITEUNetv2.png)

## Results

Test set of 2,000 images, input size 256×256. Runtime is measured on an RTX 4070 Ti SUPER.

| Model | IoU | Dice | Params (M) | FLOPs (G) | Runtime (ms) |
|---|---|---|---|---|---|
| U-Net | 0.8010 | 0.8792 | 31.04 | 54.74 | 4.126 |
| TransUNet | 0.8009 | 0.8794 | 3.63 | 33.44 | 3.920 |
| ThinDyUNet | 0.7490 | 0.8321 | 0.81 | 13.56 | 3.498 |
| ITE-UNet | 0.7957 | 0.8765 | 6.27 | 9.69 | 3.570 |
| **ITE-UNetv2** | **0.8054** | **0.8813** | 1.82 | **7.74** | **3.378** |

Compared with ITE-UNet, ITE-UNetv2 uses about 71% fewer parameters and 20% fewer FLOPs, with a modest accuracy gain.

### Ablation (validation set)

| Model | Remove deepest stage | ASPP | ITEv2 | IoU | Dice | Params (M) | FLOPs (G) |
|---|:-:|:-:|:-:|---|---|---|---|
| ITE-UNet | | | | 0.7973 | 0.8789 | 6.27 | 9.69 |
| Variant 1 | ✓ | | | 0.7473 | 0.8440 | 1.56 | 7.43 |
| Variant 2 | ✓ | ✓ | | 0.7597 | 0.8502 | 1.81 | 7.69 |
| ITE-UNetv2 | ✓ | ✓ | ✓ | 0.8035 | 0.8802 | 1.82 | 7.74 |

### Onboard inference

On a Jetson Orin Nano 8GB (JetPack 6.2, PyTorch 2.8, FP32), inference takes about 0.115 s per frame (~8.7 FPS), without TensorRT or FP16 optimization. The real-world evaluation is qualitative only.

## Dataset

We use the RGB images of the UAV Semantic Segmentation dataset by [Kim and Jang (2025)](https://doi.org/10.3390/app15137183).

| Split | Images |
|---|---|
| Train | 20,000 |
| Validation | 1,000 |
| Test | 2,000 |

Images are sampled without overlap between splits (random seed 42 for train and validation). Sampling is at image level, so visually related frames may appear across splits.

## Training setup

- PyTorch 2.8, CUDA 12.6
- Input size 256×256, random crop and horizontal flip
- Adam, learning rate 1e-4
- Binary cross-entropy loss
- 50 epochs, batch size 8
- Mixing parameters initialized to a = b = 0.5

## Code and weights

Installation, training, evaluation instructions and pretrained weights: **coming soon**.

## Citation

```bibtex
@unpublished{do_iteunetv2,
  title  = {{ITE-UNetv2}: Adaptive Identity Token Mixing for Efficient {UAV} Target Segmentation},
  author = {Do, Truong-Dong and Tran, Le-Anh and Park, Taegeun and Bae, Sangjun and Hong, Sung Kyung},
  note   = {Manuscript}
}
```

## Acknowledgments

This work was supported by the MSIT, Korea, under the ITRC support program (IITP-2026-RS-2024-00437494) supervised by the IITP; by the Basic Science Research Program through the NRF, funded by the Ministry of Education (2020R1A6A1A03038540); and by the Korea AeroSpace Administration (RS-2022-NR067078).
