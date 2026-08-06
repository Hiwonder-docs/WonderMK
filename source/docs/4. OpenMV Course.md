# 4. OpenMV Course

## 4.1 Color Recognition


<p id ="anther4.1.1"></p>

### 4.1.1 Program Download (Must Read)

#### 4.1.1.1 Preparation

* **Module Connection**

1)  Connect the WonderMK vision module to the PC using a Type-C data cable as shown in the figure below.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image1.png" width="500px"  />

2) Double-click to open CanMV IDE K230.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image3.png"  />

3) Click the connection button in the lower left corner.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image4.png"  />

4) After a successful connection, the icon shown below appears at the bottom left of the CanMV IDE software.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image5.png"  />

5) If the connection exceeds 10 seconds, it is considered a connection failure. Click the cancel button. The following pop-up window appears. Click **OK**. Then recheck the connection.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image6.png"  />

#### 4.1.1.2 Program Execution and Download

The WonderMK vision module program supports two operation modes: online operation and offline operation. The following uses **FPIOA.py** as an example.

**Online operation**:  

Connect the device, then drag the script to the CanMV IDE K230 code editing area. Next, click the run button <img   src="../_static/media/chapter_2/section_1/media/image7.png"   class="inline-icon" /> at the bottom left corner to run the program online, as shown below.

> [!NOTE]
>
> **If the above program runs, the program will be lost after disconnection or shutdown and will not be saved to the vision module.**

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image8.png"  />

**Offline operation:**

1. After connecting, drag the script to the CanMV IDE K230 code editing area. Click **Tools** on the toolbar and select **Save open script to CanMV Board (as main.py)**  as shown below.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image9.png"  />

2. Then click **Yes**.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image10.png"  />

3. A prompt appears after a successful write. Click **OK**. This saves the MicroPython file to the WonderMK vision module.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image11.png"  />

With this download method, the WonderMK vision module will run the MicroPython file after power-on, enabling offline operation without connection.

<p id ="anther_4_1_3"></p>

#### 4.1.1.3 Color Threshold Setting

<p id ="anther4.1.1.3"></p>

> [!NOTE]
>
> **Next take modifying the red threshold in the file Single_color_recognition.py as an example.**

(1) Use the Online Operation Mode to Connect K230 Module

After connection, drag the file **Color_threshold_adjustment.py** from the same path to the code editing area of CanMV IDE K230. Then click the run button <img   src="../_static/media/chapter_4/section_1/media/image7.png"   class="inline-icon" /> at the bottom left corner to run the program online, as shown below.

<img class="common_img" src="../_static/media/chapter_4/section_1/media/image8.png"  />

(2) Disable Frame Buffer

Place the corresponding color blocks in front of the lens. Then click the **Disable** button in the upper right corner.

<img class="common_img" src="../_static/media/chapter_4/section_1/media/image9.png"  />

(3) Color Threshold Debugging

1)  Click the **Tools** button in the upper left corner and select **Machine Vision** > **Threshold Editor**.

<img class="common_img" src="../_static/media/chapter_4/section_1/media/image10.png"  />

2) Select the **Frame Buffer**.

    <img class="common_img" src="../_static/media/chapter_4/section_1/media/image11.png"  />

3) Drag the slider so that the processed image identifies only the color expected to be recognized. In the recognition result on the right, only the image area of the expected color appears white, while all other areas appear black.

> [!NOTE]
>
> **The black area indicates unrecognized regions where the current LAB thresholds do not detect the color of these areas. The white area indicates recognized regions where the current LAB thresholds can detect the color of these areas.**

<img class="common_img" src="../_static/media/chapter_4/section_1/media/image12.png"  />

(4) Modify the Recognition Color Threshold

1) Copy the debugged LAB threshold.

<img class="common_img" src="../_static/media/chapter_4/section_1/media/image13.png"  />

2. Drag the script **Single_color_recognition.py** into CanMV IDE and copy the corresponding threshold from the red box into the red threshold of the program.

<img class="common_img" src="../_static/media/chapter_4/section_1/media/image24.png"  />



### 4.1.2 Single Color Recognition

#### 4.1.2.1 Experiment Overview

This section uses a program to learn the color recognition function of the K230 vision module. The program sets a threshold in advance to outline objects matching that threshold.

#### 4.1.2.2 Color Threshold Adjustment

Open CanMV IDE and use the online connection method to adjust the color threshold. For specific download steps, refer to [4.1.1.3 Color Threshold Setting](#anther4.1.1.3).

#### 4.1.2.3 Program Execution and Download

Locate the **Single_color_recognition.py** file in the [02 Source Code](https://drive.google.com/drive/folders/1AMVf2Z29HD-Kg9VeIG27WbE1ncJjraBq?usp=sharing) folder located in the same directory as this document. For detailed download steps, refer to [4.1.1 Program Download](#anther4.1.1).

#### 4.1.2.4 Program Outcome

Real-time video is displayed on the screen. When a red object enters the field of view, it is marked with a cross and a frame in the corresponding color.

<img class="common_img" src="../_static/media/chapter_4/section_1/media/image19.png"/>

#### 4.1.2.5 Program Analysis

* **Import Corresponding Library Files**

```py
import time                         # import Micropython time module
from machine import Pin             # import Pin class from machine module for LCD backlight control
from media.sensor import *          # import camera sensor module
from media.display import *         # import display module
from media.media import *           # import media manager module
```

- **Global Variable and Color Threshold Settings**

```py
# Define a global variable to prevent it from being recycled
lcd_backlight = None				# Used to save the LCD backlight control pin object

thresholds = [
    (0, 100, 29, 127, 3, 127),      # Red threshold
    (30, 100, -64, -8, 50, 70),     # Green threshold
    (0, 100, -128, -18, 1, 127)     # Blue threshold
]
```

1)  `lcd_backlight = None`: Define the object used to save the LCD backlight control pin.

2)  `thresholds`: This list contains threshold definitions for three colors in the format ` (L Min, L Max, A Min, A Max, B Min, B Max)`. These definitions are specified in the LAB color space.

3)  `thresholds[0]`: `(0, 100, 29, 127, 3, 127)` is the red threshold.

4)  `thresholds[1]`: `(30, 100, -64, -8, 50, 70)` is the green threshold.

5)  `thresholds[2]`: `(0, 100, -128, -18, 1, 127)` is the blue threshold.

* **LCD Display Initialization**

```py
DISPLAY_WIDTH = 320		# Define screen width resolution as 320
DISPLAY_HEIGHT = 240	# Define screen height resolution as 240

def init_display():		# Display initialization function
    global lcd_backlight  # Declare modifying a global variable
    Display.init(	# Display driver initialization function
        Display.JD9852,	# Specify display type as JD9852
        width=DISPLAY_WIDTH,	
        height=DISPLAY_HEIGHT,	# Set resolution
        to_ide=True				# Set display to IDE virtual display as True
    )
    lcd_backlight = Pin(25, Pin.OUT, pull=Pin.PULL_NONE, drive=7)	# Define backlight pin as output mode, no pull-up or pull-down, drive strength 7
    lcd_backlight.value(1)			# Set output to high level, turn on backlight
    print(f"Initialize JD9852 display, resolution: {DISPLAY_WIDTH}x{DISPLAY_HEIGHT}")
    return DISPLAY_WIDTH, DISPLAY_HEIGHT

def deinit_display():	# Define screen resource release function
    Display.deinit()	# Reverse define display driver function
    print("Release display resources")
```

- **Initialize the Camera**


```py
width, height = init_display()	# Get screen width and height

sensor = Sensor()				# Create camera object
sensor.reset()					# Reset camera
sensor.set_framesize(width=width, height=height)	# Set camera resolution same as screen
sensor.set_pixformat(Sensor.RGB565)					# Set image format to RGB565

MediaManager.init()		# Initialize media manager
sensor.run()			# Start camera

clock = time.clock()	# Create real-time frame rate timer
```

* **Main Loop**

```py
try:
    while True:
        clock.tick()
        img = sensor.snapshot()

        blobs = img.find_blobs([thresholds[0]],
                                       pixels_threshold=150,	# minimum pixel count
                                       area_threshold=150,		# minimum area threshold
                                       merge=True,				# merge adjacent blobs
                                       margin=20)				# allowed margin for merging
```

1)  `img = sensor.snapshot()` : Capture one frame from the camera.

2) `img.find_blobs([thresholds[0]]`: Find the red area in the image. 

* **Draw Detection Results**

```python
        if blobs:
            for b in blobs:
                # Draw rectangle and center cross
                img.draw_rectangle(b[0:4], thickness=4, color=(255, 0, 0))	# Draw rectangle at blob position
                img.draw_cross(b[5], b[6], thickness=2, color=(255, 0, 0))	# Draw cross at blob center

                # Optional: add label text
                img.draw_string_advanced(b[0], b[1] - 30, 25, "RED", color=(255, 0, 0))	# Display text "RED" above blob

        Display.show_image(img)		# Display text "RED" above blob
        print(clock.fps())			# Print current frame rate (FPS)
```

1) The program displays FPS (Frames Per Second) in real time at the top left corner of the screen.

2)  `Display.show_image(img)`: Display the image on the screen or virtual window.

3)  `print(clock.fps())`: Output FPS on the terminal.

* **Exception and Resource Release**

```py
except KeyboardInterrupt:
    print("User interrupted program")
except Exception as e:
    print("Program interrupted by IDE")
finally:
    sensor.stop()		# stop camera capture
    deinit_display()	# run screen release resource function
```

1. `except KeyboardInterrupt:` Capture user interrupt, such as Ctrl + C.
2. `except Exception as e:`: Capture program interrupt triggered by IDE.
3. `finally:`: Execute the program regardless of exception.



### 4.1.3 Multi-Color Recognition

#### 4.1.3.1 Experiment Overview

This section uses a program to learn the color recognition function of the K230 vision module. The program sets a threshold in advance to outline objects matching that threshold.

#### 4.1.3.2 Color Threshold Adjustment

Open CanMV IDE and use the online connection method to adjust the color threshold. For specific download steps, refer to [4.1.1.3 Color Threshold Setting](#anther4.1.1.3).

#### 4.1.3.3 Program Execution and Download

Find the **Multiple color recognition.py** file in the [Source Code](https://drive.google.com/drive/folders/14JgBZKoEnjpMIz6X8F-BzXfw2KmMCdqS?usp=sharing) folder located in the same directory as this document. For detailed download steps, refer to [4.1.1 Program Download](#anther4.1.1).

#### 4.1.3.4 Program Outcome

Real-time video is displayed on the screen. As soon as an object in any of the colors red, green, or blue enters the field of view, it is recognized.

<img class="common_img" src="../_static/media/chapter_4/section_2/media/image19.png"  />

#### 4.1.3.5 Program Analysis

* **Import the Corresponding Library Files**

```
import time                         # import Micropython time module
from machine import Pin             # import Pin class from machine module for LCD backlight control
from media.sensor import *          # import camera sensor module
from media.display import *         # import display module
from media.media import *           # import media manager module
```

- **Global Variable, Color Threshold Setting, and Screen Display Color Definition**

```
# Define a global variable to prevent garbage collection
lcd_backlight = None

# Color recognition threshold (LAB model)
thresholds = [
    (0, 100, 29, 127, 3, 127),        # Red threshold
    (0, 100, -128, -18, 1, 127),     # Green threshold
    (19, 58, -22, 31, -50, -12)       # Blue threshold
]

colors1 = [(255, 0, 0), (0, 255, 0), (0, 0, 255)]
colors2 = ['RED', 'GREEN', 'BLUE']
```

1)  `thresholds`: This list contains threshold definitions for three colors in the format `(L Min, L Max, A Min, A Max, B Min, B Max)` defined in the LAB color space.

2)  `thresholds[0]`: `(0, 100, 29, 127, 3, 127)` is the red threshold.

3)  `thresholds[1]`: `(0, 100, -128, -18, 1, 127)` is the green threshold.

4)  `thresholds[2]`: `(19, 58, -22, 31, -50, -12)` is the blue threshold.

5)  `colors1`, `colors2` define the color values for screen display.

*   **LCD Screen Initialization**

```py
DISPLAY_WIDTH = 320		# Define screen width resolution as 320
DISPLAY_HEIGHT = 240	# Define screen height resolution as 240

def init_display():		# Display initialization function
    global lcd_backlight  # Declare modifying global variable
    Display.init(	# Display driver initialization function
        Display.JD9852,	# Specify display type as JD9852
        width=DISPLAY_WIDTH,	
        height=DISPLAY_HEIGHT,	# Set resolution
        to_ide=True				# Set display to IDE virtual display as True
    )
    lcd_backlight = Pin(25, Pin.OUT, pull=Pin.PULL_NONE, drive=7)	# Define backlight pin as output mode, no pull-up or pull-down, drive strength 7
    lcd_backlight.value(1)			# Set output to high level, turn on backlight
    print(f"Initialize JD9852 display, resolution: {DISPLAY_WIDTH}x{DISPLAY_HEIGHT}")
    return DISPLAY_WIDTH, DISPLAY_HEIGHT

def deinit_display():	# Define screen resource release function
    Display.deinit()	# Reverse define display driver function
    print("Release display resources")
```

*   **Camera Initialization**

```py
width, height = init_display()	# Get screen width and height

sensor = Sensor()				# Create camera object
sensor.reset()					# Reset camera
sensor.set_framesize(width=width, height=height)	# Set camera resolution same as screen
sensor.set_pixformat(Sensor.RGB565)					# Set image format to RGB565

MediaManager.init()		# Initialize media manager
sensor.run()			# Start camera

clock = time.clock()	# Create real-time frame rate timer
```

* **Main Loop: Image Acquisition and Color Detection**

