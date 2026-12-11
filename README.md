# ⚡ The Crimson Eye

What's up! Glad you made it here ⚡  
If you dropped in from my Instagram ([@hadi.f.hrp](https://instagram.com/hadi.f.hrp)) or found this through my portfolio, welcome aboard.

**The Crimson Eye** is a procedural, real-time ASCII art animation built from scratch in Python. Zero external video files or image assets—just pure math, custom noise shaders, and thousands of characters rendering live on your screen. Zero coding background—or just curious and want to learn how it works? No problem at all—you can dive into the code to learn and experiment, or get it running on your own laptop in about 2 minutes.

---

## 🕹️ Controls & Interactions

| Action | Desktop |
| :--- | :--- |
| **Restart Animation** | Press <kbd>R</kbd> |
| **Close Window** | Press <kbd>Esc</kbd> |

---

## 💻 Run It on Your Own Machine (No Coding Needed)

### Step 1: Set Up Python & VS Code (Both Free)
1. Download and install [Python 3](https://www.python.org/downloads/) *(make sure to check **"Add Python to PATH"** during installation)*.
2. Download and install [VS Code](https://code.visualstudio.com/)—a free, lightweight app for opening and running code.

### Step 2: Set Up the Project File
1. Create a new folder on your Desktop named `the-crimson-eye`.
2. In VS Code, go to **File → Open Folder** and select that folder.
3. Click the **New File** icon on the left sidebar and name it `eye_2.py`.
4. Open `eye_2.py` right here in this GitHub repository, click the **Copy raw file** button (overlapping squares icon at the top-right of the code viewer), and paste everything into your empty `eye_2.py`.
5. Hit <kbd>Ctrl + S</kbd> (Windows) or <kbd>Cmd + S</kbd> (Mac) to save.

### Step 3: Fire It Up
1. Open the terminal inside VS Code (<kbd>Ctrl + `</kbd> or go to **Terminal → New Terminal**).
2. Install NumPy by running:
   ```bash
   pip install numpy
   ```
   > *Why NumPy?* Every frame calculates real-time iris fibers, starfields, bloom lighting, and glitch tearing across thousands of ASCII cells at 30 FPS. NumPy handles all that matrix math smoothly in real time.
3. Run the animation:
   ```bash
   python eye_2.py
   ```
4. A window will pop up and render **The Crimson Eye** live on your screen. ⚡

---

## 🛠️ Built With

* Python 3
* NumPy
* Tkinter (Standard GUI Library)

---

## 🙌 Inspiration & Credits

Major shoutout and credit to [@buildmeri](https://instagram.com/buildmeri) and [@heidi.ascii](https://instagram.com/heidi.ascii) on Instagram for the creative spark and inspiration behind this project. ⚡

---

## 🔗 Find Me Online

* **Instagram:** [@hadi.f.hrp](https://instagram.com/hadi.f.hrp)
* **GitHub:** [@hadifebriansyah](https://github.com/hadifebriansyah)
