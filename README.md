# Waste Classification Using Deep Learning

A deep learning project that classifies waste images into six categories using CNNs and MobileNetV2 transfer learning.

## Categories
- Cardboard
- Glass
- Metal
- Paper
- Plastic
- Trash

## Tech Stack
Python, TensorFlow/Keras, NumPy, Pandas, Matplotlib, Seaborn, Scikit-learn, Pillow, Google Colab.

## Dataset
- **Dataset:** [TrashNet](https://github.com/garythung/trashnet)
- **Images:** 2,527
- **Input size:** 224 × 224 RGB
- **Classes:** 6
- **Split:** 70% training, 15% validation, 15% testing (stratified)

## Model Experiments

| Model | Test Accuracy |
|---|---:|
| Baseline CNN | 62.11% |
| Class-weighted CNN | 48.00% |
| MobileNetV2 | **82.11%** |

MobileNetV2 was selected as the final model.

**Weighted F1-score:** 0.82

## Real-World Testing
Tested on 11 manually labelled images:
- Correct predictions: 10
- Observed accuracy: 90.91%

*This small sample is exploratory and does not represent reliable real-world accuracy.*

## Project Structure
```text
waste-classification/
├── notebook/
├── models/
│   └── waste_classifier_mobilenetv2.keras
├── class_names.json
├── requirements.txt
├── .gitignore
└── README.md
```

## Running the Project
1. Clone this repository.
2. Install dependencies using `pip install -r requirements.txt`.
3. Open the notebook in Google Colab or Jupyter.
4. Provide the TrashNet dataset and run the notebook.

## Limitations & Future Improvements
- Limited diversity in the TrashNet dataset.
- Low trash-class recall (0.35).
- Improve performance using diverse real-world images and fine-tuning pretrained layers.

## Author
Created as an independent deep learning project exploring image classification and transfer learning.
