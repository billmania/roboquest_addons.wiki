**rq_addons**

Functionality which is not part of the standard RoboQuest application software, but which can be added to it via a third docker image.

## Building the image

## Available functionality

  * LiDAR
  * APRIL tags

## Calculating range, azimuth, and elevation

Provided by ChatGPT — treat with skepticism.

This process typically requires knowledge of the camera's intrinsic parameters and the APRIL tag's size.

### 1. **Camera Intrinsic Parameters**:
Ensure you have access to your camera’s intrinsic parameters, which usually include:
- **Focal length (f_x, f_y)**: The focal lengths in the x and y directions.
- **Principal point (c_x, c_y)**: The coordinates of the image's principal point (usually the center of the image).
- **Camera matrix (K)**: The intrinsic matrix, a 3x3 matrix typically represented as:

 f_x 0    c_x 

 0   f_y  c_y 

 0   0    1   

### 2. **Detect the Center and Corners of the APRIL Tag**:
From the APRIL tag detection:
- **Center**: The coordinates of the center of the APRIL tag in the image (pixel coordinates).
- **Corners**: The coordinates of the four corners of the APRIL tag in the image (pixel coordinates).
- **Homography (H)**: The 3x3 homography matrix relates the 2D image points to the 3D world points of the APRIL tag. It can be used to project the tag's corners back to real-world coordinates.

### 3. **Determine the 3D Position of the APRIL Tag**:
To estimate the position of the APRIL tag in the world (relative to the camera), you typically need the **real-world size** of the APRIL tag (e.g., its side length) and the camera’s pose (which may be provided by the homography matrix). However, a simplified approach using basic geometry can work as follows:

#### a. **Estimate the Depth (Range)**:
Using the center of the APRIL tag in the image and the camera's intrinsic parameters, you can estimate the depth (range) to the tag. 

First, convert the center coordinates from image space (pixels) to camera coordinates (3D). If you have the homography matrix that describes the transformation between the camera's coordinate system and the world coordinate system, you can use it to determine the relative position of the tag.

The center in camera coordinates (X, Y, Z) can be calculated by:

Z = (f_x · D) / h_x

Where:
- f_x is the focal length of the camera in pixels (from the intrinsic matrix)
- \( t \) is the real-world size of the tag (e.g., side length in meters).
- \( D \) is the distance between the center of the tag and the center of the image in pixels (can be derived from the homography).

#### b. **Elevation (Pitch)**:
Elevation refers to the vertical angle from the horizontal plane, often calculated as the pitch. This can be calculated by using the 3D position of the tag relative to the camera’s optical axis:
\[
\text{Elevation} = \arctan \left(\frac{Y}{Z}\right)
\]
Where \( Y \) is the vertical position of the tag in camera coordinates and \( Z \) is the depth.

#### c. **Azimuth (Yaw)**:
Azimuth is the horizontal angle from the camera’s optical axis (typically the x-axis in camera coordinates). It can be calculated similarly to elevation, using the X and Z coordinates of the tag in the camera frame:
\[
\text{Azimuth} = \arctan \left(\frac{X}{Z}\right)
\]
Where \( X \) is the horizontal position of the tag in camera coordinates.

### 4. **Use Homography to Estimate 3D Position**:
To enhance the calculation, you can use the homography matrix (H) to map the 2D corner points of the APRIL tag in the image to their 3D world coordinates. By solving for the relative pose (position and orientation) of the tag with respect to the camera, you can get a more accurate depth, azimuth, and elevation.

The homography provides a transformation from the 2D image plane to the 3D world coordinates, helping to refine the calculations.

### Summary:
To calculate the range, elevation, and azimuth to the APRIL tag:
1. Use the camera's intrinsic parameters to map the image coordinates to camera coordinates.
2. Estimate the depth (range) based on the center of the tag and the tag's real-world size.
3. Calculate the elevation and azimuth using basic trigonometry with the 3D position of the tag (after converting from camera coordinates).
4. Optionally, use the homography matrix for a more refined estimate of the tag's 3D position.

This process will give you the approximate position of the APRIL tag relative to the camera in terms of range, elevation, and azimuth.