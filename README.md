# Helmet Detection Project

## Major Project

This repository is prepared as a **Major Project for SRIT, Jabalpur (SRIT JBP)**. The system uses YOLO-based object detection to identify whether workers are wearing helmets in workplace and construction-site images.

## Project Details

- **Student**: Manish Kumar
- **Institute**: SRIT JBP
- **Project Title**: Helmet Detection Using YOLO
- **Email**: maniskkumar827@gmail.com
- **GitHub**: [Manish628](https://github.com/Manish628)
- **LinkedIn**: [ManishKumar6287103216](https://www.linkedin.com/in/ManishKumar6287103216)
- **Instagram**: [manishkushwaha987](https://www.instagram.com/in/manishkushwaha987)

## Overview

The objective of this project is to detect helmets in images using a trained YOLO model. It helps improve safety monitoring by automatically identifying workers with and without helmets from uploaded images.

## Demo

- **Live Demo**: [Hugging Face Space](https://huggingface.co/spaces/manishkumar987/Helmet-License-Plate-Detection)

![Helmet Detection Preview](Hugging-Face.png)

## Tools and Technologies

1. Python
2. OpenCV
3. YOLOv8 / YOLOv11
4. Ultralytics
5. Gradio
6. Pillow

## Workflow

1. Load the trained helmet detection model.
2. Upload an image through the application.
3. Run inference on the image.
4. Detect helmet and non-helmet classes.
5. Display the annotated result with bounding boxes.

## Features

- Helmet and non-helmet detection
- Image-based prediction interface
- Example test images included in the project
- Simple Gradio web app for demonstration

## Project Structure

- `app.py` - Gradio application for running inference
- `images/` - Sample test images
- `yolov11nbest.pt` - Trained model weights
- `README.md` - Project documentation
- `*.ipynb` - Notebook files for training and experimentation

## How to Run

1. Install dependencies:

```bash
pip install -r requirements.txt
```

2. Start the application:

```bash
python app.py
```

3. Open the local Gradio link in your browser and upload an image.

## Future Scope

- Improve model accuracy with a larger dataset
- Add real-time webcam support
- Extend detection to other safety equipment such as gloves and jackets

## Contact

For project-related communication:

- Email: maniskkumar827@gmail.com
- LinkedIn: [https://www.linkedin.com/in/ManishKumar6287103216](https://www.linkedin.com/in/ManishKumar6287103216)
- Demo: [https://huggingface.co/spaces/manishkumar987/Helmet-License-Plate-Detection](https://huggingface.co/spaces/manishkumar987/Helmet-License-Plate-Detection)
