# Step-by-Step Setup Guide (Py-Animation)

This guide helps you run any animation from this repo, even if you are new to Python.

## 1. Install Python
1. Download Python 3.10 or 3.11 from https://www.python.org/downloads/
2. **Windows users:** during install, tick **“Add Python to PATH”**.
3. Verify install:
   - Windows: `py --version` or `python --version`
   - Mac/Linux: `python3 --version`

## 2. Install FFmpeg (only for video export projects)
Some projects (like the 3D Rose / I-love-you-globe) can export MP4 videos and need FFmpeg.
- Windows: `winget install ffmpeg`
- macOS: `brew install ffmpeg`
- Ubuntu/Debian: `sudo apt install ffmpeg`

Verify: `ffmpeg -version`

## 3. Get the project
```bash
git clone https://github.com/nethajii33/Py-animation.git
cd Py-animation
```
(Or download ZIP from GitHub and extract.)

## 4. (Recommended) Create a virtual environment
This keeps dependencies clean per project.

**Windows (PowerShell):**
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**Mac/Linux:**
```bash
python3 -m venv .venv
source .venv/bin/activate
```

## 5. Pick a project and install its dependencies
Each folder has its own requirements file (`requirement.txt` or `Requirment.txt`).

### A) 3D Neon Heart (easy / popular)
```bash
cd "3D heart"
pip install -r requirement.txt
python neon_heart.py
```

### B) Blooming 3D Rose (exports video)
```bash
cd "3d Rose"
pip install -r Requirment.txt
python rose_vscode.py          # creates rose_vscode.mp4 (portrait)
# or
python rose_v6.py --save       # creates rose.mp4
python rose_v6.py --fast       # faster/smaller preview
```

### C) ASCII Eyes (video to ASCII)
```bash
cd "ASCII eyes"
pip install -r requirement.txt
python ascii_eyes.py
```
> Put your input video in the folder and update the `VIDEO` setting at the top of the script if needed.

### D) Glitter Butterfly
```bash
cd "Glitter-butterfly"
pip install -r requirment.txt
python main.py
```

### E) PHOTO-ASCII (turn a photo into living ASCII)
```bash
cd "PHOTO-ASCII"
pip install -r requirement.txt
python main.py
```
(See the folder README for image/path settings.)

## 6. How to record a video (for Reels/Shorts/YouTube)
1. Open the terminal and the animation window side-by-side (or record full screen).
2. Start screen recording (OBS / Xbox Game Bar on Windows / QuickTime on Mac).
3. Run the script and capture the output.
4. For exported MP4 projects (like `rose_vscode.py`), just use the generated `.mp4`.

### Suggested reel flow
- Hook (1-2s): “Made this with Python 🐍”
- Show the command: `python neon_heart.py` / `python rose_vscode.py`
- Show the final animation
- CTA: “Comment `LINK` and I’ll send the GitHub repo”

## 7. Troubleshooting
- **`python` not recognized (Windows):** reinstall Python and check “Add Python to PATH”.
- **`No module named ...`:** run `pip install -r requirement.txt` inside that project folder.
- **ffmpeg not found:** install FFmpeg and restart the terminal.
- **Permission/script errors on Windows venv:** run PowerShell as user and: `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` (once).
- **Slow render:** use `--fast` where available, or close other apps.

## 8. Credits
Original animations by **Biswajit Sahoo** ([@neutron.py](https://www.instagram.com/neutron.py/)).  
Respect the original [LICENCE](./LICENCE) when sharing or modifying.
