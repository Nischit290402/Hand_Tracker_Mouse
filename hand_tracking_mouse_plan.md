# Hand Tracking Mouse Interface — Phase-by-Phase Build Plan

> **Stack:** Python · Rust (input injection) · MediaPipe · Google Gemini · Windows  
> **Hardware:** Standard webcam · RTX 2070 (light use) · Windows laptop  
> **Goal:** Move cursor → L/R click → scroll → drag & drop → custom gestures  

---

## Architecture Overview

```
Webcam
  │
  ▼
[Python] OpenCV frame capture
  │
  ▼
[Python] MediaPipe HandLandmarker  ←── pre-trained, CPU-friendly
  │   (21 landmarks per hand)
  ▼
[Python] Gesture Engine (state machine)
  │   (smoothing, click detection, gesture classification)
  ▼
[Python → Rust IPC] Windows Named Pipe
  │   (serialized mouse events: move, click, scroll)
  ▼
[Rust] Low-latency Input Injector
  │   (windows-rs → SendInput Win32 API)
  ▼
Windows OS Mouse Events
```

**Why this split?** Python owns the "smart" layer (ML, geometry, state). Rust owns the "fast" layer (OS input injection). The named pipe is minimal overhead (~0.1ms) and gives you a clean language boundary — a great Rust learning seam.

---

## Phase 0 — Environment & Tooling Setup
**Duration: 1–2 days**

### Python Environment
```bash
# Use conda or venv — conda recommended for CV work
conda create -n handmouse python=3.11
conda activate handmouse

pip install mediapipe opencv-python numpy pywin32 pyserial
pip install google-generativeai  # Gemini SDK
```

### Rust Toolchain
```bash
# Install rustup (Rust's toolchain manager)
winget install Rustlang.Rustup
# or from https://rustup.rs

rustup default stable
cargo new hand-injector  # your Rust project
```

Add to `Cargo.toml`:
```toml
[dependencies]
windows = { version = "0.58", features = [
    "Win32_UI_Input_KeyboardAndMouse",
    "Win32_Foundation",
] }
serde = { version = "1", features = ["derive"] }
serde_json = "1"
```

### Google AI Setup
```bash
pip install google-generativeai
gemini-cli auth login   # authenticate gemini-cli
```
Set `GEMINI_API_KEY` in your `.env` file.

### Camera Sanity Check
```python
import cv2
cap = cv2.VideoCapture(0)
cap.set(cv2.CAP_PROP_FRAME_WIDTH, 640)
cap.set(cv2.CAP_PROP_FRAME_HEIGHT, 480)
cap.set(cv2.CAP_PROP_FPS, 60)   # aim for 60fps
```
Confirm resolution and FPS before proceeding.

### Deliverable
- Python env running, OpenCV showing webcam feed
- `cargo build` succeeds on a hello-world Rust project
- Gemini API call returning a response

---

## Phase 1 — Hand Landmark Detection Pipeline
**Duration: 2–3 days**

### Goal
Get 21 hand landmarks per frame, visualized, at ≥30fps.

### MediaPipe HandLandmarker
MediaPipe's HandLandmarker gives you 21 3D landmarks per hand. Since you've worked in PyTorch and done face recognition, this will feel very familiar — it's essentially a pose estimation model.

```python
import mediapipe as mp
from mediapipe.tasks import python
from mediapipe.tasks.python import vision

# Download model: https://storage.googleapis.com/mediapipe-models/hand_landmarker/hand_landmarker/float16/latest/hand_landmarker.task
base_options = mp.tasks.BaseOptions(model_asset_path='hand_landmarker.task')
options = vision.HandLandmarkerOptions(
    base_options=base_options,
    num_hands=1,               # start with 1 hand
    min_hand_detection_confidence=0.6,
    min_hand_presence_confidence=0.6,
    min_tracking_confidence=0.6,
    running_mode=vision.RunningMode.LIVE_STREAM,
    result_callback=process_result
)
```

