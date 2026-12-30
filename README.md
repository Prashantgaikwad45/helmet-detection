# Helmet Detection (Experimental Prototype)

An experimental computer-vision demo exploring live camera detection with **Ultralytics YOLOv8**, **OpenCV**, and **Streamlit-WebRTC**.

> **Important accuracy note:** This repository currently uses the **generic COCO-pretrained `yolov8n.pt` model**, which does **not** include a helmet class:
> - `app.py` renders general YOLOv8 object detections over a live `streamlit-webrtc` feed (no helmet-specific classification).
> - `main.py` runs an OpenCV webcam loop and **simulates** a `"No Helmet!"` alert whenever a `"person"` bounding box is detected.
>
> A custom-trained helmet dataset/model (`best.pt`) is required before using this for actual helmet detection.

## Main Files
- `app.py` — Streamlit + `streamlit-webrtc` live camera YOLOv8 demo
- `main.py` — Local OpenCV webcam demo with simulated alert overlay
- `requirements.txt` — Python dependencies (`streamlit`, `ultralytics`, `opencv-python-headless`, `streamlit-webrtc`, `av`, `Pillow`, `numpy`)
- `yolov8n.pt` — Pretrained YOLOv8 nano weights

## Run Locally
```bash
pip install -r requirements.txt
streamlit run app.py
```

For `main.py` (uses `cv2.imshow`), install `opencv-python` instead of `opencv-python-headless` in a desktop environment with webcam access:
```bash
python main.py
```

## Known Issues & Cleanup Candidates
- No custom-trained helmet weights are included; detection alerts in `main.py` are simulated.
- `Dockerfile.txt` is **not** a Dockerfile — it contains a Python YOLOv5 webcam script referencing a missing `best.pt` file.
- Unrelated scratch/practice scripts (`loop.py`, `Untitled-1.py`, `assi2.py`) are currently committed in this repository.
- `yolov8n.pt` (~6.5 MB) is tracked in git despite `*.pt` in `.gitignore`.
- `requirements.txt` lists `opencv-python-headless`, which lacks GUI support for `cv2.imshow` in `main.py`.
