# **Lab 4: Autonomous Driving - Car Detection with YOLOv8**

![YOLO](https://img.shields.io/badge/YOLO-v8-00ff00?style=for-the-badge&logo=ultralytics)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.0+-FF6F00?style=for-the-badge&logo=tensorflow)
![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB?style=for-the-badge&logo=python)

This project implements a Convolutional Neural Network (CNN) based object detection system for autonomous driving scenarios. Utilizing the state-of-the-art **YOLOv8 (You Only Look Once)** model, it detects and classifies objects like cars, pedestrians, buses, and more in real-world driving images.

## **📁 Repository Structure**

```
SE4050-Lab-4/
│
├── autonomous_driving_application_car_detection.ipynb  # Main Jupyter Notebook
├── README.md                                          # This file
│
├── Lab 4/                                             # Original lab resources
│   ├── images/                                        # Dataset of road scenes
│   ├── model_data/
│   │   ├── coco_classes.txt                           # COCO dataset class names
│   │   └── yolo_anchors.txt                           # Predefined anchor boxes
│   ├── yolo_utils.py                                  # Provided helper functions
│   └── ... (other resources)
│
└── requirements.txt                                   # Project dependencies
```

## **✨ Features**

- **Object Detection:** Perform inference on images to detect 80 different COCO classes.
- **Class-Specific Filtering:** Isolate and analyze specific classes like 'car', 'person', etc.
- **Visualization:** Draw bounding boxes with confidence scores directly on images.
- **Threshold Analysis:** Experiment with confidence and IoU thresholds to understand the precision-recall trade-off.
- **Batch Processing:** Run detection on entire folders of images and generate summary reports.
- **Advanced Analysis:** Includes multi-class comparison charts and confidence threshold sweep plots.

## **🚀 Quick Start**

### **Prerequisites**

Ensure you have the following installed:
- **Python 3.8+**
- **Jupyter Notebook** or **JupyterLab**
- **pip** (Python package manager)

### **Installation & Setup**

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/<your-username>/<your-repo-name>.git
    cd <your-repo-name>
    ```

2.  **(Optional) Create a Virtual Environment:**
    ```bash
    python -m venv venv
    source venv/bin/activate  # On Windows: venv\Scripts\activate
    ```

3.  **Install Dependencies:**
    The notebook is designed to run in Google Colab and will install its own dependencies. For local execution, install the required packages from the provided `requirements.txt` file.
    ```bash
    pip install -r requirements.txt
    ```

### **Running the Project**

The main functionality is contained within the Jupyter Notebook.

1.  **Open the Notebook:**
    ```bash
    jupyter notebook autonomous_driving_application_car_detection.ipynb
    ```

2.  **Run All Cells:**
    - The notebook is designed to be executed sequentially from top to bottom.
    - In Jupyter, go to `Kernel > Restart & Run All` to ensure a clean run.
    - In Google Colab, click `Runtime > Run all`.

3.  **Follow the Instructions:**
    - The notebook is heavily commented and will guide you through each step, from environment setup to advanced tasks.

## **📊 Results & Output**

The notebook will generate:
- **Annotated Images:** Visualizations with bounding boxes saved in the `out/` directory.
- **Statistical Analysis:** Prints the count of detected objects for each image.
- **Advanced Plots:**
  - **Bar/Pie Charts:** Showing the distribution of detected object classes across the dataset.
  - **Line Chart:** Illustrating the relationship between confidence threshold and the number of cars detected.

## **🛠️ Technical Details**

- **Model:** YOLOv8n (nano) from Ultralytics, pre-trained on the MS COCO dataset.
- **Libraries:** `ultralytics`, `tensorflow`, `opencv-python`, `Pillow`, `matplotlib`, `numpy`.
- **Key Concepts:** Bounding Box Regression, Non-Maximum Suppression (NMS), Confidence Thresholding, Feature Visualization.

## **📝 Lab Report Insights**

Key findings from this implementation:
- The YOLOv8 model provides fast and accurate detections on road scene images.
- A clear **precision-recall trade-off** was observed: lowering the confidence threshold increases detection count (recall) but also introduces false positives, harming precision.
- The model detected the **'car'** class most frequently and reliably in the provided dataset, which is expected for autonomous driving contexts.
- The "sweet spot" for the confidence threshold on this dataset was found to be approximately **0.4-0.5**.

## **👨‍💻 Author**

**Your Name**  
- GitHub: [@Lahiru1Niroosh](https://github.com/Lahiru1Niroosh)
- Course: SE4050 - Deep Learning

## **©️ License**

This project is for academic purposes as part of the SE4050 Deep Learning course. The code is provided as-is. The YOLOv8 model is licensed under the AGPL-3.0 License. Please see the respective licenses for the Ultralytics and other libraries used.
