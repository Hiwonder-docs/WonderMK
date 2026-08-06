# 8. CV_lite Image Processing Course

## 8.1 CV_lite Introduction

CV_lite is a lightweight computer vision library designed specifically for embedded microcontroller scenarios. It is deeply adapted and optimized for the MicroPython lightweight development environment, providing a concise and easy-to-use set of machine vision processing interfaces while balancing resource usage. It mainly covers basic vision analysis capabilities in two major dimensions: grayscale images and RGB888 images. It includes detection functions for common targets such as blobs, circles, rectangles, corners, and edges, as well as image preprocessing capabilities like binary threshold segmentation, exposure adjustment, and white balance calibration. Compared to traditional computer vision libraries, CV_lite eliminates redundant high-level features and focuses on practical needs in embedded scenarios. It features low memory footprint, high operational efficiency, and an intuitive API design. Without complex environment configuration, it can be quickly deployed in MicroPython, helping developers efficiently implement basic visual perception requirements in resource-constrained microcontroller hardware for scenarios such as IoT devices, small smart hardware, and embedded vision terminals. This significantly lowers the development barrier for computer vision applications in the embedded domain.

## 8.2 CV_lite Module API Manual

Click the link [CV_lite Module API Manual](https://www.kendryte.com/k230_canmv/en/main/api/cv_lite/cv_lite.html) to view the CV_lite Module API Manual.

<p id ="anther8.3"></p>

## 8.3 Program Download (Must Read)

### 8.3.1 Preparation

* **Module Connection**

1) Use a Type-C cable to connect the WonderMK vision module to the PC as shown below.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image1.png" width="500px"  />

2) Double-click to open CanMV IDE K230.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image3.png"  />

3. Click the connection button at the lower left corner.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image4.png"  />

4) After a successful connection, the icon shown below appears at the lower left of the CanMV IDE software.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image5.png"  />

5. If the connection exceeds 10 seconds, the connection fails. Click the cancel button to display the following popup. Click **OK**. Recheck the connection.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image6.png"  />

### 8.3.2 Program Execution and Download

The WonderMK vision module program has two operation modes: online operation and offline operation. The following uses the script **FPIOA.py** as an example.

**Online operation**: 

After connection, drag the script to the code editing area of CanMV IDE K230. Then click the run button <img   src="../_static/media/chapter_2/section_1/media/image7.png"   class="inline-icon" /> in the lower left corner to run the program online, as shown in the figure below.

> [!Note]
>
> **If the above program runs, the program will be lost after disconnection or shutdown and will not be saved to the vision module.**

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image8.png"  />

**Offline operation**:

1. After connecting, drag the script to the CanMV IDE K230 code editing area. Click **Tools** on the toolbar and select **Save open script to CanMV Board (as main.py)** as shown below.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image9.png"  />

2. Then click **Yes**.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image10.png"  />

3. After successful writing, a prompt appears. Click **OK** to save the MicroPython file to the WonderMK vision module.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image11.png"  />

With this download method, the WonderMK vision module will run the MicroPython file after power-on, enabling offline operation without connection.

## 8.4 Grayscale Blob Detection

### 8.4.1 Experiment Introduction

This experiment is based on the K230 CanMV platform, uses a camera to capture grayscale images, and, with the help of the `cv_lite` expansion module, performs grayscale threshold segmentation and blob detection. It achieves real-time identification and localization of bright blob targets in the scene and marks the detected target area with a rectangle on the display.

### 8.4.2 Program Execution and Download

