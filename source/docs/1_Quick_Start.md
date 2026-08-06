# 1. Quick Start

## 1.1 WonderMK Peripheral Introduction

### 1.1.1 Peripheral Interface Overview

<img class="common_img" src="../_static/media/chapter_1/section_1/media/image30.png"  />

| Interface | Description | Interface | Description |
| --------- | ----------- | --------- | --------------- |
| 1         | TF card slot | 7         | RGB LED  |
| 2         | 10-pin GPIO interface | 8         | Back button |
| 3         | Speaker interface | 9         | I2C interface |
| 4         | UART serial port | 10        | 2.4-inch capacitive LCD touchscreen |
| 5         | Type-C port | 11        | 2MP HD camera |
| 6         | Reset button | 12        | Aluminum heat sink |

### 1.1.2 Peripheral Interface Pin Indication

<img class="common_img" src="../_static/media/chapter_1/section_1/media/image66.png" width="500px" />

<img class="common_img" src="../_static/media/chapter_2/section_3/media/image19.png" width="500px"   />



## 1.2 Image Flashing

> [!Note]
>
> **Those who purchased the SD card version can skip this step, as the SD card is pre-flashed with the image at the factory.**

### 1.2.1 Preparation

As flashing the image will format the SD card, back up any data on the card in advance. Prepare a card reader, a 32 GB SD card, 8 GB or larger recommended, and a computer with Internet access. Then insert the SD card to the card reader and connect the card reader to any USB port on the computer.

<img  class="common_img"   src="../_static/media/chapter_1/section_1/media/image2.jpg" width="100px" />

<img  class="common_img"   src="../_static/media/chapter_1/section_1/media/image3.png" width="100px" />

### 1.2.2 Install SD Formatting Tool

1) Install the SD Card Formatter tool first. The installation package of **SD Card Formatter** can be found at **[2. Softwares\2.2 SD Card Formatting Tool](https://drive.google.com/drive/folders/1UiES7iQSwXDL-qLF4ZDXb0uDkfOd-rc2?usp=sharing)**.

<img class="common_img" src="../_static/media/chapter_1/section_1/media/image4.png"  />

2) The installation method is as follows. Double-click to open the installation package. Wait a moment and then click **Next**.

<img class="common_img" src="../_static/media/chapter_1/section_1/media/image5.png"  />

3) Check the agreement box. Then click **Next**.

<img class="common_img" src="../_static/media/chapter_1/section_1/media/image6.png"  />

4) Click **Change...** to select the installation directory or click **Next** to proceed with the installation.

<img class="common_img" src="../_static/media/chapter_1/section_1/media/image7.png"  />

5) Here, take the installation path modification as an example. Click **Change...**

<img class="common_img" src="../_static/media/chapter_1/section_1/media/image8.png"  />

6) Click the dropdown menu at item 1. Then select the desired installation path at item 2.

<img class="common_img" src="../_static/media/chapter_1/section_1/media/image9.png"  />

7) Select the download path in item 1 or enter the path in item 2. After the selection is complete, click **OK** in item 3 to confirm.

<img class="common_img" src="../_static/media/chapter_1/section_1/media/image10.png"   />

8) Click **Next** to continue the installation.

<img class="common_img" src="../_static/media/chapter_1/section_1/media/image11.png"  />

9) Confirm the installation directory path. After confirmation, click **Install** to start the installation.

<img class="common_img" src="../_static/media/chapter_1/section_1/media/image12.png"  />

10. Finally, click **Finish** to complete the installation.

<img class="common_img" src="../_static/media/chapter_1/section_1/media/image13.png"  />

### 1.2.3 Formatting an SD Card

1) Insert the SD card into a card reader. Then connect the card reader to any USB port on the computer. Open the formatting tool **SD Card Formatter** <img src="../_static/media/chapter_1/section_1/media/image14.png"  />.

<img class="common_img" src="../_static/media/chapter_1/section_1/media/image15.png"  />

