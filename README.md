# 💊 TV-Med: Medicine Identification from Pharmaceutical Packages

An ensemble deep learning framework for medicine identification using **multilingual text recognition** and **visual pattern analysis**.

<p align="center">
  <img src="docs/architecture.png" width="800">
</p>

## 📖 Overview

TV-Med is a multimodal medicine identification system that combines **computer vision**, **OCR**, and **deep learning** to accurately identify pharmaceutical products from medicine package images.

Unlike traditional image-only approaches, TV-Med utilizes two complementary information sources:

- 📦 Visual appearance of medicine packages
- 📝 Multilingual text printed on packages (English + Bangla)

The outputs from both streams are fused using an ensemble strategy, resulting in significantly higher accuracy than either method alone.

---

## ✨ Features

- ✅ Medicine package detection
- ✅ Multilingual OCR (Bangla & English)
- ✅ YOLOv8-based semantic text localization
- ✅ YOLOv8-based medicine recognition
- ✅ OCR verification using PaddleOCR
- ✅ Ensemble confidence fusion
- ✅ Works with bottles, strips, blister packs, and boxes
- ✅ Robust against lighting changes and partial occlusions

---

# 🏗 System Architecture

The proposed framework consists of two independent detection streams.

```
                    Input Image
                         │
        ┌────────────────┴────────────────┐
        │                                 │
        ▼                                 ▼
 Visual Product Detection         Semantic Text Detection
      (YOLOv8)                         (YOLOv8)
        │                                 │
        ▼                                 ▼
 Medicine Prediction             Crop Brand/Generic Text
                                          │
                                          ▼
                                     PaddleOCR
                                          │
                                          ▼
                                 Text Matching
                                          │
        └────────────────┬────────────────┘
                         ▼
                Ensemble Fusion Module
                         │
                         ▼
             Final Medicine Prediction
```

---

# 🧠 Technologies Used

| Category | Technology |
|----------|------------|
| Programming | Python |
| Deep Learning | PyTorch |
| Object Detection | YOLOv8 |
| OCR | PaddleOCR |
| Image Processing | OpenCV |
| Data Annotation | Roboflow |
| Model Training | Ultralytics |
| Matching | Levenshtein Distance |
| Operating System | Ubuntu / Windows |
| GPU | NVIDIA CUDA |

---

# 📂 Dataset

The project contains two datasets.

## Dataset A — Semantic Text Detection

Used to train YOLOv8 for locating text regions.

Classes:

- Brand Name
- Generic Name
- Company Name
- Description
- Date & Price
- Other Text

Total annotated instances:

**4,074**

---

## Dataset B — Medicine Classification

Contains images of pharmaceutical products.

- 36 medicine classes
- 663 images
- Various lighting conditions
- Multiple viewing angles
- Bottles
- Blister packs
- Boxes
- Medicine strips

---

# 📊 Data Augmentation

The following augmentations were applied during training:

- Random Rotation
- Horizontal Flip
- Brightness Adjustment
- Scale Variation
- Mosaic Augmentation (YOLO)

---

# 🚀 Methodology

## Stream A — Visual Detection

YOLOv8 detects the medicine package and predicts its class using global visual features such as:

- Color
- Package design
- Logo
- Shape

---

## Stream B — Semantic Detection

YOLOv8 detects important text regions:

- Brand Name
- Generic Name
- Dosage

The detected text is extracted using **PaddleOCR** and verified through fuzzy string matching.

---

## Ensemble Fusion

The final prediction is obtained using weighted confidence fusion:

```
Final Score = β × Visual Confidence + (1 − β) × Text Confidence
```

The system dynamically adjusts the contribution of each stream depending on confidence.

---

# 📈 Performance

## Visual Detection

| Metric | Score |
|---------|-------|
| Precision | 91.0% |
| Recall | 95.4% |
| mAP@50 | 98.6% |

---

## Semantic Detection

| Metric | Score |
|---------|-------|
| Precision | 73.5% |
| Recall | 72.6% |
| mAP@50 | 78.6% |

---

## Overall Performance

| Model | Accuracy |
|---------|-----------|
| Visual Only | 96.5% |
| Text Only | 76.2% |
| **TV-Med (Ensemble)** | **98.2%** |

---

# 📁 Project Structure

```
TV-Med/
│
├── datasets/
│   ├── semantic_dataset/
│   └── medicine_dataset/
│
├── models/
│   ├── yolo_product.pt
│   ├── yolo_text.pt
│   └── ensemble.py
│
├── ocr/
│   └── paddleocr_pipeline.py
│
├── utils/
│   ├── preprocessing.py
│   ├── matching.py
│   └── visualization.py
│
├── notebooks/
│
├── docs/
│   └── architecture.png
│
├── requirements.txt
│
├── train_product.py
├── train_text.py
├── inference.py
├── predict.py
│
└── README.md
```

---

# ⚙ Installation

Clone the repository.

```bash
git clone https://github.com/yourusername/TV-Med.git
```

Move into the project.

```bash
cd TV-Med
```

Install dependencies.

```bash
pip install -r requirements.txt
```

---

# ▶ Training

Train the visual detector.

```bash
python train_product.py
```

Train the semantic detector.

```bash
python train_text.py
```

---

# 🔍 Inference

Run prediction on an image.

```bash
python predict.py --image sample.jpg
```

---

# 📚 Research Paper

If you use this repository in your research, please cite:

```bibtex
@article{yousuf2026tvmed,
  title={TV-Med: An Ensemble Approach for Medicine Identification from Pharmaceutical Packages Using Multilingual Text and Visual Patterns},
  author={Yousuf, Rifat Ibne and Sonchay, Nahid Hasan and Fariba, Musnoon Yeamim and Omi, Md. Mushfiqul Haque},
  journal={IEEE Access},
  year={2026},
  doi={10.1109/ACCESS.2026.3119627}
}
```

---

# 👨‍💻 Authors

**Nahid Hasan Sonchay**  
United International University

**Rifat Ibne Yousuf**  
United International University


**Musnoon Yeamim Fariba**  
United International University

**Md. Mushfiqul Haque Omi**  
United International University

---

# 🙏 Acknowledgements

This work was supported by the **Department of Computer Science and Engineering, United International University (UIU), Dhaka, Bangladesh.**

---

# 📄 License

This project is released under the **MIT License**. Feel free to use and modify it for academic and research purposes.

---

## ⭐ Support

If you found this project useful:

- ⭐ Star this repository
- 🍴 Fork the repository
- 📢 Share it with the research community

Contributions, issues, and feature requests are welcome!
