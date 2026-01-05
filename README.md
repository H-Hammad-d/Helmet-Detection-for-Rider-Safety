# 🛡️ Helmet Detection System

An AI-powered computer vision system that detects whether motorcycle riders are wearing helmets, promoting road safety and compliance monitoring.

## 🎯 Features

- **Real-time Detection**: Identifies "With Helmet" and "Without Helmet" riders in images
- **Interactive GUI**: Modern PyQt5 desktop application with analytics dashboard
- **Comprehensive Analytics**: Detailed safety reports and compliance statistics
- **Model Training**: Custom YOLOv8 model trained on helmet detection dataset
- **Export Results**: Save detection outputs with bounding boxes and confidence scores

## 🏗️ Tech Stack

- **Computer Vision**: YOLOv8 (Ultralytics), OpenCV
- **GUI Framework**: PyQt5
- **Data Processing**: XML to YOLO format conversion, data augmentation
- **Programming Language**: Python 3.8+
- **Model Format**: PyTorch (.pt)

## 🚀 Quick Start

### Prerequisites
- Python 3.8+
- Git

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/helmet-detection-system.git
   cd helmet-detection-system
   ```

2. **Create virtual environment (optional but recommended)**
   ```bash
   python -m venv venv
   # On Windows:
   venv\Scripts\activate
   # On Mac/Linux:
   source venv/bin/activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Run the application**
   ```bash
   python modern_app.py
   ```

## 📊 Model Performance

- **Classes**: 2 ("With Helmet", "Without Helmet")
- **Dataset**: 764 images with annotations
- **Split**: 70% train, 20% validation, 10% test
- **mAP@0.5**: [Your model's mAP score here]

## 🖥️ Usage

1. **Launch the application**
2. **Upload an image** using the "Upload Image" button
3. **Click "Analyze Image"** to run helmet detection
4. **View results** including:
   - Bounding boxes with confidence scores
   - Safety compliance statistics
   - Detailed analytics report
   - Export options

## 🔧 Development

### Dataset Preparation
The project uses a custom dataset converted from XML (PASCAL VOC) format to YOLO format:
```python
# Conversion process included:
# - XML parsing and coordinate normalization
# - Train/val/test split (70/20/10)
# - YAML configuration generation
```

### Model Training
```bash
# Training command used:
yolo task=detect mode=train model=yolov8n.pt data=dataset.yaml epochs=50 imgsz=640
```

### Adding New Features
- Extend to video processing
- Add batch processing functionality
- Integrate with surveillance systems
- Add export to PDF/Excel reports

## 📈 Results

Sample detection output showing:
- ✅ Green boxes: Riders with helmets
- ❌ Cyan boxes: Riders without helmets
- 📊 Compliance statistics and safety reports

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request


## 🙏 Acknowledgments

- [Ultralytics](https://ultralytics.com/) for YOLOv8
- [Roboflow](https://roboflow.com/) for dataset inspiration
- OpenCV community for computer vision tools
- PyQt5 developers for the GUI framework

⭐ **Star this repo if you found it helpful!**