2) Select the corresponding drive letter. If the SD card drive letter is unknown, remove the card and open **This PC**. After inserting the card reader, the newly detected drive letter is the SD card drive letter.

> [!Note]
>
>**If the SD card is detected by the system with multiple drive letters, select any one of them.**

<img class="common_img" src="../_static/media/chapter_1/section_1/media/image16.png"  />

3) Click **Format** to start formatting.

<img class="common_img" src="../_static/media/chapter_1/section_1/media/image17.png"  />

4) Click **Yes** to confirm and start formatting.

<img class="common_img" src="../_static/media/chapter_1/section_1/media/image18.png"  />

5) Click **OK** to complete the SD card formatting.

<img class="common_img" src="../_static/media/chapter_1/section_1/media/image19.png"  />

### 1.2.4 Firmware Flashing

1) Insert the formatted SD card into a card reader. Then connect the card reader to any USB port on the computer. Open the **rufus** image burning tool located at the path **[2. Softwares\2.4 Image Flashing Tool](https://drive.google.com/drive/folders/1Sy2MA3_N996iB_BB1iBcqo5pEYB3F3-L?usp=sharing)**.

<img class="common_img" src="../_static/media/chapter_1/section_1/media/image20.png"  width="350px"/>



<img class="common_img" src="../_static/media/chapter_1/section_1/media/image21.png"  />

2) Select the corresponding SD card drive letter.

<img class="common_img" src="../_static/media/chapter_1/section_1/media/image22.png"  />

3) Click **SELECT** to choose the image for flashing.

<img class="common_img" src="../_static/media/chapter_1/section_1/media/image23.png"  />

4) Select the **CanMV_WonderMK_Hiwonder_micropython_local_nncase** image under the **[3. Chip Data & Image & AI Model Files](https://drive.google.com/drive/folders/1R-k1NBQhDQQuWG54XwKPfXjLde6hVAoT?usp=sharing)** path and then click **Open**.

<img class="common_img" src="../_static/media/chapter_1/section_1/media/image24.png"  />

5) Click **START** to begin firmware flashing.

<img class="common_img" src="../_static/media/chapter_1/section_1/media/image25.png"  />

6) In the pop-up dialog box, select **OK**. Wait a moment for the flashing to complete.

<img class="common_img" src="../_static/media/chapter_1/section_1/media/image18.png"  />

7. Click **CLOSE** to complete the SD card flashing process.

<img class="common_img" src="../_static/media/chapter_1/section_1/media/image27.png"  />

### 1.2.5 System Files

1. Insert the SD card into the vision module and connect it to the computer. Then open **This PC** and the CanMV device can be found as shown below, as CanMV WonderMK system has a built-in file system.

<img src="../_static/media/chapter_1/section_1/media/image35.png" class="common_img" style="width:900px"/>

2. After opening, two drive letters appear: **sdcard** and **data**.

<img src="../_static/media/chapter_1/section_1/media/image33.png" class="common_img" style="width:900px"/>

3. The **sdcard** drive letter stores some MicroPython library files and official example program files.

<img src="../_static/media/chapter_1/section_1/media/image34.png" class="common_img" style="width:900px"/>

4. The **data** drive letter is the remaining available space of the SD card.

## 1.3 GUI Interface 

### 1.3.1 First Power-On Flow Interface

1. Insert the SD card with the flashed image into the module. Connect the module to power using a Type-C cable. Select the working language for the module and then click **Next**. The first boot takes some time, about half a minute before the screen starts loading the interface. Wait for a moment.

<img src="../_static/media/chapter_1/section_1/media/image56.png" class="common_img" style="width:500px"/>

