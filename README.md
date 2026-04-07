# 🥥 Coconut Detection Model

A computer vision project built with friends to detect and count coconuts in images using YOLOv8n — a lightweight and fast object detection model.

## Team
This was a collaborative personal project built together as a group learning experience.

##  About
The model is trained to identify and count the number of coconuts present in a given image. It uses a custom dataset hosted on Roboflow and is implemented as a Jupyter Notebook for ease of use and experimentation.

##  Dataset
The custom coconut detection dataset is available on Roboflow:
 [Coconut Detection Dataset](https://universe.roboflow.com/supreeth-dntwc/coco_detect-ofl88-kht2n)

##  How to Run

1. Clone this repository
2. Download the dataset from the Roboflow link above
3. Open `Coconut_Counter.ipynb` in Jupyter Notebook or Google Colab
4. Follow the steps in the notebook to train or run inference

##  Requirements

- Python 3.8+
- `ultralytics` (YOLOv8)
- Jupyter Notebook or Google Colab

Install dependencies:
```bash
pip install ultralytics
```

##  What We Learned
- Training a custom YOLOv8 model from scratch
- Creating and managing datasets on Roboflow
- Object detection and bounding box inference