```py
try:
        while True:
            clock.tick()	# Mark the start of a new frame
            img = sensor.snapshot()	# Capture the current frame image

            for i in range(3):	# Iterate over three colors
                blobs = img.find_blobs(	# Find color blobs in the current image
                    [thresholds[i]],	# Use the i-th color threshold
                    pixels_threshold=200,  # Filter out noise with fewer than 200 pixels
                    area_threshold=200,    # Filter out rectangles with area less than 200
                    merge=True,            # Core: merge nearby blobs into one
                    margin=15              # Merge distance, two blobs within 15 pixels are merged
                )

                if blobs:
                    for b in blobs:	# Iterate over all detected blobs
                        img.draw_rectangle(b[0:4], thickness=4, color=colors1[i])	# Draw blob rectangle
                        img.draw_cross(b[5], b[6], thickness=2)	# Draw cross at blob center
                        img.draw_string_advanced(	# Draw text on the image
                            b[0], b[1] - 35, 30,	# Text position
                            colors2[i],				# Display color name
                            color=colors1[i]		# Set color for displaying color name
                        )

            img.draw_string_advanced(				# Display FPS information at top left
                0, 0, 30,							# Top left position
                'FPS: {:.3f}'.format(clock.fps()),	# Display frame rate with three decimal places
                color=(255, 255, 255)				# Set frame rate display color
            )

            Display.show_image(img)					# Display on screen
            print(clock.fps())						# Print frame rate in CanMV terminal
```

* **Exit and Release**

```
except KeyboardInterrupt:
    print("User interrupted program")
except Exception as e:
    print("Program interrupted by IDE")
finally:
    sensor.stop()		# Stop camera capture
    deinit_display()	# Run screen release resource function
```

1. `except KeyboardInterrupt:` Capture user interrupt, such as Ctrl + C.
2. `except Exception as e:`: Capture program interrupt triggered by IDE.
3. `finally:`: Execute the program regardless of exception.



### 4.1.4 Object Counting

#### 4.1.4.1 Experiment Overview

This section uses a program to learn how to perform visual counting of yellow jumper caps based on a color threshold using the K230 vision module.

#### 4.1.4.2 Color Threshold Adjustment

Open CanMV IDE and use the online connection method to adjust the color threshold. For specific download steps, refer to [4.1.1.3 Color Threshold Setting](#anther4.1.1.3).

#### 4.1.4.3 Program Execution and Download

Locate the **object_counting.py** file in the [Source Code](https://drive.google.com/drive/folders/14JgBZKoEnjpMIz6X8F-BzXfw2KmMCdqS?usp=sharing) folder located in the same directory as this document. For detailed download steps, refer to [4.1.1 Program Download](#anther4.1.1).

#### 4.1.4.4 Program Outcome

After the program runs, the K230 module implements a counting feature based on the threshold of yellow jumper caps.

<img class="common_img" src="../_static/media/chapter_4/section_3/media/image13.png"  />

Jumper caps original image:

<img class="common_img" src="../_static/media/chapter_4/section_3/media/image20.png" width = 500 />

#### 4.1.4.5 Program Analysis

* **Import the Corresponding Library Files**

```py
import time                         # import Micropython time module
from machine import Pin             # import Pin class from machine module for controlling LCD backlight
from media.sensor import *          # import camera sensor module
from media.display import *         # import display module
from media.media import *           # import media manager module
```

* **Define Color Thresholds for Object Detection**

```python
# Color threshold for yellow jumper cap
thresholds = [(18, 72, -13, 31, 18, 83)]	# Define thresholds for yellow jumper cap

# Define a global variable to prevent garbage collection
lcd_backlight = None
```

* **LCD Display Initialization**

```py
DISPLAY_WIDTH = 320		# Define screen width resolution as 320
DISPLAY_HEIGHT = 240	# Define screen height resolution as 240

def init_display():		# Display initialization function
    global lcd_backlight  # Declare modifying a global variable
    Display.init(	# Display driver initialization function
        Display.JD9852,	# Specify display type as JD9852
        width=DISPLAY_WIDTH,	
        height=DISPLAY_HEIGHT,	# Set resolution
        to_ide=True				# Set display to IDE virtual display as True
    )
    lcd_backlight = Pin(25, Pin.OUT, pull=Pin.PULL_NONE, drive=7)	# Define backlight pin as output mode, no pull-up or pull-down, drive strength 7
    lcd_backlight.value(1)			# Set output to high level, turn on backlight
    print(f"Initialize JD9852 display, resolution: {DISPLAY_WIDTH}x{DISPLAY_HEIGHT}")
    return DISPLAY_WIDTH, DISPLAY_HEIGHT

def deinit_display():	# Define screen resource release function
    Display.deinit()	# Reverse define display driver function
    print("Release display resources")
```

* **Camera Initialization**

```py
width, height = init_display()	# Get screen width and height

sensor = Sensor()				# Create camera object
sensor.reset()					# Reset camera
sensor.set_framesize(width=width, height=height)	# Set camera resolution same as screen
sensor.set_pixformat(Sensor.RGB565)					# Set image format to RGB565

MediaManager.init()		# Initialize media manager
sensor.run()			# Start camera

clock = time.clock()	# Create real-time frame rate timer
```

* **Main Loop: Image Acquisition and Detection**

```py
try:
    while True:
        clock.tick() # Mark the start of a new frame

        img = sensor.snapshot()	# Capture the current frame
        blobs = img.find_blobs([thresholds[0]]) # Find color using the above color threshold in the current image

        if blobs:	# When the corresponding color is found
            for b in blobs:	# Iterate through all yellow jumper caps
                img.draw_rectangle(b[0:4])	# Draw a rectangle to outline the yellow jumper cap
                img.draw_cross(b[5], b[6])	# Draw a cross at the center of the jumper cap

        # Display FPS and count
        img.draw_string_advanced(
            0, 0, 30,										# Coordinates displayed at the top left corner
            f'FPS: {clock.fps():.3f}    Num: {len(blobs)}', # Frame rate displayed with three decimal places and jumper cap count
            color=(255, 255, 255)							# Define the display color as white
        )

        Display.show_image(img)		# Display on the LCD screen
        print(clock.fps())			# Print frame rate via CanMV serial port
```

* **Exit and Release**

```py
except KeyboardInterrupt:
    print("User interrupted program")
except Exception as e:
    print("Program interrupted by IDE")
finally:
    sensor.stop()		# Stop camera capture
    deinit_display()	# Run screen release resource function
```

1)  `except KeyboardInterrupt:` Capture user interrupt, such as Ctrl + C.
2)  `except Exception as e`: Capture program interrupt triggered by IDE.
3)  `finally:`: Execute the program regardless of exception.

### 4.1.5 Visual Line Following

#### 4.1.5.1 Experiment Overview

This section uses a program to learn visual line following with the K230 vision module.

#### 4.1.5.2 Color Threshold Setting

