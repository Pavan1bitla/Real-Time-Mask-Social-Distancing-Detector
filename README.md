# AI-Powered Safety Monitor

A real-time, browser-based application that uses a webcam and TensorFlow.js to detect people, monitor social distancing, and simulate face mask detection. This project is built with plain HTML, CSS (Tailwind), and JavaScript.

## Features

-   **Real-Time Person Detection:** Uses the COCO-SSD model with TensorFlow.js to identify people in a live webcam stream.
-   **Social Distancing Monitoring:** Calculates the distance between detected individuals and flags violations by drawing a red line between them.
-   **Face Mask Simulation:** Simulates mask detection by randomly assigning a "Mask" or "No Mask" status, demonstrating the full UI and logic.
-   **Responsive UI:** A clean and modern interface built with Tailwind CSS that displays live statistics.

## Technologies Used

-   **Frontend:** HTML5, CSS3, JavaScript
-   **AI/ML:** TensorFlow.js, COCO-SSD Model
-   **Styling:** Tailwind CSS
-   **Development:** VS Code, Live Server

## How to Run

1.  Clone this repository.
2.  Open the `index.html` file using a live server that supports HTTPS (required for webcam access).
3.  Grant the browser permission to use your webcam.
4.  Click "Start Webcam" to begin the detection.