Locate the **04_grayscale_find_blobs.py** file in the [Source Code](https://drive.google.com/drive/folders/1v2sB_MTmlI0OywulR90u4EF6QBqIdRYO?usp=sharing) folder under the same directory as this document. For detailed download steps, refer to [8.3 Program Download](#anther8.3).

### 8.4.3 Program Outcome

After the program runs, the camera image is displayed in real time on the LCD or in the IDE virtual window. When a bright spot with an area larger than the set threshold appears in the image, the system automatically draws a square to mark the target and continuously outputs the current frame rate through the serial port. The overall performance is stable real-time spot detection.

<img class="common_img" src="../_static/media/chapter_9/section_4/media/image1.png" width="600px"  />

### 8.4.4 Program Analysis

1. This section of code mainly completes the import of related functional modules and the setting of basic image size parameters. By introducing the camera, display, media management and `cv_lite` image processing libraries, it prepares for subsequent image acquisition and connected domain detection. At the same time, `image_shape` is used to specify the image height and width involved in algorithm processing.

```python
import time, os, sys, gc
from machine import Pin
from media.sensor import *
from media.display import *
from media.media import *
import _thread
import cv_lite
import ulab.numpy as np

image_shape = [240, 320]
```

2. This code section completes the initialization and parameter configuration of the camera. It includes creating a `Sensor` object, resetting the camera, setting the resolution, and setting the output format to grayscale. This ensures the subsequent processing data is a single-channel grayscale image, facilitating threshold segmentation and connected component analysis.

```python
sensor = Sensor(id=2, width=320, height=240,fps=90)
sensor.reset()
sensor.set_framesize(width=320, height=240)
sensor.set_pixformat(Sensor.GRAYSCALE)
```

3. Display module initialization and LCD backlight control are performed. The screen backlight is turned on via `Pin`. Then `Display.init` is called to start the display system in IDE virtual display mode, providing an output channel for subsequent real-time image display.

```python
lcd_backlight = Pin(25,Pin.OUT, pull=Pin.PULL_NONE, drive=7)
lcd_backlight.value(1)
Display.init(Display.JD9852, width=320, height=240,
             to_ide=True, quality=50)
```

4. This code segment starts the camera video stream and sets parameters for connected domain detection including the grayscale threshold range, minimum object area, morphological erosion kernel size, and frame rate statistics clock to control detection sensitivity and monitor runtime performance.

```python
sensor.run()

threshold = [200, 255]
min_area = 80
kernel_size = 2
clock = time.clock()
```

5. This section describes the main loop logic that continuously captures image frames. It retrieves the current frame via `sensor.snapshot()` and converts it into ndarray data using `to_numpy_ref()`. Then, `cv_lite.grayscale_find_blobs` is called to perform grayscale threshold segmentation and connected component detection. If a target region is detected, `draw_rectangle()` is used to draw a rectangle on the original image for annotation.

```python
while True:
    clock.tick()

    img = sensor.snapshot()
    img_np = img.to_numpy_ref()

    blob = cv_lite.grayscale_find_blobs(
        image_shape, img_np,
        threshold[0], threshold[1],
        min_area, kernel_size
    )

    if len(blob) > 0:
        img.draw_rectangle(blob[0], blob[1], blob[2], blob[3],
                           color=(255, 0, 0), thickness=2)

    Display.show_image(img)

    gc.collect()
    print("findblobs:", clock.fps())
```

6. This is the resource release code at the end of the program used to stop the camera, close the display module and allow the system to enter a low power state, thus ensuring hardware resources are correctly reclaimed.

```python
sensor.stop()
Display.deinit()
os.exitpoint(os.EXITPOINT_ENABLE_SLEEP)
time.sleep_ms(100)
```

## 8.5 RGB888 Image Blob Detection

### 8.5.1 Experiment Introduction

This experiment is based on the K230 CanMV platform. The camera captures RGB888 images and performs color threshold-based blob detection through the `cv_lite` extension module to achieve real-time identification and localization of specific color target areas. The detection results are marked with a red rectangular box on the display.

### 8.5.2 Program Execution and Download

Locate the **05_rgb888_find_blobs** file in the [Source Code](https://drive.google.com/drive/folders/1v2sB_MTmlI0OywulR90u4EF6QBqIdRYO?usp=sharing) folder under the same directory as this document. For detailed download steps, refer to [8.3 Program Download](#anther8.3).

### 8.5.3 Program Outcome

After the program runs, the camera feed displays on the screen in real time. When an object within the preset RGB color threshold range appears in the image, the system automatically identifies the color region and draws a red rectangle around its bounding box as a marker. Simultaneously, the serial port continuously outputs the current processing frame rate.

<img class="common_img" src="../_static/media/chapter_9/section_5/media/image1.png" width="600px"  />

### 8.5.4 Program Analysis

1. This section of code primarily completes the import of library files and the initialization of the overall operating environment, providing fundamental support for subsequent camera capture, image processing, and display output.

```python
import time, os, sys, gc
from machine import Pin
from media.sensor import *
from media.display import *
from media.media import *
import _thread
import cv_lite
import ulab.numpy as np
```

2. This sets the resolution parameters required for image processing. The variable `image_shape` is used to pass `cv_lite.rgb888_find_blobs` as the basis for image dimensions in the following program.

```python
image_shape = [240, 320]
```

3. This code segment completes camera initialization and parameter configuration. It creates a camera object through the `Sensor` class, resets the device, sets the frame size and assigns `RGB888` to pixel format, preparing for RGB888 image acquisition.

```python
sensor = Sensor(id=2, width=320, height=240,fps=90)
sensor.reset()
sensor.set_framesize(width=320, height=240)
sensor.set_pixformat(Sensor.RGB888)
```

4. This section is used to initialize the display module and enable the LCD backlight. The display resolution is set through `Display.init()` and output to the IDE virtual display, allowing processed images to be displayed in real time.

```python
lcd_backlight = Pin(25,Pin.OUT, pull=Pin.PULL_NONE, drive=7)
lcd_backlight.value(1)
Display.init(Display.JD9852, width=320, height=240, to_ide=True, quality=50)
```

5. The camera video stream starts and the camera begins continuous image frame capture, providing a data source for subsequent loop processing.

```python
sensor.run()
```

6. This part sets the key parameters for color blob detection, including the RGB color threshold range, the minimum connected domain area, and the morphological kernel size, to control the color range of the detection target and noise immunity.

```python
threshold = [120, 255, 0, 50, 0, 50]
min_area = 300
kernel_size = 2
```

7. A frame rate timer object is created to collect and output the real-time processing frame rate in the main loop and evaluate the system operation performance.

```python
clock = time.clock()
```

8. In the main loop, a frame of RGB image is first obtained through `sensor.snapshot()`. Then, its array reference is obtained through `to_numpy_ref()`, and `cv_lite.rgb888_find_blobs` is called to perform connected component detection based on color thresholds to obtain the bounding box coordinate information of each color block.

```python
while True:
    clock.tick()
    img = sensor.snapshot()
    img_np = img.to_numpy_ref()
    blobs = cv_lite.rgb888_find_blobs(image_shape, img_np, threshold, min_area, kernel_size)
```

9. This segment of code iterates through each detected color block and draws a red rectangle on the original image based on the returned `[x, y, w, h]` information to achieve visual annotation of the target color block.

```python
    for i in range(len(blobs) // 4):
        x = blobs[4*i]
        y = blobs[4*i + 1]
        w = blobs[4*i + 2]
        h = blobs[4*i + 3]
        img.draw_rectangle(x, y, w, h, color=(255, 0, 0), thickness=2)
```

10. The drawn image is displayed on the screen, the current frame rate is output, and garbage collection is performed to ensure system stability during long-term operation.

```python
    Display.show_image(img)
    print("findblobs:", clock.fps())
    gc.collect()
```

11. Resources are released when the program terminates. The camera is stopped, the display is closed, and the system is allowed to enter sleep mode to prevent hardware resource occupation.

```python
sensor.stop()
Display.deinit()
os.exitpoint(os.EXITPOINT_ENABLE_SLEEP)
time.sleep_ms(100)
```

## 8.6 Grayscale Image Circle Detection

### 8.6.1 Experiment Introduction

This experiment uses MicroPython on the WonderMK vision module to implement Hough circle detection on grayscale images via the `cv_lite` extension. The main purpose is to detect circular objects in the camera image in real time and mark detected circles with yellow circles on the display.

### 8.6.2 Program Execution and Download

Locate the **06_grayscale_find_circles.py** file in the [Source Code](https://drive.google.com/drive/folders/1v2sB_MTmlI0OywulR90u4EF6QBqIdRYO?usp=sharing) folder under the same directory as this document. For detailed download steps, refer to [8.3 Program Download](#anther8.3).

### 8.6.3 Program Outcome

After the program runs, the camera captures images. The algorithm performs Hough Transform on the grayscale image to detect circular targets. The detected circles are marked on the display with circles, enabling real-time display of circle positions and radii. Meanwhile, the processing frame rate is printed in the terminal.

<img class="common_img" src="../_static/media/chapter_9/section_6/media/image1.png" width="600px"  />

### 8.6.4 Program Analysis

1. The program first defines the image size and initializes the camera with the camera's resolution set to 320 x 240. A grayscale image is output to provide input data for subsequent Hough circle detection.

```python
image_shape = [240, 320]  # Height x Width 

sensor = Sensor(id=2, width=320, height=240,fps=30)
sensor.reset()
sensor.set_framesize(width=image_shape[1], height=image_shape[0])
sensor.set_pixformat(Sensor.GRAYSCALE)  # Set to grayscale output 
```

2. Initialize the display module and turn on the backlight. Set the display resolution to match the camera to ensure the image is displayed correctly on the screen or the IDE virtual display window.

```python
lcd_backlight = Pin(25,Pin.OUT, pull=Pin.PULL_NONE, drive=7)
lcd_backlight.value(1)
Display.init(Display.JD9852, width=image_shape[1], height=image_shape[0], to_ide=True, quality=50)
```

3. Starting the camera video stream enables continuous image frame capture, providing input data for real-time circle detection.

```python
sensor.run()
```

4. The frame rate timer is enabled to calculate the frame processing speed (FPS) for algorithm performance evaluation.

```python
clock = time.clock()
```

5. The parameters for Hough circle detection include the accumulator resolution ratio, minimum distance between circle centers, Canny edge threshold, accumulator threshold, and minimum and maximum circle radius. These parameters directly affect the accuracy and stability of circle detection.

```python
dp = 2            # Accumulator resolution ratio
minDist = 60      # Minimum distance between circle centers
param1 = 60       # Upper threshold for Canny edge detector
param2 = 80       # Accumulator threshold for center detection
minRadius = 10    # Minimum radius to detect
maxRadius = 45    # Maximum radius to detect
```

6. In the main loop, the program captures an image each frame and converts it to an ndarray reference to provide input data for the Hough circle detection function.

```python
while True:
    clock.tick()
    img = sensor.snapshot()
    img_np = img.to_numpy_ref()
```

7. Hough circle detection is performed on the grayscale image using `cv_lite.grayscale_find_circles` and the circle center coordinates and radius list are returned in `[x1, y1, r1, x2, y2, r2, ...]`.

```python
circles = cv_lite.grayscale_find_circles(
    image_shape, img_np,
    dp, minDist,
    param1, param2,
    minRadius, maxRadius
)
```

8. The program traverses the detected circle list and draws a yellow circle at each circle position to visually display the detection result.

```python
for i in range(0, len(circles), 3):
    x = circles[i]
    y = circles[i + 1]
    r = circles[i + 2]
    img.draw_circle(x, y, r, color=(255, 255, 0), thickness=2)
```

9. The program displays the processed image, invokes garbage collection to release memory, and prints the FPS for debugging and performance evaluation.

```python
Display.show_image(img)
gc.collect()
print("findcircles:", clock.fps())
```

10. At program termination, the camera is stopped, display resources are released, and low power mode is entered to ensure safe system exit.

```python
sensor.stop()
Display.deinit()
os.exitpoint(os.EXITPOINT_ENABLE_SLEEP)
time.sleep_ms(100)
```

## 8.7 RGB888 Image Circle Detection

### 8.7.1 Experiment Introduction

The experiment aims to use the `cv_lite` extension library in the MicroPython environment to implement real-time **RGB888 Hough Circle Detection** on the WonderMK vision module. By configuring the camera resolution and pixel format, the program can capture images in real time and use the Hough Transform algorithm to identify circular contours in the image.

### 8.7.2 Program Execution and Download

Locate the file **07_rgb888_find_circles.py** in the [Source Code](https://drive.google.com/drive/folders/1v2sB_MTmlI0OywulR90u4EF6QBqIdRYO?usp=sharing) folder under the same directory as this document. For detailed download steps, refer to [8.3 Program Download](#anther8.3).

### 8.7.3 Program Outcome

Any circular object meeting the specified radius range and threshold conditions in the camera-captured image is automatically identified by the system. Its center and edge are marked with a black circle on the display, and the current detection frame rate is output in real time on the terminal.

<img class="common_img" src="../_static/media/chapter_9/section_7/media/image1.png" width="600px"  />

### 8.7.4 Program Analysis

1. Module import and basic configuration are performed first. The sensor, display, media resources, the `cv_lite` vision extension library, and the `ulab.numpy` processing library are introduced via `import`. `image_shape` is defined as `[240, 320]` to match the subsequent image processing dimensions, ensuring the algorithm runs within the preset resolution range.

```Python
import time, os, sys, gc
from machine import Pin
from media.sensor import * # Import camera interface 
from media.display import * # Import display interface 
from media.media import * # Import media resource manager
import _thread
import cv_lite                # Import cv_lite extension module 
import ulab.numpy as np       # MicroPython-like NumPy library

# -------------------------------
# Image size setting 
image_shape = [240, 320]
# -------------------------------
```

2. Next, the camera sensor is initialized. The `Sensor` object is used to set the camera ID, width, height, and frame rate, and `set_pixformat` is called to specify the pixel format as `Sensor.RGB888`. This step is critical because the circle detection function of `cv_lite` is specifically optimized for the `RGB888` 24-bit color format.

```Python
sensor = Sensor(id=2, width=320, height=240,fps=90)
sensor.reset()
sensor.set_framesize(width=320, height=240)
sensor.set_pixformat(Sensor.RGB888)  # Set pixel format to RGB888 
```

3. Then the display module and backlight are initialized. The LCD backlight is turned on by operating `Pin(25)` and the display driver is configured with `Display.init`.  The `to_ide=True` setting is applied to allow the processed image stream to be sent back to the virtual display window of the IDE, facilitating experimental observation without an external screen.

```Python
# --------------------------------------
# Initialize display module (IDE virtual display mode)
# --------------------------------------
lcd_backlight = Pin(25,Pin.OUT, pull=Pin.PULL_NONE, drive=7)
lcd_backlight.value(1)
Display.init(Display.JD9852, width=320, height=240, to_ide=True, quality=50)

sensor.run()

# -------------------------------
# Start FPS timer 
# -------------------------------
clock = time.clock()
```

4. Before entering the main loop, the code defines the core parameters for Hough circle detection. These parameters include `dp` for the accumulator resolution ratio, `minDist` for the minimum distance between circle centers, `param1` for the Canny high threshold, `param2` for the accumulator threshold, and the circle radius limits `minRadius` and `maxRadius`. These parameters directly determine the sensitivity and accuracy of circle detection.

```Python
# -------------------------------
# Hough circle detection parameters 
# -------------------------------
dp = 2           # Inverse ratio of accumulator resolution to image resolution 
minDist = 60     # Minimum distance between detected centers 
param1 = 60      # Higher threshold for Canny edge detection 
param2 = 120     # Threshold for center detection in accumulator 
minRadius = 10   # Minimum circle radius 
maxRadius = 45   # Maximum circle radius 
```

5. The main loop of `while True` executes the detection logic. First, `sensor.snapshot()` is used to capture the current frame, and its memory reference is obtained through `to_numpy_ref()`. It is then passed to the `cv_lite.rgb888_find_circles()` function for algorithm computation. This function returns a list containing `[x, y, r]` information for subsequent drawing operations.

```Python
# -------------------------------
# Main loop
# -------------------------------
while True:
    clock.tick()

    # Capture a frame
    img = sensor.snapshot()
    img_np = img.to_numpy_ref()  # Get RGB888 ndarray reference

    # Call cv_lite extension's Hough circle detection function, return circle parameter list [x, y, r, ...]
    circles = cv_lite.rgb888_find_circles(
        image_shape, img_np, dp, minDist, param1, param2, minRadius, maxRadius
    )
```

6. The detection results are post-processed. The program iterates through the result list with a step size of 3 using `range(0, len(circles), 3)`, extracts the coordinates and radius of each circle, and draws black lines on the original image with `img.draw_circle`. Finally, the screen display is updated through `Display.show_image()`, and `gc.collect()` is manually triggered to prevent system instability caused by frequent memory allocation, while the real-time FPS is printed in the console.

```python
# Traverse the detected circles and draw circle bounding boxes
for i in range(0, len(circles), 3):
    x = circles[i]
    y = circles[i + 1]
    r = circles[i + 2]
    img.draw_circle(x, y, r, color=(0, 0, 0), thickness=2)  # Black circle

# Display the image with detected circles 
Display.show_image(img)

# Garbage collection 
gc.collect()

# Print FPS
print("findcircles:", clock.fps())
```

7. The resource release phase is the final stage. When the program stops or an exit signal occurs, the sensor operation is stopped, the display driver is unloaded, and `os.exitpoint()` is called in sequence to ensure that the system can safely enter sleep mode or release related hardware bus resources to prevent hardware deadlock.

```Python
# -------------------------------
# Release resources on program exit
# -------------------------------
sensor.stop()
Display.deinit()
os.exitpoint(os.EXITPOINT_ENABLE_SLEEP)
time.sleep_ms(100)
```

## 8.8 Grayscale Image Rectangle Detection

### 8.8.1 Experiment Introduction

This experiment aims to use the MicroPython platform and the `cv_lite` expansion module to capture grayscale images in real time via a camera and perform rectangular geometric feature detection.

### 8.8.2 Program Execution and Download

Locate the file **08_grayscale_find_rectangle.py** in the [Source Code](https://drive.google.com/drive/folders/1v2sB_MTmlI0OywulR90u4EF6QBqIdRYO?usp=sharing) folder under the same directory as this document. For detailed download steps, refer to [8.3 Program Download](#anther8.3).

### 8.8.3 Program Outcome

The system can quickly identify rectangular objects in the image that meet constraints on aspect ratio, angle, and area. It draws a black rectangle box on the image in real time to mark them while outputting the current FPS and the number of detected rectangles to the console.

<img class="common_img" src="../_static/media/chapter_9/section_8/media/image2.png" width="600px"  />

### 8.8.4 Program Analysis

1. The program first imports the necessary system libraries and hardware driver modules. Among them, `cv_lite` is the core low-level vision algorithm library, and `ulab.numpy` is used for efficient numerical array processing. By defining `image_shape` as `[240, 320]`, the row and column resolution for subsequent algorithm processing is specified, providing the basis for memory allocation and algorithm execution.

```Python
import time, os, sys, gc
from machine import Pin
from media.sensor import * # Camera interface 
from media.display import * # Display interface 
from media.media import * # Media manager 
import _thread
import cv_lite                 # cv_lite extension module 
import ulab.numpy as np        # MicroPython NumPy library

# -------------------------------
# Image resolution setting 
# -------------------------------
image_shape = [240, 320]  # Height x Width 
```

2. Camera initialization configuration is performed in this section. The program sets the camera ID to `2`, matches the resolution to `320x240`, and specifically calls `set_pixformat(Sensor.GRAYSCALE)` to set it to grayscale mode. Because rectangle detection mainly relies on edge features, using grayscale images reduces the computational burden of color information and significantly improves the processing frame rate.

```Python
# -------------------------------
# Initialize camera (grayscale mode) 
# -------------------------------
sensor = Sensor(id=2, width=320, height=240,fps=90)
sensor.reset()
sensor.set_framesize(width=320, height=240)
sensor.set_pixformat(Sensor.GRAYSCALE)  # Grayscale format 
```

3. This section of code initializes the display system and luminance gain. First, the LCD backlight is turned on through `Pin(25)`, and then `Display.init` is configured to transmit the image to the IDE virtual window for real-time display. The gain parameter of the sensor is adjusted through `k_sensor_gain()` to ensure sufficient image contrast under different lighting conditions, which is beneficial for subsequent edge extraction.

```Python
# -------------------------------
# Initialize display (IDE virtual output) 
# -------------------------------
lcd_backlight = Pin(25,Pin.OUT, pull=Pin.PULL_NONE, drive=7)
lcd_backlight.value(1)
Display.init(Display.JD9852, width=320, height=240, to_ide=True, quality=50)

sensor.run()

# -------------------------------
# Optional gain setting (brightness/contrast adjustment) 
# -------------------------------
gain = k_sensor_gain()
gain.gain[0] = 20
sensor.again(gain)
clock = time.clock()
```

4. Key algorithm parameters for rectangle detection are defined here. These parameters include `canny_thresh1` and `canny_thresh2` used for Canny edge detection, `approx_epsilon` for precision control of polygon approximation, and `max_angle_cos` to limit the cosine value of the angle between adjacent edges, ensuring the identified shape is close to a 90-degree right-angle rectangle.

```Python
# -------------------------------
# Rectangle detection adjustable parameters 
# -------------------------------
canny_thresh1      = 50        # Canny edge detection low threshold 
canny_thresh2      = 150       # Canny edge detection high threshold 
approx_epsilon     = 0.02      # Polygon fitting accuracy ratio (smaller fitting more accurate) 
area_min_ratio     = 0.005     # Minimum area ratio (relative to total image area)
max_angle_cos      = 0.7       # Maximum angle cosine (smaller is closer to rectangle) 
gaussian_blur_size = 1         # Gaussian blur kernel size (odd) 
```

5. In the main loop, the program first captures the current image and obtains the memory reference through `to_numpy_ref()`. Then it calls the core function `cv_lite.grayscale_find_rectangles`, which combines steps such as Gaussian filtering, Canny edge extraction, and contour polygon fitting to calculate and return the coordinates, width, and height of all detected rectangles.

```Python
# -------------------------------
# Main loop 
# -------------------------------
while True:
    clock.tick()

    # Capture a frame 
    img = sensor.snapshot()
    img_np = img.to_numpy_ref()

    # Call the underlying rectangle detection function
    # Return format: [x0, y0, w0, h0, x1, y1, w1, h1, ...]
    rects = cv_lite.grayscale_find_rectangles(
        image_shape, img_np,
        canny_thresh1, canny_thresh2,
        approx_epsilon,
        area_min_ratio,
        max_angle_cos,
        gaussian_blur_size
    )
```

6. This code segment is responsible for visualizing results and system maintenance. It traverses the `rects` array with a step of 4, extracts the top-left coordinates, width, and height of each rectangle, and calls `draw_rectangle()` to draw a black border on the original image. Finally, it updates the display, forces garbage collection to stabilize memory, and prints the FPS and the total number of detected rectangles in real time.

```Python
    # Traverse the detected rectangles and draw
    for i in range(0, len(rects), 4):
        x = rects[i]
        y = rects[i + 1]
        w = rects[i + 2]
        h = rects[i + 3]
        img.draw_rectangle(x, y, w, h, color=(0, 0, 0), thickness=2)

    # Display image 
    Display.show_image(img)

    # Garbage collection & Output frame rate and number of detected rectangles
    gc.collect()
    print("fps:", clock.fps(), "rects:", len(rects) // 4)
```

7. During the program exit phase, resource release operations are performed.  The program calls `sensor.stop()` to stop hardware acquisition, `Display.deinit()` to unload the display module, and `os.exitpoint` to ensure the program correctly handles sleep and resource unloading in the MicroPython environment, preventing hardware deadlock or power anomalies.

```Python
# -------------------------------
# Program exit and resource release 
# -------------------------------
sensor.stop()
Display.deinit()
os.exitpoint(os.EXITPOINT_ENABLE_SLEEP)
time.sleep_ms(100)
```

## 8.9 Grayscale Image Rectangle Detection with Corners

### 8.9.1 Experiment Introduction

This experiment is based on the MicroPython platform and uses the `cv_lite` extension module to implement rectangle detection in grayscale images. Grayscale images are captured in real time by the camera, and the Canny edge detection and contour analysis algorithm are applied to identify rectangular regions in the image. Rectangular boxes and markers for four corner points are drawn on the detected rectangles.

### 8.9.2 Program Execution and Download

Locate the file **09_grayscale_find_rectangles_with_corners.py** in the [Source Code](https://drive.google.com/drive/folders/1v2sB_MTmlI0OywulR90u4EF6QBqIdRYO?usp=sharing) folder under the same directory as this document. For detailed download steps, refer to [8.3 Program Download](#anther8.3).

### 8.9.3 Program Outcome

After the program starts, the camera captures grayscale images of 320 x 240 resolution in real time. Rectangle detection is performed using the `cv_lite` module. White borders and corner cross marks are drawn on the detected rectangular regions. The processed images are displayed in real time on the LCD screen and the IDE virtual display interface. The console outputs real-time FPS information for algorithm performance evaluation.

<img class="common_img" src="../_static/media/chapter_9/section_10/media/image2.png" width="600px"  />

### 8.9.4 Program Analysis

1. The program imports the required module libraries. Among them, `machine` is used for hardware control, `media.sensor` for camera interface,  `media.display` for display interface and `media.media` for media resource management. `cv_lite` is a C extension module for image processing, and `ulab.numpy` provides array operation functions similar to `NumPy`.

```python
import time, os, sys, gc
from machine import Pin
from media.sensor import *
from media.display import *
from media.media import *
import _thread
import cv_lite
import ulab.numpy as np
```

2. Image resolution parameter is defined with image height set to 240 pixels and image width set to 320 pixels. The parameter serves as the reference dimensions for subsequent camera configuration and image processing.

```python
image_shape = [240, 320]
```

3. Camera sensor initialization creates a sensor object with `id=2`. The output resolution is configured to 320 × 240 and frame rate to 30 fps. The sensor is reset via `reset()`, frame size is set with `set_framesize()`, and the pixel format is configured to grayscale mode using `set_pixformat()`. Single-channel grayscale images, rather than color images, are output from the camera.

```python
sensor = Sensor(id=2, width=320, height=240,fps=30)
sensor.reset()
sensor.set_framesize(width=320, height=240)
sensor.set_pixformat(Sensor.GRAYSCALE)
```

4. LCD backlight control and display module are initialized. GPIO pin 25 is configured to output mode and pulled high to turn on the LCD backlight. The display module is then initialized with the JD9852 driver IC at a resolution of 320 × 240. The IDE virtual display function is enabled, and the JPEG compression quality is set to 50%.

```python
lcd_backlight = Pin(25,Pin.OUT, pull=Pin.PULL_NONE, drive=7)
lcd_backlight.value(1)
Display.init(Display.JD9852, width=320, height=240, to_ide=True, quality=50)
```

5. The program starts the camera sensor to begin image acquisition and creates a frame rate timer object for subsequent FPS statistics.

```python
sensor.run()
clock = time.clock()
```

6. Configuring the camera gain parameters adjusts image brightness. Creating a `gain` object, setting the gain value to 20, and applying it to the sensor helps improve image quality in low-light conditions.

```python
gain = k_sensor_gain()
gain.gain[0] = 20
sensor.again(gain)
```

7. The frame rate timer is restarted to ensure accurate frame rate statistics from the start of the main loop.

```python
clock = time.clock()
```

8. Key parameters of the rectangle detection algorithm are defined. `canny_thresh1` and `canny_thresh2` are the dual thresholds for Canny edge detection, used to identify strong and weak edges. `approx_epsilon` controls the fitting accuracy of contour polygons, with smaller values resulting in more precise fitting. `area_min_ratio` sets the minimum area ratio to filter out contours that are too small. `max_angle_cos` is used to determine whether the angle is close to 90 degrees, with smaller values indicating closer to a rectangle. `gaussian_blur_size` sets the Gaussian blur kernel size for noise reduction.

```python
canny_thresh1      = 50
canny_thresh2      = 150
approx_epsilon     = 0.04
area_min_ratio     = 0.001
max_angle_cos      = 0.3
gaussian_blur_size = 5
```

9. The program enters the main loop and starts the processing flow for each image frame. It first calls `clock.tick()` to record the timestamp for frame rate calculation.

```python
while True:
    clock.tick()
```

10. The program captures a frame from the camera and converts it to a `NumPy` array format. `sensor.snapshot()` obtains the image object, and `to_numpy_ref()` converts it to an array reference for subsequent processing in the `cv_lite` module.

```python
    img = sensor.snapshot()
    img_np = img.to_numpy_ref()
```

11. The rectangle detection function of the `cv_lite` module takes image dimensions, the image array, and various detection parameters, and returns a list of detected rectangles. Each rectangle is represented by 12 values: the top-left corner coordinates of the rectangle `(x, y)`, width `w`, height `h`, and the coordinates of the four corner points from `(c1.x, c1.y)` to `(c4.x, c4.y)`.

```python
    rects = cv_lite.grayscale_find_rectangles_with_corners(
        image_shape, img_np,
        canny_thresh1, canny_thresh2,
        approx_epsilon,
        area_min_ratio,
        max_angle_cos,
        gaussian_blur_size
    )
```

12. All detected rectangles are traversed and visually annotated on the original image. For each rectangle, `draw_rectangle()` is used to draw a white rectangle outline with a line width of 2, and `draw_cross()` is used to draw white cross marks at the four corners with a size of 5 and a line width of 2.

```python
    for i in range(len(rects)):
        r = rects[i]
        img.draw_rectangle(r[0],r[1], r[2], r[3], color=(255, 255, 255), thickness=2)
        img.draw_cross(r[4],r[5],color=(255,255,255),size=5,thickness=2)
        img.draw_cross(r[6],r[7],color=(255,255,255),size=5,thickness=2)
        img.draw_cross(r[8],r[9],color=(255,255,255),size=5,thickness=2)
        img.draw_cross(r[10],r[11],color=(255,255,255),size=5,thickness=2)
```

13. The code displays the processed image on the screen and IDE interface, performs garbage collection to free memory, and prints the current FPS to the console.

```python
    Display.show_image(img)
    gc.collect()
    print("fps:", clock.fps())
```

14. On program exit, the resource cleanup code stops camera acquisition, closes the display module, enables the sleep exit point, and delays 100 ms to ensure correct release of hardware resources.

```python
sensor.stop()
Display.deinit()
os.exitpoint(os.EXITPOINT_ENABLE_SLEEP)
time.sleep_ms(100)
```

## 8.10 RGB888 Image Rectangle Detection

### 8.10.1 Experiment Introduction

This experiment aims to realize real-time RGB888 rectangle detection using the `cv_lite` extension library in the MicroPython environment. The program captures an RGB888 image through the camera and applies underlying vision algorithms such as Gaussian blur, edge detection, and polygon fitting to the image. This allows identification of rectangular objects in the scene that meet specific area and angle conditions.

### 8.10.2 Program Execution and Download

Locate the file **10_rgb888_find_rectangles.py** in the [Source Code](https://drive.google.com/drive/folders/1v2sB_MTmlI0OywulR90u4EF6QBqIdRYO?usp=sharing) folder under the same directory as this document. For detailed download steps, refer to [8.3 Program Download](#anther8.3).

### 8.10.3 Program Outcome

After the program is uploaded successfully, the system accurately captures rectangular contours in the video stream, marks recognition results in real time with red frames on the display, and outputs the running frame rate on the terminal. This demonstrates the real-time performance and accuracy of the embedded system in processing complex RGB888 image feature extraction.

<img class="common_img" src="../_static/media/chapter_9/section_9/media/image1.png" width="600px"  />

### 8.10.4 Program Analysis

1. The program first imports basic modules and defines the image dimensions. Through `import`, the hardware control, sensor, display driver, and vision processing extension libraries `cv_lite` are introduced, and `image_shape` is set to `[240, 320]`, providing standard parameters for the subsequent algorithm processing range.

```Python
import time, os, sys, gc
from machine import Pin
from media.sensor import * # Camera interface 
from media.display import * # Display interface 
from media.media import * # Media manager 
import _thread
import cv_lite                 # cv_lite extension module 
import ulab.numpy as np

# -------------------------------
# Image size [Height, Width] 
# -------------------------------
image_shape = [240, 320]
```

2. The camera sensor is then initialized. The ID, resolution, and high frame rate of 90fps are configured through the `Sensor` object, with a critical call to `set_pixformat(Sensor.RGB888)`. This setting ensures that the sensor outputs images in 24-bit color format, providing raw data input to the color recognition function of `cv_lite`.

```Python
# -------------------------------
# Initialize camera (RGB888 format)
# -------------------------------
sensor = Sensor(id=2, width=320, height=240,fps=90)
sensor.reset()
sensor.set_framesize(width=320, height=240)
sensor.set_pixformat(Sensor.RGB888)  # Set pixel format to RGB888 
```

3. This code segment configures the display output and backlight hardware. The GPIO is controlled through `Pin(25)` to turn on the LCD backlight, and the `Display` module is initialized. The `to_ide=True` is set to allow the processed RGB888 image to be sent back to the virtual display window of the IDE. Finally, the video stream capture of the camera is officially started through `sensor.run()`.

```Python
# --------------------------------------
# Initialize the display module (IDE virtual display mode)
# --------------------------------------
lcd_backlight = Pin(25,Pin.OUT, pull=Pin.PULL_NONE, drive=7)
lcd_backlight.value(1)
Display.init(Display.JD9852, width=320, height=240, to_ide=True, quality=50)

# -------------------------------
# Start the sensor
# -------------------------------
sensor.run()

# -------------------------------
# Start FPS timer
# -------------------------------
clock = time.clock()
```

4. The core algorithm parameters for rectangle detection are defined here. These parameters include `canny_thresh` edge detection dual thresholds, polygon fitting accuracy `approx_epsilon`, minimum area ratio limit, and the `max_angle_cos` used for right angle judgment. These parameters determine the strictness of the program screening for the "standard degree" of rectangles.

```Python
# -------------------------------
# Adjustable parameters
# -------------------------------
canny_thresh1       = 50        # Canny edge detection low threshold
canny_thresh2       = 150       # Canny edge detection high threshold
approx_epsilon      = 0.02      # Polygon approximation accuracy (ratio)
area_min_ratio      = 0.005     # Minimum area ratio (0~1)
max_angle_cos       = 0.57      # Maximum angle cosine (the smaller the value, the closer to a rectangle)
gaussian_blur_size  = 1         # Gaussian blur kernel size (odd)
```

5. In the main loop, the program captures the current color frame through `sensor.snapshot()` and uses `to_numpy_ref()` to obtain the `ndarray` reference of the image in memory. It then calls the `cv_lite.rgb888_find_rectangles()` function, which processes the RGB888 image at the C language low level and returns the detected rectangle coordinates, width, and height information.

```Python
# -------------------------------
# Main loop detection logic
# -------------------------------
while True:
    clock.tick()

    # Capture current frame image 
    img = sensor.snapshot()
    img_np = img.to_numpy_ref()  # Get RGB888 ndarray reference

    # Call underlying rectangle detection function
    rects = cv_lite.rgb888_find_rectangles(
        image_shape, img_np,
        canny_thresh1, canny_thresh2,
        approx_epsilon,
        area_min_ratio,
        max_angle_cos,
        gaussian_blur_size
    )
```

6. This section handles the visualization of detection results and resource reclamation. A loop with a stride of 4 parses the `rects` list and uses `draw_rectangle()` to draw red annotation boxes with BGR color values (255, 0 , 0) on the original image. To prevent memory overflow, the code explicitly deletes image variable references and calls `gc.collect()` to trigger garbage collection.

```python
# Iterate through detected rectangles and draw rectangle frames
for i in range(0, len(rects), 4):
    x = rects[i]
    y = rects[i + 1]
    w = rects[i + 2]
    h = rects[i + 3]
    img.draw_rectangle(x, y, w, h, color=(255, 0, 0), thickness=2)

# Display image
Display.show_image(img)

# Release memory and recycle
del img_np
del img
gc.collect()

# Print current frame rate
print("fps:", clock.fps())
```

7. A complete resource release procedure is provided at the end of the program. Before exiting the operation, the sensor stops working, the display module is deinitialized, and the operating system exit point is enabled to ensure the hardware enters a safe low-power state.

```Python
# -------------------------------
# Release resources on exit 
# -------------------------------
sensor.stop()
Display.deinit()
os.exitpoint(os.EXITPOINT_ENABLE_SLEEP)
time.sleep_ms(100)
```

## 8.11 RGB888 Image Rectangle Detection with Corners

### 8.11.1 Experiment Introduction

This experiment is based on the MicroPython platform and uses the `cv_lite` extension module to implement rectangle detection in grayscale images. Grayscale images are captured in real time by the camera. The Canny edge detection and contour analysis algorithms are used to identify rectangular regions in the image. Rectangle outlines and four corner markers are drawn on the detected rectangles.

### 8.11.2 Program Execution and Download

Locate the file **11_rgb888_find_corners.py** in the [Source Code](https://drive.google.com/drive/folders/1v2sB_MTmlI0OywulR90u4EF6QBqIdRYO?usp=sharing) folder under the same directory as this document. For detailed download steps, refer to [8.3 Program Download](#anther8.3).

### 8.11.3 Program Outcome

After the program runs, the camera captures RGB888 color images at a resolution of 320 x 240 with a high frame rate of 90 fps in real time. The `cv_lite` module performs rectangle detection, drawing white borders and cross markers at the corners on the detected rectangular areas. The processed color images are displayed on the LCD screen and the IDE virtual display interface in real time. The console outputs real-time FPS information.

<img class="common_img" src="../_static/media/chapter_9/section_11/media/image2.png" width="600px"  />

### 8.11.4 Program Analysis

1. The program imports the required module libraries. The `machine` module is used for hardware control. Modules `media.sensor`, `media.display` and `media.media` are used for the camera interface, display interface and media resource management respectively. The `cv_lite` module is a C extension module for image processing. The `ulab.numpy` module provides NumPy-like array operation functionality.

```python
import time, os, sys, gc
from machine import Pin
from media.sensor import *
from media.display import *
from media.media import *
import _thread
import cv_lite
import ulab.numpy as np
```

2. The program defines image resolution parameters. Image height is set to 240 pixels and width to 320 pixels. These values serve as the base dimensions for subsequent camera configuration and image processing.

```python
image_shape = [240, 320]
```

3. The camera sensor is initialized, and a sensor object with ID 2 is created. The output resolution is configured to 320×240 and the frame rate to 90 fps for a higher sampling rate. The sensor is reset via `reset()`, frame size is set with `set_framesize()`, and the pixel format is configured to RGB888 mode using `set_pixformat()`. The camera outputs three-channel 24-bit true-color images.

```python
sensor = Sensor(id=2, width=320, height=240,fps=90)
sensor.reset()
sensor.set_framesize(width=320, height=240)
sensor.set_pixformat(Sensor.RGB888)
```

4. Initialization of the LCD screen backlight control and display module begins by configuring GPIO pin 25 as an output mode and setting it high to turn on the LCD backlight. The display module is then initialized using the JD9852 driver chip with a resolution of 320 x 240. The IDE virtual display function is enabled and JPEG compression quality is set to 50%.

```python
lcd_backlight = Pin(25,Pin.OUT, pull=Pin.PULL_NONE, drive=7)
lcd_backlight.value(1)
Display.init(Display.JD9852, width=320, height=240, to_ide=True, quality=50)
```

5. The camera sensor is started to begin capturing images.

```python
sensor.run()
```

6. The camera gain parameters are configured to adjust image brightness. The program creates a gain object, sets the gain value to 20, and then applies it to the sensor. This helps improve image quality under poor lighting conditions.

```python
gain = k_sensor_gain()
gain.gain[0] = 20
sensor.again(gain)
```

7. A frame rate timer object is created for subsequent FPS statistics and performance monitoring.

```python
clock = time.clock()
```

8. Key Parameters for the Rectangle Detection Algorithm `canny_thresh1` and `canny_thresh2` are the dual thresholds for Canny edge detection, used to identify strong edges and weak edges. `approx_epsilon` controls the contour polygon fitting accuracy. The smaller the value, the more accurate the fitting. `area_min_ratio` sets the minimum area ratio to filter out contours that are too small. `max_angle_cos` is used to determine if an angle is close to 90 degrees. A smaller value indicates a closer approximation to a rectangle. `gaussian_blur_size` sets the Gaussian blur kernel size for noise reduction.

```python
canny_thresh1      = 50
canny_thresh2      = 150
approx_epsilon     = 0.04
area_min_ratio     = 0.001
max_angle_cos      = 0.3
gaussian_blur_size = 5
```

9. The program enters the main loop and starts the processing flow for each image frame. First, it calls `clock.tick()` to record a timestamp for frame rate calculation.

```python
while True:
    clock.tick()
```

10. The program captures a frame of RGB888 color image from the camera and converts it to `NumPy` array format. The `sensor.snapshot()` obtains the image object `to_numpy_ref()` and converts it to an array reference for subsequent passing to the `cv_lite` module for processing.

```python
    img = sensor.snapshot()
    img_np = img.to_numpy_ref()
```

11. The `cv_lite` module is called to invoke the rectangle detection function specifically for RGB888 format. This function accepts image dimensions, an RGB888 image array, and various detection parameters, and returns a list of detected rectangles. Each rectangle is represented by 12 values: the top-left corner coordinates of the rectangle `(x, y)`, width `w`, height `h`, and the coordinates of four corner points from `(c1.x, c1.y)` to `(c4.x, c4.y)`.

```python
    rects = cv_lite.rgb888_find_rectangles_with_corners(
        image_shape, img_np,
        canny_thresh1, canny_thresh2,
        approx_epsilon,
        area_min_ratio,
        max_angle_cos,
        gaussian_blur_size
    )
```

12. The program traverses all detected rectangles and performs visual annotation on the original color image. For each rectangle, it uses `draw_rectangle()` to draw a white rectangle frame with a line width of 2 and uses `draw_cross()` to draw white cross marks at the four corner positions with a size of 5 and a line width of 2.

```python
    for i in range(len(rects)):
        r = rects[i]
        img.draw_rectangle(r[0],r[1], r[2], r[3], color=(255, 255, 255), thickness=2)
        img.draw_cross(r[4],r[5],color=(255,255,255),size=5,thickness=2)
        img.draw_cross(r[6],r[7],color=(255,255,255),size=5,thickness=2)
        img.draw_cross(r[8],r[9],color=(255,255,255),size=5,thickness=2)
        img.draw_cross(r[10],r[11],color=(255,255,255),size=5,thickness=2)
```

13. The processed color image is displayed on the screen and the IDE interface. Garbage collection is executed to release memory, and the current frame rate information is printed to the console.

```python
    Display.show_image(img)
    gc.collect()
    print("fps:", clock.fps())
```

14. The following is resource cleanup code when program exits. The code stops camera acquisition, closes the display module, enables the sleep exit point, and delays 100 milliseconds to ensure proper release of hardware resources.

```python
sensor.stop()
Display.deinit()
os.exitpoint(os.EXITPOINT_ENABLE_SLEEP)
time.sleep_ms(100)
```

## 8.12 Grayscale Image Edge Detection

### 8.12.1 Experiment Introduction

This experiment acquires `Sensor.GRAYSCALE` grayscale images by configuring the camera sensor and uses the `cv_lite.grayscale_find_edges` function to perform dual-threshold Canny edge detection on the images. The focus of the experiment is to demonstrate the interaction between the underlying acceleration module and the `ulab.numpy` data structure, extracting complex geometric edges from the background and providing real-time feedback on the IDE virtual display and the LCD screen.

### 8.12.2 Program Execution and Download

Locate the file **12_grayscale_find_edges.py** in the [Source Code](https://drive.google.com/drive/folders/1v2sB_MTmlI0OywulR90u4EF6QBqIdRYO?usp=sharing) folder under the same directory as this document. For detailed download steps, refer to [8.3 Program Download](#anther8.3).

### 8.12.3 Program Outcome

After the program runs, the IDE virtual display window no longer shows the original photo-realistic image but instead presents an edge extraction effect with a black background and white lines. Object contours and texture boundaries in the image are clearly outlined as white lines, while flat areas remain black.

<img class="common_img" src="../_static/media/chapter_9/section_12/media/image1.png" width="600px"  />

### 8.12.4 Program Analysis

1. The program imports various library files required for its operation. The `machine` is used for hardware GPIO control. The `media` series modules handle the multimedia input and output architecture. The `cv_lite` module is the core of this experiment, providing an optimized edge detection algorithm interface. The `ulab.numpy` module offers efficient matrix operation support.

```Python
import time, os, sys, gc
from machine import Pin
from media.sensor import * # Camera interface 
from media.display import * # Display interface 
from media.media import * # Media manager 
import _thread
import cv_lite               # cv_lite Extension module (includes edge detection)
import ulab.numpy as np      # NumPy-like ndarray for MicroPython
```

2. Image dimensions are configured and the camera sensor is initialized.  The `image_shape` is defined as 240×320 (height × width). The sensor is then initialized via the `Sensor` class with the pixel format set to `Sensor.GRAYSCALE`. Since Canny edge detection is typically performed on single-channel grayscale images, this approach significantly reduces computational overhead and improves processing speed.

```Python
# Image size setting 
# -------------------------------
image_shape = [240, 320]  # Height x Width 

# -------------------------------
# Initialize camera
# -------------------------------
sensor = Sensor(id=2, width=320, height=240,fps=90)
sensor.reset()
sensor.set_framesize(width=320, height=240)
sensor.set_pixformat(Sensor.GRAYSCALE)
```

3. The display module and media manager are configured. The LCD backlight is controlled via pin 25, and `Display.init` is called to initialize the display system. The `to_ide=True` enables the processed image stream to be pushed to the virtual display in the development environment for preview, while `quality=50` balances transmission bandwidth and image clarity.

```Python
# --------------------------------------
# Initialize display module (IDE virtual display mode)
# --------------------------------------
lcd_backlight = Pin(25,Pin.OUT, pull=Pin.PULL_NONE, drive=7)
lcd_backlight.value(1)
Display.init(Display.JD9852, width=320, height=240, to_ide=True, quality=50)
# -------------------------------
# Initialize media resource manager
# -------------------------------

sensor.run()
```

4. The program sets the core parameters of edge detection and starts the timer. The parameter `threshold1` is the low threshold, `threshold2` is the high threshold. These two parameters determine the sensitivity of the Canny algorithm to edge intensity. The `time.clock()` is used for subsequent calculation of frames processed per second to evaluate algorithm performance.

```Python
# -------------------------------
# Start FPS timer
# -------------------------------
clock = time.clock()

# -------------------------------
# Canny edge detection thresholds
# -------------------------------
threshold1 = 30  # Lower threshold 
threshold2 = 80  # Upper threshold 
```

5. The program enters the main loop to capture images and perform edge detection. The current frame is obtained through `sensor.snapshot()`, and the ndarray reference of the image is acquired using `to_numpy_ref()`. Then `cv_lite.grayscale_find_edges` is called to identify pixel gradients in the image based on the set threshold and return a new ndarray containing edge information.

```Python
while True:
    clock.tick()
    lcd_backlight = Pin(25,Pin.OUT, pull=Pin.PULL_NONE, drive=7)
    lcd_backlight.value(1)
    # Capture a frame
    img = sensor.snapshot()
    img_np = img.to_numpy_ref()  # Get ndarray reference

    # Perform edge detection
    # Returns grayscale edge image ndarray
    edge_np = cv_lite.grayscale_find_edges(
        image_shape, img_np, threshold1, threshold2)
```

6. Detection results are packaged and the display is updated. The processed `edge_np` data is re-encapsulated into a system-recognizable image object `img_out` using `image.Image`. The edge image is rendered via `Display.show_image`. Finally, `gc.collect()` is invoked for garbage collection to prevent memory overflow, and the current FPS is printed.

```Python
    # Wrap edge image for display 
    img_out = image.Image(image_shape[1], image_shape[0], image.GRAYSCALE,
                          alloc=image.ALLOC_REF, data=edge_np)

    # Show edge image 
    Display.show_image(img_out)

    # Clean up memory and print FPS
    gc.collect()
    print("edges:", clock.fps())
```

7. Resources are released upon program termination. Camera acquisition is stopped, the display module is deinitialized, and a system sleep point is enabled. This ensures proper shutdown and release of hardware resources to avoid interference with subsequent program execution.

```Python
# Program exit and resource release
sensor.stop()
Display.deinit()
os.exitpoint(os.EXITPOINT_ENABLE_SLEEP)
time.sleep_ms(100)
```

## 8.13 RGB888 Image Edge Detection

### 8.13.1 Experiment Introduction

The experiment realizes real-time edge extraction of RGB888 format images by calling the `cv_lite` library. The experiment used the camera sensor to capture the original RGB888 image, passed its memory reference to the edge detection operator, and quickly identified the contour and boundary information in the image through high and low threshold filtering of the Canny algorithm.

### 8.13.2 Program Execution and Download

Locate the file **13_rgb888_find_edges.py** in the [Source Code](https://drive.google.com/drive/folders/1v2sB_MTmlI0OywulR90u4EF6QBqIdRYO?usp=sharing) folder under the same directory as this document. For detailed download steps, refer to [8.3 Program Download](#anther8.3).

### 8.13.3 Program Outcome

After starting the program, the IDE virtual display window and LCD screen provide real-time feedback of the edge-detected processed image. The originally colored camera image is converted into a grayscale image with a black background and white lines. The edges, contours, and fine textures of objects in the image are displayed as highlighted white lines, while flat color areas appear black. As the object captured by the camera moves or lighting changes, the white contours accurately follow in real time.

<img class="common_img" src="../_static/media/chapter_9/section_13/media/image1.png" width="600px"  />

### 8.13.4 Program Analysis

1. The key library files required for importing the program. `machine` provides hardware pin control. `media` library handles camera capture and image display. `cv_lite` is a core vision processing extension module responsible for executing the underlying Canny edge detection algorithm. `ulab.numpy` is used for efficient memory data handling of images.

```Python
import time, os, sys, gc
from machine import Pin
from media.sensor import * # Import camera interface 
from media.display import * # Import display interface 
from media.media import * # Import media resource manager 
import _thread
import cv_lite                # Import cv_lite extension module 
import ulab.numpy as np       # MicroPython-like NumPy library
```

2. The image resolution is set and the camera sensor is initialized. The image width and height are first defined as 320 x 240. The sensor is then reset and its pixel format is configured as `Sensor.RGB888`. Although edge detection ultimately produces a grayscale result, input from the RGB888 format allows direct processing of high color bit-depth raw data.

```Python
# -------------------------------
# Image Size Settings 
image_shape = [240, 320]
# -------------------------------
sensor = Sensor(id=2, width=320, height=240,fps=90)
sensor.reset()
sensor.set_framesize(width=320, height=240)
sensor.set_pixformat(Sensor.RGB888)  # Set pixel format to RGB888 
```

3. System display output is initialized. The LCD backlight is turned on via Pin object control on pin 25, and the `Display` module is initialized to the virtual display mode for streaming to the IDE. This allows directly viewing the processed edge detection renderings within the development environment.

```Python
# --------------------------------------
# Initialize display module (IDE virtual display mode)
# --------------------------------------
lcd_backlight = Pin(25,Pin.OUT, pull=Pin.PULL_NONE, drive=7)
lcd_backlight.value(1)
Display.init(Display.JD9852, width=320, height=240, to_ide=True, quality=50)
```

4. The program activates the sensor and configures the thresholds for edge detection. `threshold1` (low threshold) and `threshold2` (high threshold) are defined. These two parameters determine the sensitivity of the Canny algorithm for edge detection, filtering out minor noise while preserving strong object contours.

```Python
# -------------------------------
# Initialize media manager
# -------------------------------

sensor.run()

# -------------------------------
# Start FPS timer
# -------------------------------
clock = time.clock()

# -------------------------------
# Edge detection parameters
# -------------------------------
threshold1 = 50   # Lower threshold for Canny
threshold2 = 80   # Higher threshold for Canny
```

5. In the main loop, the program captures an image frame via `sensor.snapshot()` and uses `to_numpy_ref()` to obtain its ndarray reference. It then calls `cv_lite.rgb888_find_edges`, which processes the RGB image into a grayscale matrix `edge_np` containing edge contours at the low level.

```Python
while True:
    clock.tick()

    # Capture a frame 
    img = sensor.snapshot()
    img_np = img.to_numpy_ref()  # Get RGB888 ndarray reference

    # Call the edge detection function of cv_lite extension, and return grayscale edge map ndarray
    edge_np = cv_lite.rgb888_find_edges(image_shape, img_np, threshold1, threshold2)
```

6. The image object is constructed and the result is displayed. The generated `edge_np` data is wrapped into a system-recognizable `GRAYSCALE` image object using `image.Image`. The image object is output to the screen through `Display.show_image()`, and memory is released with `gc.collect()` to ensure system stability under high frame rate operation.

```Python
    # Construct grayscale image object for display
    img_out = image.Image(image_shape[1], image_shape[0], image.GRAYSCALE, alloc=image.ALLOC_REF, data=edge_np)

    # Display edge detection result
    Display.show_image(img_out)

    # Garbage collection 
    gc.collect()

    # Print FPS
    print("edges:", clock.fps())
```

7. The program performs a graceful exit and resource cleanup. When the main loop stops, it explicitly closes the sensor and display systems and uses `os.exitpoint` to ensure the CPU enters the correct low-power suspend state, completely releasing occupied system resources.

```Python
# -------------------------------
# Release resources on exit
# -------------------------------
sensor.stop()
Display.deinit()
os.exitpoint(os.EXITPOINT_ENABLE_SLEEP)
time.sleep_ms(100)
```

## 8.14 Grayscale Image Binarization Threshold

### 8.14.1 Experiment Introduction

This experiment acquires grayscale images in `Sensor.GRAYSCALE` format using a camera and performs pixel-level processing with an underlying optimized `cv_lite.grayscale_threshold_binary` function. The binarization algorithm divides the image into black and white parts using a preset threshold: pixels with grayscale values greater than the threshold are set to the maximum value, while the rest are set to the minimum value.

### 8.14.2 Program Execution and Download

Locate the file **14_grayscale_threshold_binary.py** in the [Source Code](https://drive.google.com/drive/folders/1v2sB_MTmlI0OywulR90u4EF6QBqIdRYO?usp=sharing) folder under the same directory as this document. For detailed download steps, refer to [8.3 Program Download](#anther8.3).

### 8.14.3 Program Outcome

After the program runs, the virtual display window of the IDE and the LCD screen will show a pure black and white high-contrast image. Objects originally with gray levels will become white blocks or black shadows according to light intensity. Background interference is largely filtered, and the contour features of objects become extremely clear. The impact of different lighting on the binarization effect can be observed through the real-time image.

<img class="common_img" src="../_static/media/chapter_9/section_14/media/image1.png" width="600px"  />

### 8.14.4 Program Analysis

1. The program imports the key modules required for the experimental environment. `machine` provides hardware pin operations. `media` related library handles streaming processing of multimedia sensors. `cv_lite` is a vision algorithm extension library specifically optimized for embedded systems. `ulab.numpy` provides an efficient matrix storage and computation interface for carrying image data.

```Python
import time, os, sys, gc
from machine import Pin
from media.sensor import * # Camera interface 
from media.display import * # Display interface 
from media.media import * # Media manager 
import _thread
import cv_lite               # cv_lite extension module (including binarization interface)
import ulab.numpy as np      # MicroPython's NumPy-like library
```

2. The code sets the image resolution and initializes the camera sensor. `image_shape` is defined as `[240, 320]` (height × width). The sensor is then reset, the frame size is configured, and the pixel format is explicitly specified as `Sensor.GRAYSCALE` to directly obtain single-channel grayscale data for subsequent processing.

```Python
# -------------------------------
# Image resolution 
# -------------------------------
image_shape = [240, 320]  # Height x Width 

# -------------------------------
# Initialize camera (grayscale)
# -------------------------------
sensor = Sensor(id=2, width=320, height=240,fps=90)
sensor.reset()
sensor.set_framesize(width=320, height=240)
sensor.set_pixformat(Sensor.GRAYSCALE)  # Grayscale format 
```

3. The program initializes the display system and media manager. It enables the LCD backlight through `Pin(25)` and configures `Display.init` to redirect image output to the IDE virtual display. After configuration, it invokes `sensor.run()` to start the camera real-time data stream capture.

```Python
# -------------------------------
# Initialize display (IDE virtual display) 
# ------------------------------
# If the image output device is an LCD screen, turn on the screen backlight before displaying
lcd_backlight = Pin(25,Pin.OUT, pull=Pin.PULL_NONE, drive=7)
lcd_backlight.value(1)
Display.init(Display.JD9852, width=320, height=image_shape[0],
             to_ide=True, quality=50)

# -------------------------------
# Initialize media manager 
# -------------------------------

sensor.run()
```

4. The code sets the key parameters for the binarization algorithm and starts performance counting. `thresh` is the set brightness threshold (0-255). `maxval` is the target value for satisfied conditions (255 represents pure white). The timer is started via `time.clock()` to monitor the number of image frames processed per second in real time within the main loop.

```Python
# -------------------------------
# Start FPS timer 
# -------------------------------
clock = time.clock()

# -------------------------------
# Binary threshold parameters 
# -------------------------------
thresh = 100   # Threshold value 
maxval = 255   # Max value for white pixels after binarization
```

5. The loop processing phase begins. In the main loop, images are captured via `sensor.snapshot()` and mapped to a numpy matrix reference by calling `to_numpy_ref()`. The core function `cv_lite.grayscale_threshold_binary` then evaluates each pixel in `img_np` based on the `thresh` parameter, generating the processed binary matrix `binary_np`.

```Python
while True:
    clock.tick()

    # Capture a frame 
    img = sensor.snapshot()
    img_np = img.to_numpy_ref()  # Get ndarray reference 

    # Call cv_lite extension for binarization processing
    # Returns binary image ndarray / Returns binary image ndarray
    binary_np = cv_lite.grayscale_threshold_binary(image_shape, img_np, thresh, maxval)
```

6. This code is used for image display and system maintenance. The processed matrix data is packaged back into an image object using `image.Image` to enable `Display.show_image` to correctly identify and render it. Finally, garbage collection is performed through `gc.collect()` to maintain memory stability, and the current FPS value is output in the terminal.

```Python
    #  Wrap ndarray as grayscale image for display
    img_out = image.Image(image_shape[1], image_shape[0], image.GRAYSCALE,
                          alloc=image.ALLOC_REF, data=binary_np)

    #   Show binary image
    Display.show_image(img_out)

    #   Garbage collect and print FPS
    gc.collect()
    print("binary:", clock.fps())
```

7. Resources are released. Prior to program exit, sensor operation is stopped and the display interface is deinitialized sequentially. A system sleep point is enabled to ensure proper unloading of underlying hardware drivers.

```Python
# -------------------------------
# Release resources on exit 
# -------------------------------
sensor.stop()
Display.deinit()
os.exitpoint(os.EXITPOINT_ENABLE_SLEEP)
time.sleep_ms(100)
```

## 8.15 RGB888 Image Binarization Threshold

### 8.15.1 Experiment Introduction

This experiment demonstrates capturing an RGB888 image with high color bit depth through a camera and performing hardware accelerated processing using the underlying optimized `cv_lite.rgb888_threshold_binary` function. The algorithm compares the luminance information of the RGB888 image with a preset threshold and classifies each pixel into a pure black (0) or pure white (255) state.

### 8.15.2 Program Execution and Download

Locate the file **15_rgb888_threshold_binary.py** in the [Source Code](https://drive.google.com/drive/folders/1v2sB_MTmlI0OywulR90u4EF6QBqIdRYO?usp=sharing) folder under the same directory as this document. For detailed download steps, refer to [8.3 Program Download](#anther8.3).

### 8.15.3 Program Outcome

After the program runs, a pure black and white world is presented on the IDE virtual display and the LCD screen. Originally colored objects have their color information filtered out based on brightness levels, retaining only shape outlines. Areas with brightness above 120 are displayed in white, while areas below that value appear in black.

<img class="common_img" src="../_static/media/chapter_9/section_15/media/image1.png" width="600px"  />

### 8.15.4 Program Analysis

1. The program imports the required underlying hardware driver libraries and algorithm extension modules. `machine` is used for GPIO pin control. `media` related modules handle camera capture and display output. `cv_lite` is the core algorithm acceleration library. `ulab.numpy` provides high-performance array operations similar to NumPy for storing and transmitting image data.

```Python
import time, os, sys, gc
from machine import Pin
from media.sensor import * # Camera interface 
from media.display import * # Display interface 
from media.media import * # Media manager 
import _thread
import cv_lite                 # cv_lite extension with binary threshold
import ulab.numpy as np
```

2. The initialization parameters of the camera sensor are configured. First, the physical size of the image is defined as 240 x 320. Then, through the `Sensor` class, the camera is reset and the frame rate is set. The pixel format is specified as `Sensor.RGB888` to ensure that the system obtains the most complete color raw image data.

```Python
# -------------------------------
# Image size settings 
# -------------------------------
image_shape = [240, 320]
# -------------------------------
sensor = Sensor(id=2, width=320, height=240,fps=90)
sensor.reset()
sensor.set_framesize(width=320, height=240)
sensor.set_pixformat(Sensor.RGB888)  # Set pixel format to RGB888 
```

3. The code involves initialization of system display module and backlight control. The LCD backlight is turned on via pin 25, and the `Display` module is configured to operate in IDE virtual display mode. Processed binarized images can be transmitted in real time over the data link to the screen of the development environment for debugging and observation.

```Python
# --------------------------------------
# IDE virtual display mode (IDE virtual mode)
# --------------------------------------
lcd_backlight = Pin(25,Pin.OUT, pull=Pin.PULL_NONE, drive=7)
lcd_backlight.value(1)
Display.init(Display.JD9852, width=320, height=240, to_ide=True, quality=50)
```

4. Logical thresholds for the binarization algorithm are set and system resources are activated. Camera capture streaming is started via `sensor.run()`. `thresh` (120) is defined as the criterion for brightness level segmentation, and `maxval` (255) serves as the pixel fill value for white regions after binarization.

```Python
# -------------------------------
# Init media manager
# -------------------------------

sensor.run()

# ================================
# Start FPS timer 
# ================================
clock = time.clock()

# ================================
# Binary threshold parameters 
# ================================
thresh = 120    # Threshold value 
maxval = 255    # Maximum value (white) 
```

5. In the main loop, the program performs image capture and algorithm processing. It uses `sensor.snapshot()` to obtain the current frame and map it to a numpy matrix using `to_numpy_ref()`. Then the `cv_lite.rgb888_threshold_binary` function is called to extract brightness and perform binarization on the color data at the lower layer, returning the processed grayscale matrix `binary_np`.

```Python
while True:
    clock.tick()

    # Capture a frame 
    img = sensor.snapshot()
    img_np = img.to_numpy_ref()

    # Call binary threshold function (returns ndarray)
    binary_np = cv_lite.rgb888_threshold_binary(image_shape, img_np, thresh, maxval)
```

6. The processing results are packaged and output for display. The binarized matrix data is reconstructed into a grayscale image object using `image.Image` and the result is displayed through `Display.show_image`. At the end of the loop, `gc.collect()` is called to clean up memory in time and the current frame rate performance data is printed.

```Python
    # Construct grayscale image for display 
    img_out = image.Image(image_shape[1], image_shape[0], image.GRAYSCALE,
                          alloc=image.ALLOC_REF, data=binary_np)

    # Show image
    Display.show_image(img_out)

    # Garbage collect and print FPS
    gc.collect()
    print("binary:", clock.fps())
```

7. Resources are released with safe exit of the program. When the script stops running, the camera and display interface are closed in sequence. And the program sets the system exit point to enter the low-power mode, ensuring that the hardware is in the correct initial state before the next run.

```Python
# ================================
# Release resources 
# ================================
sensor.stop()
Display.deinit()
os.exitpoint(os.EXITPOINT_ENABLE_SLEEP)
time.sleep_ms(100)
```

## 8.16 RGB888 Image Exposure Adjustment

### 8.16.1 Experiment Introduction

This experiment implements dynamic brightness adjustment for RGB888 format images. Hardware-level analog gain configuration is first performed through the `Sensor` driver, then linear scaling of image pixel values is applied at the software level using the `cv_lite.rgb888_adjust_exposure` function with a multiplication factor.

### 8.16.2 Program Execution and Download

Locate the file **16_rgb888_adjust_exposure.py** in the [Source Code](https://drive.google.com/drive/folders/1v2sB_MTmlI0OywulR90u4EF6QBqIdRYO?usp=sharing) folder under the same directory as this document. For detailed download steps, refer to [8.3 Program Download](#anther8.3).

### 8.16.3 Program Outcome

After the program runs, the IDE virtual monitor and LCD screen display a real-time image with brightness compensation. When `exposure_gain` is set to 2.5, the outlines and details of objects that were originally dim become clear and bright even in low-light environments. If the gain factor is adjusted below 1.0, the image becomes correspondingly darker to prevent overexposure in bright areas. The console continuously updates the current FPS, demonstrating the smoothness of real-time pixel-level brightness processing in high bit-depth RGB888 mode.

<img class="common_img" src="../_static/media/chapter_9/section_16/media/image1.png" width="600px"  />

### 8.16.4 Program Analysis

1. The program imports the system and multimedia libraries required for the experiment. The `machine` library is used for GPIO control to enable the screen backlight. The sub-modules related to `media` are responsible for camera data stream, display interface, and media memory management. The `cv_lite` is a core extension module for high-performance image processing. The `ulab.numpy` provides an efficient matrix data container for passing underlying image data at the Python level.

```Python
import time, os, sys, gc
from machine import Pin
from media.sensor import * # Camera interface 
from media.display import * # Display interface 
from media.media import * # Media manager
import _thread
import cv_lite               # AI CV extension module (including exposure adjustment interface)
import ulab.numpy as np      # ulab array library (for image data processing)
```

2. The camera sensor is initialized and acquisition parameters are configured. The program sets the image resolution to 320 x 240, resets the hardware state through `sensor.reset()`, and specifies the pixel format as `Sensor.RGB888`. In this mode, each pixel occupies 3 bytes, providing rich color information and a better data foundation for subsequent digital gain adjustment.

```Python
# -------------------------------
# Image size settings 
# -------------------------------
image_shape = [240, 320]

# -------------------------------
# Initialize camera 
# -------------------------------
sensor = Sensor(id=2, width=320, height=240,fps=90)
sensor.reset()
sensor.set_framesize(width=320, height=240)
sensor.set_pixformat(Sensor.RGB888)
```

3. Display output and backlight control are configured. A high level is output via `Pin(25)` to drive the LCD backlight, followed by initialization of the `Display` module. With `to_ide=True` configured, processed images are streamed in real time to the virtual display window of the development environment, enabling real-time observation of brightness adjustment effects.

```Python
# -------------------------------
# Initialize display（IDE virtual display output） 
# -------------------------------
#If the image output device is an LCD screen, turn on the screen backlight before displaying
lcd_backlight = Pin(25,Pin.OUT, pull=Pin.PULL_NONE, drive=7)
lcd_backlight.value(1)
Display.init(Display.JD9852, width=320, height=240, to_ide=True, quality=50)
```

4. The hardware analog gain of the sensor is configured. The program uses the `k_sensor_gain()` structure to define gain parameters, sets the gain value of channel 0 to 20, and applies it to the photosensitive component through `sensor.again(gain)`. This is a hardware-level front-end amplification that can boost weak photoelectric signals before digitization.

```Python
# -------------------------------
# Initialize media manager and start camera 
# -------------------------------

sensor.run()

# -------------------------------
# Set sensor analog gain (optional) 
# -------------------------------
gain = k_sensor_gain()
gain.gain[0] = 20            # Set gain for channel 0 
sensor.again(gain)           # Apply analog gain 
# -------------------------------
# Start FPS timer 
# -------------------------------
clock = time.clock()
```

5. The exposure gain factor at the software level is set and the main loop is entered. The `exposure_gain` is defined as 2.5, indicating a linear enhancement of collected pixel values by a factor of 2.5. In the loop, an image is captured using `sensor.snapshot()`, and the ndarray reference of the RGB image in memory is obtained using `to_numpy_ref()` to prepare for passing to the `cv_lite` module.

```Python
# -------------------------------
# Exposure gain factor (<1 reduces brightness, >1 increases brightness) 
# -------------------------------
exposure_gain = 2.5          # Recommended range: 0.2~3.0; 1.0 means no gain 

# -------------------------------
# Main loop 
# -------------------------------
while True:
    clock.tick()  # Start timing 

    # Capture a frame 
    img = sensor.snapshot()
    img_np = img.to_numpy_ref()  # Get RGB888 image data reference 
```

6. Digital exposure adjustment and result display are performed. The `cv_lite.rgb888_adjust_exposure` function processes the image matrix and returns `exposed_np`. Next, `image.Image` wraps the processed data back into an image object and outputs it through `Display.show_image`. Finally, `gc.collect()` reclaims memory fragments and prints the real-time frame rate.

```Python
    # Call cv_lite module to adjust exposure 
    exposed_np = cv_lite.rgb888_adjust_exposure(image_shape, img_np, exposure_gain)

    # Wrap image for display 
    img_out = image.Image(320, 240, image.RGB888,
                          alloc=image.ALLOC_REF, data=exposed_np)

    # Show image 
    Display.show_image(img_out)

    # Clean up memory and output frame rate 
    gc.collect()
    print("adjust exposure:", clock.fps())
```

7. Resources are released and the system is cleanup. When the program finishes or exits, it stops sensor acquisition and deinitializes the display module. The `os.exitpoint` ensures the system enters a safe standby state to prevent memory leaks or hardware occupation.

```Python
# -------------------------------
# Release resources 
# -------------------------------
sensor.stop()
Display.deinit()
os.exitpoint(os.EXITPOINT_ENABLE_SLEEP)
time.sleep_ms(100)
```

## 8.17 RGB888 Image Fast Exposure Adjustment

### 8.17.1 Experiment Introduction

This experiment captures RGB888 image data with high color depth using a camera sensor and leverages the `cv_lite.rgb888_adjust_exposure_fast` hardware acceleration interface to achieve real-time adjustment of image brightness. By changing the exposure gain factor, the program simulates the effect of exposure enhancement or reduction at the software level, thereby optimizing the visual quality of the frame under unfavorable lighting conditions.

### 8.17.2 Program Execution and Download

Locate the file **17_rgb888_adjust_exposure_fast.py** in the [Source Code](https://drive.google.com/drive/folders/1v2sB_MTmlI0OywulR90u4EF6QBqIdRYO?usp=sharing) folder under the same directory as this document. For detailed download steps, refer to [8.3 Program Download](#anther8.3).

### 8.17.3 Program Outcome

After the program runs, the IDE virtual display and LCD screen will show the real-time adjusted image. When `exposure_gain` is set to 2.5, the image brightness significantly increases, making object details in originally dim scenes clearer. If the factor is adjusted below 1.0, the image will dim correspondingly.

<img class="common_img" src="../_static/media/chapter_9/section_17/media/image1.png" width="600px"  />

### 8.17.4 Program Analysis

1. The program imports the required key modules. The module `machine` is used to control the hardware pins to enable the backlight. The `media` related submodules provide standard interfaces for the camera sensor and display system. The `cv_lite` is the core of this experiment and provides accelerated APIs for fast exposure adjustment. The `ulab.numpy` is used to efficiently manage image memory data in array format.

```Python
import time, os, sys, gc
from machine import Pin
from media.sensor import * # Camera interface
from media.display import * # Display interface
from media.media import * # Media manager
import _thread
import cv_lite               # cv_lite extension
import ulab.numpy as np      # NumPy-like ndarray for MicroPython
```

2. The camera sensor and configure acquisition parameters are initialized. The image resolution is defined as 320 × 240. The hardware state is reset via `sensor.reset()`, and the pixel format is set to `Sensor.RGB888`. This format retains complete color channel information and delivers higher data precision for subsequent luminance gain calculations.

```Python
# -------------------------------
# Image size setting 
# -------------------------------
image_shape = [240, 320]

# -------------------------------
# Initialize camera 
# -------------------------------
sensor = Sensor(id=2, width=320, height=240,fps=90)
sensor.reset()
sensor.set_framesize(width=320, height=240)
sensor.set_pixformat(Sensor.RGB888)  # Set pixel format to RGB888 
```

3. Display output and backlight driver undergo corresponding configuration. Pin 25 is pulled high to activate the LCD backlight, and `Display.init` is called to initialize the display module. The `to_ide` parameter is set to `True` to enable real-time preview of exposure-adjusted images in the virtual IDE window on the PC side.

```Python
# --------------------------------------
# Initialize display module (IDE virtual display mode)
# --------------------------------------
lcd_backlight = Pin(25,Pin.OUT, pull=Pin.PULL_NONE, drive=7)
lcd_backlight.value(1)
Display.init(Display.JD9852, width=320, height=240, to_ide=True, quality=50)
```

4. The program activates the sensor and sets the gain coefficient for exposure adjustment. The `exposure_gain` is set to 2.5, representing a pixel brightness amplification factor of 2.5 times the original. The `time.clock()` is used to create a timer object to help count the algorithm execution efficiency in the main loop.

```Python
# -------------------------------
# Initialize media manager 
# -------------------------------

sensor.run()

# -------------------------------
# Start FPS timer 
# -------------------------------
clock = time.clock()

# -------------------------------
# Exposure gain parameter 
# exposure_gain: exposure gain factor, recommended range 0.2 ~ 3.0
# Less than 1.0 reduces exposure (darker), greater than 1.0 enhances exposure (brighter)
# exposure_gain < 1.0: darker, > 1.0: brighter
# -------------------------------
exposure_gain = 2.5  # Example: brighten image by 1.5x 
```

5. The program enters the main loop to perform image capture and processing. It retrieves the current frame via `sensor.snapshot()` and obtains an ndarray reference to the image data using `to_numpy_ref()`. Then the `cv_lite.rgb888_adjust_exposure_fast()` function is called to quickly scale each pixel value at a low level according to the preset `exposure_gain`.

```Python
while True:
    clock.tick()  # Start timing 

    # Capture a frame 
    img = sensor.snapshot()
    img_np = img.to_numpy_ref()  # Get RGB888 image reference 

    # Apply exposure gain using cv_lite 
    exposed_np = cv_lite.rgb888_adjust_exposure_fast(
        image_shape,
        img_np,
        exposure_gain
    )
```

6. Packaged processed images are delivered with display feedback. The processed matrix data is re-encapsulated via `image.Image`, and the adjusted frames are rendered through `Display.show_image`. For stable memory management, `gc.collect()` is invoked manually at the end of each loop for resource reclamation, while the current FPS value is printed to the console.

```Python
    # Construct image for display 
    img_out = image.Image(320, 240, image.RGB888,
                          alloc=image.ALLOC_REF, data=exposed_np)

    # Display image 
    Display.show_image(img_out)

    # Collect garbage and show FPS
    gc.collect()
    print("adjust exposure:", clock.fps())
```

7. Program exit and hardware resource release are executed upon termination. The camera operation is explicitly halted and the display module deinitialized at the end of experiments to guarantee proper reset of GPIO pins and media memory. Script execution is safely terminated via `os.exitpoint`.

```Python
# -------------------------------
# Program exit and resource cleanup 
# -------------------------------
sensor.stop()
Display.deinit()
os.exitpoint(os.EXITPOINT_ENABLE_SLEEP)
time.sleep_ms(100)
```

## 8.18 RGB888 Quick Gray‑World White Balance

### 8.18.1 Experiment Introduction

This experiment uses the `cv_lite` extension module to perform real-time Gray World fast white balance correction on RGB888 raw images captured by the sensor.

### 8.18.2 Program Execution and Download

Locate the file **18_rgb888_white_balance_gray_world_fast.py** in the [Source Code](https://drive.google.com/drive/folders/1v2sB_MTmlI0OywulR90u4EF6QBqIdRYO?usp=sharing) folder under the same directory as this document. For detailed download steps, refer to [8.3 Program Download](#anther8.3).

### 8.18.3 Program Outcome

Even under light sources with different color temperatures such as warm yellow tones or cool blue tones, the system leverages underlying hardware acceleration to quickly eliminate color cast, restoring white objects to true visual white while maintaining an extremely high real-time frame refresh rate.

<img class="common_img" src="../_static/media/chapter_9/section_19/media/image1.png" width="600px"  />

### 8.18.4 Program Analysis

1. First, prepare the system runtime environment and import the necessary low-level control modules. Among them, `machine.Pin` is used for hardware pin control, the `media` series modules manage the multimedia link between sensors and displays, `cv_lite` is the core image processing C extension library, and `ulab.numpy` provides high-performance numerical array support similar to NumPy for processing image data buffers.

```Python
import time, os, sys, gc
from machine import Pin
from media.sensor import * # Camera interface 
from media.display import * # Display interface 
from media.media import * # Media manager 
import _thread
import cv_lite               # cv_lite image processing extension module 

import ulab.numpy as np      # ulab array module
```

2. The hardware configuration and startup of the camera is then completed. The program defines the image resolution as 320 × 240, initializes the camera with ID 2 through the `Sensor` object, and sets its pixel format to `Sensor.RGB888`. This step is critical because the subsequent `cv_lite` white balance function needs to directly operate on the raw data of this 24-bit true color format.

```Python
# -------------------------------
# Image size settings 
# -------------------------------
image_shape = [240, 320]
# -------------------------------
sensor = Sensor(id=2, width=320, height=240,fps=90)
sensor.reset()
sensor.set_framesize(width=320, height=240)
sensor.set_pixformat(Sensor.RGB888)  # Set pixel format to RGB888 
```

3. Then the program initializes the display terminal and turns on the screen backlight. It enables the LCD backlight through `Pin(25)` and calls `Display.init` to initialize the JD9852 display driver. The `to_ide=True` mode is enabled here, allowing the processed image to be transmitted back to the IDE in the development environment for monitoring through the virtual display channel in real time.

```Python
# --------------------------------------
# Initialize display (IDE virtual mode)
# --------------------------------------
lcd_backlight = Pin(25,Pin.OUT, pull=Pin.PULL_NONE, drive=7)
lcd_backlight.value(1)
Display.init(Display.JD9852, width=320, height=240, to_ide=True, quality=50)

sensor.run()

# -------------------------------
# Start FPS timer
# -------------------------------
clock = time.clock()
```

4. After entering the main loop, the program performs image capture and algorithm processing. `sensor.snapshot()` acquires the current frame and `to_numpy_ref()`is used to extract the memory reference of the image. The key step is calling the `cv_lite.rgb888_white_balance_gray_world_fast` function, which directly iterates over the NumPy array at the C language level to complete the gray world gain calculation. The processed data is then wrapped by `image.Image`, rendered by `Display.show_image`, and the FPS frame rate is printed in real time.

```Python
# -------------------------------
# Main loop 
# -------------------------------
while True:
    clock.tick()  # Record the start time of the current frame 

    # Capture a frame 
    img = sensor.snapshot()
    img_np = img.to_numpy_ref()  # Get RGB888 image reference 

    # Use cv_lite for accelerated gray-world white balance processing
    # Apply fast gray world white balance
    balanced_np = cv_lite.rgb888_white_balance_gray_world_fast(image_shape, img_np)

    # Wrap image for display 
    img_out = image.Image(image_shape[1], image_shape[0], image.RGB888,alloc=image.ALLOC_REF, data=balanced_np)

    # Show image 
    Display.show_image(img_out)

    # Reclaim memory and print frame rate 
    gc.collect()
    print("gray world wb fast:", clock.fps())
```

5. Finally, resources are safely released. When the program stops running such as due to manual stop, the system executes sensor.stop() to close the video stream. Display.deinit() is used to unload the display driver and os.exitpoint ensures that the hardware resources occupied by the media framework are properly reclaimed by the operating system to prevent resource conflicts on the next startup.

```Python
# -------------------------------
# Program exit and resource release 
# -------------------------------
sensor.stop()
Display.deinit()
os.exitpoint(os.EXITPOINT_ENABLE_SLEEP)
time.sleep_ms(100)
```

## 8.19 RGB888 Image Gray-World White Balance with Adjustable Parameters

### 8.19.1 Experiment Introduction

This experiment utilizes the `cv_lite` expansion module to perform real-time Gray World white balance processing on the RGB888 raw images captured by the camera. Based on the assumption that the average values of the three color components of natural images tend to be gray in a statistical sense, this algorithm dynamically calculates and adjusts the gains of the RGB channels to effectively correct color casts caused by different color temperatures of the light source.

### 8.19.2 Program Execution and Download

Locate the file **19_rgb888_white_balance_gray_world.py** in the [Source Code](https://drive.google.com/drive/folders/1v2sB_MTmlI0OywulR90u4EF6QBqIdRYO?usp=sharing) folder under the same directory as this document. For detailed download steps, refer to [8.3 Program Download](#anther8.3).

### 8.19.3 Program Outcome

After the program runs, the camera captures a 320 x 240 resolution RGB888 color image in real time at a high frame rate of 90 fps. White balance correction is performed using the fast gray world algorithm in the `cv_lite` module. The processed image is displayed in real time on the LCD screen and the IDE virtual display interface. The gray world algorithm effectively eliminates color cast from the light source, resulting in more natural and balanced image colors.

<img class="common_img" src="../_static/media/chapter_9/section_18/media/image1.png" width="600px"  />

### 8.19.4 Program Analysis

1. First, the environment is initialized by importing the necessary system modules and hardware interfaces. `machine.Pin` is used to control pins. The modules related to `media` manage the camera, display, and media resources. `cv_lite` is the core of this program. It is a C extension library specifically written for MicroPython to enable high-performance image processing. Additionally, `ulab.numpy` is used to handle low-level array data.

```Python
import time, os, sys, gc
from machine import Pin
from media.sensor import * # Camera interface 
from media.display import * # Display interface 
from media.media import * # Media manager 
import _thread
import cv_lite               # cv_lite image processing extension module 
import ulab.numpy as np      # ulab array module 
```

2. Camera parameter configuration and sensor initialization are carried out in the subsequent steps. The camera with ID 2 is configured via the `Sensor` class, with a resolution of 320 × 240 and a frame rate of 90 fps specified to guarantee real-time performance. The pixel format is critically set to RGB888 through `sensor.set_pixformat(Sensor.RGB888)`, which represents the required input format for the subsequent white balance function in `cv_lite`. Hardware streaming is then started by calling `sensor.run()`.

```Python
# -------------------------------
# Image resolution 
# -------------------------------
image_shape = [240, 320]
# -------------------------------
sensor = Sensor(id=2, width=320, height=240,fps=90)
sensor.reset()
sensor.set_framesize(width=320, height=240)
sensor.set_pixformat(Sensor.RGB888)  # Set pixel format to RGB888 

# --------------------------------------
# Initialize display (IDE virtual display mode)
# --------------------------------------
lcd_backlight = Pin(25,Pin.OUT, pull=Pin.PULL_NONE, drive=7)
lcd_backlight.value(1)
Display.init(Display.JD9852, width=320, height=240, to_ide=True, quality=50)

sensor.run()
```

3. Core control parameters for the algorithm are defined before entry into the main loop. The `gain_clip` parameter imposes limits on the maximum gain of color channels to avoid overexposure or severe color-shift artifacts under extreme lighting conditions. Global brightness enhancement is provided by `brightness_boost`. A timer is initialized using `time.clock()` to support subsequent calculation and console output of the real-time processing frame rate.

```Python
# -------------------------------
# Start FPS timer 
# -------------------------------
clock = time.clock()

# -------------------------------
# Set white balance parameters 
# -------------------------------
gain_clip = 2.5       # Gain limit coefficient, prevent color cast 
brightness_boost = 2    # Brightness enhancement coefficient 
```

4. The program enters the core loop section. It acquires the current frame via `sensor.snapshot()` and obtains a NumPy array reference of the image in memory using `img.to_numpy_ref()`. Then it calls the `cv_lite.rgb888_white_balance_gray_world_fast_ex` function, which performs RGB channel mean statistics, gain calculation, and full image pixel mapping at the low level. The processed array is repackaged into an image object via `image.Image` and finally output to the display or IDE buffer through `Display.show_image(img_out)`.

```Python
# -------------------------------
# Main loop 
# -------------------------------
while True:
    clock.tick()  # Record current frame start time 

    # Capture a frame 
    img = sensor.snapshot()
    img_np = img.to_numpy_ref()  # Get RGB888 image reference 

    # Use cv_lite to accelerate gray world white balance processing (tunable parameters)
    # Apply fast gray world white balance with tunable parameters
    balanced_np = cv_lite.rgb888_white_balance_gray_world_fast_ex(
        image_shape,
        img_np,
        gain_clip,
        brightness_boost
    )

    # Wrap image for display 
    img_out = image.Image(image_shape[1], image_shape[0], image.RGB888,
                          alloc=image.ALLOC_REF, data=balanced_np)

    # Display image 
    Display.show_image(img_out)

    # Reclaim memory and print frame rate 
    gc.collect()
    print("gray world wb fast ex:", clock.fps())
```

5. Finally, the program enters resource release and cleanup phase. When the program stops, `sensor.stop()` and `Display.deinit()` are called to close the camera hardware and deregister the display interface. `os.exitpoint()` ensures that the system can properly handle suspend or sleep states upon exit, release occupied memory space, and guarantee system stability.

```Python
# -------------------------------
# Program Exit and Resource Cleanup
# -------------------------------
sensor.stop()
Display.deinit()
os.exitpoint(os.EXITPOINT_ENABLE_SLEEP)
time.sleep_ms(100)
```

## 8.20 RGB888 Image White Patch White Balance

### 8.20.1 Experiment Introduction

This experiment is based on the MicroPython platform and uses the `cv_lite` extension module to implement the white balance correction function for RGB888 color images. The camera captures RGB888 color images in real time, and the White Patch algorithm is applied for automatic white balance processing to eliminate the influence of light source color temperature on image colors and to present white objects in the image as true white.

### 8.20.2 Program Execution and Download

Locate the file **20_rgb888_white_balance_white_patch.py** in the [Source Code](https://drive.google.com/drive/folders/1v2sB_MTmlI0OywulR90u4EF6QBqIdRYO?usp=sharing) folder under the same directory as this document. For detailed download steps, refer to [8.3 Program Download](#anther8.3).

### 8.20.3 Program Outcome

After the program runs, the camera captures 320 x 240 resolution RGB888 color images in real time at a high frame rate of 90 fps. The white patch algorithm of the `cv_lite` module performs white balance correction. The processed image is displayed on the LCD screen and the IDE virtual display interface in real time. White balance processing effectively eliminates color cast, making the image colors more natural and realistic. It maintains good color reproduction under different color temperature environments such as indoor lighting or sunlight.

<img class="common_img" src="../_static/media/chapter_9/section_20/media/image1.png" width="600px"  />

### 8.20.4 Program Analysis

1. The program imports various module libraries required for its operation. Among them, `machine` is used for hardware control. `media.sensor`, `media.display` and `media.media` are for camera interface, display interface, and media resource management respectively. `cv_lite` is an image processing C extension module containing white balance interface. `ulab.numpy` provides array operation functions similar to NumPy.

```python
import time, os, sys, gc
from machine import Pin
from media.sensor import *
from media.display import *
from media.media import *
import _thread
import cv_lite
import ulab.numpy as np
```

2. The program defines the image resolution parameters by setting image height to 240 pixels and width to 320 pixels, which will serve as the base size for subsequent camera configuration and image processing.

```python
image_shape = [240, 320]
```

3. Initialization of the camera sensor is performed, and a sensor object with ID 2 is created. An output resolution of 320 × 240 is configured, and the frame rate is set to 90 fps for a higher sampling rate. The sensor is reset via `reset()`, the frame size is configured using `set_framesize()`, and the pixel format is assigned to RGB888 mode through `set_pixformat()`. Three-channel 24-bit true-color images are therefore output from the camera.

```python
sensor = Sensor(id=2, width=320, height=240,fps=90)
sensor.reset()
sensor.set_framesize(width=320, height=240)
sensor.set_pixformat(Sensor.RGB888)
```

4. Initialization of the LCD backlight control and display module is carried out. GPIO pin 25 is first configured to output mode and pulled high to switch on the LCD backlight. The display module is initialized afterwards with the JD9852 driver IC at a resolution of 320×240. The virtual display function for IDE is enabled simultaneously, and the JPEG compression quality is set to 50%.

```python
lcd_backlight = Pin(25,Pin.OUT, pull=Pin.PULL_NONE, drive=7)
lcd_backlight.value(1)
Display.init(Display.JD9852, width=320, height=240, to_ide=True, quality=50)
```

5. The program starts the camera sensor to begin image capture.

```python
sensor.run()
```

6. The frame rate timer object is created for subsequent FPS statistics and performance monitoring.

```python
clock = time.clock()
```

7. The program enters the main loop and begins the processing flow for each frame. First, it calls `clock.tick()` to record a timestamp for frame rate calculation.

```python
while True:
    clock.tick()
```

8. A single frame of color image in RGB888 format is captured from the camera and converted into the NumPy array format. The raw image object is acquired via `sensor.snapshot()`, and `to_numpy_ref()` converts the data into a `ulab` array reference for subsequent transmission to the `cv_lite` module to perform white balance processing.

```python
    img = sensor.snapshot()
    img_np = img.to_numpy_ref()
```

9. The white patch white balance algorithm function of the `cv_lite` module is called. This function receives the image size and an RGB888 image array, calculates the gain coefficients for the RGB three channels based on the white patch algorithm, performs color correction, and returns the white-balanced image array. The white patch algorithm assumes that the brightest area in the image should be white, and it achieves white balance by adjusting the RGB channels to make the brightest area approach white.

```python
    balanced_np = cv_lite.rgb888_white_balance_white_patch(image_shape, img_np)
```

10. The RGB888 image object for display is constructed. `image.Image()` is used to create the image object, specifying the width, height, and RGB888 format. `alloc=image.ALLOC_REF` indicates that memory is allocated by reference. `data=balanced_np` associates the white-balance-processed array data with the image object to avoid data copying and improve efficiency.

```python
    img_out = image.Image(image_shape[1], image_shape[0], image.RGB888,
                          alloc=image.ALLOC_REF, data=balanced_np)
```

11. The program displays the white-balanced image on the screen and IDE interface. Garbage collection is performed to release memory. Then the program prints the current FPS information to the console, along with a mark of the white patch white balance fast mode.

```python
    Display.show_image(img_out)
    gc.collect()
    print("white patch wb fast:", clock.fps())
```

12. This is resource cleanup code on program exit. The program stops camera capture, closes the display module, enables the sleep exit point and delays 100 ms to ensure proper release of hardware resources.

```python
sensor.stop()
Display.deinit()
os.exitpoint(os.EXITPOINT_ENABLE_SLEEP)
time.sleep_ms(100)
```

## 8.21 RGB888 Image White Patch White Balance (Parameters Adjustable)

### 8.21.1 Experiment Introduction

This experiment is based on the MicroPython platform and uses the `cv_lite` extension module to implement fast white patch white balance correction for RGB888 color images. The camera captures RGB888 color images in real time, and an improved white patch algorithm is applied for automatic white balance processing. The algorithm provides adjustable parameters, including the percentage of brightest pixels used for white point estimation, gain limit coefficient, and brightness enhancement coefficient, making the white balance effect more flexible and controllable.

### 8.21.2 Program Execution and Download

Locate the file **21_rgb888_white_balance_white_patch_ex.py** in the [Source Code](https://drive.google.com/drive/folders/1v2sB_MTmlI0OywulR90u4EF6QBqIdRYO?usp=sharing) folder under the same directory as this document. For detailed download steps, refer to [8.3 Program Download](#anther8.3).

### 8.21.3 Program Outcome

After program startup, the camera captures RGB888 color images at 320 x 240 resolution in real time with a high frame rate of 90 fps. The images are processed using the fast white patch white balance expansion algorithm of the `cv_lite` module. The algorithm selects the top 5% brightest pixels as white point references, applies a gain limit of 2.5 x to prevent overcorrection, and provides a brightness enhancement of 1.1 x. The processed images are displayed in real time on the LCD screen and the IDE virtual display interface. This effectively eliminates light source color cast and produces more natural and realistic image colors.

<img class="common_img" src="../_static/media/chapter_9/section_20/media/image1.png" width="600px"  />

### 8.21.4 Program Analysis

1. The program imports various required module libraries. Among them, `machine` module is used for hardware control. `media.sensor`, `media.display`, and `media.media` are for camera interface, display interface, and media resource management respectively. `cv_lite` is a custom image processing C extension module. `ulab.numpy` provides array operations similar to NumPy.

```python
import time, os, sys, gc
from machine import Pin
from media.sensor import *
from media.display import *
from media.media import *
import _thread
import cv_lite
import ulab.numpy as np
```

2. The program defines the image resolution parameters by setting image height to 240 pixels and width to 320 pixels, which will serve as the base size for subsequent camera configuration and image processing.

```python
image_shape = [240, 320]
```

3. Initialization of the camera sensor is performed, and a sensor object with ID 2 is created. An output resolution of 320 × 240 is configured, and the frame rate is set to 90 fps for a higher sampling rate. The sensor is reset via `reset()`, the frame size is configured using `set_framesize()`, and the pixel format is assigned to RGB888 mode through `set_pixformat()`. Three-channel 24-bit true-color images are therefore output from the camera.

```python
sensor = Sensor(id=2, width=320, height=240,fps=90)
sensor.reset()
sensor.set_framesize(width=320, height=240)
sensor.set_pixformat(Sensor.RGB888)
```

4. Initialization of the LCD backlight control and display module is carried out. GPIO pin 25 is first configured to output mode and pulled high to switch on the LCD backlight. The display module is initialized afterwards with the JD9852 driver IC at a resolution of 320 × 240. The virtual display function for IDE is enabled simultaneously, and the JPEG compression quality is set to 50%.

```python
lcd_backlight = Pin(25,Pin.OUT, pull=Pin.PULL_NONE, drive=7)
lcd_backlight.value(1)
Display.init(Display.JD9852, width=320, height=240, to_ide=True, quality=50)
```

5. The program starts the camera sensor to begin image acquisition.

```
sensor.run()
```

6. A frame rate timer object is created for subsequent FPS statistics and performance monitoring.

```python
clock = time.clock()
```

7. Adjustable parameters for the fast white-point white balance algorithm are configured. The `top_percent` value is set to 5.0, which means the top 5% brightest pixels are selected for white point estimation to eliminate interference from isolated extreme bright spots. `gain_clip` is assigned a value of 2.5 to limit the maximum gain of RGB channels and avoid over-correction. `brightness_boost` is set to 1.1 as the global brightness enhancement factor, delivering a 10% increase in overall image luminance.

```python
top_percent = 5.0
gain_clip = 2.5
brightness_boost = 1.1
```

8. The program enters the main loop and begins the processing flow for each frame. The `clock.tick()` is first called to record the timestamp for frame rate calculation.

```python
while True:
    clock.tick()
```

9. One frame of RGB888-format color image is captured from the camera and converted to the NumPy array format. The raw image object is acquired through `sensor.snapshot()`, and conversion to a ulab array reference is completed via `to_numpy_ref()`. This arrangement enables subsequent transmission to the `cv_lite` module for white balance processing.

```python
    img = sensor.snapshot()
    img_np = img.to_numpy_ref()
```

10. The fast white point white balance extension function of the `cv_lite` module is called. This function takes the image size, RGB888 image array, and three adjustable parameters. The algorithm first selects the top 5% brightest pixels in the image based on the `top_percent` parameter, calculates the average RGB values of these pixels as the white point reference. Then it calculates the gain coefficient required to bring the white point close to standard white, applies the `gain_clip` limit, corrects the image, and finally applies `brightness_boost` for brightness enhancement, returning the processed image array.

```python
    balanced_np = cv_lite.rgb888_white_balance_white_patch_ex(
        image_shape, img_np,
        top_percent,
        gain_clip,
        brightness_boost
    )
```

11. An RGB888 image object for display purposes is constructed. The image object is created via `image.Image()` with specified width, height and RGB888 format. The parameter `alloc=image.ALLOC_REF` deNotes memory allocation in reference mode, while `data=balanced_np` associates the array data after white balance processing with the image object. Data copying is avoided through this mechanism for improved efficiency.

```python
    img_out = image.Image(image_shape[1], image_shape[0], image.RGB888,
                          alloc=image.ALLOC_REF, data=balanced_np)
```

12. The program displays the white-balanced image on the screen and IDE interface. Garbage collection is performed to release memory. Then the program prints the current FPS information to the console, along with a mark of the white patch white balance expand mode.

```python
    Display.show_image(img_out)
    gc.collect()
    print("white patch wb ex:", clock.fps())
```

13. This is resource cleanup code on program exit. The program stops camera capture, closes the display module, enables the sleep exit point and delays 100 ms to ensure proper release of hardware resources.

```python
sensor.stop()
Display.deinit()
os.exitpoint(os.EXITPOINT_ENABLE_SLEEP)
time.sleep_ms(100)
```

## 8.22 RGB888 Image Erosion

### 8.22.1 Experiment Introduction

This experiment is based on the MicroPython platform and uses the `cv_lite` extension module to implement erosion morphological processing on RGB888 color images. A camera captures RGB888 color images in real time. The program automatically converts them to grayscale images and performs binarization, then applies the erosion algorithm for morphological transformation.

### 8.22.2 Program Execution and Download

Locate the file **22_rgb888_erode.py** in the [Source Code](https://drive.google.com/drive/folders/1v2sB_MTmlI0OywulR90u4EF6QBqIdRYO?usp=sharing) folder under the same directory as this document. For detailed download steps, refer to [8.3 Program Download](#anther8.3).

### 8.22.3 Program Outcome

After the program runs, the camera captures 320 x 240 RGB888 color images in real time at a high frame rate of 90 fps. The `cv_lite` module converts the images to grayscale and performs binarization. An erosion algorithm is then applied. The erosion operation performs morphological transformation on the binary image using a convolutional kernel of a specified size with a default kernel size of 3 x 3. The erosion effect can be controlled by adjusting the kernel size, the number of iterations, and the binarization threshold.

<img class="common_img" src="../_static/media/chapter_9/section_22/media/image1.png" width="600px"  />

### 8.22.4 Program Analysis

1. The program imports the required module libraries. Among them, the `machine` module is used for hardware control, `media.sensor`, `media.display`, and `media.media` are used for the camera interface, display interface, and media resource management respectively. `cv_lite` is an image processing extension module that includes the erosion interface, and `ulab.numpy` provides array operation functions similar to NumPy.

```python
import time, os, sys, gc
from machine import Pin
from media.sensor import *
from media.display import *
from media.media import *
import _thread
import cv_lite
import ulab.numpy as np
```

2. The image resolution parameters are defined with a height of 240 pixels and a width of 320 pixels. These values serve as the benchmark dimensions for subsequent camera configuration and image processing.

```
image_shape = [240, 320]
```

3. Initialization of the camera sensor is performed, and a sensor object with ID 2 is created. An output resolution of 320 × 240 is configured, and the frame rate is set to 90 fps for a higher sampling rate. The sensor is reset via `reset()`, the frame size is configured using `set_framesize()`, and the pixel format is assigned to RGB888 mode through `set_pixformat()`. Three-channel 24-bit true-color images are therefore output from the camera.

```python
sensor = Sensor(id=2, width=320, height=240,fps=90)
sensor.reset()
sensor.set_framesize(width=320, height=240)
sensor.set_pixformat(Sensor.RGB888)
```

4. Initialization of the LCD backlight control and display module is carried out. GPIO pin 25 is first configured to output mode and pulled high to switch on the LCD backlight. The display module is initialized afterwards with the JD9852 driver IC at a resolution of 320 × 240. The virtual display function for IDE is enabled simultaneously, and the JPEG compression quality is set to 50%.

```python
lcd_backlight = Pin(25,Pin.OUT, pull=Pin.PULL_NONE, drive=7)
lcd_backlight.value(1)
Display.init(Display.JD9852, width=320, height=240, to_ide=True, quality=50)
```

5. The program starts the camera sensor to begin image acquisition.

```python
sensor.run()
```

6. A frame rate timer object is created for subsequent FPS statistics and performance monitoring.

```python
clock = time.clock()
```

7. Adjustable parameters for the erosion algorithm are configured. The `kernel_size` value is set to 1, which corresponds to a 3 × 3 convolution kernel (the actual dimension is calculated as `2*kernel_size+1`), and convolution kernels are required to have odd dimensions. `iterations` is assigned a value of 1, representing one erosion iteration. `threshold_value` is configured to 100 and serves as the binarization threshold. If this parameter is set to 0, the automatic Otsu thresholding algorithm will be adopted.

```python
kernel_size = 1
iterations = 1
threshold_value = 100
```

8. The code enters the main loop and starts the processing flow for each frame. First it calls `clock.tick()` to record a timestamp for frame rate calculation.

```python
while True:
    clock.tick()
```

9. One frame of color image in RGB888 format is captured from the camera and converted into the NumPy array format. The raw image object is obtained via `sensor.snapshot()`, and transformation into a `ulab` array reference in HWC format is implemented by `to_numpy_ref()`. This setup facilitates subsequent forwarding to the `cv_lite` module for morphological processing.

```python
    img = sensor.snapshot()
    img_np = img.to_numpy_ref()
```

10. The RGB888 erosion function in the `cv_lite` module accepts five parameters: `image_shape`, ` img_np`, `kernel_size`, `iterations`, and `threshold_value`. The function first converts the RGB888 image to a grayscale image, then performs binarization based on the threshold. An Otsu algorithm is automatically applied when the threshold is 0. Finally, erosion is performed using a structuring element of the specified size, and the processed grayscale image array is returned.

```python
    eroded_np = cv_lite.rgb888_erode(
        image_shape,
        img_np,
        kernel_size,
        iterations,
        threshold_value
    )
```

11. A grayscale image object is constructed for display. `image.Image()` creates an image object, specifying width, height, and GRAYSCALE format. `alloc=image.ALLOC_REF` indicates using a reference method to allocate memory. `data=eroded_np` associates the eroded grayscale array data with the image object, avoiding data copying to improve efficiency.

```python
    img_out = image.Image(image_shape[1], image_shape[0], image.GRAYSCALE,
                          alloc=image.ALLOC_REF, data=eroded_np)
```

12. The eroded image is displayed on the screen and IDE interface. Garbage collection is executed to release memory. The current frame rate is printed to the console and labeled as the frame rate of the erosion operation.

```python
    Display.show_image(img_out)
    gc.collect()
    print("erode fps:", clock.fps())
```

13. This is resource cleanup code on program exit. The program stops camera capture, closes the display module, enables the sleep exit point and delays 100 ms to ensure proper release of hardware resources.

```python
sensor.stop()
Display.deinit()
os.exitpoint(os.EXITPOINT_ENABLE_SLEEP)
time.sleep_ms(100)
```

## 8.23 RGB888 Image Dilation

### 8.23.1 Experiment Introduction

This experiment is based on the MicroPython platform and uses the `cv_lite` extension module to implement dilation morphological processing on RGB888 color images. The camera captures RGB888 color images in real time. The program automatically converts the captured image to grayscale and then performs binarization. After binarization, the dilation algorithm is applied to the image for morphological transformation. Dilation is a fundamental operation in morphological image processing and is the counterpart of erosion. By sliding a structuring element or convolution kernel across the image, dilation expands the edges of target regions. This operation fills small holes inside objects, connects nearby objects, and enhances object contours.

### 8.23.2 Program Execution and Download

Locate the **23_rgb888_dilate.py** file in the [Source Code](https://drive.google.com/drive/folders/1v2sB_MTmlI0OywulR90u4EF6QBqIdRYO?usp=sharing) folder under the same directory as this document. For detailed download steps, refer to [8.3 Program Download](#anther8.3).

### 8.23.3 Program Outcome

After the program runs, the camera captures RGB888 color images with a resolution of 320 x 240 at a high frame rate of 90 fps in real time. The `cv_lite` module converts the images to grayscale and performs binarization, followed by dilation processing. The dilation operation applies morphological transformation to the binary image using a convolution kernel of a specified size, with a default of 3 x 3. The dilation effect can be controlled by adjusting the kernel size, iteration count, and binarization threshold. The processed grayscale image is displayed in real time on the LCD screen and the IDE virtual display interface, clearly showing edge expansion and hole filling effects in the target area.

<img class="common_img" src="../_static/media/chapter_9/section_23/media/image1.png" width="600px"  />

### 8.23.4 Program Analysis

1. The program imports various required module libraries. The `machine` module is used for hardware control. `media.sensor`, `media.display`, and `media.media` are used for camera interface, display interface, and media resource management respectively. `cv_lite` is an image processing extension module with a dilation interface. `ulab.numpy` provides NumPy-like array operation functions.

```python
import time, os, gc
from machine import Pin
from media.sensor import *
from media.display import *
from media.media import *
import cv_lite
import ulab.numpy as np
```

2. The program defines the image resolution parameters by setting image height to 240 pixels and width to 320 pixels, which will serve as the base size for subsequent camera configuration and image processing.

```python
image_shape = [240, 320]
```

3. Initialization of the camera sensor is performed, and a sensor object with ID 2 is created. An output resolution of 320 × 240 is configured, and the frame rate is set to 90 fps for a higher sampling rate. The sensor is reset via `reset()`, the frame size is configured using `set_framesize()`, and the pixel format is assigned to RGB888 mode through `set_pixformat()`. Three-channel 24-bit true-color images are therefore output from the camera.

```python
sensor = Sensor(id=2, width=320, height=240,fps=90)
sensor.reset()
sensor.set_framesize(width=320, height=240)
sensor.set_pixformat(Sensor.RGB888)
```

4. Initialization of the LCD backlight control and display module is carried out. GPIO pin 25 is first configured to output mode and pulled high to switch on the LCD backlight. The display module is initialized afterwards with the JD9852 driver IC at a resolution of 320 × 240. The virtual display function for IDE is enabled simultaneously, and the JPEG compression quality is set to 50%.

```python
lcd_backlight = Pin(25,Pin.OUT, pull=Pin.PULL_NONE, drive=7)
lcd_backlight.value(1)
Display.init(Display.JD9852, width=320, height=240, to_ide=True, quality=50)
```

5. The program starts the camera sensor to begin image acquisition.

```python
sensor.run()
```

6. A frame rate timer object is created for subsequent FPS statistics and performance monitoring.

```python
clock = time.clock()
```

7. Adjustable parameters for the dilation algorithm are configured. The `kernel_size` value is set to 3 for the adoption of a 3×3 convolution kernel. Convolution kernels are recommended to feature odd dimensions, while even dimensions are supported in partial implementations. `iterations` is assigned a value of 1, representing one dilation iteration. `threshold_value` is configured to 100 and acts as the binarization threshold. If this parameter is set to 0, the automatic Otsu thresholding algorithm will be adopted.

```python
kernel_size = 3
iterations = 1
threshold_value = 100
```

8. The program enters the main loop and begins the processing flow for each frame. First, it calls `clock.tick()` to record the timestamp for frame rate calculation.

```python
while True:
    clock.tick()
```

9. A frame of color image in RGB888 format is captured from the camera and converted into the NumPy array format. `sensor.snapshot()` acquires the raw image object, and `to_numpy_ref()` converts it into a ulab array reference for subsequent transmission to the `cv_lite` module to perform morphological processing.

```python
    img = sensor.snapshot()
    img_np = img.to_numpy_ref()
```

10. The RGB888 dilation function of the `cv_lite` module is invoked. This function accepts five parameters: image dimensions, RGB888 image array, kernel size, iteration count, and binarization threshold. Inside the function, the RGB888 image is first converted to a grayscale image, followed by binarization based on the specified threshold. The automatic Otsu algorithm is adopted when the threshold is set to 0. A dilation operation is finally performed using the structuring element of the specified size. The array of the processed grayscale image is returned.

```python
    result_np = cv_lite.rgb888_dilate(
        image_shape,
        img_np,
        kernel_size,
        iterations,
        threshold_value
    )
```

11\. A grayscale image object for display is constructed. `image.Image()` is used to create the image object with specified width, height and GRAYSCALE format. `alloc=image.ALLOC_REF` indicates memory allocation via reference mode. `data=result_np` links the grayscale array data processed by the dilation operation to the image object to avoid data copying and improve efficiency.

```python
    img_out = image.Image(image_shape[1], image_shape[0], image.GRAYSCALE,
                          alloc=image.ALLOC_REF, data=result_np)
```

12\. The program displays the dilated image on the screen and IDE interface. Garbage collection is performed to release memory. Then the program prints the current FPS information to the console, labeled as the frame rate of the dilation operation.

```python
    Display.show_image(img_out)
    gc.collect()
    print("dilate fps:", clock.fps())
```

13\. This is resource cleanup code on program exit. The program stops camera capture, closes the display module, enables the sleep exit point and delays 100 ms to ensure proper release of hardware resources.

```python
sensor.stop()
Display.deinit()
os.exitpoint(os.EXITPOINT_ENABLE_SLEEP)
time.sleep_ms(100)
```

## 8.24 RGB888 Image Opening Operation

### 8.24.1 Experiment Introduction

This experiment uses the `cv_lite` expansion module to implement the morphological opening operation for RGB888 color images. The program captures real-time RGB888 color images through the camera, automatically converts them to grayscale images and performs binarization, and then applies the opening operation algorithm for morphological transformation. The opening operation is a combined process of erosion followed by dilation and is one of the key operations in morphological image processing. It effectively removes small noise, smooths object contours, and separates slightly connected objects while largely preserving the size and shape of the objects. It is widely used in image denoising, object segmentation, and edge smoothing.

### 8.24.2 Program Execution and Download

Locate the **24_rgb888_open.py** file in the [Source Code](https://drive.google.com/drive/folders/1v2sB_MTmlI0OywulR90u4EF6QBqIdRYO?usp=sharing) folder under the same directory as this document. For detailed download steps, refer to [8.3 Program Download](#anther8.3).

### 8.24.3 Program Outcome

After the program runs, the camera captures 320 x 240 resolution RGB888 color images in real time at a high frame rate of 90 fps. The images are converted to grayscale and binarized using the `cv_lite` module, and then processed with an opening operation. The opening operation uses a convolution kernel of a specified size (default 3 x 3) to first erode the binary image to remove small noise points and then dilate to restore the target size. The effect of the opening operation can be controlled by adjusting the kernel size, number of iterations, and binarization threshold. The processed grayscale images are displayed in real time on the LCD screen and the IDE virtual display interface, clearly showing the removal of small noise points and the smoothing of target contours.

<img class="common_img" src="../_static/media/chapter_9/section_24/media/image1.png" width="600px"  />

### 8.24.4 Program Analysis

1. The program imports various module libraries. The `machine` module is used for hardware control. `media.sensor`, `media.display`, and `media.media` are used for camera interface, display interface, and media resource management respectively. `cv_lite` is an extended image processing module that includes opening operation interfaces. `ulab.numpy` provides NumPy-like array computation functionality.

```python
import time, os, gc
from machine import Pin
from media.sensor import *
from media.display import *
from media.media import *
import cv_lite
import ulab.numpy as np
```

2. The image resolution parameters are defined by setting the image height to 240 pixels and width to 320 pixels. This serves as the base dimensions for subsequent camera configuration and image processing.

```python
image_shape = [240, 320]
```

3. Initialization of the camera sensor is performed, and a sensor object with ID 2 is created. An output resolution of 320 × 240 is configured, and the frame rate is set to 90 fps for a higher sampling rate. The sensor is reset via `reset()`, the frame size is configured using `set_framesize()`, and the pixel format is assigned to RGB888 mode through `set_pixformat()`. Three-channel 24-bit true-color images are therefore output from the camera.

```python
sensor = Sensor(id=2, width=320, height=240,fps=90)
sensor.reset()
sensor.set_framesize(width=320, height=240)
sensor.set_pixformat(Sensor.RGB888)
```

4. Initialization of the LCD backlight control and display module is carried out. GPIO pin 25 is first configured to output mode and pulled high to switch on the LCD backlight. The display module is initialized afterwards with the JD9852 driver IC at a resolution of 320 × 240. The virtual display function for IDE is enabled simultaneously, and the JPEG compression quality is set to 50%.

```python
lcd_backlight = Pin(25,Pin.OUT, pull=Pin.PULL_NONE, drive=7)
lcd_backlight.value(1)
Display.init(Display.JD9852, width=320, height=240, to_ide=True, quality=50)
```

5. The program starts the camera sensor to begin image acquisition.

```
sensor.run()
```

6. A frame rate timer object is created for subsequent FPS statistics and performance monitoring.

```python
clock = time.clock()
```

7. Adjustable parameters for the opening operation algorithm are configured. The `kernel_size` value is set to 3 for the adoption of a 3 × 3 convolution kernel, and convolution kernels are expected to feature odd dimensions. `iterations` is assigned a value of 1, representing one opening operation (consisting of one erosion followed by one dilation). `threshold_value` is configured to 100 and serves as the binarization threshold. If this parameter is set to 0, the automatic Otsu thresholding algorithm will be adopted.

```python
kernel_size = 3
iterations = 1
threshold_value = 100
```

8. The program enters the main loop to start processing each frame. It first calls `clock.tick()` to record a timestamp for frame rate calculation.

```python
while True:
    clock.tick()
```

9. A frame of color image in RGB888 format is captured from the camera and converted into the NumPy array format. `sensor.snapshot()` acquires the raw image object, and `to_numpy_ref()` converts it into a `ulab` array reference in HWC layout for subsequent transmission to the `cv_lite` module to perform morphological processing.

```python
    img = sensor.snapshot()
    img_np = img.to_numpy_ref()
```

10. The RGB888 opening function of the `cv_lite` module is invoked. This function accepts five parameters: image dimensions, RGB888 image array, kernel size, iteration count, and binarization threshold. Inside the function, the RGB888 image is first converted to a grayscale image, followed by binarization based on the specified threshold. The automatic Otsu algorithm is adopted when the threshold is set to 0. A structuring element of the specified size is then used to perform an erosion operation for removing minor noise, after which a dilation operation restores the target object size. The array of the processed grayscale image is returned.

```python
    result_np = cv_lite.rgb888_open(
        image_shape,
        img_np,
        kernel_size,
        iterations,
        threshold_value
    )
```

11. A grayscale image object for display is constructed. `image.Image()` is used to create the image object with specified width, height and GRAYSCALE format. `alloc=image.ALLOC_REF` indicates memory allocation via reference mode. `data=result_np` links the grayscale array data processed by the opening operation to the image object to avoid data copying and improve efficiency.

```python
    img_out = image.Image(image_shape[1], image_shape[0], image.GRAYSCALE,
                          alloc=image.ALLOC_REF, data=result_np)
```

12. The program displays the image processed by the opening operation on the screen and the IDE interface. Perform garbage collection to release memory and print the current frame rate information to the console, labeled as the frame rate of the opening operation.

```python
    Display.show_image(img_out)
    gc.collect()
    print("open fps:", clock.fps())
```

13. This is resource cleanup code on program exit. The program stops camera capture, closes the display module, enables the sleep exit point and delays 100 ms to ensure proper release of hardware resources.

```python
sensor.stop()
Display.deinit()
os.exitpoint(os.EXITPOINT_ENABLE_SLEEP)
time.sleep_ms(100)
```

## 8.25 RGB888 Image Closing Operation

### 8.25.1 Experiment Introduction

This implementation uses the `cv_lite` extension module to implement the closing operation morphological processing for RGB888 color images. A camera captures RGB888 format color images in real time. The program automatically converts them to grayscale images and performs binarization, then applies the closing operation algorithm for morphological transformation.

### 8.25.2 Program Execution and Download

Locate the **25_rgb888_close.py** file in the [Source Code](https://drive.google.com/drive/folders/1v2sB_MTmlI0OywulR90u4EF6QBqIdRYO?usp=sharing) folder under the same directory as this document. For detailed download steps, refer to [8.3 Program Download](#anther8.3).

### 8.25.3 Program Outcome

After the program runs, the camera captures RGB888 color images with a resolution of 320 x 240 in real time at a high frame rate of 90 fps. The `cv_lite` module converts the images to grayscale and binarizes them. A closing operation algorithm is then applied. The closing operation uses a convolution kernel of a specified size to first dilate the binary image to fill holes and connect adjacent objects, followed by erosion to restore the target size. The effect of the closing operation can be controlled by adjusting the kernel size, iteration count, and binarization threshold. The processed grayscale image is displayed in real time on the LCD screen and the IDE virtual display interface, clearly showing the effect of holes inside objects being filled and adjacent objects being connected.

<img class="common_img" src="../_static/media/chapter_9/section_25/media/image1.png" width="600px"  />

### 8.25.4 Program Analysis

1. The program imports the required module libraries. Among them, the `machine` module is used for hardware control, `media.sensor`, `media.display`, and `media.media` are used for the camera interface, display interface, and media resource management respectively. `cv_lite` is an image processing extension module that includes the closing operation interface. `ulab.numpy` provides array operation functions similar to NumPy.

```python
import time, os, gc
from machine import Pin
from media.sensor import *
from media.display import *
from media.media import *
import cv_lite
import ulab.numpy as np
```

2. The image resolution parameters are defined with a height of 240 pixels and a width of 320 pixels. These values serve as the benchmark dimensions for subsequent camera configuration and image processing.

```python
image_shape = [240, 320]
```

3. Initialization of the camera sensor is performed, and a sensor object with ID 2 is created. An output resolution of 320 × 240 is configured, and the frame rate is set to 90 fps for a higher sampling rate. The sensor is reset via `reset()`, the frame size is configured using `set_framesize()`, and the pixel format is assigned to RGB888 mode through `set_pixformat()`. Three-channel 24-bit true-color images are therefore output from the camera.

```python
sensor = Sensor(id=2, width=320, height=240,fps=90)
sensor.reset()
sensor.set_framesize(width=320, height=240)
sensor.set_pixformat(Sensor.RGB888)
```

4. Initialization of the LCD backlight control and display module is carried out. GPIO pin 25 is first configured to output mode and pulled high to switch on the LCD backlight. The display module is initialized afterwards with the JD9852 driver IC at a resolution of 320 × 240. The virtual display function for IDE is enabled simultaneously, and the JPEG compression quality is set to 50%.

```python
lcd_backlight = Pin(25,Pin.OUT, pull=Pin.PULL_NONE, drive=7)
lcd_backlight.value(1)
Display.init(Display.JD9852, width=320, height=240, to_ide=True, quality=50)
```

5. The program starts the camera sensor to begin image acquisition.

```python
sensor.run()
```

6. A frame rate timer object is created for subsequent FPS statistics and performance monitoring.

```python
clock = time.clock()
```

7. Adjustable parameters for the closing operation algorithm are configured. The `kernel_size` value is set to 3 for the adoption of a 3 × 3 convolution kernel, and odd dimensions are recommended for convolution kernels. `iterations` is assigned a value of 1, representing one closing operation (consisting of one dilation followed by one erosion). `threshold_value` is configured to 100 and serves as the binarization threshold. If this parameter is set to 0, the automatic Otsu thresholding algorithm will be adopted.

```python
kernel_size = 3
iterations = 1
threshold_value = 100
```

8. The program enters the main loop to start the processing flow for each frame. First `clock.tick()` is called to record the timestamp for frame rate calculation.

```python
while True:
    clock.tick()
```

9. One frame of RGB888 format color image is captured from the camera and converted to NumPy array format. A frame of RGB888-format color image is captured via `sensor.snapshot()`, converted to a ulab array reference in HWC format by `to_numpy_ref()`, and passed to the `cv_lite` module for morphological processing.

```python
    img = sensor.snapshot()
    img_np = img.to_numpy_ref()
```

10. The RGB888 closing function belonging to the `cv_lite` module is called. Five inputs are required for this function: image dimensions, RGB888 image array, kernel size, iterations, and binarization threshold. Within the function, the RGB888 image is converted to grayscale before threshold-based binarization. The Otsu algorithm is enabled automatically if the threshold value equals 0. The structuring element with the defined size firstly executes dilation to fill internal holes and connect separated objects, and subsequent dilation-free erosion recovers the original scale of targets. The resulting grayscale image array after processing serves as the return value.

```python
    result_np = cv_lite.rgb888_close(
        image_shape,
        img_np,
        kernel_size,
        iterations,
        threshold_value
    )
```

11. A grayscale image object for display is constructed. `image.Image()` is used to create the image object with specified width, height and GRAYSCALE format. `alloc=image.ALLOC_REF` indicates memory allocation via reference mode. `data=result_np` links the grayscale array data processed by the closing operation to the image object to avoid data copying and improve efficiency.

```python
    img_out = image.Image(image_shape[1], image_shape[0], image.GRAYSCALE,
                          alloc=image.ALLOC_REF, data=result_np)
```

12. The program displays the image after the closing operation on the screen and the IDE interface, performs garbage collection to release memory. It prints the current frame rate information to the console, labeled as the frame rate of the closing operation.

```python
    Display.show_image(img_out)
    gc.collect()
    print("close fps:", clock.fps())
```

13. This is resource cleanup code on program exit. The program stops camera capture, closes the display module, enables the sleep exit point and delays 100 ms to ensure proper release of hardware resources.

```python
sensor.stop()
Display.deinit()
os.exitpoint(os.EXITPOINT_ENABLE_SLEEP)
time.sleep_ms(100)
```

## 8.26 RGB888 Image Top Hat Operation

### 8.26.1 Experiment Introduction

This experiment uses the `cv_lite` extension module to implement top-hat morphological processing of RGB888 color images. The camera captures RGB888 format color images in real time. The program internally converts them to grayscale images and performs binarization processing, then applies the top-hat algorithm for morphological transformation of the images.

### 8.26.2 Program Execution and Download

Locate the **26_rgb888_tophat.py** file in the [Source Code](https://drive.google.com/drive/folders/1v2sB_MTmlI0OywulR90u4EF6QBqIdRYO?usp=sharing) folder under the same directory as this document. For detailed download steps, refer to [8.3 Program Download](#anther8.3).

### 8.26.3 Program Outcome

After the program runs, the camera captures RGB888 color images at a resolution of 320 x 240 with a high frame rate of 90 fps. The `cv_lite` module converts the images to grayscale and performs binarization, followed by top-hat processing. The top-hat operation extracts bright regions and detail features in the image that are brighter than the background by calculating the difference between the original binary image and the result of the opening operation. The effect of the top-hat operation can be controlled by adjusting the kernel size, iteration count, and binarization threshold. The processed grayscale image is displayed in real time on the LCD screen and the IDE virtual display interface, where bright spots and detail features are clearly highlighted.

<img class="common_img" src="../_static/media/chapter_9/section_26/media/image1.png" width="600px"  />

### 8.26.4 Program Analysis

1. The required modules and libraries for the program are imported. Among them, `machine` is used for hardware control, `media.sensor`, `media.display`, and `media.media` are used for the camera interface, display interface, and media resource management respectively. `cv_lite` is an image processing extension module containing top-hat operation interfaces. `ulab.numpy` provides NumPy-like array computation functions.

```python
import time, os, gc
from machine import Pin
from media.sensor import *
from media.display import *
from media.media import *
import cv_lite
import ulab.numpy as np
```

2. The image resolution parameter is defined with a height of 240 pixels and a width of 320 pixels. The parameter serves as the benchmark dimensions for subsequent camera configuration and image processing.

```python
image_shape = [240, 320]
```

3. Initialization of the camera sensor is performed, and a sensor object with ID 2 is created. An output resolution of 320 × 240 is configured, and the frame rate is set to 90 fps for a higher sampling rate. The sensor is reset via `reset()`, the frame size is configured using `set_framesize()`, and the pixel format is assigned to RGB888 mode through `set_pixformat()`. Three-channel 24-bit true-color images are therefore output from the camera.

```python
sensor = Sensor(id=2, width=320, height=240,fps=90)
sensor.reset()
sensor.set_framesize(width=320, height=240)
sensor.set_pixformat(Sensor.RGB888)
```

4. Initialization of the LCD backlight control and display module is carried out. GPIO pin 25 is first configured to output mode and pulled high to switch on the LCD backlight. The display module is initialized afterwards with the JD9852 driver IC at a resolution of 320 × 240. The virtual display function for IDE is enabled simultaneously, and the JPEG compression quality is set to 50%.

```python
lcd_backlight = Pin(25,Pin.OUT, pull=Pin.PULL_NONE, drive=7)
lcd_backlight.value(1)
Display.init(Display.JD9852, width=320, height=240, to_ide=True, quality=50)
```

5. The program starts the camera sensor to begin image acquisition.

```python
sensor.run()
```

6. A frame rate timer object is created for subsequent FPS statistics and performance monitoring.

```python
clock = time.clock()
```

7. Adjustable parameters for the top-hat operation algorithm are configured. The `kernel_size` value is set to 3 for the adoption of a 3 × 3 convolution kernel, and odd dimensions are recommended for convolution kernels. `iterations` is assigned a value of 1, representing one iteration of morphological operation. `threshold_value` is configured to 100 and serves as the binarization threshold. If this parameter is set to 0, the automatic Otsu thresholding algorithm will be adopted.

```python
kernel_size = 3
iterations = 1
threshold_value = 100
```

8. The program enters the main loop and begins the processing flow for each frame. First, the timestamp is recorded by calling `clock.tick()` for frame rate calculation.

```python
while True:
    clock.tick()
```

9. A frame of color image in RGB888 format is captured from the camera and converted into the NumPy array format. `sensor.snapshot()` acquires the raw image object, and `to_numpy_ref()` converts it into a ulab array reference in HWC layout for subsequent transmission to the `cv_lite` module to perform morphological processing.

```python
    img = sensor.snapshot()
    img_np = img.to_numpy_ref()
```

10. The RGB888 top-hat function of the `cv_lite` module is invoked. This function accepts five parameters: image dimensions, RGB888 image array, kernel size, iteration count, and binarization threshold. Inside the function, the RGB888 image is first converted to a grayscale image, followed by binarization based on the specified threshold. The automatic Otsu algorithm is adopted when the threshold is set to 0. An opening operation is then performed on the binarized image. Finally, the difference between the original binarized image and the opening result is calculated to obtain the top-hat output. The array of the processed grayscale image is returned. The top-hat operation extracts small regions and detailed features brighter than the surrounding background within the image.

```python
    result_np = cv_lite.rgb888_tophat(
        image_shape,
        img_np,
        kernel_size,
        iterations,
        threshold_value
    )
```

11. The grayscale image object for display is constructed using `image.Image()` to create the image object, specifying width, height, and GRAYSCALE format. `alloc=image.ALLOC_REF` indicates that memory is allocated using a reference method. `data=result_np` associates the grayscale array data from the top-hat operation with the image object, avoiding data copy to improve efficiency.

```python
    img_out = image.Image(image_shape[1], image_shape[0], image.GRAYSCALE,
                          alloc=image.ALLOC_REF, data=result_np)
```

12. The image processed by the top-hat operation is displayed on the screen and the IDE interface. Garbage collection is executed to release memory. The current frame rate is printed to the console, labeled as the frame rate of the top-hat operation.

```python
    Display.show_image(img_out)
    gc.collect()
    print("tophat fps:", clock.fps())
```

13. This is resource cleanup code on program exit. The program stops the camera capture, closes the display module, enables the sleep exit point and delays 100 ms to ensure correct release of hardware resources.

```python
sensor.stop()
Display.deinit()
os.exitpoint(os.EXITPOINT_ENABLE_SLEEP)
time.sleep_ms(100)
```

## 8.27 RGB888 Image Black Hat Transform

### 8.27.1 Experiment Introduction

This experiment uses the `cv_lite` extension module to implement black hat morphological processing of RGB888 color images. The camera captures RGB888 color images in real time. The program automatically converts the captured images to grayscale and performs binarization, then applies the black hat algorithm for morphological transformation.

### 8.27.2 Program Execution and Download

Locate the **27_rgb888_blackhat.py** file in the [Source Code](https://drive.google.com/drive/folders/1v2sB_MTmlI0OywulR90u4EF6QBqIdRYO?usp=sharing) folder under the same directory as this document. For detailed download steps, refer to [8.3 Program Download](#anther8.3).

### 8.27.3 Program Outcome

Once the program is running, the camera captures RGB888 color images at 320 x 240 resolution in real time at a high frame rate of 90 fps. The `cv_lite` module converts the images to grayscale and performs binarization, after which the black hat algorithm is applied. The black hat operation extracts small regions and detail features darker than the background by calculating the difference between the closing operation result and the original binary image. The black hat effect can be controlled by adjusting the convolution kernel size, iteration count, and binarization threshold. The processed grayscale image is displayed in real time on the LCD screen and the IDE virtual display interface, where dark spots and depression features are clearly highlighted.

<img class="common_img" src="../_static/media/chapter_9/section_27/media/image1.png" width="600px"  />

### 8.27.4 Program Analysis

1. The modules required by the program are imported. Among them, the `machine` module is used for hardware control, while `media.sensor`, `media.display`, and `media.media` are used for the camera interface, display interface, and media resource management respectively. `cv_lite` is an image processing extension module that includes black-hat operation interfaces, and `ulab.numpy` provides array computation functions similar to NumPy.

```python
import time, os, gc
from machine import Pin
from media.sensor import *
from media.display import *
from media.media import *
import cv_lite
import ulab.numpy as np
```

2. The program defines the image resolution parameter by setting the image height to 240 pixels and the width to 320 pixels. The parameter serves as the base dimensions for subsequent camera configuration and image processing.

```python
image_shape = [240, 320]
```

3. Camera sensor initialization is completed. A sensor instance with ID 2 is created, with output resolution set to 320 × 240 and frame rate configured at 90 fps for higher sampling performance. The `reset()` method resets the sensor, the `set_framesize()` method configures frame dimensions, and `set_pixformat()` assigns RGB888 as the pixel format. Three-channel 24-bit true-color images are therefore output by the camera hardware.

```python
sensor = Sensor(id=2, width=320, height=240,fps=90)
sensor.reset()
sensor.set_framesize(width=320, height=240)
sensor.set_pixformat(Sensor.RGB888)
```

4. Initialization logic for the LCD backlight and display module is implemented. GPIO Pin 25 is configured to output mode and pulled high to activate the LCD backlight. The display module initializes with the JD9852 driver IC at a resolution of 320 × 240, while the IDE virtual display function is enabled and JPEG compression quality is fixed at 50%.

```python
lcd_backlight = Pin(25,Pin.OUT, pull=Pin.PULL_NONE, drive=7)
lcd_backlight.value(1)
Display.init(Display.JD9852, width=320, height=240, to_ide=True, quality=50)
```

5. The program starts the camera sensor to begin image acquisition.

```python
sensor.run()
```

6. A frame rate timer object is created for subsequent FPS statistics and performance monitoring.

```
clock = time.clock()
```

7. Adjustable parameters of the Black Hat operation algorithm are configured. The `kernel_size` value equals 3 for a 3 × 3 convolution kernel, and odd values are recommended for kernel dimensions. The `iterations` parameter is set to 1 to represent a single morphological operation iteration. The `threshold_value` of 100 works as the binarization cutoff and the built-in Otsu automatic thresholding algorithm triggers automatically if this value is set to 0.

```python
kernel_size = 3
iterations = 1
threshold_value = 100
```

8. The main loop is entered and the per-frame image processing flow starts. First, `clock.tick()` is called to record a timestamp for frame rate calculation.

```python
while True:
    clock.tick()
```

9. One RGB888-format color frame is captured from the camera and converted into a NumPy array structure. The `sensor.snapshot()` method retrieves raw image objects, and `to_numpy_ref()` converts data into ulab array references for morphological processing within the `cv_lite` module.

```python
    img = sensor.snapshot()
    img_np = img.to_numpy_ref()
```

10. The RGB888 black hat operation function of the `cv_lite` module is invoked. This function accepts five parameters, including the image dimensions, RGB888 image array, convolution kernel size, iteration count, and binarization threshold. Inside the function, the RGB888 image is first converted to a grayscale image and then binarized according to the threshold. When the threshold is 0, the Otsu algorithm is applied automatically. Next, a closing operation is performed on the binary image. Finally, the difference between the closing result and the original binary image is calculated to obtain the black hat output, and the processed grayscale image array is returned. The black hat operation can extract small regions and concave features that are darker than the surrounding background.

```python
    result_np = cv_lite.rgb888_blackhat(
        image_shape,
        img_np,
        kernel_size,
        iterations,
        threshold_value
    )
```

11. A grayscale image object for display purposes is constructed via the `image.Image()` interface. Width, height and GRAYSCALE format are specified during instantiation. The `alloc=image.ALLOC_REF` parameter enables reference-based memory allocation, and `data=result_np` binds Black Hat-processed grayscale array data to the image object to eliminate data duplication and boost processing efficiency.

```python
    img_out = image.Image(image_shape[1], image_shape[0], image.GRAYSCALE,
                          alloc=image.ALLOC_REF, data=result_np)
```

12. The program displays the image processed by the black hat operation on the screen and the IDE interface, performs garbage collection to release memory, and prints the current frame rate to the console, marked as the frame rate of the black hat operation.

```python
    Display.show_image(img_out)
    gc.collect()
    print("blackhat fps:", clock.fps())
```

13. Resource cleanup logic activates upon program termination. Camera capture processes stop, the display module deinitializes, the sleep exit point enables, and a 100-millisecond delay guarantees full release of all occupied hardware resources.

```python
sensor.stop()
Display.deinit()
os.exitpoint(os.EXITPOINT_ENABLE_SLEEP)
time.sleep_ms(100)
```

## 8.28 Morphological Gradient of RGB888 Image

### 8.28.1 Experiment Introduction

This experiment uses the `cv_lite` extension module to implement morphological gradient processing of RGB888 color images. The camera captures RGB888 color images in real time, the program automatically converts them to grayscale and performs binarization, then the morphological gradient algorithm is applied to extract edges from the images.

### 8.28.2 Program Execution and Download

Locate the **28_rgb888_gradient.py** file in the [Source Code](https://drive.google.com/drive/folders/1v2sB_MTmlI0OywulR90u4EF6QBqIdRYO?usp=sharing) folder under the same directory as this document. For detailed download steps, refer to [8.3 Program Download](#anther8.3).

### 8.28.3 Program Outcome

Once the program is running, the camera captures RGB888 color images at a resolution of 320 x 240 in real time at a high frame rate of 90 fps. The `cv_lite` module converts the images to grayscale, performs binarization, and then applies the morphological gradient algorithm. The morphological gradient operation extracts the edge contour information of targets in the image by calculating the difference between the dilation result and the erosion result. The gradient effect and edge thickness can be controlled by adjusting the kernel size, the number of iterations, and the binarization threshold. The processed grayscale image is displayed on the LCD screen and the IDE virtual display interface in real time, where the contour edges of targets are clearly highlighted.

<img class="common_img" src="../_static/media/chapter_9/section_28/media/image1.png" width="600px"  />

### 8.28.4 Program Analysis

1. The modules required by the program are imported. Among them, the `machine` module is used for hardware control, while `media.sensor`, `media.display`, and `media.media` are used for the camera interface, display interface, and media resource management respectively. `cv_lite` is an image processing extension module includes morphological gradient operation interfaces, and `ulab.numpy` provides array computation functions similar to NumPy.

```python
import time, os, gc
from machine import Pin
from media.sensor import *
from media.display import *
from media.media import *
import cv_lite
import ulab.numpy as np
```

2. The program defines the image resolution parameter with an image height of 240 pixels and a width of 320 pixels, which will serve as the reference dimensions for subsequent camera configuration and image processing.

```python
image_shape = [240, 320]
```

3. Full initialization of the camera sensor is completed. A sensor instance with ID 2 is instantiated, with output resolution set to 320 × 240 and frame rate configured at 90 fps for higher sampling efficiency. The `reset()` method resets sensor hardware, the `set_framesize()` function configures frame dimensions, and `set_pixformat()` assigns the RGB888 pixel format. Three-channel 24-bit true-color frames are output by the camera hardware accordingly.

```python
sensor = Sensor(id=2, width=320, height=240,fps=90)
sensor.reset()
sensor.set_framesize(width=320, height=240)
sensor.set_pixformat(Sensor.RGB888)
```

4. Configuration logic for LCD backlight and display module is implemented. GPIO Pin 25 is set to output mode and pulled high to activate the LCD backlight. The display module initializes with the JD9852 driver IC at a resolution of 320 × 240, with the IDE virtual display function enabled and JPEG compression quality fixed at 50%.

```python
lcd_backlight = Pin(25,Pin.OUT, pull=Pin.PULL_NONE, drive=7)
lcd_backlight.value(1)
Display.init(Display.JD9852, width=320, height=240, to_ide=True, quality=50)
```

5. The program starts the camera sensor to begin capturing images.

```python
sensor.run()
```

6. A frame rate timer object is created for subsequent FPS statistics and performance monitoring.

```
clock = time.clock()
```

7. Adjustable parameters of the morphological gradient algorithm are assigned. The `kernel_size` variable takes a value of 3 to adopt a 3 × 3 convolution kernel, and odd numerical values are recommended for kernel dimensions. The `iterations` parameter is set to 1 to represent a single morphological iteration. The `threshold_value` of 100 serves as the binarization cutoff and the built-in Otsu automatic thresholding algorithm activates automatically when this parameter is set to 0.

```python
kernel_size = 3
iterations = 1
threshold_value = 100
```

8. The program enters the main loop and starts the image processing flow for each frame. First, `clock.tick()` is called to record a timestamp for frame rate calculation.

```python
while True:
    clock.tick()
```

9. One RGB888-format color frame is acquired from the camera and converted into a NumPy array structure. The `sensor.snapshot()` method retrieves raw frame objects, while `to_numpy_ref()` converts frame data into ulab array references for morphological processing within the `cv_lite` module.

```python
    img = sensor.snapshot()
    img_np = img.to_numpy_ref()
```

10. The RGB888 morphological gradient function of the `cv_lite` module is called. This function receives five parameters, namely image size, RGB888 image array, kernel size, iteration count, and binarization threshold. Inside the function, the RGB888 image is first converted to a grayscale image and then binarized according to the threshold. When the threshold is 0, the Otsu algorithm is used automatically. Dilation and erosion operations are then performed on the binary image respectively. Finally, the difference between the dilation result and the erosion result is calculated to obtain the morphological gradient result, and the processed grayscale image array is returned. The morphological gradient can effectively extract the edge contour information of the target.

```python
    result_np = cv_lite.rgb888_gradient(image_shape, img_np, kernel_size, iterations, threshold_value)
```

11. A grayscale image instance for rendering purposes is constructed via the `image.Image()` interface. Width, height and GRAYSCALE pixel format are defined during instantiation. The `alloc=image.ALLOC_REF` argument enables reference-based memory allocation, and `data=result_np` binds gradient-processed grayscale array data to the image object to eliminate redundant data copying and boost processing throughput.

```python
    img_out = image.Image(image_shape[1], image_shape[0], image.GRAYSCALE,
                          alloc=image.ALLOC_REF, data=result_np)
```

12. Display of frames processed by morphological gradient is completed on both LCD screen and IDE virtual window. Automatic garbage collection runs to release idle memory blocks, and real-time frame rate values labeled for gradient computation are printed to the system console.

```
Display.show_image(img_out)
    gc.collect()
    print("gradient fps:", clock.fps())
```

13. The code stops camera acquisition, shuts down the display module, enables the sleep exit point, and delays for 100 ms to ensure proper release of hardware resources.

```python
sensor.stop()
Display.deinit()
os.exitpoint(os.EXITPOINT_ENABLE_SLEEP)
time.sleep_ms(100)
```

## 8.29 RGB888 Image Mean Blur

### 8.29.1 Experiment Introduction

This experiment uses the `cv_lite` extension module to implement real-time image mean blur filtering. The program captures RGB888 image data through the camera, applies the mean blur algorithm to denoise the image, and displays the processed result on the LCD screen in real time while monitoring and outputting the system frame rate performance.

### 8.29.2 Program Execution and Download

Locate the **29_rgb888_mean_blur.py**  file in the [Source Code](https://drive.google.com/drive/folders/1v2sB_MTmlI0OywulR90u4EF6QBqIdRYO?usp=sharing) folder under the same directory as this document. For detailed download steps, refer to [8.3 Program Download](#anther8.3).

### 8.29.3 Program Outcome

The experiment achieves real-time mean blur filtering for camera images. With the camera configured at a resolution of 320 × 240 and 90 fps, the program runs stably and displays smoothed images processed using a 3 × 3 mean filter kernel in real time. Mean blur effectively reduces image noise and softens the visual output. Frame rate monitoring implemented by the system ensures that processing performance meets real-time requirements.

<img class="common_img" src="../_static/media/chapter_9/section_29/media/image1.png" width="600px"  />

### 8.29.4 Program Analysis

1. The module import section of the program loads all library files required for operation. `time`, `os`, `sys`, and `gc` are MicroPython standard libraries, used for time management, operating system interfaces, system functions, and garbage collection. The `Pin` class comes from the `machine` module and is used to control hardware pins. `media.sensor`, `media.display`, and `media.media` are media processing modules, responsible for camera control, display output, and resource management. `_thread` provides multithreading support, and `cv_lite` is an image processing extension module that includes computer vision algorithms such as mean blur. `ulab.numpy` provides NumPy-like array operation functionality for efficient numerical computation.

```python
import time, os, sys, gc
from machine import Pin
from media.sensor import *
from media.display import *
from media.media import *
import _thread
import cv_lite
import ulab.numpy as np
```

2. The image size parameters are defined here as 240 × 320, where the height is 240 pixels and the width is 320 pixels. These parameters will be used multiple times in subsequent image processing and display.

```python
image_shape = [240, 320]
```

3. Full initialization logic for the camera sensor module is implemented. A camera instance with ID 2 is created via the `Sensor` class, with resolution set to 320 × 240 and frame rate configured at 90 fps. The `sensor.reset()` method triggers sensor hardware reset, the `set_framesize()` function confirms frame dimension settings, and `set_pixformat()` assigns RGB888 as the pixel format. Each pixel stores color data with 24 bits (8 bits for red, green and blue channels individually).

```python
sensor = Sensor(id=2, width=320, height=240,fps=90)
sensor.reset()
sensor.set_framesize(width=320, height=240)
sensor.set_pixformat(Sensor.RGB888)
```

4. Configuration logic for the LCD display module is provided. The `Pin` class controls GPIO pin 25 for LCD backlight activation and the pin is set to output mode and pulled to high logic level. The `Display.init()` function is then called to initialize the display driver based on the JD9852 chip. The display resolution is set to 320 × 240, and since the `to_ide=True` parameter is configured during initialization, the image is also output to the IDE virtual display window. A quality value of 50 balances transmission speed and image clarity for JPEG compression.

```python
lcd_backlight = Pin(25,Pin.OUT, pull=Pin.PULL_NONE, drive=7)
lcd_backlight.value(1)
Display.init(Display.JD9852, width=320, height=240, to_ide=True, quality=50)
```

5. The program starts the camera to begin acquiring image data. The `sensor.run()` method brings the camera into the running state and starts continuously capturing image frames.

```python
sensor.run()
```

6. A frame rate timer object is instantiated for frame rate measurement and runtime performance statistics. The `time.clock()` interface returns a clock instance whose internal methods calculate the number of frames processed per second within the main loop.

```python
clock = time.clock()
```

7. The program defines the kernel size for mean blur filtering. The kernel size must be an odd number, such as 3, 5, 7, etc. Here it is set to 3, indicating a 3 × 3 filter kernel. A larger kernel produces a more obvious blurring effect but also increases the computational load.

```python
kernel_size = 3
```

8. After entering the main loop, the program continuously executes the process of image acquisition, processing, and display. This `clock.tick()` function is called at the beginning of each loop to mark the time point for subsequent frame rate calculation.

```python
while True:
    clock.tick()
```

9. One single frame is captured from the camera and converted into a NumPy array structure. The `sensor.snapshot()` method returns a raw image object of the current frame. The `img.to_numpy_ref()` function converts pixel data into a ulab ndarray reference following the HWC (Height × Width × Channels) layout, forming a 240 × 320 × 3 three-dimensional array optimized for subsequent numerical computation.

```python
img = sensor.snapshot()
img_np = img.to_numpy_ref()
```

10. The program calls the mean blur function of the `cv_lite` module to filter the image. The `cv_lite.rgb888_mean_blur_fast()`  function accepts three parameters: image size, input image array, and kernel size, and applies the mean blur algorithm to RGB888 format images. This algorithm replaces the center pixel value with the average of pixel values in the neighborhood around each pixel, thereby smoothing the image and reducing noise. After processing, a new ndarray array `denoised_np` is returned.

```python
denoised_np = cv_lite.rgb888_mean_blur_fast(
    image_shape,
    img_np,
    kernel_size
)
```

11. The processed NumPy array is re-encapsulated into an image object for display. A new image object is created via the `image.Image()` constructor with a width of 320, a height of 240, and the RGB888 pixel format. `alloc=image.ALLOC_REF` indicates that no new memory is allocated and the existing data is referenced. `data=denoised_np` sets the data source to the processed array. This method prevents data copying and improves efficiency.

```python
img_out = image.Image(image_shape[1], image_shape[0], image.RGB888,
                      alloc=image.ALLOC_REF, data=denoised_np)
```

12. The program displays the processed image on the LCD screen. The `Display.show_image()` method takes an image object as a parameter and renders it to the display device. Because `to_ide=True` is set during initialization, the image is also shown in the virtual display window of the IDE.

```
Display.show_image(img_out)
```

13. Garbage collection is performed and the current frame rate is printed. The `gc.collect()` garbage collection mechanism is actively triggered to release unused memory and prevent memory leaks. The current frame rate, measured in frames per second, is calculated and returned via `clock.fps()`, and output to the console via `print()` to facilitate system performance monitoring.

```python
gc.collect()
print("mean blur fps:", clock.fps())
```

14. The code implements resource cleanup upon program exit. When the program terminates or gets interrupted, `sensor.stop()` halts camera acquisition, and `Display.deinit()` shuts down the display module to release associated resources. `os.exitpoint(os.EXITPOINT_ENABLE_SLEEP)` configures the exit point and enables sleep mode, while `time.sleep_ms(100)` waits for 100 milliseconds to guarantee complete resource release. This segment of code does not run during normal infinite loop execution and only takes effect when the program exits abnormally or stops manually.

```python
sensor.stop()
Display.deinit()
os.exitpoint(os.EXITPOINT_ENABLE_SLEEP)
time.sleep_ms(100)
```

## 8.30 RGB888 Image Gaussian Blur

### 8.30.1 Experiment Introduction

This experiment implements real-time image Gaussian filtering on the MicroPython platform using the `cv_lite` extension module. The program captures RGB888 image data from the camera, applies the Gaussian blur algorithm for image smoothing, displays the processed results on the LCD screen in real time, and monitors and outputs the system frame rate performance.

### 8.30.2 Program Execution and Download

Locate the **30_rgb888_gaussian_blur.py**  file in the [Source Code](https://drive.google.com/drive/folders/1v2sB_MTmlI0OywulR90u4EF6QBqIdRYO?usp=sharing) folder under the same directory as this document. For detailed download steps, refer to [8.3 Program Download](#anther8.3).

### 8.30.3 Program Outcome

The experiment achieves real-time Gaussian filtering for camera images. With the camera configured at a resolution of 320 × 240 and 90 fps, the program runs stably and displays smoothed images processed with a 3 × 3 Gaussian filter kernel in real time. Compared with mean blur, Gaussian filtering delivers superior edge-preserving characteristics. It reduces image noise while retaining image details more effectively, producing frames that appear soft yet distinct. Frame rate monitoring implemented by the system ensures that processing performance meets real-time requirements.

<img class="common_img" src="../_static/media/chapter_9/section_30/media/image1.png" width="600px"  />

### 8.30.4 Program Analysis

1. The program starts with the module import section. All required libraries are imported here. `time`, `os`, `sys` and `gc` are standard MicroPython libraries used for time management, operating system interface, system functions, and garbage collection. The `Pin` class from the `machine` module controls hardware pins. `media.sensor`, `media.display` and `media.media` are media processing modules responsible for camera control, display output, and resource management. `_thread` provides multithreading support. `cv_lite` is an image processing extension module containing computer vision algorithms such as Gaussian filtering. `ulab.numpy` provides NumPy-like array operations for efficient numerical computation.

```python
import time, os, sys, gc
from machine import Pin
from media.sensor import *
from media.display import *
from media.media import *
import _thread
import cv_lite
import ulab.numpy as np
```

2. The image dimension parameter is defined by setting the size to 240 × 320 with a height of 240 pixels and a width of 320 pixels. This parameter will be used multiple times in subsequent image processing and display operations.

```python
image_shape = [240, 320]
```

3.  The camera sensor module undergoes initialization. The `Sensor` class instantiates a camera instance with ID 2 and configures its resolution to 320 × 240 and frame rate to 90 fps. `sensor.reset()` executes a reset operation on the camera. `set_framesize()` validates the frame size configuration. `set_pixformat()` sets the pixel format to RGB888. In this mode, each pixel represents color information with 24 bits (8 bits for red, green, and blue respectively).

```python
sensor = Sensor(id=2, width=320, height=240,fps=90)
sensor.reset()
sensor.set_framesize(width=320, height=240)
sensor.set_pixformat(Sensor.RGB888)
```

4. The LCD display module is initialized. First, the GPIO 25 pin is controlled through the `Pin` class to enable the LCD backlight. It is set as output mode and driven high. Then, `Display.init()` is called to initialize the display driver using the JD9852 driver chip. The display resolution is set to 320 × 240. `to_ide=True` indicates that the image is output to the IDE virtual display window. `quality=50` sets the image transmission quality to 50% to balance speed and clarity.

```python
lcd_backlight = Pin(25,Pin.OUT, pull=Pin.PULL_NONE, drive=7)
lcd_backlight.value(1)
Display.init(Display.JD9852, width=320, height=240, to_ide=True, quality=50)
```

5. The code starts the camera to begin capturing image data. The `sensor.run()` method puts the camera into the running state and starts continuously capturing image frames.

```python
sensor.run()
```

6. A frame rate timer object is created to measure and calculate the frame rate performance of image processing. `time.clock()` returns a clock object. Methods of this object can be invoked within the main loop to calculate the number of frames processed per second.

```python
clock = time.clock()
```

7. The kernel size of the Gaussian filter is defined. The kernel size must be an odd number such as 3, 5, 7, etc. Here it is set to 3, indicating a 3 × 3 Gaussian filter kernel. The larger the kernel, the more noticeable the blurring effect, but the computational cost also increases. The weights of the Gaussian kernel are calculated according to the Gaussian distribution, with the center weight being the largest and decreasing gradually toward the periphery.

```python
kernel_size = 3
```

8. The program enters the main loop and continuously executes the process of image acquisition, processing, and display. Called at the beginning of each loop, it is used to mark a timestamp for subsequent frame rate calculation.

```python
while True:
    clock.tick()
```

9. A single frame is captured from the camera and converted into the NumPy array format. `sensor.snapshot()` fetches the current image frame and returns an image object. `img.to_numpy_ref()` converts image data into a ulab ndarray reference in the HWC (Height × Width × Channels) layout, namely a 240 × 320 × 3 three-dimensional array to facilitate subsequent numerical computation.

```python
img = sensor.snapshot()
img_np = img.to_numpy_ref()
```

10. The Gaussian blur function of the `cv_lite `module is called to filter the image. The  `cv_lite.rgb888_gaussian_blur_fast()` function accepts three parameters: image dimensions, the input image array, and kernel size. It applies the Gaussian blur algorithm to an RGB888 image. The algorithm generates filter kernel weights using the Gaussian function and smooths the image through weighted averaging. Compared to mean filtering, it better preserves edge information while effectively reducing noise. After processing, a new ndarray `denoised_np` is returned.

```python
denoised_np = cv_lite.rgb888_gaussian_blur_fast(
    image_shape,
    img_np,
    kernel_size
)
```

11. The code repackages the processed NumPy array into an image object for display. It uses the `image.Image()` constructor to create a new image object with width 320, height 240, and pixel format RGB888. `alloc=image.ALLOC_REF` indicates no new memory allocation but references existing data. `data=denoised_np` specifies the data source as the processed array. This approach avoids data copying and improves efficiency.

```python
img_out = image.Image(image_shape[1], image_shape[0], image.RGB888,
                      alloc=image.ALLOC_REF, data=denoised_np)
```

12. The program displays the processed image on the LCD screen. The `Display.show_image()` method receives an image object as a parameter and renders it to the display device. Because `to_ide=True` is set during initialization, the image is also displayed in the IDE virtual display window.

```python
Display.show_image(img_out)
```

13. The program executes garbage collection and prints current FPS. `gc.collect()` actively triggers the garbage collection mechanism to free unused memory and avoid memory leaks. `clock.fps()` calculates and returns the current frame rate (frames processed per second). The value is then printed to the console via `print()` for system performance monitoring.

```python
gc.collect()
print("gaussian blur fps:", clock.fps())
```

14. This is resource cleanup code at program exit. When the program ends or is interrupted, `sensor.stop()` stops the camera capture, `Display.deinit()` closes the display module and releases related resources. `os.exitpoint(os.EXITPOINT_ENABLE_SLEEP)` sets the exit point and enables sleep mode, `time.sleep_ms(100)` waits 100 ms to ensure complete resource release. This part of the code is not executed in the normal infinite loop and only takes effect when the program exits abnormally or is manually stopped.

```
sensor.stop()
Display.deinit()
os.exitpoint(os.EXITPOINT_ENABLE_SLEEP)
time.sleep_ms(100)
```

## 8.31 RGB888 Image Histogram Calculation

### 8.31.1 Experiment Introduction

This experiment uses the `cv_lite` extension module to implement real-time RGB888 image histogram statistics. The program captures RGB888 format image data through the camera, calculates the pixel value distribution histogram for each color channel (red, green, blue), periodically outputs the gray level index with the highest pixel value frequency for each channel, and displays the original image on the LCD screen in real time.

### 8.31.2 Program Execution and Download

Locate the **31_rgb888_calc_histogram.py**  file in the [Source Code](https://drive.google.com/drive/folders/1v2sB_MTmlI0OywulR90u4EF6QBqIdRYO?usp=sharing) folder under the same directory as this document. For detailed download steps, refer to [8.3 Program Download](#anther8.3).

### 8.31.3 Program Outcome

The experiment realizes real-time histogram statistical analysis of camera images. With the camera configured at a resolution of 320 × 240 and 90 fps, the program runs stably and calculates pixel distribution across 256 grayscale levels for each of the three RGB color channels in real time. The program outputs the peak index (the pixel value with the highest occurrence frequency) of each channel every 30 frames. This function provides vital statistical data support for image color analysis, brightness evaluation and subsequent image enhancement processing.

<img class="common_img" src="../_static/media/chapter_9/section_31/media/image1.png" width="600px"  />

### 8.31.4 Program Analysis

1. First, the program module import section imports all required library files. `time`, `os`, `sys`, and `gc` are standard MicroPython libraries used for time management, operating system interface, system functions, and garbage collection. The `Pin` class from the `machine` module is used to control hardware pins. `media.sensor`, `media.display`, and `media.media` are media processing modules responsible for camera control, display output, and resource management respectively. `_thread` provides multithreading support, and `cv_lite` is an image processing extension module containing computer vision algorithms such as histogram statistics. `ulab.numpy` provides NumPy-like array operations for efficient numerical computation and data analysis.

```python
import time, os, sys, gc
from machine import Pin
from media.sensor import *
from media.display import *
from media.media import *
import _thread
import cv_lite
import ulab.numpy as np
```

2. The image size parameter is defined as 320 × 240, meaning a width of 320 pixels and a height of 240 pixels. This parameter will be used in subsequent image processing.

```python
image_shape = [320, 240]
```

3. The program initializes the camera sensor module. A camera instance with ID 2 is created using the `Sensor` class. The resolution is set to 320 × 240 and the frame rate to 90 fps. `sensor.reset()` resets the camera. `set_framesize()` confirms the frame size setting. `set_pixformat()` sets the pixel format to RGB888, where each pixel uses 24 bits (8 bits each for red, green, and blue) to represent color information.

```python
sensor = Sensor(id=2, width=320, height=240,fps=90)
sensor.reset()
sensor.set_framesize(width=320, height=240)
sensor.set_pixformat(Sensor.RGB888)
```

4. The LCD display module is initialized. The `Pin` class controls GPIO pin 25 to enable the LCD backlight, which is configured as output mode and pulled high. Afterwards, `Display.init()` is invoked to initialize the display driver based on the JD9852 driver chip. The display resolution is set to 320 × 240. `to_ide=True` enables image output to the virtual display window within the IDE, and `quality=50` sets the image transmission quality to 50% to balance transmission speed and definition.

```python
lcd_backlight = Pin(25,Pin.OUT, pull=Pin.PULL_NONE, drive=7)
lcd_backlight.value(1)
Display.init(Display.JD9852, width=320, height=240, to_ide=True, quality=50)
```

5. The camera begins capturing image data. This `sensor.run()` method activates the camera to enter the running state and start continuous image frame capture.

```python
sensor.run()
```

6. A frame rate timer object and a frame counter are created. `time.clock()` returns a clock object whose methods can be called within the main loop to calculate the number of frames processed per second. The variable `count` is initialized to 0 for counting processed frames, enabling periodic output of histogram statistical results.

```python
clock = time.clock()
count = 0
```

7. Upon entering the main loop, the program continuously executes the flow of image acquisition, histogram calculation, and display. At the start of each loop, the `count` counter increments by 1, and `clock.tick()` is used to mark a time point for subsequent frame rate calculation.

```python
while True:
    count += 1
    clock.tick()
```

8. One frame is captured from the camera and transformed to the NumPy array format. The `sensor.snapshot()` method fetches the current frame and returns an image object. The `img.to_numpy_ref()` method converts image data to a ulab ndarray reference in HWC (Height × Width × Channels) arrangement. The resulting 240 × 320 × 3 three-dimensional array supports follow-up numerical computing operations.

```python
img = sensor.snapshot()
img_np = img.to_numpy_ref()
```

9. The histogram calculation function within the `cv_lite` module is invoked to perform statistical analysis on the image. The `cv_lite.rgb888_calc_histogram()` function takes two arguments: `image_shape` and `img_np ` and computes the histogram of each color channel for images in RGB888 format. The return value `hist` represents a 3 × 256 two-dimensional array. The first dimension indices 0, 1 and 2 correspond to the B, G and R channels respectively. The 256 elements on the second dimension count the pixel quantity of each grayscale level ranging from 0 to 255 within the corresponding channel.

```python
hist = cv_lite.rgb888_calc_histogram(image_shape, img_np)
```

10. The function for periodically outputting histogram peak information is implemented. When the count of `count` reaches 30, the statistical results of the three RGB channels are extracted from the histogram data. `hist[2]`, `hist[1]`, and `hist[0]` correspond to the histogram data of the red, green, and blue channels respectively. The `np.argmax()` function is used to find the index of the pixel value with the highest frequency in each channel, and the index is converted to an integer type. The peak indices of the three channels are output through a formatted string. These indices reflect the dominant tone distribution of each color channel in the image. After the output, the counter is reset to 0 to start the next 30-frame statistics cycle.

```python
if count == 30:
    r_hist = hist[2]
    g_hist = hist[1]
    b_hist = hist[0]
    r_max = int(np.argmax(r_hist))
    g_max = int(np.argmax(g_hist))
    b_max = int(np.argmax(b_hist))
    print(f"R Maximum Index: {r_max}, G Maximum Index: {g_max}, B Maximum Index: {b_max}")
    count = 0
```

11. The program displays the raw image on the LCD screen. The `Display.show_image()` method receives an image object as a parameter and renders the unprocessed raw camera image to the display device. Because `to_ide=True` is set during initialization, the image also appears in the virtual display window of the IDE.

```python
Display.show_image(img)
```

12. The code executes garbage collection to free unused memory. `gc.collect()` triggers garbage collection actively. Temporary data generated from operations such as histogram calculation is cleared promptly to prevent memory leaks and support stable long-term program operation.

```python
gc.collect()
```

13. This is resource cleanup code on program exit. When the program ends or is interrupted, `sensor.stop()` stops camera acquisition, `Display.deinit()` turns off the display module and releases related resources. `os.exitpoint(os.EXITPOINT_ENABLE_SLEEP)` sets an exit point and enables sleep mode. `time.sleep_ms(100)` waits 100 milliseconds to ensure complete resource release. This part of the code is not executed in the normal infinite loop and only takes effect when the program exits abnormally or is manually stopped.

```python
sensor.stop()
Display.deinit()
os.exitpoint(os.EXITPOINT_ENABLE_SLEEP)
time.sleep_ms(100)
```

## 8.32 RGB888 Image Corner Detection

### 8.32.1 Experiment Introduction

This experiment uses the `cv_lite` extension module to implement real-time RGB888 image corner detection. The program captures RGB888 image data through the camera, applies the Shi-Tomasi corner detection algorithm to identify feature corners in the image, draws green circle markers at the detected corner locations, and displays the annotated image on the LCD screen in real time while outputting the system frame rate and the number of detected corners.

### 8.32.2 Program Execution and Download

Locate the **32_rgb888_find_corners.py**  file in the [Source Code](https://drive.google.com/drive/folders/1v2sB_MTmlI0OywulR90u4EF6QBqIdRYO?usp=sharing) folder under the same directory as this document. For detailed download steps, refer to [8.3 Program Download](#anther8.3).

### 8.32.3 Program Outcome

The experiment achieves real-time histogram statistical analysis of camera images. With the camera configured at a resolution of 320 × 240 and 90 fps, the program runs stably and calculates pixel distribution across 256 grayscale levels for each of the three RGB color channels in real time. The program outputs the peak index, the pixel value with the highest occurrence frequency, of each channel every 30 frames. This operation provides critical statistical data support for image color analysis, brightness evaluation and subsequent image enhancement processing.

<img class="common_img" src="../_static/media/chapter_9/section_32/media/image2.png" width="600px"  />

### 8.32.4 Program Analysis

1. The first part is the module import section of the program, which imports all library files required for runtime. `time`, `os`, `sys`, and `gc` are MicroPython standard libraries, used for time management, operating system interfaces, system functions, and garbage collection respectively. The `Pin` class comes from the `machine` module and is used to control hardware pins. `media.sensor`, `media.display`, and `media.media` are media processing modules, responsible for camera control, display output, and resource management respectively. `_thread` provides multithreading support, and `cv_lite` is an image processing extension module that includes computer vision algorithms such as corner detection. `ulab.numpy` provides NumPy-like array manipulation functionality for efficient numerical computation.

```python
import time, os, sys, gc
from machine import Pin
from media.sensor import *
from media.display import *
from media.media import *
import _thread
import cv_lite
import ulab.numpy as np
```

2. The image size parameter is defined here as 240 × 320, where the height is 240 pixels and the width is 320 pixels. The parameter will be used in the subsequent corner detection process.

```python
image_shape = [240,320]
```

3. The camera sensor module is initialized. An instance of the camera with ID 2 is created via the `Sensor` class, with the resolution set to 320 × 240 and the frame rate to 90 fps. A reset operation is performed on the camera through `sensor.reset()`. The frame size setting is confirmed via `set_framesize()`. The pixel format is set to RGB888 via `set_pixformat()`, meaning each pixel uses 24 bits for color information, with 8 bits each for red, green, and blue.

```python
sensor = Sensor(id=2, width=320, height=240,fps=90)
sensor.reset()
sensor.set_framesize(width=320, height=240)
sensor.set_pixformat(Sensor.RGB888)
```

4. The LCD display module is initialized. First, the LCD backlight is turned on by controlling the GPIO 25 pin through the `Pin` class, with the pin set to output mode and high level. Then, `Display.init()` is called to initialize the display driver using the JD9852 driver chip. The display resolution is set to 320 × 240. `to_ide=True` indicates that the image is output to the IDE virtual display window. `quality=50` sets the image transmission quality to 50% to balance speed and clarity.

```python
lcd_backlight = Pin(25,Pin.OUT, pull=Pin.PULL_NONE, drive=7)
lcd_backlight.value(1)
Display.init(Display.JD9852, width=320, height=240, to_ide=True, quality=50)
```

5. The camera is started to begin image data acquisition. The `sensor.run()` method places the camera in the running state and starts continuous frame capture.

```python
sensor.run()
```

6. A frame rate timer object is created to measure and record the frame rate performance of image processing. `time.clock()` returns a clock object, and its methods can be called in the main loop to calculate the number of frames processed per second.

```python
clock = time.clock()
```

7. Adjustable parameters for corner detection are defined. `max_corners` is set to 20, limiting the detection to a maximum of 20 corners. `quality_level` is set to 0.05, serving as the Shi-Tomasi corner quality factor. This factor defines the minimum threshold of corner quality, and only points above this value are recognized as corners. A lower value leads to higher detection sensitivity but may introduce noise, and the recommended range is 0.01 to 0.1. `min_distance` is set to 20.0, which specifies a minimum spatial interval of 20 pixels between detected corners to avoid excessive corner density.

```python
max_corners       = 20
quality_level     = 0.05
min_distance      = 20.0
```

8. The program enters the main loop and continuously executes the image acquisition, corner detection, and display process. `clock.tick()` is called at the start of each loop iteration to mark a time point for subsequent frame rate calculation.

```python
while True:
    clock.tick()
```

9. A frame is captured from the camera and converted to NumPy array format. `sensor.snapshot()` acquires the current frame image and returns an image object. `img.to_numpy_ref()` converts the image data into a ulab ndarray reference in HWC format. HWC means Height × Width × Channels,  and the function yields a 240×320×3 three-dimensional array for subsequent numerical computation.

```python
img = sensor.snapshot()
img_np = img.to_numpy_ref()
```

10. The corner detection function of the `cv_lite` module is called to extract feature points from the image. The `cv_lite.rgb888_find_corners()` function receives five parameters: image dimensions, the input image array, the maximum number of corner points, the quality factor, and the minimum distance. This function applies the Shi-Tomasi corner detection algorithm to RGB888 format images. The algorithm evaluates the suitability of each pixel as a corner point by computing the minimum eigenvalue of the image gradient matrix, and selects the corner points with the highest quality that satisfy the minimum distance constraint. The return value `corners` is a one-dimensional array that stores the coordinates of all detected corner points in the format `[x0, y0, x1, y1, ...]`.

```python
corners = cv_lite.rgb888_find_corners(
    image_shape, img_np,
    max_corners,
    quality_level,
    min_distance
)
```

11. The detected corner array is traversed and visually marked on the image. The corner array is iterated with a step size of 2 via `range(0, len(corners), 2)`, and each iteration retrieves a pair of x and y coordinates. A green filled circle with a radius of 3 pixels is drawn at each corner position using the `img.draw_circle()` method. The color parameter `(0, 255, 0)` represents pure green, and `fill=True` indicates that the circle interior is filled. This clearly marks all detected corner positions on the original image.

```python
for i in range(0, len(corners), 2):
    x = corners[i]
    y = corners[i + 1]
    img.draw_circle(x, y, 3, color=(0, 255, 0), fill=True)
```

12. The code displays the annotated image on the LCD screen. The `Display.show_image()` method takes the `img` object as a parameter and renders the image with corner markers to the display device. Since `to_ide=True` is set during initialization, the image is also displayed in the virtual display window of the IDE.

```python
Display.show_image(img)
```

13. Garbage collection is executed, and the current frame rate and corner count information is printed. `gc.collect()` actively triggers the garbage collection mechanism to release unused memory and prevent memory leaks. `clock.fps()` calculates and returns the current frame rate, and `len(corners) // 2` obtains the total number of detected corners by integer division by 2, since each corner is represented by two coordinate values. The information is output to the console via `print()` to facilitate monitoring of system performance and detection effectiveness.

```python
gc.collect()
print("fps:", clock.fps(), "| corners:", len(corners) // 2)
```

14. The following is resource cleanup code at program exit. When the program ends or is interrupted, `sensor.stop()` stops camera acquisition, and `Display.deinit()` closes the display module and releases related resources. `os.exitpoint(os.EXITPOINT_ENABLE_SLEEP)` sets the exit point and enables sleep mode, and `time.sleep_ms(100)` waits for 100 ms to ensure the resources are fully released. This part of the code is not executed in the normal infinite loop and only takes effect when the program exits abnormally or is manually stopped.

```python
sensor.stop()
Display.deinit()
os.exitpoint(os.EXITPOINT_ENABLE_SLEEP)
time.sleep_ms(100)
```

## 8.33 RGB888 Image Distortion Correction

### 8.33.1 Experiment Introduction

This experiment uses the `cv_lite` extension module to implement real-time image distortion correction. The program captures image data in RGB888 format through the camera and applies the pre-calibrated camera intrinsic matrix and distortion coefficients for de-distortion processing. This eliminates radial and tangential distortion caused by the lens and restores the deformed image to an ideal image conforming to the pinhole camera model. The corrected results are displayed on the LCD screen in real time, while the system frame rate performance is monitored.

### 8.33.2 Program Execution and Download

Locate the **33_rgb888_undistort.py**  file in the [Source Code](https://drive.google.com/drive/folders/1v2sB_MTmlI0OywulR90u4EF6QBqIdRYO?usp=sharing) folder under the same directory as this document. For detailed download steps, refer to [8.3 Program Download](#anther8.3).

### 8.33.3 Program Outcome

The experiment successfully achieved real-time distortion correction for camera images. At a camera configuration of 320 × 240 resolution and 90 fps, the program operates stably and eliminates the geometric distortion caused by lens distortion in real time. Camera calibration provides the intrinsic matrix with focal lengths `fx=268.95` and `fy=358.13` and principal point coordinates `cx=154.71` and `cy=125.79`, along with the distortion coefficients. These parameters enable the system to restore curved lines to straight lines and effectively correct barrel or pincushion distortion at the image edges.

Before Correction:

<img class="common_img" src="../_static/media/chapter_9/section_33/media/image3.png" width="600px"  />

After Correction:

<img class="common_img" src="../_static/media/chapter_9/section_33/media/image1.png" width="600px"  />

### 8.33.4 Program Analysis

1. The first part of the program is the module import section, where all library files required for operation are imported. `time`, `os`, and `gc` are standard MicroPython libraries, used for time management, operating system interfaces, and garbage collection respectively. The `Pin` class comes from the `machine` module and is used to control hardware pins. `media.sensor`, `media.display`, and `media.media` are media processing modules, responsible for camera control, display output, and resource management respectively. `cv_lite` is an image processing extension module that contains computer vision algorithms such as distortion correction. `ulab.numpy` provides NumPy-like array operation functionality for efficient numerical computation.

```python
import time, os, gc
from machine import Pin
from media.sensor import *
from media.display import *
from media.media import *
import cv_lite
import ulab.numpy as np
```

2. The image size parameters are set to 240 × 320, that is, a height of 240 pixels and a width of 320 pixels. These parameters will be used in the subsequent distortion correction process.

```python
image_shape = [240, 320]
```

3. The camera sensor module is initialized by creating a camera instance with ID 2 through the `Sensor` class. The resolution is set to 320 × 240, and the frame rate is set to 90 fps. The camera is reset via `sensor.reset()`, the frame size setting is confirmed via `set_framesize()`, and the pixel format is set to RGB888, which uses 24 bits per pixel with 8 bits allocated to each of the red, green, and blue channels to represent color information.

```python
sensor = Sensor(id=2, width=320, height=240,fps=90)
sensor.reset()
sensor.set_framesize(width=320, height=240)
sensor.set_pixformat(Sensor.RGB888)
```

4. The code initializes the LCD display module. First, it controls GPIO 25 through the `Pin` class to enable the LCD backlight, sets it to output mode, and drives it high. Then `Display.init()` is called to initialize the display driver, which uses the JD9852 driver chip. The display resolution is set to 320 × 240. `to_ide=True` specifies that the image is output to the IDE virtual display window, and `quality=50` sets the image transfer quality to 50% to balance speed and clarity.

```python
lcd_backlight = Pin(25,Pin.OUT, pull=Pin.PULL_NONE, drive=7)
lcd_backlight.value(1)
Display.init(Display.JD9852, width=320, height=240, to_ide=True, quality=50)
```

5. The camera is started to begin image data collection. The `sensor.run()` method places the camera into the running state and begins continuous image frame capture.

```python
sensor.run()
```

6. The code involves definition of the camera intrinsic matrix. `camera_matrix` is a list of 9 elements representing the 3 × 3 camera intrinsic matrix stored in row-major order. The matrix contains intrinsic parameters such as the focal lengths `fx = 268.95` and `fy = 358.13`, and the principal point coordinates `cx = 154.71` and `cy = 125.79`. These parameters are obtained through camera calibration performed by capturing a checkerboard calibration board. They describe the optical characteristics of the camera and are essential for distortion correction.

> [!Note]
>**The calculation method for the camera intrinsic matrix and the distortion coefficients mentioned below is described in [8.33.5 Course Extension](#p8-33-5). The parameters here are pre-computed test values that can be used directly.**

```python
camera_matrix = [
    268.9491941446984, 0.0, 154.7096143872761,
    0.0, 358.1287954210793, 125.78569823619546,
    0.0,0.0,1.0
]
```

7.  Camera distortion coefficients are defined. `dist_coeffs` is a list containing 5 elements, representing the camera's radial distortion coefficients (k1, k2, k3) and tangential distortion coefficients (p1, p2). Radial distortion causes barrel or pincushion deformation in the image, while tangential distortion causes image tilt. These parameters are obtained through camera calibration and are used to mathematically model the distortion characteristics of the lens. `dist_len` records the number of distortion coefficients and is used to specify the complexity of the distortion model in subsequent function calls.

```python
dist_coeffs = [0.1174834434818129,-0.7622091285846185,-0.0008979245127038697,0.0004563816400604911,0.6372298101857357]
dist_len = len(dist_coeffs)
```

8. A frame rate timer object is created to measure and count the frame rate performance of image processing. `time.clock()` returns a clock object, and the method can be called in the main loop to calculate the number of frames processed per second.

```python
clock = time.clock()
```

9. The program enters the main loop and continuously executes the process of image acquisition, distortion correction, and display. `clock.tick()` is called at the beginning of each loop to mark the time point for subsequent frame rate calculation.

```
while True:
    clock.tick()

```

10. A frame is captured from the camera and converted to NumPy array format. The current frame image is acquired through `sensor.snapshot()` and an image object is returned. `img.to_numpy_ref()` converts image data  to a ulab ndarray reference in HWC format, namely Height × Width × Channels, which is a 240 × 320 × 3 three-dimensional array that facilitates subsequent numerical computation.

```python
img = sensor.snapshot()
img_np = img.to_numpy_ref()
```

11. The distortion correction function of the `cv_lite` module is called to undistort the image. The `cv_lite.rgb888_undistort()` function accepts five parameters: image size, input image array, camera intrinsic matrix, distortion coefficients, and the number of distortion coefficients. Based on the distortion model, the function calculates the position in the original image corresponding to each output pixel, and corrects the distorted image to ideal pinhole camera imaging through inverse mapping and interpolation operations. The return value `result_np` is the corrected image array with the same size and format as the input. Two alternative methods are also commented in the program: `rgb888_undistort_fast() ` provides faster correction speed but may sacrifice some accuracy, while `rgb888_undistort_new_cam_mat()` uses an optimized camera matrix for correction to achieve better field of view coverage.

```python
result_np = cv_lite.rgb888_undistort(image_shape,img_np,camera_matrix,dist_coeffs,dist_len)
```

12. The corrected NumPy array is re-wrapped as an image object for display. A new image object is created using the `image.Image()` constructor, with a width of 320, a height of 240, and an RGB888 pixel format. `alloc=image.ALLOC_REF` indicates that no new memory is allocated but existing data is referenced, and `data=result_np` specifies the corrected array as the data source. This approach avoids data copying and improves efficiency.

```python
img_out = image.Image(image_shape[1], image_shape[0], image.RGB888,
                      alloc=image.ALLOC_REF, data=result_np)
```

13. The code displays the corrected image on the LCD screen. The `Display.show_image()` method receives an image object as a parameter and renders the undistorted image to the display device. Since `to_ide=True` is set during initialization, the image is also displayed in the IDE virtual display window.

```python
Display.show_image(img_out)
```

14. Garbage collection is performed and the current frame rate is printed. Garbage collection is actively triggered through `gc.collect()` to release memory that is no longer in use and prevent memory leaks. `clock.fps()` calculates and returns the current frame rate, which is the number of frames processed per second. The frame rate is output to the console through `print()` to facilitate monitoring of the distortion correction processing performance.

```python
gc.collect()
print("undistort fps:", clock.fps())
```

15. The following is resource cleanup code at program exit. When the program ends or is interrupted, `sensor.stop()` stops camera acquisition, and `Display.deinit()` shuts down the display module and releases related resources. `os.exitpoint(os.EXITPOINT_ENABLE_SLEEP)` sets the exit point and enables sleep mode, and `time.sleep_ms(100)` waits for 100 ms to ensure complete resource release. This part of the code is not executed in the normal infinite loop and only takes effect when the program exits abnormally or is stopped manually.

```python
sensor.stop()
Display.deinit()
os.exitpoint(os.EXITPOINT_ENABLE_SLEEP)
time.sleep_ms(100)
```

<p id ="p8-33-5"></p>

### 8.33.5 Course Extension

1. The WonderMK module uses the GC2093 camera module, which has an 80° field of view and belongs to the **normal camera** type. The barrel/pincushion distortion produced during imaging is minimal.
2. It should be Noted that due to manufacturing tolerances and individual lens variations among different cameras, even when the camera models are identical, the intrinsic parameter matrix and distortion coefficients cannot be universally applied across cameras. The parameters provided in the examples are reference values only, which can produce approximate results on cameras of the same type. To achieve optimal results, these two sets of parameters must be obtained through self-calibration.
3. To obtain the intrinsic parameter matrix and distortion coefficients of the camera, **camera calibration** is required. The most classic approach is the checkerboard calibration method.
4. In this section, the camera calibration is performed based on the open-source project [dyfcalid/CameraCalibration](https://github.com/dyfcalid/CameraCalibration/). The source code for camera intrinsic parameter calibration can be found directly at the path [**Appendix\1. Camera Calibration Source Code\intrinsicCalib**](https://drive.google.com/drive/folders/1ti1NgtBHSXTALy8XQuxO3uH49ay9kqBe?usp=sharing), and VS Code can be opened from this path.
5. Click the top menu bar, and navigate to **Terminal >** **New Terminal**.

<img class="common_img" src="../_static/media/chapter_9/section_33/media/image4.png" width="800px"  />

6. Next, in the newly opened terminal, enter the corresponding `pip` command below to download the required library.

```bash
pip install opencv-python
```

<img class="common_img" src="../_static/media/chapter_9/section_33/media/image5.png" width="800px"   />

7. Open the **Appendix\2. Calibration Checkerboard Electronic Version.pdf** file to view a 10 x 7 black-and-white checkerboard with 9 x 6 interior corners.

> [!Note]
>**The width and height of the checkerboard, expressed as interior corner counts, refer to the number of interior corners where black and white squares intersect. In both width and height dimensions, the interior corner count equals the number of squares minus one.**

8. Power on the WonderMK module and switch to GUI mode.

> [!Note]
>**The specific operation method is detailed in [Section 1.8.2 Switching CanMV IDE Program Running Mode to GUI Mode](), and is not elaborated here.**

9. Open the photo function icon in the GUI, point it at a black-and-white checkerboard, and take 30 image samples from different angles.

> [!Note]
>
>* **When capturing, ensure each image includes the complete black-and-white checkerboard.**
>* **When capturing, keep the image materials as simple as possible and avoid including too many other objects.**
>* **Alternatively, print this file in A4 format and use the module to capture photos of the paper checkerboard. Ensure the paper is flat and not curved during capture.**

10. After the capture is complete, connect the module to the computer using a Type-C cable, locate the saved image files in the module's **data\Photos** path, then copy and paste them to the **Appendix\1. Camera Calibration Source Code\intrinsicCalib\data** path.
> [!Note]
>**Before pasting, clear the existing image files in the Appendix\1. Camera Calibration Source Code\intrinsicCalib\data path.**

<img class="common_img" src="../_static/media/chapter_9/section_33/media/image6.png" width="800px"   />

<img class="common_img" src="../_static/media/chapter_9/section_33/media/image7.png" width="800px"   />

11. After completing the paste, rename the image assets in the path **Appendix\1. Camera Calibration Source Code\intrinsicCalib\data** with the unified name prefix **img_raw**.  
> [!Note]  
>
>**Examples of actual file naming include img_raw1.png and img_raw_1.png.**

12. After completing the renaming, return to VS Code and enter the following command in the terminal to start camera calibration and output the corresponding parameters.

> [!Note]
>**For a detailed explanation of the intrinsicCalib.py file, including code comments and parameter definitions, refer to the original project [intrinsicCalib.ipynb](https://github.com/dyfcalid/CameraCalibration/blob/master/IntrinsicCalibration/intrinsicCalib.ipynb), which is not elaborated here.**


```bash
python intrinsicCalib.py -input image  -type normal  -path ./data/  -image img_raw  -mode auto  -fw 320  -fh 240  -bw 9  -bh 6  -size {Side length of single checkerboard square (unit: mm, integer input)}  -num 30
```

13. After the computation is complete, the terminal outputs something similar to the following figure, where **Camera Matrix** is the intrinsic matrix, **Distortion Coefficient** is the distortion coefficient, and **Reprojection Error** is the reprojection error, which is not used here.

<img class="common_img" src="../_static/media/chapter_9/section_33/media/image8.png" width="1200px"   />



## 8.34 RGB888 Image PnP Distance Calculation

### 8.34.1 Experiment Introduction

This experiment is based on the MicroPython platform and implements real-time RGB888 image color block detection and distance estimation using the `cv_lite` extension module. The program captures image data in RGB888 format through the camera, detects color block regions of specific colors based on color thresholds, and uses the PnP (Perspective-n-Point) algorithm combined with camera intrinsic parameters and distortion coefficients to calculate the actual distance between the color block and the camera. Finally, detection boxes and distance information are drawn on the image and displayed in real time on the LCD screen.

### 8.34.2 Program Execution and Download

Locate the **34_rgb888_pnp_distance.py**  file in the [Source Code](https://drive.google.com/drive/folders/1v2sB_MTmlI0OywulR90u4EF6QBqIdRYO?usp=sharing) folder under the same directory as this document. For detailed download steps, refer to [8.3 Program Download](#anther8.3).

### 8.34.3 Program Outcome

> [!Note]
>
>* **During actual operation, it is recommended to select a darker color for better recognition results.**
>* **Before operation, the actual size of the detected color block must be measured and modified at the corresponding position in the example code. Otherwise, the measurement results will show obvious deviations. The modification position is detailed in point 9 of the program analysis below.**

The experiment successfully achieved real-time color block detection and 3D distance measurement from camera images. With a camera configuration of 320 × 240 resolution at 90 fps, the program runs stably and detects color block targets within the color threshold range in real time. By setting the RGB color ranges (R: 120-255, G: 0-50, and B: 0-50), along with a minimum area threshold of 10 pixels, the system accurately identifies red objects. Combining the camera calibration parameters with the actual color block dimensions of 17.62 cm in width and 7.88 cm in height, the PnP algorithm calculates the true distance from the color block to the camera and displays the distance value above the detection bounding box. This provides precise spatial perception for applications such as robot visual positioning and automatic grasping.

<img class="common_img" src="../_static/media/chapter_9/section_34/media/image1.png" width="600px"  />

### 8.34.4 Program Analysis

1. The first part is the module import section, where all library files required for operation are imported. `time`, `os`, `sys`, and `gc` are MicroPython standard libraries, used for time management, operating system interfaces, system functions, and garbage collection respectively. The `Pin` class comes from the `machine` module and is used for controlling hardware pins. `media.sensor`, `media.display`, and `media.media` are media processing modules, responsible for camera control, display output, and resource management respectively. `_thread` provides multithreading support, and `cv_lite` is an image processing extension module that includes computer vision algorithms such as color block detection and distance estimation. The `ulab.numpy` module provides array operation functions similar to NumPy for efficient numerical computation.

```python
import time, os, sys, gc
from machine import Pin
from media.sensor import *
from media.display import *
from media.media import *
import _thread
import cv_lite
import ulab.numpy as np
```

2. The image size parameter is defined here as 240 × 320 pixels, that is, a height of 240 pixels and a width of 320 pixels. This parameter will be used in subsequent color block detection and distance estimation.

```python
image_shape = [240, 320]
```

3. The camera sensor module is initialized. A camera instance with ID 2 is created through the `Sensor` class, with the resolution set to 320 × 240 and the frame rate to 90 fps. The camera is reset through `sensor.reset()`. The frame size setting is confirmed through `set_framesize()`. The pixel format is set to RGB888 through `set_pixformat()`, which represents color information using 24 bits per pixel, with 8 bits allocated to each of the red, green, and blue channels.

```python
sensor = Sensor(id=2, width=320, height=240,fps=90)
sensor.reset()
sensor.set_framesize(width=320, height=240)
sensor.set_pixformat(Sensor.RGB888)
```

4. LCD display module is initialized. First, the GPIO 25 pin is controlled via the `Pin` class to enable the LCD backlight, and the pin is configured as an output and is set to a high level. Then, the display driver is initialized by calling `Display.init()`, which uses the JD9852 driver chip and sets the display resolution to 320 × 240. `to_ide=True` indicates that the image is output to the virtual display window of the IDE, and `quality=50` sets the image transmission quality to 50% to balance speed and clarity.

```
lcd_backlight = Pin(25,Pin.OUT, pull=Pin.PULL_NONE, drive=7)
lcd_backlight.value(1)
Display.init(Display.JD9852, width=320, height=240, to_ide=True, quality=50)
```

5. The camera is started to begin image data acquisition. The `sensor.run()` method places the camera into the running state and starts continuous image frame capture.

```python
sensor.run()
```

6. The parameters for color block detection are defined as follows. `threshold` is a list containing 6 elements, which defines the color threshold range in the format `[Rmin, Rmax, Gmin, Gmax, Bmin, Bmax]`. It is set to `[120, 255, 0, 50, 0, 50]`, meaning that pixels with a red component in the range 120-255, a green component in the range 0-50, and a blue component in the range 0-50 are detected, i.e., red objects are mainly detected. `min_area` is set to 10, indicating that only color blocks with an area greater than or equal to 10 pixels are considered valid targets, which is used to filter out noise. `kernel_size` is set to 1, representing the kernel size of morphological operations, namely erosion and dilation, which is used to remove small noise points and smooth color block boundaries.

```python
threshold = [120, 255, 0, 50, 0, 50]
min_area = 10
kernel_size = 1
```

7. The camera intrinsic matrix is defined. `camera_matrix` is a list of 9 elements, representing the 3 × 3 camera intrinsic matrix, stored in row-major order. The matrix contains parameters such as focal lengths `fx = 268.95` and `fy = 358.13`, and principal point coordinates `cx = 154.71` and `cy = 125.79`. These parameters are obtained through camera calibration and are used to convert pixel coordinates to coordinates in the normalized camera coordinate system.

> [!Note]
>**The method for calculating and obtaining the camera intrinsic matrix and the distortion coefficients mentioned below is described in [8.33.5 Course Extension](#p8-33-5). The parameters provided here are test values pre-calculated by the company and can be used directly.**


```python
camera_matrix = [
    268.9491941446984, 0.0, 154.7096143872761,
    0.0, 358.1287954210793, 125.78569823619546,
    0.0,0.0,1.0
]
```

8. The camera distortion coefficients are defined. `dist_coeffs` is a list of 5 elements representing the radial distortion coefficients k1, k2, k5 and tangential distortion coefficients p1, p2 of the camera. These parameters are used to correct the geometric distortion of images caused by lens distortion. `dist_len` records the number of distortion coefficients and is used to specify the complexity of the distortion model in subsequent function calls.

```python
dist_coeffs = [0.1174834434818129,-0.7622091285846185,-0.0008979245127038697,0.0004563816400604911,0.6372298101857357]
dist_len = len(dist_coeffs)
```

9. The code defines the actual physical size of the detection target. It sets `roi_width_real` and `roi_height_real` to 17.62 cm and 7.88 cm, respectively, representing the width and height of the detected color block in the real world. These parameters are key inputs for the PnP algorithm to calculate the distance. Based on the known physical size and the pixel size in the image, the distance between the object and the camera can be derived.

```python
roi_width_real = 17.62
roi_height_real = 7.88
```

10. A frame rate timer object is created to measure and track the frame rate performance of image processing. `time.clock()` returns a `clock` object and its methods are called in the main loop to calculate the number of frames processed per second.

```python
clock = time.clock()
```

11. The program enters the main loop and continuously executes the processes of image acquisition, color block detection, distance estimation, and display. `clock.tick()` is called at the beginning of each loop iteration to mark a time point for subsequent frame rate calculation.

```python
while True:
    clock.tick()
```

12. A single frame is captured from the camera and converted into a NumPy array format. The current frame image is obtained through `sensor.snapshot()` and an image object is returned. `img.to_numpy_ref()` converts the image data into a ulab ndarray reference in HWC format, denoting Height × Width × Channels and producing a 240 × 320 × 3 three-dimensional array for subsequent numerical computation.

```python
img = sensor.snapshot()
img_np = img.to_numpy_ref()
```

13. The color block detection function of the `cv_lite` module is invoked to perform target recognition on the image. The `cv_lite.rgb888_find_blobs()` function accepts five parameters: image size, input image array, color threshold, minimum area, and morphological kernel size. It performs color segmentation and connected component analysis on RGB888-format images. The function first generates a binary mask based on the color threshold, then removes noise through morphological operations, and finally extracts all connected components that meet the area requirement. The return value `blobs` is a one-dimensional array that stores the bounding box information of all detected color blocks, including top-left corner coordinates, width, and height, in the format [x0, y0, w0, h0, x1, y1, w1, h1, ...].

```
blobs = cv_lite.rgb888_find_blobs(image_shape, img_np, threshold, min_area, kernel_size)
```

14. The system determines whether a color block is detected. If at least one color block is detected, subsequent processing is performed. A valid detection result is determined by checking whether the length of the `blobs` array is greater than 0.

```python
if len(blobs) > 0:
```

15. The ROI information of the first detected color block is extracted. From the `blobs` array, the first 4 elements are obtained, corresponding to the x-coordinate, y-coordinate, width, and height of the first color block, and are combined into a list `roi`. This ROI serves as the input region for distance estimation.

```python
roi = [blobs[0], blobs[1], blobs[2], blobs[3]]
```

16. The PnP distance estimation function of the `cv_lite` module is called to calculate the actual distance of the color block. The `cv_lite.rgb888_pnp_distance()` function accepts eight parameters: image size, input image array, ROI region, camera intrinsic matrix, distortion coefficients, number of distortion coefficients, actual width, and actual height. The function uses the PnP algorithm. Based on the position and dimensions of the color block in the image, combined with the camera calibration parameters and the actual object dimensions, the algorithm solves the three-dimensional position of the object in the camera coordinate system and returns the distance value from the object center point to the camera.

```python
distance = cv_lite.rgb888_pnp_distance(
    image_shape, img_np, roi,
    camera_matrix, dist_coeffs, dist_len,
    roi_width_real, roi_height_real
)
```

17. Visual annotations of the detection results are drawn on the image. The `img.draw_rectangle()` method is used to draw a red rectangle at the color block position, with the parameters in the order of x coordinate, y coordinate, width, height, color, and line width, where `thickness=2` indicates a border width of 2 pixels. The `img.draw_string_advanced()` method is used to draw the distance text 20 pixels above the rectangle, with the parameters in the order of x coordinate, y coordinate, font size, text content, and color. The calculated distance value is converted to a string for display, enabling intuitive viewing of the measurement results.

```python
img.draw_rectangle(roi[0], roi[1], roi[2], roi[3], color=(255, 0, 0), thickness=2)
img.draw_string_advanced(roi[0], roi[1] - 20, 32, str(distance), color=(255, 0, 0))
```

18. The code displays the annotated image on the LCD screen. The `Display.show_image()` method receives the image object as a parameter and renders the image with detection boxes and distance information to the display device. Because `to_ide=True` is set during initialization, the image is also displayed in the virtual display window of the IDE.

```python
Display.show_image(img)
```

19. Garbage collection is performed, and the current frame rate is printed. The `print()` outputs the current frame rate information to the console for system performance monitoring. The garbage collection mechanism is actively triggered through `gc.collect()` to release unused memory, prevent memory leaks, and ensure long-term stable program operation.

```python
print("findblobs:", clock.fps())
gc.collect()
```

20. This is resource cleanup code at program exit. When the program ends or is interrupted, `sensor.stop()` stops camera acquisition, `Display.deinit()` closes the display module, and releases related resources. `os.exitpoint(os.EXITPOINT_ENABLE_SLEEP)` sets the exit point and enables sleep mode, and `time.sleep_ms(100)` waits for 100 ms to ensure complete resource release. This part of the code is not executed in the normal infinite loop and only takes effect when the program exits abnormally or is manually stopped.

```python
sensor.stop()
Display.deinit()
os.exitpoint(os.EXITPOINT_ENABLE_SLEEP)
time.sleep_ms(100)
```

## 8.35 Corner-Based PnP Distance Calculation for RGB888 Images

### 8.35.1 Experiment Introduction

This experiment is based on the MicroPython platform and uses the `cv_lite` extension module to implement real-time contour detection and PnP distance estimation. The program captures RGB888 image data through the camera, automatically detects rectangular contours in the image, and extracts their four corner points. The distance between the object and the camera is then calculated using the PnP algorithm combined with camera intrinsic parameters, distortion coefficients, and the actual dimensions of the target object. Finally, detection boxes, corner point markers, and distance information are drawn on the image and displayed in real time on the LCD screen.

### 8.35.2 Program Execution and Download

Locate the **35_rgb888_pnp_distance_from_corners.py**  file in the [Source Code](https://drive.google.com/drive/folders/1v2sB_MTmlI0OywulR90u4EF6QBqIdRYO?usp=sharing) folder under the same directory as this document. For detailed download steps, refer to [8.3 Program Download](#anther8.3).

### 8.35.3 Program Outcome
> [!Note]
>* **During actual operation, a darker color is recommended for better recognition performance.**
>* **Before running, the actual size of the detected color block must be measured manually and modified at the corresponding position in the example code. Otherwise, the measurement results will show significant deviation. The modification position is detailed in point 8 of the program analysis below.**

The experiment successfully implemented real-time rectangular contour detection and 3D distance measurement for camera images. Under the camera configuration of 320 × 240 resolution and 90 fps, the program runs stably and automatically identifies rectangular targets in the image. The contour analysis algorithm extracts the four corner points of the rectangle. Combined with the camera calibration parameters and the actual target dimensions of 16.43 cm in width and 6.91 cm in height, the PnP algorithm accurately calculates the true distance between the object and the camera. The system displays a red detection frame, four corner points marked with white crosses, and green distance text on the image, providing reliable visual ranging capability for applications such as autonomous driving, robot navigation, and industrial measurement. When no rectangle is detected, the system displays the **No Rect Found** message.

<img class="common_img" src="../_static/media/chapter_9/section_35/media/image3.png" width="600px"  />

### 8.35.4 Program Analysis

1. The first section is the module import part, in which all library files required for operation are imported. `time`, `os`, and `gc` are standard MicroPython libraries, used for time management, operating system interfaces, and garbage collection. The `Pin` class comes from the `machine` module and is used to control hardware pins. `media.sensor`, `media.display`, and `media.media` are media processing modules, responsible for camera control, display output, and resource management. `_thread` provides multithreading support, and `cv_lite` is an image processing extension module that includes computer vision algorithms such as contour detection and distance estimation. `ulab.numpy` provides NumPy-like array operation functionality for efficient numerical computation.

```python
import time, os, gc
from machine import Pin
from media.sensor import *
from media.display import *
from media.media import *
import _thread
import cv_lite
import ulab.numpy as np
```

2. The image size parameters are defined here as 240 × 320, with a height of 240 pixels and a width of 320 pixels. These parameters are used in the subsequent contour detection and distance estimation processes.

```
image_shape = [240, 320]
```

3. The camera sensor module is initialized. An instance of the `Sensor` class with ID 2 is created, with the resolution set to 320 × 240 and the frame rate set to 90 fps. `sensor.reset()` is used to perform the reset operation on the camera, `set_framesize()` is used to confirm the frame size setting, and `set_pixformat()` is used to set the pixel format to RGB888, where each pixel uses 24 bits to represent color information, with 8 bits each for red, green, and blue.

```python
sensor = Sensor(id=2, width=320, height=240,fps=90)
sensor.reset()
sensor.set_framesize(width=320, height=240)
sensor.set_pixformat(Sensor.RGB888)
```

4. The LCD display module is initialized. The LCD backlight is enabled by controlling the GPIO 25 pin through the `Pin` class. The pin is configured as an output and driven high. Then `Display.init()` is called to initialize the display driver. The JD9852 driver chip is used, and the display resolution is set to 320×240. `to_ide=True` indicates that the image is output to the IDE virtual display window, and `quality=50` sets the image transmission quality to 50% to balance speed and clarity.

```python
lcd_backlight = Pin(25,Pin.OUT, pull=Pin.PULL_NONE, drive=7)
lcd_backlight.value(1)
Display.init(Display.JD9852, width=320, height=240, to_ide=True, quality=50)
```

5. The program starts the camera to collect image data. The `sensor.run()` method causes the camera to enter the running state and continuously capture image frames.

```python
sensor.run()
```

6. Camera intrinsic matrix is defined. `camera_matrix` is a list of 9 elements representing a 3 × 3 camera intrinsic matrix stored in row-major order. The matrix contains parameters such as the focal length `fx = 268.95` and `fy = 358.13`, and the principal point coordinates with `cx = 154.71` and `cy = 125.79`. These parameters are obtained through camera calibration using a checkerboard calibration board and are used to convert pixel coordinates into coordinates in the normalized camera coordinate system. This matrix is a key input to the PnP algorithm.

> [!Note]
>**The calculation method for the camera intrinsic matrix and the distortion coefficients mentioned below is detailed in [8.33.5 Course Extension](#p8-33-5). The parameters here are test values pre-calculated by the company and can be used directly.**


```python
camera_matrix = [
    268.9491941446984, 0.0, 154.7096143872761,
    0.0, 358.1287954210793, 125.78569823619546,
    0.0,0.0,1.0
]
```

7. The camera distortion coefficients are defined. `dist_coeffs` is a list of 5 elements, representing the radial distortion coefficients k1, k2, k5 and tangential distortion coefficients p1, p2 of the camera. These parameters are used to correct the geometric distortion of images caused by lens distortion, ensuring the accuracy of distance measurement. `dist_len` records the number of distortion coefficients, which is used to specify the complexity of the distortion model in subsequent function calls.

```python
dist_coeffs = [0.1174834434818129,-0.7622091285846185,-0.0008979245127038697,0.0004563816400604911,0.6372298101857357]
dist_len = len(dist_coeffs)
```

8. The code defines the actual physical dimensions of the detection target. `obj_width_real` and `obj_height_real` are set to 16.43 and 6.91, respectively, in centimeters, representing the width and height of the detected rectangle in the real world. The actual dimensions of the rectangular target must be pre-measured and entered here. These parameters are key inputs for the PnP algorithm to calculate distance, directly affecting the accuracy of distance estimation.

```python
obj_width_real = 16.43
obj_height_real = 6.91
```

9. A frame rate timer object is created to measure and collect frame rate performance statistics for image processing. `time.clock()` returns a clock object, and its methods can be invoked in the main loop to calculate the number of frames processed per second.

```python
clock = time.clock()
```

10. The program enters the main loop and continuously executes the process of image acquisition, contour detection, distance estimation, and display. `clock.tick()` is called at the beginning of each loop iteration to mark the timestamp for subsequent frame rate calculation.

```python
while True:
    clock.tick()
```

11. A frame is captured from the camera and converted to NumPy array format. `sensor.snapshot()` acquires the current frame image and returns an image object. `img.to_numpy_ref()` converts the image data to a ulab ndarray reference in HWC format. HWC deNotes Height × Width × Channels. This function generates a 240 × 320 × 3 three-dimensional array for subsequent numerical computation.

```python
img = sensor.snapshot()
img_np = img.to_numpy_ref()
```

12. The contour detection and PnP distance estimation function of the `cv_lite` module is called. The `cv_lite.rgb888_pnp_distance_from_corners()` function receives seven parameters: image size, input image array, camera intrinsic matrix, distortion coefficients, number of distortion coefficients, actual width, and actual height. The function first performs edge detection and contour analysis on the image, automatically identifies and extracts the four corner points of the rectangular contour, and then uses the PnP algorithm combined with camera calibration parameters and the object's real dimensions to solve the three-dimensional position of the object in the camera coordinate system. The return value `res` is a result array containing three elements.

```python
res = cv_lite.rgb888_pnp_distance_from_corners(
    image_shape, img_np,
    camera_matrix, dist_coeffs, dist_len,
    obj_width_real, obj_height_real
)
```

13. The code extracts the distance, rectangle, and corners information from the returned result. `res[0]` is the estimated distance value in centimeters, representing the Euclidean distance from the object center point to the camera. `res[1]` is the minimum enclosing rectangle of the detected rectangle, in [x, y, w, h] format, that is, the top-left corner coordinate, width, and height. `res[2]` is the coordinates of the four corner points of the rectangle, in the format of a list containing four coordinate points, with each point in [x, y] format.

```
distance=res[0]
rect=res[1]
corners=res[2]
```

14. The success of the distance estimation is determined, and the corresponding visual annotations are performed. If `distance` is greater than 0, this indicates that the rectangle is detected successfully and the distance estimation is completed. Then, `draw_string_advanced()` is used to draw green distance text at the upper-left corner of the image, formatted as a centimeter value with two decimal places. `draw_rectangle()` is used to draw a red border around the detected rectangle with a line width of 2 pixels. `draw_cross()` is used to draw white cross markers at the four corner points, each with a size of 5 pixels and a line width of 2 pixels, to precisely display the corner point localization results.

```python
if distance > 0:
    img.draw_string_advanced(10, 10, 32, "Dist: %.2fcm" % distance, color=(0, 255, 0))
    img.draw_rectangle(rect[0], rect[1], rect[2], rect[3], color=(255, 0, 0), thickness=2)
    img.draw_cross(corners[0][0],corners[0][1],color=(255,255,255),size=5,thickness=2)
    img.draw_cross(corners[1][0],corners[1][1],color=(255,255,255),size=5,thickness=2)
    img.draw_cross(corners[2][0],corners[2][1],color=(255,255,255),size=5,thickness=2)
    img.draw_cross(corners[3][0],corners[3][1],color=(255,255,255),size=5,thickness=2)
```

15.  The code handles the case where no rectangle is detected. If `distance` is less than or equal to 0, no qualified rectangular contour is detected in the image. In this case, red text **No Rect Found** is drawn at the upper-left corner of the image to indicate that the target is not currently found.

```python
else:
    img.draw_string_advanced(10, 10, 32, "No Rect Found", color=(255, 0, 0))
```

16. The annotated image is displayed on the LCD screen. The `Display.show_image()` method accepts the `img` object as a parameter and renders the image with detection results to the display device. Since `to_ide=True` is set during initialization, the image is also displayed in the IDE virtual display window.

```python
Display.show_image(img)
```

17. Garbage collection is executed and the current frame rate is printed. `print()` outputs the current frame rate information to the console to facilitate system performance monitoring. The garbage collection mechanism is explicitly triggered through `gc.collect()`  to release unused memory, prevent memory leaks, and ensure long-term stable operation of the program.

```python
print("contour_pnp:", clock.fps())
gc.collect()
```

18. The following is resource cleanup code on program exit. When the program terminates or is interrupted, `sensor.stop()` stops camera capture, `Display.deinit()` closes the display module and releases related resources. `os.exitpoint(os.EXITPOINT_ENABLE_SLEEP)` sets the exit point and enables sleep mode, `time.sleep_ms(100)` waits for 100 ms to ensure resources are fully released. This code is not executed during the normal infinite loop and only takes effect when the program exits abnormally or is manually stopped.

```python
sensor.stop()
Display.deinit()
os.exitpoint(os.EXITPOINT_ENABLE_SLEEP)
time.sleep_ms(100)
```
