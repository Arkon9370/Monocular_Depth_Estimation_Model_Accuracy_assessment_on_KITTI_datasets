# 📏 Monocular Depth Estimation — Per-Vehicle Accuracy Assessment on KITTI

A rigorous, per-vehicle evaluation framework for **Monocular Depth Estimation (MDE)** models on the **KITTI Eigen Split** dataset. The system uses **Mask2Former** panoptic segmentation to isolate individual vehicles, then benchmarks four state-of-the-art depth models across standard KITTI error metrics, horizontal angle, and distance ranges — with 2D and 3D polynomial trend surface visualizations.

---

## 📊 Key Results

| Model | Mean RMSE (m) | Median RMSE (m) | Std RMSE (m) |
|---|---|---|---|
| **DepthPro** | **1.567** | **1.087** | 1.454 |
| UniDepthV2 | 2.359 | 1.759 | 2.057 |
| VideoDepth (Metric) | 2.607 | 1.530 | 2.692 |
| VideoDepth (Relative) | 5.368 | 3.057 | 5.613 |

> Evaluated on the KITTI Eigen Split train set. All models use **median scale alignment** per vehicle against LiDAR ground truth. Depth range: 1 mm – 80 m. Minimum vehicle detection score: 0.90.

---

## 🖼️ Result Visualizations

### Image Models: DepthPro vs. UniDepthV2

**2D Scatter Plots** — GT Depth vs. Predicted Depth, GT Depth vs. RMSE, Horizontal Angle vs. RMSE

![2D Analysis](output_2d_final.png)

**3D Error Distribution** (Linear trend surface)

![3D Analysis](output_3d_final.png)

**3D Error Distribution** (Degree-3 polynomial trend surface)

![3D Analysis Deg3](output_3d_deg3_final.png)

### Video Models: VideoDepth Metric vs. Relative

**2D Scatter Plots**

![Video 2D Analysis](vid_output_500_2d.png)

**3D Error Distribution** (Degree-3 polynomial trend surface)

![Video 3D Analysis](vid_output_500_3d.png)

---

## 🧠 Models Evaluated

| Model | Source | Type | Notes |
|---|---|---|---|
| **DepthPro** | `apple/DepthPro-hf` (Hugging Face) | Image — Metric | Apple's metric depth model |
| **UniDepthV2** | Local pretrained weights (ViTL14) | Image — Metric | Universal metric depth |
| **VideoDepth_Metric** | Video Depth Anything (metric output) | Video — Metric | Depth from video frames, metric mode |
| **VideoDepth_Relative** | Video Depth Anything (relative output) | Video — Relative | Depth from video frames, relative mode |

**Segmentation backbone:** `facebook/mask2former-swin-large-coco-panoptic` — used to extract per-vehicle instance masks with a minimum confidence score of **0.90**.

---

## ⚙️ Evaluation Methodology

### Per-Vehicle Pipeline

```
KITTI RGB Frame + LiDAR GT Depth
         │
         ▼
 Mask2Former Panoptic Segmentation
 (score ≥ 0.90, class = 'car')
         │
         ▼
 For each car instance mask:
   ┌─────────────────────────────────────┐
   │  Apply Eigen Crop Mask              │
   │  (rows 44–396, full width)          │
   │  + valid GT depth filter (1mm–80m)  │
   └──────────────┬──────────────────────┘
                  │
                  ▼
   Median Scale Alignment per car:
   scale = median(GT_depth) / median(pred_depth)
                  │
                  ▼
   Compute error metrics:
   RMSE, Abs Rel, Sq Rel, RMSE_log,
   δ<1.25, δ<1.25², δ<1.25³
                  │
                  ▼
   Compute horizontal angle:
   θ = arctan((centroid_x − cx) / fx)
   fx = 721.5577 (KITTI focal length)
                  │
                  ▼
   Store: model, file, car_id, score,
          avg_gt_depth, avg_pred_depth,
          rmse, horizontal_angle
```

### Error Metrics (Standard KITTI / Monodepth2)

| Metric | Formula |
|---|---|
| **RMSE** | √( mean( (GT − pred)² ) ) |
| **Abs Rel** | mean( \|GT − pred\| / GT ) |
| **Sq Rel** | mean( (GT − pred)² / GT ) |
| **RMSE log** | √( mean( (log GT − log pred)² ) ) |
| **δ < 1.25ⁿ** | % of pixels where max(GT/pred, pred/GT) < 1.25ⁿ |

### Video Model Processing
KITTI RGB drives are compiled into `.mp4` videos using `process_kitti_drives.py`, then passed through **Video Depth Anything** to obtain per-frame depth maps. Frames are extracted as grayscale arrays (with optional inversion for metric output), aligned to the Eigen Split image list by frame index, and evaluated using the same per-car pipeline.

---

## 📁 Repository Structure

