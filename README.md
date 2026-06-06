# FaceRecon

FaceRecon is a webcam-based face recognition and attendance tracker. It is built as a simple local app: train a face from your camera, assign the person a category, recognize them in real time, and keep a daily attendance record.

The project runs locally and stores its data locally. That matters because face photos, face encodings, and attendance records are sensitive.

## What It Does

- Recognizes trained faces from a live webcam feed.
- Lets you train new people directly inside the camera window.
- Supports three person categories: Employee, VIP, and Visitor.
- Tracks daily attendance automatically when a known person appears.
- Saves unknown-face snapshots with a cooldown so the folder does not fill too quickly.
- Exports the current day's attendance report as a CSV file.
- Stores app data in SQLite plus a local face-encoding file.

## Project Files

Only these files are needed for the working project:

```text
face_recognition_advanced.py  # main app
requirements.txt              # Python dependencies
README.md                     # setup and usage guide
FACE_RECOGNITION_GUIDE.md     # deeper technical/user guide
FACE_RECOGNITION_QUICKSTART.txt # short quick-start notes
TESTING.md                    # manual test checklist
.gitignore                    # keeps private/runtime files out of Git
```

Generated data is intentionally not committed:

```text
face_data/
attendance_YYYY-MM-DD.csv
*.db
*.pkl
```

## Requirements

- Python 3.9 or newer
- A working webcam
- `cmake` and Python development headers if `dlib` needs to build from source

On Ubuntu/Debian, install the system pieces first:

```bash
sudo apt update
sudo apt install cmake python3-dev
```

On Windows, install Microsoft Visual C++ Build Tools if `dlib` fails to install.

## Setup

Create a virtual environment from the project folder:

```bash
python -m venv .venv
source .venv/bin/activate
```

Install the dependencies:

```bash
python -m pip install --upgrade pip setuptools wheel
python -m pip install -r requirements.txt
```

On Windows, activate the environment with:

```bash
.venv\Scripts\activate
```

## Run

```bash
python face_recognition_advanced.py
```

When the camera window opens, use the keyboard controls below.

## Controls

| Key | Action |
| --- | --- |
| `N` | Start training a new face |
| `E` | Choose Employee while selecting a category |
| `V` | Choose VIP while selecting a category |
| `I` | Choose Visitor while selecting a category |
| `SPACE` | Capture a training sample |
| `ENTER` | Finish training |
| `S` | Show statistics in the terminal |
| `R` | Export today's attendance CSV |
| `ESC` | Cancel training |
| `Q` | Quit |

## Training A Face

1. Start the app and make sure your face is visible.
2. Press `N`.
3. Type the person's name in the terminal.
4. Pick a category with `E`, `V`, or `I`.
5. Press `SPACE` several times to capture samples.
6. Move slightly between samples so the app sees different angles and lighting.
7. Press `ENTER` to save the person.

Ten samples is the default target. More varied samples usually make recognition more reliable.

## Data And Privacy

FaceRecon creates a `face_data/` folder when it runs. That folder can contain:

- `face_database.db`, the SQLite database for people, recognitions, attendance, and unknown alerts.
- `face_encodings.pkl`, the trained face vectors.
- `photos/`, saved known-face and unknown-face snapshots.

Do not publish `face_data/`, `.db`, `.pkl`, or exported attendance CSV files unless everyone involved has given clear permission.

## Troubleshooting

If the camera does not open, check that another app is not already using it and that your system allows camera access.

If `face-recognition` or `dlib` fails to install, install `cmake`, Python development headers, and build tools, then run the install command again.

If recognition is slow, increase `process_every_n_frames` inside `face_recognition_advanced.py`.

If recognition misses trained people, capture more samples with better lighting and a few different face angles.

## Safety Note

This is a local demo-style project, not a production security system. Face recognition can be wrong, especially with poor lighting, motion blur, similar-looking people, or too few training samples. Use it responsibly and always respect privacy laws and consent.
