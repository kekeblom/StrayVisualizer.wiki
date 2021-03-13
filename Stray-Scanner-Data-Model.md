The collected datasets are each contained in a folder, named after a random hash, for example `71de12f9`. A dataset folder has the following directory structure:

```
camera_matrix.csv
odometry.csv
depth/
  - 000000.npy
  - 000001.npy
  - ...
confidence/
  - 000000.png
  - 000001.png
  - ...
rgb.mp4
```

`rgb.mp4` is an HEVC encoded video, which contains the recorded data from the iPhone's camera.

The `depth/` directory contains the depth maps. One `.npy` file per rgb frame. Each of these is a [Numpy matrix file](https://numpy.org/devdocs/reference/generated/numpy.lib.format.html) containing `uint16` values. They have a height of 192 elements and width of 256 elements. The values are the measured depth in millimeters, for that pixel position. These can be loaded using Numpy using the `np.load` function.

The `confidence/` directory contains confidence maps corresponding to each depth map. They are grayscale png files encoding 192 x 256 element matrices. The values are either 0, 1 or 2. A higher value means a higher confidence.

The `camera_matrix.csv` is a 3 x 3 matrix containing the [camera intrinsic parameters](https://en.wikipedia.org/wiki/Camera_resectioning#Intrinsic_parameters).

The `odometry.csv` file contains the camera positions for each frame. The first line is a header. The following lines, one line per frame, contains the estimated camera position relative to the global coordinate frame. Each line has 7 values. The first 3 encode the x, y, z position of the camera in meters. The last 4, represent the quaternion rotation of the camera frame. The quaternion values are ordered `qx, qy, qz, w`, where `qx, qy, qz` are the imaginary values corresponding to each axis and `w` is the real component. The coordinate system is a right handed one with the z axis pointing forward in the camera direction. The x axis points towards the bottom of the phone where the lightning cable is. The y axis points to the left edge of the phone when it is in portrait mode.
