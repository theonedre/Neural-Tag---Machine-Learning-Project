# NeuralTag — Automated Number-Plate Reader Prototype

Reads the alphanumeric characters from an **already-cropped** vehicle plate image, scores its own confidence, and routes each read to **AUTO-ACCEPT** or **HUMAN REVIEW**.

Built for ISM 6642 (Machine Learning for Business Applications) by Andrew Ochoa, Chovitta Ariza, and Andrei Taylor.

---

## Run the demo — one command

Open the notebook in Google Colab and choose **Runtime → Run all**:

```
https://colab.research.google.com/github/theonedre/Neural-Tag---Machine-Learning-Project/blob/main/Neural_Tag_Final_Project.ipynb
```

> That single link is the whole setup: Colab installs the dependencies, downloads the trained weights, and launches the demo interface in the final cell.

**To run locally instead:**

```bash
pip install -r requirements.txt && jupyter notebook Neural_Tag_Final_Project.ipynb
```

Then Cell → Run All. The last cell prints a local URL for the upload interface.

---

## What the demo does

The final cell launches a Gradio interface. Upload any cropped plate or tag image — including one the team has never seen — and it returns:

- the recognized character string
- how many characters were segmented
- plate confidence and per-character confidence
- the routing decision (AUTO-ACCEPT or HUMAN REVIEW)
- a segmentation overlay showing exactly what the model was looking at

The model is **not** retrained when you submit an image. Inference runs on CPU if no GPU is available.

---

## Scope

**In scope:** an already-cropped plate image → character segmentation → CNN classification → confidence-based routing.

**Explicitly out of scope:** full-scene plate localization. We assume the plate has already been cropped from the vehicle photo. Finding the plate within a wider scene is a separate detection problem and we do not attempt it.

Also not attempted, and documented as future work: training-time data augmentation, a hyperparameter tuning sweep, fine-tuning on printed plate typefaces, and a human-review resolution interface.

---

## Measured results

All figures come from a single top-to-bottom execution with `SEED = 42`, recorded in `outputs/run_manifest.json`.

| Metric | Result | Conditions |
|---|---|---|
| Character accuracy | **90.63%** | 116,323 held-out EMNIST test images, never seen in training or validation |
| Character accuracy (plate pipeline) | **92.08%** | 240 rendered plates, 6 characters each |
| Plate exact-match accuracy | **66.67%** | same 240 plates; all six characters must be correct |
| Segmentation success | **99.17%** | counted separately from recognition |
| Auto-accept rate @ 0.80 | **34.17%** | share of plates cleared without human review |
| False auto-accept rate @ 0.80 | **0.83%** | auto-accepted plates that were actually wrong |

Plate figures are measured across six conditions (clean, blur, noise, rotation, blur+noise, rotation+noise — 40 plates each). Per-condition results are in `outputs/plate_metrics_by_condition.csv`.

**Why plate accuracy is well below character accuracy:** a six-character plate is correct only if all six characters are. At 92.08% per character, independent errors would predict 0.9208⁶ ≈ 61.0%. We measured 66.67%, which is *above* that — meaning errors cluster within the same plates rather than scattering randomly.

---

## Model

A CNN written from scratch in PyTorch. **No off-the-shelf OCR engine** (Tesseract, EasyOCR, PaddleOCR, or any cloud OCR API) is used anywhere in the recognition path.

- 3 convolutional stages (32 → 64 → 128 filters), batch normalization on the first two, max pooling
- 256-unit dense layer, dropout 0.35, 36-class output (0–9, A–Z)
- **1,708,004** trainable parameters
- 8 epochs, batch size 512, learning rate 1e-3, weighted cross-entropy for class imbalance

**Data:** EMNIST ByClass. Images are stored transposed relative to MNIST convention — we correct this in the loader and assert the result so the fix cannot silently regress. The 62 classes are case-folded to 36 because plates do not distinguish case. Splits are 628,139 train / 69,793 validation / 116,323 held-out test.

---

## Repository contents

| File | Purpose |
|---|---|
| `Neural_Tag_Final_Project.ipynb` | The complete pipeline: data, training, evaluation, demo |
| `requirements.txt` | Pinned dependencies |
| `outputs/` | Metrics, figures, and the run manifest from the measured run |
| `AI_DISCLOSURE.md` | Where AI assistance was used |

---

## Notes for anyone running this fresh

**Model weights.** The notebook downloads a trained checkpoint (`neural_tag_cnn.pt`, ~6.8 MB) from Google Drive via the `MODEL_WEIGHTS_URL` in the configuration cell. The file is shared publicly (*Anyone with the link — Viewer*), so no Google sign-in is required.

If that download fails, the notebook **stops rather than silently retraining** — `ALLOW_TRAINING = False` is a deliberate safety switch, not a bug. To train from scratch instead, set `ALLOW_TRAINING = True` and expect roughly 15–25 minutes on a GPU.

**GPU is optional.** Training benefits from one; inference and evaluation run fine on CPU. We verified the checkpoint reloads and reproduces the same accuracy on a CPU-only runtime.

**Torch version.** `requirements.txt` pins plain `torch` rather than the CUDA-specific `2.11.0+cu128` build recorded in `outputs/environment.txt`, so `pip install` works on CPU-only machines. Colab supplies its own CUDA build.

**Fonts.** Synthetic plate generation needs a bold TrueType font. The loader tries DejaVu and Liberation, searches the system font tree, checks the standard macOS and Windows locations, and finally falls back to the DejaVu font bundled with matplotlib — so it resolves on any platform.

**Plate imagery and privacy.** Every plate in the evaluation set is generated programmatically; no photographed plates are included in this repository. Plate numbers are personal data under GDPR and several US state statutes.
