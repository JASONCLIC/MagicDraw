# MagicDraw - Real-Time Drawing Prediction

## Project Overview

**MagicDraw** is a real-time drawing prediction application powered by deep learning. Users can draw on a canvas and receive a real-time prediction of what their drawing represents. By leveraging Convolutional Neural Networks (CNN), MagicDraw efficiently identifies user-drawn images and provides relevant prediction labels. This project aims to offer an interactive user experience, combining a frontend UI with a powerful backend prediction engine.

## Technology Stack

- **Frontend**: Built with HTML5, CSS3, and JavaScript (Canvas API) to enable user drawing and UI interactions.
- **Backend**: Python Flask framework integrated with TensorFlow and other deep learning libraries for image processing and prediction.
- **Model**: Convolutional Neural Network (CNN) for image classification.
- **Database**: (Optional) Stores user drawings and prediction results.
- **Deployment**: Flask app deployed using Gunicorn for production.

## Project Picture

<img width="1829" height="893" alt="image" src="https://github.com/user-attachments/assets/30377f7c-cac7-4fcd-8569-9502d8e676c6" />


## Installation and Running

### 1. Clone the project

2. Set up a Python virtual environment

If you haven't created a virtual environment yet, you can create and activate one using the following commands:

python -m venv venv
source venv/bin/activate   # Linux / macOS
venv\Scripts\activate      # Windows

3. Install Python dependencies

Install all the necessary Python libraries using:

4. Start the backend server

Run the Flask backend application:

python app.py

5. Start the frontend application

You can open the frontend/index.html file directly in your browser to view the frontend page. If you need to deploy it, you can use a frontend server like Nginx or Apache.

Features

Drawing Functionality: Users can draw on the canvas using different colors and brushes.

Prediction Functionality: After completing a drawing, the system automatically predicts what the drawing represents and displays the result.

Real-time Feedback: A countdown timer ensures that each drawing session has a time limit.

Interactive UI: The frontend uses JavaScript and Canvas for an interactive drawing experience, communicating with the backend via API requests.

Contributing

If you wish to contribute to this project, please ensure that you address any existing issues before submitting code. You can contribute by opening an issue or submitting a pull request on GitHub.

License

This project is licensed under the MIT License - see the LICENSE

 file for details.
