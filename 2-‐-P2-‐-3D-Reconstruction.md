# Introduction

<p align="center">
  <img src="https://github.com/SeXde/Robotic_Vision_Exercices/assets/35387108/397fc0e7-3a3b-4d49-9f1f-a6aa5d4621e5" alt="image" width="800px">
  <p align="center">Exercise overview.</p>
</p>
In this exercise, we have to generate a 3D reconstruction with two images from different cameras.

<br>

# Point extraction

There are several ways to extract keypoints, for example: _SIFT_, _SURF_, _ORB_, _HARRIS_, etc.
I could use any of them, but in this case I wanted to check manually if the 3D reconstruction made any sense. That's why I've ended up using _Canny_ edges.


_Canny_ has two parameters, I could just pick two randoms values, but that's not how we work here 😎, so I coded a simple trackbar for the purpose of finding the best combination

<p align="center">
  <img src="https://github.com/SeXde/Robotic_Vision_Exercices/assets/35387108/24801ea7-3515-49db-b0fc-38310a0ebebd" alt="image" width="800px">
  <p align="center">Canny parameters trackbar.</p>
</p>

Canny returns the original image segmented, but I only want the edge points location, so I've used the OpenCV function findNonZero(). Once I've obtained the edge points, it's a good idea to reduce the number of total points, for efficiency.


# Epipolar line


A line can be defined with two points (A and B). We already have the A point, which is the _Canny_ edge point obtained in the last section; the other B point, if we pay attention, is the camera location.

With the A and B points, it's easy to find the epipolar line following these steps.
- _HAL.graficToOptical()_ A point.
- _HAL.backproject()_ A point.
- Project both points in the right image, _HAL.project()_.
- _HAL.opticalToGrafic()_ projected A point.

Now that we have the epipolar line projected in the right image, we can obtain the line parameters and get (x, y) coordinates from the epipolar line.


<p align="center">
  <img src="https://github.com/SeXde/Robotic_Vision_Exercices/assets/35387108/daae2db7-7ccf-4be7-a7aa-46c89547203e" alt="image" width="800px">
  <p align="center">Epipolar line projected.</p>
</p>


# Point matching

Now that we have the epipolar line in the right image, we can extract some candidate points. These points can be extracted all along the epipolar line, but we could miss the searched point, so we must expand the epipolar line to an epipolar band.

Each candidate point is compared with the left image point with _SSD_. 
The Matching SSD function calculates the sum of squared differences (SSD) between two windows.

$$
\text{Matching SSD}(w_1, w_2) = \sum_{i,j} (w_{1}(i,j) - w_{2}(i,j))^2
$$


<p align="center">
  <img src="https://github.com/SeXde/Robotic_Vision_Exercices/assets/35387108/23467ba3-678f-4ab2-bd89-72cd5c8d2f0b" alt="image" width="800px">
  <p align="center">Point matching.</p>
</p>

# Triangulation

In the last section, we've obtained the homologous points A and C. Now we are able to obtain both epipolar lines.
Given two lines defined by the points (A, B), and (C, D), we have to find the nearest point between these two lines.
This can be done with several methods; I've used the one explained here. [Triangulation](https://paulbourke.net/geometry/pointlineplane/).

We also must get rid of outlier points with a distance threshold.


# Debugging functions

It's highly recommended to plot the matched points; it really helps to detect bugs.
In my case, I've plotted matched points, the epipolar line in the right image, etc.

# Video


<div align="center">
  <a href="https://www.youtube.com/watch?v=_awgexZTxRc"><img src="https://github.com/SeXde/Robotic_Vision_Exercices/assets/35387108/ba708c89-61fe-473e-aafd-059e858b453f" alt="Youtube video" width="100px"></a>
</div>

# Final thoughts

I had a lot of fun doing this exercise, I had some problems trying to triangulate the points, because for some reason, the 3D points had the same z. Then I discovered that I was dividing with _//_ instead of _/_. I got frustrated at some point, but at the same time when I discovered the mistakes I felt great, like an adrenaline rush.