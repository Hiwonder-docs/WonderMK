# 9. K230 Vision Module Test Instructions

## 9.1 Image Flashing

### 9.1.1 Preparation

Flashing the image formats the SD card, so any data on the SD card should be backed up in advance. Prepare a card reader, one 32 GB SD card (8 GB or larger recommended), and a networked computer. Then insert the SD card into the card reader and connect it to any USB port on the computer.

<img class="common_img"   src="../_static/media/chapter_1/section_1/media/image2.jpg"  width="100px"/>

<img  class="common_img"   src="../_static/media/chapter_1/section_1/media/image3.png" width="100px" />

### 9.1.2 Installation of the SD Card Formatting Tool

1) First install the SD card formatting tool, **SD Card Formatter**. The tool can be found in [**2. Softwares\ 2.2 SD Card Formatting Tool**](https://drive.google.com/drive/folders/1UiES7iQSwXDL-qLF4ZDXb0uDkfOd-rc2?usp=sharing).

<img class="common_img" src="../_static/media/chapter_1/section_1/media/image71.png"  />

2)  The installation method is as follows. After double-clicking to open the installation package, wait a moment, and then click **Next**.

<img class="common_img" src="../_static/media/chapter_1/section_1/media/image5.png"  />

3) Check the box to accept the agreement, then click **Next**.

<img class="common_img" src="../_static/media/chapter_1/section_1/media/image6.png"  />

4) Click **Change...** to select the installation directory, or click **Next** directly to proceed with the installation.

<img class="common_img" src="../_static/media/chapter_1/section_1/media/image7.png"  />

5) Here, take the installation path modification as an example. Click **Change...**

<img class="common_img" src="../_static/media/chapter_1/section_1/media/image8.png"  />

6) Click the icon of item 1 to expand the directory bar, and select the desired installation path in item 2.

<img class="common_img" src="../_static/media/chapter_1/section_1/media/image9.png"  />

7) Select the download path in item 1, or enter the path in item 2. After the selection is complete, click **OK** in item 3 to confirm.

<img class="common_img" src="../_static/media/chapter_1/section_1/media/image10.png"   />

8) Click **Next** to continue the installation.

<img class="common_img" src="../_static/media/chapter_1/section_1/media/image11.png"  />

9) Confirm the installation directory path, and then click **Install** to start the installation.

<img class="common_img" src="../_static/media/chapter_1/section_1/media/image12.png"  />

10) Click **Finish** to complete the installation.

<img class="common_img" src="../_static/media/chapter_1/section_1/media/image13.png"  />

### 9.1.3 Formatting an SD Card

1. Insert the SD card into the card reader, then connect the card reader to any USB port on the computer. Open the formatting tool **SD Card Formatter** <img src="../_static/media/chapter_1/section_1/media/image14.png"  />. 

<img class="common_img" src="../_static/media/chapter_1/section_1/media/image15.png"  />

2) Select the corresponding drive letter. If the SD card drive letter is uncertain, remove the card first and open **This PC**. When the card reader is inserted, the newly detected drive letter is the SD card drive letter.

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

### 9.1.4 Firmware Flashing

1) Insert the formatted SD card into a card reader. Then connect the card reader to any USB port on the computer. Open the **rufus** image burning tool located at the path **[2. Softwares\2.4 Image Flashing Tool](https://drive.google.com/drive/folders/1Sy2MA3_N996iB_BB1iBcqo5pEYB3F3-L?usp=sharing)**.

<img class="common_img" src="../_static/media/chapter_1/section_1/media/image70.png"  width="600px"/>



<img class="common_img" src="../_static/media/chapter_1/section_1/media/image21.png"  />

2) Select the corresponding SD card drive letter.

<img class="common_img" src="../_static/media/chapter_1/section_1/media/image22.png"  />

3) Click **SELECT** to choose the image for flashing.

<img class="common_img" src="../_static/media/chapter_1/section_1/media/image23.png"  />

4) Select the **WonderMK_v1.1.2_20260122 .img.gze** image from the **[3. Chip Data & Image & AI Model Files\01 Image](https://drive.google.com/drive/folders/1R-k1NBQhDQQuWG54XwKPfXjLde6hVAoT?usp=sharing)** path, and then click **Open**.

<img class="common_img" src="../_static/media/chapter_1/section_1/media/image72.png"  />

5) Click **START** to begin firmware flashing.

