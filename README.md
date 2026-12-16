# Sketch-to-Website

Draw a rough screen layout, and an AI model detects each UI element and turns it into HTML/CSS you can preview and download.

> **Status:** 🚧 In progress. The detection model baseline is trained. The layout-to-HTML engine and web app are next.

## The idea

1. Draw a layout on a canvas (or upload a photo of a paper sketch)
2. A YOLO object-detection model finds each element and its position
3. A layout engine groups the detected boxes into rows and columns
4. The app generates HTML/CSS and shows a live preview with a download button

The pipeline uses no LLM and no paid API, so it can be deployed for free.

## Baseline results

**Model:** YOLOv8n (pretrained), 50 epochs, image size 320, trained on a free Colab T4 GPU in about 90 seconds.
**Data:** Roboflow `FYP_Wireframes` (205 train / 26 validation images, 7 classes).

| Metric | Value |
|---|---|
| mAP50 | 0.798 |
| mAP50-95 | 0.591 |
| Precision | 0.844 |
| Recall | 0.747 |
| Inference speed | ~1.9 ms / image (GPU) |

**Per-class results**

| Class | mAP50 | mAP50-95 |
|---|---|---|
| Image | 0.994 | 0.913 |
| Text | 0.928 | 0.652 |
| TextButton | 0.919 | 0.818 |
| EditText | 0.903 | 0.633 |
| PageIndicator | 0.836 | 0.479 |
| Icon | 0.572 | 0.341 |
| UpperTaskBar | 0.435 | 0.304 |

## What I found

- **Class imbalance:** Text has 1,526 training instances, while UpperTaskBar has only 52. The rarest classes are the weakest.
- **Icons are hard** even with 678 examples, because the images are only 128×256 pixels and icons end up a few pixels wide.
- **The dataset is clean, digital, mobile-style screens**, not hand-drawn sketches. Its classes (EditText, TextButton, UpperTaskBar) are Android-style UI elements.
- **First hand-drawn test:** handwritten text lines were detected well (confidence 0.81-0.90). However, handwritten navigation tabs were mistaken for icons, and a handwritten "button" was labeled as text.
- **Limitation:** the validation set has only 26 images (as few as 8 per class), so scores can swing a lot between runs.
- On photos of hand-drawn sketches, a larger inference size (640) detected more elements than 320, including the first TextButton predictions, but also more false positives. Buttons and icons are mostly misclassified, since the model was trained only on clean digital screens.

## Roadmap

- [x] Train a YOLOv8n baseline and record metrics
- [x] First test on a hand-drawn sketch
- [x] Build a small hand-drawn test set (5-10 sketches) and keep it untouched
- [ ] Define a drawing legend (how to draw each element)
- [ ] Label my own hand-drawn screens in Roboflow and retrain
- [ ] Add augmentation to make training data look more like sketches
- [ ] Compare models on the hand-drawn test set (baseline vs improved)
- [ ] Layout engine: detected boxes → rows/columns → HTML/CSS
- [ ] Gradio app with drawing canvas and image upload
- [ ] FastAPI backend and Docker
- [ ] Deploy free on Hugging Face Spaces
- [ ] Add demo GIF and architecture diagram

## Tech stack

Python, Ultralytics YOLOv8, PyTorch, Roboflow (data), Google Colab (training), Gradio (planned), FastAPI and Docker (planned), Hugging Face Spaces (planned)

## Repository structure

```
sketch-to-website/
├── README.md
├── notebooks/
│   └── wireframe_yolo_baseline.ipynb
└── models/
    └── best.pt
```

## Run the baseline yourself

1. Open `notebooks/wireframe_yolo_baseline.ipynb` in Google Colab and set the runtime to **T4 GPU**
2. Create a free Roboflow account and add your API key as a Colab Secret named `ROBOFLOW_API_KEY`
3. Run the cells in order

## Data and credits

Baseline training data: [FYP_Wireframes](https://universe.roboflow.com/vins/fyp_wireframes) on Roboflow Universe. Please check the dataset page for its license terms.

## Author

Reema Sherin
