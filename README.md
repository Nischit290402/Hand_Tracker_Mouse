# Hand Tracking Mouse Interface

A high-performance, low-latency interface for controlling your Windows PC using hand gestures. This project leverages **MediaPipe** for machine learning-based hand tracking and **Rust** for near-instantaneous OS input injection.

## 🚀 Overview

The Hand Tracking Mouse Interface bridges the gap between computer vision and human-computer interaction. It uses a hybrid architecture to ensure both "intelligence" and "performance":

*   **Python:** Manages the "Smart Layer"—handling webcam capture, MediaPipe inference, gesture classification, and state machine logic.
*   **Rust:** Manages the "Fast Layer"—listening on a Windows Named Pipe for commands and injecting them directly into the OS using the Win32 `SendInput` API for minimum latency.

## 🏗️ Architecture

```mermaid
graph TD
    A[Webcam] --> B[Python: OpenCV Capture]
    B --> C[Python: MediaPipe HandLandmarker]
    C --> D[Python: Gesture Engine]
    D --> E[Windows Named Pipe]
    E --> F[Rust: Input Injector]
    F --> G[Windows OS Mouse Events]
```

1.  **ML Pipeline:** MediaPipe identifies 21 hand landmarks in real-time.
2.  **Gesture Engine:** A state machine processes landmarks into actions (Move, Click, Scroll, Drag).
3.  **IPC:** Commands are serialized via JSON and sent through a low-latency named pipe.
4.  **Injection:** Rust uses `windows-rs` to communicate with the Win32 API, ensuring the cursor responds as fast as possible.

## 🛠️ Tech Stack

*   **Language:** Python 3.11+, Rust (Stable)
*   **ML/CV:** MediaPipe, OpenCV, NumPy
*   **OS Integration:** `windows-rs` (Rust), `pywin32` (Python)
*   **AI Support:** Google Gemini (for calibration and natural language gesture definition)
*   **IPC:** Windows Named Pipes

## 📦 Setup Instructions

### 1. Prerequisites
*   Windows 10/11
*   Webcam
*   [Conda](https://docs.conda.io/en/latest/) (Recommended)
*   [Rust Toolchain](https://rustup.rs/)

### 2. Python Environment
```bash
# Create and activate environment
conda create -n handmouse python=3.11
conda activate handmouse

# Install dependencies
pip install mediapipe opencv-python numpy pywin32 pyserial google-generativeai
```

### 3. Rust Environment
```bash
# Move to the Rust component directory (if separated)
# cd hand-injector
cargo build --release
```

### 4. Model Download
Download the `hand_landmarker.task` file from [MediaPipe Models](https://storage.googleapis.com/mediapipe-models/hand_landmarker/hand_landmarker/float16/latest/hand_landmarker.task) and place it in the project root.

### 5. Gemini Integration
Create a `.env` file in the root directory and add your API key:
```env
GEMINI_API_KEY=your_key_here
```

## 🎮 Gestures (MVP)

*   **Cursor Movement:** Move your index finger tip.
*   **Left Click:** Pinch index finger and thumb.
*   **Right Click:** Pinch middle finger and thumb.
*   **Scroll:** Two-finger (index + middle) vertical movement.
*   **Drag & Drop:** Pinch and hold while moving.

## 🧠 Gemini Integration
This project uses Gemini to:
*   **Auto-Calibrate:** Analyze your hand's jitter and range to suggest optimal smoothing (EMA) and threshold parameters.
*   **NL Gestures:** Define new gestures in plain English (e.g., "three fingers up to screenshot") and let Gemini generate the landmark logic.

## 📄 License
This project is licensed under the MIT License - see the LICENSE file for details.
