# Grammar and Spell Checker App using Machine Learning & NLP

This is a web application that provides both grammar and spell checking functionalities. It leverages natural language processing (NLP) techniques and machine learning models to identify and suggest corrections for textual errors, enhancing the quality of written content.

## Table of Contents
- [Features](#features)
- [Technologies Used](#technologies-used)
- [Installation](#installation)
- [Usage](#usage)
- [How to Run](#how-to-run)
- [License](#license)

## Features

- **Spell Correction**: Automatically identifies and corrects spelling mistakes in provided text.
- **Grammar Correction**: Detects and suggests corrections for grammatical errors.
- **Text Input**: Users can directly type or paste text into the application for immediate checking.
- **File Upload**: Supports uploading text files for comprehensive spell and grammar checks.
- **User-Friendly Interface**: A simple and intuitive web interface built with Bootstrap.

## Technologies Used

*   **Python**: The core programming language for the backend logic.
*   **Flask**: A micro web framework for building the web application.
*   **TextBlob**: A Python library for processing textual data, used here for spell correction.
*   **gingerit**: A Python library that interfaces with the GingerIt API for advanced grammar checking.
*   **HTML/CSS/JavaScript**: For the frontend user interface.
*   **Bootstrap 5**: A popular CSS framework for responsive and modern web design.

## Installation

To set up the project locally, follow these steps:

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/Thulasi129/grammer-checker.git
    cd grammer-checker/Grammar-and-Spell-Checker-App-using-machine-learning-NLP-main
    ```

2.  **Create a virtual environment (recommended):**
    ```bash
    python -m venv venv
    venv\Scripts\activate   # On Windows
    source venv/bin/activate  # On macOS/Linux
    ```

3.  **Install the required dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

## Usage

Once the application is running, open your web browser and navigate to `http://127.0.0.1:5000/`.

You will see two main sections:
1.  **Text Input:** Type or paste your text into the provided textarea and click "Correct" to see spell and grammar suggestions.
2.  **File Upload:** Upload a `.txt` file for a comprehensive check of its content.

## How to Run

After completing the installation steps, you can run the Flask application:

```bash
python app.py
```

The application will start, and you can access it in your web browser.

## License

This project is open-source and available under the [MIT License](https://opensource.org/licenses/MIT). You can find the full license text in the `LICENSE` file (if available).