> [!Note]
>
> **The module working language can be switched independently during later use. See [1.3.4 System Settings and Test](#anther1.3.4) for details.**

2. The module starts scanning for available Wi-Fi networks, with a list displayed on the screen. Slide the screen up or down to find an accessible hotspot. The hotspot must provide internet access. Tap the hotspot to select it.

<img src="../_static/media/chapter_1/section_1/media/image57.png" class="common_img" style="width:500px"/>

> [!Note]
>
> **Tap "Skip" to proceed without network configuration. In this case, the module can use offline functions except "Large AI Model". Later networks can be connected or switched independently. See [1.3.4 System Settings and Test](#anther1.3.4) for details.**

3. Tap **Enter password** and enter the password on the pop-up on-screen keyboard.

<img src="../_static/media/chapter_1/section_1/media/image58.png" class="common_img" style="width:500px"/>

<img src="../_static/media/chapter_1/section_1/media/image59.png" class="common_img" style="width:500px"/>

4. After the input is complete, tap the **Done** icon.

5. Tap the **Connect** icon.

<img src="../_static/media/chapter_1/section_1/media/image60.png" class="common_img" style="width:500px"/>

6. Wait for network configuration to complete. Then tap the finish icon.

7. After the above configuration is finished, the first power-on process is finished. The GUI function interface is entered as shown below. Subsequent power-on will directly enter this interface.

<img src="../_static/media/chapter_1/section_1/media/image36.png" class="common_img" style="width:500px"/>

### 1.3.2 System Information Display Area

1. SD: 0.7% SD card space usage
2. MEM: 15.1% System memory usage
3. CPU: 34.0% WonderMK chip usage

<img src="../_static/media/chapter_1/section_1/media/image37.png" class="common_img" style="width:500px"/>



### 1.3.3 AI Vision and Large AI Model

> [!Note]
>
> * **Unless otherwise specified, each function interface in this section is accessed by tapping the screen icon and exited by swiping up from the bottom of the screen.**
> * **This section provides only a brief introduction. The functions can be explored independently. Detailed usage instructions for specific functions are provided later.**
> * **To experience the large AI model functions, refer to the "Large AI Model Configuration and Usage" document in the same directory to configure the API.**

1. The first page includes **AiFace** for face recognition, **AiBody** for body recognition, **AiApply** for multi-module models, and **AiLLM** for the XiaoZhi large AI model. Swipe left on the middle part of the screen to switch to the function icons on the second page.

<img src="../_static/media/chapter_1/section_1/media/image38.png" class="common_img" style="width:500px"/>

2. The second page includes **Color Detect**, **Image Detect**, **Code Detect**, and **Drawing**. Swipe right on the middle part of the screen to switch to the function icons on the first page.

<img src="../_static/media/chapter_1/section_1/media/image41.png" class="common_img" style="width:500px"/>



### 1.3.4 System Settings and Test

<p id="anther1.3.4"></p>

<img src="../_static/media/chapter_1/section_1/media/image61.png" class="common_img" style="width:500px"/>

* #### Files

System files can be viewed by swiping up or down the screen to browse or tapping a file directory to open its subdirectory.

<img src="../_static/media/chapter_1/section_1/media/image42.png" class="common_img" style="width:500px"/>

* #### Photos

Check the image files saved in the **data\Photos** directory of the WonderMK vision module. If multiple captured image files are saved, swipe left or right on the screen to switch to the previous or next image.

> [!Note]
>
> * **If no captured images are saved, the module displays no images found in the album folder.**
> * **The album opens the image file with the earliest creation date by default. To view the latest image, swipe right.**

<img src="../_static/media/chapter_1/section_1/media/image43_1.png" class="common_img" style="width:500px"/>

<img src="../_static/media/chapter_1/section_1/media/image43_2.jpg" class="common_img" style="width:500px"/>

* #### Camera

Click the shutter icon ① in the figure below to save the currently displayed frame to **data\Photos**. Then click the photo icon ② in the figure below to go to the **Photos** interface and view previously captured images.

<img src="../_static/media/chapter_1/section_1/media/image44.png" class="common_img" style="width:500px"/>

* #### Settings

1. The **Settings** includes Network settings, Audio settings, Device information display, and Language switching.

2. The **Network** allows connection to or switching between WiFi networks. The currently connected WiFi displays an icon below.

<img src="../_static/media/chapter_1/section_1/media/image45.png" class="common_img" style="width:500px"/>

3. The **Audio** adjusts the volume of the connected external speaker and the recording gain of the built-in microphone.

<img src="../_static/media/chapter_1/section_1/media/image46.png" class="common_img" style="width:500px"/>

4. The **Device** displays system information including device name, system version, memory and storage.

<img src="../_static/media/chapter_1/section_1/media/image47.png" class="common_img" style="width:500px"/>

5. The **Language** allows setting the working language. English is one of the supported working languages.

<img src="../_static/media/chapter_1/section_1/media/image48.png" class="common_img" style="width:500px"/>

*   **Tester**

1. The **Tester** includes the module top RGB LED, buzzer, MIC, and camera tests.

<img src="../_static/media/chapter_1/section_1/media/image49.jpg" class="common_img" style="width:500px"/>

2. **RGB LED Test**: Slide the brightness slider on the left to observe the RGB light change from completely off to full brightness.

<img src="../_static/media/chapter_1/section_1/media/image50_1.png" class="common_img" style="width:500px"/>

<img src="../_static/media/chapter_1/section_1/media/image50_2.jpg" class="common_img" style="width:500px"/>

3. Tap any color area on the color wheel. The wheel center and the top RGB light then switch to the selected color simultaneously.

<img src="../_static/media/chapter_1/section_1/media/image50_3.png" class="common_img" style="width:500px"/>

<img src="../_static/media/chapter_1/section_1/media/image50_4.jpg" class="common_img" style="width:500px"/>

4. **Buzzer Test**: The volume slider on the left sets the sound level. The frequency slider on the right sets the buzzer frequency.

<img src="../_static/media/chapter_1/section_1/media/image51.png" class="common_img" style="width:500px"/>

5. Tap the camera icon at the bottom left. After entering, the real-time camera capture image is displayed.

<img src="../_static/media/chapter_1/section_1/media/image54.png" class="common_img" style="width:500px"/>

6. Tap the screen and the **Back** function icon will appear at the top of the screen. Tap it to return to the **Tester** interface.

<img src="../_static/media/chapter_1/section_1/media/image52.jpg" class="common_img" style="width:500px"/>

<img src="../_static/media/chapter_1/section_1/media/image52_1.png" class="common_img" style="width:500px"/>

7. Tap the microphone icon in the lower left corner to test the MIC and external speaker of the WonderMK vision module.

> [!Note]
>
> * **If an external speaker is not configured, skip this step.**
>
> * **Before starting the test, connect the external speaker to the WonderMK vision module as shown below.**
>

<img src="../_static/media/chapter_1/section_1/media/image55.png" class="common_img" style="width:500px"/>

<img src="../_static/media/chapter_1/section_1/media/image53.png" class="common_img" style="width:500px"/>

8. Press and hold the microphone icon. When a green dot appears in the upper left corner of the screen and the icon in the lower left corner changes to the recording icon, this indicates the microphone is recording. Then speak test phrases and release the icon to stop recording.

<img src="../_static/media/chapter_1/section_1/media/image55_1.png" class="common_img" style="width:500px"/>

9. The module processes the recorded audio automatically and then plays it through the speaker. When a small red dot appears in the upper left corner of the screen and the icon in the lower left corner changes to the playing icon, this indicates that the speaker is playing. If the test statements play completely, both the microphone and speaker are working properly.

<img src="../_static/media/chapter_1/section_1/media/image55_2.png" class="common_img" style="width:500px"/>

## 1.4 Development Environment Setup

<p id="anther1.4"></p>

### 1.4.1 Serial Port Driver Installation

1) Connect the WonderMK Vision Module to the computer using a Type-C cable. Before installing the serial port driver software, check whether the CH340 driver is present on the computer. If the computer can recognize the corresponding serial port, no serial port driver installation is required. After connecting the module to the computer, open **Device Manager** to view the port as shown below.

<img class="common_img" src="../_static/media/chapter_1/section_2/media/image2.png"  />

2) If no driver is available, find the **Serial Port Terminal Tool** at **[2. Softwares\2.3 Serial Port Terminal Tool](https://drive.google.com/drive/folders/1iyRGITzmxLMyUQw5YrPQnkJRxtT7Je1z?usp=sharing)**.

<img class="common_img" src="../_static/media/chapter_1/section_2/media/image3.png"  />

3) The installation method is as follows. Double-click to open the installation package. Then click **INSTALL**. Wait for the prompt indicating a successful installation.

