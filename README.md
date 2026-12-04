# Adversarial Search — Connect Four

This project explores adversarial search techniques through the game of Connect Four. The Jupyter Notebook builds the game environment, represents the board state, evaluates positions with a heuristic function, and demonstrates game play and search using Minimax with Alpha-Beta Pruning.

## Project files

```text
.
├── game2-hw.ipynb
├── environment.yml
├── requirements.txt
└── README.md
```

## 1. Requirements

Before setting up the project, make sure you have:

- **Python 3.10** (via Miniforge / `conda` or standard Python `venv`)
- **Miniforge (`conda`)** or **pip** (Python package installer)
- **Git** (to clone the repository)
- A terminal or command prompt
- A web browser to use JupyterLab

The required packages are listed in `environment.yml` (for Miniforge / `conda`) and `requirements.txt` (for `pip`). The notebook imports NumPy and Matplotlib and uses the `ipympl` widget backend for interactive plots.

## 2. Set up the Python environment

You can set up the environment using **Miniforge (`conda`)** or Python's built-in **`venv`**.

### Option A: Miniforge (`conda`) — Recommended

Create an `environment.yml` file in the project root with the following contents:

```yaml
name: connect-four-search
channels:
  - conda-forge
dependencies:
  - python=3.10
  - numpy
  - matplotlib
  - ipympl
  - ipywidgets
  - jupyterlab
  - jupyterlab_widgets
```

Open your terminal in the project folder and run:

```bash
# Create the environment using environment.yml
conda env create -f environment.yml

# Activate the environment
conda activate connect-four-search
```

When the environment is active, your terminal prompt usually shows `(connect-four-search)`.

### Option B: Python `venv` + `pip`

A virtual environment keeps this project's packages separate from other Python projects on your computer.

#### Windows (PowerShell)

Open PowerShell in the project folder and run:

```powershell
# Create a virtual environment named .venv
py -3.10 -m venv .venv

# Activate the environment
.\.venv\Scripts\Activate.ps1
```

If PowerShell prevents activation, open Command Prompt and run:

```bat
.venv\Scripts\activate.bat
```

#### macOS / Linux

Open Terminal in the project folder and run:

```bash
# Create a virtual environment named .venv
python3 -m venv .venv

# Activate the environment
source .venv/bin/activate
```

When the environment is active, your terminal prompt usually shows `(.venv)`.

## 3. Install the project dependencies

If you used **Option A (Miniforge)**, all dependencies in `environment.yml` are already installed when `conda env create -f environment.yml` completes.

If you used **Option B (`venv`)**, activate your virtual environment and run:

```bash
# Upgrade pip
python -m pip install --upgrade pip

# Install all packages listed in requirements.txt
python -m pip install -r requirements.txt
```

The main packages are:

| Package | Purpose |
|---|---|
| `numpy` | Stores and processes the Connect Four board data |
| `matplotlib` | Displays the game board and plots |
| `ipympl` | Enables interactive Matplotlib plots in Jupyter |
| `ipywidgets` | Provides Jupyter widget support |
| `jupyterlab` | Runs the notebook environment |
| `jupyterlab_widgets` | Provides widget support in JupyterLab |

## 4. Get the project

If you are using the GitHub repository, clone it and enter the project folder:

```bash
git clone <YOUR-PUBLIC-REPOSITORY-URL>
cd <YOUR-REPOSITORY-FOLDER>
```

Replace the placeholders with your actual public repository URL and folder name.

If you have already downloaded the project files, open a terminal in the folder containing `game2-hw.ipynb`, `environment.yml`, `requirements.txt`, and `README.md` instead.

## 5. Run JupyterLab

Make sure your environment (`connect-four-search` or `.venv`) is activated, then run:

```bash
# Launch JupyterLab
jupyter lab
```

JupyterLab will open in your browser. Open `game2-hw.ipynb` from the file browser.

## 6. Run and test the notebook

1. Open `game2-hw.ipynb`.
2. Select **Kernel → Restart Kernel and Run All Cells**.
3. Wait for all cells to finish executing.
4. Check that no cell displays an error.
5. Confirm that the game board and interactive visualizations display correctly.
6. Save the notebook with its outputs visible.

The notebook uses `%matplotlib widget`. If the interactive plot does not display after installing the dependencies, stop the JupyterLab server, close the browser tab, start JupyterLab again, and reopen the notebook.

## 7. Notebook contents

The notebook covers these parts:

1. **Game environment and initial state** — creates the Connect Four board.
2. **State representation and game functions** — defines the board, available moves, result of a move, terminal-state checking, and utility.
3. **Heuristic evaluation** — evaluates board positions to help the search algorithm choose moves.
4. **Board visualization and Human vs Human play** — displays the board and supports interactive play.
5. **Minimax with Alpha-Beta Pruning** — searches possible moves to a selected depth and prunes branches that cannot change the final decision.

## 8. Game representation

- The board contains 6 rows and 7 columns.
- `0` represents an empty cell.
- `1` represents the Red player.
- `-1` represents the Yellow player.
- Red moves first.
- A player wins by connecting four pieces horizontally, vertically, or diagonally.

## 9. Deactivate the environment

When you finish working on the project, you can leave the environment:

* **Miniforge (`conda`):**

  ```bash
  conda deactivate
  ```

* **Python `venv`:**

  ```bash
  deactivate
  ```

You can activate it again next time using the activation command for your operating system or environment manager.

## 10. Submission checklist

Before submitting, make sure the repository contains:

- [ ] `game2-hw.ipynb` — notebook saved with outputs visible and tested using Restart and Run All.
- [ ] `environment.yml` — Conda/Miniforge environment specification.
- [ ] `requirements.txt` — project dependencies.
- [ ] `README.md` — project description and environment setup instructions.
- [ ] A public GitHub repository link, as required by the assignment.

**Important:** Do not upload the `.venv` folder or Conda environment directories to GitHub. They can be recreated by following the setup instructions above.