Open CanMV IDE and use the online connection method to adjust the color threshold. For specific download steps, refer to [4.1.1.3 Color Threshold Setting](#anther4.1.1.3).

#### 4.1.5.3 Program Execution and Download

Locate the **line_patrol.py** file in the [Source Code](https://drive.google.com/drive/folders/14JgBZKoEnjpMIz6X8F-BzXfw2KmMCdqS?usp=sharing) folder located in the same directory as this document. For detailed download steps, refer to [4.1.1 Program Download](#anther4.1.1).

#### 4.1.5.4 Program Outcome

The program runs to enable visual line following on the K230 vision module.

<img class="common_img" src="../_static/media/chapter_4/section_4/media/image19.png"  />

#### 4.1.5.5 Program Analysis

* **Import the Corresponding Library Files**

```py
import time, math                   # import time and math modules of Micropython
from machine import Pin             # import Pin class from machine module for controlling LCD backlight
from media.sensor import *          # import camera sensor module
from media.display import *         # import display module
from media.media import *           # import media manager module
```

- **Global Variable, Color Threshold Setting, and Screen Display Color Definition**

```py
lcd_width = 320		# Define screen width resolution
lcd_height = 240	# Define screen height resolution

# Black line threshold in LAB color space
BLACK_THRESHOLD = [(0, 24, -128, 4, -128, 7)]	# Define black line threshold

# ROI for native 320x240 resolution		
ROIS = [							# ROI (Region of Interest) settings
    (0, 200, 320, 40, 0.7),
    (0, 100, 320, 40, 0.3),
    (0, 0,   320, 40, 0.1)
]

weight_sum = sum([r[4] for r in ROIS])	# ROI (Region of Interest) settings
```

*   **LCD Screen Initialization**

```py
Display.init(			# Initialize LCD screen
    Display.JD9852,		# Specify display type
    width=lcd_width,	# Set screen width
    height=lcd_height,	# Set screen height
    to_ide=True			# Set screen to sync with IDE virtual display
)

# Turn on backlight
lcd_backlight = Pin(25, Pin.OUT, pull=Pin.PULL_NONE, drive=7)	# Initialize backlight pin as 25; output mode; no pull-up or pull-down; drive strength 7;
lcd_backlight.value(1)											# Set backlight pin to high level to turn on backlight
```

**Camera Initialization**

```py
sensor = Sensor()	# Create camera object
sensor.reset()		# Reset camera	
sensor.set_framesize(width=lcd_width, height=lcd_height)	# Set camera capture resolution same as LCD screen resolution
sensor.set_pixformat(Sensor.RGB565)							# Set pixel format

MediaManager.init()				# Initialize the media manager
sensor.run()					# Start camera

clock = time.clock()			# Create time object
fps_list = []					# Save recent frame rate
```

* **Main Loop: Image Acquisition and Color Detection**

```py
try:
    while True:
        clock.tick()	# Mark the start of a frame
        img = sensor.snapshot()		# Capture one frame image from camera

        centroid_sum = 0	# Used to accumulate weighted center point
        for r in ROIS:		# Traverse each region of interest
            blobs = img.find_blobs(		# Find color blobs in current ROI
                BLACK_THRESHOLD,		# Black threshold
                roi=r[0:4],				# Detection region
                merge=True				# Merge adjacent blobs
            )
            if blobs:					# If detected
                largest_blob = max(blobs, key=lambda b: b.pixels())	# Select the blob with the most pixels from multiple blobs
                img.draw_rectangle(largest_blob[0:4])				# Draw bounding rectangle for the blob
                img.draw_cross(largest_blob[5], largest_blob[6])	# Draw cross marker at blob center
                centroid_sum += largest_blob.cx() * r[4]			

        # FPS smoothing
        fps = max(clock.fps(), 0)					# Get current frame rate
        fps_list.append(fps)						# Save current frame rate
        if len(fps_list) > 10:
            fps_list.pop(0)
        avg_fps = sum(fps_list) / len(fps_list)		# Calculate average frame rate

        # FPS display (top right corner)
        fps_text = 'FPS: %.2f' % avg_fps	  # Construct FPS string
        img.draw_string_advanced(			  # Draw on the image
            lcd_width - 90, 2, 20,			  # Top right corner font size 20
            fps_text,					      # Text to display
            color=(255, 255, 255)       	  # Set display color to white
        )

        Display.show_image(img)					# Display the image on the LCD screen
        print("FPS: %.2f" % avg_fps)			# Print frame rate via serial in the IDE terminal
```

* **Exit and Release**

```py
except KeyboardInterrupt:
    print("User interrupted program")
except Exception as e:
    print("Program interrupted by IDE")
finally:
    sensor.stop()		# Stop camera capture
    deinit_display()	# Run screen release resource function
```

1. `except KeyboardInterrupt:` Capture user interrupt, such as Ctrl + C.
2. `except Exception as e:`: Capture program interrupt triggered by IDE.
3. `finally:`: Execute the program regardless of exception.



### 4.1.6 Color Announcement

#### 4.1.6.1 Experiment Overview

This section uses a program to learn how to identify the three colors red, green, and blue with the K230 vision module and broadcast the result through the speaker.

#### 4.1.6.2 Preparation

* Speaker Connection: Connect the speaker to the K230 vision module board.

<img class="common_img" src="../_static/media/chapter_4/section_6/media/image1.png"  width="500px" />

* Broadcast Audio Preparation: Copy the **voice_color** folder from the directory [**1. Tutorials\4. OpenMV Course\4.1 Color Recognition\03 Audio file**](https://drive.google.com/drive/folders/1FfgT7QpNGiALScvyXT8eGeSFQDOfV4iX?usp=sharing) to the directory **CanMV\sdcard**.

<img class="common_img" src="../_static/media/chapter_4/section_6/media/image20.png"/>

#### 4.1.6.3 Color Threshold Setting

Open CanMV IDE and use the online connection method to adjust the color threshold. For specific download steps, refer to [4.1.1.3 Color Threshold Setting](#anther4.1.1.3).

#### 4.1.6.4 Program Execution and Download

Find the **voice_color.py** file in the [Source Code](https://drive.google.com/drive/folders/14JgBZKoEnjpMIz6X8F-BzXfw2KmMCdqS?usp=sharing) folder under the same directory as this document. For detailed download steps, refer to [4.1.1 Program Download](#anther4.1.1).

#### 4.1.6.5 Program Outcome

After the program runs, the K230 vision module identifies the color with the largest area in the frame. Then, the identified color with the largest area is announced through the speaker.

<img class="common_img" src="../_static/media/chapter_4/section_6/media/image19.png"/>

#### 4.1.6.6 Program Analysis

* **Import the Corresponding Library Files**

```py
import time      # import time module for delay and timing
import os        # import os module for handling exit points and file paths
import _thread   # import multithreading module for parallel audio and video processing
from machine import Pin              	# import Pin class from machine for controlling hardware pins such as backlight
from media.sensor import * 				# import camera sensor module
from media.display import * 			# import display output module
from media.media import * 				# import media manager for handling low-level multimedia buffers
from media.pyaudio import * 			# import audio stream processing module
import media.wave as wave            	# import WAV format parsing module
```

* **Macro Definition for Screen Resolution and Parameter Configuration**

```py
# Define LCD screen resolution, K230 development board screen is usually 320 x 240
DISPLAY_WIDTH = 320
DISPLAY_HEIGHT = 240

# --- [Key point: amplifier enable] ---
# This step is crucial. GPIO 48 connects to the EN (Enable) pin of the onboard audio amplifier chip.
# Only by pulling it high (output 1) will the amplifier chip work and the speaker produce sound.
# Without this step, software playback is normal but hardware is muted.
try:
    # Instantiate Pin48, set to output mode, drive strength set to 7 (maximum drive)
    pin_pa = Pin(48, Pin.OUT, pull=Pin.PULL_NONE, drive=7)
    pin_pa.value(1) # Output high level, turn on amplifier
except Exception as e:
    print(f"Warning: PA Pin init failed: {e}")

# --- Color recognition thresholds (LAB color space) ---
# Format: (L_min, L_max, A_min, A_max, B_min, B_max)
# L: Lightness, A: Red-green component, B: Blue-yellow component
# These values are usually adjusted using the "Threshold Editor" tool in the IDE
COLOR_THRESHOLDS = [
    (0, 100, 29, 127, 3, 127),       # Index 0: Red threshold (A component large indicates red)
    (0, 100, -128, -18, 1, 127),     # Index 1: Green threshold (A component small indicates green)
    (19, 58, -22, 31, -50, -12)      # Index 2: Blue threshold (B component small indicates blue)
]

# Colors for drawing boxes and text on screen (RGB format)
DRAW_COLORS = [(255, 0, 0), (0, 255, 0), (0, 0, 255)]
# English labels displayed on screen
COLOR_LABELS = ['RED', 'GREEN', 'BLUE']
# Chinese prompts printed via serial port
COLOR_CHINESE = ['红色', '绿色', '蓝色']
# Corresponding audio file paths, stored on SD card
WAV_FILES = ["/sdcard/voice_color/Red.wav",
             "/sdcard/voice_color/Green.wav",
             "/sdcard/voice_color/Blue.wav"]

# --- Global variables: for inter-thread communication ---
# play_trigger: Semaphore. Main thread modifies it to tell child thread which audio to play.
# -1 means idle/no task, 0/1/2 means index of corresponding color.
play_trigger = -1

# is_playing: Mutex/status flag.
# True means child thread is busy playing, main thread should not disturb.
# False means child thread is idle and can accept new tasks.
is_playing = False
```

* **Audio Playback Subthread**

```py
def audio_worker(name):
    # Declare global variables to modify them
    global play_trigger, is_playing

    while True: # Infinite loop to keep the thread alive
        try:
            os.exitpoint() # Critical: check if IDE pressed the stop button to allow safe exit

            # Logic: if there is a play request (trigger != -1) and currently not playing
            if play_trigger != -1 and not is_playing:
                is_playing = True       # Lock to mark playing to prevent reentry
                idx = play_trigger      # Get the color index to play
                play_trigger = -1       # Reset signal immediately clear request to avoid duplicate trigger

                print(f"[Audio] Start playing: {COLOR_CHINESE[idx]}")

                filename = WAV_FILES[idx] # Get file path
                p = None
                stream = None
                wf = None

                try:
                    # Open WAV file (rb = Read Binary, binary read only mode)
                    wf = wave.open(filename, "rb")

                    # Calculate buffer size (Chunk)
                    # framerate is sample rate (e.g. 16000Hz), dividing by 25 means reading 40ms data each time
                    # This ensures smooth playback without memory overflow from reading too much or stutter from too little
                    CHUNK = int(wf.get_framerate() / 25)

                    # Instantiate PyAudio object to handle audio driver low-level interface
                    p = PyAudio()

                    # Open audio stream
                    stream = p.open(
                        format=p.get_format_from_width(wf.get_sampwidth()), # Bit depth (e.g. 16bit)
                        channels=wf.get_channels(),                         # Number of channels (mono/stereo)
                        rate=wf.get_framerate(),                            # Sample rate
                        output=True,                                        # Set to output mode
                        frames_per_buffer=CHUNK                             # Buffer size
                    )

                    stream.volume(vol=85) # Set hardware volume (0-100)

                    # --- Playback loop ---
                    data = wf.read_frames(CHUNK) # Read first chunk of data
                    while data:
                        stream.write(data)           # Write data to audio driver for playback
                        data = wf.read_frames(CHUNK) # Read next chunk
                        os.exitpoint()               # Allow IDE to force stop during playback

                    # After playback, add a short delay
                    # Because stream.write only sends data to DMA cache, to prevent tail audio from being cut off when closing immediately
                    # add 0.2 second delay to wait for hardware buffer to drain
                    time.sleep(0.2)

                except Exception as e:
                    print("Audio Play Exception:", e)
                finally:
                    # --- Resource cleanup (critical) ---
                    # Whether playback succeeds or fails, must execute here to release hardware resources
                    if stream is not None:
                        stream.stop_stream() # Stop stream
                        stream.close()       # Close stream handle
                    if p is not None:
                        p.terminate()        # Destroy PyAudio instance
                    if wf is not None:
                        wf.close()           # Close file handle

                print(f"[Audio] Done playing")
                is_playing = False # Unlock task complete allow new task

            # Thread sleeps for a short time to release CPU resources to main thread to avoid 100% CPU usage from infinite loop
            time.sleep(0.05)

        except Exception as e:
            if "exitpoint" in str(e): break # If stop signal, break out of loop to end thread
            print(f"Worker Error: {e}")
            time.sleep(0.1)
```

- **System Initialization Function**

```py
def init_system():
    # Initialize LCD display. to_ide=True means the image will also be sent to the IDE on the computer via USB for preview
    Display.init(Display.JD9852, width=DISPLAY_WIDTH, height=DISPLAY_HEIGHT, to_ide=True)

    # Pin 25 usually controls the screen backlight. Pull high to turn on the screen.
    Pin(25, Pin.OUT, pull=Pin.PULL_NONE, drive=7).value(1)

    # Initialize K230 multimedia memory pool (VB buffer) to reserve memory for camera and codec
    MediaManager.init()

    # Initialize camera sensor
    sensor = Sensor()
    sensor.reset() # Reset
    # Set resolution to match the screen
    sensor.set_framesize(width=DISPLAY_WIDTH, height=DISPLAY_HEIGHT)
    # Set pixel format to RGB565 (16-bit color), which is a common format for LCD display
    sensor.set_pixformat(Sensor.RGB565)
    sensor.run() # Start capturing images
    return sensor
```

* **Main Program**

```py
if __name__ == "__main__":
    os.exitpoint(os.EXITPOINT_ENABLE) # Enable detection of IDE stop button

    try:
        sensor = init_system() # Initialize hardware

        # Start audio sub-thread.
        # audio_worker is function name, ("AudioThread",) is tuple of arguments passed to function
        _thread.start_new_thread(audio_worker, ("AudioThread",))

        # State recording variables
        last_color = -1     # Color recognized in previous frame
        stable_count = 0    # Stability counter
        STABLE_THRESHOLD = 5 # Only trigger speech when same color recognized for 5 consecutive frames

        print("--- Voice Color System Started ---")

        while True: # Main loop
            os.exitpoint() # Check stop signal

            img = sensor.snapshot() # Capture one frame from camera

            max_area = -1    # Record maximum color block area in current frame
            current_idx = -1 # Record color index recognized in current frame
            target_b = None  # Record color block object

            # Iterate through three color thresholds
            for i in range(3):
                # find_blobs finds color blocks matching threshold
                # pixels_threshold: ignore noise with less than 1200 pixels
                # area_threshold: ignore small spots with area less than 1200
                blobs = img.find_blobs([COLOR_THRESHOLDS[i]], pixels_threshold=1200, area_threshold=1200)
                if blobs:
                    # Find largest color block in this color
                    b = max(blobs, key=lambda x: x.area())
                    # If this block is larger than any previously detected, consider it current subject
                    if b.area() > max_area:
                        max_area = b.area()
                        current_idx = i
                        target_b = b

            # If target color found in this frame
            if current_idx != -1:
                # Draw rectangle on image (x, y, w, h)
                img.draw_rectangle(target_b[0:4], thickness=3, color=DRAW_COLORS[current_idx])
                # Write color name in English above rectangle
                img.draw_string_advanced(target_b[0], target_b[1]-30, 25, COLOR_LABELS[current_idx], color=DRAW_COLORS[current_idx])

                # --- Trigger logic ---
                # Only determine whether to play when audio thread is idle
                if not is_playing:
                    if current_idx == last_color: # If current color matches previous frame
                        stable_count += 1         # Increment counter
                        # If consecutive occurrences exceed threshold (anti-jitter)
                        if stable_count >= STABLE_THRESHOLD:
                            play_trigger = current_idx # Modify global variable to notify sub-thread to play
                            stable_count = 0           # Reset after trigger to avoid continuous triggering
                    else:
                        # If color changes (e.g., red to green or flicker), reset counter
                        last_color = current_idx
                        stable_count = 0
            else:
                # If no color recognized in current frame
                if not is_playing:
                    last_color = -1
                    stable_count = 0

            # Refresh image with drawn rectangles and text to LCD screen
            Display.show_image(img)

    except Exception as e:
        if "exitpoint" not in str(e): # Filter normal exit signal
            print(f"Main Exception: {e}")
```

* **Exit and Release**

```py
    finally:
        # Resource cleanup process after program ends or encounters an error
        print("Closing resources...")
        if 'sensor' in locals(): sensor.stop() # Stop camera stream
        if p_audio: p_audio.terminate()        # Terminate audio engine
        Display.deinit()                       # Destroy display resources
        MediaManager.deinit()                  # Release multimedia memory pool
        print("System exited safely")
```



## 4.2 Code Type Identification


<p id ="anther4.2.1"></p>

### 4.2.1 Program Download (Must Read)

#### 4.2.1.1 Preparations

* **Module Connection**

1) Use a Type-C cable to connect the WonderMK vision module to the PC as shown below:

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image1.png" width="500px"  />

2. Double-click to open CanMV IDE K230.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image3.png"  />

3) Click the connection button at the bottom left.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image4.png"  />

4) Upon successful connection, the icon shown in the figure below appears in the lower left corner of the CanMV IDE software.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image5.png"  />

5. If the connection exceeds 10 seconds, it is considered a failure. Click the cancel button and the following popup window appears. Click **OK**. Then re-check the connection.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image6.png"  />

#### 4.2.1.2 Program Execution and Download

The WonderMK vision module program supports two operating modes: online operation and offline operation. The following uses **FPIOA.py** as an example.

**Online operation**:
After connection, drag the script to the code editing area of CanMV IDE K230. Then click the run button <img   src="../_static/media/chapter_2/section_1/media/image7.png"   class="inline-icon" /> at the bottom left corner to execute the program online, as shown in the figure below.

> [!NOTE]
>
> **If the above program runs, the program will be lost after disconnection or shutdown and will not be saved in the vision module.**

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image8.png" width=800  />

**Offline operation**:

1. After connecting, drag the program to the CanMV IDE K230 code editing area. Next, click **Tools** on the toolbar. Then, select **Save open script to CanMV Board (as main.py)** as shown below.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image9.png"  />

2. Next click **Yes**.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image10.png"  />

3. After a successful write, a prompt appears. Click **OK** to save the MicroPython file to the WonderMK vision module.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image11.png"  />

With this download method, the WonderMK vision module will run the MicroPython file after power-on, enabling offline operation without connection.

<p id ="anther_4_1_3"></p>

### 4.2.2 QR Code Recognition

#### 4.2.2.1 Experiment Overview

This section covers the QR code recognition function of the WonderMK vision module through programming. A two-dimensional barcode is a graphic pattern that uses specific geometric shapes distributed according to a certain rule on a plane in a two-dimensional direction, with alternating black and white areas to record data symbol information. In code compilation, it cleverly utilizes the concept of the "0" and "1" bit stream that forms the internal logical foundation of computers, employing multiple geometric forms corresponding to binary digits to represent text and numerical information. Automatic reading is performed through image input devices or photoelectric scanning devices to achieve automated information processing.

#### 4.2.2.2 Program Execution and Download

Locate the **qrcodes.py** file in the [02 Source Code](https://drive.google.com/drive/folders/1Lu0enkLLpduf-XIvWiODNcCzopzx9Y0C?usp=sharing) folder in the same directory as this document. For detailed download steps, refer to [4.2.1 Program Download](#anther4.2.1).

#### 4.2.2.3 Program Outcome

Original image:

<img class="common_img" src="../_static/media/chapter_4/section_5/media/image15.png" width="300px" />

The camera is positioned directly facing the QR code. After successful recognition, a red bounding box appears on the image, the decoded text is displayed next to the QR code, and the QR code information is printed on the serial terminal.

<img class="common_img" src="../_static/media/chapter_4/section_5/media/image13.png"/>

#### 4.2.2.4 Program Analysis

* **Import the Corresponding Library Files**

```py
import time								# Import time module for frame rate calculation
import os								# Import OS module
import gc								# Import garbage collection module

from media.sensor import Sensor			# Camera sensor class
from media.display import Display		# Display driver module
from media.media import MediaManager	# Media manager
import image							# Import image processing module
from machine import Pin    # Import Pin for backlight control
```

* **Display Configuration**

```py
DISPLAY_WIDTH = 320			# Define screen width resolution
DISPLAY_HEIGHT = 240		# Define screen height resolution
lcd_backlight = None		# Define a global variable to store backlight GPIO object

def init_display():			# Display initialization function
    global lcd_backlight	# Declare global variable
    # Modify to JD9852 initialization according to the first program
    Display.init(			# Call display module initialization function
        Display.JD9852,		# Specify LCD controller chip model as JD9852
        width=DISPLAY_WIDTH,	# Set display width and height
        height=DISPLAY_HEIGHT,
        to_ide=True				# Output display content to CanMV IDE synchronously
    )

    # Enable backlight pin control
    lcd_backlight = Pin(25, Pin.OUT, pull=Pin.PULL_NONE, drive=7)	# Initialize GPIO 25 as backlight control pin
    lcd_backlight.value(1)											# Turn on LCD backlight
    print(f"JD9852 display initialization is complete. Resolution: {DISPLAY_WIDTH}x{DISPLAY_HEIGHT}")
```

* **Define Display Release Function**

```py
def deinit_display():		# Define display release function
    Display.deinit()		# Release LCD related resources
    print("Release display resources")
```

* **Initialize Camera Parameters**

```py
# To match the display resolution, synchronously modify the sensor capture resolution
DETECT_WIDTH = DISPLAY_WIDTH		# Assign display resolution to camera resolution
DETECT_HEIGHT = DISPLAY_HEIGHT

sensor = None						# Define camera object
```

* **Main Function**

```py
try:
    sensor = Sensor(width=DETECT_WIDTH, height=DETECT_HEIGHT)		# Create camera object
    sensor.reset()													# Reset camera
    sensor.set_framesize(width=DETECT_WIDTH, height=DETECT_HEIGHT)	# Explicitly set frame size
    # JD9852 typically works with RGB565 or the buffer format mentioned in the first program
    sensor.set_pixformat(Sensor.RGB565)								# Set pixel format to RGB565

    # Call modified display initialization
    init_display()													# Initialize display (JD9852 + backlight)
    MediaManager.init()												# Initialize media manager
    sensor.run()													# Start camera capture
    fps = time.clock()												# Create frame rate timer object
    while True:
        fps.tick()													# Update frame rate timer
        img = sensor.snapshot()										# Capture a frame from camera
        # QR code detection
        for code in img.find_qrcodes():										# Find QR codes in current image
            rect = code.rect()												# Get rectangular region of QR code (x, y, w, h)
            img.draw_rectangle(rect, color=(255, 0, 0), thickness=5)		# Draw red rectangle at QR code location
            img.draw_string_advanced(rect[0], rect[1], 32, code.payload())	# Draw text at top-left corner of QR code
            print(f"Found QR code content: {code.payload()}")

        # Push captured image directly to JD9852 display
        Display.show_image(img)

        gc.collect()	# Perform garbage collection
```

* **Exit and Release**

```py
except KeyboardInterrupt:						# Capture the manual stop (Ctrl+C)
    print("User stopped")
except Exception as e:							# Catch all other exceptions
    print(f"Exception: {e}")
finally:										# Always executed
    if isinstance(sensor, Sensor):				# Check if camera object exists
        sensor.stop()							# Stop camera capture
    deinit_display()							# Release display resources
    os.exitpoint(os.EXITPOINT_ENABLE_SLEEP)		# Set system exit point
    time.sleep_ms(100)
    MediaManager.deinit()						# Release media manager resources
```



### 4.2.3 Barcode Recognition

#### 4.2.3.1 Experiment Overview

This section covers the barcode recognition function of the WonderMK vision module through programming. A barcode is a visual pattern used to represent data, encoding information through stripes or patterns of varying width and spacing.

#### 4.2.3.2 Program Execution and Download

Find the **barcode.py** file in the [Source Code](https://drive.google.com/drive/folders/1Lu0enkLLpduf-XIvWiODNcCzopzx9Y0C?usp=sharing) folder in the same directory as this document. For detailed download steps, refer to [4.2.1 Program Download](#anther4.2.1).

#### 4.2.3.3 Program Outcome

Original image:

<img class="common_img" src="../_static/media/chapter_4/section_6/media/image15.png"  />

The camera is directed at the barcode. After successful recognition, a frame appears in the image and the barcode information is printed in the serial terminal.

<img class="common_img" src="../_static/media/chapter_4/section_6/media/image13.png"  />

#### 4.2.3.4 Program Analysis

* **Import the Corresponding Library Files**

```py
import time, math, os, gc	# Import time module, used to calculate frame rate. Import OS related modules. Import garbage collection module.
from media.sensor import *	# Camera sensor class
from media.display import *	# Display driver module
from media.media import *	# Media manager
from machine import Pin    # Import Pin to turn on backlight
```

* **Display Configuration**

```py
DISPLAY_WIDTH = 320			# Define screen width resolution
DISPLAY_HEIGHT = 240		# Define screen height resolution
lcd_backlight = None		# Define a global variable to store backlight GPIO object

def init_display():			# Initialize display function
    """
    Initialize JD9852 display device and turn on backlight
    """
    global lcd_backlight	# Declare global variable
    # initialize JD9852 display
    Display.init(			# Call display module initialization function
        Display.JD9852,		# Specify LCD controller chip model as JD9852
        width=DISPLAY_WIDTH,	# Set display width and height
        height=DISPLAY_HEIGHT,	
        to_ide=True				# Output display content to CanMV IDE synchronously
    )

    # Open backlight pin control (GPIO 25)
    lcd_backlight = Pin(25, Pin.OUT, pull=Pin.PULL_NONE, drive=7)	# Initialize GPIO 25 as backlight control pin
    lcd_backlight.value(1)											# Turn on LCD backlight
    print(f"Display initialization is complete. Resolution: {DISPLAY_WIDTH}x{DISPLAY_HEIGHT}")
```

* **Display Release Function Definition**

```py
def deinit_display():	# Define display deinitialization function
    Display.deinit()	# Release LCD related resources
    print("Release display resources")
```

* **Define the Recognized BarCode Type**

```py
def barcode_name(code):
    # Barcode type mapping function remains unchanged
    mapping = {
        image.EAN2: "EAN2", image.EAN5: "EAN5", image.EAN8: "EAN8",
        image.UPCE: "UPCE", image.ISBN10: "ISBN10", image.UPCA: "UPCA",
        image.EAN13: "EAN13", image.ISBN13: "ISBN13", image.I25: "I25",
        image.DATABAR: "DATABAR", image.DATABAR_EXP: "DATABAR_EXP",
        image.CODABAR: "CODABAR", image.CODE39: "CODE39", image.PDF417: "PDF417",
        image.CODE93: "CODE93", image.CODE128: "CODE128"
    }
    return mapping.get(code.type(), "Unknown")
```

* **Define Camera Creation and Frame Rate Calculation**

```py
# 1. Create camera object and initialize it
sensor = Sensor()	# Create camera object
sensor.reset()		# Reset camera

# 2. Define camera resolution, adjusted to match the JD9852 resolution of 320x240)
CAM_WIDTH = DISPLAY_WIDTH
CAM_HEIGHT = DISPLAY_HEIGHT

sensor.set_framesize(width=CAM_WIDTH, height=CAM_HEIGHT)	# Assign screen resolution to camera resolution
sensor.set_pixformat(Sensor.RGB565)							# Set pixel format to RGB565

# 3. Initialize display
init_display()

# 4. Initialize media manager and start camera
MediaManager.init()
sensor.run()

# Create clock object
clock = time.clock()
```

* **Main Loop**

```py
try:
    # Main loop
    while True:
        clock.tick()

        img = sensor.snapshot() # Capture image

        codes = img.find_barcodes() # Find barcodes

        # Iterate through all found barcodes
        for code in codes:
            # Draw rectangle
            img.draw_rectangle(code.rect(), thickness=2)

            # Print info to console
            print(f"Barcode type: {barcode_name(code)}, Content: \"{code.payload()}\", Rotation angle: {(180 * code.rotation()) / math.pi:.2f} degrees")

            # Display info on screen
            img.draw_string_advanced(0, 0, 20, f"Type: {barcode_name(code)}", color = (255, 255, 255))
            img.draw_string_advanced(0, 25, 20, f"Data: {code.payload()}", color = (255, 255, 255))

        # Display image on JD9852
        Display.show_image(img)

        # Print current frame rate
        # print(f"FPS: {clock.fps():.2f}")
        gc.collect()
```

* **Exception Capture and Program Exit**

```py
except KeyboardInterrupt:
    print("Program interrupted, now releasing resources...")
finally:
    deinit_display()	# Call display release function	
    sensor.stop() # Stop camera
    print("Resources have been released. Program exiting.")
```



### 4.2.4 DM Code Recognition

#### 4.2.4.1 Experiment Overview

This section uses a program to learn the DM code recognition function of the WonderMK vision module. Data Matrix code is a type of two-dimensional barcode widely used for identification and tracking of small items. It consists of small black and white squares arranged in a rectangular or square grid.

#### 4.2.4.2 Program Execution and Download

Locate the **Data Matrix.py** file in the  [Source Code](https://drive.google.com/drive/folders/1Lu0enkLLpduf-XIvWiODNcCzopzx9Y0C?usp=sharing) folder in the same directory as this document. For specific download steps, refer to [Section 4.2.1 Program Download](#anther4.2.1).

#### 4.2.4.3 Program Outcome

Original image:

<img class="common_img" src="../_static/media/chapter_4/section_7/media/image15.png" width="300px" />

The program marks the DM code on the video frame with a red rectangle and decodes the data contained in the code. The printed detailed information includes size in rows and columns, decoded content, rotation angle, and current program FPS.

<img class="common_img" src="../_static/media/chapter_4/section_7/media/image13.png"/>

#### 4.2.4.4 Program Analysis

* **Import Corresponding Library Files**

```py
import time								# Import time module for frame rate calculation
import math								# Math module
import os								# Import OS-related module
import gc								# Import garbage collection module
import sys								# System runtime environment module

from media.sensor import *				# Camera sensor class
from media.display import *				# Display driver module
from media.media import *				# Media manager
from machine import Pin    # Import Pin for backlight control
```

* **Display Configuration**

```py
DISPLAY_WIDTH = 320					# Define display resolution
DISPLAY_HEIGHT = 240
lcd_backlight = None				# Define global variable to save backlight GPIO object

def init_display():					# Initialize display function
    """
    Initialize JD9852 display device.
    """
    global lcd_backlight			# Declare global variable
    Display.init(					
        Display.JD9852,				# Change to JD9852 driver
        width=DISPLAY_WIDTH,		# Set display resolution
        height=DISPLAY_HEIGHT,		
        to_ide=True					# Sync display output to CanMV IDE
    )

    lcd_backlight = Pin(25, Pin.OUT, pull=Pin.PULL_NONE, drive=7)	# Initialize backlight
    lcd_backlight.value(1)											# Turn on backlight

    print(f"Initializing JD9852 display, resolution: {DISPLAY_WIDTH}x{DISPLAY_HEIGHT}")
    return DISPLAY_WIDTH, DISPLAY_HEIGHT	

def deinit_display():
    """
    Release display resources.
    """
    Display.deinit()
    print("Release display resources")
```

* **Main Loop**

```py
def main():
    sensor = None # Initialize sensor variable

    try:
        # 1. Initialize JD9852 and get resolution
        display_width, display_height = init_display()

        # 2. Initialize camera (Sensor) to match display resolution
        sensor = Sensor(width=display_width, height=display_height)
        sensor.reset()	# Reset sensor
        sensor.set_framesize(width=display_width, height=display_height)
        sensor.set_pixformat(Sensor.RGB565)	# Set pixel format to RGB565

        # 3. Initialize media manager
        MediaManager.init()
        sensor.run()	# Start camera
        print("Initialization complete, starting Data Matrix code detection...")

        fps_clock = time.clock()

        # 4. Main loop: capture image and detect
        while True:
            fps_clock.tick()
            os.exitpoint()

            # Capture a frame from camera
            img = sensor.snapshot()

            # Find Data Matrix code in image
            for matrix in img.find_datamatrices():
                # Highlight detected code with red rectangle
                img.draw_rectangle([v for v in matrix.rect()], color=(255, 0, 0))
                # Print recognition result
                print_args = (matrix.rows(), matrix.columns(), matrix.payload(), (180 * matrix.rotation()) / math.pi, fps_clock.fps())
                print("Matrix [%d:%d], Payload \"%s\", Rotation %.1f (degrees), FPS %.2f" % print_args)

            # Display image with detection results
            Display.show_image(img)
            gc.collect()
```

* **Exception Capture and Program Exit**

```py
except KeyboardInterrupt:						# Catch manual stop (Ctrl+C)
    print("User stopped")
except Exception as e:							# Catch all other exceptions
    print(f"Exception: {e}")
finally:										# Execute regardless of exception
    if isinstance(sensor, Sensor):				# Check if camera object exists
        sensor.stop()							# Stop camera capture
    deinit_display()							# Release display resources
    os.exitpoint(os.EXITPOINT_ENABLE_SLEEP)		# Set system exit point
    time.sleep_ms(100)
    MediaManager.deinit()						# Release media manager resources
	print("Program fully exited.")
```



### 4.2.5 AprilTag Recognition

#### 4.2.5.1 Experiment Overview

This section introduces the AprilTag code recognition function of the WonderMK vision module through programming. AprilTag is an efficient binary recognition tag. The AprilTag detection software can calculate the precise 3D position, orientation, and identification of the tag relative to the camera.

#### 4.2.5.2 AprilTag Generation

To generate AprilTag in CanMV IDE, click **Tools \> Machine Vision \> AprilTag Generator \> TAG36H11 Family**.

<img class="common_img" src="../_static/media/chapter_4/section_8/media/image7.png"  />

Then set the minimum input to **0**, maximum input to **9**, creating 10 tags with IDs from 0 to 9.

<img class="common_img" src="../_static/media/chapter_4/section_8/media/image8.png"  />

After clicking **OK**, select the generated folder:

<img class="common_img" src="../_static/media/chapter_4/section_8/media/image9.png"  />

#### 4.2.5.3 Program Execution and Download

Find the **AprilTag.py** in the  [Source Code](https://drive.google.com/drive/folders/1Lu0enkLLpduf-XIvWiODNcCzopzx9Y0C?usp=sharing) folder under the same directory as this document. For specific download steps, refer to [4.2.1 Program Download](#anther4.2.1).

#### 4.2.5.4 Program Outcome

Original image:

<img class="common_img" src="../_static/media/chapter_4/section_8/media/image18.png" width="300px" />

On the video image, the program marks the four corner codes of the tag with a red rectangle. And a green cross is displayed at the center of the tag. The terminal prints the detailed information of the tag, including tag family, ID number, and rotation angle.

<img class="common_img" src="../_static/media/chapter_4/section_8/media/image16.png"/>

#### 4.2.5.5 Program Analysis

* **Import the Corresponding Library Files**

```py
import time								# Import time module for frame rate calculation
import math								# Math operations module
import os								# Import operating system related module
import gc								# Import garbage collection module
import sys								# System runtime environment related module

from media.sensor import *				# Camera sensor class
from media.display import *				# Display driver module
from media.media import *				# Media manager
from machine import Pin    # Import Pin for backlight control
```

* **Display Configuration**

```py
def init_display():			# Initialize display function
    """
    Initialize JD9852 display device and turn on backlight
    """
    global lcd_backlight  	
    # Modify to JD9852 initialization according to first program
    Display.init(			
        Display.JD9852,			# Modify to JD9852 driver
        width=DISPLAY_WIDTH,	# Display the display width and height
        height=DISPLAY_HEIGHT,
        to_ide=True				# Synchronize display content to CanMV IDE
    )

    # Turn on GPIO 25 backlight according to first program
    lcd_backlight = Pin(25, Pin.OUT, pull=Pin.PULL_NONE, drive=7)	# Initialize pin 25 for backlight
    lcd_backlight.value(1)											# Turn on backlight 

    print(f"JD9852 display initialization complete, resolution: {DISPLAY_WIDTH}x{DISPLAY_HEIGHT}")
    return DISPLAY_WIDTH, DISPLAY_HEIGHT

def deinit_display():	# Define release display resource function
    """
    Release display resources.
    """
    Display.deinit()
    print("Release display resources")
```

* **Define Label**

```py
# Define available tag families
tag_families = 0
tag_families |= image.TAG16H5  # 4x4 square tag
tag_families |= image.TAG25H7  # 5x7 square tag
tag_families |= image.TAG25H9  # 5x9 square tag
tag_families |= image.TAG36H10 # 6x10 square tag
tag_families |= image.TAG36H11 # 6x11 square tag (default)
tag_families |= image.ARTOOLKIT # ARToolKit tag

# Function: get the name of the tag family
def family_name(tag):
    family_dict = {
        image.TAG16H5: "TAG16H5",
        image.TAG25H7: "TAG25H7",
        image.TAG25H9: "TAG25H9",
        image.TAG36H10: "TAG36H10",
        image.TAG36H11: "TAG36H11",
        image.ARTOOLKIT: "ARTOOLKIT",
    }
    return family_dict.get(tag.family(), "unknown tag family")

```

* **Main Function**

```py
def main():
    sensor = None # Initialize sensor variable

    try:
        # 1. Initialize JD9852 display device
        display_width, display_height = init_display()

        # 2. Initialize camera (Sensor) with display resolution
        sensor = Sensor(width=display_width, height=display_height)
        sensor.reset()
        sensor.set_framesize(width=display_width, height=display_height)
        sensor.set_pixformat(Sensor.RGB565)

        # 3. Initialize media manager and start camera
        MediaManager.init()
        sensor.run()

        fps_clock = time.clock()

        # 4. Main loop: capture image and detect AprilTags
        while True:
            fps_clock.tick()
            os.exitpoint()

            img = sensor.snapshot()
            # Find AprilTags in image
            for tag in img.find_apriltags(families=tag_families):
                # Draw red rectangle and center green cross
                img.draw_rectangle([v for v in tag.rect()], color=(255,0,0))
                img.draw_cross(tag.cx(), tag.cy(), color=(0,255,0))

                print_args = (family_name(tag), tag.id(), (180 * tag.rotation()) / math.pi)
                print("Tag family %s, Tag ID %d, Rotation %f (degrees)" % print_args)

            # Display image with recognition markers on JD9852
            Display.show_image(img)
            gc.collect()
```

* **Resource Release**

```py
    except KeyboardInterrupt:
        print("User stopped")
    except BaseException as e:
        print(f"Exception '{e}'")
    finally:
        # 5. Clean up and release resources
        if isinstance(sensor, Sensor):
            sensor.stop()
        deinit_display()
        os.exitpoint(os.EXITPOINT_ENABLE_SLEEP)
        time.sleep_ms(100)
        MediaManager.deinit()
        print("Program fully exited.")
```



## 4.3 Image Drawing


<p id ="anther4.3.1"></p>

### 4.3.1 Program Download (Must Read)

#### 4.3.1.1 Preparation

* **Module Connection**

1. Connect the WonderMK vision module to the PC using a Type-C cable as shown below.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image1.png" width="500px"  />

2. Double-click to open CanMV IDE K230.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image3.png"  />

3) Click the connection button at the bottom left.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image4.png"  />

4) Upon successful connection, the icon in the lower left corner of CanMV IDE changes to the one shown in the figure below.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image5.png"  />

5) If the connection process takes more than 10 seconds, the connection will fail. Click the cancel button to display the following pop-up window. Click **OK**. Check the connection again.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image6.png"  />

#### 4.3.1.2 Program Execution and Download

The WonderMK vision module program has two operation modes: online operation and offline operation. The following uses the script **FPIOA.py** as an example.

**Online operation**:
After connection, drag the script to the code editing area of CanMV IDE K230. Then click the run button <img   src="../_static/media/chapter_2/section_1/media/image7.png"   class="inline-icon" /> at the bottom left corner to execute the program online, as shown in the figure below.

> [!NOTE]
>
> **If the above program runs, the program will be lost after disconnection or shutdown and will not be saved in the vision module.**

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image8.png"  />

**Offline operation**:

1. After connecting, drag the program to the CanMV IDE K230 code editing area. Next, click **Tools** on the toolbar. Then, select **Save open script to CanMV Board (as main.py)** as shown below.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image9.png"  />

2. Then click **Yes**.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image10.png"  />

3. After successful writing, a prompt appears. Click **OK**. This saves the MicroPython file to the WonderMK vision module.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image11.png"  />

With this download method, the WonderMK vision module will run the MicroPython file after power-on, enabling offline operation without connection.

<p id ="anther_4_1_3"></p>

### 4.3.2 Drawing Lines

#### 4.3.2.1 Experiment Overview

This section uses programming to learn drawing lines on the LCD screen using K230 vision.

#### 4.3.2.2 Program Execution and Download

Locate **01.line_drawing.py** in the [Source Code](https://drive.google.com/drive/folders/18-2c3DbL2wGhGiN3bV1K_WmwytTc4HSL?usp=sharing) folder in the same directory as this document. For specific download steps, refer to [4.3.1 Program Download](#anther4.3.1).

#### 4.3.2.3 Program Outcome

After program startup, the artistic lettering "Hiwonder" is outlined with blue lines on a white background on the LCD screen and the IDE virtual display.

<img class="common_img" src="../_static/media/chapter_10/section_1/media/image1.png"/>

#### 4.3.2.4 Program Analysis

* **Import Corresponding Library Files**

```py
import time, os, urandom, sys	    # Import required modules
from machine import Pin             # Import Pin class for controlling backlight
from media.display import *			# Import display-related class library to control LCD screen
from media.media import *			# Import media manager to handle underlying multimedia buffer
```

* **Initialize Screen LCD and IDE Output Display**

```py
# Screen parameter modification
DISPLAY_WIDTH = 320			# Define screen resolution
DISPLAY_HEIGHT = 240

# Define global variable
lcd_backlight = None

def display_test():
    global lcd_backlight

    # Initialize the display: specify driver chip as JD9852, set resolution, The argument to_ide=True indicates preview in IDE buffer simultaneously.
    Display.init(Display.JD9852, width=DISPLAY_WIDTH, height=DISPLAY_HEIGHT, to_ide=True)

    # Backlight control: initialize pin 25 as output mode, no pull-up/down, drive strength set to 7
    lcd_backlight = Pin(25, Pin.OUT, pull=Pin.PULL_NONE, drive=7)
    # Set the pin level high (1) to turn on LCD backlight
    lcd_backlight.value(1)
	
    # Initialize the media manager: allocate multimedia memory space
    MediaManager.init()
```

* **Creating Master Image**

```py
    # Create main image
    img = image.Image(DISPLAY_WIDTH, DISPLAY_HEIGHT, image.RGB565)	# Create a main image object: specify width and height, color format is RGB565 (16-bit color)
    img.clear()		# Clear the canvas
    img.draw_rectangle(0, 0, DISPLAY_WIDTH, DISPLAY_HEIGHT, color=(255, 255, 255), fill=True)	# Draw a rectangle covering the full screen, color is white (255, 255, 255), fill=True indicates filling the entire rectangle
```

* **Content Drawing**

```py
    try:
        thickness = 2			   # Set line width to 2 pixels
        text_color = (0, 191, 255) # Blue

        # Coordinate adaptation: draw Hiwonder
        # Define base coordinates
        # To center the 8 letters, move the starting point to the left
        start_x = 70	# x coordinate
        base_y = 100

        # Auxiliary variable: current X coordinate of drawing
        cur_x = start_x

        # --- H letter (uppercase) ---
        # Left vertical line
        img.draw_line(cur_x, base_y, cur_x, base_y + 40, color=text_color, thickness=thickness)
        # Right vertical line
        img.draw_line(cur_x + 20, base_y, cur_x + 20, base_y + 40, color=text_color, thickness=thickness)
        # Middle horizontal line
        img.draw_line(cur_x, base_y + 20, cur_x + 20, base_y + 20, color=text_color, thickness=thickness)

        cur_x += 30 # Move to the next letter position

        # --- i letter (lowercase) ---
        # Vertical line (shorter)
        img.draw_line(cur_x, base_y + 15, cur_x, base_y + 40, color=text_color, thickness=thickness)
        # The dot above (simulated with a short horizontal line)
        img.draw_line(cur_x, base_y + 5, cur_x, base_y + 8, color=text_color, thickness=thickness)

        cur_x += 15

        # --- w letter (lowercase) ---
        # First stroke down
        img.draw_line(cur_x, base_y + 15, cur_x + 5, base_y + 40, color=text_color, thickness=thickness)
        # Second stroke up
        img.draw_line(cur_x + 5, base_y + 40, cur_x + 10, base_y + 25, color=text_color, thickness=thickness)
        # Third stroke down
        img.draw_line(cur_x + 10, base_y + 25, cur_x + 15, base_y + 40, color=text_color, thickness=thickness)
        # Fourth stroke up
        img.draw_line(cur_x + 15, base_y + 40, cur_x + 20, base_y + 15, color=text_color, thickness=thickness)

        cur_x += 28

        # --- o letter (lowercase) ---
        # Top
        img.draw_line(cur_x, base_y + 15, cur_x + 20, base_y + 15, color=text_color, thickness=thickness)
        # Bottom
        img.draw_line(cur_x, base_y + 40, cur_x + 20, base_y + 40, color=text_color, thickness=thickness)
        # Left
        img.draw_line(cur_x, base_y + 15, cur_x, base_y + 40, color=text_color, thickness=thickness)
        # Right
        img.draw_line(cur_x + 20, base_y + 15, cur_x + 20, base_y + 40, color=text_color, thickness=thickness)

        cur_x += 28

        # --- n letter (lowercase) ---
        # Left vertical line
        img.draw_line(cur_x, base_y + 15, cur_x, base_y + 40, color=text_color, thickness=thickness)
        # Top horizontal bend
        img.draw_line(cur_x, base_y + 20, cur_x + 18, base_y + 15, color=text_color, thickness=thickness)
        # Right vertical line
        img.draw_line(cur_x + 18, base_y + 15, cur_x + 18, base_y + 40, color=text_color, thickness=thickness)

        cur_x += 26

        # --- d letter (lowercase) ---
        # Circle: top
        img.draw_line(cur_x, base_y + 15, cur_x + 20, base_y + 15, color=text_color, thickness=thickness)
        # Circle: bottom
        img.draw_line(cur_x, base_y + 40, cur_x + 20, base_y + 40, color=text_color, thickness=thickness)
        # Circle: left
        img.draw_line(cur_x, base_y + 15, cur_x, base_y + 40, color=text_color, thickness=thickness)
        # Vertical line (tall)
        img.draw_line(cur_x + 20, base_y, cur_x + 20, base_y + 40, color=text_color, thickness=thickness)

        cur_x += 28

        # --- e letter (lowercase) ---
        # Left vertical
        img.draw_line(cur_x, base_y + 15, cur_x, base_y + 40, color=text_color, thickness=thickness)
        # Top horizontal
        img.draw_line(cur_x, base_y + 15, cur_x + 20, base_y + 15, color=text_color, thickness=thickness)
        # Bottom horizontal
        img.draw_line(cur_x, base_y + 40, cur_x + 20, base_y + 40, color=text_color, thickness=thickness)
        # Middle horizontal
        img.draw_line(cur_x, base_y + 27, cur_x + 20, base_y + 27, color=text_color, thickness=thickness)

        cur_x += 28

        # --- r letter (lowercase) ---
        # Vertical line
        img.draw_line(cur_x, base_y + 15, cur_x, base_y + 40, color=text_color, thickness=thickness)
        # Small corner
        img.draw_line(cur_x, base_y + 25, cur_x + 15, base_y + 15, color=text_color, thickness=thickness)

        # Update display
        Display.show_image(img)
        while True:
            time.sleep(2)
```

* **Exception Capture and Resource Release**

```py
    except KeyboardInterrupt as e:
        # Capture Ctrl+C stop signal
        print("user stop: ", e)
    except BaseException as e:
        # Capture other exceptions and print
        print(f"Exception {e}")

    # Release resources: close display
    Display.deinit()
    # Enable system sleep exit point
    os.exitpoint(os.EXITPOINT_ENABLE_SLEEP)
    time.sleep_ms(100)
    # Release memory occupied by media manager
    MediaManager.deinit()
```

* **Program Entry**

```py
if __name__ == "__main__":
    # Configure the exit point to allow stopping the script via IDE
    os.exitpoint(os.EXITPOINT_ENABLE)
    # Execute the main function for display test
    display_test()
```



### 4.3.3 Drawing a Circle

#### 4.3.3.1 Experiment Overview

This section introduces drawing a circle on the LCD screen using K230 vision through a program.

#### 4.3.3.2 Program Execution and Download

Locate the file **02.circle_drawing.py** in the [Source Code](https://drive.google.com/drive/folders/18-2c3DbL2wGhGiN3bV1K_WmwytTc4HSL?usp=sharing) under the same directory as this document. For specific download steps, refer to [4.3.1 Program Download](#anther4.3.1).

#### 4.3.3.3 Program Outcome

After the program starts, `img.draw_circle()` renders a ship steering wheel on a white background on the LCD screen and the IDE virtual display.

<img class="common_img" src="../_static/media/chapter_12/section_1/media/image1.png"/>

#### 4.3.3.4 Program Analysis

* **Import the Corresponding Library Files**

```py
import time, os, urandom, sys, math	# Import required modules
from machine import Pin             # Import Pin class for controlling backlight
from media.display import *			# Import display-related libraries to control LCD screen
from media.media import *			# Import media manager to handle underlying multimedia buffer
```

* **LCD Screen and IDE Output Display Initialization**

```py
# Screen parameters
DISPLAY_WIDTH = 320		#Define screen resolution
DISPLAY_HEIGHT = 240

# Global variables
lcd_backlight = None	# Define backlight object

def display_test():
    global lcd_backlight	# Define backlight global variable
    # Initialize display and backlight: specify driver chip as JD9852, use the resolution defined above, and run virtual display in IDE.
    Display.init(Display.JD9852, width=DISPLAY_WIDTH, height=DISPLAY_HEIGHT, to_ide=True)
	
    # Initialize backlight pin 25 as output, no pull-up/down, drive strength set to 7
    lcd_backlight = Pin(25, Pin.OUT, pull=Pin.PULL_NONE, drive=7)
    # Set pin to high level to enable backlight
    lcd_backlight.value(1)
	
    # Initialize media manager
    MediaManager.init()
```

* **Create Main Image**

```py
    # Create the main image
    img = image.Image(DISPLAY_WIDTH, DISPLAY_HEIGHT, image.RGB565) # Create a main image object, synchronize screen resolution, specify color format as RGB565
    img.clear()	# Clear the canvas
    # Set background to light blue, simulate ocean style (R, G, B)
    bg_color = (240, 248, 255)
    img.draw_rectangle(0, 0, DISPLAY_WIDTH, DISPLAY_HEIGHT, color=bg_color, fill=True)	# Draw the rectangular canvas
```

* **Content Drawing**

```py
try:
        center_x = 160				# Define center coordinates
        center_y = 120

        # Define colors
        WOOD_COLOR = (160, 82, 45)    # Ochre/wood color
        WOOD_DARK  = (101, 67, 33)    # Dark brown
        GOLD_COLOR = (218, 165, 32)   # Gold/copper color (for center)

        # Define dimensions
        radius_rim_outer = 70  # Rim outer diameter
        radius_rim_inner = 55  # Rim inner diameter
        radius_handle_tip = 100 # Distance from handle tip to center (larger than rim)

        # -- Draw spokes and handles (Spokes & Handles) ---
        # Spokes go through the entire wheel, so draw them first, at the bottom layer
        num_spokes = 8
        for i in range(num_spokes):
            angle = i * (360 / num_spokes)
            rad_angle = math.radians(angle)

            # Calculate handle tip coordinates
            x_tip = int(center_x + radius_handle_tip * math.cos(rad_angle))
            y_tip = int(center_y + radius_handle_tip * math.sin(rad_angle))

            # Draw spoke rod (from center to handle tip)
            img.draw_line(center_x, center_y, x_tip, y_tip, color=WOOD_COLOR, thickness=6)

            # Draw decorative round end at handle tip
            img.draw_circle(x_tip, y_tip, 5, color=WOOD_DARK, fill=True)

        # --- Draw the rim (The Rim) ---
        # To simulate thickness, draw multiple concentric circles or use thick lines
        img.draw_circle(center_x, center_y, radius_rim_outer, color=WOOD_DARK, thickness=3)
        img.draw_circle(center_x, center_y, radius_rim_inner, color=WOOD_DARK, thickness=3)

        # Fill rim part (manually filling ring is not good, use thick circle instead)
        # Draw a thick ring between inner and outer contours
        mid_radius = (radius_rim_outer + radius_rim_inner) // 2
        thickness_val = radius_rim_outer - radius_rim_inner
        img.draw_circle(center_x, center_y, mid_radius, color=WOOD_COLOR, thickness=thickness_val)

        # -- Draw the hub (The Hub) ---
        # Outer metal ring
        img.draw_circle(center_x, center_y, 22, color=WOOD_DARK, fill=True)
        # Inner copper cap
        img.draw_circle(center_x, center_y, 18, color=GOLD_COLOR, fill=True)
        # Center screw point
        img.draw_circle(center_x, center_y, 5, color=WOOD_DARK, fill=True)

        # --- Draw rivets/decorative dots on rim ---
        for i in range(num_spokes):
            # Draw a rivet at the midpoint between each pair of spokes
            angle = (i * (360 / num_spokes)) + (360 / num_spokes / 2)
            rad_angle = math.radians(angle)

            x_rivet = int(center_x + mid_radius * math.cos(rad_angle))
            y_rivet = int(center_y + mid_radius * math.sin(rad_angle))

            img.draw_circle(x_rivet, y_rivet, 3, color=GOLD_COLOR, fill=True)

        # Update display
        Display.show_image(img)

        while True:
            time.sleep(2)		# Delay to avoid freezing
```

* **Exception Capture and Resource Cleanup**

```py
    except KeyboardInterrupt as e:
        # Capture Ctrl + C stop signal
        print("user stop: ", e)
    except BaseException as e:
        # Capture other exceptions and print
        print(f"Exception {e}")

    # Release resources: close display
    Display.deinit()
    # Enable system sleep exit point
    os.exitpoint(os.EXITPOINT_ENABLE_SLEEP)
    time.sleep_ms(100)
    # Release memory occupied by MediaManager
    MediaManager.deinit()
```

* **Program Entry**

```py
if __name__ == "__main__":
    # Configure exit point to allow stopping the script via IDE
    os.exitpoint(os.EXITPOINT_ENABLE)
    # Execute the main function display_test()
    display_test()
```



### 4.3.4 Drawing Rectangles

#### 4.3.4.1 Experiment Overview

This section demonstrates drawing rectangles on the LCD screen using the K230 vision through a program.

#### 4.3.4.2 Program Execution and Download

Locate the file **03.rectangle_drawing.py** in the [Source Code](https://drive.google.com/drive/folders/18-2c3DbL2wGhGiN3bV1K_WmwytTc4HSL?usp=sharing) under the same directory as this document. For specific download steps, refer to [4.3.1 Program Download](#anther4.3.1).

#### 4.3.4.3 Program Outcome

After program startup, a cube is rendered on a white background on the LCD screen and the IDE virtual display using `img.draw_rectangle()`.

<img class="common_img" src="../_static/media/chapter_12/section_2/media/image1.png"/>

#### 4.3.4.4 Program Analysis

* **Import the Corresponding Library files**

```py
import time, os, urandom, sys, math	# Import required modules
from machine import Pin             # Import Pin class for controlling backlight
from media.display import *			# Import display related class libraries to control LCD screen
from media.media import *			# Import media manager to handle underlying multimedia buffer
```

* **Initializing the Screen LCD and IDE Output Display**

```py
# Define screen resolution
DISPLAY_WIDTH = 320
DISPLAY_HEIGHT = 240

# Define global variable to prevent backlight Pin object from being garbage collected (GC)
lcd_backlight = None

def display_test():
    global lcd_backlight
    # Initialize display: specify the display driver chip as JD9852, set display resolution, sync to IDE virtual display
    Display.init(Display.JD9852, width=DISPLAY_WIDTH, height=DISPLAY_HEIGHT, to_ide=True)
	# Backlight control: initialize pin 25, output mode, no pull-up/down, drive strength 7
    lcd_backlight = Pin(25, Pin.OUT, pull=Pin.PULL_NONE, drive=7)
    # Set the pin level high to turn on the backlight
    lcd_backlight.value(1)
	
    # Initialize the media manager
    MediaManager.init()
```

* **Main Image Creation**

```py
   # Create main image (RGB565 format)
    img = image.Image(DISPLAY_WIDTH, DISPLAY_HEIGHT, image.RGB565)
    img.clear()
    img.draw_rectangle(0, 0, DISPLAY_WIDTH, DISPLAY_HEIGHT, color=(255, 255, 255), fill=True)
```

* **Content Drawing**

```py
try:
    # Color definition
    MAIN_BLUE = (65, 105, 225)      # Royal blue
    LIGHT_BLUE = (135, 206, 250)    # Light blue
    DARK_GRAY = (50, 50, 50)        # Dark gray (for lines)
    DECOR_COLOR = (255, 127, 80)    # Coral (decorative accent)

    # Draw rectangular prism (3D Prism)
    # Define the coordinates and dimensions of the front face
    f_x, f_y, f_w, f_h = 100, 100, 100, 70
    # Define the offset of the back face (simulate 3D depth)
    offset = 30

    # Draw the back face (draw the back first for a layered effect)
    img.draw_rectangle(f_x + offset, f_y - offset, f_w, f_h, color=LIGHT_BLUE, thickness=2)

    # Draw diagonal lines connecting the four vertices
    # Top-left connection
    img.draw_line(f_x, f_y, f_x + offset, f_y - offset, color=DARK_GRAY, thickness=2)
    # Top-right connection
    img.draw_line(f_x + f_w, f_y, f_x + f_w + offset, f_y - offset, color=DARK_GRAY, thickness=2)
    # Bottom-left connection
    img.draw_line(f_x, f_y + f_h, f_x + offset, f_y + f_h - offset, color=DARK_GRAY, thickness=2)
    # Bottom-right connection
    img.draw_line(f_x + f_w, f_y + f_h, f_x + f_w + offset, f_y + f_h - offset, color=DARK_GRAY, thickness=2)

    # Draw the front face (cover on top)
    # Use a hollow rectangle as the frame
    img.draw_rectangle(f_x, f_y, f_w, f_h, color=MAIN_BLUE, thickness=3)
    # Apply a small filled block with a semi-transparent feel to the front face (optional decoration)
    img.draw_rectangle(f_x + 5, f_y + 5, 20, 20, color=MAIN_BLUE, fill=True)

    # Draw other small rectangle decorations
    # Small rectangle floating at the top
    img.draw_rectangle(60, 40, 30, 10, color=DECOR_COLOR, fill=True)
    img.draw_rectangle(220, 160, 40, 15, color=DECOR_COLOR, thickness=2)

    # Bottom-left array decoration
    for i in range(3):
        img.draw_rectangle(40 + (i*15), 180 + (i*15), 10, 10, color=MAIN_BLUE, fill=True)

    # Slender decorative strip on the right side
    img.draw_rectangle(280, 60, 5, 100, color=LIGHT_BLUE, fill=True)
    img.draw_rectangle(290, 80, 5, 60, color=DARK_GRAY, fill=True)

    # Small accent inside the central cube
    img.draw_rectangle(f_x + 40, f_y + 25, 20, 20, color=DECOR_COLOR, thickness=1)

    # Update display
    Display.show_image(img)

    while True:
        time.sleep(2)
```

* **Exception Capture and Resource Release**

```py
	# Capture exception
	except KeyboardInterrupt as e:
        print("user stop: ", e)
    except BaseException as e:
        print(f"Exception {e}")

    # Clean up and release resources
    Display.deinit()
    os.exitpoint(os.EXITPOINT_ENABLE_SLEEP)
    time.sleep_ms(100)
    MediaManager.deinit()
```

* **Program Entry**

```py
if __name__ == "__main__":
    os.exitpoint(os.EXITPOINT_ENABLE)
    display_test()
```



### 4.3.5 Drawing Ellipses

#### 4.3.5.1 Experiment Overview

This section explains how to draw ellipses on the LCD screen using K230 vision through programming.

#### 4.3.5.2 Program Execution and Download

Locate the file **04.ellipse_drawing.py** in the [Source Code](https://drive.google.com/drive/folders/18-2c3DbL2wGhGiN3bV1K_WmwytTc4HSL?usp=sharing) under the same directory as this document. For specific download steps, refer to [4.3.1 Program Download](#anther4.3.1).

#### 4.3.5.3 Program Outcome

After program startup, an Easter egg is drawn on the background of the LCD screen and IDE virtual display through `img.draw_ellipse()`.

<img class="common_img" src="../_static/media/chapter_12/section_3/media/image1.png"/>

#### 4.3.5.4 Program Analysis

* **Import the Corresponding Library Files**

```py
import time, os, urandom, sys, math	# Import required modules
from machine import Pin             # Import Pin class for backlight control
from media.display import *			# Import display-related class libraries to control LCD screen
from media.media import *			# Import media manager to handle underlying multimedia buffer
```

* **Initialize LCD Screen and IDE Output Display**

```py
# Screen resolution definition
DISPLAY_WIDTH = 320
DISPLAY_HEIGHT = 240

# Define global variable to prevent backlight Pin object from being garbage collected (GC)
lcd_backlight = None

def display_test():
    global lcd_backlight

    # Initialize display and backlight (JD9852)
    Display.init(Display.JD9852, width=DISPLAY_WIDTH, height=DISPLAY_HEIGHT, to_ide=True)
	# Initialize backlight
    lcd_backlight = Pin(25, Pin.OUT, pull=Pin.PULL_NONE, drive=7)
    # Enable backlight
    lcd_backlight.value(1)

    # Initialize media manager
    MediaManager.init()
```

* **Drawing the Main Image (Background)**

```py
    # Create main image (RGB565 format)
    img = image.Image(DISPLAY_WIDTH, DISPLAY_HEIGHT, image.RGB565)	# Sync screen resolution
    img.clear()	# Clear screen
    # Set background to elegant light cyan
    img.draw_rectangle(0, 0, DISPLAY_WIDTH, DISPLAY_HEIGHT, color=(224, 255, 255), fill=True)
```

* **Content Rendering**

```py
    try:
        center_x = 160 # Define screen center coordinates
        center_y = 120
        # Draw the central large "egg"
        # Color: cream (255, 253, 208)
        # rx=55, ry=80 makes it look like a vertical oval egg
        egg_color = (255, 253, 208)
        egg_outline = (210, 180, 140) # Brown outline

        # Draw the filled egg body
        img.draw_ellipse(center_x, center_y, 55, 80, 0, color=egg_color, fill=True)
        # Draw the egg outline
        img.draw_ellipse(center_x, center_y, 55, 80, 0, color=egg_outline, thickness=2)

        # Draw surrounding small oval decorations
        # Draw 15 random small ovals as decoration
        for i in range(15):
            # Randomly generate coordinates, distributed around the screen
            x = randint(20, DISPLAY_WIDTH - 20)
            y = randint(20, DISPLAY_HEIGHT - 20)

            # Avoid the central egg area (simple avoidance logic)
            if abs(x - center_x) < 60 and abs(y - center_y) < 90:
                x += 80 if x > center_x else -80

            # Random size and rotation angle
            rx = randint(5, 15)
            ry = randint(10, 25)
            rot = randint(0, 180)

            # Random bright color
            r = randint(100, 255)
            g = randint(100, 255)
            b = randint(100, 255)

            # Draw decoration oval
            img.draw_ellipse(x, y, rx, ry, rot, color=(r, g, b), thickness=2, fill=True)

        # Add a few small speckles on the egg surface
        for i in range(5):
            sx = center_x + randint(-30, 30)
            sy = center_y + randint(-40, 40)
            img.draw_ellipse(sx, sy, 4, 6, randint(0, 90), color=(244, 164, 96), fill=True)

        # Update display
        Display.show_image(img)

        while True:
            time.sleep(2)
```

* **Exception Capture and Resource Cleanup**

```py
    except KeyboardInterrupt as e:
        print("user stop: ", e)
    except BaseException as e:
        print(f"Exception {e}")

    # Clean up and release resources
    Display.deinit()
    os.exitpoint(os.EXITPOINT_ENABLE_SLEEP)
    time.sleep_ms(100)
    MediaManager.deinit()
```

* **Program Entry**

```py
if __name__ == "__main__":
    os.exitpoint(os.EXITPOINT_ENABLE)
    display_test()
```



### 4.3.6 Drawing Arrows

#### 4.3.6.1 Experiment Overview

This section explains how to draw arrows on the LCD screen using K230 vision through programming.

#### 4.3.6.2 Program Execution and Download

Locate the file **05.arrow_drawing.py** in the [Source Code](https://drive.google.com/drive/folders/18-2c3DbL2wGhGiN3bV1K_WmwytTc4HSL?usp=sharing) under the same directory as this document. For specific download steps, refer to [4.3.1 Program Download](#anther4.3.1).

#### 4.3.6.3 Program Outcome

After program startup, arrows are drawn on the background of the LCD screen and IDE virtual display through `img.draw_arrow()`.

<img class="common_img" src="../_static/media/chapter_12/section_4/media/image1.png"/>

#### 4.3.6.4 Program Analysis

* **Import the Corresponding Library Files**

```py
import time, os, urandom, sys, math	# Import required modules
from machine import Pin             # Import Pin class for backlight control
from media.display import *			# Import display-related libraries to control the LCD screen
from media.media import *			# Import media manager for underlying multimedia buffer processing
from random import randint          # Import random integer generator
```

* **Screen LCD and IDE Output Display Initialization**

```py
# Define screen resolution
DISPLAY_WIDTH = 320
DISPLAY_HEIGHT = 240

lcd_backlight = None

def draw_growth_arrows_scene():
    global lcd_backlight

    # Initialize display
    Display.init(Display.JD9852, width=DISPLAY_WIDTH, height=DISPLAY_HEIGHT, to_ide=True)
    # Initialize backlight
    lcd_backlight = Pin(25, Pin.OUT, pull=Pin.PULL_NONE, drive=7)
    # Turn on backlight
    lcd_backlight.value(1)
    # Initialize media manager
    MediaManager.init()
    
	# Create a main image object
    img = image.Image(DISPLAY_WIDTH, DISPLAY_HEIGHT, image.RGB565)
```

* **Content Drawing**

```py
    try:
        # --- Draw gradient background ---
        for y in range(DISPLAY_HEIGHT):
            r = int(20 + y * (80 - 20) / DISPLAY_HEIGHT)
            g = int(50 + y * (120 - 50) / DISPLAY_HEIGHT)
            b = int(100 + y * (200 - 100) / DISPLAY_HEIGHT)
            img.draw_line(0, y, DISPLAY_WIDTH, y, color=(r, g, b), thickness=1)

        # --- Draw horizon / platform ---
        ground_y = 190
        img.draw_rectangle(0, ground_y, DISPLAY_WIDTH, DISPLAY_HEIGHT - ground_y, color=(30, 30, 40), fill=True)
        # Add a bright edge to simulate platform edge glow
        img.draw_line(0, ground_y, DISPLAY_WIDTH, ground_y, color=(100, 200, 255), thickness=1)

        # --- Draw main body: upward rushing arrow group ---
        # Center point, all arrows will diverge upward around this center
        base_x, base_y = 160, 190

        # Define arrow colors, using bright contrasting colors
        ARROW_COLORS = [
            (0, 255, 255),  # Cyan
            (255, 0, 255),  # Magenta
            (0, 255, 0),    # Green
            (255, 255, 0),  # Yellow
            (0, 191, 255)   # Sky blue
        ]

        num_arrows = 20 # Number of arrows

        for i in range(num_arrows):
            # Randomly select a color
            color = ARROW_COLORS[randint(0, len(ARROW_COLORS) - 1)]

            # Random size (short axis and long axis)
            length_x = randint(15, 30)
            length_y = randint(30, 60)

            # Random position and angle (diverge upward around center point)
            # Ensure arrows are within screen and mostly upward
            start_x = base_x + randint(-70, 70)
            start_y = base_y - randint(20, 180) # Grow upward

            # Calculate end point of arrow, roughly upward and offset to left or right
            end_x_offset = randint(-10, 10) # Slight left-right offset
            end_y_offset = -randint(length_y // 2, length_y) # Upward offset

            end_x = start_x + end_x_offset
            end_y = start_y + end_y_offset

            # Arrow thickness
            thickness = randint(2, 4)

            img.draw_arrow(start_x, start_y, end_x, end_y, color=color, thickness=thickness)

        # --- Add some light effects ---
        # Randomly draw small glowing dots around arrows
        for _ in range(15):
            px = randint(50, DISPLAY_WIDTH - 50)
            py = randint(20, ground_y - 20)
            if abs(px - base_x) < 100 and abs(py - base_y) < 150: # Concentrate near the main arrow body
                img.draw_circle(px, py, 2, color=(255, 255, 255), fill=True)

        # Update display
        Display.show_image(img)

        while True:
            time.sleep(2)
```

* **Exception Capture and Resource Release**

```py
	# Exception capture  
	except KeyboardInterrupt:
        pass
    except BaseException as e:
        print(f"Exception {e}")

    # Clean up and release resources
    Display.deinit()
    MediaManager.deinit()
```

* **Program Entry**

```py
if __name__ == "__main__":
    draw_growth_arrows_scene()
```



### 4.3.7 Drawing Cross Stars

#### 4.3.7.1 Experiment Overview

This section demonstrates how to draw cross stars on the LCD screen using K230 vision through programming.

#### 4.3.7.2 Program Execution and Download

Find the file **06.cross_drawing.py** in the [Source Code](https://drive.google.com/drive/folders/18-2c3DbL2wGhGiN3bV1K_WmwytTc4HSL?usp=sharing) under the same directory as this document. For specific download steps, refer to [4.3.1 Program Download](#anther4.3.1).

#### 4.3.7.3 Program Outcome

After the program starts, cross stars are drawn on a black background of the LCD screen and the IDE virtual display using `img.draw_cross()`.

<img class="common_img" src="../_static/media/chapter_12/section_5/media/image1.png"/>

#### 4.3.7.4 Program Analysis

* **Import Corresponding Library Files**

```py
import time, os, urandom, sys, math	# Import required modules
from machine import Pin             # Import Pin class to control backlight
from media.display import *			# Import display-related class library to control LCD screen
from media.media import *			# Import media manager to handle underlying multimedia buffer
```

* **Screen LCD and IDE Output Display Initialization**

```py
# Screen resolution definition
DISPLAY_WIDTH = 320
DISPLAY_HEIGHT = 240

lcd_backlight = None

def draw_growth_arrows_scene():
    global lcd_backlight

    # Initialize display
    Display.init(Display.JD9852, width=DISPLAY_WIDTH, height=DISPLAY_HEIGHT, to_ide=True)
	# Initialize backlight
    lcd_backlight = Pin(25, Pin.OUT, pull=Pin.PULL_NONE, drive=7)
    # Turn on backlight
    lcd_backlight.value(1)
    # Initialize media manager
    MediaManager.init()
```

* **Create Main Image (Background)**

```py
img = image.Image(DISPLAY_WIDTH, DISPLAY_HEIGHT, image.RGB565) # Create background object
```

* **Content Drawing**

```py
    try:
        num_stars = 150

        # Expand color library: pure white, sky blue, golden yellow, light pink, cyan, light purple
        star_colors = [
            (255, 255, 255), (135, 206, 250), (255, 215, 0),
            (255, 182, 193), (127, 255, 212), (221, 160, 221),
            (240, 248, 255), (255, 250, 205)
        ]

        for i in range(num_stars):
            # Random position (cover full screen)
            x = randint(0, DISPLAY_WIDTH)
            y = randint(0, DISPLAY_HEIGHT)

            # Randomly select color from color library
            color = star_colors[randint(0, len(star_colors) - 1)]

            # Random size
            size_dice = randint(1, 10)

            if size_dice > 8:
                # Draw larger cross star (about 20% probability)
                star_size = randint(3, 5)
                img.draw_cross(x, y, color=color, size=star_size, thickness=1)
            elif size_dice > 4:
                # Draw medium-sized star point
                img.draw_circle(x, y, 1, color=color, fill=True)
            else:
                # Draw faint distant star point (only one pixel)
                img.set_pixel(x, y, color)
        # Update display
        Display.show_image(img)

        while True:
            time.sleep(2)
```

* **Exception Capture and Resource Release**

```py
	# Exception capture
    except KeyboardInterrupt as e:
        print("user stop: ", e)
    except BaseException as e:
        print(f"Exception {e}")

    # Clean up resources
    Display.deinit()
    os.exitpoint(os.EXITPOINT_ENABLE_SLEEP)
    time.sleep_ms(100)
    MediaManager.deinit()
```

* **Program Entry**

```py
if __name__ == "__main__":
    os.exitpoint(os.EXITPOINT_ENABLE)
    display_test()
```



### 4.3.8 Drawing Text

#### 4.3.8.1 Experiment Overview

This section demonstrates drawing text on the LCD screen using K230 vision through programming.

#### 4.3.8.2 Program Execution and Download

Locate the **07.text_drawing.py** file in the [Source Code](https://drive.google.com/drive/folders/18-2c3DbL2wGhGiN3bV1K_WmwytTc4HSL?usp=sharing) under the same directory as this document. For specific download steps, refer to [4.3.1 Program Download](#anther4.3.1).

#### 4.3.8.3 Program Outcome

After program startup, the corresponding text is drawn via `img.draw_string_advanced()` on a white background of the LCD screen and IDE virtual display.

<img class="common_img" src="../_static/media/chapter_12/section_7/media/image1.png"/>

#### 4.3.8.4 Program Analysis

* **Import Corresponding Library Files**

```py
import time, os, urandom, sys, math	# Import required modules
from machine import Pin             # Import Pin class to control backlight
from media.display import *			# Import display-related class library to control LCD screen
from media.media import *			# Import media manager to handle underlying multimedia buffer
```

* **Initialize LCD screen and IDE output display**

```py
# Screen resolution definition
DISPLAY_WIDTH = 320
DISPLAY_HEIGHT = 240

# Define global variable to prevent backlight Pin object from being garbage collected (GC)
lcd_backlight = None

def display_test():
    global lcd_backlight  # Declare global variable to protect backlight Pin

    # Initialize display (JD9852)
    Display.init(Display.JD9852, width=DISPLAY_WIDTH, height=DISPLAY_HEIGHT, to_ide=True)

    # Hardware backlight initialization, prevent being released by GC
    lcd_backlight = Pin(25, Pin.OUT, pull=Pin.PULL_NONE, drive=7)
    lcd_backlight.value(1)

    # Initialize media manager
    MediaManager.init()
```

* **Create Master Image**

```py
    try:
        # Draw text (adjust font size and coordinates to fit 320x240)
        font_size = 30  # Reduce font size to fit screen

        # English - use sky blue (adjust Y axis to move up)
        # Coordinates changed from (245, 180) to approximately center (60, 75)
        img.draw_string_advanced(60, 75, font_size, "Hello Hiwonder!", color=(0, 191, 255))

        # Chinese - use emerald green (adjust Y axis to move down)
        # Coordinates changed from (245, 240) to approximately center (55, 135)
        img.draw_string_advanced(55, 135, font_size, "你好，幻尔科技！", color=(0, 255, 127))

        # Update display background image
        Display.show_image(img)

        while True:
            time.sleep(2)
```

* **Exception Capture and Resource Release**

```py
	#Exception capture
    except KeyboardInterrupt as e:
        print("user stop: ", e)
    except BaseException as e:
        print(f"Exception {e}")

    # Clean up and release resources
    Display.deinit()
    os.exitpoint(os.EXITPOINT_ENABLE_SLEEP)
    time.sleep_ms(100)
    MediaManager.deinit()
```

* **Program Entry**

```py
if __name__ == "__main__":
    # Enable exit point and run display test
    os.exitpoint(os.EXITPOINT_ENABLE)
    display_test()
```



## 4.4 Image Detection


<p id ="anther4.4.1"></p>

### 4.4.1 Program Download (Must Read)

#### 4.4.1.1 Preparation

* **Module Connection**

1. Use a Type-C cable to connect the WonderMK vision module to a PC as shown below.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image1.png" width="500px"  />

2. Double-click to open CanMV IDE K230.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image3.png"  />

3. Click the connection button at the lower left corner.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image4.png"  />

4) After successful connection, the icon shown below appears in the lower left corner of the CanMV IDE software.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image5.png"  />

5. If the connection exceeds 10 seconds, the connection fails. Click the cancel button to display the following pop-up window, then click **OK**. Recheck the connection.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image6.png"  />

#### 4.4.1.2 Program Execution and Download

The WonderMK vision module program supports two operation modes: online operation and offline operation. The following uses the script **FPIOA.py** as an example.

**Online operation**:  

Connect the device, then drag the script to the CanMV IDE K230 code editing area. Next, click the run button <img   src="../_static/media/chapter_2/section_1/media/image7.png"   class="inline-icon" />  at the bottom left corner to run the program online, as shown below.

> [!NOTE]
>
> **If the above program runs, the program will be lost after disconnection or shutdown and will not be saved to the vision module.**

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image8.png"  />

**Offline operation:**

1. After connecting, drag the script to the CanMV IDE K230 code editing area. Click **Tools** on the toolbar and select **Save open script to CanMV Board (as main.py)** as shown below.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image9.png"  />

2. Then click **Yes**.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image10.png"  />

3. After successful writing, a notification appears. Clicking **OK** to save the MicroPython file to the WonderMK vision module.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image11.png"  />

With this download method, the WonderMK vision module will run the MicroPython file after power-on, enabling offline operation without connection.

<p id ="anther_4_1_3"></p>

### 4.4.2 Line Segment Detection

#### 4.4.2.1 Experiment Overview

This section demonstrates the line detection function of the WonderMK vision module through a program.

#### 4.4.2.2 Program Execution and Download

Locate the file **Line_segment_detection.py** in the [Source Code](https://drive.google.com/drive/folders/19jP1jMs2NOCnAHOemr4xbd-bqwQkW75B?usp=sharing) in the same directory as this document. For specific download steps, see [4.4.1 Program Download](#anther4.4.1).

#### 4.4.2.3 Program Outcome

The program uses a red line segment to outline the outer border of the detected object on the video frame and then prints the data of the line segment. The printed detailed information includes the coordinates of the line segment, its length, and the current program FPS.

<img class="common_img" src="../_static/media/chapter_4/section_9/media/image13.png"  />

#### 4.4.2.4 Program Analysis

* **Import the Corresponding Library Files**

```py
import time
from media.sensor import *  # Import sensor module to use camera-related interfaces
from media.display import *  # Import display module to use display-related interfaces
from media.media import *  # Import media module to use media-related interfaces
```

* **Main Loop**

```py
        while True:
            clock.tick()
            img = sensor.snapshot()

            if enable_lens_corr:
                img.lens_corr(1.8)  # For 2.8mm lens...

            for l in img.find_line_segments(merge_distance=0, max_theta_diff=5):
                img.draw_line(l.line(), color=(255, 0, 0), thickness=2)
                print(l)

            x_offset = round((width - sensor.width()) / 2)
            y_offset = round((height - sensor.height()) / 2)
            Display.show_image(img, x=x_offset, y=y_offset)

            print(f"FPS: {clock.fps():.2f}")
```

1)  `clock.tick()`: Timer for calculating frame rate.

2)  `img = sensor.snapshot()`: Core step to capture a frame from the camera.
3)  `for l in img.find_line_segments()` and `img.draw_line()` are used to draw red line segments on the image.
4)  `print(l)`: Print line information including start coordinates, end coordinates, angle, etc.
5)  `x_offset = round((width - sensor.width()) / 2)` `y_offset = round((height - sensor.height()) / 2)`: Calculate offset values for centered display.
6)  `Display.show_image(img, x=x_offset, y=y_offset)`: Render the image to the screen with center alignment.
7)  `print(f"FPS: {clock.fps():.2f}")`: Print real-time frame rate with two decimal places.



### 4.4.3 Rectangle Detection

#### 4.4.3.1 Experiment Overview

This section presents the rectangle detection feature of the WonderMK vision module through a program.

#### 4.4.3.2 Program Execution and Download

Locate the file **rectangular_detection.py** in the [Source Code](https://drive.google.com/drive/folders/19jP1jMs2NOCnAHOemr4xbd-bqwQkW75B?usp=sharing) in the same directory as this document. For specific download steps, see [4.4.1 Program Download](#anther4.4.1).

#### 4.4.3.3 Program Outcome

The program uses a red rectangle to outline the detected rectangular object on the video frame and draws green circles at the four corners of the rectangle. Then the rectangle information is printed in the serial terminal.

<img class="common_img" src="../_static/media/chapter_4/section_10/media/image13.png"  />

#### 4.4.3.4 Program Analysis

* **Import the Corresponding Library Files**

```py
import time
from media.sensor import *   # Import camera related modules
from media.display import *  # Import display related modules
from media.media import *    # Import media resource management module
```

* **Main Loop**

```py
    try:
        while True:
            clock.tick()
            img = sensor.snapshot()  # Capture a frame

            # Set threshold to filter noise, only detect rectangles with strong brightness
            for r in img.find_rects(threshold=10000):
                # Draw the detected rectangle border with red, line width 2
                img.draw_rectangle(r.rect(), color=(255, 0, 0), thickness=2)

                # Draw green circles at the four corners of the rectangle
                for p in r.corners():
                    img.draw_circle(p[0], p[1], 5, color=(0, 255, 0))

                print(r)  # Print rectangle information

            # Center the image on display
            x_offset = round((lcd_width - sensor.width()) / 2)
            y_offset = round((lcd_height - sensor.height()) / 2)
            Display.show_image(img, x=x_offset, y=y_offset)

            print(f"FPS: {clock.fps():.2f}")  # Print frame rate
```

1)  `clock.tick()`: Timer, used to calculate frame rate.

2)  `img = sensor.snapshot()`: Core step to capture a frame from the camera.

3)  `for r in img.find_rects()` and `img.draw_rectangle()`: Draw the bounding boxes of the detected rectangle.

4)  `img.draw_circle(p\[0\], p\[1\], 5, color=(0, 255, 0))`: Draw green circles at the four corners of the rectangle.

