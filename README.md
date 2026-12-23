# Py-Animation (Python Animation Projects)

A curated collection of creative Python animations and visual effects — 3D hearts, blooming roses, ASCII video art, particle butterflies, and more.

> Original creator: **Biswajit Sahoo** (Instagram: [@neutron.py](https://www.instagram.com/neutron.py/))  
> Original repo: https://github.com/Biswajit-sahoo-code/Py-animation  
> This fork is maintained for easy setup, learning, and sharing.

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

> Note: Each project has its own dependencies. Use the `requirement.txt` / `Requirment.txt` inside the project folder.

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

### 2) Download this project
**Option A (recommended):**
```bash
git clone https://github.com/nethajii33/Py-animation.git
cd Py-animation
```

**Option B:** Click **Code → Download ZIP** on GitHub, then extract it.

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
Some scripts support extra options like `--save`, `--png 200`, or `--fast` (check the project's README).

---

## Step-by-step guide (for beginners)
See the full beginner-friendly guide here: **[SETUP_GUIDE.md](./SETUP_GUIDE.md)**

---

## Common issues & fixes

- **`python` is not recognized** (Windows): reinstall Python and tick **"Add Python to PATH"**, then reopen terminal.
- **`pip` not found**: try `python -m pip install -r requirement.txt`.
- **ModuleNotFoundError (pygame/numpy/cv2 etc.)**: install that folder's requirements file first.
- **FFmpeg not found / video not saving**: install FFmpeg and make sure `ffmpeg -version` works.
- **Window opens then closes immediately**: run from a terminal so you can see the error message.
- **Black window / slow performance**: close other heavy apps; try a `--fast` option if the script supports it.

---

## Make a video around this project (content idea)
- Record the terminal + output window side-by-side.
- Show: install → run command → final animation.
- Use a short hook like: "I made this animation using Python".
- For reel/short: pick `3D heart`, `3d Rose`, or `Glitter-butterfly` (most eye-catching).

---

## Credits & license
- All original creative work belongs to **Biswajit Sahoo (@neutron.py)**.
- Please keep attribution when sharing or remixing.
- See [LICENCE](./LICENCE) for permissions and restrictions.

If you like this project, support the original creator: https://www.instagram.com/neutron.py/
