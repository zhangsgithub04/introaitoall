# Project 1: Image Classification with Machine Learning

**Project Duration**: 2-3 weeks  
**Difficulty Level**: Beginner to Intermediate  
**Points**: 200  
**Team Size**: Individual or pairs (optional)

## Project Overview

In this hands-on project, you'll build your first machine learning model to classify images. You'll work with a real dataset, implement a classification algorithm, and evaluate its performance. This project will give you practical experience with the entire machine learning pipeline.

## Learning Objectives

By completing this project, you will:
- Understand the machine learning workflow from data to deployment
- Gain hands-on experience with image classification
- Learn to preprocess and analyze image data
- Implement and evaluate machine learning models
- Practice using popular ML libraries and tools
- Document and present your work professionally

## Project Requirements

### Core Requirements (150 points)
1. **Data Collection and Exploration** (30 points)
2. **Data Preprocessing** (30 points)
3. **Model Implementation** (40 points)
4. **Model Evaluation** (30 points)
5. **Documentation and Presentation** (20 points)

### Advanced Options (50 additional points)
- Implement multiple algorithms and compare results
- Create a simple web interface for your model
- Deploy your model to a cloud platform
- Perform advanced data augmentation

## Phase 1: Setup and Data Collection (Week 1)

### 1.1 Environment Setup
Set up your development environment with the following tools:
- **Python 3.8+**
- **Jupyter Notebook** or **Google Colab**
- **Required Libraries**:
  ```python
  import numpy as np
  import pandas as pd
  import matplotlib.pyplot as plt
  import seaborn as sns
  from sklearn.model_selection import train_test_split
  from sklearn.metrics import accuracy_score, classification_report
  from sklearn.ensemble import RandomForestClassifier
  from sklearn.svm import SVC
  import cv2  # for image processing
  from PIL import Image
  ```

### 1.2 Dataset Selection
Choose ONE of the following datasets:

**Option A: CIFAR-10 (Recommended for beginners)**
- 60,000 32x32 color images in 10 classes
- Built into scikit-learn and TensorFlow
- Classes: airplane, automobile, bird, cat, deer, dog, frog, horse, ship, truck

**Option B: Flowers Dataset**
- Thousands of flower images in 5 categories
- Available through TensorFlow Datasets
- Classes: daisy, dandelion, roses, sunflowers, tulips

**Option C: Custom Dataset**
- Collect your own images (minimum 500 per class, 3+ classes)
- Examples: food items, animals, objects around campus
- Must be approved by instructor

### 1.3 Data Exploration Tasks
Complete the following analysis:
1. Load and examine the dataset structure
2. Display sample images from each class
3. Analyze class distribution
4. Calculate image statistics (size, color channels, etc.)
5. Create visualizations showing data characteristics

**Deliverable**: Jupyter notebook with data exploration results

## Phase 2: Data Preprocessing (Week 1-2)

### 2.1 Image Preprocessing Pipeline
Implement the following preprocessing steps:

```python
def preprocess_image(image_path, target_size=(64, 64)):
    """
    Preprocess a single image for classification
    """
    # 1. Load image
    image = cv2.imread(image_path)
    
    # 2. Resize to standard dimensions
    image = cv2.resize(image, target_size)
    
    # 3. Normalize pixel values (0-1 range)
    image = image.astype('float32') / 255.0
    
    # 4. Convert to RGB if needed
    image = cv2.cvtColor(image, cv2.COLOR_BGR2RGB)
    
    return image
```

### 2.2 Feature Extraction
Convert images to feature vectors using one of these approaches:

**Approach 1: Pixel Values (Simple)**
- Flatten images into 1D arrays
- Good for small images and simple datasets

**Approach 2: Histogram Features**
- Calculate color histograms
- Extract texture features
- More robust than raw pixels

**Approach 3: Pre-trained Features (Advanced)**
- Use pre-trained CNN features
- Extract features from models like ResNet or VGG

### 2.3 Data Split
Split your data into training, validation, and test sets:
- Training: 70%
- Validation: 15%
- Test: 15%

**Deliverable**: Preprocessing pipeline and cleaned dataset

## Phase 3: Model Implementation (Week 2)