5)  `print(r)`: Print rectangle information including coordinates.

6)  `x_offset = round((width - sensor.width()) / 2)` and `y_offset = round((height - sensor.height()) / 2)` calculate the offset for center display.

7)  `Display.show_image(img, x=x_offset, y=y_offset)`: Center the image on display.

8)  `print(f"FPS: {clock.fps():.2f}")`:  Print current frame rate with two decimal places.



### 4.4.4 Circular Detection

#### 4.4.4.1 Experiment Overview

This section presents the circular detection function of the WonderMK vision module through a program.

#### 4.4.4.2 Program Execution and Download

Locate the file **circular_detection.py** in the [Source Code](https://drive.google.com/drive/folders/19jP1jMs2NOCnAHOemr4xbd-bqwQkW75B?usp=sharing) in the same directory as this document. For specific download steps, see [4.4.1 Program Download](#anther4.4.1).

#### 4.4.4.3 Program Outcome

The real-time camera is displayed on the screen. Detected circles are highlighted with red outlines. Then the terminal simultaneously outputs the parameters of each circle and the current frame rate.

<img class="common_img" src="../_static/media/chapter_4/section_11/media/image13.png"  />

<img class="common_img" src="../_static/media/chapter_4/section_11/media/image14.png"  />

#### 4.4.4.4 Program Analysis

* **Import the Corresponding Library Files**

```py
import time
from media.sensor import *    # Import camera module
from media.display import *   # Import display module
from media.media import *     # Import media resource management module
```

* **Main Loop**

```py
    try:
        while True:
            clock.tick()
            img = sensor.snapshot()  # Capture one frame

            # Explanation of circle parameters:
            # c.x(), c.y(): Coordinates of circle center
            # c.r(): Radius of circle
            # magnitude (scale): The larger the number, the more reliable the detection
            # threshold controls detection quantity, larger value means stricter detection
            # x_margin, y_margin, r_margin control parameters for merging detected circles

            for c in img.find_circles(threshold=2000, x_margin=10, y_margin=10,
                                      r_margin=10, r_min=2, r_max=100, r_step=2):
                img.draw_circle(c.x(), c.y(), c.r(), color=(255, 0, 0), thickness=2)  # Draw red circle indicator
                print(c)  # Print detected circle information

            # Center display image
            x_offset = round((lcd_width - sensor.width()) / 2)
            y_offset = round((lcd_height - sensor.height()) / 2)
            Display.show_image(img, x=x_offset, y=y_offset)

            print(f"FPS: {clock.fps():.2f}")
```

1)  `clock.tick()`: Timer for calculating frame rate.

