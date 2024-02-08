# Introduction

<p align="center">
  <img src="https://github.com/SeXde/Robotic_Vision_Exercices/assets/35387108/a883bd48-d6ea-441f-b1bc-8d3c277f8a04" alt="image">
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
  <img src="https://github.com/SeXde/Robotic_Vision_Exercices/assets/35387108/58c9ea27-f1a5-4b76-b427-8defae6b4b19" alt="image">
  <p align="center">Hue range in HSV color space.</p>
</p>

There are some corner cases that we must be aware of, for example is there is no contour detected.
In this case, something weird happened, and maybe additional actions must be taken in order to correct this situation.
<p align="center">
  <img src="https://github.com/SeXde/Robotic_Vision_Exercices/assets/35387108/b4b11e9c-7571-4a27-8813-c63077eaf7db" alt="image">
  <p align="center">Red line with centroid (green).</p>
</p>

# Car control

In this exercise part, we must control the angular and regular car speed
