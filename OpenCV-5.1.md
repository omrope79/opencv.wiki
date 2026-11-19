This page describes new features and other notable changes in OpenCV 5.1, the first feature
update of the 5.x series, released in November 2026.

The complete list of changes, with a link to every pull request, is in the
[change log](OpenCV-Change-Logs#version510).

---

## Before you upgrade from 5.0

Most code written for 5.0 builds and runs on 5.1 unchanged. The exceptions are listed here.

* **The classic DNN engine has been removed.** The new engine is now the only one.
  `cv::dnn::EngineType` has three values: `ENGINE_AUTO` (0, default), `ENGINE_OPENCV` (1) and
  `ENGINE_ORT` (2). Code that passes `ENGINE_CLASSIC` or `ENGINE_NEW` has to switch to one of
  these. The numbers changed too, so if you set `OPENCV_FORCE_DNN_ENGINE` in your environment,
  check it: `1` now selects the OpenCV engine and `2` selects ONNX Runtime
  [#29341](https://github.com/opencv/opencv/issues/29341).
* **The TensorFlow importer has been removed.** `readNetFromTensorflow()` is gone; convert
  TensorFlow models to ONNX, for example with tf2onnx. ONNX and TFLite remain supported. The
  `dnn_superres` module in opencv_contrib now loads ONNX models only
  [#29474](https://github.com/opencv/opencv/issues/29474).
* **`Net::forward()` keeps the output type of the model.** Models that declare FP16 or BF16
  outputs now return FP16 or BF16 `Mat`s. The high-level `Model` classes still return float
  [#30182](https://github.com/opencv/opencv/issues/30182).
* **Saturation in core.** 32-bit integer add and subtract now saturate.
  `cvRound`, `cvFloor`, `cvCeil` and `saturate_cast` saturate out-of-range values on every
  platform instead of giving platform-dependent results
  [#29426](https://github.com/opencv/opencv/issues/29426), [#30007](https://github.com/opencv/opencv/issues/30007).
* **Smaller core API changes.** `~` and `bitwise_not` on `CV_Bool` are a logical NOT; the
  `Mat_ << a, b, c` comma initializer has been removed; `transposeND` is deprecated in favor
  of the N-D `cv::transpose`.
* **Calibration flags.** `CALIB_DISABLE_SCHUR_COMPLEMENT` has a new value, because the old one
  collided with `CALIB_TILTED_MODEL`. Numeric fisheye flags saved by 4.x are rejected with an
  error instead of being silently misread.
* **Python.** `int64` NumPy arrays whose values do not fit into `int32` become `CV_64S` instead of
  being truncated to `CV_32S`. A `Mat` with a zero-length dimension comes back as an empty
  array of that shape instead of `None`.
* **Build.** `WITH_UNIFONT` is now `OFF` by default, and public geometry headers no longer
  include `logger.hpp`.

---

## DNN module

* **One engine, on CPU and GPU.** With the classic engine gone, every ONNX and TFLite model
  runs on the new engine. In 5.0 that engine was CPU-only; in 5.1 it also runs on NVIDIA GPUs.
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
    * Quantized and low-precision models: com.microsoft `MatMulNBits` (with a Qwen3-TTS sample),
      DynamicQuantizeLinear, ConvInteger, MatMulInteger, and FP8, FP4, INT4/UINT4 and E8M0
      data types.
    * External weights are memory-mapped instead of read into memory, which cuts peak memory
      when loading large models.

* **Faster CPU inference.** A long list of optimizations landed in this release. A few
  representative numbers:
    * Graph fusion was rewritten into one backend-agnostic pass: MPHand is up to 2.27x faster,
      EfficientNet 1.96x.
    * More operations stay in the blocked memory layout: RAFT 1.40x, DenseNet121 1.44x faster.
    * Convolution work is split between threads according to its size: MPPose 1.64x, MPPalm
      1.45x, YuNet 1.33x faster.
    * LSTM was reworked: CRNN went from 17.5 ms to 2.8 ms.
    * ConvTranspose now uses MLAS GEMM: the SAM2 decoder went from 68.5 ms to 36.8 ms on one
      thread.
    * int8 inference: DenseNet121 int8 is 7.4x faster, with AVX-VNNI depthwise convolution and
      multi-threaded MatMul.

* **Other changes.**
    * The TFLite importer runs more models on the new engine, including YOLO.
    * `blobFromImage`, `blobFromImages` and `Image2BlobParams` take an `interpolation`
      parameter; pass `INTER_LINEAR_EXACT` for bit-exact preprocessing.

### Performance

<!-- TODO: benchmark tables for Intel i9, Intel i7, Apple M5 and AMD -->

---

## Core module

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

* **`cv::linearAssignment()`** solves rectangular assignment problems with the
  Jonker-Volgenant algorithm, for example matching tracks to detections in a multi-object
  tracker.

* **CUDA-backed `UMat`.** `cv::cuda::getCudaAllocator()` gives `UMat` a CUDA memory allocator
  with explicit host-device transfers.

* **Performance.**
    * DFT and DCT were rewritten with universal intrinsics and parallelized, and so was
      `matchTemplate`.
    * `norm`, `batchDistance` and Hamming distance are vectorized, which speeds up ORB and BRISK
      matching.
    * `findNonZero` on 8-bit masks is up to 15x faster on sparse input.
    * `sum`, `minMaxLoc` and `countNonZero` have AVX-512 paths, and `sort` runs in parallel.

* **Masks of type `CV_Bool`** are now accepted by distanceTransform, connectedComponents,
  morphology, matchTemplate, SIFT, inpaint, boundingRect and findTransformECC.

---

## Imgproc module

* **Text rendering based on HarfBuzz.** The 5.0 page noted that scripts needing complex
  shaping, such as Arabic and Devanagari, were not rendered correctly. With HarfBuzz they are,
  and font ligatures work as well. The rendering code also got smaller: the italic and Unicode
  fonts are optional, and `cv::FontFace::setBuiltinFont` selects the built-in font.

* **`cv::alphaComposite`** blends images with the Porter-Duff compositing operators.

* **Oklab color space.** `cvtColor` converts between RGB/BGR and Oklab.

* **IPP moved into HAL.** Intel IPP calls in imgproc (resize, cvtColor, filters, Canny,
  threshold, matchTemplate and more) and in core math now go through the HAL interface, the
  same way other vendor libraries plug into OpenCV. `cv::ipp::useIPP()` switches all of them
  on and off at runtime.

* **Faster without IPP.** Functions that used to rely on IPP for speed got vectorized code
  paths for platforms that do not have it, Windows on ARM in particular: Laplacian, pyrUp,
  pyrDown, adaptiveThreshold, calcHist, boxFilter and blur.

---

## Features module

* **`cv::XFeat`**, a lightweight DNN-based feature detector and descriptor.
* **SIFT on OpenCL.** SIFT detection and description on `UMat` input run on OpenCL, up to
  1.87x faster than the CPU path at 1080p.
* **LightGlue with DISK.** `LightGlueMatcher` works with DISK features (`LG_DISK`) as well as
  ALIKED, and `setKeypointNormalization()` adds the keypoint normalization used by the
  reference LightGlue implementation.

---

## 3D, calibration and geometry

* **`cv::viz3d`**, a new OpenGL-based 3D visualizer for meshes, point clouds, RGB-D frames and
  camera trajectories.
* **3D Gaussian Splatting.** `cv::loadGaussianSplats` loads splat scenes, and viz3d renders
  them.
* **Point cloud processing:** outlier removal, normal orientation, Ball-Pivoting meshing and
  bounding volumes.
* **Monocular visual odometry.** `cv::slam::VisualOdometry` is the first step toward SLAM in
  OpenCV.
* **ColorHashTSDF**, a TSDF volume type that combines hashed storage with color.
* **Calibration.** `calibrateHandEye` and `calibrateRobotWorldHandEye` are available from
  Python; `calibrateCamera`, `stereoCalibrate` and related functions accept `float64` points;
  the Schur complement solver is now deterministic and 1.45x faster with 32 threads; fisheye
  extrinsic refinement handles ill-conditioned views better.

---

## Video I/O and image codecs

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

## Python bindings

* **Exact NumPy dtypes for bfloat16 and float8.** After `cv.setUseExactNumpyDtypes()`,
  `CV_16BF` and the FP8 depths map to the matching NumPy dtypes from the ml_dtypes package.
* **Typing stubs** describe optional outputs, scalars and NumPy input more accurately, so
  type checkers report fewer false errors.

---

## Platforms

* **Windows on ARM.**
    * The parallel_for_ issue with PPL auto-partitioning mentioned in the 5.0 release notes has
      been fixed [#29833](https://github.com/opencv/opencv/issues/29833), so building with OpenMP
      is no longer needed as a workaround.
    * An ArmPL HAL backend accelerates `gemm`, `SVD` and `invert`.
    * MLAS is used for DNN with MSVC, and OpenCV can be built with clang-cl together with the
      KleidiCV HAL.
* **RISC-V.** RVV code paths were added across core, imgproc, video and DNN: convolution
  (including Winograd), GEMM, int8 convolution, normalization layers, optical flow and more.
* **AArch64.** A cache-friendly blocked Winograd convolution makes DM-Count 1.47x faster.
* **Third-party updates:** IPP 2026.1.0, KleidiCV 26.09, libtiff 4.7.2.

---

*The full list of changes is in the [change log](OpenCV-Change-Logs#version510).
For migration from OpenCV 4.x, see the [Migration Guide](OpenCV-4-to-5-migration).*