2)  `img = sensor.snapshot()`: Core step to capture a single frame from the camera.
3)  `threshold = 2000`: Circle detection threshold. Higher values mean stricter filtering.
4)  `x_margin, y_margin, r_margin`: Control the merging range for similar circles.
5)  `print(c)`: Output circle data including coordinate information.
6)  `x_offset = round((width - sensor.width()) / 2)` and `y_offset = round((height - sensor.height()) / 2)`: Calculate offset values for centered display.
7)  `Display.show_image(img, x=x_offset, y=y_offset)`: Render the image to the screen with center alignment.
8)  `print(f"FPS: {clock.fps():.2f}")`: Print real-time frame rate with two decimal places.



### 4.4.5 Feature Detection

#### 4.4.5.1 Experiment Overview

This section covers the image processing and feature detection functions of the WonderMK vision module through a program.

#### 4.4.5.2 Program Execution and Download

Find the file **Eigenvalue_detection.py** in the [Source Code](https://drive.google.com/drive/folders/19jP1jMs2NOCnAHOemr4xbd-bqwQkW75B?usp=sharing) in the same directory as this document. For specific download steps, see [4.4.1 Program Download](#anther4.4.1).

#### 4.4.5.3 Program Outcome

When a clear straight line appears in the camera field of view, such as the edge of a table, a window frame, the boundary of a white paper or a ruler, the program immediately overlays a bright red line on top of that line.

<img class="common_img" src="../_static/media/chapter_4/section_12/media/image13.png" width="500px" />

#### 4.4.5.4 Program Analysis

* **Import Corresponding Library Files**

```python
import time, os, gc
from media.sensor import *
from media.display import *
from media.media import *
```

* **camera_init() function**

```py
def camera_init():
    global sensor
    sensor = Sensor(width=DETECT_WIDTH, height=DETECT_HEIGHT)
    sensor.reset()
    # sensor.set_hmirror(False)
    # sensor.set_vflip(False)
    sensor.set_framesize(width=DETECT_WIDTH, height=DETECT_HEIGHT)
    sensor.set_pixformat(Sensor.RGB565)

    init_display(select_display)
    MediaManager.init()
    sensor.run()
```

1) Camera configuration `sensor = Sensor() ` creates a camera object. Then the program sets the working resolution to 640 x 480 and the image format to RGB565.

