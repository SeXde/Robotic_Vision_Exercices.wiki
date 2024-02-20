# Introduction

<p align="center">
  <img src="https://github.com/SeXde/Robotic_Vision_Exercices/assets/35387108/a883bd48-d6ea-441f-b1bc-8d3c277f8a04" alt="image" width="800px">
  <p align="center">Exercise overview.</p>
</p>
In this exercise, we must code a line tracker that should work for different tracks and cars.
The track has a red line in the middle of it, so in order to prevent the car from leaving the track, we must detect the red line centroid and take actions depending on the centroid position.

# Red line centroid detection

The first part of the exercise is really simple; we only have to detect the red line contour and then extract the mass center of it.
This can be done easily by making use of _opencv_ and _numpy_ libraries, which provide all the tools necessary.


* Extract the image from the car's cameras using the _HAL_ library.
* Convert the image to HSV color.
* Create and apply a red mask to the HSV image.
* Detect the masked image contours.
* Extract mass centers from the masked image contours.

<p align="center">
  <img src="https://github.com/SeXde/Robotic_Vision_Exercices/assets/35387108/58c9ea27-f1a5-4b76-b427-8defae6b4b19" alt="image" width="400px">
  <p align="center">Hue range in HSV color space.</p>
</p>

There are some corner cases that we must be aware of, for example is there is no contour detected.
In this case, the last contour detected is returned.
<p align="center">
  <img src="https://github.com/SeXde/Robotic_Vision_Exercices/assets/35387108/b4b11e9c-7571-4a27-8813-c63077eaf7db" alt="image" width="400px">
  <p align="center">Red line with centroid (green).</p>
</p>

# Car control

In this exercise part, we must control the angular and regular car speed.
There are various approaches for controlling the car speed, for example, _PID_.

## 0.1.X version
In this version, I've implemented a simple _PD_ control for the angular speed, and for the regular speed, I've used an exponential function.
The error is computed by substracting the current x-coordinate centroid position from the ideal x-coordinate centroid position.
_P_ is the current error multiplied by a constant _k_p_ and _D_ is the difference between the current error and the last error multiplied by a constant _k_d_. This PD will return the angular speed.

For the regular speed, I've made a really simple assumption: when the angular speed is high, we are taking a curve; therefore, we should reduce the regular speed, and if the angular speed is low, we are most probably going straight, hence we can go faster.

This can be modeled with the following function: $f(x) = 1/e^x * k$ where $k$ is a constant that can be expressed as "how fast you can go in a straight line.".

<p align="center">
  <img src="https://github.com/SeXde/Robotic_Vision_Exercices/assets/35387108/2457c34c-8768-467f-8fa3-038003f932a0" alt="image" width="400px">
  <p align="center">Exponential function used for mapping the regular speed.</p>
</p>

This version had good results; nevertheless, the car was going slow due to the regular speed function, which has to be modeled properly in order to get more speed in curves.

## 0.2.X version
This version introduces two different _PDs_, for regular and angular speeds.
The angular speed _PD_ remains the same as in the 0.1.X version; on the other hand, the regular speed is now controlled by a _PD_.


This _PD_ has a few changes. First, I've added a new term, _acc_, which takes the last _n_ errors and calculates the mean error. This is made for the purpose of "smoothing" the speed changes between frames. Speed is calculated within the following function: $speed = 1/(p + acc + d + epsilon)$, where $speed \in [-0, M]$ being $M$ the max speed and $epsilon$ is added owing to avoid zero divions.