# Project Context: Hand Tracking Mouse Interface
This repository focuses on building a low-latency, cross-language application to control a Windows mouse using webcam-based hand gestures.

## 🛠 Tech Stack & Environment
- **Languages:** Python 3.11 (ML / Geometry / State Logic), Rust (OS Input Injection)
- **Core Libraries:** MediaPipe (HandLandmarker), OpenCV, `windows-rs` (Rust)
- **AI Integration:** Google Gemini (for calibration logic and natural language gesture parsing)
- **Environment:** Conda (Python), Cargo (Rust), Windows OS

## 📝 Code Style & Conventions
- **Architecture Separation:** Maintain a strict boundary. Python owns the "smart" layer (ML, smoothing, gesture classification). Rust owns the "fast" layer (Windows API injection). 
- **Python:** Use type hints for all data passed to the state machine. Keep inference lightweight to maintain a 30+ FPS budget.
- **Rust:** Adhere to idiomatic Rust using `cargo clippy`. Ensure the Named Pipe IPC implementation is non-blocking or handles latency gracefully.
- **Math/Logic:** Apply Exponential Moving Average (EMA) filtering and dead zones for all coordinate mapping to prevent cursor jitter.

## 🚀 Workflow Commands
- **Python Setup:** `conda activate handmouse`
- **Run Python Node:** `python tracker.py`
- **Rust Build:** `cargo build --release`
- **Rust Checks:** `cargo check` and `cargo clippy`

## 🧠 Architectural Rules
- **Latency First:** End-to-end latency must remain under 30ms. The Inter-Process Communication (IPC) via Windows Named Pipes must introduce minimal overhead (~0.1ms).
- **Absolute Positioning:** Mouse movement must be calculated using normalized absolute coordinates mapped to the user's screen resolution, not relative deltas (unless computing scroll events).
- **State Machine Integrity:** Click detection must utilize a dedicated state machine with debouncing (hold vs. tap logic) to prevent false-positive clicks.

## 🛠 AI Agent Skills
- **Context:** Hand Tracking Mouse (OpenCV/MediaPipe)
- **Primary Math:** Coordinate normalization & Gesture Smoothing.
- **Rules:**
  - Always verify geometry logic using the Python Interpreter MCP.
  - Prioritize latency over complex filters.
  - Auto-commit changes after successful tracking tests.