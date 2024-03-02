# Introduction

<p align="center">
  <img src="https://github.com/SeXde/Robotic_Vision_Exercices/assets/35387108/a883bd48-d6ea-441f-b1bc-8d3c277f8a04" alt="image" width="800px">
  <p align="center">Exercise overview.</p>
</p>
In this exercise, we must code a line tracker that should work for different tracks and cars.
The track has a red line in the middle of it, so in order to prevent the car from leaving the track, we must detect the red line centroid and take actions depending on the centroid position.

<br>

# Version 1

This is the first version of the exercise; this version only implements one PD for the angular speed and one function for the linear speed.

This version had good results; nevertheless, the car was going slow due to the linear speed function, which must be properly modeled to obtain more linear speed in the curves.

## Centroid detection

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

## Angular speed

In this version, I've implemented a simple _PD_ control for the angular speed, and for the linear speed, I've used an exponential function.
The error is computed by substracting the current x-coordinate centroid position from the ideal x-coordinate centroid position.
$P$ is the current error multiplied by a constant $k_p$ and $D$ is the difference between the current error and the last error multiplied by a constant $k_d$. This PD will return the angular speed.

<p align="center">
  <img src="https://github.com/SeXde/Robotic_Vision_Exercices/assets/35387108/f143d741-f71b-4039-8c41-a9e08929af56" alt="image" width="400px">
  <p align="center">PD controller diagram.</p>
</p>

## Linear speed

For the linear speed, I've made a really simple assumption: when the angular speed is high, we are taking a curve; therefore, we should reduce the linear speed, and if the angular speed is low, we are most probably going straight, hence we can go faster.

This can be modeled with the following function: $f(x) = 1/e^x * k$ where $k$ is a constant that can be expressed as "how fast you can go in a straight line.".

<p align="center">
  <img src="https://github.com/SeXde/Robotic_Vision_Exercices/assets/35387108/2457c34c-8768-467f-8fa3-038003f932a0" alt="image" width="400px">
  <p align="center">Exponential function used for mapping the regular speed.</p>
</p>

## Debugging

Debugging in this version is quite _"mariachi"_; it just prints the linear speed and the angular speed in the console.

<p align="center">
  <img src="https://github.com/SeXde/Robotic_Vision_Exercices/assets/35387108/03ae8f43-d618-4482-9652-5e10be52bb87" alt="image" width="400px">
  <p align="center">Version 1 debugging.</p>
</p>


# Version 2

This version modifies several points, such as centroid detection, linear speed, curve detection and debugging.


The lap time has improved, but the PID adjustment was literally hell.
I tried with a lot of combinations, just look at this 💀💀💀.

<p align="center">
  <img src="https://github.com/SeXde/Robotic_Vision_Exercices/assets/35387108/f564e14d-8e2e-4ce3-91f3-370d3cf49349" alt="image" width="400px">
  <p align="center">Model parameters.</p>
</p>

## Centroid detection

In the last version, I forgot to calibrate the desired x point, which is really easy to do by just placing the car correctly in the middle of the line.

In addition, the centroid point is not the best reference because it is too close to the car, resulting in nervous behavior.

The new reference point is obtained by finding a point on the detected contour that is far enough away to get rid of the nervous behavior.


<p align="center">
  <img src="https://github.com/SeXde/Robotic_Vision_Exercices/assets/35387108/2cc036af-5853-4a4a-8132-6328a95eb2ef" alt="image" width="400px">
  <p align="center">New reference point.</p>
</p>


## Error

The error has been normalized, which can be done easily by dividing by the max error, where $max error = max(x, width - x)$ and $x$ is the reference point x coordinate.

## Angular speed

The angular speed remains the same; it uses a PD controller.


## Linear speed

This _PD_ has a few changes. First, I've added a new term, _acc_, which takes the last _n_ errors and calculates the mean error. This is made for the purpose of "smoothing" the linear speed changes between frames. Linear speed is calculated within the following function: $lspeed = 1/(p + acc + d + epsilon)$, where $lspeed \in [N, M]$ being $M$ the max linear speed, $N$ the min linear speed and $epsilon$ is added owing to avoid zero divions.


## Curve detection

