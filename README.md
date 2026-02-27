# Driver Drowsiness Detection System

A real-time driver drowsiness detection system that uses computer vision to monitor a driver's eyes and alert them when signs of fatigue are detected.

## Table of Contents
*   [Overview](#overview)
*   [Features](#features)
*   [Prerequisites](#prerequisites)
*   [Installation](#installation)
*   [Usage](#usage)
*   [Technologies Used](#technologies-used)

## Overview

This project aims to prevent accidents caused by driver fatigue by monitoring the driver's eyes through a webcam feed. The system calculates the Eye Aspect Ratio (EAR) and, if the eyes are closed for a certain duration, triggers an audible alarm using `pygame`.

## Features
*   **Real-time face and eye detection** using OpenCV.
*   **Eye Aspect Ratio (EAR)** calculation to determine eye state (open/closed).
*   **Audible alert** when drowsiness is detected.
*   Works in various lighting conditions (with a quality camera).

## Prerequisites

Before running the project, ensure you have the following:
*   [Python](https://www.python.org) installed (version 3.6+ recommended).
*   A working webcam.
*   The required libraries listed in the `requirements.txt` file.

## Installation

1.  **Clone the repository:**
    ```bash
    git clone https://github.com
    cd your-repo-name
    ```

2.  **Install the required packages:**
    The necessary libraries include `opencv-python`, `numpy`, `pygame`, and potentially `dlib` or `tensorflow`/`keras`, depending on your specific implementation.
    ```bash
    pip install -r requirements.txt
    ```

    *   ***Note:** If you are using a specific pre-trained model like a Keras classifier, you may also need `tensorflow` and `keras` (`pip install tensorflow keras`)*.

## Usage

To run the drowsiness detection system, execute the main Python script from your terminal:

```bash
python detect_drowsiness.py
