# 7. Touch Function Course


<p id ="anther7.1"></p>

## 7.1 Program Download

### 7.1.1 Preparation

* **Module Connection**

1. Connect the WonderMK vision module to a PC using a Type-C cable as shown in the figure below.

   <img class="common_img" src="../_static/media/chapter_7/section_1/media/image2.png" width="500px"  />

2. Double-click to open CanMV IDE K230.

   <img class="common_img" src="../_static/media/chapter_7/section_1/media/image3.png"  />

3. Click the connection button at the lower left corner.

   <img class="common_img" src="../_static/media/chapter_7/section_1/media/image4.png"  />

4. Upon successful connection, the icon shown below appears at the bottom left of the CanMV IDE software.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image5.png"  />

5) If the connection exceeds 10 seconds, it is considered a connection failure. Click the cancel button, and the following popup appears. Click **OK**. Recheck the connection.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image6.png"  />

> [!Note]
>
> **Connection failure causes and solutions:**
>
> * **Connection cable is not a data cable: Some Type-C cables only support charging and cannot transmit data. Use a Type-C cable with data transfer function for connection. The Type-C cable provided by Hiwonder is a data cable.**
>
> * **Other K230 firmware has been flashed: Reflash the factory firmware and then proceed with the connection.**



### 7.1.2 Program Execution and Download

The K230 program supports two operation modes: online operation and offline operation.

**Online operation**:

After connection, drag the script to the code editing area of CanMV IDE K230. Then click the run button <img   src="../_static/media/chapter_7/section_1/media/image7.png"   class="inline-icon" /> at the bottom left corner to execute the program online, as shown in the figure below.

> [!Note]
> **If the above program runs, the program will be lost after disconnection or shutdown and will not be saved to the vision module.**

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image8.png"  />

**Offline operation**:

1. After connecting, drag the script to the CanMV IDE K230 code editing area. Click **Tools** on the toolbar and select **Save open script to CanMV Board (as main.py)** as shown below.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image9.png"  />

2. Then click **Yes**.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image10.png"  />

3. After successful writing, a prompt appears. Click **OK** to save the MicroPython file to the WonderMK vision module.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image11.png"  />

> [!Note]
>**With this download method, the WonderMK vision module will run the MicroPython file after power-on, enabling offline operation without connection.**



## 7.2 Touch Detection

### 7.2.1 Experiment Overview

This experiment uses the **touch.py** program to detect touch input on the WonderMK vision module LCD screen, obtain touch coordinates and touch event types, and display the results on the LCD screen and in the IDE output window.

### 7.2.2 Program Execution and Download

Locate the **touch.py** in the folder [02 Source Code](https://drive.google.com/drive/folders/1kN9LQ7MiiHANxhcFLvL6kyuvkFfFr9RG?usp=sharing) located in the same directory as this document. For detailed download steps, refer to [7.1 Program Download](#anther7.1).

### 7.2.3 Program Outcome

Touching the LCD screen of the WonderMK vision module displays the corresponding touch coordinates and touch events. The IDE synchronously prints these parameters.

<img class="common_img" src="../_static/media/chapter_7/section_1/media/image12.png"  width="200px" />

<img class="common_img" src="../_static/media/chapter_7/section_1/media/image12.1.png" width="800px" />



### 7.2.4 Program Analysis

* **Import the Corresponding Library Files**

```python
from machine import Pin
from machine import TOUCH
import time
from media.display import Display
from media.media import MediaManager
import image
```

* **Initialization**

```python
# Initialize display (example uses LCD mode)
DISPLAY_WIDTH = 320
DISPLAY_HEIGHT = 240

# 0-Not touched  1-Finger lifted from screen  2-Finger just touched screen  3-Finger moving on touch screen
Touch_event = {0:'none',1:'up',2:'down',3:'move'}

Display.init(Display.JD9852, width=DISPLAY_WIDTH, height=DISPLAY_HEIGHT, to_ide=True)
MediaManager.init()

# If the image output device is an LCD screen, turn on the backlight before displaying
lcd_backlight = Pin(25,Pin.OUT, pull=Pin.PULL_NONE, drive=7)
lcd_backlight.value(1)

# Create image canvas
img = image.Image(DISPLAY_WIDTH, DISPLAY_HEIGHT, image.RGB565)
red = (255, 0, 0)

# Instantiate TOUCH device 0, using the system's built-in touch CST328
tp = TOUCH(0)
```

1) `DISPLAY_WIDTH`, `DISPLAY_HEIGHT`: Initialize the display resolution.

