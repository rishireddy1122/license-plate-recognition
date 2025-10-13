# Vehicle License Plate Recognition Web App

This project is a web application built with Python, Flask, OpenCV, and Tesseract OCR to detect and extract text from vehicle license plates. Users can log in, upload images, and view recognition results in real-time.

## Features

* User login system
* Image upload functionality
* License plate detection using OpenCV
* Text extraction with Tesseract OCR
* Real-time results
* Cloud deployment support

## Tech Stack

* Python, Flask
* OpenCV
* Tesseract OCR
* HTML, CSS
* Deployment: Heroku, Render, or AWS

## Project Structure

* app.py – main Flask application
* static/ – CSS, JS, images
* templates/ – HTML templates
* uploads/ – uploaded images
* requirements.txt – dependencies

## Setup Instructions

1. Clone the repository

   ```bash
   git clone https://github.com/rishireddy1122/license-plate-recognition
   cd vehicle-plate-recognition
   ```

2. Create a virtual environment and activate it

   ```bash
   python -m venv .venv
   .venv\Scripts\activate  # Windows  
   source .venv/bin/activate  # Mac/Linux  
   ```

3. Install dependencies

   ```bash
   pip install -r requirements.txt
   ```

4. Install Tesseract OCR

   * Download from: [https://github.com/UB-Mannheim/tesseract/wiki](https://github.com/UB-Mannheim/tesseract/wiki)
   * Note the installation path (e.g., `C:\Program Files\Tesseract-OCR\tesseract.exe`)
   * Update the path in `app.py` if needed.

5. Run the application

   ```bash
   python app.py
   ```

   Open `http://127.0.0.1:5002` in your browser.

## Deployment

The app can be deployed on cloud platforms such as Heroku, Render, or AWS.

## Resume Highlights

* Built a Flask-based web app integrating computer vision and OCR.
* Implemented real-time license plate recognition from images.
* Deployed on the cloud with live demo access.

---

Do you want me to also **write a step-by-step guide for deploying this on Render (free & easy)** so you can actually generate the live demo link?