```
.
├── per_car_eval_wsl_final.ipynb              # Main evaluation notebook
├── process_kitti_drives.py                   # KITTI drives → MP4 videos
├── frames_to_video.py                        # Image frames → MP4 utility
├── requirements.txt                          # Python dependencies
│
├── Results/
│   ├── depth_evaluation_per_car_large_final.csv   # Per-car metrics: DepthPro & UniDepthV2 (1382 rows)
│   ├── depth_evaluation_per_car_train_dataset.csv # Per-car metrics: training subset
│   ├── depth_evaluation_video_models.csv           # Per-car metrics: VideoDepth models (3392 rows)
│   │
│   ├── output_2d_final.png         # 2D scatter plots — image models
│   ├── output_3d_final.png         # 3D linear trend surface — image models
│   ├── output_3d_deg3_final.png    # 3D degree-3 polynomial surface — image models
│   ├── vid_output_500_2d.png       # 2D scatter plots — video models
│   └── vid_output_500_3d.png       # 3D polynomial surface — video models
```

---

## 📦 Dependencies

Install all required packages:

```bash
pip install -r requirements.txt
```

Core packages:

| Package | Purpose |
|---|---|
| `torch` / `torchvision` | PyTorch GPU inference |
| `transformers` | DepthPro, Mask2Former (Hugging Face) |
| `numpy` / `pandas` | Numerical operations and data handling |
| `opencv-python` | Video frame extraction |
| `Pillow` | Image loading |
| `matplotlib` / `seaborn` | 2D and 3D plotting |
| `scikit-learn` | Polynomial regression for 3D trend surfaces |
| `tqdm` | Progress bars |
| `einops` / `timm` / `xformers` | UniDepthV2 and transformer model support |
| `imageio` / `decord` | Video processing |

> ⚠️ **GPU required.** Models are loaded in `float16` on CUDA. A GPU with ≥ 8GB VRAM is recommended.

---

## 🚀 Usage

### 1. Install Dependencies

```bash
pip install -r requirements.txt
```

### 2. Prepare the KITTI Eigen Split Dataset

Download the [KITTI Eigen Split](http://www.cvlibs.net/datasets/kitti/) dataset and ensure the folder structure follows:

```
kitti_eigen_split/
└── train/
    └── <date>/
        └── <date>_drive_<id>_sync/
            ├── image_02/data/*.png        # RGB frames
            └── proj_depth/groundtruth/image_02/*.png  # LiDAR GT depth
```

### 3. (Optional) Prepare Videos for VideoDepth Models

Convert KITTI drives to MP4 for video model evaluation:

```bash
python process_kitti_drives.py \
    --kitti_root /path/to/kitti_eigen_split \
    --output_dir /path/to/output_videos \
    --fps 10.0
```

The `frames_to_video.py` utility can also be used standalone:

```bash
python frames_to_video.py \
    -i /path/to/frames_folder \
    -o output.mp4 \
    --fps 10.0 \
    --ext png
```

### 4. Run the Evaluation Notebook

```bash
jupyter notebook per_car_eval_wsl_final.ipynb
```

Update the `root_path` variable in the notebook to point to your local KITTI dataset, then run all cells. The notebook will:

1. Load and index all KITTI image pairs
2. Load DepthPro, UniDepthV2, and Mask2Former models
3. Run per-car evaluation across the full dataset
4. Save results to CSV
5. Generate 2D and 3D analysis plots

---

## 📈 CSV Output Schema

| Column | Description |
|---|---|
| `model` | Model name (`DepthPro`, `UniDepthV2`, `VideoDepth_Metric`, `VideoDepth_Relative`) |
| `file_name` | KITTI frame filename (e.g., `0000000072.png`) |
| `car_id` | Unique ID of the detected vehicle instance |
| `car_score` | Mask2Former detection confidence (≥ 0.90) |
| `avg_gt_depth` | Mean LiDAR ground truth depth within car mask (m) |
| `avg_pred_depth` | Mean model-predicted depth within car mask after scale alignment (m) |
| `rmse` | RMSE between GT and predicted depth within car mask (m) |
| `horizontal_angle` | Azimuth angle of car centroid from image center (degrees) |

---

## 🔧 Key Configuration Parameters

```python
# In per_car_eval_wsl_final.ipynb

FOCAL_LENGTH_X = 721.5577      # KITTI camera intrinsic
min_depth = 1e-3               # Minimum valid depth (m)
max_depth = 80.0               # Maximum valid depth (m)
score_threshold = 0.90         # Minimum Mask2Former car detection score

# Eigen crop mask (applied to GT depth before evaluation)
top_row = 44
bottom_row = 396               # top + 352
```

---

## 📚 References

- Geiger, A. et al. (2012). *Are we ready for Autonomous Driving? The KITTI Vision Benchmark Suite.* CVPR. https://www.cvlibs.net/datasets/kitti/
- Cheng, B. et al. (2021). *Masked-attention Mask Transformer for Universal Image Segmentation (Mask2Former).* [arXiv:2112.01527](https://arxiv.org/abs/2112.01527)
- Bochkovskiy, A. et al. (2024). *Depth Pro: Sharp Monocular Metric Depth in Less Than a Second.* [arXiv:2410.02073](https://arxiv.org/abs/2410.02073)
- Piccinelli, L. et al. (2024). *UniDepth: Universal Monocular Metric Depth Estimation.* [arXiv:2403.18913](https://arxiv.org/abs/2403.18913)
- Wang, W. et al. (2024). *Depth Anything V2.* [arXiv:2406.09414](https://arxiv.org/abs/2406.09414)
- Eigen, D. et al. (2014). *Depth Map Prediction from a Single Image using a Multi-Scale Deep Network.* NeurIPS.

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE). Model weights are subject to their respective licenses on Hugging Face Hub.
