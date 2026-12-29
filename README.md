# Hi, I'm Kamal Al-Farra 👋

**Computer Engineer | Machine Learning | Computer Vision | Efficient AI**

I'm a computer engineering graduate from the Islamic University of Gaza, currently studying Artificial Intelligence and Human-Centered Computing at the University of Genoa.

I'm interested in how machine learning systems behave, how we evaluate them, and how we can make them more efficient. Building software in Gaza has shaped the questions I ask. Can a vision system keep up with a live camera feed on a laptop without a GPU? Can a medical centre keep working through weeks without internet access?

## 🔬 Research Interests

- Machine learning and deep learning
- Model behaviour, evaluation and interpretability
- Resource-efficient AI and edge computing
- Computer vision and visual recognition
- Large language models and AI safety
- Robotics and embedded intelligence

## 🎓 Education

**University of Genoa, Italy**  
Computer Engineering — AI and Human-Centered Computing  
2026 – Present

**Islamic University of Gaza, Palestine**  
B.Sc. in Computer Engineering  
2020 – 2025 | Final grade 90.03/100 (Excellent)

## 📌 Selected Projects

### 🏎️ [Formula 1 Podium Prediction](https://github.com/KamalALfarra/fastf1-podium-api)

Can historical race results, driver performance and constructor standings help predict who will finish on the podium?

- Built a data pipeline to collect race results and calculate features from information available before each race.
- Implemented logistic regression, random forest and XGBoost models. I used the first three drivers on the starting grid as a simple baseline.
- Split the data by season, training on races through 2021 and reserving 2024 for testing.
- Across 24 test races, the XGBoost model identified an average of **2.04 of the 3 podium finishers** per race ([68.06% Recall@3](https://github.com/KamalALfarra/fastf1-podium-api/blob/master/models/v1.2.0/meta.json)).

**Technologies** — Python, XGBoost, scikit-learn, pandas, FastAPI, Comet ML

### 👁️ [Facial Recognition Attendance System](https://github.com/KamalALfarra/Facial-Recognition-for-Attendance-Tracking)

For my graduation project, I led a three-person team building an attendance system that could use existing cameras and run on modest hardware.

- Explored the trade-off between processing speed and missed detections with HOG and CNN face detectors.
- Used [frame sampling](https://github.com/KamalALfarra/Facial-Recognition-for-Attendance-Tracking/blob/main/Recognition_model.py) to reduce the amount of video the CPU had to process.
- Built a dashboard for tracking attendance across multiple rooms and encrypted facial embeddings before storage.

**Technologies** — Python, OpenCV, dlib, Flask, NumPy, SQLite

### 🏥 Medical Center Management System

I led the development of a medical management platform used by three medical centres in Gaza to record more than **8,000 visits** for around **5,000 patients**.

- Designed the system so staff could continue registering patients and recording visits during prolonged internet outages.
- Developed the backend, database schema and synchronisation process for bringing records from each centre into a central database.
- Implemented encryption and access controls for sensitive patient information.

**Technologies** — Node.js, Express, PostgreSQL, Prisma

## 🛠️ Technical Skills

| Area | Technologies |
| --- | --- |
| Programming | Python, C++, JavaScript, Java |
| Machine learning | TensorFlow, scikit-learn, XGBoost |
| Computer vision | OpenCV, dlib |
| Data analysis | NumPy, pandas |
| Experiment tracking | Comet ML |
| Backend | FastAPI, Flask, Node.js, Express |
| Databases | PostgreSQL, SQLite, MySQL |
| Development | Git, GitHub, Docker (learning) |

## 🌱 Currently Exploring

- How reliably a language model's stated confidence predicts whether its answer is correct
- How a model's internal representations relate to its behaviour
- Model compression, quantisation and knowledge distillation
- Deploying AI systems on devices with limited memory and processing power

## 📫 Connect With Me

[LinkedIn](https://www.linkedin.com/in/kamal-farra-b8493a21a) · [Email](mailto:kamal153f@gmail.com)
