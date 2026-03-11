# Document Boundary Detection

## Overview

This project implements an automated **Document Boundary Detection and Perspective Correction** system using computer vision techniques.

The goal of the system is to detect a document present in an image, draw a boundary around it, and generate a **perspective-corrected scanned version** of the document.

The implementation uses **OpenCV and classical computer vision techniques** such as edge detection, contour detection, and perspective transformation.

This project demonstrates how computer vision can automatically detect and extract documents from images.

---

## Features

- Detects document boundaries from an input image
- Draws a visible boundary around the detected document
- Extracts a perspective-corrected scanned document
- Saves output images automatically
- Displays results for 5 seconds
- Works with rotated or skewed documents
- Prevents overwriting previous outputs by generating unique output names

---

## Project Structure

```
document_boundary_detection
│
├── images/
│   ├── sample1.jpg
│   ├── sample2.jpg
│
├── outputs/
│   ├── sample1_boundary.jpg
│   ├── sample1_scanned.jpg
│
├── src/
│   ├── detect_document.py
│   ├── utils.py
│
├── run.py
├── requirements.txt
└── README.md
```

### Folder Description

**images/**  
Contains input images used for testing the system.

**outputs/**  
Stores generated output images including:
- Image with detected boundary
- Perspective corrected scanned document

**src/**  
Contains the main document detection logic and utility functions.

**run.py**  
Main script used to run the project.

**requirements.txt**  
Lists required Python libraries.

---

## Installation

### 1 Create and Activate Virtual Environment

Create a virtual environment:

```
python -m venv venv
```

Activate the virtual environment.

For Windows:

venv\Scripts\activate
```

For Mac/Linux:

source venv/bin/activate
```
```

---

### 2 Install Dependencies

Make sure Python **3.8 or later** is installed.

Install the required packages:

```
pip install -r requirements.txt
```

Required libraries:

```
opencv-python
numpy
imutils
```

---

## How to Run the Project

Run the program by providing the image path.

```
python run.py --image images/sample1.jpg
```

Replace `sample1.jpg` with the path to your input image.

---

## Program Workflow

The system processes the image using the following steps:

1. Load the input image  
2. Resize the image for faster processing  
3. Convert the image to grayscale  
4. Apply Gaussian blur to reduce noise  
5. Detect edges using Canny edge detection  
6. Apply morphological operations to strengthen edges  
7. Detect contours in the image  
8. Identify a four-point contour representing the document  
9. Apply perspective transformation  
10. Draw the detected boundary on the original image  
11. Save the output images  
12. Display results for 5 seconds  

---

## Algorithm Explanation

### Image Preprocessing

The image is first resized and converted to grayscale.

```
Resize → Grayscale → Gaussian Blur
```

This reduces noise and improves edge detection.

---

### Edge Detection

Edges are detected using **Canny Edge Detection**.

```
Canny Edge Detection
```

This helps identify strong boundaries in the image.

---

### Morphological Processing

Morphological closing is applied to connect broken edges.

```
Morphological Closing
```

This strengthens the document boundary.

---

### Contour Detection

Contours are detected and sorted based on area.

The algorithm searches for a **4-point polygon**, which usually represents the document boundary.

```
Find Contours → Sort by Area → Polygon Approximation
```

---

### Perspective Transformation

After detecting the document corners, a **four-point perspective transform** is applied to obtain a top-down view of the document.

This removes distortions caused by camera angles.

---

## Output

The program generates two output images.

### 1 Boundary Detection Image

The original image with the detected document boundary.

Example:

```
outputs/sample1_boundary.jpg
```

---

### 2 Scanned Document Image

A perspective corrected version of the detected document.

Example:

```
outputs/sample1_scanned.jpg
```

---

## Example Execution

Command:

```
python run.py --image images/sample1.jpg
```

Console Output:

```
Boundary image saved at: outputs/sample1_boundary.jpg
Scanned document saved at: outputs/sample1_scanned.jpg
```

Two windows will appear:

- Original Image with Boundary
- Scanned Document

Both windows automatically close after **5 seconds**.

---

## Dependencies

Required Python libraries:

```
opencv-python
numpy
imutils
```

Install them with:

```
pip install -r requirements.txt
```

---

## Limitations

The current implementation may face challenges in situations such as:

- Very cluttered backgrounds
- Low contrast between document and background
- Partially occluded documents
- Curved or folded documents

---

## Possible Improvements

Future enhancements may include:

- Deep learning based document detection
- Better preprocessing for low-light images
- Improved handling of complex backgrounds
- Batch processing for multiple images

---

## Author

This project was developed as part of an **AI Trainee Assignment** demonstrating document boundary detection using computer vision techniques.

---

## License

This project is intended for **educational and demonstration purposes**.