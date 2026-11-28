Isi Media 🎬

A Python-based multimedia viewer and basic image editor.

Isi Media is a browser-based application developed using Python and Streamlit. It provides users with simple tools for viewing images and videos, performing basic image adjustments and extracting video frames.

Features

🖼️ Image Processing

- Upload and preview PNG, JPG/JPEG, BMP and WEBP images.
- View image dimensions and file size.
- Adjust brightness and contrast.
- Apply black-and-white conversion.
- Apply Gaussian blur.
- Download edited images in PNG format.

🎥 Video Processing

- Upload and preview MP4, MOV, AVI and MKV videos.
- View video resolution and frame rate.
- Calculate video duration.
- Extract and download the first video frame as a PNG image.

Technology Stack

Technology| Purpose
Python| Core programming language
Streamlit| User interface
Pillow| Image processing
OpenCV| Image and video processing

Installation and Setup

1. Clone the repository

git clone https://github.com/Isi14/isi-media-demo.git

2. Enter the project directory

cd isi-media-demo

3. Create a virtual environment

python -m venv .venv

4. Activate the environment

For Windows:

.venv\Scripts\activate

5. Install dependencies

pip install -r requirements.txt

6. Run the application

streamlit run app.py

The application will open in your browser.

Project Objectives

- Explore practical applications of Python programming.
- Understand basic image and video processing.
- Develop an interactive multimedia application.
- Gain practical experience building applications with Streamlit.

Limitations

- Large video files may take longer to process.
- Available hosting resources may affect performance.
- The application is designed for basic multimedia operations, not professional video editing.

Future Improvements

- Introduce additional image editing features.
- Expand video processing capabilities.
- Improve interface design and user experience.
- Optimise multimedia processing performance.

Deployment

The application can be deployed using Streamlit Community Cloud.

"Streamlit Community Cloud" (https://share.streamlit.io/)

Refer to the deployment checklist included in this repository for deployment guidance.

---

Developer: Isidahome Osagie

GitHub: https://github.com/Isi14

Project: Isi Media
