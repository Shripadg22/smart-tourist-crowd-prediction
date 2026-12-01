# 🌍 Smart Tourist Crowd Prediction

A web-based tourism platform that helps users explore tourist destinations, estimate crowd levels, and identify suitable visiting times.

## 📌 Project Overview

Smart Tourist Crowd Prediction is a Flask-based web application designed to help tourists make better travel decisions by providing estimated crowd levels for popular destinations.

Users can select a destination, date, and time slot to view estimated crowd levels and find recommended visiting times.

## ✨ Key Features

- 📍 Five popular tourist destinations.
- 📅 Date and time-slot selection.
- 📊 Interactive tourism dashboard.
- 📈 Crowd comparison using Chart.js.
- 🎯 Recommended lowest-crowd time slot.
- 🗄️ SQLite database for prediction history.
- 📱 Responsive user interface.
- ℹ️ Dedicated About page.
- ✅ Input validation.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| Flask | Web framework |
| HTML5 | Webpage structure |
| CSS3 | Styling and responsive design |
| JavaScript | Frontend functionality |
| Chart.js | Data visualization |
| SQLite | Database management |
| Git & GitHub | Version control |

## 📂 Project Structure

```text
Smart-Tourist-Crowd-Prediction/
│
├── app.py
├── requirements.txt
├── README.md
│
├── static/
│   ├── css/
│   │   └── style.css
│   ├── js/
│   │   └── script.js
│   └── images/
│       ├── goa.jpg
│       ├── tajmahal.jpg
│       ├── gateway.jpg
│       ├── lonavala.jpg
│       └── shaniwarwada.jpg
│
└── templates/
    ├── about.html
    ├── base.html
    ├── dashboard.html
    ├── index.html
    └── result.html
```

## 🚀 Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/Shripadg22/smart-tourist-crowd-prediction.git
```

### 2. Open the project folder

```bash
cd smart-tourist-crowd-prediction
```

### 3. Create a virtual environment

```bash
python -m venv .venv
```

### 4. Activate the virtual environment

Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

### 5. Install dependencies

```bash
pip install -r requirements.txt
```

### 6. Run the application

```bash
python app.py
```

### 7. Open in your browser

```text
http://127.0.0.1:5000
```

The SQLite database (`tourism.db`) is created automatically by the application.

## 📊 How It Works

1. Select a tourist destination.
2. Choose your preferred visiting date.
3. Select a time slot.
4. View the estimated crowd percentage.
5. Compare different time slots.
6. Find the recommended visiting time.

## ⚠️ Prediction Disclaimer

The current application uses deterministic, rule-based estimates based on baseline values and date/time adjustments.

These estimates are illustrative and are not live crowd measurements, verified forecasts, or predictions from a trained machine-learning model.

## 🔮 Future Enhancements

- Integration of historical tourist visitor data.
- Machine learning-based crowd prediction.
- Real-time crowd information.
- Interactive destination maps.
- User authentication.
- Advanced analytics and reporting.

## 👨‍💻 Developer

**Shripad Ghayal**

BCA Student | Java Developer | Web Developer | Linux

GitHub: https://github.com/Shripadg22

LinkedIn: https://www.linkedin.com/in/shreepad-ghayal-a232a3368

---

⭐ If you find this project interesting, consider giving this repository a star!