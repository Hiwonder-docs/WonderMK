# 3. Multimedia Course


<p id ="anther3.1"></p>

## 3.1 Program Download (Must Read)

### 3.1.1 Preparation

* **Module Connection**

1)  Connect the WonderMK vision module to the PC using a Type-C data cable as shown in the following figure.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image1.png" width="500px"  />

2) Double-click to open CanMV IDE K230.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image3.png"  />

3) Click the connection icon in the lower left corner.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image4.png"  />

4) After a successful connection, the icon shown below appears at the bottom left of the CanMV IDE software.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image5.png"  />

5) If the connection exceeds 10 seconds, it is considered a connection failure. Click the cancel button. The following pop-up window appears. Click **OK**. Then recheck the connection.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image6.png"  />

### 3.1.2 Program Execution and Download

The WonderMK vision module program has two operation modes: **Online Operation** and **Offline Operation**. The following uses **FPIOA.py** as an example.

**Online Operation**:  

After connection, drag the program to the CanMV IDE K230 code editing area. Next, click the run icon <img   src="../_static/media/chapter_2/section_1/media/image7.png"   class="inline-icon" /> at the bottom left corner to run the program online, as shown below.

> [!NOTE]
>
> **If the above program runs, the program will be lost after disconnection or shutdown and will not be saved in the vision module.**

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image8.png"  />

**Offline Operation**:

1. After connection, drag the program to the CanMV IDE K230 code editing area. Next, click **Tools** on the toolbar. Then, select **Save open script to CanMV Board (as main.py)** as shown below.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image9.png"  />

2. Then click **Yes**.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image10.png"  />

3. A prompt appears after a successful write. Click **OK**. The MicroPython file is then saved to the WonderMK vision module.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image11.png"  />

With this download method, the WonderMK vision module will run the MicroPython file after power-on, enabling offline operation without connection.



## 3.2 Sensor

### 3.2.1 Experiment Overview

This section uses a program to learn how to leverage the three-channel output capability of the WonderMK Vision Module to send the same camera image to three display areas simultaneously at three different resolutions or formats for real-time effect comparison.

The WonderMK Vision Module features 3 MIPI-CSI inputs (3 x 2 lane or 1 x 4 + 1 x 2 lane) supporting up to 3 cameras. Each camera outputs 3 channels with different resolutions and image formats.

### 3.2.2 Program Execution and Download

Find the **Sensor.py** file in the [Source Code](https://drive.google.com/drive/folders/1hhLi6QNHqQPPTcH5hJpkwBDoj8O9Xgu0?usp=sharing) folder located in the same directory as this document. For detailed download steps, refer to [Section 3.1 Program Download](#anther3.1).

### 3.2.3 Program Outcome

The program implements simultaneous delivery of the same camera image to three display areas on the LCD screen at three different resolutions or formats for real-time effect comparison.

<img class="common_img" src="../_static/media/chapter_3/section_1/media/image13.png" width="300px"  />

### 3.2.4 Program Analysis

- **Import the Required Library Files**

```
import time, os, sys

from machine import Pin
from media.sensor import *
from media.display import *
from media.media import *

sensor = None
```

* **Initialize Screen LCD and IDE Output Display**

```Py
# Initialize LCD screen and IDE output display. If the screen cannot light up, refer to   the K230_CanMV_Display module API manual for configuration
# Turn on the LCD screen backlight
lcd_backlight = Pin(25,Pin.OUT, pull=Pin.PULL_NONE, drive=7)
lcd_backlight.value(1)
```

1)  `lcd_backlight = Pin(25,Pin.OUT, pull=Pin.PULL_NONE, drive=7)`: Set physical GPIO pin 25 to output mode. Disable internal pull-up and pull-down resistors. Set output drive strength to 7.
2)  `lcd_backlight.value(1)`: Output a high level.

* **Main Loop**

```
while True:
    os.exitpoint()

    img = sensor.snapshot(chn=CAM_CHN_ID_1)
    Display.show_image(img, alpha=128)

    img = sensor.snapshot(chn=CAM_CHN_ID_2)
    Display.show_image(img, x=320 - 64, layer=Display.LAYER_OSD1)

except KeyboardInterrupt as e:
    print("User stopped: ", e)
except BaseException as e:
    print(f"Exception: {e}")
finally:
    # Stop sensor
    if isinstance(sensor, Sensor):
        sensor.stop()
    # Destroy display
    Display.deinit()
    os.exitpoint(os.EXITPOINT_ENABLE_SLEEP)
    time.sleep_ms(100)
    # Release media buffer
    MediaManager.deinit()
```

1)  `img = sensor.snapshot(chn=CAM_CHN_ID_1)`: Acquire the current frame image from channel ID 1 camera.

2)  `Display.show_image(img, alpha=128)`: Display the image on the default layer and set the transparency to 128 for a semi-transparent effect.

3)  `img = sensor.snapshot(chn=CAM_CHN_ID_2)`: Obtain the current frame image from channel ID 2 camera.

4)  `Display.show_image(img, x=320 - 64, layer=Display.LAYER_OSD1)`: Display the image at the bottom right corner of the screen at position 320 - 64 = 256 on the OSD1 layer.



## 3.3 Display 

### 3.3.1 Experiment Overview

This section uses a program to learn how to call the CanMV Display module on the WonderMK vision module to achieve image display functionality.

### 3.3.2 Program Execution and Download

Locate the **Display.py** file in the [Source Code](https://drive.google.com/drive/folders/1hhLi6QNHqQPPTcH5hJpkwBDoj8O9Xgu0?usp=sharing) folder under the same directory as this document. For detailed download steps, refer to [Section 3.1 Program Download](#anther3.1).

### 3.3.3 Program Outcome

Ten **Hello Hiwonder** strings appear on the screen every second. Their size, color, and position are chaotic and completely random, creating a colorful, constantly flickering dynamic text kaleidoscope effect.

<img class="common_img" src="../_static/media/chapter_3/section_2/media/image16.png" width="500px"/>

### 3.3.4 Program Analysis

* **Import the Required Library Files**

```
import time, os, urandom, sys
from media.display import *
from media.media import *
import image
from machine import TOUCH, Pin
```

* **Initialize Screen LCD and IDE Output Display**

```Py
# Initialize LCD screen and IDE output display. If the screen cannot light up, refer to the API documentation of the K230_CanMV_Display module API manual for configuration
# Turn on the LCD screen backlight
lcd_backlight = Pin(25,Pin.OUT, pull=Pin.PULL_NONE, drive=7)
lcd_backlight.value(1)
```

1)  `lcd_backlight = Pin(25,Pin.OUT, pull=Pin.PULL_NONE, drive=7)`: Set physical GPIO pin 25 to output mode. Disable internal pull-up and pull-down resistors. Set output drive strength to 7.
2)  `lcd_backlight.value(1)`: Output a high level.

* **Main Loop**

