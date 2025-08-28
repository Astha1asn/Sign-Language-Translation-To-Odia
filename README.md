Realtime Sign Language Detection and Translation into Odia

This project implements a real-time Sign Language Recognition system that detects hand gestures from a webcam feed using MediaPipe and deep learning models (2D-CNN and 3D-CNN). The recognized gestures are then translated into Odia text, making sign language more accessible for communication in native areas like Odisha.

✨ Features

🎥 Real-time webcam input using OpenCV + MediaPipe Holistic.

🧠 Deep Learning models:

2D-CNN for spatial feature extraction.

3D-CNN for spatio-temporal gesture recognition.

🌐 Gesture-to-text translation into Odia language.

📊 Performance benchmarking (processing time, FPS, inference latency).

🔤 Customizable action set (gestures/words can be added).



⚙️ Requirements

Python 3.8+

TensorFlow / Keras

OpenCV (cv2)

MediaPipe (mediapipe)

NumPy, Pandas, Matplotlib

Jupyter Notebook



🚀 Usage
1️⃣ Training Models

Open 2D-CNN.ipynb to train/evaluate a 2D CNN model on gesture keypoints.

Open 3D-CNN.ipynb to train/evaluate a 3D CNN model on spatio-temporal features.

2️⃣ Odia Translation

odiamodel.ipynb handles translation of recognized gestures into Odia script.

Uses a mapping dictionary between predicted class → Odia word/sentence.

3️⃣ Realtime Detection


Webcam feed opens.

Perform sign gestures.

Predictions appear at the bottom of the screen (Odia output) enclosed in an interface.

📊 Performance Metrics

2D-CNN → Lightweight, faster inference, works best for static signs.

3D-CNN → Captures motion better, higher accuracy for dynamic gestures.



📑 Dataset

Custom/preprocessed dataset of sign language gestures.

Stored as either keypoint arrays (MediaPipe) or video frame sequences.

Labelled classes mapped to Odia words.

🛠️ Future Work

Extend gesture vocabulary for full sign sentences.

Integrate Speech-to-Sign (bidirectional translation).

Deploy as a web app / mobile app.

Optimize 3D-CNN for realtime low-power devices.

### Realtime Odia Translation Output  
![Odia Translation](result.jpeg)

