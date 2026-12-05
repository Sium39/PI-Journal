# YOLOv12n Container Defect Detection

A lightweight YOLOv12n detector for **dent**, **hole**, and **rust** defects on container surfaces, designed for reproducible evaluation and edge deployment (Raspberry Pi 5 with Coral TPU). It uses a public Roboflow container defect dataset and accompanies the paper *Disconnection-Tolerant Edge AI and Blockchain for Military Physical Internet IoT Containers*.

---

## Key Features

- YOLOv12n defect detection for dent, hole, and rust
- Test-set evaluation script and single-image inference script
- 640x640 preprocessing with fit resize and black padding
- Augmentation-aware dataset preparation pipeline
- Lightweight model with 2.6M parameters
- Export to ONNX and TensorFlow Lite (INT8)

---

## Reported Performance

### Detection metrics (final logged epoch in `results.csv`)

| Metric | Score |
|--------|-------|
| Precision (box, macro) | 90.19 % |
| Recall (box, macro) | 90.15 % |
| F1-score (from P and R) | 90.17 % |
| mAP@0.5 | 82.45 % |
| mAP@0.5:0.95 | 52.19 % |
| Inference latency | 3.5 ms (Raspberry Pi 5 + Coral TPU, INT8, model inference only) |
| Parameters | 2.6M |

F1 is computed as 2PR/(P+R). The training log contains 92 epochs (about 1.17 h on the training machine).

### Classification results (confusion matrix, 1,200 test samples)

Overall accuracy is **90.17 %** (1,082 of 1,200 correct; 95 % Wilson CI 88.35-91.73 %). Macro precision 90.19 %, macro recall 90.15 %, macro F1 90.17 %, Cohen's kappa 0.852.

| True \ Predicted | dent | hole | rust | Support |
|---|---|---|---|---|
| dent | 361 | 26 | 19 | 406 |
| hole | 20 | 378 | 14 | 412 |
| rust | 23 | 16 | 343 | 382 |

| Class | Accuracy (one-vs-rest) | Precision | Recall | F1-Score |
|-------|-----------|-----------|--------|----------|
| dent | 92.67 | 89.36 | 88.92 | 89.14 |
| hole | 93.67 | 90.00 | 91.75 | 90.87 |
| rust | 94.00 | 91.22 | 89.79 | 90.50 |
| Macro average | 93.44 | 90.19 | 90.15 | 90.17 |

Per-class precision = TP/(TP+FP), recall = TP/(TP+FN), F1 = 2TP/(2TP+FP+FN), accuracy = (TP+TN)/N.

---

## Dataset

Public container defect detection dataset from Roboflow (dent, hole, rust).

| Split | Samples |
|------|--------|
| Train | 10,867 |
| Validation | 1,358 |
| Test | 1,200 |

---

## Preprocessing and Augmentation

**Preprocessing:** Auto-Orient; resize with fit (black edges) to 640x640.

**Augmentation:** 3 outputs per training example; 90-degree rotation (clockwise and counter-clockwise); hue between -15 and +15 degrees; saturation between -25% and +25%; exposure between -15% and +15%; noise up to 6% of pixels.

---

## Project Structure

```text
YOLOv12n-Container-Defect-Detection/
├── README.md
├── requirements.txt
├── dataset.yaml
├── preprocess.py
├── testmodel.py
├── singletestsave.py
├── runs/detect/train/
│   ├── results.csv
│   └── weights/best.pt
├── testresults/
│   ├── yolov12n_test_metrics.csv
│   ├── yolov12n_test_predictions.png
│   └── *.json
└── sample_images/test.jpg
```

---

## Requirements

```bash
pip install ultralytics==8.4.21 opencv-python matplotlib pandas numpy albumentations scikit-learn seaborn
```

`requirements.txt`:

```text
ultralytics==8.4.21
opencv-python
matplotlib
pandas
numpy
albumentations
scikit-learn
seaborn
```

---

## Quick Start

```bash
git clone https://github.com/Sium39/PI-Journal.git
cd PI-Journal
pip install -r requirements.txt
```

Expected model path: `runs/detect/train/weights/best.pt`

Example `dataset.yaml`:

```yaml
path: ./ContainerDefectDetectionPreprocessed
train: train/images
val: val/images
test: test/images

nc: 3
names: ['dent', 'hole', 'rust']
```

### Full test

```bash
python testmodel.py --model runs/detect/train/weights/best.pt --data dataset.yaml
```

Saves a metrics CSV, prediction images, validation plots, confusion matrix, PR and F1 curves, and optional JSON predictions.

### Single image test

```bash
python singletestsave.py --image sample_images/test.jpg
```

Saves an annotated JPG and a JSON file (boxes, labels, confidences) under `testresults/`.

---

## Hardware

| Stage | Hardware |
|-------|----------|
| Training / validation | NVIDIA RTX 4060, AMD Ryzen 7 7800X3D |
| Edge deployment | Raspberry Pi 5 (+ Coral TPU for INT8) |
| Export targets | ONNX, TFLite |

---

## Export for Edge Deployment

```bash
yolo export model=runs/detect/train/weights/best.pt format=onnx simplify=True
yolo export model=runs/detect/train/weights/best.pt format=tflite int8=True
```

---

## How to Verify Results

1. Install the dependencies.
2. Confirm that `best.pt` exists and `dataset.yaml` points to the correct folders.
3. Run `testmodel.py` and compare its output with the tables above.
4. Run `singletestsave.py` on a sample image to inspect predictions visually.

## Troubleshooting

- Model file not found: check `runs/detect/train/weights/best.pt`.
- Dataset path error: check `train`, `val`, and `test` in `dataset.yaml`.
- No predictions saved: create the `testresults/` folder.
- Version mismatch: reinstall `ultralytics==8.4.21`.

---

## Author

Sium Bin Noor, Doctoral Researcher, Networked Systems Laboratory, Kumoh National Institute of Technology, South Korea

## Citation

```bibtex
@misc{noor_yolov12n_2026,
  author       = {Noor, Sium Bin},
  title        = {{YOLOv12n} Container Defect Detection},
  year         = {2026},
  howpublished = {\url{https://github.com/Sium39/PI-Journal}},
  note         = {GitHub repository}
}
```