2) `ALIGN_UP(640, 16)`: Aligning the data width improves processor efficiency.

3) Display settings ` init_display())`: Initialize the corresponding display device based on the value of the `select_display` variable at the beginning of the script.

4) Startup: Call `MediaManager.init()` and ` sensor.run() ` to start the underlying service and allow the camera to begin capturing images.

* **Main Loop**

```py
def capture_picture():
    global sensor
    fps = time.clock()
    while True:
        fps.tick()
        try:
            os.exitpoint()
            img = sensor.snapshot()

            lines = img.find_lines(threshold=1000, theta_margin=25, rho_margin=25)
            for l in lines:
                if min_degree <= l.theta() <= max_degree:
                    img.draw_line(l.line(), color=(255, 0, 0),thickness=5)
                    print(l)

            Display.show_image(img)
            del img  # Explicitly release reference

            gc.collect()
            print("FPS:", fps.fps())

        except KeyboardInterrupt:
            print("User interrupted the program, exiting.")
            break
        except Exception as e:
            print(f"Exception occurred: {e}")
            break
```

1)  `img = sensor.snapshot()`: Capture a real-time image frame from the camera.

2)  `lines = img.find_lines(...)`: Run the Hough Transform on the captured image, which is an algorithm detecting straight lines within images.
3)  `threshold = 1000`: Line detection threshold parameter. A set of pixel points will be recognized as a line only when its accumulation value in Hough space exceeds this threshold. Higher threshold values yield more reliable line detection results.
4)  `theta_margin = 25, rho_margin = 25`: These two parameters merge line segments with similar distances and angles, avoiding multiple highly similar detection outputs generated by the algorithm for one physical line.
5)  `img.draw_line(l.line(), color=(255, 0, 0))`: Draw each detected line in red on the original image by calling the `draw_line` function. `l.line()` returns the coordinate values of the line’s two endpoints.
6)  `Display.show_image(img)`: Output the image overlaid with red line markers to the display screen.