<img class="common_img" src="../_static/media/chapter_1/section_2/media/image4.png"  />

<img class="common_img" src="../_static/media/chapter_1/section_2/media/image5.png"  />

### 1.4.2 CanMV IDE Installation

1) The installation method is as follows. Double-click the installation package in the **[2. Softwares\2.1 CanMV IDE K230 Development Software](https://drive.google.com/drive/folders/1TR7ieKcHXxTuw6ZI697co3oZ3wTPC_eS?usp=sharing)** path and click **Install**.

<img class="common_img" src="../_static/media/chapter_1/section_2/media/image6.png"  />

2) Keep the default selected options and click **Next** to proceed to the next step.

<img class="common_img" src="../_static/media/chapter_1/section_2/media/image7.png"  />

3) Click **Browse** to select the installation path. Then click **Next** to start the installation.

<img class="common_img" src="../_static/media/chapter_1/section_2/media/image8.png"  />

4) Tick the box **I accept the license** and then click **Next** to continue the installation.

<img class="common_img" src="../_static/media/chapter_1/section_2/media/image9.png"  />

5) Click **Next** again to continue the installation.

<img class="common_img" src="../_static/media/chapter_1/section_2/media/image10.png"  />

6) Click **Install**.

<img class="common_img" src="../_static/media/chapter_1/section_2/media/image11.png"  />

