# CPICS Full-Frame ROI Extractor (YOLO + OpenCV)

A standalone, open-source Jupyter Notebook workflow (`cpics_yolo_roi_extractor-v2.ipynb`) for detecting organisms and particles in **Continuous Particle Imaging and Classification System (CPICS)** full-frame images, filtering out blurry background debris, applying protective padding around delicate appendages (such as copepod antennae), and exporting cropped `.png` Regions of Interest (ROIs) with physical size measurements.

---

## Folder Contents

* `cpics_yolo_roi_extractor-v2.ipynb` — Main 5-step interactive notebook with single-frame parameter tuning and batch extraction with a live progress bar and throttled in-place preview.
* `requirements.txt` — Python package dependencies (`opencv-python`, `numpy`, `pandas`, `matplotlib`, `ultralytics`).
* `.gitignore` — Prevents raw full-frame image directories, extracted ROI folders, and large YOLO weight files (`.pt`, `.onnx`) from accidentally being committed to GitHub.

---

## Installation & Setup

From inside this subfolder, create or activate your Python environment and install the required packages:

```bash
pip install -r requirements.txt
```

Then launch JupyterLab, Jupyter Notebook, or open the `.ipynb` file directly in VS Code:

```bash
jupyter lab cpics_yolo_roi_extractor-v2.ipynb
```

---

## How to Run the Workflow

1. **Step 1 (Load Packages):** Run once to load OpenCV, NumPy, Pandas, Matplotlib, and Jupyter live-display tools.
2. **Step 2 (Settings):** Edit your folder paths and extraction thresholds in one place:
   * **`INPUT_PATH`** — Point to a single full-frame image or a directory tree (nested CPICS `YYYYMMDD/HH/` folders are searched automatically).
   * **`DETECTOR_MODE`**:
     * `"opencv"` — Uses darkfield background subtraction, contrast thresholding (`INTENSITY_THRESHOLD`), and focus scoring. Requires **no trained weights**—ideal for immediate extraction or building an initial training set.
     * `"yolo"` — Runs a custom plankton YOLO model (`.pt` or `.onnx`) via `ultralytics`. Supports sliding-window tiling (`USE_TILING = True`) so small organisms in large full frames are not missed.
   * **Filtering & Padding:** Tune `PADDING_FRACTION` / `MIN_PADDING_PX` (margin around organisms), `MIN_AREA_PX2` / `MAX_AREA_PX2` (size bounds in $\text{px}^2$), and `MIN_FOCUS_SCORE` ($0.0\text{--}1.0$ sharpness threshold).
   * **Calibration:** Set `PIXEL_SIZE_UM` (defaults to $4.54\ \mu\text{m/pixel}$ for the native CPICS $0.9\times$ telecentric lens).
3. **Step 3 (Initialize Engine):** Loads the detection, Tenengrad focus-scoring, and padding functions.
4. **Step 4 (Single-Frame Check):** Tests your settings on **one frame** first, displaying kept padded crops (green), tight measurement boxes (yellow), and filtered-out candidates (red), followed by a thumbnail gallery.
5. **Step 5 (Batch Extraction):** Processes the entire `INPUT_PATH` folder with a live HTML progress bar (`frames/s`, saved count, `ETA`) and a lightweight in-place JPEG preview window.

---

## Outputs (`OUTPUT_DIR`)

* **`rois/`** — Lossless `.png` crops named `<frame_stem>.<roi_index>.png`.
* **`annotated_frames/`** *(optional, off by default for speed)* — Full-frame images overlaid with green/yellow/red bounding boxes.
* **`roi_metadata.csv`** — Table of every kept ROI, including:
  * `source_frame`, `roi_filename`, `class_id`, `class_name`, `confidence`
  * Tight organism coordinates (`xmin`, `ymin`, `xmax`, `ymax`) and padded crop coordinates (`pad_xmin`, `pad_ymin`, `pad_xmax`, `pad_ymax`)
  * Pixel dimensions (`tight_width_px`, `tight_height_px`, `padded_width_px`, `padded_height_px`)
  * Calibrated physical size in millimeters (`tight_width_mm`, `tight_height_mm`) computed from the **tight** unpadded box
  * `area_px2`, `focus_score`, and `pixel_size_um`