### 4.4.6 Object Edge Detection

#### 4.4.6.1 Experiment Overview

This section covers the object edge detection function of the WonderMK vision module through a program.

#### 4.4.6.2 Program Execution and Download

Find the file **edge_detection.py** in the [Source Code](https://drive.google.com/drive/folders/19jP1jMs2NOCnAHOemr4xbd-bqwQkW75B?usp=sharing) in the same directory as this document. For specific download steps, see [4.4.1 Program Download](#anther4.4.1).

#### 4.4.6.3 Program Outcome

When a clear object appears in the camera view, the program immediately draws a white line around the edge of that object for outlining.

<img class="common_img" src="../_static/media/chapter_4/section_13/media/image13.png"  />

#### 4.4.6.4 Program Analysis

* **Import Corresponding Library Files**

```
import time, gc
from media.sensor import *
from media.display import *
from media.media import *
```

* **Release Resources**

```
def deinit_display():
    Display.deinit()
    print("Release the display resources")
```

The display module is turned off when the program ends to release video memory or hardware resources.

* **Capture Image**

```
    sensor = Sensor()
    sensor.reset()
    # Note: The camera capture resolution should generally not exceed that of the display, otherwise it will affect performance.
    sensor.set_framesize(width=320, height=240)
    sensor.set_pixformat(Sensor.GRAYSCALE)

    MediaManager.init()
    sensor.run()

    clock = time.clock()
```

1) Camera settings: `sensor = Sensor()`: Create a camera object.

2) `sensor.reset()`: Reset and initialize the camera.
3) `sensor.set_framesize(width=320, height=240)`: Set image capture resolution.
4) `MediaManager.init()`: Initialize the media manager.
5) `sensor.run()`: Start camera frame capture.
6) `clock = time.clock()`: Instantiate a clock object for FPS calculation.

* **Main Loop**

```py
    try:
        while True:
            clock.tick()
            img = sensor.snapshot()

            # Use Canny edge detection
            img.find_edges(image.EDGE_CANNY, threshold=(50, 80))

            # Center display
            x_offset = round((width - sensor.width()) / 2)
            y_offset = round((height - sensor.height()) / 2)

            Display.show_image(img, x=x_offset, y=y_offset)

            print(f"FPS: {clock.fps():.2f}")
```

1)  `clock.tick()`: Update the clock timer.

2)  `img = sensor.snapshot()`: Capture a single image frame.
3)  `Display.show_image(img, x=x_offset, y=y_offset)`: Render the image to the screen at offset coordinates.
4)  `print(f"FPS: {clock.fps():.2f}")`: Output the real-time frame rate.

