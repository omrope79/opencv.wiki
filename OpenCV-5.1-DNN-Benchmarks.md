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

* **OpenCV:** 5.1.0 release
  ([e4f78fb](https://github.com/opencv/opencv/commit/e4f78fbcf1a773fbed69e14500e8b734963eb585)),
  Release build of the core, imgproc, dnn and python3 modules, without CUDA, OpenCL or
  ONNX Runtime.
* **ONNX Runtime:** 1.31.0, CPU execution provider.

| Machine | CPU | Threads | Memory | OS | Compiler |
|---|---|---|---|---|---|
| Apple M5 | Apple M5 (MacBook Air) | 10 | 16 GB | macOS 26.7.3 | Apple clang 21 |
| AMD | AMD Ryzen 9 9950X, 16 cores | 32 | 123 GB | Linux 6.17 | GCC 13.3 |

---

## Apple M5

| Model | OpenCV | ONNX Runtime (1.31.0) |
|---|---|---|
| Qwen2.5-0.5B-Instruct (Q4) | 43.77 | 51.07 |
| BlazeFace | 1.40 | 1.05 |
| NanoTrack (backbone) | 1.83 | 1.44 |
| NanoTrack (head) | 0.92 | 0.59 |
| SwinIR | 1259 | 1741 |
| X-Feat | 11.35 | 19.77 |
| YuNet | 2.02 | 1.46 |
| AlexNet_ONNX | 7.07 | 9.67 |
| GoogLeNet_ONNX | 12.42 | 16.31 |
| SqueezeNet_ONNX | 3.64 | 3.45 |
| DenseNet121_ONNX | 20.99 | 34.31 |
| Inception_ONNX | 13.57 | 14.18 |
| ResNet50_QDQ | 11.71 | 9.68 |
| MobileNetv2 | 4.74 | 4.54 |
| EfficientNet | 11.39 | 22.96 |
| VIT_Base_Patch16_224 | 83.44 | 86.29 |
| DeiT_Tiny_Patch16_224 | 15.08 | 13.42 |
| MobileViT_XS | 13.57 | 21.22 |
| MobileViTv2_100 | 15.63 | 19.34 |
| BEiT_Base_Patch16_224 | 83.87 | 100.9 |
| YOLOv3 | 142.9 | 187.2 |
| YOLOv4 | 298.0 | 600.5 |
| YOLOv4_tiny | 17.36 | 23.89 |
| YOLOv5 | 17.45 | 33.46 |
| YOLOv8 | 24.36 | 43.03 |
| YOLOX | 65.77 | 104.9 |
| MobileNet_SSD_v1_ONNX | 11.87 | 16.93 |
| SFace | 4.10 | 8.11 |
| MPPalm | 4.76 | 7.57 |
| MPHand | 2.85 | 2.91 |
| MPPose | 4.93 | 6.40 |
| PPHumanSeg | 5.80 | 8.80 |
| CRNN | 5.46 | 6.13 |
| ppocr | 19.30 | 54.04 |
| VitTrack | 2.27 | 2.00 |
| BERT | 10.31 | 11.15 |
| FacePaint | 570.3 | 667.1 |
| RAFT | 650.6 | 1381 |
| NAFNet | 2378 | 2457 |
| U2 Net | 302.8 | 533.2 |
| Fast Neural Style | 45.91 | 89.16 |
| ResNet_18_v1 | 10.33 | 12.29 |
| ResNet_50_v1 | 20.76 | 35.16 |
| yolo26n | 24.47 | 42.37 |
| yolo26m_seg | 315.7 | 335.4 |
| BiRefNet | 40564 | 11447 |
| depth_anything | 369.8 | 354.8 |
| Dinov2 | 42.73 | 58.92 |
| Dinov3 | error | 106.8 |
| owlv2 | 3277 | 2264 |
| Segformer | 498.2 | 406.4 |
| SigLip | 160.2 | 151.0 |
| RetinaFACE | 86.16 | 85.59 |
| RTMPose | 18.32 | 26.73 |
| SAM2 ENCODER | 5780 | 4243 |
| SAM2 DECODER | 18.55 | 23.05 |
| SAM3 (Encoder) | 8489 | 6598 |
| SAM3 (Decoder) | 22.49 | 40.07 |
| trOCR (Encoder) | 331.3 | 280.6 |
| trOCR (Decoder) | 39.03 | 37.30 |
| Grounding DINO | 2441 | 2246 |
| RealEsrGAN | 1827 | 1549 |
| VIT_B_32 | 36.91 | 24.17 |
| RF-DETR | 292.7 | 333.8 |
| RT-DETR | 379.2 | 337.9 |
| BERT (128 tokens) | 88.80 | 68.88 |

Notes:

* Dinov3 does not load in OpenCV yet, because the `SplitToSequence` operation is not
  supported.
* The SAM3 (Encoder) outputs of both runtimes differ from the reference.
* yolo26n (OpenCV), yolo26m_seg and Grounding DINO (both runtimes) outputs are close to the
  reference but not within tolerance (correlation above 0.99).
* RF-DETR, RT-DETR and BERT (128 tokens) have no reference outputs, so their outputs were not
  checked.

---

## AMD

| Model | OpenCV | ONNX Runtime (1.31.0) |
|---|---|---|
| Qwen2.5-0.5B-Instruct (Q4) | 22.63 | 19.55 |
| BlazeFace | 0.85 | 1.31 |
| NanoTrack (backbone) | 0.83 | 0.83 |
| NanoTrack (head) | 0.38 | 0.63 |
| SwinIR | 791.1 | 1414 |
| X-Feat | 7.40 | 6.03 |
| YuNet | 1.31 | 1.31 |
| AlexNet_ONNX | 6.22 | 7.05 |
| GoogLeNet_ONNX | 3.86 | 4.12 |
| SqueezeNet_ONNX | 1.24 | 1.06 |
| DenseNet121_ONNX | 12.35 | 15.75 |
| Inception_ONNX | 4.65 | 4.15 |
| ResNet50_QDQ | 3.31 | 4.84 |
| MobileNetv2 | 2.15 | 1.73 |
| EfficientNet | 5.06 | 4.56 |
| VIT_Base_Patch16_224 | 23.15 | 25.86 |
| DeiT_Tiny_Patch16_224 | 4.41 | 5.13 |
| MobileViT_XS | 6.58 | 8.00 |
| MobileViTv2_100 | 7.58 | 8.97 |
| BEiT_Base_Patch16_224 | 24.08 | 27.48 |
| YOLOv3 | 45.50 | 33.51 |
| YOLOv4 | 107.7 | 157.3 |
| YOLOv4_tiny | 6.78 | 5.20 |
| YOLOv5 | 12.16 | 12.42 |
| YOLOv8 | 12.06 | 15.09 |
| YOLOX | 22.03 | 23.29 |
| MobileNet_SSD_v1_ONNX | 8.76 | 7.37 |
| SFace | 1.86 | 3.94 |
| MPPalm | 1.62 | 4.27 |
| MPHand | 1.21 | 1.22 |
| MPPose | 2.59 | 5.11 |
| PPHumanSeg | 2.09 | 2.81 |
| CRNN | 1.41 | 1.44 |
| ppocr | 19.53 | 22.02 |
| VitTrack | 1.12 | 1.47 |
| BERT | 9.74 | 11.54 |
| FacePaint | 324.6 | 377.2 |
| RAFT | 328.7 | 423.5 |
| NAFNet | 1796 | 1898 |
| U2 Net | 100.9 | 75.30 |
| Fast Neural Style | 15.21 | 21.03 |
| ResNet_18_v1 | 3.25 | 4.99 |
| ResNet_50_v1 | 7.94 | 6.41 |
| yolo26n | 11.62 | 15.89 |
| yolo26m_seg | 88.10 | 78.25 |
| BiRefNet | 4611 | 5608 |
| depth_anything | 80.55 | 112.7 |
| Dinov2 | 11.29 | 23.85 |
| Dinov3 | error | 27.37 |
| owlv2 | 584.2 | 1311 |
| Segformer | 158.4 | 203.2 |
| SigLip | 40.04 | 47.24 |
| RetinaFACE | 19.92 | 15.97 |
| RTMPose | 5.63 | 5.88 |
| SAM2 ENCODER | 1523 | 2200 |
| SAM2 DECODER | 12.45 | 10.88 |
| SAM3 (Encoder) | 5096 | 3926 |
| SAM3 (Decoder) | 17.61 | 16.09 |
| trOCR (Encoder) | 62.03 | 79.73 |
| trOCR (Decoder) | 34.45 | 14.02 |
| Grounding DINO | 1269 | 1454 |
| RealEsrGAN | 429.4 | 498.0 |
| VIT_B_32 | 11.18 | 13.64 |
| RF-DETR | 61.18 | 85.84 |
| RT-DETR | 114.5 | 82.96 |
| BERT (128 tokens) | 21.44 | 22.46 |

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
