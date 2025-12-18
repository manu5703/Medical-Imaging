# 🧠 Brain Tumor Segmentation using Deep Learning
### Comparative Study of U-Net, V-Net, and AutoML-based U-Net

This project implements and compares three deep learning–based semantic segmentation methods for **brain tumor segmentation** from medical images:

1. **U-Net**
2. **V-Net**
3. **AutoML-Optimized U-Net (Bayesian Optimization)**

The objective is to analyze how **manual architecture design** compares against **automated hyperparameter optimization** in medical image segmentation tasks.

---

## 📁 Project Structure


---

## 🔬 Methods Employed

### 1️⃣ U-Net (Baseline Segmentation Model)

**U-Net** is a convolutional encoder–decoder architecture with skip connections, widely used in biomedical image segmentation.

**Architecture Highlights**
- Encoder–decoder structure
- Skip connections for spatial feature recovery
- Binary segmentation using sigmoid activation
- Loss function: Binary Cross-Entropy + Dice Loss

**Purpose**
- Acts as the baseline model
- Evaluates standard segmentation performance

---

### 2️⃣ V-Net (Advanced Segmentation Model)

**V-Net** is a deeper architecture originally proposed for volumetric (3D) medical image segmentation and adapted here for 2D tumor segmentation.

**Architecture Highlights**
- Deeper convolutional layers
- Strong hierarchical feature extraction
- Dice-based optimization
- Better handling of class imbalance

**Purpose**
- Improves segmentation quality over baseline U-Net
- Captures complex tumor boundaries

---

### 3️⃣ AutoML-Based U-Net (Bayesian Optimization)

This method applies **Automated Machine Learning (AutoML)** using **Keras Tuner with Bayesian Optimization** to automatically search for the optimal U-Net architecture and training parameters.

**Hyperparameters Optimized**
- Number of base filters
- Network depth
- Dropout rate
- Learning rate
- Optimizer type

**Purpose**
- Eliminates manual tuning
- Automatically discovers optimal model configurations

---

## ⚙️ Training Configuration

| Parameter        | Value           |
|------------------|-----------------|
| Image Size       | 256 × 256       |
| Batch Size       | 8               |
| Optimizer        | Adam / RMSprop  |
| Loss Function    | BCE + Dice      |
| Metric           | Dice Coefficient, Accuracy |
| Framework        | TensorFlow / Keras |

---

## 📊 Experimental Results

### 🔹 U-Net Results


**Best Hyperparameters Identified**

| Hyperparameter | Best Value |
|----------------|-----------|
| base_filters   | 64        |
| depth          | 5         |
| dropout        | 0.1       |
| learning rate  | 0.00020514|
| optimizer      | Adam      |

**Observation**
- AutoML discovered a deeper and more expressive U-Net
- Achieved lower validation loss without manual tuning

---

## 📈 Comparative Summary

| Method     | Dice Coefficient | Validation Loss | Remarks |
|-----------|------------------|-----------------|---------|
| U-Net     | **0.8918**       | 0.3025          | High accuracy, mild overfitting |
| V-Net     | 0.8171           | 0.2075          | Stable, robust segmentation |
| AutoML U-Net | —             | **0.2256**      | Best validation performance |

---

## 🧠 Key Takeaways

- **U-Net** performs exceptionally well but requires careful tuning.
- **V-Net** provides robust segmentation with consistent performance.
- **AutoML U-Net** reduces human bias and automatically finds optimal architectures.
- AutoML is especially beneficial for **medical imaging tasks** where architecture sensitivity is high.



## 📌 Future Work

- Extend to 3D volumetric MRI segmentation
- Integrate nnU-Net
- Add explainability using Grad-CAM or LIME
- Perform cross-dataset validation

---

