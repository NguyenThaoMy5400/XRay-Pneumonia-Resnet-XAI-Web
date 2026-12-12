# 🫁 Chest X-Ray Pneumonia Screening Web App

A web application that supports screening and detection of **Pneumonia** signs from chest X-ray images, with visualizations of suspected lesion areas for faster visual assessment.

🔗 **Live Demo:**  [![Streamlit App](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://rsna-pneumonia-xai.streamlit.app/)

---

## ✨ Main Web Interface Features
- **Multiple image formats:** Upload chest X-ray images directly in `PNG`, `JPG/JPEG`, or DICOM medical image format (`.dcm`).
- **Built-in sample images:** Use included Normal and Pneumonia samples to try the application without preparing images.
- **Adjustable screening threshold:** Use a slider to adjust the decision threshold according to sensitivity or accuracy requirements.
- **Visual results:**
  - Display the predicted class (**Normal** / **Pneumonia**) with its probability.
  - Display a heatmap highlighting lung regions that may contain abnormalities.

---

## 🛠️ Technologies Used
- **Programming language:** Python
- **Web interface and deployment:** Streamlit, Streamlit Community Cloud
- **Deep learning platform:** PyTorch, TorchVision
- **Image and medical data processing:** Pillow (PIL), NumPy, pydicom (reading and processing standard DICOM images)
- **Software testing:** pytest

---

## 🚀 Quick Start
1. Open the Live Demo link above.
2. Upload your chest X-ray image or select an available sample image in the interface.
3. Adjust the threshold slider in the sidebar if needed.
4. View the prediction result and suspected region map displayed on the screen.

---

> ⚠️ **Note:** This application is intended for research and reference purposes only. It **does not replace** professional medical diagnosis by a qualified physician.
