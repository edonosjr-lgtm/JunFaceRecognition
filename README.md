# Face Recognition Camera

A simple Python script to open your camera and detect faces in real time.

## Setup

1. Create and activate a virtual environment:

```bash
python -m venv venv
venv\\Scripts\\activate
```

2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Run the script:

```bash
python face_recognition_camera.py
```

## Usage

- The script opens the default camera.
- Detected faces are outlined with a green rectangle and labeled.
- Press `q` to quit.

## Notes

- If the camera does not open, make sure no other application is using it.
- The app uses OpenCV Haar cascades for face detection and does not require `dlib`.
