# Predictive Maintenance of Industrial Machinery using IBM AutoAI

## 📌 Project Overview
This project was developed as part of the **AICTE IBM Internship** using **IBM watsonx.ai AutoAI**.  
The goal is to predict the type of failure in industrial machinery based on sensor data, enabling proactive maintenance and reducing downtime.

**Problem Statement:**  
In industries, unexpected equipment failures cause costly downtime and safety hazards. Predictive maintenance forecasts failures before they occur, allowing timely repairs.  

## 📂 Repository Contents
- **`IBM intership ppt.pptx`** → Final project presentation
- **`predictive_maintenance.csv`** → Dataset used for model training and evaluation
- **`README.md`** → Project documentation

## 📊 Dataset Information
Source: [Kaggle – Predictive Maintenance Dataset](https://www.kaggle.com/datasets/shivamb/machine-predictive-maintenance-classification)

**Columns:**
| Column Name             | Description |
|-------------------------|-------------|
| UDI                     | Unique identifier for record |
| Product ID              | Machine product code |
| Type                    | Machine type (H, M, L) |
| Air temperature [K]     | Air temp around machine |
| Process temperature [K] | Internal process temp |
| Rotational speed [rpm]  | Rotational speed of tool |
| Torque [Nm]             | Torque applied |
| Tool wear [min]         | Minutes of tool wear |
| Failure Type            | Target variable – type of failure |

---

## ⚙️ Methodology
1. **Dataset Upload:** Imported the dataset into IBM watsonx.ai Studio.
2. **AutoAI Experiment:** Selected *Failure Type* as the target column and enabled classification.
3. **Pipeline Generation:** AutoAI generated and tested multiple models.
4. **Best Model Selection:**  
   - Algorithm: **Batched Tree Ensemble Classifier (Snap Random Forest Classifier)**
   - Accuracy: **92.4% (Holdout)**
5. **Deployment:** Model deployed as a REST API on IBM Cloud.

---

**Solution:**  
We used IBM AutoAI to:
- Automate data preprocessing, feature engineering, and model selection
- Train a **multi-class classification model**
- Deploy the best-performing model as a REST API on IBM Cloud

## 📈 Results
**Best Model:** Batched Tree Ensemble Classifier  
**Accuracy (Holdout):** 92.4%  

---

## 🚀 Future Scope
- Collect more data for rare failure types
- Collaborate with smart city platforms for real-time traffic-aware servicing schedules and energy-efficient operations.
- Explore self-learning models that adjust to wear patterns without retraining.

---

## 📜 References
- Dataset: [Kaggle – Predictive Maintenance Classification](https://www.kaggle.com/datasets/shivamb/machine-predictive-maintenance-classification)
- IBM watsonx.ai Documentation: [IBM Cloud AutoAI](https://cloud.ibm.com/catalog/services/watsonx-ai)
- Industry research on predictive maintenance

