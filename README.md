# UCU Robotics Lab

---

## Run in Google Colab

### 1. Open the notebook in Colab

[![planning](https://img.shields.io/badge/planning-Open_in_Colab-F9AB00?logo=googlecolab&logoColor=white)](https://colab.research.google.com/github/mohinska/ai_robotics_lab/blob/main/1_planning_task.ipynb)
[![control](https://img.shields.io/badge/control-Open_in_Colab-F9AB00?logo=googlecolab&logoColor=white)](https://colab.research.google.com/github/mohinska/ai_robotics_lab/blob/main/2_control_task.ipynb)
[![vla](https://img.shields.io/badge/vla-Open_in_Colab-F9AB00?logo=googlecolab&logoColor=white)](https://colab.research.google.com/github/mohinska/ai_robotics_lab/blob/main/3_vla_task.ipynb)


### 2. Planning task (`1_planning_task.ipynb`)

This one needs no setup: Colab already has numpy and matplotlib. Just run the cells.

### 3. Control task (`2_control_task.ipynb`)

The **first code cell** of the notebook (`Colab setup`) installs Crocoddyl and gets the helper code in `utils/`.
Run it before anything else. It takes about a minute. After that, run the rest of the notebook as usual.
If `crocoddyl` fails to import, restart the session (**Runtime → Restart session**) and run the setup cell again.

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