### Key Landmarks to Know
```
Landmark 0  — Wrist
Landmark 4  — Thumb tip
Landmark 8  — Index finger tip   ← cursor control
Landmark 12 — Middle finger tip
Landmark 16 — Ring finger tip
Landmark 20 — Pinky tip
Landmark 5,9,13,17 — MCP joints (knuckles)
```

### Benchmarking
Add FPS counter and log inference time per frame. Target: <15ms inference, giving headroom in a 33ms (30fps) budget.

### Deliverable
- Webcam feed with 21 landmarks drawn live
- FPS ≥ 30 logged to console
- Landmark coordinates printed cleanly (normalized 0–1)

---

## Phase 2 — Cursor Movement (Python only, pywin32)
**Duration: 2–3 days**

**Note:** Use `pywin32` temporarily in this phase to get cursor movement working end-to-end quickly. You'll replace it with the Rust injector in Phase 3.

### Coordinate Mapping
MediaPipe returns normalized `[0, 1]` coordinates. Map index fingertip to screen:

```python
import ctypes

def get_screen_size():
    user32 = ctypes.windll.user32
    return user32.GetSystemMetrics(0), user32.GetSystemMetrics(1)

def landmark_to_screen(lm_x, lm_y, screen_w, screen_h,
                        cam_w=640, cam_h=480):
    # Flip X (webcam mirror)
    screen_x = int((1 - lm_x) * screen_w)
    screen_y = int(lm_y * screen_h)
    return screen_x, screen_y
```

### Smoothing — Exponential Moving Average
Raw landmark output is jittery. Apply EMA:

```python
class EMAFilter:
    def __init__(self, alpha=0.3):
        self.alpha = alpha   # lower = smoother but more lag
        self.x, self.y = None, None

    def update(self, x, y):
        if self.x is None:
            self.x, self.y = x, y
        else:
            self.x = self.alpha * x + (1 - self.alpha) * self.x
            self.y = self.alpha * y + (1 - self.alpha) * self.y
        return int(self.x), int(self.y)
```

Tune `alpha`: 0.2–0.4 is a good range. Lower = smoother, higher = more responsive.

### Dead Zone
Add a dead zone (minimum pixel movement threshold) to prevent micro-jitter when hand is still:

```python
MIN_MOVE_PX = 5  # don't move cursor if delta < 5px
```

### Acceleration Curve (optional but nice)
Scale speed by how fast the hand is moving — slow hand = precise control, fast hand = large movement:
```python
speed = math.sqrt(dx**2 + dy**2)
scale = 1 + max(0, (speed - threshold) * accel_factor)
```

### Deliverable
- Index finger controls cursor position
- Movement is smooth and usable
- FPS still ≥ 30

---

## Phase 3 — Rust Input Injector
**Duration: 4–6 days | Core Rust learning phase**

This is where you learn Rust properly with a real, constrained problem.

### Rust Concepts You'll Need
Work through these in order (each ≤ 1 day):
1. **Ownership & borrowing** — read Ch. 4 of *The Rust Book* (free online)
2. **Structs and impl blocks** — Ch. 5
3. **Error handling with Result** — Ch. 9
4. **Traits** — just `Read`/`Write` for now — Ch. 10
5. **Windows named pipes** — platform-specific, use `windows-rs`

### Named Pipe Server (Rust side)
Rust listens on a named pipe, receives JSON mouse events from Python, calls `SendInput`.

```rust
// src/main.rs skeleton
use windows::Win32::UI::Input::KeyboardAndMouse::*;
use windows::Win32::Foundation::*;
use std::io::{BufRead, BufReader};

// Event types Python will send:
// {"type": "move", "x": 512, "y": 300}
// {"type": "click", "button": "left", "action": "down"}
// {"type": "click", "button": "left", "action": "up"}

fn send_mouse_move(x: i32, y: i32) {
    let input = INPUT {
        r#type: INPUT_MOUSE,
        Anonymous: INPUT_0 {
            mi: MOUSEINPUT {
                dx: x,
                dy: y,
                mouseData: 0,
                dwFlags: MOUSEEVENTF_MOVE | MOUSEEVENTF_ABSOLUTE,
                time: 0,
                dwExtraInfo: 0,
            },
        },
    };
    unsafe { SendInput(&[input], size_of::<INPUT>() as i32); }
}
```