7) Wait a moment for the installation to complete. Then click **Finish**.

<img class="common_img" src="../_static/media/chapter_1/section_2/media/image12.png"  />

## 1.5 CanMV IDE Interface Overview

This section provides a brief description of the CanMV IDE interface. For CanMV IDE installation, go to **[1.4 Development Environment Setup](#anther1.4)**.

1) When the WonderMK vision module is not connected, the CanMV IDE interface is as follows:

<img class="common_img" src="../_static/media/chapter_1/section_3/media/image2.png"  />

(1) Menu Bar: Files Operation, WonderMK vision module flashing tool, vision related tools and others.

(2) Shortcut Buttons: Quick access to some commonly used functions for development.

(3) Code Editing Area: A region for developing MicroPython programs.

(4) Device Connection: The upper button connects the WonderMK vision module device. The lower button starts and stops the program.

(5) Debug Information Area: Displays debug information printed by the serial port and search results

(6) Image Parameter Area: The upper section is the image preview area and the lower section is the color space parameter.

(7) Firmware Information: Displays the connected serial port number and other firmware information.

2. When the WonderMK vision module is connected, the device connection area in the lower left corner turns green to indicate a successful connection.

<img class="common_img" src="../_static/media/chapter_1/section_3/media/image3.png"  />

3. When the program is running, the Device Connection area in the lower left corner changes to the status shown above. Press the <img src="../_static/media/chapter_1/section_3/media/image4.png"   class="inline-icon" /> icon to stop online operation.

<img class="common_img" src="../_static/media/chapter_1/section_3/media/image5.png"  />



## 1.6 Running Example 

### 1.6.1 Experiment Introduction

This section uses the CanMV K230 IDE for the first experiment to light up the RGB LED in order to become familiar with the development environment. Insert the SD card with the image and connect the WonderMK vision module to the computer using a Type-C cable.

### 1.6.2 Preparation

* **Module Connection**

1)  Connect the WonderMK vision module to the PC using a Type-C data cable as shown below.

<img class="common_img" src="../_static/media/chapter_1/section_4/media/image2.png"  width="500px" />

