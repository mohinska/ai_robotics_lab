# UCU Robotics Lab

| Notebook | Topic | Extra packages |
|---|---|---|
| `1_planning_task.ipynb` | Motion planning with RRT in 2D | none (numpy, matplotlib) |
| `2_control_task.ipynb` | Optimal control with Crocoddyl (unicycle, bicopter) | `crocoddyl`, `meshcat`, plus the `utils/` folder of this repo |
| `3_vla_task.ipynb` | Train, break and fix a tiny Vision-Language-Action robot (imitation learning) | `torch`, `sentence-transformers` (both preinstalled on Colab) |

You can run the notebooks **locally** (option A) or in **Google Colab** (option B).
Use Colab if you cannot install things on your machine or Jupyter does not work for you;
it only needs a browser and a Google account.

## Feedback

I would be happy to hear your [feedback](https://docs.google.com/forms/d/e/1FAIpQLSe4hOZpauONLWbLK79gW1wlnoNWzednu9uPFE9qRgG4x-4R-w/viewform) about the lecture and practicals. Thanks a lot!

---

## Option A: run locally with pixi

1. Install [pixi](https://pixi.sh/latest/#installation):
   ```bash
   curl -fsSL https://pixi.sh/install.sh | sh
   ```
2. Clone this repository and install the environment (this reads `pixi.toml`):
   ```bash
   git clone https://github.com/kzorina/ucu_robotics_lab.git
   cd ucu_robotics_lab
   pixi install
   ```
3. Start Jupyter from the repository root and open a notebook:
   ```bash
   pixi run jupyter lab
   ```

**GPU (optional, for `3_vla_task.ipynb`).** The default environment uses the CPU build of PyTorch, which is
enough (about 10 minutes for the whole VLA notebook). If you have an NVIDIA GPU with a recent driver
(CUDA 13), use the `gpu` environment instead (about 1–2 minutes):
```bash
pixi run -e gpu jupyter lab
```

The reference scripts in `tp1/` can be run from the repository root, e.g.
```bash
pixi run python -m tp1.unicycle_toward_origin
```

<details>
<summary>How the pixi environment was created (for maintainers)</summary>

```bash
pixi init
pixi add python=3.12 pillow shapely jupyter matplotlib
pixi add --pypi gepetuto meshcat crocoddyl mim-solvers sentence-transformers
# PyTorch: `pytorch-cpu` in the default environment, `pytorch-gpu` in the `gpu` environment
# (see the [feature.*] and [environments] sections of pixi.toml)
```
</details>

---

## Option B: run in Google Colab

### 1. Open the notebook in Colab

Either click one of these links:

- [Open `1_planning_task.ipynb` in Colab](https://colab.research.google.com/github/kzorina/ucu_robotics_lab/blob/main/1_planning_task.ipynb)
- [Open `2_control_task.ipynb` in Colab](https://colab.research.google.com/github/kzorina/ucu_robotics_lab/blob/main/2_control_task.ipynb)
- [Open `3_vla_task.ipynb` in Colab](https://colab.research.google.com/github/kzorina/ucu_robotics_lab/blob/main/3_vla_task.ipynb)

or go to [colab.research.google.com](https://colab.research.google.com), choose
**File → Open notebook → GitHub**, paste `https://github.com/kzorina/ucu_robotics_lab`
and pick the notebook.

> **Save your work first:** choose **File → Save a copy in Drive** right away.
> Otherwise your changes are lost when the Colab session ends.

### 2. Planning task (`1_planning_task.ipynb`)

This one needs no setup: Colab already has numpy and matplotlib. Just run the cells.

### 3. Control task (`2_control_task.ipynb`)

This notebook needs Crocoddyl and the helper code in `utils/`. **Insert a new code cell at
the very top** (**+ Code**), paste the following and run it before anything else:

```python
# --- Colab setup: get the helper code and install the dependencies ---
![ -d ucu_robotics_lab ] || git clone -q https://github.com/kzorina/ucu_robotics_lab.git
%cd /content/ucu_robotics_lab
!pip install -q crocoddyl mim-solvers meshcat
```

It takes about a minute. After that, run the rest of the notebook as usual.
If the `crocoddyl` fails to import - try to Restart the session (Runtime -> Restart session)
After this you would need to re-run `%cd /content/ucu_robotics_lab` cell

**Notes**

- If you get an error about `numpy` (or another package) after the install, go to
  **Runtime → Restart session**, run the setup cell again (it skips the download the second time),
  and continue.
- If you restart or reconnect the runtime, run the setup cell again: Colab gives you a new
  machine and does not keep installed packages or the working folder.
- **3D visualization:** the bicopter cell that ends with `viewer.render_static()` shows the
  animation directly in the notebook, so it works in Colab. Links like
  `http://127.0.0.1:7000/static/` (printed when the viewer starts) and `viewer.jupyter_cell()`
  point to *Colab's* machine, not yours, so they **do not work in Colab**. Ignore them.
- The matplotlib plots work the same as locally.

### 4. VLA task (`3_vla_task.ipynb`)

No setup needed: the notebook is self-contained, and PyTorch and `sentence-transformers` are preinstalled on Colab
(the first cell installs `sentence-transformers` if it is missing). The first run downloads a small pretrained
language model (~90 MB).

- **Faster with a GPU:** choose **Runtime → Change runtime type → T4 GPU** before running. The whole notebook then
  takes about 1–2 minutes instead of about 10 on the CPU. If no GPU is available, the CPU works too.
- Training is random, so your numbers will differ a bit from your neighbour's; the conclusions should not.

### Without GitHub access

If you can't open the repository from Colab, download it as a ZIP (**Code → Download ZIP** on
GitHub), then in Colab:

1. **File → Upload notebook** and choose the notebook.
2. Open the **Files** panel (folder icon on the left) and upload the ZIP file.
3. Use this setup cell instead of the one above:
   ```python
   !unzip -qo /content/ucu_robotics_lab-main.zip -d /content
   %cd /content/ucu_robotics_lab-main
   !pip install -q crocoddyl mim-solvers meshcat
   ```