Inspired by [Javi's WiKi 🦍](https://github.com/jamarma/vision-robotica-2023-2024/wiki/P1:-Follow-Line), I've used the contour and convex hull area for the curve detection.

## Debugging

Instead of printing angular speed and linear speed in the console, now I use the frame, and I also print the current error and an arrow going from the current detected reference point to the desired reference point. It's really cool 😏😎.

<p align="center">
  <img src="https://github.com/SeXde/Robotic_Vision_Exercices/assets/35387108/fc2d5f88-dc4e-4400-a8b7-6a2a81e7db33" alt="image" width="400px">
  <p align="center">Debugging.</p>
</p>

<br>

# Version 3

There are a lot of changes in this version, such as states, curve and straight PIDs, curve detection, linear speed and angular speed.


The usage of states and new PIDs has improved the lap time but has also increased the model parameters.


## Curve detection

I've sweated over this part. There are a lot of methods for comparing numbers, and after many attempts, I picked the easiest, and it worked.
In order to test the different methods, I coded a simple test, but it helped a lot to find the best one.


<p align="center">
  <img src="https://github.com/SeXde/Robotic_Vision_Exercices/assets/35387108/7097144c-af3b-4ebf-b3ff-f2d2d6ecf91c" alt="image" width="400px">
  <p align="center">Yay! 😈.</p>
</p>

<p align="center">
  <img src="https://media1.tenor.com/m/HL9M53kSL_gAAAAC/king-lil-jay-10k.gif" alt="animated" width="400px" />
</p>


## Angular speed

Now, the angular speed is being computed differently for curves and straights; there are two PIDs, one for curves and the other for straights. This is a big improvement since now I can keep the car straight on a straight line and faster than curves.


The bad part is that I have to tune $k_p$ and $k_d$ twice.
<p align="center">
  <img src="https://media1.tenor.com/m/uCJe6w_xDr4AAAAC/panda-angry.gif" alt="animated" width="400px"/>
</p>

## States

Now that I've developed a reliable method for curve detection, I'm able to implement states. Shout out to [Javi](https://github.com/jamarma/vision-robotica-2023-2024/wiki/P1:-Follow-Line) for the idea 😏😉.

- Init state: when the last frame is None, the F1 car will get the maximum linear speed.
- Acceleration: when the last frame is a curve and the current frame is a straight, the F1 car will get the linear speed multiplied by an acceleration factor.
- Deceleration: when the last frame is straight and the current frame is a curve, the F1 car will get the linear speed multiplied by a deceleration factor.
- Curve: the last and current frames are curves; the F1 car will work in _"curve mode"_.
- Straight: the last and current frames are straight; the F1 car will work in _"straight mode"_.

<p align="center">
  <img src="https://github.com/SeXde/Robotic_Vision_Exercices/assets/35387108/4271bae1-e27a-42fd-8cc0-8c33feed9e72" alt="image" width="400px">
  <p align="center">An example of a state machine.</p>
</p>

States bring that extra help when the car is going too fast before taking a curve or vice versa.

## Linear speed

As the saying goes, if it works, don't touch it. That's why I rescue the linear speed idea that I had in the section [Version 1 - Linear speed](#linear-speed), but this time the function is something like this: $f(x) = 1 / (x + epsilon)$, where $x$ is the angular speed.

Another significant change is that now I have two different maximum linear speeds, one for the curves and the other for the straights.



# Results


This section contains the videos of each circuit.

## Simple


<div align="center">
  <a href="https://www.youtube.com/watch?v=sP2efbn5nwU"><img src="https://github.com/SeXde/Robotic_Vision_Exercices/assets/35387108/ba708c89-61fe-473e-aafd-059e858b453f" alt="Youtube video" width="100px"></a>
</div>


## Montmelo

<div align="center">
  <a href="https://www.youtube.com/watch?v=nAWItA7CHQU"><img src="https://github.com/SeXde/Robotic_Vision_Exercices/assets/35387108/ba708c89-61fe-473e-aafd-059e858b453f" alt="Youtube video" width="100px"></a>
</div>

## Montreal

<div align="center">
  <a href="https://youtu.be/ozVhrqyNl5w"><img src="https://github.com/SeXde/Robotic_Vision_Exercices/assets/35387108/ba708c89-61fe-473e-aafd-059e858b453f" alt="Youtube video" width="100px"></a>
</div>

## Nürburgring

<div align="center">
  <a href="https://youtu.be/2BnDDbCjjBY"><img src="https://github.com/SeXde/Robotic_Vision_Exercices/assets/35387108/ba708c89-61fe-473e-aafd-059e858b453f" alt="Youtube video" width="100px"></a>
</div>

# Future work

PD tuning was a really painful and braindead task. I expended hours literally doing nothing, so I was asking myself if it was possible to use neural networks.
It turns out that there are some papers covering this problem: [Paper 1](https://arxiv.org/ftp/arxiv/papers/1512/1512.07529.pdf), [Paper 2](https://www.researchgate.net/publication/332152709_PID_Tuning_with_Neural_Networks), etc. Even I found someone asking this on the [Matlab forum](https://es.mathworks.com/matlabcentral/answers/731268-pid-tuning-with-neural-network).
