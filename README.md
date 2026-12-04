# 🚦 Traffic Volume Prediction

### Machine Learning • Flask • Data Science • Web Deployment

![Traffic Volume Prediction](https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=200&section=header&text=Traffic%20Volume%20Prediction&fontSize=38&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Turning%20Data%20Into%20Smarter%20Traffic%20Insights&descAlignY=60&descSize=16)

[![Live Demo](https://img.shields.io/badge/LIVE_DEMO-Visit_Web_App-00C853?style=for-the-badge)](https://traffic-volume-prediction-f0qz.onrender.com/)

[![GitHub](https://img.shields.io/badge/GitHub-Repository-181717?style=for-the-badge&logo=github)](https://github.com/kushagrawho/traffic-volume-prediction)

![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=flat-square&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-Web%20Framework-000000?style=flat-square&logo=flask)
![Scikit Learn](https://img.shields.io/badge/Scikit--Learn-Machine%20Learning-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-Model%20Exploration-EC6B23?style=flat-square)
![Render](https://img.shields.io/badge/Deployment-Render-46E3B7?style=flat-square&logo=render&logoColor=black)
![Status](https://img.shields.io/badge/Status-Live-brightgreen?style=flat-square)

---


## 🌐 Live Application

**Try the application here:**

### 👉 [Traffic Volume Prediction — Open Live Website](https://traffic-volume-prediction-f0qz.onrender.com/)

An interactive machine learning web application that estimates traffic volume using weather conditions and time-based information.

---

## 📌 Project Overview

Traffic congestion is a major challenge in modern transportation systems. Understanding how weather conditions and time-related patterns influence traffic can help make better transportation decisions.

**Traffic Volume Prediction** is a machine learning project designed to estimate traffic volume using relevant environmental and temporal features.

The project brings together data preprocessing, feature engineering, machine learning, and web development to turn a trained prediction model into an accessible web application.

Users can enter relevant information through a simple interface and receive a traffic volume prediction.

---

## ✨ Key Features

| Feature | Description |
|---|---|
| 🤖 Machine Learning | Predicts traffic volume using a trained ML model |
| 🌦️ Weather Analysis | Uses weather-related information as prediction input |
| 🕒 Time-Based Features | Extracts hour, day, month, and weekday |
| ⚙️ Data Preprocessing | Applies encoding and feature scaling |
| 🌐 Web Application | Interactive interface built using Flask |
| 📊 Prediction Pipeline | Processes user inputs and generates predictions |
| ☁️ Cloud Deployment | Hosted online using Render |

---

## 🖥️ Application Preview

### 🏠 Homepage

![Traffic Prediction Homepage](screenshots/homepage.png)

*Homepage of the Traffic Volume Prediction application.*

### 📊 Prediction Result

![Traffic Prediction Result](screenshots/prediction.png)

*Example prediction output.*

> 📸 **Note:** Create a folder named `screenshots` in your repository and upload your application screenshots with these exact filenames:
> - `homepage.png`
> - `prediction.png`

---

## 🧠 Machine Learning Workflow

The project follows an end-to-end machine learning workflow:

```mermaid
flowchart TD
    A["📂 Data Collection"] --> B["🧹 Data Cleaning"]
    B --> C["⚙️ Data Preprocessing"]
    C --> D["🔍 Exploratory Data Analysis"]
    D --> E["🛠️ Feature Engineering"]
    E --> F["🤖 Model Training"]
    F --> G["📊 Model Evaluation"]
    G --> H["💾 Save Best Model"]
    H --> I["🌐 Flask Web Application"]
    I --> J["🚀 Deployment on Render"]
    J --> K["📈 Traffic Volume Prediction"]
```

### Workflow Steps

1. **Data Collection** — Work with traffic and weather-related data.
2. **Data Cleaning** — Prepare data for machine learning.
3. **Exploratory Data Analysis** — Understand patterns and relationships.
4. **Feature Engineering** — Extract useful time-based features.
5. **Encoding** — Convert categorical weather and weekday information into numerical representations.
6. **Feature Scaling** — Transform numerical features using a fitted scaler.
7. **Model Development** — Explore and compare regression approaches.
8. **Prediction** — Generate estimates from user-provided input.
9. **Deployment** — Serve the model through a Flask application on Render.

---

## 📊 Features Used for Prediction

The application prepares the following features for the prediction pipeline:

| Feature | Description |
|---|---|
| `temp` | Temperature |
| `rain` | Rainfall |
| `weather` | Encoded weather condition |
| `hour` | Hour of the day |
| `month` | Month of the year |
| `day` | Day of the month |
| `weekday` | Encoded day of the week |

These features are transformed using the project's preprocessing components before being passed to the trained model.

---

## 🧪 Machine Learning Models

The project explores multiple regression techniques for traffic volume prediction.

- Random Forest Regression
- Support Vector Regression (SVR)
- Polynomial Regression
- XGBoost Regression

The comparative analysis explores how different algorithms perform on the traffic prediction task.

**Evaluation metrics to showcase:**

- R² Score
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)

> Add your final measured metrics and model-specific results here after verifying them against your evaluation notebook. Avoid reporting unverified performance numbers.

---

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Programming | Python |
| Backend | Flask |
| Data Processing | Pandas, NumPy |
| Machine Learning | Scikit-learn, XGBoost |
| Model Persistence | Joblib |
| Frontend | HTML, CSS |
| Deployment | Render |
| Production Server | Gunicorn |
| Version Control | Git, GitHub |

---

## 📂 Project Structure

```text
traffic-volume-prediction/
│
├── app.py
├── requirements.txt
├── .python-version
│
├── Final_model/
│   └── Trained model files
│
├── scaler.pkl
├── label_encoder.pkl
│
├── templates/
│   └── HTML templates
│
├── static/
│   └── CSS, images and frontend assets
│
└── README.md
```

*Note: Update this tree if your actual repository contains additional files or different folder names.*

---

## ⚙️ Run Locally

Want to run the application on your own machine?

### 1. Clone the repository

```bash
git clone https://github.com/kushagrawho/traffic-volume-prediction.git
```

### 2. Navigate to the project folder

```bash
cd traffic-volume-prediction
```

### 3. Create a virtual environment (recommended)

```bash
python -m venv venv
```

Activate it:

**Windows:**

```bash
venv\Scripts\activate
```

**macOS / Linux:**

```bash
source venv/bin/activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Start the Flask application

```bash
python app.py
```

### 6. Open in your browser

```text
http://127.0.0.1:5000/
```

---

## ☁️ Deployment

The application is deployed using **Render**.

Deployment setup:

- GitHub repository connected to Render.
- Python 3.11 environment.
- Dependencies installed through `requirements.txt`.
- Gunicorn used as the production WSGI server.
- Flask application served through the live Render URL.

### 🚀 Live Deployment

[![Open Live Application](https://img.shields.io/badge/OPEN_LIVE_APPLICATION-00C853?style=for-the-badge&logo=render&logoColor=white)](https://traffic-volume-prediction-f0qz.onrender.com/)

---

## 📈 GitHub Repository Statistics

![GitHub Statistics](https://github-readme-stats.vercel.app/api?username=kushagrawho&show_icons=true&theme=tokyonight&hide_border=true&rank_icon=github)

![Most Used Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=kushagrawho&layout=compact&theme=tokyonight&hide_border=true)

![GitHub Contribution Streak](https://streak-stats.demolab.com?user=kushagrawho&theme=tokyonight&hide_border=true)

---

## 🐍 Contribution Graph

![GitHub Contribution Snake](https://raw.githubusercontent.com/kushagrawho/kushagrawho/output/github-contribution-grid-snake-dark.svg)

> To enable the contribution snake, configure the GitHub Actions workflow that generates the SVG and publishes it to an `output` branch. Instructions: https://github.com/Platane/snk

---

## 🚀 Future Improvements

Some exciting possibilities for future versions:

- [ ] Add interactive traffic prediction visualizations.
- [ ] Improve model performance through hyperparameter tuning.
- [ ] Add feature importance and explainable AI.
- [ ] Build a historical traffic trend dashboard.
- [ ] Integrate live weather information through an API.
- [ ] Add traffic congestion classification.
- [ ] Improve mobile responsiveness.
- [ ] Add automated model evaluation and testing.

---

## 🎯 What I Learned

Through this project, I gained practical experience in:

- Building machine learning prediction pipelines.
- Cleaning and preprocessing real-world data.
- Performing feature engineering.
- Comparing regression algorithms.
- Integrating machine learning models with Flask.
- Managing trained model artifacts.
- Deploying Python applications to cloud platforms.
- Debugging deployment and runtime errors.

---

## 🤝 Contributions

Contributions, suggestions, and improvements are welcome!

1. Fork this repository.
2. Create a feature branch.
3. Make your changes.
4. Submit a pull request.

If you find this project useful, consider giving it a ⭐!

---

## 👨‍💻 Author

**Kush Agrawal**

Machine Learning | Python | Data Science | Web Development

[![GitHub Profile](https://img.shields.io/badge/GitHub-kushagrawho-181717?style=for-the-badge&logo=github)](https://github.com/kushagrawho)

---

## 📜 License

Add a license file to this repository if you intend to distribute the project under an open-source license.

---

<p align="center">
  <b>🚦 Turning Traffic Data Into Meaningful Predictions.</b>
  <br/>
  <i>Built with Python, Machine Learning and Flask.</i>
  <br/><br/>
  ⭐ If you like this project, don't forget to star the repository!
</p>

![Footer](https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=100&section=footer)
