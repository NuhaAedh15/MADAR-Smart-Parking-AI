
# MADAR | مدار
### AI-Powered Drone-Based Smart Parking & Mobility Management

MADAR is an AI-powered smart parking prototype combining drone technology, computer vision, automatic license plate recognition, and interactive monitoring interfaces to address large-scale parking challenges inspired by Expo 2030 Riyadh and Saudi Vision 2030.

---

## Live Interactive Demonstrations

Explore MADAR directly in your browser — no installation required.

| Interface | Description | Live Demo |
|---|---|---|
| 3D Interactive Website | Immersive visualization of the MADAR concept | [Launch Website](https://nuhaaedh15.github.io/MADAR-Smart-Parking-AI/) |
| Operator Dashboard | Parking monitoring, vehicle analytics, and alerts | [Launch Dashboard](https://nuhaaedh15.github.io/MADAR-Smart-Parking-AI/dashboard.html) |
| Visitor Application | Find My Car, navigation, and simulated visitor services | [Launch Mobile App](https://nuhaaedh15.github.io/MADAR-Smart-Parking-AI/mobile.html) |

> The web interfaces are interactive prototypes using simulated data and prerecorded visual material. They are not connected to live drone telemetry or real-time AI inference.

---

## Project Overview

Large-scale events introduce significant parking challenges, including difficulty locating vehicles, improper parking, congestion, and limited visibility across extensive parking areas.

MADAR explores an intelligent approach to these challenges through aerial monitoring, artificial intelligence, and centralized parking management.

The system combines vehicle detection, license plate detection, optical character recognition, and vehicle tracking with operator-facing and visitor-facing interfaces.

## Project Objectives

- Improve parking visibility across large event areas.
- Detect vehicles and license plates using computer vision.
- Recognize license plate characters through OCR.
- Explore vehicle tracking and location-based services.
- Help visitors locate their parked vehicles.
- Support parking compliance and congestion management.
- Demonstrate intelligent mobility solutions aligned with Saudi Vision 2030.

---

## Key Features

### Operator Command Center

- Interactive parking management dashboard.
- Aerial video demonstration.
- Parking zones and occupancy monitoring.
- Vehicle and license plate information.
- Improper parking and overstay alerts.
- Parking analytics and operational statistics.

### Visitor Application

- Find My Car functionality.
- License plate search.
- Vehicle location and navigation.
- Golf cart service prototype.
- Simulated payment interface.
- Arabic and English language support.

### Interactive 3D Website

- Animated drone and parking environment.
- Scroll-based interactive visualization.
- AI technology and performance showcase.
- Vehicle detection visualization.
- Project workflow and team introduction.

---

## System Architecture

```mermaid
flowchart TD
    A[Drone and Aerial Imagery] --> B[Vehicle Detection - YOLO26n]
    B --> C[License Plate Detection]
    C --> D[PP-OCRv5 Recognition]
    B --> E[ByteTrack Vehicle Tracking]
    D --> F[Vehicle Information]
    E --> F
    F --> G[Parking Management Layer]
    G --> H[Operator Dashboard]
    G --> I[Visitor Application]
    H --> J[Parking Analytics and Alerts]
    I --> K[Find My Car and Navigation]
```

The diagram represents the proposed system architecture. The publicly available interfaces demonstrate the intended user experience independently of live model execution.

---

## AI Technologies

| Technology | Purpose |
|---|---|
| YOLO26n | Vehicle and license plate detection |
| PaddleOCR / PP-OCRv5 | License plate character recognition |
| ByteTrack | Vehicle tracking approach |
| Computer Vision | Aerial image and video analysis |
| Python | AI model development and evaluation |
| Jupyter Notebook | Training, experimentation, and evaluation |
| HTML, CSS, JavaScript | Interactive dashboard and visitor interfaces |
| Three.js | Interactive 3D website visualization |
| GitHub Pages | Web prototype deployment |

---

## Model Evaluation Results

The following results were reported during prototype development (team presentation and development records). The vehicle notebook includes the training run and a chart of the reported values. The plate detection and OCR values are historical team-reported metrics, not independently reproduced by the notebooks currently published here.

| Model | Evaluation Metric | Reported Result |
|---|---|---:|
| Vehicle Detection | Precision | 97.6% |
| Vehicle Detection | Recall | 93.4% |
| Vehicle Detection | mAP@50 | 97.4% |
| Vehicle Detection | mAP@50–95 | 66.7% |
| License Plate Detection | mAP@50 | 98.5% |
| License Plate Recognition | Full-Plate Accuracy | 97.26% |

These metrics represent different evaluation tasks and should not be interpreted as interchangeable measurements.

The reported results do not establish performance under real-world Expo operating conditions.

---

## Repository Structure

```text
MADAR-Smart-Parking-AI/
├── Models/
│   ├── License_Plate_Detector/
│   │   └── License_Plate_Detector/
│   │       └── MADAR_license_plate_final.pt
│   ├── Vehicle_Detector/
│   │   └── MADAR_vehicle_final.pt
│   └── OCR/
│       └── license_plate_ocr_inference/
│           ├── inference.json
│           ├── inference.pdiparams
│           └── inference.yml
├── assets/
├── MADAR-license-plate-final.ipynb
├── MADAR_vehicle_final.ipynb
├── MADAR_All_Models_Evaluation.ipynb
├── index.html
├── dashboard.html
├── mobile.html
├── requirements.txt
├── README.md
└── .gitignore
```

---

## AI Development and Evaluation

The repository includes:

- Vehicle detection training notebook.
- License plate dataset exploration notebook (not a complete training pipeline).
- Model evaluation notebook.
- Trained vehicle detection weights.
- Trained license plate detection weights.
- OCR inference configuration and parameters.

### Notebooks

- [Vehicle Detection](MADAR_vehicle_final.ipynb)
- [License Plate Dataset Exploration](MADAR-license-plate-final.ipynb) (OpenALPR sample images; not detector training)
- [Model Evaluation](MADAR_All_Models_Evaluation.ipynb)

## Datasets

The vehicle training notebook uses the [CARPK YOLO dataset](https://www.kaggle.com/datasets/huynhphucthinh/carpk-yolo). The plate exploration notebook previews US plate images from the [OpenALPR benchmarks](https://github.com/openalpr/benchmarks). The evaluation notebook lists candidate Saudi plate datasets and an aerial vehicle dataset; these are suggested evaluation sources, not evidence of completed independent testing.

Raw datasets are not included in this repository due to their size and potential redistribution restrictions.

Reproducing the model evaluations requires obtaining the appropriate datasets and configuring the notebook paths and dependencies.

---

## Getting Started

### Explore the Web Prototypes

Use the live demonstration links above.

### Run Locally

Clone the repository:

```bash
git clone https://github.com/NuhaAedh15/MADAR-Smart-Parking-AI.git
cd MADAR-Smart-Parking-AI
python3 -m http.server 8000
```

Open the following URL in your browser:

```text
http://localhost:8000/
```

The 3D website requires an internet connection to load external libraries and fonts.

The web interfaces can be explored without running the AI models.

### Evaluate the AI models

Open [MADAR_All_Models_Evaluation.ipynb](MADAR_All_Models_Evaluation.ipynb) in Google Colab. Follow its setup instructions, upload the model files (or a ZIP of `Models/`), and supply independently labeled test datasets and class mappings. For OCR, provide ground-truth plate transcripts. The notebook exports evaluation metrics and dataset manifests; tracking performance is not evaluated.

`requirements.txt` documents the Python dependencies used for AI experimentation; the evaluation notebook manages its own Colab setup. The vehicle training notebook also requires its original starting checkpoint (`best.pt`) and GPU runtime. The complete original plate training workflow and original training datasets are not included, so exact retraining is not currently reproducible from this repository alone.

---

##  Project Team

MADAR was developed collaboratively during the Tuwaiq Academy Drone Bootcamp.

| Team Member | Contribution |
|---|---|
| **Nuha Alrubayyi** | Dashboard development, interface design, data collection, and report writing |
| Shahad Algadah | AI model development, training, testing, and documentation |
| Mariam Alessi | AI model development, training, testing, and data collection |
| Faisal Alkhater | Mobile application and demonstration video |
| Mariyah AlMoaili | Presentation development |

### My Contribution — Nuha Alrubayyi

My primary contribution focused on developing the operator-facing dashboard, designing the user interface, supporting data collection, and documenting the project.

I worked on presenting complex parking and vehicle information through an accessible interface that demonstrates the proposed operational workflow of MADAR.

---

## Project Status and Limitations

MADAR is a research and demonstration prototype, not a production-ready parking management system.

- Web interfaces use simulated information.
- Live drone integration is not enabled in the hosted demonstrations.
- Interactive detection overlays are illustrative.
- Payment and visitor services are simulated.
- Do not enter real payment or personal information.
- Further integration, validation, and field testing are required before operational deployment.

---

## Usage and Privacy

The browser demos are simulations, not payment or vehicle-location services. Use fictional plate information only. No production deployment or official Expo affiliation is claimed. Model files and datasets may be subject to their original upstream terms; obtain permission from the relevant rights holders before redistribution or commercial use.

## Future Development

- Live drone video and telemetry integration.
- Real-time AI inference and dashboard communication.
- Expanded Saudi license plate validation.
- GPS-based vehicle localization.
- Real-time parking occupancy updates.
- Intelligent congestion prediction.
- Secure backend and database integration.
- Large-scale operational testing.

---

## 🇸🇦 Saudi Vision 2030

MADAR explores how artificial intelligence, autonomous systems, and smart mobility technologies could contribute to efficient visitor experiences and intelligent infrastructure at future mega-events in Saudi Arabia.

---

**MADAR | مدار**

*From the sky to smarter mobility.*

Developed collaboratively by the MADAR Project Team, 2026.
