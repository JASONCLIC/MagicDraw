# MagicDraw - Real-Time Drawing Prediction

## Project Overview

**MagicDraw** is a real-time drawing prediction application powered by deep learning. Users can draw on a canvas and receive a real-time prediction of what their drawing represents. By leveraging Convolutional Neural Networks (CNN), MagicDraw efficiently identifies user-drawn images and provides relevant prediction labels. This project aims to offer an interactive user experience, combining a frontend UI with a powerful backend prediction engine.

## Technology Stack

- **Frontend**: Built with HTML5, CSS3, and JavaScript (Canvas API) to enable user drawing and UI interactions.
- **Backend**: Python Flask framework integrated with TensorFlow and other deep learning libraries for image processing and prediction.
- **Model**: Convolutional Neural Network (CNN) for image classification.
- **Database**: (Optional) Stores user drawings and prediction results.
- **Deployment**: Flask app deployed using Gunicorn for production.

## Project Structure

MagicDraw/
├── frontend/ # Frontend code (HTML, CSS, JS)
│ ├── index.html # Main page with Canvas and other elements
│ ├── style.css # Page styling
│ ├── script.js # Frontend logic (Canvas API, animations, etc.)
│ ├── assets/ # Static resource files
│ │ ├── logo.png # Project logo image
│ │ ├── background.jpg # Background image
│ │ └── icons/ # Page icons
│ └── components/ # Reusable frontend components
│ ├── Header.js # Header component
│ ├── Canvas.js # Drawing area component (handles Canvas drawing)
│ ├── PredictionResult.js # Prediction result component
│ ├── ColorPicker.js # Color picker component
│ ├── Button.js # Button components (Start, Clear, Submit)
│ └── StatusIndicator.js # Status indicator component
│
├── backend/ # Backend code (Python)
│ ├── app.py # Main application controller, handles requests and routes
│ ├── cnn_model.py # Model file for loading and defining the CNN model
│ ├── image_processor.py # Image processing module to convert user-drawn images
│ ├── prediction_handler.py # Handles predictions and returns the results
│ ├── routes.py # Routing file, defines API interaction with the frontend
│ ├── services/ # Backend service layer
│ │ ├── prediction_service.py # Prediction service, calls the model for inference
│ │ └── timer_service.py # Timer management service
│ ├── utils/ # Utility classes
│ │ ├── error_handler.py # Error handling class
│ │ ├── performance_monitor.py # Performance monitoring
│ │ └── utils.py # Common utility functions
│ └── config.py # Configuration file, stores API config, model paths, etc.
│
├── tests/ # Test code
│ ├── test_backend.py # Backend API and service tests
│ ├── test_model.py # Model prediction functionality tests
│ ├── test_frontend.js # Frontend interaction tests (using tools like Jest)
│ └── test_utils.py # Tests for utility classes (e.g., utils.py)
│
├── assets/ # Static resource files
│ ├── images/ # Image resources
│ └── styles/ # Styles files
│
├── README.md # Project documentation
├── requirements.txt # Python dependencies file
├── package.json # Frontend dependencies file (if using npm)
└── .gitignore # Git ignore file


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