```
    try:
        # --- Step 3: Main loop for drawing and displaying ---
        while True:
            # Clear the canvas, ready to redraw
            img.clear()

            # Draw 10 colored strings at random positions on the canvas
            for i in range(6):
                x = (urandom.getrandbits(5) % img.width())
                y = (urandom.getrandbits(11) % img.height())
                r = (urandom.getrandbits(8))
                g = (urandom.getrandbits(8))
                b = (urandom.getrandbits(8))
                size = (urandom.getrandbits(5) % 64) + 12

                # Call the advanced drawing function to draw Chinese and English strings
                img.draw_string_advanced(x, y, size, "Hello Hiwonder", color=(r, g, b))

            # Display the drawn image content on the screen
            Display.show_image(img)
            time.sleep(1)
            os.exitpoint()

    except KeyboardInterrupt as e:
        print("User manually stopped the program: ", e)
    except BaseException as e:
        print(f"Program encountered an exception: {e}")
    finally:
        # --- Step 4: Clean up and release resources ---
        print("Closing display and releasing resources...")
        Display.deinit()
        os.exitpoint(os.EXITPOINT_ENABLE_SLEEP)
        time.sleep_ms(100)
        MediaManager.deinit()
        print("Cleanup completed.")
```

1. `img.clear()`: Clear the memory canvas completely before starting each frame drawing.

2. `urandom.getrandbits()`: Obtain high-quality random numbers to determine the string position (x, y), color (r, g, b), and size. This introduces unpredictable dynamic behavior.

3. `img.draw_string_advanced()`: Perform the actual drawing operation on the memory canvas `img`.

4. `Display.show_image(img)`: Push or refresh the complete image already drawn in the memory canvas `img` to the physical screen at once. This mechanism of drawing in memory first and then displaying at once is called double buffering. It prevents screen tearing and flickering.

5. `time.sleep(1)`: Pause the program for 1 second. It controls the animation frame rate at 1 FPS, allowing each frame to be clearly visible.

   

## 3.4 Audio 

### 3.4.1 Audio Recording

#### 3.4.1.1 Experiment Overview

This section uses the WonderMK vision module to call the microphone module for audio recording via programming.

#### 3.4.1.2 Program Execution and Download

Find the file **3.3.1 Audio recording.py** in the [Source Code](https://drive.google.com/drive/folders/1hhLi6QNHqQPPTcH5hJpkwBDoj8O9Xgu0?usp=sharing) folder located in the same directory as this document. For detailed download steps, refer to [3.1 Program Download](#anther3.1).

#### 3.4.1.3 Program Outcome

After the program starts, the module automatically records for 5 seconds and then the recording file is automatically saved.

> [!NOTE]
>
> **An external speaker is required for audio playback.**
>
> <img class="common_img" src="../_static/media/chapter_3/section_3/media/image15.png"/>

#### 3.4.1.4 Program Analysis

* **Import the Required Library Files**

```py
import os
import sys
from media.media import * # Import media module for initializing vb buffer
from media.pyaudio import * # Import pyaudio module for audio capture
import media.wave as wave    # Import wav module for saving wav audio files
```

* **Recording Main Loop Analysis**

```python
def record_task(filename, duration):
    CHUNK = 44100//25   # Set audio chunk value
    FORMAT = paInt16    # Set sample precision
    CHANNELS = 1        # Set number of channels, mono
    RATE = 44100        # Set sample rate

    p = PyAudio()		# Instantiate object, initialize audio system

    try:
        # Create audio input stream
        input_stream = p.open(format=FORMAT,
                              channels=CHANNELS,		
                              rate=RATE,				
                              input=True,				# Input stream
                              frames_per_buffer=CHUNK)	# Set number of frames per buffer

        # Set input volume
        input_stream.volume(70, LEFT)
        input_stream.volume(85, RIGHT)

        # Enable automatic noise suppression (ANS)
        input_stream.enable_audio3a(AUDIO_3A_ENABLE_ANS)

        print("Start Recording...")
        frames = []

        # Collect audio data
        for i in range(0, int(RATE / CHUNK * duration)):
            data = input_stream.read()
            frames.append(data)
            if exit_check():
                break

        print("Stop Recording...")

        # Save to WAV file
        wf = wave.open(filename, 'wb')
        wf.set_channels(CHANNELS)
        wf.set_sampwidth(p.get_sample_size(FORMAT))
        wf.set_framerate(RATE)
        wf.write_frames(b''.join(frames))
        wf.close()
        print(f"The file has saved: {filename}")

        # Stop and close input stream
        input_stream.stop_stream()
        input_stream.close()

    except BaseException as e:
        sys.print_exception(e)
    finally:
        p.terminate() # Release audio object
```

1)  `for i in range(0, int(RATE / CHUNK * duration))`This is a counting loop for precise control of recording duration. It precalculates the total number of iterations required based on the audio sample rate `RATE`, block size `CHUNK`, and total duration to ensure the recording reaches the specified number of seconds.

2)  `data = stream.read()` function: Perform the core recording operation. The audio device reads a chunk of raw audio data from the hardware buffer of the input stream, which is the microphone.

3)  `frames.append(data) ` function: Add the audio data block `data` just captured from the microphone to a Python list named `frames`. This operation temporarily stores all audio data in memory in sequence, preparing for a single write to a file after recording ends.



### 3.4.2 Play Audio

#### 3.4.2.1 Experiment Overview

This section uses the WonderMK vision module to call the microphone module for audio playing via programming.

#### 3.4.2.2 Program Execution and Download

Find the **3.3.2 play_audio.py** file in the folder [Source Code](https://drive.google.com/drive/folders/1V7_MvFJTLm4LInTeJPSWajopKRCZEdRU?usp=sharing) located in the same directory as this document. For detailed download steps, refer to [3.1 Program Download](#anther3.1).

#### 3.4.2.3 Program Outcome

After program startup, the system checks if the playback file exists. If it exists, the program opens the file, performs audio playback, releases resources, and finally closes the file.

> [!NOTE]
>
> **An external speaker is required for audio playback.**
>
> <img class="common_img" src="../_static/media/chapter_3/section_3/media/image15.png"/>

#### 3.4.2.4 Program Analysis

* **Import the Required Library Files**

```py
import os
import sys
from media.media import * # Import media module
from media.pyaudio import * # Import pyaudio module
import media.wave as wave    # Import wav module
from machine import Pin
```

* **Enable the Power Amplifier Chip**

```
pin = Pin(48, Pin.OUT, pull=Pin.PULL_NONE, drive=7)
pin.value(1)
```

* **Recording Main Loop Analysis**

```py
def play_task(filename):
    try:
        # Check if file exists
        try:
            os.stat(filename)
        except OSError:
            print(f"Error: file not found {filename}")
            return

        wf = wave.open(filename, 'rb') # Open wav file
        CHUNK = int(wf.get_framerate()/25) # Set chunk based on file sample rate

        p = PyAudio()

        # Create audio output stream, parameters obtained from wav file
        output_stream = p.open(format=p.get_format_from_width(wf.get_sampwidth()),
                               channels=wf.get_channels(),
                               rate=wf.get_framerate(),
                               output=True,
                               frames_per_buffer=CHUNK)

        # Set output volume
        output_stream.volume(vol=85)

        print("Start Playing...")

        data = wf.read_frames(CHUNK) # Read first frame

        while data:
            output_stream.write(data)  # Write to audio stream
            data = wf.read_frames(CHUNK) # Read next frame
            if exit_check():
                break

        print("Stop Playing...")

        # Stop and close output stream
        output_stream.stop_stream()
        output_stream.close()
        p.terminate() # Release audio object
        wf.close()    # Close file

    except BaseException as e:
        sys.print_exception(e)
```

1)  `wf = wave.open(filename, 'rb')`: Open the previously saved **.wav** audio file.

2)  `p = PyAudio()` and `MediaManager.init()`: Initialize the audio core interface and underlying media hardware again as during recording to prepare for playback.

