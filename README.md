# License Plate Recognition Web App

This is a Flask-based web application that allows users to upload images of vehicles and automatically extracts license plate numbers using **OpenCV** and **Tesseract OCR**.

---

## **Features**

- User authentication: Signup and login system.
- Upload vehicle images for license plate recognition.
- Image preprocessing using OpenCV:
  - Grayscale conversion
  - Bilateral filtering
  - Adaptive thresholding
  - Canny edge detection
  - Contour detection for license plate extraction
- OCR using Tesseract to read license plate characters.
- Displays original image and processed (cropped) license plate image.

---

## **Technologies Used**

- **Backend:** Python, Flask
- **Computer Vision:** OpenCV, NumPy
- **OCR:** Tesseract (pytesseract)
- **Frontend:** HTML, CSS (via Flask templates)
- **Storage:** Local file uploads (static/uploads)

---

## **Installation**

1. Clone this repository:

```bash
git clone https://github.com/yourusername/license-plate-recognition.git
cd license-plate-recognition