### 3.1 Baseline Model
Start with a simple baseline:
```python
from sklearn.dummy import DummyClassifier

# Create baseline model
baseline = DummyClassifier(strategy='most_frequent')
baseline.fit(X_train, y_train)
baseline_accuracy = baseline.score(X_test, y_test)
print(f"Baseline Accuracy: {baseline_accuracy:.3f}")
```

### 3.2 Implement Classification Models
Try at least TWO of the following algorithms:

**Random Forest**
```python
from sklearn.ensemble import RandomForestClassifier

rf_model = RandomForestClassifier(
    n_estimators=100,
    random_state=42,
    max_depth=10
)
rf_model.fit(X_train, y_train)
```

**Support Vector Machine**
```python
from sklearn.svm import SVC

svm_model = SVC(
    kernel='rbf',
    random_state=42,
    probability=True
)
svm_model.fit(X_train, y_train)
```

**K-Nearest Neighbors**
```python
from sklearn.neighbors import KNeighborsClassifier

knn_model = KNeighborsClassifier(n_neighbors=5)
knn_model.fit(X_train, y_train)
```

### 3.3 Hyperparameter Tuning
Use GridSearchCV to optimize your models:
```python
from sklearn.model_selection import GridSearchCV

param_grid = {
    'n_estimators': [50, 100, 200],
    'max_depth': [5, 10, 15, None],
    'min_samples_split': [2, 5, 10]
}

grid_search = GridSearchCV(
    RandomForestClassifier(random_state=42),
    param_grid,
    cv=5,
    scoring='accuracy'
)
grid_search.fit(X_train, y_train)
```

**Deliverable**: Trained models with optimized hyperparameters

## Phase 4: Model Evaluation (Week 2-3)

### 4.1 Performance Metrics
Evaluate your models using:
- **Accuracy**: Overall correctness
- **Precision**: True positives / (True positives + False positives)
- **Recall**: True positives / (True positives + False negatives)
- **F1-Score**: Harmonic mean of precision and recall
- **Confusion Matrix**: Detailed breakdown of predictions

```python
from sklearn.metrics import classification_report, confusion_matrix
import seaborn as sns

# Generate predictions
y_pred = model.predict(X_test)

# Print classification report
print(classification_report(y_test, y_pred))

# Plot confusion matrix
cm = confusion_matrix(y_test, y_pred)
plt.figure(figsize=(8, 6))
sns.heatmap(cm, annot=True, fmt='d', cmap='Blues')
plt.title('Confusion Matrix')
plt.ylabel('Actual')
plt.xlabel('Predicted')
plt.show()
```

### 4.2 Error Analysis
Analyze misclassified examples:
- Identify common failure patterns
- Visualize incorrectly classified images
- Propose improvements

### 4.3 Model Comparison
Create a comparison table:
| Model | Accuracy | Precision | Recall | F1-Score | Training Time |
|-------|----------|-----------|--------|----------|---------------|
| Baseline | 0.XX | 0.XX | 0.XX | 0.XX | - |
| Random Forest | 0.XX | 0.XX | 0.XX | 0.XX | XX sec |
| SVM | 0.XX | 0.XX | 0.XX | 0.XX | XX sec |

**Deliverable**: Comprehensive evaluation report

## Phase 5: Documentation and Presentation (Week 3)

### 5.1 Final Report
Create a professional report (5-8 pages) including:
1. **Executive Summary** (1 page)
2. **Problem Definition** (1 page)
3. **Methodology** (2-3 pages)
4. **Results and Analysis** (2-3 pages)
5. **Conclusions and Future Work** (1 page)
6. **References**

### 5.2 Code Documentation
Ensure your code includes:
- Clear comments explaining each step
- Function docstrings
- Variable names that are descriptive
- Well-organized notebook structure

### 5.3 Presentation
Prepare a 8-10 minute presentation covering:
- Problem overview and motivation (2 minutes)
- Approach and methodology (3-4 minutes)
- Results and key findings (3-4 minutes)
- Lessons learned and next steps (1-2 minutes)

## Advanced Extensions (Optional - 50 bonus points)

