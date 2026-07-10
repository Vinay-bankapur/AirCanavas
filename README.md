# Air-Canvas
A computer vision project that allows users to draw on a virtual canvas using hand-tracking with OpenCV, MediaPipe, and Python.

This project demonstrates how to buid an "Air Canvas", which allows you to draw virtually by tracking your hand movements using a webcam.It's a great beginner-to-intermediate level project in "computer vision and Machine Learning", ideal for showcasing in a "resume".

## Overview

In this project, hand landmark detection and tracking are used to capture finger motion and translate it into real-time drawing on digital canvas.
We use "OpenCV" for image processing and "Mediapipe" for detecting and tracking hand landmarks(like knuckles and fingertips).
The preferred language is "Python", thanks to its extensive libraries and easy syntax - but the same logic can be implemented in any OpenCV-supported language.

## Algorithm steps

1)Start capturing frames from the webcam and convert each frame to RGB/HSV color space (helps in color detection). 

2)Create a canvas window and add color selection buttons (Blue, Green, Red, Yellow, Clear).  

3)Initialize Mediapipe Hands to detect only one hand at a time.  

4)Detect hand landmarks by passing each frame to the Mediapipe model. 

5)Identify the index finger tip coordinates and store them frame-by-frane to form drawing points. 

6)Draw lines connecting these points on both the video frame and the canvas window in real-time.

## Requirements

Make sure you have the following installed on your system:

Python,
OpenCV,
Mediapipe,
NumPy.

