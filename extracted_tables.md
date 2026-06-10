# Extracted DiGSeg Comparison Tables

Sources:
- 7917_Diffusion_Model_as_a_Gene (2).pdf
- 1_SAGgUUn2fj.pdf

Notes: Y/N replaces check/cross marks from the PDF; higher-is-better arrows are omitted in CSV headers but preserved by metric names.

## Table 1a. Open-vocabulary segmentation benchmarks - CLIP ViT-L/14 block

| Method | Conference | VLM | Backbone | Training Dataset | Additional Dataset | A-847 | PC-459 | A-150 | PC-59 | Cityscapes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ODISE [82] | CVPR'23 | CLIP ViT-L/14 | Stable Diffusion | COCO-Panoptic | Y | 11.0 | 13.8 | 28.7 | 55.3 | - |
| OVSeg [44] | CVPR'23 | CLIP ViT-L/14 | Swin-B | COCO-Stuff | Y | 9.0 | 12.4 | 29.6 | 55.7 | - |
| SAN [83] | CVPR'23 | CLIP ViT-L/14 | Side Adapter | COCO-Stuff | Y | 12.4 | 15.7 | 29.9 | 51.8 | - |
| SCAN [46] | CVPR'24 | CLIP ViT-L/14 | Swin-B | COCO-Stuff | Y | 14.0 | 16.7 | 33.5 | 59.3 | - |
| CAT-Seg [11] | CVPR'24 | CLIP ViT-L/14 | - | COCO-Stuff | Y | 16.0 | 23.8 | 31.5 | 62.0 | - |
| MAFT+ [31] | ECCV'24 | ConvNeXt-L | - | COCO-Stuff | Y | 15.1 | 21.6 | 36.1 | 59.4 | - |
| SED [79] | CVPR'24 | CLIP ConvNeXt-L | - | COCO-Stuff | Y | 13.9 | 22.6 | 35.2 | 60.6 | - |
| Mask-Adapter [43] | CVPR'25 | CLIP ConvNeXt-L | - | COCO-Stuff | Y | 16.2 | 22.7 | 38.2 | 60.4 | 37.9 |
| Seg4Diff [34] | NeurIPS'25 | CLIP ViT-L/14 | Stable Diffusion | COCO-Stuff | Y | - | - | 35.2 | 51.2 | 26.0 |
| HyperCLIP [53] | CVPR'25 | CLIP ViT-L/14 | - | COCO-Stuff | Y | 16.3 | 24.1 | 38.2 | 64.2 | - |
| OVSNet [47] | ICCV'25 | CLIP ViT-L/14 | ResNet-101c | COCO-Stuff | Y | 16.2 | 23.5 | 37.1 | 62.0 | - |
| DPSeg [94] | CVPR'25 | CLIP ConvNeXt-L | - | COCO-Stuff | Y | 15.7 | 24.1 | 37.1 | 62.3 | - |
| SemLA [54] | CVPR'25 | CLIP ConvNeXt-L | - | COCO-Stuff | Y | - | - | 36.9 | 62.2 | - |
| ESC-Net [38] | CVPR'25 | CLIP ViT-L/14 | - | COCO-Stuff | Y | 18.1 | 27.0 | 41.8 | 65.6 | - |
| DiGSeg (ours) | - | CLIP ViT-L/14 | Stable Diffusion | COCO-Stuff | N | 19.9 | 29.2 | 43.2 | 68.4 | 38.5 |
| Improvement | - | - | - | - | - | +1.8 | +2.2 | +1.4 | +2.8 | +0.6 |

## Table 1b. Open-vocabulary segmentation benchmarks - CLIP ViT-B/16 block

