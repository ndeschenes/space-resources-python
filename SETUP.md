# Environment Setup (Windows, everything in this D: folder)

Updated July 2026 for the new python.org install manager.

## 1. Install Python (once)

Python 3.14+ is distributed via the **Python install manager** (`python-manager-xx.x.msix` from python.org) — there is no click-through wizard anymore.

1. Double-click the downloaded `.msix` and install it.
2. Open PowerShell (Start menu → type "PowerShell") and run:
   ```
   py install 3.14
   ```

Note: the manager puts the Python runtime (~200 MB) in its default location on C:. The big packages (1–2 GB) go in this folder's `.venv` on D: — that's where the space savings are.

## 2. Install VS Code (once)

https://code.visualstudio.com/ — default install is fine. Then open VS Code, click the Extensions icon (four squares, left sidebar), and install:
- **Python** (Microsoft)
- **Jupyter** (Microsoft)

## 3. Create the environment (once)

In VS Code: File → Open Folder → `D:\Grad School\PhD\Study\Python`.
Then Terminal → New Terminal, and run these one at a time:

```
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

If line 2 fails with a red "running scripts is disabled" error, run this once and retry:
```
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

Success looks like `(.venv)` at the start of your terminal prompt and pip downloading packages.

## 4. Open and run a notebook

1. Click `module1_numpy_lunar_foundations.ipynb` in the VS Code file list.
2. Top right: **Select Kernel** → Python Environments → the `.venv` entry. Accept if it offers to install ipykernel.
3. Click the first code cell, press **Shift+Enter**. That runs the cell and moves to the next — it is 90% of notebook usage.

Other essentials: **Ctrl+Enter** runs without advancing; the **Restart** button (top toolbar) wipes all variables so you can rerun top-to-bottom; cells depend on earlier cells, so always work top to bottom.

## 5. Daily workflow (every session)

Open VS Code → it remembers this folder → open the notebook → Shift+Enter through your work. The `.venv` is picked up automatically once selected. Nothing to activate manually when using notebooks in VS Code.

## 6. GitHub repo (Month 1 deliverable — set up after Module 1 works)

Create a `.gitignore` in this folder containing:
```
data/
.venv/
.ipynb_checkpoints/
__pycache__/
```
Then, in the VS Code terminal: `git init`, `git add .`, `git commit -m "Module 1"`. Publishing to GitHub can be done from VS Code's Source Control panel (it will prompt you to sign in).

## 7. Data

Module 1's final section downloads the LOLA data (~2 MB) automatically into `data/` inside this folder. Source:
https://imbrium.mit.edu/DATA/LOLA_GDR/CYLINDRICAL/IMG/ (`LDEM_4.IMG` + `LDEM_4.LBL`)

## SD-card cautions

- Don't eject or unmount D: while VS Code or Python is running.
- SD read/write is slower than an internal SSD — irrelevant at Month 1 data sizes, revisit for Month 6 hyperspectral work.