**Key insight:** `MOUSEEVENTF_ABSOLUTE` expects coordinates in the range [0, 65535], not pixels. Normalize accordingly:
```rust
let norm_x = (pixel_x * 65535) / screen_width;
let norm_y = (pixel_y * 65535) / screen_height;
```

### Named Pipe Client (Python side)
```python
import win32pipe, win32file, json

pipe = win32file.CreateFile(
    r'\\.\pipe\handmouse',
    win32file.GENERIC_WRITE,
    0, None,
    win32file.OPEN_EXISTING,
    0, None
)

def send_event(event: dict):
    data = (json.dumps(event) + '\n').encode()
    win32file.WriteFile(pipe, data)
```

### Rust Learning Tips for This Phase
- Use `cargo check` constantly — the compiler errors are your best teacher
- Use `cargo clippy` for idiomatic suggestions
- Don't fight the borrow checker; restructure instead
- `unwrap()` liberally at first, replace with proper error handling later
- Ask Gemini CLI: `gemini "explain this Rust error: <paste error>"` — it's excellent for this

### Deliverable
- Rust binary running as a pipe server
- Python sending move events, cursor moving via Rust's `SendInput`
- Latency visibly lower than pywin32 (measure with timestamps)
- Basic Rust ownership model understood through practice

---

## Phase 4 — Click Detection
**Duration: 3–4 days**

### Gesture: Left Click — Index-Thumb Pinch
The most natural click gesture. Measure Euclidean distance between thumb tip (4) and index tip (8):

```python
import math

def pinch_distance(landmarks, tip_a, tip_b):
    a = landmarks[tip_a]
    b = landmarks[tip_b]
    return math.sqrt((a.x - b.x)**2 + (a.y - b.y)**2 + (a.z - b.z)**2)

PINCH_THRESHOLD = 0.05  # normalized; tune by feel
dist = pinch_distance(hand_landmarks.landmark, 4, 8)
is_pinching = dist < PINCH_THRESHOLD
```

### Gesture: Right Click — Middle-Thumb Pinch
Same logic, landmark 4 (thumb tip) + landmark 12 (middle tip). Keep L/R mutually exclusive.

### Click State Machine
Raw pinch detection is noisy — you need debouncing and hold-vs-tap logic:

```python
class ClickStateMachine:
    def __init__(self, hold_frames=3, cooldown_frames=10):
        self.state = 'idle'          # idle | pressing | held | cooldown
        self.hold_counter = 0
        self.cooldown_counter = 0

    def update(self, pinching: bool) -> str | None:
        """Returns 'click_down', 'click_up', or None"""
        if self.state == 'cooldown':
            self.cooldown_counter -= 1
            if self.cooldown_counter <= 0:
                self.state = 'idle'
            return None

        if self.state == 'idle' and pinching:
            self.state = 'pressing'
            self.hold_counter = 0

        elif self.state == 'pressing':
            if pinching:
                self.hold_counter += 1
                if self.hold_counter >= self.hold_frames:
                    self.state = 'held'
                    return 'click_down'
            else:
                # Quick tap — fire click down+up immediately
                self.state = 'cooldown'
                self.cooldown_counter = self.cooldown_frames
                return 'tap'  # handle as instant down+up

        elif self.state == 'held' and not pinching:
            self.state = 'cooldown'
            self.cooldown_counter = self.cooldown_frames
            return 'click_up'

        return None
```

### Cursor Freeze During Click
When a click gesture is detected (within N frames of pinch), freeze cursor position. Prevents misclicks from hand movement during the pinch motion.

### Extend Rust Injector
Add click events to your Rust pipe handler:
```rust
// Add MOUSEEVENTF_LEFTDOWN, MOUSEEVENTF_LEFTUP, 
//     MOUSEEVENTF_RIGHTDOWN, MOUSEEVENTF_RIGHTUP
```

