# Cloud Training Guide (Kaggle GPU — free)

Training the model locally would take many hours on CPU and could crash a
small PC. This guide trains on Kaggle's free GPU instead, then you download the
checkpoint and point the app at it.

The current setup (2026-10-21) uses a **public mirror** of APTOS 2019, so you
do **not** need to join the Kaggle competition:

- Data: `sovitrath/diabetic-retinopathy-224x224-2019-data` (250 MB, 224×224
  images in `colored_images/<Class>/<file>.png`, 3662 images, no CSV — the
  notebook builds `train.csv` from the class folders).
- Code: private dataset `emamsodoki/retinaai-training-code` (a zip of this
  `training/` folder), pushed via the CLI as
  `kaggle kernels push -p kaggle-kernel` (metadata in
  `training/kernel-metadata.json`).

## What you need

- A free Kaggle account (needs phone verification)
- A Kaggle API token (`KGAT_...`) — saved on this PC at `~/.kaggle/access_token`
  for the CLI, never committed to git

## Step 1 — Upload the training code (one time)

1. Zip the `training/` folder and create a **private** Kaggle dataset named
   `retinaai-training-code` (done — `emamsodoki/retinaai-training-code`).
2. Stage the kernel files (after any edit to `kaggle-train.ipynb` or
   `train.py`):

   ```bash
   cd training && cp kaggle-train.ipynb kernel-metadata.json train.py \
     dataset.py evaluate.py requirements.txt kaggle-kernel/
   ```

3. Push + run:

   ```bash
   kaggle kernels push -p kaggle-kernel
   kaggle kernels status emamsodoki/retinaai-dr-train
   ```

   GPU, internet and both datasets are declared in `kernel-metadata.json`.

## Step 2 — Monitor and download

```bash
kaggle kernels status emamsodoki/retinaai-dr-train   # wait for "complete"
kaggle kernels output emamsodoki/retinaai-dr-train -p runs/   # metrics + best.pth
```

Training takes roughly 30–60 minutes on the free T4 (224×224 images, 10
epochs, ResNet-50, batch 32).

**Report the numbers honestly:** they are held-out test performance on the
dataset used — experimental, not clinical validation. The mirror has no
patient ids, so the pipeline warns and uses image-level splits.

## Results — run of 2026-10-22 (kernel v3, ResNet-50, 10 epochs, 224×224)

Saved in `training/kaggle-run-results/` (metrics + config). Held-out test set:
549 images (image-level split, seed 42). Full per-class numbers are in the
JSON; headline numbers:

| Metric | Value | Honest read |
| --- | --- | --- |
| Test accuracy | 70.3% | beats random (20%) and majority class (47.4%) — the model learned real signal |
| Macro-F1 | 0.595 | modest — fine-grained classes are hard |
| AUROC (one-vs-rest, macro) | 0.885 | good separation overall |
| ECE (calibration) | 0.078 | confidences are fairly well calibrated |
| No DR recall / precision | 86.5% / 97.0% | strong — rarely misses healthy eyes |
| Mild recall / precision | 81.3% / 33.3% | catches most mild cases but many false alarms |
| Moderate recall | 48.3% | too low for screening — moderate DR is often missed |
| Severe recall | 59.0% | weak |
| Proliferative recall | 51.0% | weak |

The confusion is mostly between neighbouring grades (mild ↔ moderate is the
biggest), which is the known behaviour of APTOS-trained models at 224×224.

**Verdict:** a genuine, reproducible baseline — NOT clinical-grade. Referable
DR (moderate+) sensitivity is far below what a screening tool needs. The
deployed app keeps its current checkpoint for now; this run proves the
pipeline works and gives honest numbers to beat in a future, stronger run
(higher resolution, more epochs, better splits).

Weights backup: `best.pth` / `last.pth` remain downloadable from the Kaggle
kernel outputs (`kaggle kernels output emamsodoki/retinaai-dr-train`) plus a
local copy in `training/runs/aptos-resnet50/`.

## Using your checkpoint in the app

- **Local:** replace `backend/models/diabetic_retinopathy_full_model.pth` with
  `best.pth` (or set `RETINAAI_MODEL_PATH`) and restart the API.
- **Render (deployed backend):** only swap it in if the test metrics justify
  it — export to int8 ONNX (`scripts/export_onnx.py`) and rebuild the image in
  `galaxymushizo-netizen/retinaai-pro-api`.

## Notes on APTOS id codes

APTOS 2019 filenames (`id_code`) do **not** encode patient ids, so the
pipeline warns and falls back to image-level splits. If you need strict
patient-level splitting, use the EyePACS 2015 dataset, whose filenames follow
`{patient}_{side}.jpeg` — the pipeline splits by patient automatically.
