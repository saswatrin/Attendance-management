
# Face based attendance system using python and openCV

[![forthebadge made-with-python](http://ForTheBadge.com/images/badges/made-with-python.svg)](https://www.python.org/)                 
[![Python 3.9](https://img.shields.io/badge/python-3.9-blue.svg)](https://www.python.org/downloads/release/python-390/) 

---

## Documentation

### Model and Approach Used

This project supports two face recognition pipelines:

**1. Desktop App (Tkinter / OpenCV)**
- **Face detector:** Haar Cascade (`haarcascade_frontalface_default.xml`) — classic Viola–Jones detector for frontal face detection
- **Recognizer:** LBPH (Local Binary Pattern Histograms) — OpenCV `cv2.face.LBPHFaceRecognizer_create()`
- **Input:** Grayscale face crops; LBPH learns texture patterns from local neighborhoods
- **Storage:** Trained model saved as `Trainner.yml`; images in `TrainingImage` folder

**2. Web App (Flask / Next.js)**
- **Face detector:** MTCNN (Multi-task Cascaded Convolutional Networks) — CNN-based detector with better robustness
- **Embedding model:** Facenet512 via DeepFace — pre-trained deep network that outputs 512‑dimensional face embeddings
- **Matching:** Cosine similarity between stored and live embeddings (threshold: 0.7)
- **Storage:** Face embeddings stored in MongoDB per student

---

### Training Process

**Desktop App**
1. Capture 50 face images per person via webcam (configurable in `takeImage.py`)
2. Images saved under `TrainingImage/{Enrollment}_{Name}/` as grayscale face crops
3. `trainImage.py` loads all crops, extracts IDs from filenames, and trains the LBPH recognizer
4. Trained model written to `TrainingImageLabel/Trainner.yml`
5. No explicit train/test split; model is updated when you re-run "Train Image"

**Web App**
1. Each student submits 5 face images during registration
2. MTCNN detects exactly one face per image (otherwise registration fails)
3. DeepFace extracts a 512‑dim embedding per face using Facenet512
4. All 5 embeddings stored in MongoDB with student metadata
5. No classical “training”; recognition is done by comparing live embeddings to stored ones

---

### Accuracy Expectations

| Pipeline | Expected Accuracy | Conditions |
|----------|-------------------|------------|
| **LBPH (Desktop)** | ~85–95% | Controlled lighting, frontal faces, enough training variety |
| **Facenet512 (Web)** | ~95–99% | Similar to LBPH; better under challenging conditions |

**Desktop LBPH:** Accuracy depends on lighting consistency, face angle, and diversity of training images. Confidence threshold used: `< 70` (lower confidence value = better match in LBPH).

**Web Facenet512:** Embedding-based comparison; generally more robust to pose and lighting. Cosine distance threshold `0.7` balances precision and recall.

---

### Known Failure Cases

- **Poor or uneven lighting** — face detection and recognition degrade with low light or strong shadows
- **Multiple faces in frame** — Desktop app can pick the wrong face; Web registration requires exactly one face per image
- **Profile or tilted faces** — Haar and LBPH are tuned for near-frontal faces; profile views often fail
- **Partial occlusion** — Masks, hands, or objects covering the face reduce accuracy
- **Glasses or accessories** — Can alter facial appearance; more training images help
- **Low-resolution or blurry input** — Webcam quality and motion blur affect both pipelines
- **Similar-looking people** — LBPH may confuse faces that look alike; Facenet512 is more robust
- **Single or very few training samples** — LBPH benefits from many images (e.g. 50); Web uses 5, so varied angles and lighting help

---

### What steps you have to follow??
- Download or clone my Repository to your device
- type `pip install -r requirements.txt` in command prompt(this will install required package for project)
- Create a `TrainingImage` folder in a project folder.
- open `attendance.py` and `automaticAttendance.py`, change all the path according to your system
- Run `attandance.py` file

### Project flow & explaination
- After you run the project you have to register your face so that system can identify you, so click on register new student
- After you click a small window will pop up in that you have to enter you ID and name and then click on `Take Image` button
- After clicking `Take Image` button A camera window will pop up and it will detect your Face and take upto 50 Images(you can change the number of Image it can take) and stored in the folder named `TrainingImage`. more you give the image to system, the better it will perform while recognising the face.
- Then you have to click on `Train Image` button, It will train the model and convert all the Image into numeric format so that computer can understand. we are training the image so that next time when we will show the same face to the computer it will easily identify the face.
- It will take some time(depends on you system).
- After training model click on `Automatic Attendance` ,you have to enter the subject name and then it can fill attendace by your face using our trained model.
- it will create `.csv` file for every subject you enter and seperate every `.csv` file according the subject
- You can view the attendance after clicking `View Attendance` button. It will show record in tabular format.

### Screenshots

#### Simple UI
![Simple UI](Project%20Snap/1.PNG)

#### Register & Take Image
![Register](Project%20Snap/2.PNG)

![Taking Image](Project%20Snap/3.PNG)

![Train Image](Project%20Snap/4.PNG)

#### Train Image
![Taking Attendance](Project%20Snap/5.PNG)

#### Take Attendance

![Attendance Session](Project%20Snap/Screenshot%20(91).png)

#### Attendance in Tabular Format
![Attendance Table](Project%20Snap/7.PNG)

#### Additional Screenshots
![Screenshot 6](Project%20Snap/6.PNG)

![Screenshot 8](Project%20Snap/8.PNG)

---

## Just follow me and Star⭐ my repository