### Deliverable
- Left click via thumb-index pinch, working reliably
- Right click via thumb-middle pinch
- No accidental double-clicks or missed clicks during normal use
- Demo: open a context menu, click links in a browser

---

## Phase 5 — Scroll & Drag-and-Drop
**Duration: 3–4 days**

### Scroll — Two-Finger Vertical
Detect when index + middle fingers are raised (others curled), track vertical movement:

```python
def fingers_up(landmarks):
    """Returns list of booleans [thumb, index, middle, ring, pinky]"""
    tips = [4, 8, 12, 16, 20]
    mcp  = [2, 6, 10, 14, 18]
    return [landmarks[tips[i]].y < landmarks[mcp[i]].y for i in range(5)]

# Scroll mode: index + middle up, others down
up = fingers_up(lm)
scroll_mode = up[1] and up[2] and not up[3] and not up[4]
```

Track the vertical delta of the index MCP (landmark 5) between frames, map to scroll amount. Send via Rust using `MOUSEEVENTF_WHEEL`.

### Drag & Drop
Drag = pinch held + cursor moving. Extend the click state machine:

```
idle → pressing → held (LEFTDOWN sent) → moving while held → release (LEFTUP sent)
```
The key insight: once `click_down` is sent, cursor movement events continue normally. Windows interprets this as drag automatically. You just need to ensure `click_up` fires on gesture release.

Add a drag indicator in your debug overlay (a colored dot or border) so you can see when drag mode is active.

### Deliverable
- Scroll works in browser, file explorer, VS Code
- Drag and drop works: move files, drag browser tabs

---

## Phase 6 — Gemini Integration
**Duration: 3–4 days**

This is where your Google AI environment adds genuine value in two ways:

### 6a. Calibration Assistant
Users have different hand sizes, webcam positions, lighting. Use Gemini to help interpret calibration sessions:

```python
import google.generativeai as genai

def calibration_report(session_data: dict) -> str:
    prompt = f"""
    A user is calibrating a hand-tracking mouse interface.
    Session data: {session_data}
    (includes: avg pinch distances, jitter measurements, FPS, false click rate)
    
    Suggest specific threshold adjustments (pinch_threshold, ema_alpha, 
    dead_zone_px) in JSON format with brief reasoning.
    """
    response = genai.GenerativeModel('gemini-2.0-flash').generate_content(prompt)
    return response.text
```

### 6b. Gesture Definition via Natural Language
Let users define new gestures in plain English, and use Gemini to translate them to landmark conditions:

```python
def define_gesture(description: str) -> dict:
    prompt = f"""
    Translate this hand gesture description into MediaPipe landmark conditions.
    Available landmarks: 0 (wrist), 4 (thumb tip), 8 (index tip), 
    12 (middle tip), 16 (ring tip), 20 (pinky tip), 
    5,9,13,17 (knuckles/MCP joints).
    
    Gesture: "{description}"
    
    Respond ONLY in JSON with keys: 
    landmark_conditions (list of comparisons), action, description
    """
    # parse and validate the JSON response
    ...
```

Example: *"Three fingers up, thumb and pinky down"* → auto-generates the landmark condition check.

### 6c. Gemini CLI in Dev Workflow
Use `gemini-cli` during development for:
```bash
# Debug a tricky Rust borrow checker error
gemini "I'm getting this Rust error in my windows-rs code: <paste>"

# Tune gesture parameters
gemini "My pinch click false-fires 2-3 times per minute. 
        Current threshold: 0.05, EMA alpha: 0.3. Suggest fixes."

# Generate test cases
gemini "Generate 10 edge case scenarios for a hand gesture state machine"
```

### Deliverable
- Calibration flow that outputs tuned parameters
- At least one user-defined gesture working via natural language
- Gemini CLI integrated into your dev workflow

---

## Phase 7 — Polish, UX & System Integration
**Duration: 4–5 days**

### System Tray App
Use `pystray` + `Pillow` for a Windows system tray icon:

```python
import pystray
from PIL import Image

def create_tray():
    menu = pystray.Menu(
        pystray.MenuItem('Toggle Tracking', toggle_tracking),
        pystray.MenuItem('Calibrate', run_calibration),
        pystray.MenuItem('Quit', quit_app),
    )
    icon = pystray.Icon('HandMouse', Image.open('icon.png'), menu=menu)
    icon.run()
```

### Hotkey Toggle
Global hotkey (e.g., `Ctrl+Shift+H`) to enable/disable tracking without touching the tray. Use `keyboard` library:
```python
import keyboard
keyboard.add_hotkey('ctrl+shift+h', toggle_tracking)
```

### Debug Overlay (Dev Mode)
OpenCV window showing:
- Live landmark skeleton
- Current gesture state label
- FPS + latency counters
- Pinch distance values
- Active mode (move / click / scroll / drag)

Toggle with `D` key. Disable entirely in release mode.

### Performance Profiling
Profile the full pipeline to find bottlenecks:
```python
import cProfile
# Target: total pipeline latency < 30ms end-to-end
# Breakdown: capture ~3ms, inference ~10ms, gesture ~1ms, IPC ~1ms, render ~5ms
```

### Config File
Store all tunable parameters in `config.yaml`:
```yaml
camera:
  index: 0
  width: 640
  height: 480
  fps: 60

gesture:
  pinch_threshold: 0.05
  ema_alpha: 0.3
  dead_zone_px: 5
  click_hold_frames: 3
  click_cooldown_frames: 10

display:
  debug_mode: false
  show_landmarks: true
```

### Deliverable
- App starts from system tray, toggle with hotkey
- Clean config file, no magic numbers in code
- End-to-end latency measured and documented
- README written

---

## Phase 8 — Extended Gestures & Future Work
**After core is stable**

| Gesture | Implementation |
|---|---|
| Scroll | 2-finger vertical delta (Phase 5 stub) |
| Zoom (pinch-out) | Both hands: distance between index tips |
| Swipe | Rapid horizontal movement above velocity threshold |
| Mode switching | Open palm hold for 1s → cycle modes |
| Screenshot | Pinky + thumb spread (shaka) → `Win+Shift+S` |
| Custom via Gemini | Natural language gesture definitions (Phase 6) |

---

## Development Sequence Summary

```
Phase 0  (1-2d)  ── Setup & sanity checks
Phase 1  (2-3d)  ── MediaPipe landmarks, live visualization
Phase 2  (2-3d)  ── Cursor movement via pywin32 (fast iteration)
Phase 3  (4-6d)  ── Rust injector + named pipe (core Rust learning)
Phase 4  (3-4d)  ── L/R click with state machine
Phase 5  (3-4d)  ── Scroll + drag & drop
Phase 6  (3-4d)  ── Gemini calibration + gesture definition
Phase 7  (4-5d)  ── System tray, config, polish
Phase 8  (open)  ── Extended gestures, Gemini expansions
```
**Total to MVP (through Phase 5):** ~2.5–3.5 weeks of focused part-time work

---

## Key Technical Decisions & Rationale

| Decision | Choice | Why |
|---|---|---|
| Hand tracking model | MediaPipe HandLandmarker | Google ecosystem, CPU-efficient, 21 landmarks, battle-tested |
| Input injection | Rust + SendInput | Lower latency than Python ctypes, real Rust practice |
| IPC mechanism | Windows Named Pipe | Native Windows, low overhead, works well with `windows-rs` |
| Smoothing | EMA (not Kalman) | Simpler to tune, sufficient for this use case |
| Click gesture | Pinch (landmark distance) | More reliable than finger curl detection |
| Gemini role | Calibration + NL gestures | Avoids over-engineering ML; uses LLM where it's actually better |

---

## Recommended Resources

- **MediaPipe docs:** https://ai.google.dev/edge/mediapipe/solutions/vision/hand_landmarker
- **The Rust Book (free):** https://doc.rust-lang.org/book/
- **windows-rs examples:** https://github.com/microsoft/windows-rs/tree/master/crates/samples
- **Gemini API Python SDK:** https://ai.google.dev/gemini-api/docs/quickstart
- **SendInput reference:** https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-sendinput
