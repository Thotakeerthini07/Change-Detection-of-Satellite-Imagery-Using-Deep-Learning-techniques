# 🌍 Change Detection of Satellite Imagery Using Deep Learning Techniques

This project automates the process of change detection in satellite images using deep learning. Traditional methods are labor-intensive and error-prone. This system enhances accuracy by applying:

- **Convolutional Neural Networks (CNNs)**
- **U-Net Architecture**
- **Siamese Networks**
- **Vision Transformers (ViTs)** *(planned for future work)*

The system processes satellite images taken at different times and generates **change masks** to highlight modified regions, such as urban expansion or deforestation.

---

## 🎯 Objectives

- Automate the process of change detection from satellite images  
- Improve accuracy and reduce human effort  
- Support urban planning, environmental monitoring, and disaster management  

---

## 🧠 Technologies Used

| Technology         | Purpose                          |
|-------------------|----------------------------------|
| Python            | Backend and ML programming       |
| Flask             | Web application framework        |
| TensorFlow / Keras| Deep learning model development  |
| HTML, CSS, JS     | Front-end                        |
| Bootstrap         | Responsive UI                    |
| Matplotlib, NumPy | Data handling and visualization  |

---

## 📂 Project Structure

```
change-detection/
│
├── app.py                  # Flask web server
├── server.py               # Model handling and inference
├── templates/              # HTML files
│   ├── index.html
│   └── results.html
├── static/                 # Uploaded files, model, and assets
│   └── model/
│       └── satellite_unet.hdf5
├── requirements.txt        # Python dependencies
├── README.md               # You are here
└── ...
```

---

## ⚙️ Setup Instructions

### Clone this repository

```bash
git clone https://github.com/yourusername/change-detection-dl.git
cd change-detection-dl
```

### Create a virtual environment (optional but recommended)

```bash
python -m venv venv
source venv/bin/activate  # Linux/macOS
venv\Scripts\activate   # Windows
```

### Install dependencies

```bash
pip install -r requirements.txt
```

### Run the Flask app

```bash
python app.py
```

### Access the UI

Navigate to [http://localhost:8080](http://localhost:8080) in your browser.

---

## 🖼️ How It Works

- **Input**: User uploads two satellite images.
- **Processing**:  
  - Images are resized and normalized.  
  - The model predicts a **change mask**.  
- **Output**:
  - Displays detected changes.
  - Calculates land and water percentage.
  - Shows binary mask image.
  - Results are displayed in both **image** and **JSON** formats.

---

## 📊 Experimental Results

- Urban and deforestation changes were correctly highlighted.
- Accuracy improved over traditional image differencing.
- Successfully handled various image resolutions and formats (`.jpg`, `.png`, `.tif`).

---
