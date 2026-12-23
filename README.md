# Py-Animation (Python Animation Projects)

A curated collection of creative Python animations and visual effects — 3D hearts, blooming roses, ASCII video art, particle butterflies, and more. Perfect for learning Python visuals and creating reel/shorts content.

**Shared by:** Nethaji ([@nethajii33](https://www.instagram.com/nethajii33/)) — AI Builder & 7× Winner  
**Portfolio:** https://nethajii33.vercel.app  
**Original project by:** Biswajit Sahoo ([@neutron.py](https://www.instagram.com/neutron.py/)) — https://github.com/Biswajit-sahoo-code/Py-animation

---

## What's inside

| Folder | What it does | Main file |
|---|---|---|
| `3D heart` | Neon 3D heart animation (pygame + OpenCV) | `neon_heart.py` |
| `3d Rose` | Blooming particle rose (can export video) | `rose_vscode.py` / `rose_v6.py` |
| `ASCII eyes` | Turns a video into live ASCII animation | `ascii_eyes.py` |
| `Colour -eye` | Colour ASCII eye animation | `ascii_eye.py` |
| `Colourful ASCII` | Colourful ASCII video renderer | `ascii_video_hd.py` |
| `Couple-rose` | Couple rose animation | `rose_animation.py` |
| `Glitter-butterfly` | 3D glitter butterfly particle animation | `main.py` |
| `Gojo-drawing` | Terminal sketch/drawing effect | `gojo_terminal_sketch_color.py` |
| `I-love-you-globe` | "I love you" globe animation (exports MP4) | `main.py` (see folder) |
| `Love-you-heart` | 3D "I love you" heart with typed code panel | `main.py` (see folder) |
| `PHOTO-ASCII` | Turn any photo into living ASCII particles | `main.py` (see folder) |
| `B-day` | Birthday animation | `birthday_animation.py` |

> Each project has its own dependencies. Use the `requirement.txt` / `Requirment.txt` inside the project folder.

---

## Quick start (Windows / Mac / Linux)

### 1) Install prerequisites
- **Python 3.9+** (recommended 3.10/3.11)
  - Check: `python --version` (or `py --version` on Windows)
- **pip** (comes with Python)
- **FFmpeg** (only needed for projects that export `.mp4` video)
  - Windows: `winget install ffmpeg`
  - macOS: `brew install ffmpeg`
  - Ubuntu/Debian: `sudo apt install ffmpeg`
  - Check: `ffmpeg -version`

### 2) Clone this repo
```bash
git clone https://github.com/nethajii33/Py-animation.git
cd Py-animation
```

Or click **Code → Download ZIP** and extract it.

### 3) Pick an animation and install its requirements
Example (3D Rose):
```bash
cd "3d Rose"
pip install -r Requirment.txt
python rose_vscode.py
```

Example (Neon 3D Heart):
```bash
cd "3D heart"
pip install -r requirement.txt
python neon_heart.py
```

Example (ASCII Eyes):
```bash
cd "ASCII eyes"
pip install -r requirement.txt
python ascii_eyes.py
```

### 4) Run
Most projects run with:
```bash
python <script_name>.py
```
Some scripts support extra options like `--save`, `--png 200`, or `--fast` (check the project folder README if present).

---

## Step-by-step (beginner friendly)

1. **Install Python** (tick “Add Python to PATH” on Windows).
2. **Install FFmpeg** if you want to export MP4 videos.
3. **Clone / download** this repository.
4. **Open terminal** inside the project folder you want (e.g. `3D heart`).
5. **Install dependencies**: `pip install -r requirement.txt` (or the file name in that folder).
6. **Run the script**: `python neon_heart.py` (or the script in that folder).
7. **Record** the window for your reel/short if you want to post it.

Tip (optional): use a virtual environment
```bash
python -m venv .venv
# Windows: .\.venv\Scripts\activate
# Mac/Linux: source .venv/bin/activate
```

---

## Common issues & fixes

- **`python` is not recognized** (Windows): reinstall Python and tick **"Add Python to PATH"**, then reopen terminal.
- **`pip` not found**: try `python -m pip install -r requirement.txt`.
- **ModuleNotFoundError (pygame/numpy/cv2 etc.)**: install that folder's requirements file first.
- **FFmpeg not found / video not saving**: install FFmpeg and make sure `ffmpeg -version` works.
- **Window opens then closes immediately**: run from a terminal so you can see the error message.
- **Black window / slow performance**: close other heavy apps; try a `--fast` option if the script supports it.

---

## Make a video around this (Reel/Short idea)

**Best picks:** `3d Rose`, `3D heart`, `Glitter-butterfly`

**Simple 20–30s flow**
1. Hook: “I made this animation using Python 🐍”
2. Show terminal: install + run command
3. Show the animation result
4. CTA: “Comment `LINK` and I’ll send the GitHub repo”

**Ready-to-use caption**
Built this animation using Python 🐍✨  
Comment “LINK” for the GitHub repo + setup steps.  
#python #coding #animation #creativecoding #developer

**Comment reply (when someone comments “LINK”)**
Here’s the repo: https://github.com/nethajii33/Py-animation  
Open a folder, install its `requirement.txt`, then run the `.py` file (steps in README).  
Follow for more builds: https://www.instagram.com/nethajii33/

---

## Credits & license
- Original project and animations by **Biswajit Sahoo** ([@neutron.py](https://www.instagram.com/neutron.py/)). Source: https://github.com/Biswajit-sahoo-code/Py-animation
- Please respect the original license included in this repository: [LICENCE](./LICENCE).

## Connect (Nethaji / nethajii33)
- Instagram: https://www.instagram.com/nethajii33/
- Portfolio: https://nethajii33.vercel.app
- GitHub: https://github.com/nethajii33
