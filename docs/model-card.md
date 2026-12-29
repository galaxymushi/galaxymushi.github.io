# Optsam Fundus — Model Card (Clinical Research Prototype)

**Last updated:** 2026-11-04
**Status:** Clinical research prototype. Not a regulated medical device. Not clinically validated for standalone diagnosis.

## Model summary

| Property | Value |
| --- | --- |
| Architecture | ResNet-50 (torchvision), 5-class ICDR head + Grad-CAM + 4-Quadrant Anatomy Mapper |
| Checkpoint | `diabetic_retinopathy_model_int8.onnx` (`26.33 MB`, Render Cloud) |
| Training dataset | **3,662 clinical hospital fundus photographs** (APTOS-2019 Blindness Detection, Aravind Eye Hospital) |
| Held-out test accuracy (APTOS, n=549) | **70.3%** |
| Referable-DR recall (Grades 2–4) | **79.7%** (192 / 241 referable cases detected) |
| Normal retina precision (Grade 0) | **97.0%** (225 / 232 normal predictions correct) |
| Macro AUROC (1-vs-rest) | **0.885** |
| Expected Calibration Error (ECE) | **0.078** |
| Runtime | Int8-quantized ONNX, `onnxruntime` on Render Cloud API + 7-Stage Ophthalmic Gateway |

## Intended use

- Research and demonstration of AI-assisted diabetic retinopathy (DR) screening in eye-care practices.
- Experimental grading of retinal fundus photographs on the standard 0–4 ICDR scale:
  0 = No DR, 1 = Mild NPDR, 2 = Moderate NPDR, 3 = Severe NPDR, 4 = Proliferative DR.
- Screening decision support (CSME proximity, Cup-to-Disc Ratio glaucoma suspect flag, ETDRS 4-2-1 rule verification, and vascular tortuosity index).
- Supporting (never replacing) a licensed eye-care professional's clinical examination.

## Out of scope

- Standalone diagnostic or surgical treatment decisions without in-person specialist review.
- Non-retinal photographs, external eye photos, or grayscale scans (automatically rejected by the 7-Stage Ophthalmic Gateway).

## Privacy & data protection

Images are decoded and analyzed strictly in volatile memory. The API does not persist
images to disk, operates no database, and stores no patient records.
