# Introduction

<p align="center">
  <img src="https://github.com/SeXde/Robotic_Vision_Exercices/assets/35387108/23c151c7-1285-413d-b52f-41c9e9519811" alt="image" width="800px">
  <p align="center">Exercise overview.</p>
</p>

In this exercise you will need to calibrate the camera and determine its intrinsic parameters and distortion coefficients.
 After calibrating the camera, you can determine the 3D position and orientation of the camera.
 This can be achieved using the Perspective-n-Point technique using the position and orientation of some known markers and  camera parameters.


# Calibration

<p align="center">
  <img src="https://github.com/SeXde/Robotic_Vision_Exercices/assets/35387108/17e36d66-9beb-4e1e-a59f-4b355d5f565d" alt="image" width="800px">
  <p align="center">Aruco board.</p>
</p>

We have already performed this exercise on other subjects by using a chessboard and using the _cv2.calibrateCamera()_ function to find the homography matrix that projects real 3D points to 2D points.


In this case I wanted to try something different, and I found the Aruco library very useful for calibrating cameras using predefined boards.
I also wanted to do this adjustment online and connect my phone to record the Aruco board.

The steps to follow to code the calibration process are: 

- Generate and print a Charuco board.
- Record the board.
- Connect the mobile phone to the PC.
- Get the frames from the phone camera.
- Use the Aruco library to detect the board 2D points.
- Use the _cv2.aruco.calibrateCameraCharuco()_ function with the detected 2D points from various images and aruco 3D points.
- Save the intrinsics and distorsion coefficients.

The calibration process needs a number of points of 2D and 3D homologus; if we record a lot of correspondences, the calibration process will take forever; however, if we only record a few correspondences, the calibration process could be wrong. In this case I take 70 correspondences.


<p align="center">
  <img src="https://github.com/SeXde/Robotic_Vision_Exercices/assets/35387108/3687644e-e0a6-4332-9070-3afd6652e7d8" alt="image" width="800px">
  <p align="center">Board calibration test image.</p>
</p>

Once the process has finished, I show an image where I project the 3D board points (blue) into the image board and the real 2D detected points (red). I also project the board axis. If the red and blue points are similar, and the board axis is located in the bottom right part of the board, then the calibration process went right.

I've used this technique over the classic OpenCV chessboard calibration because the Aruco board object gives you the 3D points directly, and with the classic chessboard method, you have to extract them manually, It's faster and easier.

# Auto Localization


<p align="center">
  <img src="https://github.com/SeXde/Robotic_Vision_Exercices/assets/35387108/c30e581e-39c7-42e2-805e-f3bf6c05f9f8
  " alt="image" width="800px">
  <p align="center">Aruco marker.</p>
</p>

In this part, I have used an Aruco marker, which can be easily detected using the Aruco library. Then, using the _cv2.solvePnP()_ function with the calibration parameters, we can obtain the translation and rotation vectors, and with these vectors, we can draw the marker axis and get the camera position and orientation.


<p align="center">
  <img src="https://github.com/SeXde/Robotic_Vision_Exercices/assets/35387108/c38aab41-e60b-4891-85d8-384b4e0145ea
  " alt="image" width="800px">
  <p align="center">Marker, camera position and orientation online.</p>
</p>

I detect the Aruco marker and orientation recorded by the phone, and the camera position and orientation are updated in every recorded frame in real time.
Also, I draw the camera trajectory (purple line).

I can't discuss too much in this part because almost everybody uses the same function for pose estimation (_cv2.solvePnP()_). There are some people who use the Aruco library function _cv2.aruco.estimatePoseSingleMarker()_, which can be easy to use because the Aruco object already has the 3D point markers defined, and you don't have to extract them manually.

# Video


<div align="center">
  <a href="https://youtu.be/GMJRixRe9-Q"><img src="https://github.com/SeXde/Robotic_Vision_Exercices/assets/35387108/ba708c89-61fe-473e-aafd-059e858b453f" alt="Youtube video" width="100px"></a>
</div>