3)  `output_stream= p.open(...)`: Open an audio output stream. Read dynamically from the  **.wav** file.

4)  `data = wf.read_frames(CHUNK)`: Preload the first block of data. Before entering the loop, read a small block of audio data from the file into the variable `data` to prepare for starting the playback loop.

5)  `while data`: loop -> `stream.write(data)`: Command pushes the audio data block in the variable `data ` to the hardware playback buffer for sound output from the speaker.



### 3.4.3 Voice Wake-Up

#### 3.4.3.1 Experiment Overview

This section uses a program to learn how to call the microphone module for voice wake-up on the WonderMK vision module.

#### 3.4.3.2 Program Execution and Download

Navigate to the **3.3.3 keyword_spotting.py** file inside the [Source Code](https://drive.google.com/drive/folders/1V7_MvFJTLm4LInTeJPSWajopKRCZEdRU?usp=sharing) directory located in the same folder as this document. For detailed download steps, refer to [3.1 Program Download](#anther3.1).

#### 3.4.3.3 Program Outcome

After the program starts, the module enters silent listening mode. Upon detection of the designated voice, it plays the voice response “I am here” and resumes listening. When the program is closed, occupied resources are released.

> [!NOTE]
>
> **Say the wake word in a quiet environment with the module as close as possible when waking it up.**

#### 3.4.3.4 Program Analysis

* **Import the Required Library Files**

```py
from libs.PipeLine import ScopedTiming        # Performance analysis tool, used to count code block time consumption
from libs.AIBase import AIBase                # AI base class, encapsulates basic methods for model loading and inference
from libs.AI2D import Ai2d                    # AI2D hardware acceleration library (image/matrix processing)
from media.pyaudio import * # Standard interface for audio input and output (PyAudio-like)
from media.media import * # Media subsystem management (initialization/deinitialization)
import media.wave as wave                     # Library for reading/writing WAV format files
import nncase_runtime as nn                   # nncase NPU runtime library, used to load .kmodel models
import ulab.numpy as np                       # Embedded version of numpy, used for matrix operations
import aidemo                                 # Vendor-provided AI example library, contains optimized feature extraction (e.g., MFCC/Fbank)
import time                                   # Time control
import struct                                 # Binary data unpacking (Bytes -> Int/Float)
import gc                                     # Garbage collection, manual management required due to limited memory on embedded devices
import os, sys                                # System interfaces
```

* **KWS Business Logic Class Definition**

```py
class KWSApp(AIBase):
    def __init__(self, kmodel_path, threshold, debug_mode=0):
        super().__init__(kmodel_path)         # 1. Call parent class initialization, load kmodel model to NPU
        self.kmodel_path = kmodel_path        # Save model path
        self.threshold = threshold            # Set wake-up confidence threshold (0.0-1.0)
        self.debug_mode = debug_mode          # Debug flag
        # Initialize state cache: KWS model is usually streaming (e.g., GRU/LSTM/CRNN), need to save previous frame state
        # shape=(1, 256, 105) is the hidden state dimension required by the specific model
        self.cache_np = np.zeros((1, 256, 105), dtype=np.float)

    def preprocess(self, pcm_data):
        pcm_data_list = []
        # Audio format conversion: Bytes -> Float
        # Raw data is 16-bit Little Endian integer, traverse with step size 2
        for i in range(0, len(pcm_data), 2):
            # struct.unpack("<h"): '<' means little-endian, 'h' means short (2-byte signed integer)
            int_pcm_data = struct.unpack("<h", pcm_data[i:i + 2])[0]
            float_pcm_data = float(int_pcm_data)
            pcm_data_list.append(float_pcm_data)
        
        # Debug print: verify audio values are normal
        print("Preprocess first 10 samples:", pcm_data_list[:10]) 

        # Feature extraction
        # Use aidemo.kws_preprocess C underlying library for accelerated computation
        # fp is the globally defined feature processor handle, converts PCM samples to spectral features (e.g., MFCC)
        mp_feats = aidemo.kws_preprocess(fp, pcm_data_list)[0]
        
        # Dimension adjustment and Tensor conversion
        # Convert feature list to numpy array and reshape to model input shape (Batch, Time, Feature)
        mp_feats_np = np.array(mp_feats).reshape((1, 30, 40))
        
        # Build model input
        # Input 1: current audio features
        audio_input_tensor = nn.from_numpy(mp_feats_np)
        # Input 2: memory/state cache from previous frame (Streaming Inference)
        cache_input_tensor = nn.from_numpy(self.cache_np)
        
        return [audio_input_tensor, cache_input_tensor]

    def postprocess(self, results):
        with ScopedTiming("postprocess", self.debug_mode > 0):
            # Get model output
            logits_np = results[0]  # Classification scores for current frame
            self.cache_np = results[1] # Update state cache for next inference
            
            # Calculate probability
            # Assume logits_np shape is (Batch, Time, Class), axis=1 takes max over time dimension
            max_logits = np.max(logits_np, axis=1)[0]
            max_p = np.max(max_logits)    # Get maximum confidence
            idx = np.argmax(max_logits)   # Get class index corresponding to maximum confidence
            
            # Debug print
            print(f"max_p={max_p}, idx={idx}")
            
            # Threshold judgment
            # idx == 1 assumes corresponds to the preset wake word class (0 is usually background/unknown)
            if max_p > self.threshold and idx == 1:
                return 1
            else:
                return 0
```

- **Main Program Configuration and Initialization Area**

```py
if __name__ == "__main__":
    pin = Pin(48, Pin.OUT, pull=Pin.PULL_NONE, drive=7)
    pin.value(1)
    # System-level settings
    os.exitpoint(os.EXITPOINT_ENABLE)    # Enable IDE interrupt signal detection, allow stopping script via IDE
    nn.shrink_memory_pool()              # Shrink memory pool, free space for loading large model

    # Parameter configuration
    kmodel_path = "/sdcard/examples/kmodel/kws.kmodel"  # Wake word model path
    THRESH = 0.05                        # Trigger threshold (lower means easier to trigger)
    SAMPLE_RATE = 16000                  # Sample rate: 16kHz (speech recognition standard)
    CHANNELS = 1                         # Number of channels: mono
    FORMAT = paInt16                     # Sample depth: 16-bit integer
    # Chunk size per read: 0.3 seconds of data (16000 * 0.3 = 4800 samples)
    # This determines wake-up response latency and model input window size
    CHUNK = int(0.3 * SAMPLE_RATE)       
    reply_wav_file = "/sdcard/examples/utils/wozai.wav" # Reply audio after wake-up ("I'm here")

    # Initialize algorithm library
    # Create KWS feature extraction handle (C-level resource allocation)
    fp = aidemo.kws_fp_create()
    
    # Initialize audio subsystem
    MediaManager.init()                  # Initialize hardware media manager (required for KD233/K230)
    p = PyAudio()                        # Instantiate audio interface object
    # p.initialize(CHUNK)                # (Commented) Some versions may require pre-initialization

    # Configure and open audio stream
    # Input stream (microphone)
    input_stream = p.open(
        format=FORMAT, 
        channels=CHANNELS, 
        rate=SAMPLE_RATE, 
        input=True, 
        frames_per_buffer=CHUNK
    )
    input_stream.volume(vol=100)         # Max software gain, improve recording sensitivity

    # Output stream (speaker)
    output_stream = p.open(
        format=FORMAT, 
        channels=CHANNELS, 
        rate=SAMPLE_RATE, 
        output=True, 
        frames_per_buffer=CHUNK
    )

    # Instantiate business object
    kws = KWSApp(kmodel_path, threshold=THRESH, debug_mode=0)
```

* **Main Loop and Exception Handling**

```py
try:
        while True:
            # Check exit signal
            os.exitpoint() 
            
            with ScopedTiming("total", 1): # Measure total loop time
                # Read audio data
                # input_stream.read() returns bytes type
                pcm_data = input_stream.read()
                
                # Debug info: ensure no empty data is read
                print(f"Captured audio length: {len(pcm_data)} bytes") 
                print(f"First 10 bytes: {pcm_data[:10]}")

                # Execute inference (preprocess -> inference -> postprocess)
                res = kws.run(pcm_data)
                
                # Process result
                if res:
                    print("====Detected XiaohuanXiaohuan!====") # Wake word is "XiaohuanXiaohuan"
                    
                    # Play reply audio logic
                    wf = wave.open(reply_wav_file, "rb")      # Open wav file
                    wav_data = wf.read_frames(CHUNK)          # Read first frame chunk
                    while wav_data:
                        output_stream.write(wav_data)         # Write to audio output stream for playback
                        wav_data = wf.read_frames(CHUNK)      # Continue reading
                    
                    time.sleep(1)       # Wait 1 second after playback to avoid immediate re-trigger (debounce)
                    wf.close()          # Close file handle
                else:
                    print("Deactivated!") # Wake word not detected
                
                # Memory management
                gc.collect()            # Force garbage collection to prevent OOM (Out Of Memory) during long runs

    # --------------------------------------------------------------------------
    # Exception handling and resource release
    # --------------------------------------------------------------------------
    except Exception as e:
        sys.print_exception(e)          # Print error information
    finally:
        # Regardless of normal stop or error, the following cleanup must be performed
        input_stream.stop_stream()      # Stop data stream
        output_stream.stop_stream()
        input_stream.close()            # Close stream object
        output_stream.close()
        p.terminate()                   # Terminate PyAudio
        MediaManager.deinit()           # Release media hardware resources
        aidemo.kws_fp_destroy(fp)       # Destroy feature extraction handle
        kws.deinit()                    # Release NPU model resources
```



## 3.5 Video 

### 3.5.1 Video Recording

#### 3.5.1.1 Experiment Overview

This section describes how to use the WonderMK vision module to record video streams through programming.

#### 3.5.1.2 Program Execution and Download

Find the **3.5.1 Video_Recording.py** file in the [Source Code](https://drive.google.com/drive/folders/1hhLi6QNHqQPPTcH5hJpkwBDoj8O9Xgu0?usp=sharing) folder located in the same directory as this document. For detailed download steps, refer to [3.1 Program Download](#anther3.1).

#### 3.5.1.3 Program Outcome

Upon startup, the system creates an empty video file, performs quick recording while displaying the frame count (up to 200 frames). Then the file is sealed and closed, and a usable MP4 file is subsequently generated.

#### 3.5.1.4 Program Analysis

* **Video_Recording.py Program Analysis**

1. This section declares all underlying interfaces required for program execution .

```python
from media.mp4format import * # Import MP4 container encapsulation library for handling MP4 file protocol and format
from media.pyaudio import PyAudio  # Import audio capture library for digitizing microphone data
from machine import Pin        # Import hardware pin control library for direct chip GPIO operations
import os                      # Import operating system interface for handling file system and program exit points
```

2. This is the most critical hardware initialization step in the program. It directly determines whether sound is present.

```py
# ==========================================
# Must pull up pin 48 to power the audio codec chip on the mainboard, otherwise the microphone is physically muted
# ==========================================
pin = Pin(48, Pin.OUT, pull=Pin.PULL_NONE, drive=7)	# Set pin 48 to output mode, floating state, maximum output drive strength 7
pin.value(1)	# Set pin to 1, pull high.
```

3. Ensure the acquisition channel is clear before formal recording.

```py
# Instantiate PyAudio, trigger underlying I2C communication, initialize the microphone's ADC audio module
_dummy_audio = PyAudio()

if not hasattr(PyAudio, 'initialize'):
    PyAudio.initialize = lambda self, *args, **kwargs: 0
```

(1)  `_dummy_audio = PyAudio()`: Create a fake `_dummy_audio` object to force the system to complete the underlying configuration of the microphone analog-to-digital converter (ADC).

(2) `if not hasattr()` code patch: The `if` statement is a compatibility check to ensure the program does not report errors or crash even if the underlying library version is inconsistent.

4. The program defines the exit interface.

```py
def exit_check():
    try:
        os.exitpoint()
    except KeyboardInterrupt as e:
        print("user stop:", e)
        return True
    return False
```

(1) `os.exitpoint()` is used to detect whether an exit request exists, ensuring the program can be safely interrupted.

(2) `except KeyboardInterrupt as e:` Capture the exception `KeyboardInterrupt`. When the stop button is clicked in CanMV IDE, the underlying layer sends an interrupt signal to the Python virtual machine. After `os.exitpoint()` receives this signal, a `KeyboardInterrupt` exception is raised. The return value `True `notifies the caller that the user requests to stop execution.

5. The program defines the recording resolution to directly call the predefined width and height resolution below.

```py
def mp4_muxer_test():
    print("mp4_muxer_test start")
    width = 320	  	#Width resolution is 320
    height = 240	#Height resolution is 240
```

6. This is the core block for defining output video specifications. It tells the system to produce a product named `test.mp4`. The image must be in H.265 format and the audio in G.711U format.

```python
    mp4_muxer = Mp4Container() # Create MP4Container instance
    mp4_cfg = Mp4CfgStr(mp4_muxer.MP4_CONFIG_TYPE_MUXER) # Set to "mux" mode (audio and video combined)

    if mp4_cfg.type == mp4_muxer.MP4_CONFIG_TYPE_MUXER:	# If recording mode (determine current mode)
        file_name = "/data/test.mp4" # Define storage path
        # Configuration: H.265 video codec + 320x240 resolution + G.711U audio codec
        mp4_cfg.SetMuxerCfg(file_name, mp4_muxer.MP4_CODEC_ID_H265, width, height, mp4_muxer.MP4_CODEC_ID_G711U)

    mp4_muxer.Create(mp4_cfg) # Create instance based on configuration
    mp4_muxer.Start()         # Start recording stream
```

7. Data processing loop and resource recovery

```py
frame_count = 0
try:
    while True:
        if exit_check(): break # Check if user forcibly stops (e.g., pressing Ctrl+C)
        mp4_muxer.Process()    # Core action: capture one frame of image and one segment of audio and pack into MP4 file
        frame_count += 1	   # Accumulate current frame count
        if frame_count >= 200: break # Automatically stop after recording 200 frames
	except BaseException as e:	# Catch exception
        print("Exception:", e)	# Print exception
    
finally:
    mp4_muxer.Stop()    # Stop packaging, write file trailer information
    mp4_muxer.Destroy() # Destroy object, release memory space
```

(1) `frame_count = 0`: Used to calculate the recording frame rate.

(2)`Process()` : This function is the core of the entire program. It runs continuously in a loop, processing audio and video data every millisecond.

(3) `BaseException` is the base class for all exceptions in Python. If any unpredictable error occurs during recording, such as sudden removal of the storage card or a memory error, the program does not directly crash with a blank screen. Instead, it catches the error, prints a prompt message, and continues with the subsequent cleanup process.

(4)`finally` block is very important. Even if the program reports an error, `Stop` and `Destroy` are still executed. If this step is missing, the generated **.mp4** file often cannot be played due to the lack of a file footer, resulting in file corruption.

8. Program entry

```python
if __name__ == "__main__":
    os.exitpoint(os.EXITPOINT_ENABLE) # Enable the operating system's "exit point" detection function
    mp4_muxer_test() # Call the main test function defined above
```

(1) `if __name__ == "__main__":`  Ensure that recording starts only when this file is run directly and is not triggered when imported by other files.

(2) `os.exitpoint(os.EXITPOINT_ENABLE)`: This is a logic specific to embedded systems. It allows the operating system to more precisely reclaim the resources occupied by a process when an exception is detected or a user stop request is received.

### 3.5.2 Play Video

#### 3.5.2.1 Experiment Overview

This section uses a program to learn how to play a video stream with the WonderMK vision module.

#### 3.5.2.2 Program Execution and Download

Locate the file **3.5.2 Video_play.py** in the [Source Code](https://drive.google.com/drive/folders/1NA5YJt5sAC8HSwY-Cb_Op8uIx6RN28RO?usp=sharing) folder under the same directory as this document. For detailed download steps, refer to [3.1 Program Download](#anther3.1).

#### 3.5.2.3 Program Outcome

The screen lights up with the image displayed, and audio and video playback are synchronized. Once playback completion is detected, the system automatically stops and exits.

> [!NOTE]
>
> **An external speaker is required for audio playback.**
>
> <img class="common_img" src="../_static/media/chapter_3/section_3/media/image15.png"/>

#### 3.5.2.4 Program Analysis

1. Module Import and Library File Definition

```py
from machine import Pin     # import pin management library for controlling screen backlight and audio power
from media.player import * # import player core library for handling MP4 demuxing and audio/video decoding
from media.pyaudio import PyAudio # import audio low-level library to ensure audio output channel works properly
import os                   # used for system exit point check
import time                 # used to control time interval of playback wait loop
import sys                  # used to output detailed stack information when error occurs
```

2. Initialize Audio and Backlight Hardware

```py
# Audio chip power: pull up pin 48 to activate the audio Codec chip on the motherboard
audio_power = Pin(48, Pin.OUT, pull=Pin.PULL_NONE, drive=7)	#Set pin 48 to output mode, floating state, maximum output drive 7
audio_power.value(1)	#Set pin to 1, pull high.

# Screen backlight control (implemented inside the play_mp4_test function)
lcd_backlight = Pin(25, Pin.OUT, pull=Pin.PULL_NONE, drive=7)	#Set pin 25 to output mode, floating state, maximum output drive 7
lcd_backlight.value(1)	#Set pin to 1, pull high.
```

3. Event Callback Mechanism: This is the core logic of the player intelligence, used to solve the problem of how the program knows when a video has finished playing. Through the **Callback** mechanism, the player kernel automatically triggers this function when it detects the end of video playback, thereby notifying the main program to exit the loop.

```py
start_play = False # Define a global switch to identify the playback status

def player_event(event, data):
    global start_play				 # Obtain the "pass" to modify the global variable start_play
    if(event == K_PLAYER_EVENT_EOF): # Capture the "End of File" signal
        start_play = False           # After the video finishes playing, set the status to False
```

4. Playback Core Function Logic: This is the main business logic flow for product video playback.

```py
def play_mp4_test(filename):
    global start_play	# Obtain the "pass" to modify the global variable start_play
    player = None	# Declare player
```

```py
    try:
        # Create player object, default output to LCD screen (JD9852), synchronously display to CanMV-IDE
        player = Player(display_type = Display.JD9852, display_to_ide = True)

        # Turn on screen backlight
        lcd_backlight = Pin(25, Pin.OUT, pull=Pin.PULL_NONE, drive=7)	# Hardware initialization mentioned above, omitted here
        lcd_backlight.value(1)

        player.load(filename) # Load mp4 file
        player.set_event_callback(player_event) # Set player event callback, bind to player_event function
        player.start() # Start playback
        start_play = True
        print(f"Playing video: {filename}")
```

(1)`player = Player(...)`: Initialize the player to output to **JD9852 (320 x 240 screen)** and synchronously stream the image back to the computer IDE for preview.

(2)`start_play = True` : Assign the value `True` to the variable `start_play` for playing.

```py
#Wait for playback to finish
    while start_play:
        time.sleep(0.1)  # Release CPU pressure, check playback status every 100ms
        os.exitpoint()   # Check IDE stop signal in real time to prevent program freeze
```

```py
#Exception handling
except KeyboardInterrupt as e:
    print("user stop: ", e) # Catch user manual termination (e.g., Ctrl+C)
except BaseException as e:
    print("An exception occurred:")
    sys.print_exception(e)  # Catch any other errors (e.g., file corruption, hardware connection failure) and print detailed address
```

```python
finally:
        # Use finally to ensure player resources are released 
        if player:
            player.stop()
            print("play over")
```

The `finally` block ensures the player is forcibly closed even if a file error occurs during playback. Without executing `player.stop()`, a "Device busy" or video memory overflow error may occur when starting playback again.

5. Program Entry

```py
if __name__ == "__main__":
    os.exitpoint(os.EXITPOINT_ENABLE)	# Enable the operating system's "exit point" detection function
    # Play the test file just recorded
    play_mp4_test("/data/test.mp4")		# Call the playback core function defined above
```

The `play_mp4_test("/data/test.mp4")` contains the video path. To play another mp4 file, enter the path of the required mp4 file.



## 3.6 LVGL 

This section uses a program to learn the screen UI with the LVGL GUI library. To download the program, locate the corresponding program in the folder [Source Code](https://drive.google.com/drive/folders/1hhLi6QNHqQPPTcH5hJpkwBDoj8O9Xgu0?usp=sharing) under the same directory as this document. For detailed download steps, refer to [3.1 Program Download](#anther3.1).

### 3.6.1 LVGL Development Preparation (Key Section)

This section is a required foundational course for LVGL development and a key introductory course for the LVGL curriculum.

#### 3.6.1.1 LVGL Overview

**LVGL** (Light and Versatile Graphics Library) is an open source lightweight embedded graphics library designed for building **UI interfaces** on **MCU / SoC** devices such as touchscreens, LCDs, and TFTs.

**What LVGL Can Do**

LVGL can be used for: 

- Touchscreen UI such as buttons, sliders, lists
- Dashboard, waveform, and chart
- Smart device interface including robot, IoT, and industrial control
- Smart farm and smart home display interface

------

**Core Features of LVGL**

Lightweight and suitable for MCU

- Low RAM usage runs on tens of KB
- No operating system dependency works on bare metal RTOS and Linux

------

**Controls Are Highly Diverse**

Common controls include:

Label, Button, Slider, Switch, List /Table, Chart

------

Supports touch, key, and encoder

- Capacitive / resistive touch screen
- Physical buttons
- Rotary encoder

------

#### 3.6.1.2 Basic Structure of LVGL

An LVGL program typically consists of four steps:
```markdown
1. Initialize LVGL
2. Register display driver (screen)
3. Register input device (touch)
4. Create widgets (UI)
```

#### 3.6.1.3 Quick Start with LVGL

> [!NOTE]
>
> * **The program below only renders the LVGL drawn interface onto a 320 x 240 LCD. UI controls have not been implemented yet. It currently serves as an LVGL empty shell runtime environment with a blank display.**
>
> * **Open the 01.start.py file to start program for learning.**

1. Importing Library Files

```py
import lvgl as lv				# Import LVGL graphics library (core GUI framework)
import os
from media.media import *
from media.display import *		# Import display related modules (LCD driver, image, MediaManager, etc.)
import time  					# Explicitly import time module
from machine import Pin    		# Import pin, used to enable backlight
```

2. Define Global Variable for Backlight to Prevent Garbage Collection

```py
# Define a global variable to prevent it from being reclaimed
lcd_backlight = None
```

2. LCD Screen Resolution Definition

```py
# Display resolution configuration
DISPLAY_WIDTH = 320   # Display width
DISPLAY_HEIGHT = 240  # Display height
```

3. LVGL Display Driver Refresh Callback Function

```py
def disp_drv_flush_cb(disp_drv, area, color):
    """
    Display driver flush callback function
    Args:
        disp_drv: Display driver object
        area: Refresh area
        color: Color data
    """
    global disp_img1
    Display.show_image(disp_img1)  # Show image buffer
    time.sleep(0.01)  # Small delay to ensure stable display
    disp_drv.flush_ready()  # Notify LVGL that flush is complete
```

4. LCD Display Hardware Initialization

```py
def display_init():
    global lcd_backlight  # declare to modify the global variable
    """
    Display device initialization function
    """
    # Initialize JD9852 display 
    Display.init(
        Display.JD9852,
        width=DISPLAY_WIDTH,
        height=DISPLAY_HEIGHT,
        to_ide=True  # Enable IDE display function
    )

    lcd_backlight = Pin(25,Pin.OUT, pull=Pin.PULL_NONE, drive=7)	#Set physical GPIO pin 25 to output mode, disable internal pull-up/down resistors, set output drive strength to 7.
    lcd_backlight.value(1)	#Set pin to high level output (turn on backlight)

    # Initialize media manager 
    MediaManager.init()
```

5. LVGL Initialization (Core Function)

```py
def lvgl_init():
    """
    LVGL initialization function
    """
    global disp_img1

    # Initialize LVGL library 
    lv.init()

    # Create display buffer 
    disp_img1 = image.Image(
        DISPLAY_WIDTH, 	#width
        DISPLAY_HEIGHT,	#height
        image.BGRA8888  # Use BGRA8888 color format 
    )

    # Create display driver (tell LVGL: I have a 320x240 screen) 
    disp_drv = lv.disp_create(DISPLAY_WIDTH, DISPLAY_HEIGHT)

    # Set display buffers 
    disp_drv.set_draw_buffers(
        disp_img1.bytearray(),
        None,  # Single buffer mode 
        disp_img1.size(),
        lv.DISP_RENDER_MODE.DIRECT  # Direct rendering mode 
    )

    # Set flush callback 
    disp_drv.set_flush_cb(disp_drv_flush_cb)

    tp = touch_screen()
```

6. Configure Display Resource Release

```py
def display_deinit():
    # Allow system to enter sleep
    os.exitpoint(os.EXITPOINT_ENABLE_SLEEP)
    # Delay to wait for system state to stabilize
    time.sleep_ms(50)
    # Deinitialize display device
    Display.deinit()
    # Release media buffer
    MediaManager.deinit()
```

7. LVGL Resource Release

```Py
def lvgl_deinit():
    global disp_img1
    lv.deinit()			# Deinitialize LVGL
    del disp_img1		# Delete display buffer to free memory
```

8. Main Program

```py
def main():
    """
    Main function
    """
    try:
        # Initialize display device and LVGL 
        display_init()
        lvgl_init()
        print("LVGL initialization completed")

        # LVGL main loop 
        while True:
            # Run LVGL timer handler 
            period = lv.timer_handler_run_in_period(1)
            time.sleep_ms(period)

    except Exception as e:
        #Release resources upon exception
        display_deinit()
        lvgl_deinit()
        print(f"Error occurred: {e}")

if __name__ == "__main__":	#Program entry check
    main()
```



### 3.6.2 LVGL Button Example

This section describes how to create buttons and handle button click events in LVGL. When the button is pressed and released, `I was clicked!` is output in the CanMV IDE terminal.

<img class="common_img" src="../_static/media/chapter_3/section_5/media/image13.png"/>

#### 3.6.2.1 LVGL Button Program Analysis

> [!NOTE]
>
> * **This section covers LVGL button creation. The content of this section only adds button creation to the previous section program. The previous section program can be reused.**
> * **Open the 01.start.py program from the previous section or directly open 02.lvgl_button.py to start learning quickly.**

The following is a program analysis of the added button section only.

1. Import the Corresponding Library Files

```py
import lvgl as lv
import os
from media.media import *
from media.display import *
import time		# Explicitly import time module
from machine import Pin    	# Import pin to enable backlight
from machine import TOUCH	# Import touch screen driver class TOUCH
import os
```

2. Add Touch Control

```py
def callback(self, driver, data):
    # Initialize touch coordinates and state
    x, y, state = 0, 0, lv.INDEV_STATE.RELEASED

    # Read 1 touch point from hardware touchscreen
    tp = self.touch.read(1)

    # If touch data is read
    if len(tp):
        # Read x, y coordinates and touch event type of the touch point
        x, y, event = tp[0].x, tp[0].y, tp[0].event

        # ======== Y-axis inversion =========
        # Due to inconsistent orientation between screen coordinate system and touch coordinate system
        # Y-axis needs to be flipped
        y = DISPLAY_HEIGHT - 1 - y
        # =========================

        # event == 2 or 3 usually indicates press or continuous press
        if event == 2 or event == 3:
            state = lv.INDEV_STATE.PRESSED
    # Pass coordinates to LVGL
    data.point = lv.point_t({'x': x, 'y': y})

    # Pass touch state to LVGL
    data.state = state
```

3. Initialize Touch and Key Click Events

```py
# Initialize touch screen input device
    tp = touch_screen()
```

4. Button Click Event Callback

```py
# Button click event handling
def on_click(event):
    print("I was clicked!")
```

5. Button Initialization

```py
def create_button():
    """
    Create button function
    """
    # Create button widget 
    btn = lv.btn(lv.scr_act())
    # Center align button 
    btn.align(lv.ALIGN.CENTER, 0, 0)
    # Create label 
    label = lv.label(btn)
    # Set button text 
    label.set_text("Button")
    # Add click event handler 
    btn.add_event(on_click, lv.EVENT.CLICKED, None)
```

6. Main Function

```py
def main():
    """
    Main function
    """
    try:
        # Initialize display device
        display_init()
        # Initialize LVGL
        lvgl_init()
        # Create button
        create_button()
        print("LVGL initialization completed")
        # LVGL main loop
        while True:
            # Run LVGL timer handler function
            period = lv.timer_handler_run_in_period(1)
            # Sleep based on the time returned by LVGL
            time.sleep_ms(period)

    except Exception as e:
        # On exception, release resources
        display_deinit()
        lvgl_deinit()
        print(f"Error occurred: {e}")

if __name__ == "__main__":
    # Call main function
    main()
```



### 3.6.3 LVGL Slider

#### 3.6.3.1 Experiment Overview

This section describes how to create a slider and handle its slide event in LVGL. When the slider on the screen is dragged, the current slide progress is output in the CanMV IDE terminal.

<img class="common_img" src="../_static/media/chapter_3/section_5/media/image14.png"/>

#### 3.6.3.2 LVGL Slider Program Analysis

> [!NOTE]
>
> * **This section tutorial covers LVGL slider creation. The content only adds slider creation to the first section tutorial. The program from the first section can be reused.**
> * **Open the program 01.start.py from the previous section or directly open the 03.lvgl_slider.py file quick start to begin learning.**

The following is a program analysis of the added slider section only.

1. Import the Corresponding Library Files

```py
import lvgl as lv
import os
from media.media import *
from media.display import *
import time		# Explicitly import time module
from machine import Pin    	# Import pin to enable backlight
from machine import TOUCH	# Import touch screen driver class TOUCH
import os
```

2. Add Touch Control

```py
def callback(self, driver, data):
    # Initialize touch coordinates and state
    x, y, state = 0, 0, lv.INDEV_STATE.RELEASED

    # Read 1 touch point from hardware touchscreen
    tp = self.touch.read(1)

    # If touch data is read
    if len(tp):
        # Read x, y coordinates and touch event type of the touch point
        x, y, event = tp[0].x, tp[0].y, tp[0].event

        # ======== Y-axis inversion =========
        # Due to inconsistent orientation between screen coordinate system and touch coordinate system
        # Y-axis needs to be flipped
        y = DISPLAY_HEIGHT - 1 - y
        # =========================

        # event == 2 or 3 usually indicates press or continuous press
        if event == 2 or event == 3:
            state = lv.INDEV_STATE.PRESSED
    # Pass coordinates to LVGL
    data.point = lv.point_t({'x': x, 'y': y})

    # Pass touch state to LVGL
    data.state = state
```

3. Initialize Touch and Key Click Events

```py
# Initialize touch screen input device
    tp = touch_screen()
```

4. Button Click Event Callback

```py
# Button click event handling
def on_click(event):
    print("I was clicked!")
```

5. Define the Slider Callback Function

```py
def slider_event_cb(e):
    slider = lv.slider.__cast__(e.get_target())		# Get the drag percentage of the slider
    print(f'value: {slider.get_value()}%')			# Print the drag percentage of the slider
```

6. Slider Creation Function

```py
def create_slider():
	# Create a Slider control on the current screen
    slider = lv.slider(lv.scr_act())	# Create slider object	
    slider.center()						# Center display
    slider.add_event(slider_event_cb, lv.EVENT.VALUE_CHANGED, None) # Add event listener to slider
```

7. Main Function

```py
def main():
    """
    Main function
    """
    try:
        # Initialize display device and LVGL
        display_init()
        lvgl_init()
        # Call slider creation function
        create_slider() 
        print("LVGL initialization completed")

        # LVGL main loop
        while True:
            # Run LVGL timer handler
            period = lv.timer_handler_run_in_period(1)
            time.sleep_ms(period)

    except Exception as e:
        display_deinit()
        lvgl_deinit()
        print(f"Error occurred: {e}")

if __name__ == "__main__":
    main()

```



### 3.6.4 LVGL Image Display

This section covers LVGL image display.

<img class="common_img" src="../_static/media/chapter_3/section_5/media/image15.png"/>

#### 3.6.4.1 LVGL Image Display Program Analysis

> [!NOTE]
>
> * **This section tutorial covers image display in LVGL. The content of this section only adds image display to the first course. The program from the first course can be reused.**
> * **Open the program from the previous course in 01.start.py or directly open 04.lvgl_image.py to start learning quickly.**
> * **Before starting, ensure the hiwonder.png image exists in the CanMV\sdcard\LVGL path.**
> * **If the image is missing, go to the image directory in [1. Tutorials\3. Multimedia Course\03 Fonts and image\hiwonder.png](https://drive.google.com/drive/folders/1ORagrZgwH5criYtFZablWVnRPb4_yDkX?usp=sharing) and place the image in the directory CanMV\sdcard\LVGL\hiwonder.png.**

The following is a program analysis of the added image display section.

1. Define the Image Display Function

```py
def load_image():
    # Try to open and read the PNG image file
    try:
        with open("/sdcard/hiwonder.png",'rb') as f:	#'rb' : read in binary mode
            png_data = f.read()
    except:
        print("Could not find logo") # Could not find logo file 

    # Create LVGL image descriptor
    img_logo = lv.img_dsc_t({
      'data_size': len(png_data),  # Set image data size 
      'data': png_data             # Set image binary data 
    })

    # Create image object and display on screen   
    img1 = lv.img(lv.scr_act())    # Create image widget 
    img1.set_src(img_logo)         # Set image source 
    img1.align(lv.ALIGN.CENTER, 0, 0)  # Center alignment 
```

2. Main Function

```py
def main():
    """
    Main function
    """
    try:
        # Initialize display device and LVGL 
        display_init()
        lvgl_init()
        load_image() 	# Call image display function to display image on screen
        print("LVGL initialization completed")

        # LVGL main loop 
        while True:
            # Run LVGL timer handler 
            period = lv.timer_handler_run_in_period(1)
            time.sleep_ms(period)

    except Exception as e:
        display_deinit()
        lvgl_deinit()
        print(f"Error occurred: {e}")

if __name__ == "__main__":
    main()
```



### 3.6.5 Creating a Text Box and Keyboard in LVGL

This section describes the LVGL touch keyboard.

<img class="common_img" src="../_static/media/chapter_3/section_5/media/image16.png"/>

#### 3.6.5.1 LVGL Touch Keyboard Program Analysis

> [!NOTE]
>
> * **This section tutorial covers the LVGL touch keyboard. The content of this section only adds the LVGL touch keyboard to the first section course. The program from the first section can be reused.**
> * **Open the program 01.start.py from the previous section or directly open the file 05.lvgl_keyboard.py to start learning.**

1. Import the Library Files

```py
import lvgl as lv
import os
from media.media import *
from media.display import *
import time  # Explicitly import time module
from machine import Pin     # Import pin to enable backlight
from machine import TOUCH	# Import Touch for screen touch control
import os
```

2. Add Touch Control

```py
def callback(self, driver, data):
    # Initialize touch coordinates and state
    x, y, state = 0, 0, lv.INDEV_STATE.RELEASED

    # Read 1 touch point from hardware touchscreen
    tp = self.touch.read(1)

    # If touch data is read
    if len(tp):
        # Read x, y coordinates and touch event type of the touch point
        x, y, event = tp[0].x, tp[0].y, tp[0].event

        # ======== Y-axis inversion =========
        # Due to inconsistent orientation between screen coordinate system and touch coordinate system
        # Y-axis needs to be flipped
        y = DISPLAY_HEIGHT - 1 - y
        # =========================

        # event == 2 or 3 usually indicates press or continuous press
        if event == 2 or event == 3:
            state = lv.INDEV_STATE.PRESSED
    # Pass coordinates to LVGL
    data.point = lv.point_t({'x': x, 'y': y})

    # Pass touch state to LVGL
    data.state = state
```

3. Initialize Touch and Key Click Events

```py
# Initialize touch screen input device
    tp = touch_screen()
```

3. Key Matrix Event Handling

```py
def btnm_event_handler(e, ta):	 #e:LVGL event ; ta:text input box
    obj = lv.btnmatrix.__cast__(e.get_target())		 #Use __cast__() for type casting
    txt = obj.get_btn_text(obj.get_selected_btn())	 #Get the text of the currently pressed button.
    #Handle different button logic
    if txt == lv.SYMBOL.BACKSPACE:
        ta.del_char()	 #Backspace.
    elif txt == lv.SYMBOL.NEW_LINE:
        pass				#Carriage return and line feed
    elif txt in ["Shift", "alt"]:
        return				#Return, not processed yet
    elif txt == "Space":
        ta.add_text(" ")	#Space
    else:
        ta.add_text(txt)	#Normal character input.
```

4. Create a Text Input Box

```py
def create_textarea():
    ta = lv.textarea(lv.scr_act())	 	 #Create text input area
    ta.align(lv.ALIGN.TOP_MID, 0, 20)	 #Top center
    ta.set_one_line(True)				 #Single line input area
    return ta
```

5. Create a Key Matrix

```py
def create_btnm(ta):
    btnm_map = [
        "Q", "W", "E", "R", "T", "Y", "U", "I", "O", "P", "\n",
        "A", "S", "D", "F", "G", "H", "J", "K", "L", "\n",
        "Shift", "Z", "X", "C", "V", "B", "N", "M", lv.SYMBOL.BACKSPACE, "\n",
        "alt", "Space", lv.SYMBOL.NEW_LINE, ""
    ]	# Define which characters the matrix keyboard buttons contain

    btnm = lv.btnmatrix(lv.scr_act())	

    # ======== Set button matrix size according to screen size ========
    btnm_width = DISPLAY_WIDTH	# Define keyboard width as screen width
    btnm_height = int(DISPLAY_HEIGHT * 0.6)  # Button area occupies 60% of screen
    btnm.set_size(btnm_width, btnm_height)	 # Place at bottom of screen
    btnm.align(lv.ALIGN.BOTTOM_MID, 0, -5)	 # Bind button event
    # ============================================

    btnm.add_event(lambda e: btnm_event_handler(e, ta), lv.EVENT.VALUE_CHANGED, None)
    btnm.clear_flag(lv.obj.FLAG.CLICK_FOCUSABLE)
    btnm.set_map(btnm_map)

```

6. Main Function

```py
def main():
    try:
        display_init()
        lvgl_init()
        ta = create_textarea()						# Call text area creation function
        create_btnm(ta)								# Call matrix creation function
        print("LVGL initialization completed")

        while True:
            period = lv.timer_handler_run_in_period(1)
            ta.add_state(lv.STATE.FOCUSED)			# Force the text input area ta to be in the "focused" state
            time.sleep_ms(period)

    except Exception as e:
        display_deinit()
        lvgl_deinit()
        print(f"Error occurred: {e}")

# =======================
# Program entry point
# =======================
if __name__ == "__main__":
    main()
```



### 3.6.6 LVGL Chinese Font Generation and Display (Optional)

This section describes how to create an LVGL Chinese font library and display Chinese and English text on the screen.

> [!NOTE]
>
> **In the LVGL features and components introduced earlier, the default font has been used throughout. However, the default font does not support Chinese character display. To properly display Chinese characters, a custom font library must be generated.**

#### 3.6.6.1 Font Generation

1. Prepare a font file before generating the font. Save the font file in TTF or WOFF format as the target style for the font library. In this section, Source Han Sans is used as an example.

> [!NOTE]
>
> **SourceHanSansSC-Normal-Min.ttf is a lightweight font file of Source Han Sans Simplified Chinese. Source Han Sans is a free commercial font fully developed by Adobe + Google.**
>
> **SourceHanSansSC - Normal - Min .ttf**
> **│                			│         │**
> **│                			│         └─ Min version with trimmed character set**
> **│              			  └─ Font weight: Normal**
> **└─ Source Han Sans Simplified Chinese**

2. Prepare the required fonts in advance. The Source Han Sans font used in this course is located in the [**Fonts and image**](https://drive.google.com/drive/folders/1ORagrZgwH5criYtFZablWVnRPb4_yDkX?usp=sharing) folder under the same directory as this document.

<img class="common_img" src="../_static/media/chapter_3/section_5/media/image17.png"/>

3. Use the font converter provided by LVGL to generate the required font library. Open [https://lvgl.io/tools/fontconverter](https://lvgl.io/tools/fontconverter) to access the font converter. Then fill in the forms according to the image below.

<img class="common_img" src="../_static/media/chapter_3/section_5/media/image18.png"/>

4. Click **Browse** to select the corresponding style font. The directory is **[1. Tutorials\3. Multimedia Course\03 Fonts and image\SourceHanSansSC-Normal-Min.ttf](https://drive.google.com/drive/folders/1ORagrZgwH5criYtFZablWVnRPb4_yDkX?usp=sharing)**.

<img class="common_img" src="../_static/media/chapter_3/section_5/media/image19.png"/>

5. Fill in the forms based on the image below and submit to generate the corresponding font library file.

```
Shenzhen Hiwonder Technology Co.,Ltd 
Founded in 2015, 
it provides comprehensive solutions for artificial intelligence education.
With robots as the carrier,
it helps users better learn artificial intelligence knowledge and robotics technology.
```

<img class="common_img" src="../_static/media/chapter_3/section_5/media/image20.png"/>

6. Place the generated font library file in the **CanMV\sdcard\LVGL** path on the SD card.

<img class="common_img" src="../_static/media/chapter_3/section_5/media/image21.png"/>

#### 3.6.6.2 Font Display Program Analysis

> [!NOTE]
>
> * **This section covers LVGL font display. The content of this section only adds font display to the first section tutorial. The program from the first section can be reused.**
> * **Open the program 01.start.py from the previous section or directly open the file 06.lvgl_font.py to begin learning.**
> * **Before starting, ensure the corresponding font file exists in the specified path CanMV\sdcard\LVGL.**

1. Define the Font Display Function

```py
def create_label():
    scr = lv.scr_act()	# Get current active screen
    scr.set_scrollbar_mode(lv.SCROLLBAR_MODE.OFF) # Hide scrollbar

    my_font = lv.font_load("A:/sdcard/LVGL/SourceHanSansSC_HW_25.bin")	# Load external font library

    # Remove extra newline characters
    text = '''Shenzhen Hiwonder Technology Co.,Ltd 
Founded in 2015, 
it provides comprehensive solutions for artificial intelligence education.
With robots as the carrier,
it helps users better learn artificial intelligence knowledge and robotics technology.
'''.strip()	# .strip()  Remove leading and trailing extra newlines and spaces

    label = lv.label(scr)	# Create Label widget
    label.set_style_text_font(my_font, 0)	# Set Label widget font

    # Limit width and set line break mode (optional)
    label.set_width(DISPLAY_WIDTH - 20) # Leave some margin to limit space width
    label.set_style_text_align(lv.TEXT_ALIGN.CENTER, 0) # Center text

    label.set_text(text)	# Set Label widget text content
    label.align(lv.ALIGN.CENTER, 0, 0)	# Center the Label widget on the screen
```

2. Main Function

```py
def main():
    """
    Main function
    """
    try:
        # Initialize display device and LVGL 
        display_init()
        lvgl_init()
        print("LVGL initialization completed")
        create_label() # Call font display function in main function to display font on screen
        # LVGL main loop 
        while True:
            # Run LVGL timer handler 
            period = lv.timer_handler_run_in_period(1)
            time.sleep_ms(period)

    except Exception as e:
        display_deinit()
        lvgl_deinit()
        print(f"Error occurred: {e}")

if __name__ == "__main__":
    main()
```

3. Program Outcome

<img class="common_img" src="../_static/media/chapter_3/section_5/media/image22.png"/>