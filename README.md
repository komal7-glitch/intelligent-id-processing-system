📄 Intelligent Document ID Processing System

An AI-powered system for automatic classification and information extraction from Indian government identity documents such as PAN Card and Aadhaar Card using Computer Vision, Deep Learning, and OCR.

🚀 Project Overview

This project builds an intelligent pipeline capable of:

✔ Document Detection
✔ Field Localization
✔ OCR Text Extraction
✔ Validation & Structured JSON Output
✔ REST API Deployment

The system is designed to handle real-world document challenges including:

Noise

Blur

Lighting variation

Minor skew

🧠 Supported Documents

✅ PAN Card

🔄 Aadhaar Card (Work in Progress)

⭐ Passport / Driving License (Future Scope)

🏗️ System Architecture
Document Image
      ↓
YOLO Object Detection
      ↓
Field Cropping
      ↓
PaddleOCR Text Extraction
      ↓
Regex + Validation
      ↓
Structured JSON Output
      ↓
FastAPI Deployment

📦 Tech Stack
🔍 Computer Vision

YOLOv8 (Ultralytics)

🔤 OCR

PaddleOCR

⚙ Backend

FastAPI

Uvicorn

🧪 Training

PyTorch

OpenCV

NumPy

📁 Project Structure
intelligent-id-processing
│
├── api.py
├── scripts
│   ├── extract_pan_fields.py
│   ├── generate_pan.py
│   ├── generate_aadhaar.py
│
├── data
│   └── synthetic
│       ├── pan
│       │   ├── images
│       │   └── labels
│       └── aadhaar
│
├── runs
│   └── detect
│
├── pan_data.yaml
├── aadhaar_data.yaml
└── requirements.txt

🧪 Model Training
Train PAN Detection Model
yolo task=detect mode=train model=yolov8n.pt data=pan_data.yaml epochs=30 imgsz=640

📊 Expected Output Format
{
  "document_type": "PAN",
  "fields": {
    "name": "VINEET KUMAR",
    "pan_number": "ABCDE1234F",
    "dob": "1994-08-21"
  },
  "confidence": {
    "name": 0.96,
    "pan_number": 0.99,
    "dob": 0.94
  }
}

⚙️ Installation Guide
Step 1 — Clone Repository
git clone <your_repo_link>
cd intelligent-id-processing

Step 2 — Create Virtual Environment
python -m venv venv


Activate environment:

venv\Scripts\activate

Step 3 — Install Dependencies
pip install -r requirements.txt

▶️ Running Extraction Script
python scripts/extract_pan_fields.py

🌐 Running API Server
uvicorn api:app --reload

📬 API Endpoint
Extract PAN Fields
POST /extract-pan

Swagger Documentation
http://127.0.0.1:8000/docs

🧪 Sample Testing

Upload PAN image via Swagger UI or API client.

📈 Model Performance
Component	Technique
Detection	YOLOv8
OCR	PaddleOCR
Validation	Regex + Date Normalization
🔐 Post Processing Features

PAN Format Validation

Date Standardization

Confidence Scoring

⚠ Limitations

Works best on PAN front side

Synthetic dataset used

Aadhaar extraction still under development

🔮 Future Enhancements

Multi-document classification

Real dataset training

UI dashboard

Cloud deployment

Fraud detection

Batch processing

👩‍💻 Author

Komal Yadav

AI / ML Engineer | Automation Engineer
Python • Computer Vision • Deep Learning • OCR Systems

⭐ How To Contribute

Pull requests are welcome.
For major changes, please open an issue first.

📜 License

This project is for educational and research purposes.

💡 Optional Add-Ons You Can Add Later

If you want resume-level polishing:

Docker Support

Streamlit UI

Multi-document API

CI/CD Pipeline

If you want, I can also create:

✅ requirements.txt
✅ Dockerfile
✅ Render deployment guide
✅ Streamlit UI
✅ Architecture Diagram
