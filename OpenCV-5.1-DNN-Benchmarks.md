This page holds the complete CPU inference benchmarks for the OpenCV 5.1 DNN engine, compared
against ONNX Runtime. For the summary and context, see the
[DNN section of the OpenCV 5.1 page](OpenCV-5.1#updated-dnn-module). The numbers for
OpenCV 5.0 are on the [OpenCV 5 DNN Benchmarks](OpenCV-5-DNN-Benchmarks) page.

## How to read these tables

* All numbers are **inference time in milliseconds (lower is better)**, the median of
  repeated runs.
* Columns:
  * **OpenCV**: the OpenCV DNN engine.
  * **ONNX Runtime (1.31.0)**: the official ONNX Runtime Python package with the CPU
    execution provider and all graph optimizations enabled.
* Both runtimes get the same input and use the same number of threads, equal to the number
  of logical CPUs of the machine. Threads are not pinned to cores.
* `error` marks a model that failed to run in that configuration.
* The outputs of both runtimes are compared with saved reference outputs. Models whose
  outputs differ are listed under each table.

## Test setup

* **OpenCV:** 5.x branch at commit
  [529546d](https://github.com/opencv/opencv/commit/529546d011a0d87bc5592fb131e4b835e96f2d9f)
  (2026-11-18), Release build of the core, imgproc, dnn and python3 modules, without CUDA,
  OpenCL or ONNX Runtime.
* **ONNX Runtime:** 1.31.0, CPU execution provider.

| Machine | CPU | Threads | Memory | OS | Compiler |
|---|---|---|---|---|---|
| Apple M5 | Apple M5 (MacBook Air) | 10 | 16 GB | macOS 26.7.3 | Apple clang 21 |
| AMD | AMD Ryzen 9 9950X, 16 cores | 32 | 123 GB | Linux 6.17 | GCC 13.3 |

---

## Apple M5

| Model | OpenCV | ONNX Runtime (1.31.0) |
|---|---|---|
| Qwen2.5-0.5B-Instruct (Q4) | 46.23 | 103.8 |
| BlazeFace | 1.56 | 1.22 |
| NanoTrack (backbone) | 1.75 | 1.77 |
| NanoTrack (head) | 0.92 | 0.70 |
| SwinIR | 1216 | 3530 |
| X-Feat | 11.17 | 31.23 |
| YuNet | 2.26 | 2.21 |
| AlexNet_ONNX | 6.85 | 14.26 |
| GoogLeNet_ONNX | 12.63 | 20.68 |
| SqueezeNet_ONNX | 3.73 | 3.69 |
| DenseNet121_ONNX | 20.82 | 43.64 |
| Inception_ONNX | 13.43 | 20.46 |
| ResNet50_QDQ | 11.62 | 25.90 |
| MobileNetv2 | 5.03 | 7.80 |
| EfficientNet | 11.64 | 27.36 |
| VIT_Base_Patch16_224 | 82.75 | 122.6 |
| DeiT_Tiny_Patch16_224 | 15.51 | 15.71 |
| MobileViT_XS | 13.52 | 26.10 |
| MobileViTv2_100 | 15.79 | 29.80 |
| BEiT_Base_Patch16_224 | 82.47 | 136.5 |
| YOLOv3 | 140.3 | 337.2 |
| YOLOv4 | 297.5 | 895.4 |
| YOLOv4_tiny | 17.31 | 31.64 |
| YOLOv5 | 17.85 | 47.67 |
| YOLOv8 | 25.40 | 82.21 |
| YOLOX | 67.67 | 170.8 |
| MobileNet_SSD_v1_ONNX | 11.25 | 33.28 |
| SFace | 3.94 | 15.86 |
| MPPalm | 4.76 | 14.72 |
| MPHand | 3.16 | 3.49 |
| MPPose | 5.15 | 12.92 |
| PPHumanSeg | 6.06 | 15.37 |
| CRNN | 5.22 | 5.22 |
| ppocr | 19.73 | 116.2 |
| VitTrack | 2.48 | 4.15 |
| BERT | 10.68 | 17.75 |
| FacePaint | 611.8 | 927.6 |
| RAFT | 726.9 | 2204 |
| NAFNet | 2911 | 4029 |
| U2 Net | 361.5 | 750.3 |
| Fast Neural Style | 55.25 | 136.3 |
| ResNet_18_v1 | 11.65 | 18.23 |
| ResNet_50_v1 | 22.50 | 38.75 |
| yolo26n | 25.82 | 60.79 |
| yolo26m_seg | 385.1 | 485.0 |
| BiRefNet | 46384 | 15742 |
| depth_anything | 463.1 | 651.7 |
| Dinov2 | 50.78 | 76.31 |
| Dinov3 | error | 123.2 |
| owlv2 | 4164 | 3150 |
| Segformer | 635.4 | 592.8 |
| SigLip | 193.2 | 145.1 |
| RetinaFACE | 105.0 | 133.7 |
| RTMPose | 20.34 | 31.76 |
| SAM2 ENCODER | 7275 | 7648 |
| SAM2 DECODER | 20.96 | 34.31 |
| SAM3 (Encoder) | 10028 | 10884 |
| SAM3 (Decoder) | 25.44 | 49.99 |
| trOCR (Encoder) | 410.9 | 525.0 |
| trOCR (Decoder) | error | error |
| Grounding DINO | 3146 | 4270 |
| RealEsrGAN | 2220 | 3361 |
| VIT_B_32 | 35.68 | 44.10 |
| RF-DETR | 360.8 | 678.1 |
| RT-DETR | 475.9 | 691.1 |
| BERT (128 tokens) | 115.2 | 92.46 |

Notes:

* Dinov3 does not load in OpenCV yet, because the `SplitToSequence` operation is not
  supported.
* trOCR (Decoder) failed in both runtimes on this machine.
* The SAM3 (Encoder) outputs of both runtimes differ from the reference.
* yolo26n, yolo26m_seg and Grounding DINO outputs are close to the reference but not within
  tolerance (correlation above 0.99).
* RF-DETR, RT-DETR and BERT (128 tokens) have no reference outputs, so their outputs were not
  checked.

---

## AMD

| Model | OpenCV | ONNX Runtime (1.31.0) |
|---|---|---|
| Qwen2.5-0.5B-Instruct (Q4) | 22.34 | 19.55 |
| BlazeFace | 0.88 | 1.29 |
| NanoTrack (backbone) | 0.94 | 0.93 |
| NanoTrack (head) | 0.54 | 0.70 |
| SwinIR | 798.4 | 1382 |
| X-Feat | 7.57 | 6.01 |
| YuNet | 1.22 | 1.30 |
| AlexNet_ONNX | 6.22 | 8.57 |
| GoogLeNet_ONNX | 3.92 | 3.90 |
| SqueezeNet_ONNX | 1.27 | 1.07 |
| DenseNet121_ONNX | 12.24 | 15.09 |
| Inception_ONNX | 4.65 | 4.05 |
| ResNet50_QDQ | 3.29 | 4.60 |
| MobileNetv2 | 2.14 | 1.68 |
| EfficientNet | 5.18 | 4.36 |
| VIT_Base_Patch16_224 | 24.04 | 26.75 |
| DeiT_Tiny_Patch16_224 | 4.72 | 4.91 |
| MobileViT_XS | 6.40 | 8.31 |
| MobileViTv2_100 | 7.39 | 8.40 |
| BEiT_Base_Patch16_224 | 25.15 | 33.80 |
| YOLOv3 | 45.33 | 29.02 |
| YOLOv4 | 107.7 | 177.6 |
| YOLOv4_tiny | 6.88 | 5.64 |
| YOLOv5 | 12.54 | 12.70 |
| YOLOv8 | 12.28 | 15.02 |
| YOLOX | 22.02 | 21.86 |
| MobileNet_SSD_v1_ONNX | 8.72 | 7.62 |
| SFace | 1.91 | 3.99 |
| MPPalm | 1.64 | 4.19 |
| MPHand | 1.30 | 1.28 |
| MPPose | 2.37 | 5.00 |
| PPHumanSeg | 2.06 | 2.55 |
| CRNN | 1.52 | 1.29 |
| ppocr | 19.38 | 21.66 |
| VitTrack | 1.13 | 1.28 |
| BERT | 9.79 | 11.55 |
| FacePaint | 334.4 | 371.6 |
| RAFT | 331.5 | 428.7 |
| NAFNet | 1782 | 1937 |
| U2 Net | 98.47 | 78.49 |
| Fast Neural Style | 15.17 | 22.23 |
| ResNet_18_v1 | 3.17 | 5.05 |
| ResNet_50_v1 | 7.99 | 6.47 |
| yolo26n | 11.66 | 13.32 |
| yolo26m_seg | 88.52 | 81.17 |
| BiRefNet | 4585 | 5515 |
| depth_anything | 80.99 | 120.2 |
| Dinov2 | 10.99 | 23.16 |
| Dinov3 | error | 28.43 |
| owlv2 | 576.1 | 1364 |
| Segformer | 158.7 | 181.2 |
| SigLip | 40.69 | 47.22 |
| RetinaFACE | 20.13 | 15.83 |
| RTMPose | 5.61 | 5.84 |
| SAM2 ENCODER | 1531 | 2298 |
| SAM2 DECODER | 12.79 | 11.26 |
| SAM3 (Encoder) | 5068 | 3851 |
| SAM3 (Decoder) | 17.74 | 16.50 |
| trOCR (Encoder) | 61.45 | 64.41 |
| trOCR (Decoder) | 34.18 | 13.56 |
| Grounding DINO | 1278 | 1467 |
| RealEsrGAN | 440.9 | 524.6 |
| VIT_B_32 | 10.88 | 13.79 |
| RF-DETR | 61.37 | 92.16 |
| RT-DETR | 115.7 | 78.41 |
| BERT (128 tokens) | 21.17 | 22.40 |

Notes:

* Dinov3 does not load in OpenCV yet, because the `SplitToSequence` operation is not
  supported.
* The SAM3 (Encoder) outputs of OpenCV differ from the reference.
* yolo26n, yolo26m_seg (both runtimes) and Grounding DINO (OpenCV) outputs are close to the
  reference but not within tolerance (correlation above 0.99).
* RF-DETR, RT-DETR and BERT (128 tokens) have no reference outputs, so their outputs were not
  checked.

---

*Back to the [OpenCV 5.1 release notes](OpenCV-5.1).*