### Extension 1: Deep Learning Approach
Implement a Convolutional Neural Network:
```python
import tensorflow as tf
from tensorflow.keras import layers, models

model = models.Sequential([
    layers.Conv2D(32, (3, 3), activation='relu', input_shape=(64, 64, 3)),
    layers.MaxPooling2D((2, 2)),
    layers.Conv2D(64, (3, 3), activation='relu'),
    layers.MaxPooling2D((2, 2)),
    layers.Conv2D(64, (3, 3), activation='relu'),
    layers.Flatten(),
    layers.Dense(64, activation='relu'),
    layers.Dense(num_classes, activation='softmax')
])
```

### Extension 2: Web Interface
Create a simple web app using Streamlit:
```python
import streamlit as st
from PIL import Image

st.title("Image Classifier")
uploaded_file = st.file_uploader("Choose an image...", type="jpg")

if uploaded_file is not None:
    image = Image.open(uploaded_file)
    st.image(image, caption='Uploaded Image', use_column_width=True)
    
    # Make prediction
    prediction = model.predict(preprocess_image(image))
    st.write(f"Prediction: {prediction}")
```

### Extension 3: Model Deployment
Deploy your model using:
- **Heroku** for web applications
- **GitHub Pages** for static demos
- **Google Colab** for interactive notebooks

## Submission Requirements

Submit the following files by the deadline:
1. **Jupyter Notebook** (.ipynb) with all code and analysis
2. **Final Report** (PDF format)
3. **Presentation Slides** (PDF or PowerPoint)
4. **Dataset** (if using custom data) or data loading instructions
5. **README.md** with project setup instructions

## Grading Rubric

| Component | Excellent (A) | Good (B) | Satisfactory (C) | Needs Improvement (D/F) |
|-----------|---------------|----------|------------------|-------------------------|
| **Data Exploration** (30 pts) | Thorough analysis with insights | Good exploration | Basic analysis | Incomplete or superficial |
| **Preprocessing** (30 pts) | Comprehensive pipeline | Good preprocessing | Basic steps | Poor or missing |
| **Model Implementation** (40 pts) | Multiple models, well-tuned | Good implementation | Basic model | Poorly implemented |
| **Evaluation** (30 pts) | Comprehensive metrics & analysis | Good evaluation | Basic metrics | Inadequate evaluation |
| **Documentation** (20 pts) | Professional, clear, complete | Well documented | Adequate | Poor documentation |
| **Code Quality** (20 pts) | Clean, commented, organized | Good structure | Functional | Messy or unclear |
| **Presentation** (30 pts) | Engaging, clear, professional | Good presentation | Adequate | Poor delivery |

## Tips for Success

1. **Start Early**: Don't underestimate preprocessing time
2. **Experiment**: Try different approaches and parameters
3. **Document Everything**: Keep detailed notes of what you try
4. **Ask for Help**: Use office hours and discussion forums
5. **Focus on Learning**: The process is more important than perfect results
6. **Test Incrementally**: Don't wait until the end to test your code

## Common Pitfalls to Avoid

- **Data Leakage**: Don't use test data for any decisions
- **Overfitting**: Watch for models that perform much better on training than validation data
- **Imbalanced Classes**: Address class imbalance if present
- **Poor Preprocessing**: Ensure consistent preprocessing for all data splits
- **Ignoring Baseline**: Always compare against a simple baseline

## Resources and Support

### Helpful Libraries and Tools:
- **scikit-learn**: Machine learning algorithms
- **OpenCV**: Image processing
- **matplotlib/seaborn**: Visualization
- **pandas**: Data manipulation
- **numpy**: Numerical computing

### Online Resources:
- scikit-learn documentation
- OpenCV tutorials
- Kaggle Learn courses
- Stack Overflow for troubleshooting

### Getting Help:
- Office hours: [Schedule]
- Discussion forum: [Link]
- Study groups: Encouraged!
- Email: [instructor.email@university.edu]

## Timeline Summary

| Week | Tasks | Deliverables |
|------|-------|--------------|
| 1 | Setup, data exploration, preprocessing | Data exploration notebook |
| 2 | Model implementation, training, evaluation | Trained models, evaluation results |
| 3 | Documentation, presentation preparation | Final report, presentation |

Good luck with your first machine learning project! Remember, the goal is to learn and gain hands-on experience with the ML workflow.
