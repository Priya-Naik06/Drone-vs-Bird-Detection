# Bird VS Drone Detection System 🦅🛸

This is a deep learning-based web application developed using **Flask** and **Keras** that can distinguish between birds and drones in uploaded images. The project aims to enhance security and monitoring systems by accurately identifying aerial objects.

## 🚀 Features
* **Multi-Model Support:** Uses CNN, DenseNet, and EfficientNet architectures for high accuracy.
* **Web Interface:** Easy-to-use Flask dashboard for image uploads and real-time results.
* **User Management:** Secure login system using Flask-SQLAlchemy and Bcrypt.
* **Confidence Scoring:** Displays the probability of the detection (e.g., "Drone with 85.56% Confidence").

## 🛠️ Tech Stack
* **Language:** Python 3.12
* **Backend:** Flask, Flask-SQLAlchemy, Flask-Bcrypt
* **Deep Learning:** TensorFlow, Keras, NumPy
* **Frontend:** HTML5, CSS3 (Custom styles)
* **Database:** SQLite

## 📁 Project Structure
```text
├── app.py              # Main Flask application
├── classify.py         # Logic for model prediction
├── Models/             # Trained .keras model files
├── static/             # CSS and result images
├── templates/          # HTML pages (index, login, results)
└── requirements.txt    # List of dependencies
