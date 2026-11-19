This page describes new features and other notable changes in OpenCV 5.1, the first feature
update of the 5.x series, released in November 2026.

The complete list of changes, with a link to every pull request, is in the
[change log](OpenCV-Change-Logs#version510).

---

## What changed from 5.0 to 5.1

OpenCV 5.0 introduced a new DNN engine next to the classic one, a reworked core with new data
types and N-D arrays, and a large cleanup of the 4.x code base. OpenCV 5.1 builds on that.
The classic DNN engine is gone, and the new engine now runs on NVIDIA GPUs as well as on CPU.
Core gained a broadcasting element-wise engine and a full set of N-D array operations, text
rendering handles complex scripts, and new 3D tools arrived, from an OpenGL visualizer to
visual odometry.

Most code written for 5.0 builds and runs on 5.1 unchanged. The exceptions are listed under
[Cleanup](#cleanup) and in the "Migration notes" part of the
[change log](OpenCV-Change-Logs#version510).

---

## Release highlights

### General changes

* **One DNN engine, on CPU and GPU.** Every ONNX and TFLite model runs on the new engine,
  which now has a CUDA backend. See [Updated DNN module](#updated-dnn-module).
* **Consistent saturation.** 32-bit integer add and subtract now saturate. `cvRound`,
  `cvFloor`, `cvCeil` and `saturate_cast` saturate out-of-range values on every platform
  instead of giving platform-dependent results
  [#29426](https://github.com/opencv/opencv/issues/29426), [#30007](https://github.com/opencv/opencv/issues/30007).
* **IPP moved into HAL.** Intel IPP calls in imgproc and core now go through the HAL
  interface, the same way other vendor libraries plug into OpenCV. `cv::ipp::useIPP()`
  switches all of them on and off at runtime.
* **Behavior changes worth checking:**
    * `Net::forward()` keeps the output type of the model. Models that declare FP16 or BF16
      outputs now return FP16 or BF16 `Mat`s; the high-level `Model` classes still return
      float [#30182](https://github.com/opencv/opencv/issues/30182).
    * `~` and `bitwise_not` on `CV_Bool` are a logical NOT.
    * In Python, `int64` NumPy arrays whose values do not fit into `int32` become `CV_64S`
      instead of being truncated to `CV_32S`, and a `Mat` with a zero-length dimension comes
      back as an empty array of that shape instead of `None`.
    * `WITH_UNIFONT` is now `OFF` by default.
* **Third-party updates:** IPP 2026.1.0, KleidiCV 26.09, libtiff 4.7.2, and FFmpeg 9.0.2 in
  the Windows build.

### Cleanup

* **The classic DNN engine has been removed.** `cv::dnn::EngineType` now has three values:
  `ENGINE_AUTO` (0, default), `ENGINE_OPENCV` (1) and `ENGINE_ORT` (2). Code that passes
  `ENGINE_CLASSIC` or `ENGINE_NEW` has to switch to one of these. The numbers changed too, so
  if you set `OPENCV_FORCE_DNN_ENGINE` in your environment, check it: `1` now selects the
  OpenCV engine and `2` selects ONNX Runtime
  [#29341](https://github.com/opencv/opencv/issues/29341).
* **The TensorFlow importer has been removed.** `readNetFromTensorflow()` is gone; convert
  TensorFlow models to ONNX, for example with tf2onnx. ONNX and TFLite remain supported. The
  `dnn_superres` module in opencv_contrib now loads ONNX models only
  [#29474](https://github.com/opencv/opencv/issues/29474). The last Caffe protobuf leftovers
  were removed as well.
* **Core API.** The `Mat_ << a, b, c` comma initializer has been removed, and `transposeND`
  is deprecated in favor of the N-D `cv::transpose`.
* **Calibration flags.** `CALIB_DISABLE_SCHUR_COMPLEMENT` has a new value, because the old one
  collided with `CALIB_TILTED_MODEL`. Numeric fisheye flags saved by 4.x are rejected with an
  error instead of being silently misread.
* **Headers.** Public geometry headers no longer include `logger.hpp`.

---

## Updated Core module

* **Broadcasting element-wise engine.** Arithmetic, comparison and math functions run on a
  new engine that broadcasts operands NumPy-style. On top of it, `cv::texpr` lets you write
  an expression such as `a*alpha + b*beta + gamma` and have it executed as one fused kernel
  instead of a chain of temporary matrices. The DNN element-wise layers use the same engine.

* **FP8 data types.** Two FP8 depths were added, `CV_8F_E4M3FN` and `CV_8F_E4M3FNUZ`, with
  SIMD conversions and support in the common core functions (split/merge, LUT, norm,
  minMaxLoc, countNonZero, `FileStorage` and others).

* **N-D array API.** `cv::concat`, `cv::split`, `cv::slice`, `cv::repeat`, `cv::reshape` and
  `cv::transpose` (with an arbitrary axis order) work on N-dimensional arrays, and
  `cv::squeeze`, `cv::unsqueeze` and `cv::flatten` were added. `cv::reduce` takes
  `ReduceParams` for reductions over any set of axes and gained `REDUCE_PROD`, `REDUCE_L1`,
  `REDUCE_L2`, `REDUCE_LOG_SUM` and `REDUCE_LOG_SUM_EXP`.

* **CUDA-backed `UMat`.** `cv::cuda::getCudaAllocator()` gives `UMat` a CUDA memory allocator
  with explicit host-device transfers.

* **Performance.**
    * DFT and DCT were rewritten with universal intrinsics and parallelized, and so was
      `matchTemplate`.
    * `norm`, `batchDistance` and Hamming distance are vectorized, which speeds up ORB and
      BRISK matching.
    * `findNonZero` on 8-bit masks is up to 15x faster on sparse input.
    * `sum`, `minMaxLoc` and `countNonZero` have AVX-512 paths, and `sort` runs in parallel.

* **Masks of type `CV_Bool`** are now accepted by distanceTransform, connectedComponents,
  morphology, matchTemplate, SIFT, inpaint, boundingRect and findTransformECC.

---

## Updated Imgproc module

* **Text rendering based on HarfBuzz.** The 5.0 page noted that scripts needing complex
  shaping, such as Arabic and Devanagari, were not rendered correctly. With HarfBuzz they are,
  and font ligatures work as well. The rendering code also got smaller: the italic and Unicode
  fonts are optional, and `cv::FontFace::setBuiltinFont` selects the built-in font.

* **`cv::alphaComposite`** blends images with the Porter-Duff compositing operators.

* **Oklab color space.** `cvtColor` converts between RGB/BGR and Oklab.

* **IPP through HAL.** resize, cvtColor, the filters, Canny, threshold, matchTemplate and
  other functions reach IPP through the HAL interface instead of calling it directly.

* **Faster without IPP.** Functions that used to rely on IPP for speed got vectorized code
  paths for platforms that do not have it, Windows on ARM in particular: Laplacian, pyrUp,
  pyrDown, adaptiveThreshold, calcHist, boxFilter and blur.

---

## Updated DNN module

* **CUDA backend.** In 5.0 the new engine was CPU-only; in 5.1 it also runs on NVIDIA GPUs.
  The CUDA backend executes the graph op by op on `UMat` device buffers, covers transformer
  layers and can replay the whole network as a CUDA Graph. cuDNN's graph API with
  runtime-compiled kernels is available through the `WITH_CUDNNJIT` CMake option. ResNet-50
  runs in 0.80 ms on an RTX PRO 6000 Blackwell, against 0.88 ms for the ONNX Runtime CUDA
  execution provider [#30439](https://github.com/opencv/opencv/issues/30439).

* **ONNX coverage.** The engine now passes 83.9% of the ONNX backend scoreboard, up from
  64% in 5.0. New layers include Scan, LpPool, CumProd, BitCast, inverse real DFT,
  ImageDecoder and Compress, and many existing ones (Resize, GridSample, GRU, LSTM, Attention,
  PRelu, Softmax and more) were brought in line with the specification.

* **Better LLM and VLM support.**
    * `Net::reserveKVCache()` pre-allocates the attention KV cache, which makes token
      generation up to 4.95x faster.
    * Attention gained past/present KV cache inputs; LinearAttention and FlexAttention were
      added; GroupQueryAttention supports rotary embeddings, which Granite-Docling and
      PaddleOCR-VL need.
    * `cv::dnn::Tokenizer` now has WordPiece and Unigram methods, so BERT and ALBERT tokenize
      out of the box.
    * Quantized and low-precision models: com.microsoft `MatMulNBits`, DynamicQuantizeLinear,
      ConvInteger, MatMulInteger, and FP8, FP4, INT4/UINT4 and E8M0 data types.
    * External weights are memory-mapped instead of read into memory, which cuts peak memory
      when loading large models.

* **Faster CPU inference.** A long list of optimizations landed in this release. A few
  representative numbers:
    * Graph fusion was rewritten into one backend-agnostic pass: MPHand is up to 2.27x
      faster, EfficientNet 1.96x.
    * More operations stay in the blocked memory layout: RAFT 1.40x, DenseNet121 1.44x faster.
    * Convolution work is split between threads according to its size: MPPose 1.64x, MPPalm
      1.45x, YuNet 1.33x faster.
    * LSTM was reworked: CRNN went from 17.5 ms to 2.8 ms.
    * ConvTranspose now uses MLAS GEMM: the SAM2 decoder went from 68.5 ms to 36.8 ms on one
      thread.
    * int8 inference: DenseNet121 int8 is 7.4x faster, with AVX-VNNI depthwise convolution
      and multi-threaded MatMul.

* **Other changes.**
    * The TFLite importer runs more models on the new engine, including YOLO.
    * `blobFromImage`, `blobFromImages` and `Image2BlobParams` take an `interpolation`
      parameter; pass `INTER_LINEAR_EXACT` for bit-exact preprocessing.

### Performance

The numbers below are inference time in **milliseconds (lower is better)**.
**ONNX Runtime (1.31.0)** is the official Python package with the CPU execution provider.
Both runtimes use all logical CPUs of the machine. A representative selection is shown here;
see the [complete benchmark tables](OpenCV-5.1-DNN-Benchmarks) for every model, the test
setup and output checks.

<!-- TODO: Intel i9 and Intel i7 tables -->

**Apple M5**

| Model | OpenCV | ONNX Runtime (1.31.0) |
|---|---|---|
| MobileNetv2 | 5.03 | 7.80 |
| ResNet_50_v1 | 22.50 | 38.75 |
| YOLOv8 | 25.40 | 82.21 |
| VIT_Base_Patch16_224 | 82.75 | 122.6 |
| SAM2 ENCODER | 7275 | 7648 |

**AMD Ryzen 9 9950X**

| Model | OpenCV | ONNX Runtime (1.31.0) |
|---|---|---|
| MobileNetv2 | 2.14 | 1.68 |
| ResNet_50_v1 | 7.99 | 6.47 |
| YOLOv8 | 12.28 | 15.02 |
| VIT_Base_Patch16_224 | 24.04 | 26.75 |
| SAM2 ENCODER | 1531 | 2298 |

**[View complete benchmark tables →](OpenCV-5.1-DNN-Benchmarks)**

---

## Updated Features module

* **`cv::XFeat`**, a lightweight DNN-based feature detector and descriptor.
* **SIFT on OpenCL.** SIFT detection and description on `UMat` input run on OpenCL, up to
  1.87x faster than the CPU path at 1080p.
* **LightGlue with DISK.** `LightGlueMatcher` works with DISK features (`LG_DISK`) as well as
  ALIKED, and `setKeypointNormalization()` adds the keypoint normalization used by the
  reference LightGlue implementation.

---

## Updated Calibration and Geometry modules

* `calibrateHandEye` and `calibrateRobotWorldHandEye` are available from Python.
* `calibrateCamera`, `stereoCalibrate` and related functions accept `float64` points.
* The Schur complement calibration solver is now deterministic and 1.45x faster with
  32 threads.
* Fisheye extrinsic refinement handles ill-conditioned views better.

---

## Updated Video I/O and Image codecs

* **Camera enumeration.** `cv::videoio_registry::enumerateDevices()` lists the cameras
  available to each backend, and the new `opencv_camera_enumerate` tool prints them from the
  command line. Aravis cameras are included.
* **Encoder controls in VideoWriter.** With the FFmpeg and GStreamer backends you can set
  bitrate, CRF, preset, GOP size and pixel format.
* **FFmpeg 9.0** is supported, and the Windows FFmpeg build was updated to 9.0.2, which also
  fixes slow AV1 decoding.
* **AVIF and TIFF.** 16-bit AVIF images can be read and written (libavif 1.4.0 or newer), and
  the AVIF alpha plane has its own quality setting (`IMWRITE_AVIF_ALPHA_QUALITY`).
  `IMWRITE_TIFF_COMPRESSION_LEVEL` controls DEFLATE, LZMA, ZSTD and WebP compression in TIFF.

---

## Updated Python bindings

* **Exact NumPy dtypes for bfloat16 and float8.** After `cv.setUseExactNumpyDtypes()`,
  `CV_16BF` and the FP8 depths map to the matching NumPy dtypes from the ml_dtypes package.
* **Typing stubs** describe optional outputs, scalars and NumPy input more accurately, so
  type checkers report fewer false errors.

---

## Platform support

* **Windows on ARM.**
    * The parallel_for_ issue with PPL auto-partitioning mentioned in the 5.0 release notes
      has been fixed [#29833](https://github.com/opencv/opencv/issues/29833), so building with
      OpenMP is no longer needed as a workaround.
    * An ArmPL HAL backend accelerates `gemm`, `SVD` and `invert`.
    * MLAS is used for DNN with MSVC, and OpenCV can be built with clang-cl together with the
      KleidiCV HAL.
* **RISC-V.** RVV code paths were added across core, imgproc, video and DNN: convolution
  (including Winograd), GEMM, int8 convolution, normalization layers, optical flow and more.
* **AArch64.** A cache-friendly blocked Winograd convolution makes DM-Count 1.47x faster.

---

## New in OpenCV 5.1

* **Linear assignment solver.** `cv::linearAssignment()` solves rectangular assignment
  problems with the Jonker-Volgenant algorithm, for example matching tracks to detections in
  a multi-object tracker [#29963](https://github.com/opencv/opencv/issues/29963).
* **3D visualizer.** `cv::viz3d` is a new OpenGL-based viewer for meshes, point clouds, RGB-D
  frames and camera trajectories.
* **3D Gaussian Splatting.** `cv::loadGaussianSplats` loads splat scenes, and viz3d renders
  them.
* **Monocular visual odometry.** `cv::slam::VisualOdometry` is the first step toward SLAM in
  OpenCV.
* **Point cloud processing:** outlier removal, normal orientation, Ball-Pivoting meshing and
  bounding volumes.
* **ColorHashTSDF**, a TSDF volume type that combines hashed storage with color.

---

## Revised samples

* The object detection samples use a Darknet-converted ONNX model for YOLOv3, which gives
  better results.
* A new Qwen3-TTS text-to-speech sample shows `MatMulNBits` quantized models running on the
  DNN engine.
* The Python HoughLines/HoughLinesP and odometry samples were updated for 5.x, and the
  OpenGL samples build again with GCC 15.

---

## Updated documentation

* New tutorials cover pre-built binaries and convex hull, and new pages describe the HAL and
  the DNN engine. The universal intrinsics tutorial was extended.
* The core documentation explains the `Mat::type()` bit layout and the 1D `Mat` constructor
  from a vector, and has a module introduction for 5.1.

---

*The full list of changes is in the [change log](OpenCV-Change-Logs#version510).
For migration from OpenCV 4.x, see the [Migration Guide](OpenCV-4-to-5-migration).*
