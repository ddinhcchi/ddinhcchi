# Hi, I'm Dinh Chung 👋

**AI Engineer** focused on **Computer Vision** and **real-time ML systems** — two years shipping production pipelines for object detection, anomaly detection and ML-backed APIs.

I'm currently open to **freelance work** through Upwork — backend ML/CV, inference APIs, RAG systems, custom detector training, and edge deployment. If your team needs an engineer who delivers an MVP with tests, Docker and honest benchmarks (not just a notebook), I'd love to chat.

- 🌍 Based in Vietnam · open to remote work worldwide
- 🛠️ Daily drivers: Python, PyTorch, YOLO, FastAPI, ChromaDB, Streamlit, Docker, PyAV
- 🔬 Currently shipping: an open-source evidence-clip library for CV pipelines (live on PyPI), plus RTSP detection, RAG over PDFs, and a market anomaly radar
- 💬 Reach me: [LinkedIn](https://www.linkedin.com/in/ccd962/) · email at the top of this profile

---

## 🎬 Flagship project — [cv-evidence-renderer](https://github.com/ddinhcchi/cv-evidence-renderer)

> The missing **evidence-clip layer** between your detector and storage. Point it at a video + a detection JSONL → get a trimmed MP4 with bounding boxes burned in, encoded in pure Python — no DeepStream required.

[![PyPI](https://img.shields.io/pypi/v/cv-evidence-renderer)](https://pypi.org/project/cv-evidence-renderer/) · `pip install cv-evidence-renderer`

Every CV team shipping to production hits the same wall — detector fires, now you need a short MP4 of the event with bboxes drawn on it for alerts, compliance, or QA. The existing options are all incomplete:

- **`supervision` (39 k ⭐)** owns Python drawing but its `VideoSink` is `cv2.VideoWriter` with `mp4v` hard-coded — no event window, no pre/post buffer.
- **NVIDIA DeepStream Smart Record** is the official answer — but [has no Python bindings in `pyds`](https://forums.developer.nvidia.com/t/how-to-use-smart-record-in-deepstream-6-1-python/231682) and [Smart Record itself still crashes multi-stream on DS 7.1](https://forums.developer.nvidia.com/t/jetson-agx-orin-deepstream-7-1-smart-record-custom-recording-triggers-nvbufsurface-cuda-faults-and-nvenc-crashes-with-13-rtsp-sources/352066).
- The canonical [PyImageSearch KeyClipWriter](https://pyimagesearch.com/2016/02/29/saving-key-event-video-clips-with-opencv/) ring-buffer pattern is a blog post, not a library.

So every team hand-rolls OpenCV + an FFmpeg subprocess, ships the bug to prod, then writes it again on the next project. This is the library version of that pattern — done once, done right.

**v0.1 today** (offline mode): event-window trim, cross-file concat over NVR/CCTV segments, batch rendering with shared source decode, playback speed, max-duration cap (timelapse / framedrop), per-clip caption hook, libx264 CPU encode via PyAV — works on Mac, Linux, Windows with no GPU. First-class interop with `supervision.Detections` and Ultralytics YOLO `Results`. Python library + Typer CLI.

**v0.2 designed** (in-progress): NVENC GPU encoding, threaded RTSP ring buffer with `trigger_event()` live flush.

**Stack**: Python · PyAV · ffmpeg · supervision · Ultralytics · Typer · pytest

---

## Supporting projects

Four production-quality reference projects, each with tests, Docker, and a README explaining the *why*, not just the *what*.

### 🛡️ [realtime-object-detection-alert](https://github.com/ddinhcchi/realtime-object-detection-alert)

> RTSP camera feed → YOLOv8 + ByteTrack → polygon zone dwell timer → Telegram alert with snapshot. Multi-camera grid, YuNet face blur for privacy demos, ONNX/CoreML export for edge.

**Highlights**: ~95 FPS detection on Apple M4 MPS · 1080p RTSP pipeline @ 12 FPS end-to-end · per-camera Detector + tracker (4–6 streams on 16 GB) · honest benchmarks, no fake T4 numbers.

**Stack**: Python · YOLOv8 · OpenCV · Streamlit · PyTorch MPS · ONNX · Docker

---

### ⚡ [cv-inference-api](https://github.com/ddinhcchi/cv-inference-api)

> FastAPI service wrapping YOLOv8 for object detection. Single image, multipart batch, or URL fetch. Typed Pydantic responses, optional API-key auth, Prometheus `/metrics`, multi-stage Docker.

**Highlights**: 16 pytest cases incl. mocked httpx + 413/415/422 error contracts · locust load-test included · 1.24× batched throughput on MPS (honest small-fleet measurement) · 4 Prometheus metric families out of the box.

**Stack**: Python · FastAPI · Pydantic · PyTorch · prometheus-client · Docker · pytest · locust

---

### 🤖 [docubot-rag](https://github.com/ddinhcchi/docubot-rag)

> Upload a PDF / DOCX / TXT and ask questions in English or Vietnamese. Multilingual sentence-transformer embeddings, BM25 + dense hybrid retrieval, ChromaDB, Groq Llama 3.1 (streaming).

**Highlights**: hard language-lock prompt (no cross-lingual drift) · NFC unicode normalization (catches macOS NFD pastes) · `merge_asof`-style retrieval with citations · `st.write_stream` UI — first token in <200 ms.

**Stack**: Python · LangChain text-splitters · sentence-transformers · ChromaDB · `rank-bm25` · Groq SDK · Streamlit

---

### 📈 [crypto-anomaly-radar](https://github.com/ddinhcchi/crypto-anomaly-radar)

> Live anomaly detection on Binance spot candles. Three complementary detectors (rolling z-score, IsolationForest on (return, log-volume), ATR range expansion) plus a higher-timeframe confluence filter.

**Highlights**: 12 pytest cases including injected-spike calibration · backtest CLI with grid-search · `merge_asof(direction="backward")` confluence avoids look-ahead leak · ≥2-of-3 agreement signal compounds false-positive rate.

**Stack**: Python · scikit-learn · pandas · Plotly · Streamlit · Binance public REST

---

## What's under the hood across the supporting four

I built the four reference repos above in parallel during a focused **2-week sprint**, then kept iterating — exact cadence visible in each repo's commit history. (cv-evidence-renderer is a separate, longer-running project.) The patterns common to all five:

- **Real benchmarks on Apple M4** — no fabricated GPU numbers. Where MPS hurts (e.g. batch shader recompile), the README says so.
- **`gitleaks` pre-commit hook** in every repo + project-specific allowlists for documentation placeholders.
- **Pydantic / dataclass-driven config** from `.env`, no global mutable singletons.
- **Docker** for every service, multi-stage where weights need baking in.
- **Tests cover the contract** — failure modes (415, 422, 502, oversize, empty input, NFD encoding…) are explicit, not implicit.

## A note on honesty

If a benchmark didn't beat the baseline, I report the real number with the reason. The cv-inference-api README, for instance, shows that batched inference on M4 MPS is only **1.24× faster** than sequential — most of the win comes from amortising HTTP, not raw parallelism. cv-evidence-renderer's README spells out exactly which features are working today (v0.1) and which are designed but not yet implemented (v0.2 / v0.3). That kind of detail is what separates production-credible code from polished-looking demos.

---

<sub>Want a private 30-min walkthrough of any project? I'm happy to share screen and run them live.</sub>