2) Double-click to open CanMV IDE K230.

<img class="common_img" src="../_static/media/chapter_1/section_4/media/image3.png"  />

3) Click the connection icon in the lower left corner.

<img class="common_img" src="../_static/media/chapter_1/section_4/media/image4.png"  />

4) After a successful connection, the icon shown below appears at the bottom left of the CanMV IDE software.

<img class="common_img" src="../_static/media/chapter_1/section_4/media/image5.png"  />

5) If the connection exceeds 10 seconds, it is considered a connection failure. Click the cancel button and the following pop-up window will appear. Click **OK**. Then recheck the connection.

<img class="common_img" src="../_static/media/chapter_1/section_4/media/image6.png"  />

> [!Note]
>
> **Connection Failure Causes and Solutions:**
>
> * **Connection cable is not a data cable: Some Type-C cables only support charging and cannot transmit data. Use a Type-C cable with data transfer function for connection. The Type-C cable provided by Hiwonder is a data cable.**
>
> * **Other K230 firmware has been flashed: Reflash the factory firmware and then proceed with the connection.**

### 1.6.3 Program Running and Downloading

The WonderMK vision module program has two operation modes: **Online Operation** and **Offline Operation**.

**Online Operation**

After connection, drag the program **rgb_demo.py** to the CanMV IDE K230 code editing area. Then click the run button <img  src="../_static/media/chapter_1/section_4/media/image7.png"   class="inline-icon" /> in the lower left corner to run the program online, as shown below.

> [!Note]
>
> **If the above program runs, the program will be lost after disconnection or shutdown and will not be saved in the vision module.**

<img class="common_img" src="../_static/media/chapter_1/section_4/media/image8.png"  />

**Offline Operation**

1. After connecting, drag the program **rgb_demo.py** from the same directory as this section into the CanMV IDE K230 code editing area. Next, click **Tools** on the toolbar and select **Save open script to CanMV Board (as main.py)** as shown below.

<img class="common_img" src="../_static/media/chapter_1/section_4/media/image9.png"  />

2. Next, click **Yes**.

<img class="common_img" src="../_static/media/chapter_1/section_4/media/image10.png"  />

3. A prompt appears after a successful write. Click **OK**. This saves the MicroPython file to the WonderMK vision module.

<img class="common_img" src="../_static/media/chapter_1/section_4/media/image11.png"  />

With this download method, the WonderMK vision module will run the MicroPython file after power-on, enabling offline operation without connection.

### 1.6.4 Program Outcome

The RGB LED on the WonderMK vision module lights up in the sequence of blue, green, and red.

<img src="../_static/media/chapter_1/section_1/media/image50_4.jpg" class="common_img" style="width:500px"/>

## 1.7 REPL Serial Port Interactive Debugging

> [!Note]
>
> **REPL is a specific MicroPython feature. Since most IDEs have integrated serial terminal output functionality, this feature is not required in most cases.**

### 1.7.1 Serial Port Driver Installation

1. Connect the WonderMK vision module to the computer using a Type-C cable. Before installing the software, check whether the computer has the CH340 driver. If the computer can recognize the corresponding serial port, no serial port driver installation is required. After connecting the module to the computer, open **Device Manager** to view the port as shown below.

<img class="common_img" src="../_static/media/chapter_1/section_5/media/image2.png"  />