2) `Display.init()`: Initialize the display mode and define the display screen as LCD.

* **Create Canvas**

```python
# Create image canvas
img = image.Image(DISPLAY_WIDTH, DISPLAY_HEIGHT, image.RGB565)
red = (255, 0, 0)
```

The program creates a canvas to display touch coordinates on the LCD screen and defines the displayed text color as red.

* **Main Loop**

```python
try:
    while True:
        p = tp.read()
        # Read all touch points, returned as a list of touch_info objects

        # Refresh the image canvas, clear previous content
        img.clear()

        if p != ():
        # Determine if the returned list is empty (whether touched)
            for i, point in enumerate(p):
                #For LCD display, format: x coordinate + y coordinate + touch event
                text = f'x{i}={point.x} y{i}={point.y} {Touch_event[p[i].event]}'
                #For IDE printing, format: timestamp + x coordinate + y coordinate + touch event
                print(str(p[i].timestamp)+':', 'x'+str(i)+'=',p[i].x, 'y'+str(i)+'=',p[i].y, Touch_event[p[i].event])

                # Display sequentially downward from the top left of the screen (draw a string on the image)
                img.draw_string_advanced(10, 30 + i*40, 30, text, color=red, scale=3)

        Display.show_image(img)
        time.sleep_ms(50)
```

1. `for i`, `point in enumerate(p)`: Traverse each touch point and pass the coordinates of the touch point to `text`.

2. `print()`: Configure the touch point coordinates and touch events printed via serial port in the IDE terminal.

3. `img.draw_string_advanced()`: Display coordinates and touch events on the LCD screen.

4. `Display.show_image(img)`: Refresh the canvas content to the screen.



## 7.3 Touch Drawing Board

### 7.3.1 Experiment Overview

This experiment runs the **touch_draw.py** program to implement a touch drawing function on the LCD screen of the WonderMK vision module. Drawing is performed by touching the screen. The interface buttons allow switching brush colors, enabling an eraser, clearing the canvas, or saving the drawing to an SD card.

### 7.3.2 Program Execution and Download

Locate the **touch_draw.py** in the folder [02 Source Code](https://drive.google.com/drive/folders/1DkWJCqEsZkzDRMt8MBRcqiOikX2Pr5Ji?usp=sharing) located in the same directory as this document. For detailed download steps, refer to [7.1 Program Download](#anther7.1).

### 7.3.3 Program Outcome

1. The device supports finger painting on the canvas. 
1. Tapping the function buttons switches between different brushes. For example, tapping **random** in the upper right corner randomly selects a brush color. 
1. Tapping **Save** in the upper right corner saves the artwork to the SD card root directory. Tapping **Eraser OFF** above switches the brush to an eraser, clearing the area touched by the finger. 
1. The slider icon below adjusts the brush color. 
1. Tapping **Clear** in the upper right corner clears the entire canvas.

<img class="common_img" src="../_static/media/chapter_7/section_2/media/image12.png" width="500px" />



### 7.3.4 Program Analysis

* **Import the Corresponding Library Files**

```python
import time, os, sys, urandom
from media.display import *
from media.media import *
from machine import Pin
from machine import TOUCH
from collections import namedtuple
```

* **Screen Size and Canvas Size Definition**

```python
# Screen size
DISPLAY_WIDTH = 320
DISPLAY_HEIGHT = 240

# Drawing area size (canvas)
CANVAS_X = 0
CANVAS_Y = 100   # Start drawing area from screen image （0，100）

CANVAS_W = 320 - CANVAS_X
CANVAS_H = 240 - CANVAS_Y
```

* **Initialization**

```python
try:
    # Initialize display
    Display.init(Display.JD9852, width=DISPLAY_WIDTH, height=DISPLAY_HEIGHT, to_ide=True)

    # If the image output device is an LCD screen, turn on the backlight before displaying
    lcd_backlight = Pin(25,Pin.OUT, pull=Pin.PULL_NONE, drive=7)
    lcd_backlight.value(1)

    # Initialize media manager
    MediaManager.init()

    # --- Two images ---
    ui_img = image.Image(DISPLAY_WIDTH, DISPLAY_HEIGHT, image.RGB565)   # Full screen UI layer
    canvas_img = image.Image(CANVAS_W, CANVAS_H, image.RGB565)          # Drawing layer

    background_color = (255, 255, 255)
    # Clear drawing layer
    canvas_img.clear()
    # Draw a rectangle with the same resolution as the screen and a white background color on the drawing layer as the background
    #fill: When set to True, fill the interior of the rectangle
    canvas_img.draw_rectangle(0, 0, CANVAS_W, CANVAS_H, color=background_color, fill=True)
```

1)  `background_color = (255, 255, 255)`: Initialize background color to white.

