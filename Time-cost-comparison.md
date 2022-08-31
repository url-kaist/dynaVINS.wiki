# Time cost comparison


## 1. Convergence rate threshold
> alternating_converge parameter.

<p align="center"><img src="resources/timecompare_convrate.png" width="100%"/></p>

By lowering this parameter, alternating optimization can be completed faster, but convergence to 10% rate is already fast, and the optimization can sometimes take a long time due to an inaccurate optimization.\
Anyway, lowering the parameter reduces the mean time.


## 2. Feature thresholding in optimization
> alternating_converge parameter.

![](resources/timecompare_desktop.png) 
*Time comparison in desktop (AMD Ryzen 9 3900x)*

You can check the accuracy results in in [parameter page](https://github.com/url-kaist/dynaVINS/wiki/About-Parameters).

![](resources/timecompare_jetson.png)
*Time comparison in NVIDIA Xavier*

DynaVINS(dev) is DynaVINS stereo-IMU mode with 'margin_feature_thresh' parameter.\
Current verson on Github is 'dev' version. 

Using alternating_converge parameter (0.1 for those experiments),  DynaVINS(dev) shows a very fast speed compared to the initial version, and sometimes even faster than the existing VINS-Fusion.


## 3. Loop closure module

![](resources/tempstatic_compare.png)
*Time consumption comparison in the temporal static sequence of our dataset.*

![](resources/eshape_compare.png)
*Time consumption comparison in the E-shape sequence of our dataset.*

Because our loop closure module optimizes the trajectory after grouping the keyframes and clustering the matching results, even though a single optimization takes a long time, the cumulative time is similar to or less than that of VINS-Fusion.

[VINS-Fusion combined with Switchable Constraints][switchgitlink] performs the same number of optimizations as VINS-Fusion. But it consumes more time for each optimization, so it requires more time than others.


[switchgitlink]: https://github.com/sswan940505/switchable\_constraints 