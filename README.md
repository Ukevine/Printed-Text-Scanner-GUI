📄 Printed Text OCR GUI (PyQt5 + OpenCV + Tesseract)

This project is a simple but powerful OCR desktop application built with PyQt5, OpenCV, and Tesseract.
It allows you to:

✨ Key Features

🖼 Load images from disk

📷 Use your webcam for real-time input

🖱 Draw an ROI (Region of Interest) to scan specific areas

🔍 Run OCR with Tesseract (reads printed text)

📑 View extracted text inside the GUI

📦 Save images with text overlays

🎯 Smart preprocessing (denoise, thresholding, grayscale) for better accuracy

This application is ideal for demonstrations, school projects, prototypes, and lightweight text extraction tools.

📦 Dependencies

Requires Python 3.8+ and the following libraries:

pip install pyqt5 opencv-python pytesseract pillow numpy

🔡 Tesseract OCR Installation

You must install Tesseract manually (OCR engine used by pytesseract).

Windows

Download and install from:
https://github.com/tesseract-ocr/tesseract

Then set the path inside test.py:

pytesseract.pytesseract.tesseract_cmd = r"C:\Program Files\Tesseract-OCR\tesseract.exe"

macOS
brew install tesseract

Linux (Ubuntu/Debian)
sudo apt install tesseract-ocr

▶️ Running the Application

Once dependencies and Tesseract are installed:

python test.py


A GUI window will launch.

🧪 How to Use the App
1. Load an Image

Click "Load Image" → choose any PNG/JPG with printed text.

2. Draw an ROI (optional)

Click and drag on the image to select the region you want to scan.

3. Start Camera (optional)

Click "Start Camera" to read live video.

4. Capture Frame

Freeze a camera image by clicking "Capture Frame".

5. Run OCR

Click "Run OCR" to extract text.
Detected text + bounding boxes will appear on the image and in the text panel.

6. Save Overlay

Saves an annotated version (with boxes + text) as a PNG.

🎥 Demo Video Guidelines (20–40 seconds)

Your video should show:

Launching the app

Loading an image

Drawing an ROI

Clicking "Run OCR"

Showing extracted text

Starting the camera → capturing a frame → running OCR

Keep it simple and clear.