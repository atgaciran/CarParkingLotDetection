# Car Parking Lot Detection

This project is developed as part of the **CENG313 – Introduction to Data Science** course.
The main objective is to detect **occupied and empty parking spaces** using a deep learning–based computer vision approach.

The project includes a complete pipeline starting from **model training** to **inference on images and videos**, and finally **real-time detection** using an **ESP32-CAM OV2640** module.
By analyzing visual data from parking lots, the system can automatically determine parking occupancy, which can be used as a basis for smart parking applications.

A custom-trained model is used to perform object detection on parking lot images.
The trained model can be tested on static images, video files, or live camera streams.
For real-time operation, the ESP32-CAM streams video over a local network, and the detection model processes this stream on a computer.

This project demonstrates practical usage of **data science and deep learning techniques** such as data preparation, model training, and real-world deployment scenarios.

**Contributors**

- Muhammed AKSOY
- Tolga SEYMEN
- Yakup KARATAŞ