| Method | Conference | VLM | Backbone | Training Dataset | Additional Dataset | A-847 | PC-459 | A-150 | PC-59 | Cityscapes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| OVSeg [44] | CVPR'23 | CLIP ViT-B/16 | ResNet-101c | COCO-Stuff | Y | 7.1 | 11.0 | 24.8 | 53.3 | - |
| SCAN [46] | CVPR'24 | CLIP ViT-B/16 | Swin-B | COCO-Stuff | Y | 10.8 | 13.2 | 30.8 | 58.4 | - |
| EBSeg [60] | CVPR'24 | CLIP ViT-B/16 | SAM ViT-B | COCO-Stuff | Y | 11.1 | 17.3 | 30.0 | 56.7 | - |
| SED [79] | CVPR'24 | ConvNeXt-B | - | COCO-Stuff | Y | 11.4 | 18.6 | 31.6 | 57.3 | - |
| CAT-Seg [11] | CVPR'24 | CLIP ViT-B/16 | - | COCO-Stuff | Y | 12.0 | 19.0 | 31.8 | 57.5 | - |
| OPMapper [73] | NeurIPS'25 | CLIP ViT-B/16 | Swin-B | COCO-Stuff | Y | - | - | 31.0 | 58.3 | - |
| ESC-Net [38] | CVPR'25 | CLIP ViT-B/16 | - | COCO-Stuff | Y | 13.3 | 21.1 | 35.6 | 59.0 | - |
| HyperCLIP [53] | CVPR'25 | CLIP ViT-B/16 | - | COCO-Stuff | Y | 12.3 | 19.2 | 32.1 | 58.5 | - |
| Mask-Adapter [43] | CVPR'25 | CLIP ConvNeXt-B | - | COCO-Stuff | Y | 14.2 | 17.9 | 35.6 | 58.4 | 35.2 |
| DPSeg [94] | CVPR'25 | CLIP ConvNeXt-B | - | COCO-Stuff | Y | 12.5 | 20.1 | 33.3 | 58.4 | - |
| DiGSeg (ours) | - | CLIP ViT-B/16 | Stable Diffusion | COCO-Stuff | N | 17.5 | 23.1 | 37.2 | 62.7 | 36.5 |
| Improvement | - | - | - | - | - | +3.3 | +2.0 | +1.6 | +3.7 | +1.3 |

## Table 2. Semantic segmentation

| Method | Conference | COCO input size | COCO mIoU | ADE20K input size | ADE20K mIoU |
| --- | --- | --- | --- | --- | --- |
| SegFormer-B5 [80] | NeurIPS'21 | 512^2 | 46.7 | 640^2 | 51.8 |
| Mask2Former-Swin-L [9] | CVPR'22 | - | - | 640^2 | 57.3 |
| OneFormer [29] | CVPR'23 | - | - | 640^2 | 57.0 |
| LDMSeg [69] | ECCV'24 | - | - | 512^2 | 52.2 |
| PEM [6] | CVPR'24 | - | - | 512^2 | 45.5 |
| FeedFormer-B2 [61] | AAAI'24 | - | - | 512^2 | 48.0 |
| CGRSeg-L [51] | ECCV'24 | 512^2 | 46.0 | 512^2 | 48.3 |
| VWFormer-B5 [86] | ICLR'24 | 512^2 | 48.0 | 512^2 | 54.7 |
| SegMAN [19] | CVPR'25 | 512^2 | 48.2 | 512^2 | 53.2 |
| EoMT [33] | CVPR'25 | 512^2 | 48.7 | 512^2 | 57.1 |
| OffSeg-L [90] | ICCV'25 | 512^2 | 46.0 | 512^2 | 48.5 |
| MambaVision-B [25] | CVPR'25 | - | - | 512^2 | 49.1 |
| DiGSeg (ours) | - | 512^2 | 50.8 | 512^2 | 58.6 |
| Improvement | - | - | +2.1 | - | +1.3 |

## Table 3. DeepGlobe road segmentation

| Method | IoU_road | Precision | Recall | F1 |
| --- | --- | --- | --- | --- |
| DDCTNet [20] | 64.27 | 79.02 | 78.10 | 78.24 |
| Unet [57] | 62.94 | - | - | - |
| D-LinkNet [98] | 63.00 | - | - | - |
| CoANet [48] | 60.65 | 76.98 | 72.34 | 74.61 |
| SGCN [97] | 53.92 | 72.95 | 68.25 | 72.31 |
| DeepLabv3 [74] | 61.97 | 77.26 | 74.09 | 75.64 |
| Segroad [65] | 66.23 | - | - | - |
| CGC-Net [95] | 68.80 | 82.67 | 80.39 | 81.51 |
| SegMAN | 48.12 | 70.25 | 68.10 | 69.16 |
| EoMT | 52.52 | 72.88 | 71.35 | 72.10 |
| OffSeg | 51.75 | 72.10 | 70.85 | 71.46 |
| MambaVision | 57.28 | 75.32 | 74.50 | 74.91 |
| DiGSeg (ours) | 65.78 | 79.93 | 78.92 | 78.79 |
| Improvement | +8.50 | +4.61 | +4.42 | +3.88 |