2)  `canvas_img.clear()`: Clear the canvas.

3)  `canvas_img.draw_rectangle()`: Fill the background with white.

* **UI Area Definition**

```python
    current_color = base_color_1 # Initial color
    brush_size = 10 # Brush size
 # UI button and slider area (x, y, w, h)
    color_button_area = (0, 0, 115, 50)
    eraser_button_area = (115, 0, 115, 50)
    clear_button_area = (230, 0, 90, 50)
    slider_area = (0, 50, 185, 50)
    save_button_area = (250, 50, 70, 50)

    # Forbidden drawing area, specifically for UI icon display. Touch drawing in this area is invalid.
    forbidden_draw_areas = [
        clear_button_area,
        color_button_area,
        save_button_area,
        eraser_button_area,
        slider_area
    ]

    # Instantiate TOUCH device 0, using the system's built-in touch CST328
    tp = TOUCH(0)
    last_point = None
    eraser_mode = False

    # Position value of the slider circular knob on the slider, default centered (0-255)
    threshold_value = 128
```

1) Initialize `current_color` to define the current brush color.

2) Initialize `brush_size` to define the brush size (radius).

3) `tp = TOUCH(0)`: Initialize the touch screen object.

4) `last_point = None`: The previous touch point, used for drawing continuous lines.

5) `eraser_mode = False`: Toggle switch for eraser mode.

6) `threshold_value = 128`: Default value of the threshold slider with a range from 0 to 255.


* **UI Drawing Function**

```python
# --- UI Drawing Functions ---

'''
brief: General function for drawing function buttons
param: x-Starting x coordinate (upper left) y-Starting y coordinate (upper left) w-Width h-Height text-Display text bg_color-Icon background color text_color-Text color
'''
def draw_button(x, y, w, h, text, bg_color, text_color):
    #Draw icon color block (fill: when set to True, fill the rectangle interior)
    ui_img.draw_rectangle(x, y, w, h, color=bg_color, fill=True)
    #Draw icon text (font size 16)
    # (w - len(text) * 16): The width of the blank part (left + right) of the button icon excluding the text display part (default single character width 16)
    # x + (w - len(text) * 16) // 2: Ensure text is centered
    ui_img.draw_string_advanced(x + (w - len(text) * 16) // 2, y + (h - 16) // 2, 16,
                                text, color=text_color)

'''
brief: Draw "Clear" button icon (Icon background: red, icon text: white)
'''
def draw_clear_button():
    draw_button(*clear_button_area, "clear", (255, 0, 0), (255, 255, 255))

'''
brief: Draw "Random" button (color selection) icon (Icon background: yellow, icon text: black)
'''
def draw_color_buttons():
    x, y, w, h = color_button_area
    ui_img.draw_rectangle(x, y, w, h, color=(255, 255, 0), fill=True)
    ui_img.draw_circle(x + 10, y + h // 2, 5,
                       color=current_color, thickness=1, fill=True)
    ui_img.draw_string_advanced(x + 18, y + (h - 16) // 2, 16,
                                "random", color=(0, 0, 0))

'''
brief: Draw "Save" button icon (Icon background: blue, icon text: white)
'''
def draw_save_button():
    draw_button(*save_button_area, "save", (0, 128, 255), (255, 255, 255))

'''
brief: Draw "Eraser" button icon (Icon background: gray - eraser function OFF / cyan - eraser function ON, icon text: white)
'''
def draw_eraser_button():
    bg = (0, 200, 200) if eraser_mode else (128, 128, 128)
    text = "Eraser ON" if eraser_mode else "Eraser OFF"
    draw_button(*eraser_button_area, text, bg, (255, 255, 255))
```

The program uses `draw_button()` to draw the corresponding button.

* **Threshold Slider Function**