2. If no driver is available, locate the **Serial Port Terminal Tool** at **[2. Softwares\2.3 Serial Port Terminal Tool](https://drive.google.com/drive/folders/1iyRGITzmxLMyUQw5YrPQnkJRxtT7Je1z?usp=sharing)**.

    <img class="common_img" src="../_static/media/chapter_1/section_5/media/image3.png"  />

3.  The installation method is as follows. Double-click to open the installation package. Then click **INSTALL**. Wait for the prompt indicating successful installation.

<img class="common_img" src="../_static/media/chapter_1/section_5/media/image4.png"  />

<img class="common_img" src="../_static/media/chapter_1/section_5/media/image5.png"  />

### 1.7.2 Terminal Operation

1.  The MicroPython firmware of CanMV K230 integrates an interactive REPL interpreter, which means Read-Eval-Print-Loop. Developers can directly debug the WonderMK vision module through a serial terminal. The software used is a free serial terminal application called PuTTY.

2.  Connect the vision module to the computer. Navigate to **This PC** > **Properties** > **Device Manager** to check the current serial port number. Here, it is COM30.

<img class="common_img" src="../_static/media/chapter_1/section_5/media/image6.png"  />

3.  Open **[2. Softwares\2.3 Serial Port Terminal Tool\putty.exe](https://drive.google.com/drive/folders/1iyRGITzmxLMyUQw5YrPQnkJRxtT7Je1z?usp=sharing)**.

<img class="common_img" src="../_static/media/chapter_1/section_5/media/image7.png"  />

4.  In the **Connection type** option bar, select **Serial**, which indicates the serial port mode. Enter the port number found in step 2 in the **Serial line** field. Here, COM30 is used as an example. Change the baud rate in **Speed** to 115200.

<img class="common_img" src="../_static/media/chapter_1/section_5/media/image8.png"  />

5.  Enter **1** or a preferred name below **Save Sessions** and click **Save** on the right. The number 1 appears in the blank box. After that, double-click it for direct use.

<img class="common_img" src="../_static/media/chapter_1/section_5/media/image9.png"  />

6. After the configuration is complete, click **Open**. Press the **Enter** key. If `>>>` appears on the screen, the system is waiting for a command. If `>>>` does not appear after pressing **Enter**, the vision module may be running an infinite loop that blocks the REPL.

   <img class="common_img" src="../_static/media/chapter_1/section_5/media/image10.png"  />

7. In this case, press **Ctrl + C** on the keyboard.

   <img class="common_img" src="../_static/media/chapter_1/section_5/media/image11.png"  />

8. The terminal is now connected to the WonderMK vision module. The CanMV K230 integrates a MicroPython parser where debugging and programming can be performed here. Next, enter the following code and press **Enter** to view the execution result.


```py
print("Hello Hiwonder!")
```

<img class="common_img" src="../_static/media/chapter_1/section_5/media/image12.png"  />

9. Input `1+1` and press **Enter**. The calculation result 2 is displayed.

<img class="common_img" src="../_static/media/chapter_1/section_5/media/image13.png"  />



## 1.8 Switching Between Program Running Mode and GUI Mode

### 1.8.1 Switch GUI Mode to CanMV IDE Program Running Mode

> [!Note]
>
> * **In GUI mode, to run a program in CanMV IDE, wait for the offline program main.py to finish executing before running the program in CanMV IDE.**

1. Open **This PC**. The CanMV WonderMK system has a built-in file system. After connecting to the computer, the CanMV device can be found as shown below.

<img src="../_static/media/chapter_1/section_1/media/image35.png" class="common_img" style="width:900px"/>

2. Open it to see two drive letters inside: **sdcard** and **data**.

<img src="../_static/media/chapter_1/section_1/media/image33.png" class="common_img" style="width:900px"/>

3. Open the **CanMV/sdcard** directory and delete the **main.py** file in the path to enter the CanMV IDE program running mode.

<img src="../_static/media/chapter_1/section_1/media/image62.png" class="common_img" style="width:900px"/>

4. Alternatively, run the program **delete.py** in the same directory as this section to enter the CanMV IDE program running mode.

<img src="../_static/media/chapter_1/section_1/media/image63.png" class="common_img"/>

### 1.8.2 Switch CanMV IDE Program Running Mode to GUI Mode

> [!Note]
>
> * **To restore the GUI mode in the CanMV IDE program running mode, restore the main.py file to the CanMV/sdcard path.**

1. Open **This PC**. The CanMV WonderMK system has a built-in file system. After connecting to the computer, the CanMV device can be found as shown in the figure below.

<img src="../_static/media/chapter_1/section_1/media/image35.png" class="common_img" style="width:900px"/>

2. Open it to see two drive letters inside: **sdcard** and **data**.

<img src="../_static/media/chapter_1/section_1/media/image33.png" class="common_img" style="width:900px"/>

3. Open the **CanMV/sdcard/hiwonder** directory and copy the **main.py** file from the directory to **CanMV/sdcard**. 

<img src="../_static/media/chapter_1/section_1/media/image64.png" class="common_img" style="width:900px"/>

4. After copying the file to **CanMV/sdcard**, the GUI operation mode is ready to run.

<img src="../_static/media/chapter_1/section_1/media/image62.png" class="common_img" style="width:900px"/>

5. Alternatively, run the program **recovery.py** in the same path as this section to enter the GUI operation mode.

<img src="../_static/media/chapter_1/section_1/media/image65.png" class="common_img"/>



## 1.9 Large Model Device Unbinding on XiaoZhi Platform

1. If during module operation following the device binding procedure and observing the device ID and binding URL, then binding the module to the XiaoZhi AI platform as per subsequent steps, the user is identified as the **first user** of this module. To return or exchange the module with the manufacturer or transfer the first user identity, unbind the device by following the **[1.9.1 First User Unbinding](#p1.9.1)** steps below.

<img src="../_static/media/chapter_1/section_1/media/image7.png" class="common_img" style="width:400px" />

2. Conversely, if this screen is not observed, the module is already bound to another user's platform account and the current user is a **third-party user** of the module. A third-party user can still use the module normally but cannot personalize the agent used by the module. If such customization is required, follow the **[1.9.2 Third-Party User Unbinding](#p1.9.2)** steps below to unbind the module from the other user's account. Then proceed with the third-party unbinding operation to become the primary user of the module.

<p id ="p1.9.1"></p>

### 1.9.1 First User Unbinding

1. Open any browser and go to the following URL: [https://xiaozhi.me/](https://xiaozhi.me/). Alternatively, click the [<u>XiaoZhi AI Chatbot</u>](https://xiaozhi.me/) for direct access.

<img src="../_static/media/chapter_1/section_1/media1/002.png"     class="common_img"/>

2. Click **Console** to enter the XiaoZhi AI Agent Management Platform.

<img src="../_static/media/chapter_1/section_1/media1/003.png"     class="common_img"/>

3. Select the corresponding device and click the **Devices** button.

<img src="../_static/media/chapter_1/section_1/media1/004.png"     class="common_img"/>

4. First click the X icon , then click the **Delete** button to unbind the device.

<img src="../_static/media/chapter_1/section_1/media1/005.png"     class="common_img"/>

### 1.9.2 Third-Party User Unbinding

<p id ="p1.9.2"></p>

1. To unbind a third party, provide the MAC address and device ID of this module to XiaoZhi AI platform. Obtain them as follows.
2. To get the MAC address, navigate to **1. Quick Start\3. Source Code\Read_MAC_Address.py** to run the program using CanMV IDE. 

<img src="../_static/media/chapter_1/section_1/media1/006.png"     class="common_img"/>

3. Connect the module to the network normally. Enter the **Chat Interface** by saying the wake word or briefly pressing the right button. The module is now activated. Obtain the module device ID by talking to the large model.  Refer to the following expression: **Tell me your device ID**.

4. Summarize the above information and send an email to XiaoZhi AI official at xiaozhi.ai@tenclass.com. Fill in the email subject according to the template **Unbind the device, device ID (fill in device ID here), MAC address (fill in MAC address here)**. The email body is optional.

<img src="../_static/media/chapter_1/section_1/media1/image25.png"     class="common_img"/>

5. After receiving the email submission, XiaoZhi AI platform will reset the device binding within a certain period. Once the reset is completed, a reply email will be sent to notify the user. After receiving the reply, the module can be bound to a personal account.

<img src="../_static/media/chapter_1/section_1/media1/007.png"     class="common_img"/>