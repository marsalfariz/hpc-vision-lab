# HPC Vision Lab

HPC Vision Lab is a Windows desktop application for real-time object detection with YOLO11n. Run the model on a CPU or NVIDIA GPU, monitor detection performance, and export measurements to CSV. Video is processed locally with PyTorch, OpenCV, and PySide6.

## Getting started on Windows

**Requirements.** 64-bit Windows, [64-bit Python 3.12](https://www.python.org/downloads/windows/), and an internet connection for the initial setup. Allow several GB of disk space for the dependencies. VS Code is optional.

1. Open PowerShell in the project folder and run setup.

   ```powershell
   powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\setup.ps1
   ```

2. When setup finishes, double-click [Jalankan HPC Vision Lab.bat](<Jalankan HPC Vision Lab.bat>) in File Explorer.

[setup.ps1](setup.ps1) creates the Python environment, installs the required packages, verifies the official YOLO11n weights, and checks CUDA. If Python is installed elsewhere, add `-PythonExe "C:\path\to\python.exe"` to the setup command. The script also supports `uv` with Python 3.12.

The CUDA modes use PyTorch 2.9.1 and torchvision 0.24.1 with the CUDA 12.6 runtime. This configuration was tested with NVIDIA driver 566.24. CPU modes are available when CUDA is unavailable. [PyTorch packages](https://pytorch.org/get-started/previous-versions/) · [CUDA 12.6 release notes](https://docs.nvidia.com/cuda/archive/12.6.0/cuda-toolkit-release-notes/index.html)

### Launch from PowerShell or VS Code

```powershell
.\.venv\Scripts\python.exe -m hpc_vision
```

In VS Code, open the project folder and install Microsoft's **Python** and **Python Debugger** extensions. Select **HPC Vision Lab** and press **F5**. [VS Code debugger guide](https://code.visualstudio.com/docs/python/debugging)

## Live detection

1. Select **Webcam** or **File video**. For a webcam, start with index `0`. If the app selects a virtual camera, try another index. The actual frame size appears below the preview.
2. Select a compute mode and a YOLO input size of 320, 480, or 640 pixels under **Resolusi model**, then click **Mulai** (Start). For a webcam, **Resolusi kamera** sets the capture size requested from the driver.
3. Change the compute mode, CPU thread count, or model resolution while the session runs. Click **Berhenti** (Stop) to switch sources or release the camera.

| Compute mode | How it runs |
| --- | --- |
| CPU · Single thread (`Satu thread`) | Runs PyTorch inference with one intra-op thread. |
| CPU · Multiple threads (`Banyak thread`) | Runs inference with the selected thread count, up to 20 logical processors on the i7-13700H. |
| CUDA · FP32 | Runs GPU inference in FP32 with TF32 disabled. |
| CUDA · FP16 | Runs GPU inference in FP16 when the device check passes. |

The preview shows bounding boxes, COCO class labels, and confidence scores. To compare throughput using a video file, enable **Proses file secepat mungkin** (process the file as fast as possible) before clicking **Mulai**. Watch **FPS proses** (processed FPS) and **Inferensi** (inference time). Normal playback follows the source rate when FPS metadata is available. Webcam throughput depends on the rate at which the camera delivers frames.

## Video benchmark

1. Stop any live session, select one video file, and set the model resolution and CPU thread count.
2. Click **Benchmark video**. The app runs the available modes in sequence, with three warm-up passes per mode and up to the same 120 opening frames.
3. Compare pipeline FPS, inference time, and speedup. Select **Ekspor benchmark CSV** to save the results.

Pipeline FPS covers reading and decoding frames, running detection, and drawing annotations. The benchmark runs without playback waits or preview rendering. Speedup divides a mode's pipeline FPS by the single-thread CPU FPS from the same run. A comparison requires a valid baseline, matching frame counts, and the same model resolution. Use the same video, model resolution, CPU thread count, and power conditions when repeating a benchmark.

## Dashboard metrics

| Metric | What it measures |
| --- | --- |
| **Processed FPS** (`FPS proses`) | Frames that have completed detection and annotation and are ready for Qt. |
| **Displayed FPS** (`FPS tampilan`) | Unique frames drawn by Qt. The preview uses the latest available frame when processing runs ahead of rendering. |
| **Inference time** (`Inferensi`) | The duration of the YOLO forward pass on the latest frame. GPU timing waits for CUDA work to finish. |
| **End-to-end latency** | The time from the start of a frame read until Qt finishes drawing it. This starts after any internal camera queue and ends before physical display scan-out. |
| **CPU, RAM, GPU, VRAM** | System-wide usage. The app reads GPU and VRAM data through NVIDIA NVML. Unavailable readings appear as **Tidak tersedia**. |

FPS uses an approximately 1.5-second window and appears after half a second of observation. The charts show the last 30 seconds for the active configuration. **Ekspor sesi CSV** exports every run segment since the app opened, usually at half-second intervals and once at the end of a session. For video files, `video_pacing` records `source` or `maximum`. Blank cells indicate a measurement that is unavailable or does not apply.

## Troubleshooting

| Issue | What to check |
| --- | --- |
| The webcam fails to open | Check camera permissions, close other apps using the camera, or try a different index or resolution. |
| A video fails to open | Try an MP4 encoded with H.264. Error details appear in the app's status and terminal. |
| CUDA modes are missing | Run the setup check below and confirm that VS Code uses `.venv\Scripts\python.exe`. |
| Model weight verification fails | Remove `models\yolo11n.pt` and rerun `setup.ps1` to download the weights again. |

```powershell
.\.venv\Scripts\python.exe -m hpc_vision --setup-check
.\.venv\Scripts\python.exe -m unittest discover -s tests -v
```

[YOLO11 documentation](https://docs.ultralytics.com/models/yolo11/) · [Official YOLO11n weights](https://github.com/ultralytics/assets/releases/tag/v8.3.0) · [Ultralytics license](https://www.ultralytics.com/license)