```python

'''
brief: Color mixing function, mixes two base colors according to a specified ratio
param: base1 - base color 1, base2 - base color 2, threshold - mixing ratio (0-255, the smaller the value, the closer the mixed color is to base color 1; conversely, the closer it is to base color 2)
'''
def apply_threshold_color(base1, base2, threshold):
    r = base1[0] + (base2[0] - base1[0]) * threshold / 255
    g = base1[1] + (base2[1] - base1[1]) * threshold / 255
    b = base1[2] + (base2[2] - base1[2]) * threshold / 255
    return (int(r), int(g), int(b))

'''
brief: Slider icon drawing (the slider is used to manually adjust the real-time brush color)
'''
def draw_slider():
    x, y, w, h = slider_area
    # Draw the slider color block
    ui_img.draw_rectangle(x+10, y + h // 3, w, h // 3,
                          color=(200, 200, 200), fill=True)

    # Determine the real-time coordinates of the slider knob
    knob_x = x + int((threshold_value / 255) * w) + 10
    knob_y = y + h // 2
    # Calculate the mixed color by mixing two base colors (red + green) according to the mixing ratio specified by the user, and obtain the mixed color
    knob_color = apply_threshold_color(base_color_1, base_color_2, threshold_value)
    # Draw a draggable circular knob icon on the slider, with the icon color consistent with the real-time mixed color
    ui_img.draw_circle(knob_x, knob_y, 15, color=knob_color, fill=True)

    # Draw the "Color Mixing Ratio Value" string on one side of the slider
    txt = f'{threshold_value}'
    ui_img.draw_string_advanced(x + w + 25, y + (h - 16) // 2, 16,
                                txt, color=(0, 0, 0))

```

1)  `apply_threshold_color`: Calculate RGB values based on threshold.

2) `draw_rectangle`: Draw the slider color block.

3)  `txt = f'{threshold_value}'`: Display the corresponding value of the threshold.

* **Main Loop**

```python
# --- Main loop ---
while True:
    os.exitpoint()
    # Get the coordinates of one touch point detected in real time by the touch screen
    p = tp.read(1)

    # p is not empty, indicating that there is indeed a touch on the screen
    if p != ():
        # Get each touch point data stored in p in turn, and unpack the point to x, y
        for point in p:
            x, y, event = point.x, point.y, point.event
            print(point.event)

            # Convert the Touch touch screen library coordinate system to the image coordinate system
            x = x
            y = DISPLAY_HEIGHT - y

            # Detect the "up" touch event, at which point the finger completes the touch and lifts off the screen (to avoid repeatedly activating the "button" function when the finger has not yet left the screen)
            if event == Touch_event.get('up') :
                # UI interaction
                select_color(x, y)
                check_clear_button(x, y)
                check_save_button(x, y)
                check_eraser_button(x, y)

            # The slider icon can work under the "up", "move", and "down" touch events at the same time
            check_slider_touch(x, y)

            # Canvas area (touch point minus offset CANVAS_Y)
            if y >= CANVAS_Y:
                # Convert the screen image coordinates to canvas layer relative coordinates
                cp = Point(x, y - CANVAS_Y, event)
                draw_line_between_points(last_point, cp)
                last_point = cp
            else:
                last_point = None
    else:
        last_point = None

    # Refresh the UI layer every time
    ui_img.clear()
    ui_img.draw_rectangle(0, 0, DISPLAY_WIDTH, CANVAS_Y,
                          color=(230, 230, 230), fill=True)  # UI background
    draw_clear_button()
    draw_color_buttons()
    draw_save_button()
    draw_eraser_button()
    draw_slider()

    # Draw the canvas (painting layer) onto the ui_img (UI layer) at area (0,100)
    ui_img.draw_image(canvas_img, CANVAS_X, CANVAS_Y)

    # Display the final composite image
    Display.show_image(ui_img)
    time.sleep_ms(10)
```

1. `os.exitpoint()`: System exit point for preventing program lock-up.

2. `p = tp.read(1)`: Read one touch point with a maximum of one per call.

3. `if p != ()`: Determine whether a touch point exists.



## 7.4 Touch Shutter

### 7.4.1 Experiment Overview

This experiment runs the **touch_photo.py** program to implement a touch photography function on the LCD screen of the WonderMK vision module. After the shutter button on the screen is tapped, the K230 calls the camera to capture the current frame and saves the captured result as an image file.

### 7.4.2 Program Execution and Download