## Table 4. Ablation on noise schedule

| Method | COCO | ADE20K |
| --- | --- | --- |
| Standard Gaussian noise | 48.9 | 56.7 |
| w/ Annealed noise | 49.2 | 57.1 |
| w/ Multi-resolution noise | 49.7 | 57.6 |
| w/ Multi-res. + Ann. (ours) | 50.8 | 58.6 |

## Table 5. Cross-domain evaluation

| COCO training | ADE20K training | E-Step | Cityscapes | BDD100K |
| --- | --- | --- | --- | --- |
| N | Y | 1x1 | 41.22 | 37.55 |
| N | Y | 8x2 | 43.58 | 37.64 |
| Y | N | 1x1 | 37.80 | 35.76 |
| Y | N | 8x2 | 38.51 | 36.42 |
| Y | Y | 1x1 | 38.74 | 36.89 |
| Y | Y | 8x2 | 39.04 | 37.21 |

## Table 6. Ablation on E-Step scheduling

| E-Step | COCO | ADE20K | FPS |
| --- | --- | --- | --- |
| 1x1 | 48.2 | 56.8 | 11.27 |
| 1x2 | 48.5 | 57.1 | 10.61 |
| 4x2 | 50.5 | 58.5 | 5.82 |
| 8x2 | 50.8 | 58.6 | 3.15 |
| 20x50 (w/o trailing) | 50.9 | 58.8 | 0.12 |

## Rebuttal table. MoNuSeg results

| Method | Conf | Dice | mIoU |
| --- | --- | --- | --- |
| MedT | MICCAI'21 | 79.55 | 66.17 |
| SegDiff | - | 81.59 | 69.00 |
| cDAL | MICCAI'24 | 82.94 | 70.96 |
| SAMPO | MedIA'26 | 81.83 | 69.25 |
| SegMAN | CVPR'25 | 74.17 | 58.94 |
| EoMT | CVPR'25 | 74.82 | 59.77 |
| SAM2 | ICLR'25 | 44.51 | 29.81 |
| SAM3 | ICLR'26 | 51.56 | 45.75 |
| DiGSeg | - | 78.27 | 64.29 |
| DiGSeg w/ threshold search | - | 79.84 | 66.44 |
| DiGSeg w/ BiomedCLIP | - | 84.56 | 73.25 |

## Rebuttal table. Data-efficiency / speed comparison

| Method | FPS | mIoU |
| --- | --- | --- |
| ODISE | 0.18 | 28.7 |
| Seg4Diff | 0.30 | 35.2 |
| Mask2Former-Swin-L | 9.0 | 57.3 |
| SegFormer-B5 | 9.8 | 51.8 |
| DiGSeg (8x2 E-Step) | 3.15 | 58.6 |

## Rebuttal table. SAM/VLM comparison on ADE20K

| Method | Type | mIoU |
| --- | --- | --- |
| SAM (SSA) | SAM | 48.9 |
| Grounded-SAM | SAM+VLM | ~57.0 |
| CAT-Seg | VLM | 31.5 |
| ESC-Net | SAM+VLM | 41.8 |
| DiGSeg (ours) | Diffusion | 58.6 |

## Rebuttal table. SD3 MMDiT vs SDv2 U-Net backbone

| Backbone | A-150 | A-847 | ADE20K |
| --- | --- | --- | --- |
| DiGSeg (SD3 MMDiT) | 31.7 | 14.2 | 46.4 |
| DiGSeg (SDv2 U-Net) | 43.2 | 19.9 | 58.6 |