<img class="common_img" src="../_static/media/chapter_1/section_1/media/image25.png"  />

6) In the pop-up dialog box, select **OK**, and wait a moment for the flashing process to complete.

<img class="common_img" src="../_static/media/chapter_1/section_1/media/image26.png"  />

7. Click **CLOSE** to complete the SD card flashing process.

<img class="common_img" src="../_static/media/chapter_1/section_1/media/image27.png"  />

### 9.1.5 System Files

1. Insert the SD card into the vision module and connect it to the computer. Open **This PC**. The CanMV WonderMK system has a built-in file system, and the CanMV device can be found after connecting to the computer, as shown below.

<img src="../_static/media/chapter_1/section_1/media/image35.png" class="common_img" style="width:900px"/>

2. After opening, two drive letters appear: **sdcard** and **data**.

<img src="../_static/media/chapter_1/section_1/media/image33.png" class="common_img" style="width:900px"/>

3. The **sdcard** drive letter stores some MicroPython library files and official example program files.

<img src="../_static/media/chapter_1/section_1/media/image34.png" class="common_img" style="width:900px"/>

4. The **data** drive letter is the remaining available space of the SD card.

## 9.2 Test Procedure

### 9.2.1 First Boot Process Interface

1. Insert the SD card flashed with the image into the module, connect the module to power with a Type-C cable, select the module working language, and click **Next**. The first boot takes some time, and the screen starts loading the interface after about half a minute.

<img src="../_static/media/chapter_1/section_1/media/image56.png" class="common_img" style="width:500px"/>

2. The module begins scanning for surrounding WIFI networks and displays them as a list on the screen. The list can be swiped up or down to locate an available hotspot with Internet access, and a hotspot can be selected by tapping it. This test section does not require network connectivity, and **Skip** can be tapped directly.

<img src="../_static/media/chapter_1/section_1/media/image57.png" class="common_img" style="width:500px"/>

3. The initial power-on procedure is completed, and the system enters the GUI function interface, as shown in the figure below. Subsequent power-on boots will directly enter this interface.

<img src="../_static/media/chapter_1/section_1/media/image36.png" class="common_img" style="width:500px"/>



### 9.2.2 System Information Display Area

1. SD: 0.7% SD card usage.
2. MEM: 15.1% system RAM usage.
3. CPU: 34.0% WonderMK chip usage.

<img src="../_static/media/chapter_1/section_1/media/image37.png" class="common_img" style="width:500px"/>



### 9.2.3 System Testing

<p id="anther1.3.4"></p>

<img src="../_static/media/chapter_1/section_1/media/image61.png" class="common_img" style="width:500px"/>

* #### Files

System files can be viewed by swiping up or down the screen to browse or tapping a file directory to open its subdirectory.

<img src="../_static/media/chapter_1/section_1/media/image42.png" class="common_img" style="width:500px"/>

Clicking **sdcard** displays the system file list.



<img src="../_static/media/chapter_1/section_1/media/image68.jpg" class="common_img" style="width:500px"/>

* #### Photos

Check the image files saved in the **data\Photos** directory of the WonderMK vision module. If multiple captured image files are saved, swipe left or right on the screen to switch to the previous or next image.

> [!Note]
>
> * **If no captured images are saved, the module displays no images found in the album folder.**
> * **The album opens the image file with the earliest creation date by default. To view the latest image, swipe right.**

<img src="../_static/media/chapter_1/section_1/media/image43_1.png" class="common_img" style="width:500px"/>

<img src="../_static/media/chapter_1/section_1/media/image43_2.jpg" class="common_img" style="width:500px"/>

* **Camera**

Click the shutter icon ① in the figure below to save the currently displayed frame to **data\Photos**. Then click the photo icon ② in the figure below to go to the **Photos** interface and view previously captured images.



<img src="../_static/media/chapter_1/section_1/media/image44.png" class="common_img" style="width:500px"/>



The above operations all work normally, which indicates that the SD card is functioning properly.