Locate the **touch_photo.py** in the folder [02 Source Code](https://drive.google.com/drive/folders/1dw6idic1OCjKcexRvQD98BxTNAgtFC4L?usp=sharing) located in the same directory as this document. For detailed download steps, refer to [7.1 Program Download](#anther7.1).

### 7.4.3 Program Outcome

After tapping the shutter button on the screen, K230 invokes the camera to capture the current scene. The captured scene is then converted into an image and saved.

<img class="common_img" src="../_static/media/chapter_7/section_3/media/image12.png" width="500px"  />

<img class="common_img" src="../_static/media/chapter_7/section_3/media/image12.1.png"   />



### 7.4.4 Program Analysis

* **Import the Corresponding Library Files**

```python
import uos
import sys
import time
from media.sensor import Sensor
from media.display import Display
from media.media import MediaManager
from machine import Pin
from machine import TOUCH
```

* **Initialization**

```python
sensor = Sensor()
sensor.reset()
# Confirm that the image sensor captures image pixels (cannot exceed display pixels)
sensor.set_framesize(width=DISPLAY_WIDTH, height=DISPLAY_HEIGHT)
sensor.set_pixformat(Sensor.RGB565)

Display.init(Display.JD9852, width=DISPLAY_WIDTH, height=DISPLAY_HEIGHT, to_ide=True)
MediaManager.init()
sensor.run()

# If the image output device is an LCD screen, turn on the screen backlight before displaying
lcd_backlight = Pin(25,Pin.OUT, pull=Pin.PULL_NONE, drive=7)
lcd_backlight.value(1)
```

1)  `sensor = Sensor()`: Create a camera object.

2)  `sensor.reset()`: Reset the camera module.
3)  `sensor.set_framesize()`: Set image resolution to 320 x 240.
4)  `sensor.set_pixformat(Sensor.RGB565)`: Set pixel format.
5)  `Display.init()`: Initialize LCD screen.
6)  `MediaManager.init()`: Initialize media manager.
7)  `sensor.run()`: Start camera frame acquisition.

* **Define Save Directory**

```python
# Directory for saving photos
save_dir = "/sdcard"

'''
brief: Check if the path exists, if not, create the path directly
param: path - path string
'''
def ensure_dir_exists(path):
    try:
        uos.listdir(path)
    except OSError:
        print("Directory {} does not exist. Creating...".format(path))
        uos.mkdir(path)
        print("Directory {} created successfully".format(path))

# Ensure the photo save directory exists, if not, create it directly
ensure_dir_exists(save_dir)
```

The program defines the directory for saving images after pressing the key.

* **Main Loop**

```python
while True:
    # Capture a frame of real-time image from the image sensor
    img = sensor.snapshot()
    # Draw the "capture" icon
    img.draw_circle(DISPLAY_WIDTH-40, DISPLAY_HEIGHT//2, 25, color=(255, 255, 255), thickness=1, fill=True)
    img.draw_circle(DISPLAY_WIDTH-40, DISPLAY_HEIGHT//2, 40, color=(200, 200, 200), thickness=10)

    # Get the coordinates of one touch point detected by the touch screen in real time
    p = tp.read(1)
    if p != ():
        print(p)
        x, y, event = p[0].x, p[0].y, p[0].event

        # Convert Touch touch screen library coordinate system to image coordinate system
        x = x
        y = DISPLAY_HEIGHT - y

        #event:{0:'none',1:'up',2:'down',3:'move'}
        # Touch event is down (finger just touches the screen), move (finger moves on the screen)
        if event == 2 or event == 3:
            # Draw a cross mark at the touch point
            img.draw_cross(x, y, color=(255, 0, 0), size=10, thickness=6)

        # The touch point is within the range of the "capture" button, and the touch event is down (finger just touches the screen)
        if (DISPLAY_WIDTH-40) - 40 < x < (DISPLAY_WIDTH-40) + 40 and DISPLAY_HEIGHT//2 - 40 < y < DISPLAY_HEIGHT//2 + 40 and event == 2:
            timestamp = time.ticks_ms()
            filename = "{}/photo_{}.jpg".format(save_dir, timestamp)


            img = sensor.snapshot()
            img.save(filename)
            print("Photo saved:", filename)
            time.sleep(1)

    # Display the real-time image
    Display.show_image(img)
```

1)  `img = sensor.snapshot()`: Capture one frame real-time camera image.
2)  `img.draw_circle()`: Draw the on-screen capture button.
3)  `p = tp.read(1)`: Read touch point data.
4)  `print(p)`: Print touch point coordinates to the IDE terminal.
5)  `x, y, event = p[0].x, p[0].y, p[0].event`: Assign values to variables from acquired touch coordinates.
7)  `Display.show_image(img)`: Refresh canvas content to the LCD screen.

