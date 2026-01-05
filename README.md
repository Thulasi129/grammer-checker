# Grammar and Spell Checker

A web application that checks for grammatical errors and spelling mistakes in a given text or file.

## Features

-   Corrects spelling mistakes.
-   Identifies and highlights grammatical errors.
-   Supports text input and file uploads.
-   Simple and easy-to-use interface.

## How to Run

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/Thulasi129/grammer-checker.git
    ```
2.  **Install the dependencies:**
    ```bash
    pip install -r requirements.txt
    ```
3.  **Run the application:**
    ```bash
    python app.py
    ```
4.  Open your browser and go to `http://127.0.0.1:5000` to use the application.

## Tech Stack

-   **Backend:** Flask
-   **NLP Libraries:**
    -   `textblob` for spelling correction
    -   `gingerit` for grammar correction
-   **Frontend:** HTML, Bootstrap

## How it Works

The application uses the `textblob` library to correct spelling mistakes in the input text. For grammar correction, it utilizes the `gingerit` library, which is a wrapper for the Ginger API. The backend is built with Flask, which serves the frontend and handles the text processing logic. The frontend is a simple HTML page with two forms for text and file input, styled with Bootstrap.