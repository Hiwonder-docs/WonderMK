# 5. AI Vision Course


<p id ="anther5.1.1"></p>

## 5.1 Face Recognition

### 5.1.1 Program Download (Must Read)

#### 5.1.1.1 Preparation

* **Module Connection**

1) Connect the WonderMK vision module to a PC using a Type-C cable as shown in the figure below.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image1.png" width="500px"  />

2) Double-click to open CanMV IDE K230.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image3.png"  />

3) Click the connection button in the lower left corner.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image4.png"  />

4) After a successful connection, the icon shown below will appear at the bottom left of the CanMV IDE software.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image5.png"  />

5) If the connection exceeds 10 s, the connection fails. Click the cancel button, and then the following popup appears. Click the **OK** button and check the connection again.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image6.png"  />

#### 5.1.1.2 Program Execution and Download

The WonderMK vision module program has two operation modes: online operation and offline operation. The following uses the program **FPIOA.py** as an example.

**Online operation**:
Connect the device, then drag the script to the CanMV IDE K230 code editing area. Next, click the run button <img   src="../_static/media/chapter_2/section_1/media/image7.png"   class="inline-icon" />  at the bottom left corner to run the program online, as shown below.

> [!Note]
>
> **If the above program runs, the program will be lost after disconnection or shutdown and will not be saved to the vision module.**

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image8.png"  />

**Offline Operation:**

1. After connecting, drag the script to the CanMV IDE K230 code editing area. Click **Tools** on the toolbar and select **Save open script to CanMV Board (as main.py)** as shown below.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image9.png"  />

2. Then click **Yes**.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image10.png"  />

3. After successful writing, a prompt appears. Click **OK**. This saves the MicroPython file to the WonderMK vision module.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image11.png"  />

With this download method, the WonderMK vision module will run the MicroPython file after power-on, enabling offline operation without connection.

### 5.1.2 Face Detection

#### 5.1.2.1 Experiment Overview

This experiment captures real-time images with a camera, loads a face detection model to detect and locate human faces in the images, and displays the detection results in the form of bounding boxes in real time on a JD9852 LCD screen or in the CanMV-IDE. It fully implements an integrated workflow of image acquisition, AI inference, and result display.

#### 5.1.2.2 Program Execution and Download

Locate the file **02_face_detection.py** within the folder [Source Code](https://drive.google.com/drive/folders/1cS7ST2e3qBY35MaATUIg5kMf7sSHHUqu?usp=sharing) in the same directory as this document. For detailed download steps, refer to [5.1.1 Program Download](#anther5.1.1).

#### 5.1.2.3 Program Outcome

After the program runs, the system performs real-time face detection on the camera image. When a face appears in the image, a colored rectangular bounding box is drawn at the corresponding position. The detection result updates in real time as the face position changes.

<img class="common_img" src="../_static/media/chapter_5/section_1/media/image13.png"  />

#### 5.1.2.4 Program Analysis

1. This section of code imports various libraries and modules required for program operation, including hardware control, image acquisition, display driver, AI inference framework, and utility functions. It provides foundational support for the subsequent implementation of the face detection feature.

```python
from machine import Pin
from libs.PipeLine import PipeLine
from libs.AIBase import AIBase
from libs.AI2D import Ai2d
from libs.Utils import *
import os,sys,ujson,gc,math
from media.media import *
import nncase_runtime as nn
import ulab.numpy as np
import image
import aidemo
from media.display import *
from media.media import *
from media.sensor import *
```

2. This code defines the basic resolution parameters used for face detection and display, unifying the image size for camera capture and LCD display.

```python
DETECT_WIDTH = 320
DETECT_HEIGHT = 240
```

3. This section of code defines the `FaceDetectionApp` class, which inherits from `AIBase`. It is used to encapsulate the face detection task and implement functions such as model loading, preprocessing, inference, and result processing.

```python
class FaceDetectionApp(AIBase):
```

4. This code section is the initialization function for `FaceDetectionApp` that sets key parameters such as model path, input size, confidence threshold, NMS threshold, anchor box data, and image and display resolution.

```python
def __init__(self, kmodel_path, model_input_size, anchors, confidence_threshold=0.5, nms_threshold=0.2, rgb888p_size=[224,224], display_size=[1920,1080], debug_mode=0):
```

5. This code calls the constructor of the parent class `AIBase` and saves basic configuration information related to the face detection model.

```python
super().__init__(kmodel_path, model_input_size, rgb888p_size, debug_mode)
self.kmodel_path = kmodel_path
self.model_input_size = model_input_size
```

6. This code segment is used to set the detection threshold, anchor box data, and the resolutions of the input image and display image, and to perform 16-byte alignment on the width to meet hardware acceleration requirements.

```python
self.confidence_threshold = confidence_threshold
self.nms_threshold = nms_threshold
self.anchors = anchors
self.rgb888p_size = [ALIGN_UP(rgb888p_size[0], 16), rgb888p_size[1]]
self.display_size = [ALIGN_UP(display_size[0], 16), display_size[1]]
```

7. This code instantiates the `Ai2d` object and configures the data format and data type of the preprocessed input and output to prepare for image processing before model inference.

```python
self.ai2d = Ai2d(debug_mode)
self.ai2d.set_ai2d_dtype(nn.ai2d_format.NCHW_FMT, nn.ai2d_format.NCHW_FMT, np.uint8, np.uint8)
```

8. This code defines the `config_preprocess` function for configuring the image preprocessing pipeline before model inference.

```python
def config_preprocess(self, input_image_size=None):
```

9. This code calculates the padding parameters using `letterbox_pad_param`, and performs edge padding and scaling on the input image to maintain the aspect ratio and match the model input size.

```python
top, bottom, left, right,_ =letterbox_pad_param(self.rgb888p_size,self.model_input_size)
self.ai2d.pad([0, 0, 0, 0, top, bottom, left, right], 0, [104, 117, 123])
self.ai2d.resize(nn.interp_method.tf_bilinear, nn.interp_mode.half_pixel)
```

10. This code builds a complete `ai2d` preprocessing pipeline and clearly defines the dimension structure of input and output tensors.

```python
self.ai2d.build([1,3,ai2d_input_size[1],ai2d_input_size[0]],[1,3,self.model_input_size[1],self.model_input_size[0]])
```

11. This code defines the `postprocess` function for performing post-processing on model inference results, including confidence screening and non-maximum suppression (NMS).

```python
def postprocess(self, results):
```

12. This section of code calls the `aidemo.face_det_post_process` interface to parse the detection results and output the final face bounding box data.

```python
post_ret = aidemo.face_det_post_process(self.confidence_threshold, self.nms_threshold, self.model_input_size[1], self.anchors, self.rgb888p_size, results)
```

13. This code defines the `draw_result` function to draw face detection results on the display.

```python
def draw_result(self, pl, dets):
```

14. This section of code maps the detection box coordinates to the display resolution and draws a rectangular box through the OSD layer to enable visual display of detection results.

```python
x, y, w, h = map(lambda x: int(round(x, 0)), det[:4])
x = x * self.display_size[0] // self.rgb888p_size[0]
y = y * self.display_size[1] // self.rgb888p_size[1]
w = w * self.display_size[0] // self.rgb888p_size[0]
h = h * self.display_size[1] // self.rgb888p_size[1]
pl.osd_img.draw_rectangle(x, y, w, h, color=(255, 255, 0, 255), thickness=2)
```

15. This code sets the display mode and initializes the JD9852 LCD screen while supporting image preview in the CanMV-IDE.

```python
display_mode="jd9852"
Display.init(Display.JD9852, width=DETECT_WIDTH, height=DETECT_HEIGHT, to_ide=True)
```

16. This code controls the LCD backlight pin via GPIO to ensure the screen lights up normally.

```python
lcd_backlight = Pin(25, Pin.OUT, drive=7)
lcd_backlight.value(1)
```

17. This section of code sets the camera output resolution, model path, and the confidence threshold and NMS parameters required for face detection.

```python
rgb888p_size = [340, 240]
kmodel_path = "/sdcard/examples/kmodel/face_detection_320.kmodel"
confidence_threshold = 0.5
nms_threshold = 0.2
```

18. This code reads the anchor box data file and converts it into the array format required for model inference.

```python
anchors = np.fromfile(anchors_path, dtype=np.float)
anchors = anchors.reshape((anchor_len, det_dim))
```

19. This code segment creates and initializes `PipeLine` to manage the data flow of camera capture, display output, and AI inference.

```python
pl = PipeLine(rgb888p_size=rgb888p_size, display_mode=display_mode)
pl.create()
```

20. This code instantiates a face detection object and configures the preprocessing pipeline to prepare for real-time detection.

```python
face_det = FaceDetectionApp(...)
face_det.config_preprocess()
```

21. This code segment forms the main loop of the program. It continuously acquires camera images, performs face detection inference, draws detection results and displays them. Garbage collection is also performed to ensure stable system operation.

```python
while True:
    img = pl.get_frame()
    res = face_det.run(img)
    face_det.draw_result(pl, res)
    pl.show_image()
    gc.collect()
```

22. This code releases model and pipeline resources at the end of the program to prevent resource leaks.

```
face_det.deinit()
pl.destroy()
```

### 5.1.3 Face Keypoint Detection

#### 5.1.3.1 Experiment Overview

This experiment is based on the K230 vision module. After completing face detection, it further identifies and analyzes facial landmark keypoints. Through a deep learning model, feature points of the eyebrows, eyes, nose, mouth, and facial contours are extracted. These points are drawn in real time on the face image using lines and dots of different colors, enabling visualization of facial structural information.

#### 5.1.3.2 Program Execution and Download

Locate the file **03_face_landmark.py** in the folder [Source Code](https://drive.google.com/drive/folders/1cS7ST2e3qBY35MaATUIg5kMf7sSHHUqu?usp=sharing) in the same directory as this document. For specific download steps, refer to [5.1.1 Program Download](#anther5.1.1).

#### 5.1.3.3 Program Outcome

After the program runs, the system can detect human faces in real time from the camera view and analyze facial feature points for each detected face. The eyebrows, eyes, nose, mouth, and face contour are displayed on the LCD screen and in CanMV-IDE as colored contour lines and key points, with accurate labeling and smooth rendering, providing good real-time performance and an intuitive display.

<img class="common_img" src="../_static/media/chapter_5/section_2/media/image13.png"  />

#### 5.1.3.4 Program Analysis

1. At the beginning of the program, the runtime environment is prepared by importing numerous libraries, mainly including `PipeLine`, `AIBase`, `Ai2d`, `Utils`, as well as display, sensor, and AI inference related modules, providing basic support for subsequent image capture, preprocessing, inference, and display.

```python
from libs.PipeLine import PipeLine
from libs.AIBase import AIBase
from libs.AI2D import Ai2d
from libs.Utils import *
import os,sys,ujson,gc,math
from media.media import *
import nncase_runtime as nn
import ulab.numpy as np
import image
import aidemo
from machine import Pin
from media.display import *
from media.media import *
from media.sensor import *
```

2. `FaceDetApp` class inherits from `AIBase` to implement face detection tasks, primarily responsible for loading the detection model, configuring preprocessing, and postprocessing detection results.

```python
class FaceDetApp(AIBase):
    def __init__(self,kmodel_path,model_input_size,anchors,confidence_threshold=0.25,nms_threshold=0.3,rgb888p_size=[1280,720],display_size=[1920,1080],debug_mode=0):
        super().__init__(kmodel_path,model_input_size,rgb888p_size,debug_mode)
        self.kmodel_path=kmodel_path
        self.model_input_size=model_input_size
        self.confidence_threshold=confidence_threshold
        self.nms_threshold=nms_threshold
        self.anchors=anchors
        self.rgb888p_size=[ALIGN_UP(rgb888p_size[0],16),rgb888p_size[1]]
        self.display_size=[ALIGN_UP(display_size[0],16),display_size[1]]
        self.debug_mode=debug_mode
        self.ai2d=Ai2d(debug_mode)
        self.ai2d.set_ai2d_dtype(nn.ai2d_format.NCHW_FMT,nn.ai2d_format.NCHW_FMT,np.uint8, np.uint8)
```

3. The `config_preprocess` function is used to configure the preprocessing pipeline of the face detection model. It performs edge padding using the `letterbox` method and completes size scaling with bilinear interpolation to ensure the input meets model requirements.

```python
    def config_preprocess(self,input_image_size=None):
        with ScopedTiming("set preprocess config",self.debug_mode > 0):
            ai2d_input_size=input_image_size if input_image_size else self.rgb888p_size
            top, bottom, left, right,_ =letterbox_pad_param(self.rgb888p_size,self.model_input_size)
            self.ai2d.pad([0, 0, 0, 0, top, bottom, left, right], 0, [104, 117, 123])
            self.ai2d.resize(nn.interp_method.tf_bilinear, nn.interp_mode.half_pixel)
            self.ai2d.build([1,3,ai2d_input_size[1],ai2d_input_size[0]],[1,3,self.model_input_size[1],self.model_input_size[0]])
```

4. The `postprocess` function post-processes the model output. Then `aidemo.face_det_post_process` is called to perform confidence filtering and NMS operations, and finally outputs face detection boxes.

```python
    def postprocess(self,results):
        with ScopedTiming("postprocess",self.debug_mode > 0):
            res = aidemo.face_det_post_process(self.confidence_threshold,self.nms_threshold,self.model_input_size[0],self.anchors,self.rgb888p_size,results)
            if len(res)==0:
                return res
            else:
                return res[0]
```

5. The `FaceLandMarkApp` class also inherits from `AIBase` and is used for face keypoint parsing tasks. It is primarily responsible for applying affine transformation to the detected face region and performing keypoint inference.

```python
class FaceLandMarkApp(AIBase):
    def __init__(self,kmodel_path,model_input_size,rgb888p_size=[1920,1080],display_size=[1920,1080],debug_mode=0):
        super().__init__(kmodel_path,model_input_size,rgb888p_size,debug_mode)
        self.kmodel_path=kmodel_path
        self.model_input_size=model_input_size
        self.rgb888p_size=[ALIGN_UP(rgb888p_size[0],16),rgb888p_size[1]]
        self.display_size=[ALIGN_UP(display_size[0],16),display_size[1]]
        self.debug_mode=debug_mode
        self.matrix_dst=None
        self.ai2d=Ai2d(debug_mode)
        self.ai2d.set_ai2d_dtype(nn.ai2d_format.NCHW_FMT,nn.ai2d_format.NCHW_FMT,np.uint8, np.uint8)
```

6. The `config_preprocess` uses affine transformation in the key point model to map the detected face region to the model input space, thereby improving the accuracy of key point prediction.

```python
    def config_preprocess(self,det,input_image_size=None):
        with ScopedTiming("set preprocess config",self.debug_mode > 0):
            ai2d_input_size=input_image_size if input_image_size else self.rgb888p_size
            self.matrix_dst = self.get_affine_matrix(det)
            affine_matrix = [self.matrix_dst[0][0],self.matrix_dst[0][1],self.matrix_dst[0][2],
                             self.matrix_dst[1][0],self.matrix_dst[1][1],self.matrix_dst[1][2]]
            self.ai2d.affine(nn.interp_method.cv2_bilinear,0, 0, 127, 1,affine_matrix)
            self.ai2d.build([1,3,ai2d_input_size[1],ai2d_input_size[0]],[1,3,self.model_input_size[1],self.model_input_size[0]])
```

7. The `postprocess` function inversely transforms keypoint coordinates output by the model from model space back to the original image space, ensuring correct alignment between keypoint positions and the displayed image.

```python
    def postprocess(self,results):
        with ScopedTiming("postprocess",self.debug_mode > 0):
            pred=results[0]
            half_input_len = self.model_input_size[0] // 2
            pred = pred.flatten()
            for i in range(len(pred)):
                pred[i] += (pred[i] + 1) * half_input_len
            matrix_dst_inv = aidemo.invert_affine_transform(self.matrix_dst)
            matrix_dst_inv = matrix_dst_inv.flatten()
            half_out_len = len(pred) // 2
            for kp_id in range(half_out_len):
                old_x = pred[kp_id * 2]
                old_y = pred[kp_id * 2 + 1]
                new_x = old_x * matrix_dst_inv[0] + old_y * matrix_dst_inv[1] + matrix_dst_inv[2]
                new_y = old_x * matrix_dst_inv[3] + old_y * matrix_dst_inv[4] + matrix_dst_inv[5]
                pred[kp_id * 2] = new_x
                pred[kp_id * 2 + 1] = new_y
            return pred
```

8. `FaceLandMark` class serves as an overall scheduling module, integrating the face detection and landmark parsing processes, and defining landmark indices and display color configurations for different facial regions.

```python
class FaceLandMark:
    def __init__(self,face_det_kmodel,face_landmark_kmodel,det_input_size,landmark_input_size,anchors,confidence_threshold=0.25,nms_threshold=0.3,rgb888p_size=[1920,1080],display_size=[1920,1080],debug_mode=0):
        self.face_det_kmodel=face_det_kmodel
        self.face_landmark_kmodel=face_landmark_kmodel
        self.det_input_size=det_input_size
        self.landmark_input_size=landmark_input_size
        self.anchors=anchors
        self.confidence_threshold=confidence_threshold
        self.nms_threshold=nms_threshold
        self.rgb888p_size=[ALIGN_UP(rgb888p_size[0],16),rgb888p_size[1]]
        self.display_size=[ALIGN_UP(display_size[0],16),display_size[1]]
        self.debug_mode=debug_mode
```

9. The `run` function is responsible for overall inference flow control. It first performs face detection, then executes landmark parsing for each detected face, and returns detection boxes and landmark results.

```python
    def run(self,input_np):
        det_boxes=self.face_det.run(input_np)
        landmark_res=[]
        for det_box in det_boxes:
            self.face_landmark.config_preprocess(det_box)
            res=self.face_landmark.run(input_np)
            landmark_res.append(res)
        return det_boxes,landmark_res
```

10. The `draw_result` function draws keypoint results onto the OSD image to visualize different facial regions with distinct colors and drawing methods.

```python
    def draw_result(self,pl,dets,landmark_res):
        pl.osd_img.clear()
        if dets:
            draw_img_np = np.zeros((self.display_size[1],self.display_size[0],4),dtype=np.uint8)
            draw_img = image.Image(self.display_size[0], self.display_size[1], image.ARGB8888, alloc=image.ALLOC_REF,data = draw_img_np)
            for pred in landmark_res:
                for sub_part_index in range(len(self.dict_kp_seq)):
                    sub_part = self.dict_kp_seq[sub_part_index]
                    face_sub_part_point_set = []
                    for kp_index in range(len(sub_part)):
                        real_kp_index = sub_part[kp_index]
                        x, y = pred[real_kp_index * 2], pred[real_kp_index * 2 + 1]
                        x = int(x * self.display_size[0] // self.rgb888p_size[0])
                        y = int(y * self.display_size[1] // self.rgb888p_size[1])
                        face_sub_part_point_set.append((x, y))
                    if sub_part_index in (9, 6):
                        color = np.array(self.color_list_for_osd_kp[sub_part_index],dtype = np.uint8)
                        face_sub_part_point_set = np.array(face_sub_part_point_set)
                        aidemo.polylines(draw_img_np, face_sub_part_point_set,False,color,2,8,0)
                    elif sub_part_index == 4:
                        color = self.color_list_for_osd_kp[sub_part_index]
                        for kp in face_sub_part_point_set:
                            draw_img.draw_circle(kp[0],kp[1],1,color,1)
                    else:
                        color = np.array(self.color_list_for_osd_kp[sub_part_index],dtype = np.uint8)
                        face_sub_part_point_set = np.array(face_sub_part_point_set)
                        aidemo.contours(draw_img_np, face_sub_part_point_set,-1,color,2,8)
            pl.osd_img.copy_from(draw_img)
```

11. The main program completes display device initialization, model loading, and pipeline creation. It continuously acquires images, performs inference, and displays results in a loop, implementing a complete real-time facial landmark recognition process.

```python
if __name__=="__main__":
    display_mode="jd9852"
    display_size=[320,240]
    Display.init(Display.JD9852, width=320, height=240, to_ide=True)
    lcd_backlight = Pin(25, Pin.OUT, drive=7)
    lcd_backlight.value(1)
    rgb888p_size = [320, 240]

    face_det_kmodel_path="/sdcard/examples/kmodel/face_detection_320.kmodel"
    face_landmark_kmodel_path="/sdcard/examples/kmodel/face_landmark.kmodel"
    anchors_path="/sdcard/examples/utils/prior_data_320.bin"
    face_det_input_size=[320,320]
    face_landmark_input_size=[192,192]
    confidence_threshold=0.5
    nms_threshold=0.2
    anchor_len=4200
    det_dim=4
    anchors = np.fromfile(anchors_path, dtype=np.float)
    anchors = anchors.reshape((anchor_len,det_dim))

    pl=PipeLine(rgb888p_size=rgb888p_size,display_mode=display_mode,display_size=[320,240])
    pl.create()
    display_size=pl.get_display_size()
    flm=FaceLandMark(face_det_kmodel_path,face_landmark_kmodel_path,det_input_size=face_det_input_size,landmark_input_size=face_landmark_input_size,anchors=anchors,confidence_threshold=confidence_threshold,nms_threshold=nms_threshold,rgb888p_size=rgb888p_size,display_size=display_size)
    while True:
        os.exitpoint()
        with ScopedTiming("total",1):
            img=pl.get_frame()
            det_boxes,landmark_res=flm.run(img)
            flm.draw_result(pl,det_boxes,landmark_res)
            pl.show_image()
            gc.collect()
```

### 5.1.4 3D Face Mesh

#### 5.1.4.1 Experiment Overview

This section demonstrates 3D face mesh drawing technology on the K230 vision module through programming. When a face is detected, dense feature points outline the entire facial contour. The face contour is accurately presented as a mesh structure, supporting simultaneous processing of a single face and multiple faces.

#### 5.1.4.2 Program Execution and Download

Locate the file **04_face_mesh.py** in the folder [Source Code](https://drive.google.com/drive/folders/1cS7ST2e3qBY35MaATUIg5kMf7sSHHUqu?usp=sharing) in the same directory as this document. For specific download steps, refer to [5.1.1 Program Download](#anther5.1.1).

#### 5.1.4.3 Program Outcome

After the program runs, faces are detected in the real-time image captured by the camera and blue grid points are drawn on each face to clearly display key facial structures. The program also supports real-time display on the LCD or CanMV IDE.

<img class="common_img" src="../_static/media/chapter_5/section_3/media/image13.png"  />

#### 5.1.4.4 Program Analysis

1. The class `FaceDetApp` initializes the face detection task to implement input image preprocessing, model inference, and post-processing functions. This class inherits from `AIBase` and configures the model path, input resolution, confidence threshold, NMS threshold, and anchor box information in the constructor. It also initializes `Ai2d` for preprocessing.

```python
class FaceDetApp(AIBase):
    def __init__(self,kmodel_path,model_input_size,anchors,confidence_threshold=0.25,nms_threshold=0.3,rgb888p_size=[1280,720],display_size=[1920,1080],debug_mode=0):
        super().__init__(kmodel_path,model_input_size,rgb888p_size,debug_mode)
        self.kmodel_path=kmodel_path
        self.model_input_size=model_input_size
        self.confidence_threshold=confidence_threshold
        self.nms_threshold=nms_threshold
        self.anchors=anchors
        self.rgb888p_size=[ALIGN_UP(rgb888p_size[0],16),rgb888p_size[1]]
        self.display_size=[ALIGN_UP(display_size[0],16),display_size[1]]
        self.debug_mode=debug_mode
        self.ai2d=Ai2d(debug_mode)
        self.ai2d.set_ai2d_dtype(nn.ai2d_format.NCHW_FMT,nn.ai2d_format.NCHW_FMT,np.uint8, np.uint8)
```

2. The `config_preprocess` function is used to configure preprocessing operations for the face detection model, including image `pad` and `resize`, to ensure that the model input meets the expected dimensions.

```python
def config_preprocess(self,input_image_size=None):
    with ScopedTiming("set preprocess config",self.debug_mode > 0):
        ai2d_input_size=input_image_size if input_image_size else self.rgb888p_size
        top, bottom, left, right,_ =letterbox_pad_param(self.rgb888p_size,self.model_input_size)
        self.ai2d.pad([0, 0, 0, 0, top, bottom, left, right], 0, [104, 117, 123])
        self.ai2d.resize(nn.interp_method.tf_bilinear, nn.interp_mode.half_pixel)
        self.ai2d.build([1,3,ai2d_input_size[1],ai2d_input_size[0]],[1,3,self.model_input_size[1],self.model_input_size[0]])
```

3. The `postprocess` function post-processes detection results, calls `aidemo.face_det_post_process` to compute detection boxes and confidences, and outputs face detection results.

```python
def postprocess(self,results):
    with ScopedTiming("postprocess",self.debug_mode > 0):
        res = aidemo.face_det_post_process(self.confidence_threshold,self.nms_threshold,self.model_input_size[0],self.anchors,self.rgb888p_size,results)
        if len(res)==0:
            return res
        else:
            return res[0]
```

4. The `FaceMeshApp` class for face mesh task is initialized, with configurations set for mesh model input dimensions, preprocessing rules, normalization mean values and standard deviations to support facial landmark regression.

```python
class FaceMeshApp(AIBase):
    def __init__(self,kmodel_path,model_input_size,rgb888p_size=[1920,1080],display_size=[1920,1080],debug_mode=0):
        super().__init__(kmodel_path,model_input_size,rgb888p_size,debug_mode)
        self.kmodel_path=kmodel_path
        self.model_input_size=model_input_size
        self.rgb888p_size=[ALIGN_UP(rgb888p_size[0],16),rgb888p_size[1]]
        self.display_size=[ALIGN_UP(display_size[0],16),display_size[1]]
        self.debug_mode=debug_mode
        self.param_mean = np.array([...],dtype=np.float)
        self.param_std = np.array([...],dtype=np.float)
        self.ai2d=Ai2d(debug_mode)
        self.ai2d.set_ai2d_dtype(nn.ai2d_format.NCHW_FMT,nn.ai2d_format.NCHW_FMT,np.uint8, np.uint8)
```

5. The `config_preprocess` implements ROI cropping and resize operations on the face grid to crop and adjust the detected face region to the model input size.

```python
def config_preprocess(self,det,input_image_size=None):
    with ScopedTiming("set preprocess config",self.debug_mode > 0):
        ai2d_input_size=input_image_size if input_image_size else self.rgb888p_size
        roi = self.parse_roi_box_from_bbox(det)
        self.ai2d.crop(int(roi[0]),int(roi[1]),int(roi[2]),int(roi[3]))
        self.ai2d.resize(nn.interp_method.tf_bilinear, nn.interp_mode.half_pixel)
        self.ai2d.build([1,3,ai2d_input_size[1],ai2d_input_size[0]],[1,3,self.model_input_size[1],self.model_input_size[0]])
        return roi
```

6. The `postprocess` function processes the grid model output and restores key points by using parameter mean and variance to obtain the final 3D face mesh.

```python
def postprocess(self,results):
    with ScopedTiming("postprocess",self.debug_mode > 0):
        param = results[0] * self.param_std + self.param_mean
        return param
```

7. `FaceMeshPostApp` is used for mesh post-processing, including converting preprocessing parameters to tensors and calling `aidemo.face_mesh_post_process` to generate drawable mesh vertices.

```python
class FaceMeshPostApp(AIBase):
    def preprocess(self,param):
        with ScopedTiming("set preprocess config",self.debug_mode > 0):
            param = param[0]
            trans_dim, shape_dim, exp_dim = 12, 40, 10
            R_ = param[:trans_dim].copy().reshape((3, -1))
            R = R_[:, :3].copy()
            offset = R_[:, 3].copy().reshape((3,1))
            alpha_shp = param[trans_dim:trans_dim + shape_dim].copy().reshape((-1, 1))
            alpha_exp = param[trans_dim + shape_dim:].copy().reshape((-1, 1))
            R_tensor = nn.from_numpy(R)
            offset_tensor = nn.from_numpy(offset)
            alpha_shp_tensor = nn.from_numpy(alpha_shp)
            alpha_exp_tensor = nn.from_numpy(alpha_exp)
            return [R_tensor,offset_tensor,alpha_shp_tensor,alpha_exp_tensor]

    def postprocess(self,results,roi):
        with ScopedTiming("postprocess",self.debug_mode > 0):
            x, y, w, h = map(lambda x: int(round(x, 0)), roi[:4])
            x = x * self.display_size[0] // self.rgb888p_size[0]
            y = y * self.display_size[1] // self.rgb888p_size[1]
            w = w * self.display_size[0] // self.rgb888p_size[0]
            h = h * self.display_size[1] // self.rgb888p_size[1]
            roi_array = np.array([x,y,w,h],dtype=np.float)
            aidemo.face_mesh_post_process(roi_array,results[0])
            return results[0]
```

8. `FaceMesh` class integrates face detection, mesh model and mesh post-processing. The `run` function performs detection, mesh inference and post-processing sequentially to generate the final mesh result.

```python
class FaceMesh:
    def run(self,input_np):
        det_boxes=self.face_det.run(input_np)
        mesh_res=[]
        for det_box in det_boxes:
            roi=self.face_mesh.config_preprocess(det_box)
            param=self.face_mesh.run(input_np)
            tensors=self.face_mesh_post.preprocess(param)
            results=self.face_mesh_post.inference(tensors)
            res=self.face_mesh_post.postprocess(results,roi)
            mesh_res.append(res)
        return det_boxes,mesh_res
```

9. The `draw_result` function draws the computed 3D mesh onto the display image and displays it on the LCD or CanMV IDE through the PipeLine.

```python
def draw_result(self,pl,dets,mesh_res):
    pl.osd_img.clear()
    if dets:
        draw_img_np = np.zeros((self.display_size[1],self.display_size[0],4),dtype=np.uint8)
        draw_img = image.Image(self.display_size[0], self.display_size[1], image.ARGB8888, alloc=image.ALLOC_REF,data = draw_img_np)
        for vertices in mesh_res:
            aidemo.face_draw_mesh(draw_img_np, vertices)
        pl.osd_img.copy_from(draw_img)
```

10. The main program initializes display, PipeLine, and FaceMesh objects, and uses loops to capture camera frames, performs detection and drawing operations, and displays results.

```python
if __name__=="__main__":
    display_mode="jd9852"
    Display.init(Display.JD9852, width=320, height=240, to_ide=True)
    lcd_backlight = Pin(25, Pin.OUT, drive=7)
    lcd_backlight.value(1)
    rgb888p_size = [1280,720]
    face_det_kmodel_path="/sdcard/examples/kmodel/face_detection_320.kmodel"
    face_mesh_kmodel_path="/sdcard/examples/kmodel/face_alignment.kmodel"
    face_mesh_post_kmodel_path="/sdcard/examples/kmodel/face_alignment_post.kmodel"
    anchors_path="/sdcard/examples/utils/prior_data_320.bin"
    anchors = np.fromfile(anchors_path, dtype=np.float).reshape((4200,4))
    pl=PipeLine(rgb888p_size=rgb888p_size,display_mode=display_mode,display_size=[320,240])
    pl.create()
    display_size=pl.get_display_size()
    fm=FaceMesh(face_det_kmodel_path,face_mesh_kmodel_path,face_mesh_post_kmodel_path,det_input_size=[320,320],mesh_input_size=[120,120],anchors=anchors,confidence_threshold=0.5,nms_threshold=0.2,rgb888p_size=rgb888p_size,display_size=display_size)
    while True:
        with ScopedTiming("total",1):
            img=pl.get_frame()
            det_boxes,mesh_res=fm.run(img)
            fm.draw_result(pl,det_boxes,mesh_res)
            pl.show_image()
            gc.collect()
    fm.face_det.deinit()
    fm.face_mesh.deinit()
    fm.face_mesh_post.deinit()
    pl.destroy()
```

### 5.1.5 Face Pose

#### 5.1.5.1 Experiment Overview

This section uses the program for face pose on the K230 development board. After detecting a face, the face orientation is depicted using a 3D bounding box.

#### 5.1.5.2 Program Execution and Download

Locate the file **05_face_pose.py** in the folder [Source Code](https://drive.google.com/drive/folders/1cS7ST2e3qBY35MaATUIg5kMf7sSHHUqu?usp=sharing) in the same directory as this document. For specific download steps, refer to [5.1.1 Program Download](#anther5.1.1).

#### 5.1.5.3 Program Outcome

In the transmitted image, 3D bounding boxes indicate the orientation of the face captured by the camera.

<img class="common_img" src="../_static/media/chapter_5/section_4/media/image13.png"  />

#### 5.1.5.4 Program Analysis

1.  The class `FaceDetApp` initializes the face detection task to load the face detection model and perform image preprocessing and postprocessing. This class encapsulates parameters such as model path, input size, confidence threshold, and NMS threshold. It also uses `Ai2d` to implement pad and resize preprocessing for the model input.

```python
class FaceDetApp(AIBase):
    def __init__(self,kmodel_path,model_input_size,anchors,confidence_threshold=0.25,nms_threshold=0.3,rgb888p_size=[1280,720],display_size=[1920,1080],debug_mode=0):
        super().__init__(kmodel_path,model_input_size,rgb888p_size,debug_mode)
        self.kmodel_path=kmodel_path
        self.model_input_size=model_input_size
        self.confidence_threshold=confidence_threshold
        self.nms_threshold=nms_threshold
        self.anchors=anchors
        self.rgb888p_size=[ALIGN_UP(rgb888p_size[0],16),rgb888p_size[1]]
        self.display_size=[ALIGN_UP(display_size[0],16),display_size[1]]
        self.debug_mode=debug_mode
        self.ai2d=Ai2d(debug_mode)
        self.ai2d.set_ai2d_dtype(nn.ai2d_format.NCHW_FMT,nn.ai2d_format.NCHW_FMT,np.uint8, np.uint8)
```

2. The code configures the image preprocessing process for the face detection model, including `pad` parameter calculation, padding color setup and `resize` operations to prepare inputs for model inference.

```python
def config_preprocess(self,input_image_size=None):
    with ScopedTiming("set preprocess config",self.debug_mode > 0):
        ai2d_input_size=input_image_size if input_image_size else self.rgb888p_size
        top, bottom, left, right,_ =letterbox_pad_param(self.rgb888p_size,self.model_input_size)
        self.ai2d.pad([0, 0, 0, 0, top, bottom, left, right], 0, [104, 117, 123])
        self.ai2d.resize(nn.interp_method.tf_bilinear, nn.interp_mode.half_pixel)
        self.ai2d.build([1,3,ai2d_input_size[1],ai2d_input_size[0]],[1,3,self.model_input_size[1],self.model_input_size[0]])
```

3. The `postprocess` function for face detection decodes model outputs via `aidemo.face_det_post_process` and returns bounding box information.

```python
def postprocess(self,results):
    with ScopedTiming("postprocess",self.debug_mode > 0):
        res = aidemo.face_det_post_process(self.confidence_threshold,self.nms_threshold,self.model_input_size[0],self.anchors,self.rgb888p_size,results)
        if len(res)==0:
            return res
        else:
            return res[0]
```

4. The `FacePoseApp` class for face pose task is initialized to load the face pose model, configure preprocessing and postprocessing logic, and support affine transformation for mapping detection boxes to the model input space.

```python
class FacePoseApp(AIBase):
    def __init__(self,kmodel_path,model_input_size,rgb888p_size=[1920,1080],display_size=[1920,1080],debug_mode=0):
        super().__init__(kmodel_path,model_input_size,rgb888p_size,debug_mode)
        self.kmodel_path=kmodel_path
        self.model_input_size=model_input_size
        self.rgb888p_size=[ALIGN_UP(rgb888p_size[0],16),rgb888p_size[1]]
        self.display_size=[ALIGN_UP(display_size[0],16),display_size[1]]
        self.debug_mode=debug_mode
        self.ai2d=Ai2d(debug_mode)
        self.ai2d.set_ai2d_dtype(nn.ai2d_format.NCHW_FMT,nn.ai2d_format.NCHW_FMT,np.uint8, np.uint8)
```

5. The `config_preprocess()` function configures the pose model preprocessing, obtains the affine matrix via `get_affine_matrix`, maps the face bounding box to the model input size, and prepares the pose inference input.

```python
def config_preprocess(self,det,input_image_size=None):
    with ScopedTiming("set preprocess config",self.debug_mode > 0):
        ai2d_input_size=input_image_size if input_image_size else self.rgb888p_size
        matrix_dst = self.get_affine_matrix(det)
        self.ai2d.affine(nn.interp_method.cv2_bilinear,0, 0, 127, 1,matrix_dst)
        self.ai2d.build([1,3,ai2d_input_size[1],ai2d_input_size[0]],[1,3,self.model_input_size[1],self.model_input_size[0]])
```

6. The `postprocess()` function converts the rotation matrix output from the model into Euler angles representing pitch, yaw, and roll for attitude angle calculation.

```python
def postprocess(self,results):
    with ScopedTiming("postprocess",self.debug_mode > 0):
        R,eular = self.get_euler(results[0][0])
        return R,eular
```

7. The `get_affine_matrix` function calculates scaling and translation parameters based on face detection bounding boxes and generates an affine matrix for model input.

```python
def get_affine_matrix(self,bbox):
    with ScopedTiming("get_affine_matrix", self.debug_mode > 1):
        factor = 2.7
        x1, y1, w, h = map(lambda x: int(round(x, 0)), bbox[:4])
        edge_size = self.model_input_size[1]
        trans_distance = edge_size / 2.0
        center_x = x1 + w / 2.0
        center_y = y1 + h / 2.0
        maximum_edge = factor * (h if h > w else w)
        scale = edge_size * 2.0 / maximum_edge
        cx = trans_distance - scale * center_x
        cy = trans_distance - scale * center_y
        affine_matrix = [scale, 0, cx, 0, scale, cy]
        return affine_matrix
```

8. The `rotation_matrix_to_euler_angles` and `get_euler` functions convert the rotation matrix to Euler angles to extract the attitude angles.

```python
def rotation_matrix_to_euler_angles(self,R):
    sy = np.sqrt(R[0, 0] ** 2 + R[1, 0] ** 2)
    if sy < 1e-6:
        pitch = np.arctan2(-R[1, 2], R[1, 1]) * 180 / np.pi
        yaw = np.arctan2(-R[2, 0], sy) * 180 / np.pi
        roll = 0
    else:
        pitch = np.arctan2(R[2, 1], R[2, 2]) * 180 / np.pi
        yaw = np.arctan2(-R[2, 0], sy) * 180 / np.pi
        roll = np.arctan2(R[1, 0], R[0, 0]) * 180 / np.pi
    return [pitch,yaw,roll]

def get_euler(self,data):
    R = data[:3, :3].copy()
    eular = self.rotation_matrix_to_euler_angles(R)
    return R,eular
```

9. The `FacePose` class integrates face detection with pose inference. The `run()` function completes detection and pose calculation and returns bounding box and pose information.

```python
class FacePose:
    def __init__(self,face_det_kmodel,face_pose_kmodel,det_input_size,pose_input_size,anchors,confidence_threshold=0.25,nms_threshold=0.3,rgb888p_size=[1280,720],display_size=[1920,1080],debug_mode=0):
        self.face_det_kmodel=face_det_kmodel
        self.face_pose_kmodel=face_pose_kmodel
        self.det_input_size=det_input_size
        self.pose_input_size=pose_input_size
        self.anchors=anchors
        self.confidence_threshold=confidence_threshold
        self.nms_threshold=nms_threshold
        self.rgb888p_size=[ALIGN_UP(rgb888p_size[0],16),rgb888p_size[1]]
        self.display_size=[ALIGN_UP(display_size[0],16),display_size[1]]
        self.debug_mode=debug_mode
        self.face_det=FaceDetApp(self.face_det_kmodel,model_input_size=self.det_input_size,anchors=self.anchors,confidence_threshold=self.confidence_threshold,nms_threshold=self.nms_threshold,rgb888p_size=self.rgb888p_size,display_size=self.display_size,debug_mode=0)
        self.face_pose=FacePoseApp(self.face_pose_kmodel,model_input_size=self.pose_input_size,rgb888p_size=self.rgb888p_size,display_size=self.display_size)
        self.face_det.config_preprocess()

    def run(self,input_np):
        det_boxes=self.face_det.run(input_np)
        pose_res=[]
        for det_box in det_boxes:
            self.face_pose.config_preprocess(det_box)
            R,eular=self.face_pose.run(input_np)
            pose_res.append((R,eular))
        return det_boxes,pose_res
```

10. The `draw_result()` function draws face detection and pose information as cube quadrilaterals for visualizing face orientation.

```python
def draw_result(self,pl,dets,pose_res):
    pl.osd_img.clear()
    if dets:
        draw_img_np = np.zeros((self.display_size[1],self.display_size[0],4),dtype=np.uint8)
        draw_img=image.Image(self.display_size[0], self.display_size[1], image.ARGB8888,alloc=image.ALLOC_REF,data=draw_img_np)
        line_color = np.array([255, 0, 0 ,255],dtype=np.uint8)
        for i,det in enumerate(dets):
            projections,center_point = self.build_projection_matrix(det)
            R,euler = pose_res[i]
            first_points = []
            second_points = []
            for pp in range(8):
                sum_x, sum_y = 0.0, 0.0
                for cc in range(3):
                    sum_x += projections[pp][cc] * R[cc][0]
                    sum_y += projections[pp][cc] * (-R[cc][1])
                center_x,center_y = center_point[0],center_point[1]
                x = (sum_x + center_x) / self.rgb888p_size[0] * self.display_size[0]
                y = (sum_y + center_y) / self.rgb888p_size[1] * self.display_size[1]
                x = max(0, min(x, self.display_size[0]))
                y = max(0, min(y, self.display_size[1]))
                if pp < 4:
                    first_points.append((x, y))
                else:
                    second_points.append((x, y))
            first_points = np.array(first_points,dtype=np.float)
            aidemo.polylines(draw_img_np,first_points,True,line_color,2,8,0)
            second_points = np.array(second_points,dtype=np.float)
            aidemo.polylines(draw_img_np,second_points,True,line_color,2,8,0)
            for ll in range(4):
                x0, y0 = int(first_points[ll][0]),int(first_points[ll][1])
                x1, y1 = int(second_points[ll][0]),int(second_points[ll][1])
                draw_img.draw_line(x0, y0, x1, y1, color = (255, 0, 0 ,255), thickness = 2)
        pl.osd_img.copy_from(draw_img)
```

11. The `build_projection_matrix()` function generates 3D cube vertices corresponding to the face bounding box for pose visualization rendering.

```python
def build_projection_matrix(self,det):
    x1, y1, w, h = map(lambda x: int(round(x, 0)), det[:4])
    center_x = x1 + w / 2.0
    center_y = y1 + h / 2.0
    rear_width = 0.5 * w
    rear_height = 0.5 * h
    rear_depth = 0
    factor = np.sqrt(2.0)
    front_width = factor * rear_width
    front_height = factor * rear_height
    front_depth = factor * rear_width
    temp = [
        [-rear_width, -rear_height, rear_depth],
        [-rear_width, rear_height, rear_depth],
        [rear_width, rear_height, rear_depth],
        [rear_width, -rear_height, rear_depth],
        [-front_width, -front_height, front_depth],
        [-front_width, front_height, front_depth],
        [front_width, front_height, front_depth],
        [front_width, -front_height, front_depth]
    ]
    projections = np.array(temp)
    return projections, (center_x, center_y)
```

### 5.1.6 Face Registration

#### 5.1.6.1 Experiment Overview

This section describes face registration learning on the K230 development board through programming. Feature extraction and registration are performed on specific images, followed by face recognition for different individuals.

#### 5.1.6.2 Program Execution and Download

Locate the file **06_face_registration.py** in the folder [Source Code](https://drive.google.com/drive/folders/1cS7ST2e3qBY35MaATUIg5kMf7sSHHUqu?usp=sharing) in the same directory as this document. For specific download steps, refer to [5.1.1 Program Download](#anther5.1.1).

#### 5.1.6.3 Program Outcome

After execution, the face enrollment code recognizes face images in the directory **CanMV/sdcard/examples/utils/db_img/**. It can be observed that two pre-stored face images are inside. Additional face images for recognition can also be placed there.

<img class="common_img" src="../_static/media/chapter_5/section_5/media/image13.png"  />

2. After running, two face databases appear in the directory **CanMV/sdcard/examples/utils/db/**.

   <img class="common_img" src="../_static/media/chapter_5/section_5/media/image14.png"  />

3. Face registration is now complete.

<img class="common_img" src="../_static/media/chapter_5/section_5/media/image15.png"  />

#### 5.1.6.4 Program Analysis

1. The program begins by importing the necessary libraries and modules, establishing the capability to access hardware such as the K230 board LCD, PipeLine, AIBase, Ai2d, and Utils. It then initializes for subsequent face detection and registration.

```python
from machine import Pin
from libs.PipeLine import PipeLine
from libs.AIBase import AIBase
from libs.AI2D import Ai2d
from libs.Utils import *
import os,sys,ujson,gc,math
from media.media import *
import nncase_runtime as nn
import ulab.numpy as np
import image
import aidemo
```

2. `FaceDetApp` class initializes the face detection task, including model path, input resolution, confidence threshold, NMS threshold, and AI preprocessing pipeline. The `config_preprocess()` function configures pad and resize operations on the image to fit the model input. The `postprocess()` function performs face detection post-processing to output bounding boxes and keypoints.

```python
class FaceDetApp(AIBase):
    def __init__(self,kmodel_path,model_input_size,anchors,confidence_threshold=0.25,nms_threshold=0.3,rgb888p_size=[1280,720],display_size=[1920,1080],debug_mode=0):
        super().__init__(kmodel_path,model_input_size,rgb888p_size,debug_mode)
        self.kmodel_path=kmodel_path
        self.model_input_size=model_input_size
        self.confidence_threshold=confidence_threshold
        self.nms_threshold=nms_threshold
        self.anchors=anchors
        self.rgb888p_size=[ALIGN_UP(rgb888p_size[0],16),rgb888p_size[1]]
        self.display_size=[ALIGN_UP(display_size[0],16),display_size[1]]
        self.debug_mode=debug_mode
        self.ai2d=Ai2d(debug_mode)
        self.ai2d.set_ai2d_dtype(nn.ai2d_format.NCHW_FMT,nn.ai2d_format.NCHW_FMT,np.uint8, np.uint8)
        self.image_size=[]

    def config_preprocess(self,input_image_size=None):
        with ScopedTiming("Set preprocess config",self.debug_mode > 0):
            ai2d_input_size=input_image_size if input_image_size else self.rgb888p_size
            self.image_size=[input_image_size[1],input_image_size[0]]
            self.ai2d.pad(self.get_pad_param(ai2d_input_size), 0, [104,117,123])
            self.ai2d.resize(nn.interp_method.tf_bilinear, nn.interp_mode.half_pixel)
            self.ai2d.build([1,3,ai2d_input_size[1],ai2d_input_size[0]],[1,3,self.model_input_size[1],self.model_input_size[0]])

    def postprocess(self,results):
        with ScopedTiming("Postprocess",self.debug_mode > 0):
            res = aidemo.face_det_post_process(self.confidence_threshold,self.nms_threshold,self.model_input_size[0],self.anchors,self.image_size,results)
            if len(res)==0:
                return res
            else:
                return res[0],res[1]
```

3. The `FaceRegistrationApp` class is used for face registration model initialization and image preprocessing. The `config_preprocess()` function uses affine transformation to align facial keypoints to a standard template. The `image_umeyama_112()` function calculates the affine matrix using the Umeyama algorithm to achieve normalized alignment of facial keypoints, preparing for subsequent feature extraction.

```python
class FaceRegistrationApp(AIBase):
    def __init__(self,kmodel_path,model_input_size,rgb888p_size=[1920,1080],display_size=[1920,1080],debug_mode=0):
        super().__init__(kmodel_path,model_input_size,rgb888p_size,debug_mode)
        self.kmodel_path=kmodel_path
        self.model_input_size=model_input_size
        self.rgb888p_size=[ALIGN_UP(rgb888p_size[0],16),rgb888p_size[1]]
        self.display_size=[ALIGN_UP(display_size[0],16),display_size[1]]
        self.debug_mode=debug_mode
        self.umeyama_args_112 = [
            38.2946 , 51.6963 ,
            73.5318 , 51.5014 ,
            56.0252 , 71.7366 ,
            41.5493 , 92.3655 ,
            70.7299 , 92.2041
        ]
        self.ai2d=Ai2d(debug_mode)
        self.ai2d.set_ai2d_dtype(nn.ai2d_format.NCHW_FMT,nn.ai2d_format.NCHW_FMT,np.uint8, np.uint8)

    def config_preprocess(self,landm,input_image_size=None):
        with ScopedTiming("set preprocess config",self.debug_mode > 0):
            ai2d_input_size=input_image_size if input_image_size else self.rgb888p_size
            affine_matrix = self.get_affine_matrix(landm)
            self.ai2d.affine(nn.interp_method.cv2_bilinear,0, 0, 127, 1,affine_matrix)
            self.ai2d.build([1,3,ai2d_input_size[1],ai2d_input_size[0]],[1,3,self.model_input_size[1],self.model_input_size[0]])

    def postprocess(self,results):
        with ScopedTiming("postprocess",self.debug_mode > 0):
            return results[0][0]

    def image_umeyama_112(self,src):
        # Umeyama algorithm computes affine matrix
        # ... Algorithm implementation omitted, core is aligning 5 facial landmarks
        pass

    def get_affine_matrix(self,sparse_points):
        with ScopedTiming("get_affine_matrix", self.debug_mode > 1):
            matrix_dst = self.image_umeyama_112(sparse_points)
            matrix_dst = [matrix_dst[0][0],matrix_dst[0][1],matrix_dst[0][2],
                          matrix_dst[1][0],matrix_dst[1][1],matrix_dst[1][2]]
            return matrix_dst
```

4. The `FaceRegistration` class integrates face detection and registration processes. The `run()` function first performs face detection. If only one face is present in the image, it proceeds to registration and saves the generated face feature vector to the database directory. The `image2rgb888array()` function converts the input `img` object into a CHW format array required by the model.

```python
class FaceRegistration:
    def __init__(self,face_det_kmodel,face_reg_kmodel,det_input_size,reg_input_size,database_dir,anchors,confidence_threshold=0.25,nms_threshold=0.3,rgb888p_size=[1280,720],display_size=[1920,1080],debug_mode=0):
        self.face_det_kmodel=face_det_kmodel
        self.face_reg_kmodel=face_reg_kmodel
        self.det_input_size=det_input_size
        self.reg_input_size=reg_input_size
        self.database_dir=database_dir
        self.anchors=anchors
        self.confidence_threshold=confidence_threshold
        self.nms_threshold=nms_threshold
        self.rgb888p_size=[ALIGN_UP(rgb888p_size[0],16),rgb888p_size[1]]
        self.display_size=[ALIGN_UP(display_size[0],16),display_size[1]]
        self.debug_mode=debug_mode


    def image2rgb888array(self,img):
        with ScopedTiming("fr_kpu_deinit",self.debug_mode > 0):
            # Convert image to rgb888 format
            img_data_rgb888=img.to_rgb888()
            # Convert image data to numpy array
            img_hwc=img_data_rgb888.to_numpy_ref()
            shape=img_hwc.shape
            img_tmp = img_hwc.reshape((shape[0] * shape[1], shape[2]))
            img_tmp_trans = img_tmp.transpose()
            img_res=img_tmp_trans.copy()
            img_return=img_res.reshape((1,shape[2],shape[0],shape[1]))
        return  img_return
```

5. In the `__main__` module, the program traverses the specified face image directory on the SD card, reads each image, converts it to CHW format, and sequentially calls the `FaceRegistration.run` method to register, completing the face registration process for the entire database.

```python
if __name__=="__main__":
    face_det_kmodel_path="/sdcard/examples/kmodel/face_detection_320.kmodel"
    face_reg_kmodel_path="/sdcard/examples/kmodel/face_recognition.kmodel"
    anchors_path="/sdcard/examples/utils/prior_data_320.bin"
    database_dir="/sdcard/examples/utils/db/"
    database_img_dir="/sdcard/examples/utils/db_img/"
    face_det_input_size=[320,320]
    face_reg_input_size=[112,112]
    confidence_threshold=0.5
    nms_threshold=0.2
    anchor_len=4200
    det_dim=4
    anchors = np.fromfile(anchors_path, dtype=np.float)
    anchors = anchors.reshape((anchor_len,det_dim))
    max_register_face = 100
    feature_num = 128

    fr=FaceRegistration(face_det_kmodel_path,face_reg_kmodel_path,det_input_size=face_det_input_size,reg_input_size=face_reg_input_size,database_dir=database_dir,anchors=anchors,confidence_threshold=confidence_threshold,nms_threshold=nms_threshold)
    img_list = os.listdir(database_img_dir)
    for img_file in img_list:
        full_img_file = database_img_dir + img_file
        print(full_img_file)
        img = image.Image(full_img_file)
        img.compress_for_ide()
        rgb888p_img_ndarry = fr.image2rgb888array(img)
        fr.run(rgb888p_img_ndarry,img_file)
        gc.collect()
    fr.face_det.deinit()
    fr.face_reg.deinit()
```



### 5.1.7 Face Recognition

#### 5.1.7.1 Experiment Overview

This section uses the face registration learning from the previous section to implement specific face recognition. When a specific face is recognized, the corresponding name and the recognition confidence are displayed. When a face not registered is recognized, **unknown** is returned.

#### 5.1.7.2 Program Execution and Download

Locate the file **07_face_recognition.py** in the folder [Source Code](https://drive.google.com/drive/folders/1cS7ST2e3qBY35MaATUIg5kMf7sSHHUqu?usp=sharing) in the same directory as this document. For specific download steps, refer to [5.1.1 Program Download](#anther5.1.1).

#### 5.1.7.3 Program Outcome

<img class="common_img" src="../_static/media/chapter_5/section_5/media/image20.png"  />

#### 5.1.7.4 Program Analysis

1. The program starts by importing necessary libraries and modules, establishing access to hardware components including **K230PipeLine**, **AIBase**, **Ai2d**, and **Utils**, to initialize for subsequent face detection and registration.

```py
from libs.PipeLine import PipeLine
from libs.AIBase import AIBase
from libs.AI2D import Ai2d
from libs.Utils import *
import os,sys,ujson,gc,math
from media.media import *
import nncase_runtime as nn
import ulab.numpy as np
import image
import aidemo
from machine import Pin
```

2. `FaceDetApp` class is used to initialize the face detection task, including model path, input resolution, confidence threshold, NMS threshold, and AI preprocessing pipeline. 

```py
class FaceDetApp(AIBase):
    def __init__(self,kmodel_path,model_input_size,anchors,confidence_threshold=0.25,nms_threshold=0.3,rgb888p_size=[1920,1080],display_size=[1920,1080],debug_mode=0):
        super().__init__(kmodel_path,model_input_size,rgb888p_size,debug_mode)
        # kmodel path
        self.kmodel_path=kmodel_path
        # Detection model input resolution
        self.model_input_size=model_input_size
        # Confidence threshold
        self.confidence_threshold=confidence_threshold
        # NMS threshold
        self.nms_threshold=nms_threshold
        self.anchors=anchors
        # Image resolution from sensor to AI, width aligned to 16 bytes
        self.rgb888p_size=[ALIGN_UP(rgb888p_size[0],16),rgb888p_size[1]]
        # Video output VO resolution, width aligned to 16 bytes
        self.display_size=[ALIGN_UP(display_size[0],16),display_size[1]]
        # Debug mode
        self.debug_mode=debug_mode
        # Instantiate Ai2d for model preprocessing
        self.ai2d=Ai2d(debug_mode)
        # Set Ai2d input and output format and type
        self.ai2d.set_ai2d_dtype(nn.ai2d_format.NCHW_FMT,nn.ai2d_format.NCHW_FMT,np.uint8, np.uint8)
```

2. The `run()` function infers facial features from the five facial landmarks, computes the similarity between the feature database and the registered facial features. The function finally returns the name of the corresponding face which is the one with the highest confidence, and the recognition confidence.

```py
    def run(self,input_np):
        det_boxes,landms=self.face_det.run(input_np)
        recg_res = []
        for landm in landms:
            self.face_reg.config_preprocess(landm)
            feature=self.face_reg.run(input_np)
            res = self.database_search(feature)
            recg_res.append(res)
        return det_boxes,recg_res
```

3. The `database_search()` function is used for data query. It queries the registered facial features and compares the confidence between the currently recognized facial feature and the facial features in the database.

```py
    def database_search(self,feature):
        # Database search
        with ScopedTiming("database_search", self.debug_mode > 1):
            v_id = -1
            v_score_max = 0.0
            # Normalize the current face feature
            feature /= np.linalg.norm(feature)
            # Traverse the current face database and count the highest score
            for i in range(self.valid_register_face):
                db_feature = self.db_data[i]
                db_feature /= np.linalg.norm(db_feature)
                # Calculate similarity between database feature and current face feature
                v_score = np.dot(feature, db_feature)/2 + 0.5
                if v_score > v_score_max:
                    v_score_max = v_score
                    v_id = i
            if v_id == -1:
                # No face in the database
                return 'unknown'
            elif v_score_max < self.face_recognition_threshold:
                # Less than face recognition threshold, not recognized
                return 'unknown'
            else:
                # Recognition successful
                result = 'name: {}, score:{}'.format(self.db_name[v_id],v_score_max)
                return result
```

4. The `draw_result()` function performs rendering of recognition results for on-screen display.

```py
    # Draw recognition results
    def draw_result(self,pl,dets,recg_results):
        pl.osd_img.clear()
        if dets:
            for i,det in enumerate(dets):
                # (1) Draw face bounding box
                x1, y1, w, h = map(lambda x: int(round(x, 0)), det[:4])
                x1 = x1 * self.display_size[0]//self.rgb888p_size[0]
                y1 = y1 * self.display_size[1]//self.rgb888p_size[1]
                w =  w * self.display_size[0]//self.rgb888p_size[0]
                h = h * self.display_size[1]//self.rgb888p_size[1]
                pl.osd_img.draw_rectangle(x1,y1, w, h, color=(255,0, 0, 255), thickness = 4)
                # (2) Write face recognition results
                recg_text = recg_results[i]
                pl.osd_img.draw_string_advanced(x1,y1,32,recg_text,color=(255, 255, 0, 0))
```



## 5.2 Human Body Detection


<p id ="anther5.2.1"></p>

### 5.2.1 Program Download (Must Read)

#### 5.2.1.1 Preparation

* **Module Connection**

1)  Connect the WonderMK vision module to the PC using a Type-C cable as shown below.

<img class="common_img" src="..\_static\media\chapter_2\section_1\media\image1.png" width="500px"  />

2) Double-click to open CanMV IDE K230.

<img class="common_img" src="..\_static\media\chapter_2\section_1\media\image3.png"  />

3) Click the connection button at the lower left corner.

<img class="common_img" src="..\_static\media\chapter_2\section_1\media\image4.png"  />

4) Upon successful connection, the lower left area of the CanMV IDE software will change to the icon shown below.

<img class="common_img" src="..\_static\media\chapter_2\section_1\media\image5.png"  />

5) If the connection exceeds 10 seconds, connection failure occurs. Click the cancel button to display the following pop-up. Click **OK**. Check the connection again.

<img class="common_img" src="..\_static\media\chapter_2\section_1\media\image6.png"  />

#### 5.2.1.2 Program Execution and Download

The WonderMK vision module program supports two operating modes: online operation and offline operation. The following uses the script **FPIOA.py** as an example.

**Online operation**:
After connection, drag the script to the code editing area of CanMV IDE K230. Then click the run button <img   src="..\_static\media\chapter_2\section_1\media\image7.png"   class="inline-icon" />  at the bottom left corner to execute the program online, as shown in the figure below.

> [!Note]
>
> **If the above program runs, the program will be lost after disconnection or shutdown and will not be saved to the vision module.**

<img class="common_img" src="..\_static\media\chapter_2\section_1\media\image8.png"  />

**Offline operation**:

1. After connecting, drag the script to the CanMV IDE K230 code editing area. Click **Tools** on the toolbar and select **Save open script to CanMV Board (as main.py)** as shown below.

<img class="common_img" src="..\_static\media\chapter_2\section_1\media\image9.png"  />

2. Then click **Yes**.

<img class="common_img" src="..\_static\media\chapter_2\section_1\media\image10.png"  />

3. After successful writing, a prompt appears. Click **OK** to save the MicroPython file to the WonderMK vision module.

<img class="common_img" src="..\_static\media\chapter_2\section_1\media\image11.png"  />

With this download method, the WonderMK vision module will run the MicroPython file after power-on, enabling offline operation without connection.

### 5.2.2 Human Detection

#### 5.2.2.1 Experiment Overview

Based on the K230 vision module, the experiment captures images in real time through a camera and uses the YOLOv5n model for human detection. The program draws a green bounding box around detected humans and displays the corresponding confidence score on the box, achieving a visual human detection effect. The results can be previewed on an LCD screen or the CanMV IDE.

#### 5.2.2.2 Program Execution and Download

Locate the file **01_person_detection.py** in the folder [02 Source Code](https://drive.google.com/drive/folders/1RoS4DalQ36V649s4uIKuGDcebDTCvKkw?usp=sharing) located in the same directory as this document. For specific download steps, refer to [5.2.1 Program Download](#anther5.2.1).

#### 5.2.2.3 Program Outcome

The program displays the camera view in real time. When a person appears in the field of view, it automatically detects the person and draws a green rectangle around the person's image while showing the detection confidence, enabling an intuitive and dynamic monitoring effect.

<img class="common_img" src="..\_static\media\chapter_5\section_7\media\image13.png" width="500px" />

#### 5.2.2.4 Program Analysis

1. This code imports libraries such as `PipeLine`, `AIBase`, `Ai2d`, `Utils`, and the K230 camera and display modules to provide image acquisition, AI inference, preprocessing, display, and auxiliary functions for the human detection experiment.

```python
from libs.PipeLine import PipeLine
from libs.AIBase import AIBase
from libs.AI2D import Ai2d
from libs.Utils import *
import os,sys,ujson,gc,math
from media.media import *
import nncase_runtime as nn
import ulab.numpy as np
import image
import aicube
from machine import Pin
from media.display import *
from media.media import *
from media.sensor import *
```

2. The defined `PersonDetectionApp` class inherits from `AIBase` to encapsulate the inference logic for human detection. The class initializes the model path, input and output dimensions, labels, confidence threshold, and NMS parameters. An `Ai2d` instance is also created to set the input and output data types.

```python
class PersonDetectionApp(AIBase):
    def __init__(self,kmodel_path,model_input_size,labels,anchors,confidence_threshold=0.2,nms_threshold=0.5,nms_option=False,strides=[8,16,32],rgb888p_size=[224,224],display_size=[1920,1080],debug_mode=0):
        super().__init__(kmodel_path,model_input_size,rgb888p_size,debug_mode)
        self.kmodel_path=kmodel_path
        self.model_input_size=model_input_size
        self.labels=labels
        self.anchors=anchors
        self.strides=strides
        self.confidence_threshold=confidence_threshold
        self.nms_threshold=nms_threshold
        self.nms_option=nms_option
        self.rgb888p_size=[ALIGN_UP(rgb888p_size[0],16),rgb888p_size[1]]
        self.display_size=[ALIGN_UP(display_size[0],16),display_size[1]]
        self.debug_mode=debug_mode
        self.ai2d=Ai2d(debug_mode)
        self.ai2d.set_ai2d_dtype(nn.ai2d_format.NCHW_FMT,nn.ai2d_format.NCHW_FMT,np.uint8, np.uint8)
```

3. The function `config_preprocess()` uses the `Ai2d` library to pad and resize the image, adjusting the original image captured by the camera to the model input size to prepare for inference.

```python
def config_preprocess(self,input_image_size=None):
    with ScopedTiming("set preprocess config",self.debug_mode > 0):
        ai2d_input_size=input_image_size if input_image_size else self.rgb888p_size
        top,bottom,left,right,_=center_pad_param(self.rgb888p_size,self.model_input_size)
        self.ai2d.pad([0,0,0,0,top,bottom,left,right], 0, [0,0,0])
        self.ai2d.resize(nn.interp_method.tf_bilinear, nn.interp_mode.half_pixel)
        self.ai2d.build([1,3,ai2d_input_size[1],ai2d_input_size[0]],[1,3,self.model_input_size[1],self.model_input_size[0]])
```

4. The `postprocess()` method parses the AI model output. The `anchorbasedet_post_process` interface of `aicube` is used for anchor box decoding, confidence filtering, and NMS processing to obtain the final human detection bounding boxes.

```python
def postprocess(self,results):
    with ScopedTiming("postprocess",self.debug_mode > 0):
        dets = aicube.anchorbasedet_post_process(results[0], results[1], results[2], self.model_input_size, self.rgb888p_size, self.strides, len(self.labels), self.confidence_threshold, self.nms_threshold, self.anchors, self.nms_option)
        return dets
```

5. The `draw_result()` method draws detection results onto the PipeLine OSD image. It scales coordinates, filters out bounding boxes that are too small or near edges, and displays labels with confidence above the rectangles for visualization.

```python
def draw_result(self,pl,dets):
    with ScopedTiming("display_draw",self.debug_mode >0):
        if dets:
            pl.osd_img.clear()
            for det_box in dets:
                x1, y1, x2, y2 = det_box[2],det_box[3],det_box[4],det_box[5]
                w = float(x2 - x1) * self.display_size[0] // self.rgb888p_size[0]
                h = float(y2 - y1) * self.display_size[1] // self.rgb888p_size[1]
                x1 = int(x1 * self.display_size[0] // self.rgb888p_size[0])
                y1 = int(y1 * self.display_size[1] // self.rgb888p_size[1])
                x2 = int(x2 * self.display_size[0] // self.rgb888p_size[0])
                y2 = int(y2 * self.display_size[1] // self.rgb888p_size[1])
                if (h<(0.1*self.display_size[0])):
                    continue
                if (w<(0.25*self.display_size[0]) and ((x1<(0.03*self.display_size[0])) or (x2>(0.97*self.display_size[0])))):
                    continue
                if (w<(0.15*self.display_size[0]) and ((x1<(0.01*self.display_size[0])) or (x2>(0.99*self.display_size[0])))):
                    continue
                pl.osd_img.draw_rectangle(x1 , y1 , int(w) , int(h), color=(255, 0, 255, 0), thickness = 2)
                pl.osd_img.draw_string_advanced( x1 , y1-25,16, " " + self.labels[det_box[0]] + " " + str(round(det_box[1],2)), color=(255,0, 255, 0))
        else:
            pl.osd_img.clear()
```

6. The main function initializes the display, LCD backlight, `PipeLine` instance, and `PersonDetectionApp` object. In an infinite loop, it captures image frames, performs inference, draws detection results, and displays the output to ensure real-time detection and display of human targets.

```python
if __name__=="__main__":
    display_mode="jd9852"
    # Turn on the screen backlight
    lcd_backlight = Pin(25, Pin.OUT, pull=Pin.PULL_NONE, drive=7)
    lcd_backlight.value(1)
    rgb888p_size = [640, 480]
    # Model path
    kmodel_path="/sdcard/examples/kmodel/person_detect_yolov5n.kmodel"
    # Other parameter settings
    confidence_threshold = 0.2
    nms_threshold = 0.6
    labels = ["person"]
    anchors = [10, 13, 16, 30, 33, 23, 30, 61, 62, 45, 59, 119, 116, 90, 156, 198, 373, 326]

    # Initialize PipeLine
    pl=PipeLine(rgb888p_size=rgb888p_size,display_mode=display_mode)
    pl.create()
    display_size=pl.get_display_size()
    # Initialize custom human detection instance
    person_det=PersonDetectionApp(kmodel_path,model_input_size=[640,640],labels=labels,anchors=anchors,confidence_threshold=confidence_threshold,nms_threshold=nms_threshold,nms_option=False,strides=[8,16,32],rgb888p_size=rgb888p_size,display_size=display_size,debug_mode=0)
    person_det.config_preprocess()
    while True:
        with ScopedTiming("total",1):
            # Get current frame data
            img=pl.get_frame()
            # Infer current frame
            res=person_det.run(img)
            # Draw results to PipeLine's osd image
            person_det.draw_result(pl,res)
            # Display current drawing results
            pl.show_image()
            gc.collect()
    person_det.deinit()
    pl.destroy()

```

### 5.2.3 Human Keypoint Detection

#### 5.2.3.1 Experiment Overview

This experiment is based on the K230 vision module and the YOLOv8 human keypoint model to achieve real-time detection of human keypoints in the camera view. The program captures camera images using the `PipeLine` library and feeds them into the custom `PersonKeyPointApp` class for AI inference. Detected human keypoints are displayed with colored dots and connecting lines.

#### 5.2.3.2 Program Execution and Download

Locate the file **02_person_kp_detect.py** in the folder [02 Source Code](https://drive.google.com/drive/folders/1RoS4DalQ36V649s4uIKuGDcebDTCvKkw?usp=sharing) located in the same directory as this document. For specific download steps, refer to [5.2.1 Program Download](#anther5.2.1).

#### 5.2.3.3 Program Outcome

After running the program, the human body in the camera view is recognized in real time, with colored dots drawn at keypoint positions and body parts connected by colored lines to achieve complete skeleton visualization.

<img class="common_img" src="..\_static\media\chapter_5\section_8\media\image13.png" width="500px" />

#### 5.2.3.4 Program Analysis

1. The program imports libraries including `PipeLine`, `AIBase`, `Ai2d`, `Utils`, as well as the camera and display modules to provide image acquisition, AI inference, preprocessing, and display functions for human keypoint detection.

```python
from libs.PipeLine import PipeLine
from libs.AIBase import AIBase
from libs.AI2D import Ai2d
from libs.Utils import *
import os, sys, ujson, gc, math
from media.media import *
from media.display import Display  # Ensure SDK support
import nncase_runtime as nn
import ulab.numpy as np
import image
import aidemo
from machine import Pin
```

2. The defined `PersonKeyPointApp` class inherits from `AIBase` to encapsulate human keypoint detection logic. The class initializes model path, input size, confidence threshold, NMS parameters, and skeleton information, while creating an `Ai2d` instance to set input and output formats and types.

```python
class PersonKeyPointApp(AIBase):
    def __init__(self,kmodel_path,model_input_size,confidence_threshold=0.2,nms_threshold=0.5,rgb888p_size=[1280,720],display_size=[1920,1080],debug_mode=0):
        super().__init__(kmodel_path,model_input_size,rgb888p_size,debug_mode)
        self.kmodel_path=kmodel_path
        self.model_input_size=model_input_size
        self.confidence_threshold=confidence_threshold
        self.nms_threshold=nms_threshold
        self.rgb888p_size=[ALIGN_UP(rgb888p_size[0],16),rgb888p_size[1]]
        self.display_size=[ALIGN_UP(display_size[0],16),display_size[1]]
        self.debug_mode=debug_mode
        self.SKELETON = [(16, 14),(14, 12),(17, 15),(15, 13),(12, 13),(6,  12),(7,  13),(6,  7),(6,  8),(7,  9),(8,  10),(9,  11),(2,  3),(1,  2),(1,  3),(2,  4),(3,  5),(4,  6),(5,  7)]
        self.LIMB_COLORS = [(255, 51,  153, 255),(255, 51,  153, 255),(255, 51,  153, 255),(255, 51,  153, 255),(255, 255, 51,  255),(255, 255, 51,  255),(255, 255, 51,  255),(255, 255, 128, 0),(255, 255, 128, 0),(255, 255, 128, 0),(255, 255, 128, 0),(255, 255, 128, 0),(255, 0,   255, 0),(255, 0,   255, 0),(255, 0,   255, 0),(255, 0,   255, 0),(255, 0,   255, 0),(255, 0,   255, 0),(255, 0,   255, 0)]
        self.KPS_COLORS = [(255, 0,   255, 0),(255, 0,   255, 0),(255, 0,   255, 0),(255, 0,   255, 0),(255, 0,   255, 0),(255, 255, 128, 0),(255, 255, 128, 0),(255, 255, 128, 0),(255, 255, 128, 0),(255, 255, 128, 0),(255, 255, 128, 0),(255, 51,  153, 255),(255, 51,  153, 255),(255, 51,  153, 255),(255, 51,  153, 255),(255, 51,  153, 255),(255, 51,  153, 255)]
        self.ai2d=Ai2d(debug_mode)
        self.ai2d.set_ai2d_dtype(nn.ai2d_format.NCHW_FMT,nn.ai2d_format.NCHW_FMT,np.uint8, np.uint8)
```

3. The `config_preprocess()` method uses the `Ai2d` library to pad and resize the camera image to the model input size in preparation for inference.

```python
def config_preprocess(self, input_image_size=None):
    with ScopedTiming("set preprocess config", self.debug_mode > 0):
        ai2d_input_size = input_image_size if input_image_size else self.rgb888p_size
        top, bottom, left, right, _ = center_pad_param(self.rgb888p_size, self.model_input_size)
        self.ai2d.pad([0, 0, 0, 0, top, bottom, left, right], 0, [0, 0, 0])
        self.ai2d.resize(nn.interp_method.tf_bilinear, nn.interp_mode.half_pixel)
        self.ai2d.build([1, 3, ai2d_input_size[1], ai2d_input_size[0]],
                        [1, 3, self.model_input_size[1], self.model_input_size[0]])
```

4. The `preprocess()` method converts the input `numpy` image to the Tensor format defined by nncase to facilitate model inference.

```python
def preprocess(self, input_np):
    with ScopedTiming("preprocess", self.debug_mode > 0):
        return [nn.from_numpy(input_np)]
```

5. The `postprocess()` method calls the `person_kp_postprocess` interface of the `aidemo` library to perform keypoint decoding, confidence screening, and NMS processing on the model output to obtain the final human keypoint coordinates and confidences.

```python
def postprocess(self, results):
    with ScopedTiming("postprocess", self.debug_mode > 0):
        results = aidemo.person_kp_postprocess(
            results[0], [self.rgb888p_size[1], self.rgb888p_size[0]],
            self.model_input_size,
            self.confidence_threshold,
            self.nms_threshold)
        return results
```

6. The `draw_result()` method draws the detected keypoints onto the OSD image of the PipeLine, including dots representing keypoints and skeleton connections representing the linkage of body parts. It also scales coordinates based on the display size, filters out low-confidence points, and achieves skeleton visualization.

```python
def draw_result(self, pl, res):
    with ScopedTiming("display_draw", self.debug_mode > 0):
        pl.osd_img.clear()
        if res[0]:
            kpses = res[1]
            for i in range(len(res[0])):
                # Draw keypoints
                for k in range(17 + 2):
                    if k < 17:
                        kps_x, kps_y, kps_s = round(kpses[i][k][0]), round(kpses[i][k][1]), kpses[i][k][2]
                        kps_x1 = int(float(kps_x) * self.display_size[0] // self.rgb888p_size[0])
                        kps_y1 = int(float(kps_y) * self.display_size[1] // self.rgb888p_size[1])
                        if kps_s > 0:
                            pl.osd_img.draw_circle(kps_x1, kps_y1, 2, self.KPS_COLORS[k], 2)
                    # Draw skeleton connections
                    if k < len(self.SKELETON):
                        ske = self.SKELETON[k]
                        pos1_x, pos1_y = round(kpses[i][ske[0] - 1][0]), round(kpses[i][ske[0] - 1][1])
                        pos1_x_ = int(float(pos1_x) * self.display_size[0] // self.rgb888p_size[0])
                        pos1_y_ = int(float(pos1_y) * self.display_size[1] // self.rgb888p_size[1])

                        pos2_x, pos2_y = round(kpses[i][ske[1] - 1][0]), round(kpses[i][ske[1] - 1][1])
                        pos2_x_ = int(float(pos2_x) * self.display_size[0] // self.rgb888p_size[0])
                        pos2_y_ = int(float(pos2_y) * self.display_size[1] // self.rgb888p_size[1])

                        pos1_s, pos2_s = kpses[i][ske[0] - 1][2], kpses[i][ske[1] - 1][2]
                        if pos1_s > 0.0 and pos2_s > 0.0:
                            pl.osd_img.draw_line(pos1_x_, pos1_y_, pos2_x_, pos2_y_, self.LIMB_COLORS[k], 2)
                gc.collect()
```

7. The main function initializes the LCD display, the `PipeLine` instance, and the `PersonKeyPointApp` object. In an infinite loop, it captures image frames, performs keypoint inference, draws the skeleton, and displays the result, ensuring real-time detection and visualization of human keypoints.

```python
if __name__ == "__main__":
    display_mode="jd9852"
    # Turn on the screen backlight
    lcd_backlight = Pin(25, Pin.OUT, pull=Pin.PULL_NONE, drive=7)
    lcd_backlight.value(1)
    rgb888p_size = [320, 320]
    kmodel_path = "/sdcard/examples/kmodel/yolov8n-pose.kmodel"
    confidence_threshold = 0.2
    nms_threshold = 0.5

    pl = PipeLine(rgb888p_size=rgb888p_size, display_mode=display_mode)
    pl.create()
    display_size = pl.get_display_size()

    person_kp = PersonKeyPointApp(
        kmodel_path,
        model_input_size=[320, 320],
        confidence_threshold=confidence_threshold,
        nms_threshold=nms_threshold,
        rgb888p_size=rgb888p_size,
        display_size=display_size,
        debug_mode=0
    )
    person_kp.config_preprocess()

    try:
        while True:
            with ScopedTiming("total", 1):
                img = pl.get_frame()
                res = person_kp.run(img)
                person_kp.draw_result(pl, res)
                pl.show_image()
                gc.collect()
    except KeyboardInterrupt:
        print("User interrupted the program.")
    finally:
        person_kp.deinit()
        pl.destroy()
```

### 5.2.4 Fall Detection

#### 5.2.4.1 Experiment Overview

This experiment is based on the K230 vision module and the YOLOv5 human falldown detection model to achieve real-time detection of human fall status in the camera view. The program obtains camera images through the `PipeLine` library, sends them to the custom `FallDetectionApp` class for AI inference, and displays the detected human body with colored bounding boxes and text annotations on LCD, HDMI, or IDE virtual display, enabling visualization of fall and non-fall states.

#### 5.2.4.2 Program Execution and Download

Locate the file **03_falldown_detection.py** in the folder [02 Source Code](https://drive.google.com/drive/folders/1RoS4DalQ36V649s4uIKuGDcebDTCvKkw?usp=sharing) located in the same directory as this document. For specific download steps, refer to [5.2.1 Program Download](#anther5.2.1).

#### 5.2.4.3 Program Outcome

After the program runs, human body states in the camera view are recognized in real time. The "Fall" state and "NoFall" state are marked with bounding boxes and text in different colors, accurately reflecting whether the person has fallen.

<img class="common_img" src="..\_static\media\chapter_5\section_9\media\image13.png" width="500px"  />

#### 5.2.4.4 Program Analysis

1. The program imports libraries such as **PipeLine**, **AIBase**, **Ai2d**, **Utils**,  **aicube**  and **Display** modules to provide camera image acquisition, AI inference, image preprocessing, display, and resource management functions.

```python
from libs.PipeLine import PipeLine
from libs.AIBase import AIBase
from libs.AI2D import Ai2d
from libs.Utils import *
import os, sys, ujson, gc, math
from media.media import *
from media.display import Display   # Ensure SDK support
import nncase_runtime as nn
import ulab.numpy as np
import image
import aicube
import aidemo
from machine import Pin
```

2. Inherited from `AIBase`, the `FallDetectionApp` class is defined to encapsulate the fall detection model logic. It initializes the model path, input size, labels, anchors, confidence threshold, NMS parameters, display size, and the `Ai2d` instance for preprocessing.

```python
class FallDetectionApp(AIBase):
    def __init__(self, kmodel_path, model_input_size, labels, anchors,
                 confidence_threshold=0.2, nms_threshold=0.5, nms_option=False,
                 strides=[8,16,32], rgb888p_size=[224,224], display_size=[1920,1080],
                 debug_mode=0):
        super().__init__(kmodel_path, model_input_size, rgb888p_size, debug_mode)
        self.kmodel_path = kmodel_path
        self.model_input_size = model_input_size
        self.labels = labels
        self.anchors = anchors
        self.strides = strides
        self.confidence_threshold = confidence_threshold
        self.nms_threshold = nms_threshold
        self.nms_option = nms_option
        self.rgb888p_size = [ALIGN_UP(rgb888p_size[0], 16), rgb888p_size[1]]
        self.display_size = [ALIGN_UP(display_size[0], 16), display_size[1]]
        self.debug_mode = debug_mode
        self.color = [(255,0, 0, 255), (255,0, 255, 0), (255,255,0, 0), (255,255,0, 255)]
        self.ai2d = Ai2d(debug_mode)
        self.ai2d.set_ai2d_dtype(nn.ai2d_format.NCHW_FMT,
                                 nn.ai2d_format.NCHW_FMT, np.uint8, np.uint8)
```

3. The `config_preprocess()` method uses the `Ai2d` library to pad and resize the input image, adjusting the camera image to the model input size for AI inference preparation.

```python
def config_preprocess(self, input_image_size=None):
    with ScopedTiming("set preprocess config", self.debug_mode > 0):
        ai2d_input_size = input_image_size if input_image_size else self.rgb888p_size
        top, bottom, left, right, _ = center_pad_param(self.rgb888p_size, self.model_input_size)
        self.ai2d.pad([0, 0, 0, 0, top, bottom, left, right], 0, [0,0,0])
        self.ai2d.resize(nn.interp_method.tf_bilinear, nn.interp_mode.half_pixel)
        self.ai2d.build([1,3, ai2d_input_size[1], ai2d_input_size[0]],
                        [1,3,self.model_input_size[1], self.model_input_size[0]])
```

4. The `postprocess()` method calls the `anchorbasedet_post_process` interface of the `aicube` library to decode the model output, perform confidence filtering and NMS processing, and obtain fall detection results.

```python
def postprocess(self, results):
    with ScopedTiming("postprocess", self.debug_mode > 0):
        dets = aicube.anchorbasedet_post_process(
            results[0], results[1], results[2],
            self.model_input_size, self.rgb888p_size,
            self.strides, len(self.labels),
            self.confidence_threshold, self.nms_threshold,
            self.anchors, self.nms_option)
        return dets
```

5. The `draw_result()` method draws detection results onto the OSD image of the PipeLine, uses rectangular boxes to mark the fall state, and displays text labels and confidence.

```python
def draw_result(self, pl, dets):
    with ScopedTiming("display_draw", self.debug_mode > 0):
        if dets:
            pl.osd_img.clear()
            for det_box in dets:
                x1, y1, x2, y2 = det_box[2], det_box[3], det_box[4], det_box[5]
                w = (x2 - x1) * self.display_size[0] // self.rgb888p_size[0]
                h = (y2 - y1) * self.display_size[1] // self.rgb888p_size[1]
                x1 = int(x1 * self.display_size[0] // self.rgb888p_size[0])
                y1 = int(y1 * self.display_size[1] // self.rgb888p_size[1])
                x2 = int(x2 * self.display_size[0] // self.rgb888p_size[0])
                y2 = int(y2 * self.display_size[1] // self.rgb888p_size[1])
                pl.osd_img.draw_rectangle(x1, y1, int(w), int(h), color=self.color[det_box[0]], thickness=1)
                pl.osd_img.draw_string_advanced(x1, y1-25, 16,
                                            	" " + self.labels[det_box[0]] + " " + str(round(det_box[1], 2)),
                                               color=self.color[det_box[0]])
        else:
            pl.osd_img.clear()
```

6. The main function initializes the display, `PipeLine` instance, and `FallDetectionApp` object. Then the program uses a loop to acquire image frames, perform fall detection inference, draw and display detection results, ensuring real-time fall detection. The program finally releases resources upon interruption.

```python
if __name__ == "__main__":
    display_mode="jd9852"
    # Turn on the screen backlight
    lcd_backlight = Pin(25, Pin.OUT, pull=Pin.PULL_NONE, drive=7)
    lcd_backlight.value(1)
    rgb888p_size = [320, 240]
    kmodel_path = "/sdcard/examples/kmodel/yolov5n-falldown.kmodel"
    confidence_threshold = 0.3
    nms_threshold = 0.45
    labels = ["Fall", "NoFall"]
    anchors = [10, 13, 16, 30, 33, 23, 30, 61, 62, 45, 59, 119, 116, 90, 156, 198, 373, 326]

    pl = PipeLine(rgb888p_size=rgb888p_size, display_mode=display_mode)
    pl.create()
    display_size = pl.get_display_size()

    fall_det = FallDetectionApp(
        kmodel_path,
        model_input_size=[640,640],
        labels=labels,
        anchors=anchors,
        confidence_threshold=confidence_threshold,
        nms_threshold=nms_threshold,
        nms_option=False,
        strides=[8,16,32],
        rgb888p_size=rgb888p_size,
        display_size=display_size,
        debug_mode=0
    )
    fall_det.config_preprocess()

    try:
        while True:
            with ScopedTiming("total",1):
                img = pl.get_frame()
                res = fall_det.run(img)
                fall_det.draw_result(pl, res)
                pl.show_image()
                gc.collect()
    except KeyboardInterrupt:
        print("User interrupted the program.")
    finally:
        fall_det.deinit()
        pl.destroy()

```



## 5.3 Hand Recognition


<p id ="anther5.3.1"></p>

### 5.3.1 Program Download (Must Read)

#### 5.3.1.1 Preparation

* **Module Connection**

1) Use a Type-C cable to connect the WonderMK vision module to the PC as shown below.

<img class="common_img" src="..\_static\media\chapter_2\section_1\media\image1.png" width="500px"  />

2) Double-click to open CanMV IDE K230.

<img class="common_img" src="..\_static\media\chapter_2\section_1\media\image3.png"  />

3) Click the connection button in the bottom-left corner.

<img class="common_img" src="..\_static\media\chapter_2\section_1\media\image4.png"  />

4) After successful connection, the icon as shown below will appear in the lower left corner of the CanMV IDE software.

<img class="common_img" src="..\_static\media\chapter_2\section_1\media\image5.png"  />

5) If connection exceeds 10 seconds, it is a connection failure. Click the cancel button to display the following pop-up window. Click **OK**. Recheck the connection.

<img class="common_img" src="..\_static\media\chapter_2\section_1\media\image6.png"  />

#### 5.3.1.2 Program Execution and Download

The WonderMK vision module program supports two operating modes: online operation and offline operation. The following uses the script **FPIOA.py** as an example.

**Online operation**:
After connection, drag the script to the code editing area of CanMV IDE K230. Then click the run button <img   src="..\_static\media\chapter_2\section_1\media\image7.png"   class="inline-icon" />  at the bottom left corner to execute the program online, as shown in the figure below.

> [!Note]
>
> **If the above program runs, the program will be lost after disconnection or shutdown and will not be saved to the vision module.**

<img class="common_img" src="..\_static\media\chapter_2\section_1\media\image8.png"  />

**Offline operation**:

1. After connecting, drag the script to the CanMV IDE K230 code editing area. Click **Tools** on the toolbar and select **Save open script to CanMV Board (as main.py)** as shown below.

<img class="common_img" src="..\_static\media\chapter_2\section_1\media\image9.png"  />

2. Then click **Yes**.

<img class="common_img" src="..\_static\media\chapter_2\section_1\media\image10.png"  />

3. After successful writing, a prompt appears. Click **OK**. This saves the MicroPython file to the WonderMK vision module.

<img class="common_img" src="..\_static\media\chapter_2\section_1\media\image11.png"  />

With this download method, the WonderMK vision module will run the MicroPython file after power-on, enabling offline operation without connection.

### 5.3.2 Hand Recognition

#### 5.3.2.1 Experiment Overview

This section implements automatic detection of hand targets in the image through real-time camera image acquisition and AI inference. The program performs image preprocessing using AI2D, outputs detection results with anchor-based post-processing algorithms, and displays detection boxes with confidence information in real time via HDMI, LCD, or IDE virtual display.

#### 5.3.2.2 Program Execution and Download

Locate the file **01_hand_detection.py** in the [02 Source Code](https://drive.google.com/drive/folders/1I0IsuviYXHj2OUzhsEAdUMpgHTTltCOw?usp=sharing) folder in the same directory as this document. For detailed download steps, see [5.3.1 Program Download](#anther5.3.1).

#### 5.3.2.3 Program Outcome

After the program starts, the system stably obtains camera images and performs real-time inference. When a hand target appears in the frame, a colored rectangular box is drawn on the display to mark the hand position, along with the class label and detection confidence.

<img class="common_img" src="..\_static\media\chapter_5\section_10\media\image13.png" width="300px" />

#### 5.3.2.4 Program Analysis

1. This code segment performs the import of required modules and the initialization of the runtime environment. These modules include functional modules for AI inference, image processing, display driver, and hardware pin control to provide foundational support for subsequent program execution.

```python
from libs.PipeLine import PipeLine
from libs.AIBase import AIBase
from libs.AI2D import Ai2d
from libs.Utils import *
import os, sys, ujson, gc, math
from media.media import *
from media.display import Display
import nncase_runtime as nn
import ulab.numpy as np
import image
import aicube
from machine import Pin
```

2. This function initializes the `JD9852` display device based on the LCD display mode, sets the display resolution, and outputs initialization information.

```python
def init_display(width, height):
    Display.init(Display.JD9852, width=320, height=240,to_ide=True)
    print("Initialize LCD display, default resolution: 320x240")
```

3. This function releases display resources at the end of the program to prevent the display device from being occupied and ensure system resources are properly reclaimed.

```python
def deinit_display():
    Display.deinit()
    print("Release display resources")
```

4. This code defines the hand detection application class `HandDetectionApp` which inherits from `AIBase`. Core parameters such as the model path, input size, labels, anchor box parameters and AI2D data type are configured during initialization.

```python
class HandDetectionApp(AIBase):
    def __init__(self, kmodel_path, model_input_size, labels, anchors,
                 confidence_threshold=0.2, nms_threshold=0.5, nms_option=False,
                 strides=[8,16,32], rgb888p_size=[224,224], display_size=[1920,1080],
                 debug_mode=0):
        super().__init__(kmodel_path, model_input_size, rgb888p_size, debug_mode)
        self.kmodel_path = kmodel_path
        self.model_input_size = model_input_size
        self.labels = labels
        self.anchors = anchors
        self.strides = strides
        self.confidence_threshold = confidence_threshold
        self.nms_threshold = nms_threshold
        self.nms_option = nms_option
        self.rgb888p_size = [ALIGN_UP(rgb888p_size[0], 16), rgb888p_size[1]]
        self.display_size = [ALIGN_UP(display_size[0], 16), display_size[1]]
        self.debug_mode = debug_mode
        self.ai2d = Ai2d(debug_mode)
        self.ai2d.set_ai2d_dtype(nn.ai2d_format.NCHW_FMT,
                                 nn.ai2d_format.NCHW_FMT, np.uint8, np.uint8)
```

5. This function configures the image preprocessing flow before model inference. It converts the camera input image to the required input size format of the model through center padding and bilinear interpolation scaling.

```python
    def config_preprocess(self, input_image_size=None):
        with ScopedTiming("set preprocess config", self.debug_mode > 0):
            ai2d_input_size = input_image_size if input_image_size else self.rgb888p_size
            top, bottom, left, right, _ = center_pad_param(self.rgb888p_size, self.model_input_size)
            self.ai2d.pad([0, 0, 0, 0, top, bottom, left, right], 0, [0, 0, 0])
            self.ai2d.resize(nn.interp_method.tf_bilinear, nn.interp_mode.half_pixel)
            self.ai2d.build([1,3,ai2d_input_size[1],ai2d_input_size[0]],
                            [1,3,self.model_input_size[1],self.model_input_size[0]])
```

6. This function performs post-processing on model output results. It calls `aicube.anchorbasedet_post_process` to complete anchor-based bounding box parsing, confidence filtering, and non-maximum suppression to obtain the final detection results.

```python
    def postprocess(self, results):
        with ScopedTiming("postprocess", self.debug_mode > 0):
            dets = aicube.anchorbasedet_post_process(
                results[0], results[1], results[2], self.model_input_size,
                self.rgb888p_size, self.strides, len(self.labels),
                self.confidence_threshold, self.nms_threshold, self.anchors,
                self.nms_option)
            return dets
```

7. This function is used to draw detection results onto the screen display layer. It maps the detection box coordinate proportions to the display resolution and draws rectangles along with the corresponding class and confidence information.

```python
    def draw_result(self, pl, dets):
        with ScopedTiming("display_draw", self.debug_mode > 0):
            if dets:
                pl.osd_img.clear()
                for det_box in dets:
                    x1, y1, x2, y2 = det_box[2], det_box[3], det_box[4], det_box[5]
                    w = float(x2 - x1) * self.display_size[0] // self.rgb888p_size[0]
                    h = float(y2 - y1) * self.display_size[1] // self.rgb888p_size[1]
                    x1 = int(x1 * self.display_size[0] // self.rgb888p_size[0])
                    y1 = int(y1 * self.display_size[1] // self.rgb888p_size[1])
                    x2 = int(x2 * self.display_size[0] // self.rgb888p_size[0])
                    y2 = int(y2 * self.display_size[1] // self.rgb888p_size[1])
                    if (h < (0.1 * self.display_size[0])):
                        continue
                    if (w < (0.25 * self.display_size[0]) and ((x1 < (0.03 * self.display_size[0])) or (x2 > (0.97 * self.display_size[0])))):
                        continue
                    if (w < (0.15 * self.display_size[0]) and ((x1 < (0.01 * self.display_size[0])) or (x2 > (0.99 * self.display_size[0])))):
                        continue
                    pl.osd_img.draw_rectangle(x1, y1, int(w), int(h), color=(255, 0, 255, 0), thickness=2)
                    pl.osd_img.draw_string_advanced(x1, y1-50, 32,
                                                   " " + self.labels[det_box[0]] + " " + str(round(det_box[1], 2)),
                                                   color=(255, 0, 255, 0))
            else:
                pl.osd_img.clear()
```

8. This code serves as the main entry point of the program. It sets the resolution based on the display mode, initializes the display and pipeline objects, creates a hand detection instance, and completes model loading and preprocessing configuration.

```python
if __name__=="__main__":
    display_mode = "jd9852"
    display_size = [320, 240]
    rgb888p_size = [1920, 1080]

    kmodel_path = "/sdcard/examples/kmodel/hand_det.kmodel"
    confidence_threshold = 0.2
    nms_threshold = 0.5
    labels = ["hand"]
    anchors = [26,27, 53,52, 75,71, 80,99, 106,82, 99,134, 140,113, 161,172, 245,276]

    lcd_backlight = Pin(25, Pin.OUT, drive=7)
    lcd_backlight.value(1)

    init_display(width=display_size[0], height=display_size[1])

    pl = PipeLine(rgb888p_size=rgb888p_size, display_mode=display_mode)
    pl.create()
    display_size = pl.get_display_size()

    hand_det = HandDetectionApp(
        kmodel_path,
        model_input_size=[512,512],
        labels=labels,
        anchors=anchors,
        confidence_threshold=confidence_threshold,
        nms_threshold=nms_threshold,
        nms_option=False,
        strides=[8,16,32],
        rgb888p_size=rgb888p_size,
        display_size=display_size,
        debug_mode=0
    )
    hand_det.config_preprocess()
```

9. This code block implements the main loop logic by continuously capturing camera images, performing model inference, drawing and displaying detection results. Finally, the program releases resources upon program exit to ensure stable system operation.

```python
    try:
        while True:
            with ScopedTiming("total", 1):
                img = pl.get_frame()
                res = hand_det.run(img)
                hand_det.draw_result(pl, res)
                pl.show_image()
                gc.collect()
    except KeyboardInterrupt:
        print("User interrupted program")
    finally:
        hand_det.deinit()
        pl.destroy()
        deinit_display()
```



### 5.3.3 Hand Keypoint Detection

#### 5.3.3.1 Experiment Overview

This section implements real-time hand detection and hand keypoint recognition. A camera real-time image frame is obtained through the Pipeline. The anchor detection model is first used to locate the hand area. The detected hand area is then cropped and preprocessed with scaling before being input into the keypoint detection model for hand joint coordinate extraction. Finally, the detection bounding box and keypoint connections are drawn on the display interface, achieving on-device real-time hand keypoint visualization detection.

#### 5.3.3.2 Program Execution and Download

Find the file **02_hand_keypoint_detection.py** in the [02 Source Code](https://drive.google.com/drive/folders/1I0IsuviYXHj2OUzhsEAdUMpgHTTltCOw?usp=sharing) folder located in the same directory as this document. For specific download steps, refer to [5.3.1 Program Download](#anther5.3.1).

#### 5.3.3.3 Program Outcome

After the program is uploaded successfully, the camera detects the hand area in the image in real time and filters out hand frames that are too small or invalid at the edges. Then it accurately identifies keypoint coordinates for each hand, marks the hand area with a rectangle on the display interface, and connects key points of the hand joints with lines in different colors.

<img class="common_img" src="..\_static\media\chapter_5\section_11\media\image13.png"  width="500px"/>

#### 5.3.3.4 Program Analysis

1. This program first imports relevant modules for AI inference, image processing, display control, and hardware interfaces to build a complete vision inference and display pipeline. Among these modules, `PipeLine` is responsible for image acquisition and display channel management, `AIBase` and `Ai2d` are used for model inference and preprocessing, and `aicube` provides post-processing capabilities.

```python
from libs.PipeLine import PipeLine
from libs.AIBase import AIBase
from libs.AI2D import Ai2d
from libs.Utils import *
import os, sys, ujson, gc, math
from media.media import *
from media.display import Display
import nncase_runtime as nn
import ulab.numpy as np
import image
import aicube
from machine import Pin
```

2. The `init_display()` function initializes the `JD9852` display device based on the LCD display mode, sets the display resolution, and outputs initialization information.

```python
def init_display(select_display):
    width, height = 320, 240
    Display.init(Display.JD9852, width=320, height=240,to_ide=True)
```

3. The `deinit_display()` function is used to release display resources when the program terminates, preventing device occupancy and memory leaks.

```python
def deinit_display():
    Display.deinit()
    print("Release display resources")
```

4. The `HandDetApp` class is used to implement the hand object detection task. It inherits from `AIBase` and configures the model path, threshold, anchor box, step size, and AI2D data format during initialization.

```python
class HandDetApp(AIBase):
    def __init__(self,kmodel_path,labels,model_input_size,anchors,
                 confidence_threshold=0.2,nms_threshold=0.5,nms_option=False,
                 strides=[8,16,32],rgb888p_size=[1920,1080],display_size=[1920,1080],debug_mode=0):
        super().__init__(kmodel_path,model_input_size,rgb888p_size,debug_mode)
        self.kmodel_path = kmodel_path
        self.labels = labels
        self.model_input_size = model_input_size
        self.confidence_threshold = confidence_threshold
        self.nms_threshold = nms_threshold
        self.anchors = anchors
        self.strides = strides
        self.nms_option = nms_option
        self.rgb888p_size = [ALIGN_UP(rgb888p_size[0],16), rgb888p_size[1]]
        self.display_size = [ALIGN_UP(display_size[0],16), display_size[1]]
        self.debug_mode = debug_mode
        self.ai2d = Ai2d(debug_mode)
        self.ai2d.set_ai2d_dtype(nn.ai2d_format.NCHW_FMT,
                                 nn.ai2d_format.NCHW_FMT, np.uint8, np.uint8)
```

5. The `config_preprocess()` function configures the preprocessing pipeline for the hand detection model, primarily completing image centering padding, size scaling, and construction of the AI2D computation graph.

```python
    def config_preprocess(self,input_image_size=None):
        with ScopedTiming("set preprocess config", self.debug_mode > 0):
            ai2d_input_size = input_image_size if input_image_size else self.rgb888p_size
            top, bottom, left, right, _ = center_pad_param(self.rgb888p_size, self.model_input_size)
            self.ai2d.pad([0, 0, 0, 0, top, bottom, left, right], 0, [114, 114, 114])
            self.ai2d.resize(nn.interp_method.tf_bilinear, nn.interp_mode.half_pixel)
            self.ai2d.build([1,3, ai2d_input_size[1], ai2d_input_size[0]],
                            [1,3, self.model_input_size[1], self.model_input_size[0]])
```

6. The `postprocess()` function calls  `aicube.anchorbasedet_post_process`  to complete detection result decoding, confidence screening, and NMS processing to output the final hand detection box.

```python
    def postprocess(self,results):
        with ScopedTiming("postprocess", self.debug_mode > 0):
            dets = aicube.anchorbasedet_post_process(
                results[0], results[1], results[2], self.model_input_size,
                self.rgb888p_size, self.strides, len(self.labels),
                self.confidence_threshold, self.nms_threshold, self.anchors,
                self.nms_option)
            return dets
```

7. The `HandKPDetApp` class implements hand keypoint detection by cropping the detection box region and feeding it into the keypoint model to infer 21 hand keypoints.

```python
class HandKPDetApp(AIBase):
    def __init__(self,kmodel_path,model_input_size,rgb888p_size=[1920,1080],display_size=[1920,1080],debug_mode=0):
        super().__init__(kmodel_path,model_input_size,rgb888p_size,debug_mode)
        self.kmodel_path = kmodel_path
        self.model_input_size = model_input_size
        self.rgb888p_size = [ALIGN_UP(rgb888p_size[0],16), rgb888p_size[1]]
        self.display_size = [ALIGN_UP(display_size[0],16), display_size[1]]
        self.crop_params = []
        self.debug_mode = debug_mode
        self.ai2d = Ai2d(debug_mode)
        self.ai2d.set_ai2d_dtype(nn.ai2d_format.NCHW_FMT,
                                 nn.ai2d_format.NCHW_FMT, np.uint8, np.uint8)
```

8.  As the overall task scheduling module, `HandKeyPointDet` class chains hand detection with keypoint detection to achieve hand detection, keypoint inference, and result integration in a single frame image.

```python
class HandKeyPointDet:
    def __init__(self, hand_det_kmodel, hand_kp_kmodel,
                 det_input_size, kp_input_size, labels, anchors,
                 confidence_threshold=0.25, nms_threshold=0.3, nms_option=False,
                 strides=[8,16,32], rgb888p_size=[1280,720], display_size=[1920,1080],
                 debug_mode=0):
        self.hand_det_kmodel = hand_det_kmodel
        self.hand_kp_kmodel = hand_kp_kmodel
        self.det_input_size = det_input_size
        self.kp_input_size = kp_input_size
        self.labels = labels
        self.anchors = anchors
        self.confidence_threshold = confidence_threshold
        self.nms_threshold = nms_threshold
        self.nms_option = nms_option
        self.strides = strides
        self.rgb888p_size = [ALIGN_UP(rgb888p_size[0],16), rgb888p_size[1]]
        self.display_size = [ALIGN_UP(display_size[0],16), display_size[1]]
        self.debug_mode = debug_mode
        self.hand_det = HandDetApp(self.hand_det_kmodel, self.labels,
                                  model_input_size=self.det_input_size, anchors=self.anchors,
                                  confidence_threshold=self.confidence_threshold, nms_threshold=self.nms_threshold,
                                  nms_option=self.nms_option, strides=self.strides,
                                  rgb888p_size=self.rgb888p_size, display_size=self.display_size, debug_mode=0)
        self.hand_kp = HandKPDetApp(self.hand_kp_kmodel,
                                    model_input_size=self.kp_input_size,
                                    rgb888p_size=self.rgb888p_size,
                                    display_size=self.display_size)
        self.hand_det.config_preprocess()
```

9. The main function completes display mode selection, model path configuration, hardware initialization, and main loop logic. It continuously captures images, performs inference, and displays detection and keypoint results in real time, forming a complete experimental running process.

```python
if __name__=="__main__":
    display_mode = "jd9852"
    display_size = [320, 240]
    rgb888p_size = [1920, 1080]

    hand_det_kmodel_path = "/sdcard/examples/kmodel/hand_det.kmodel"
    hand_kp_kmodel_path = "/sdcard/examples/kmodel/handkp_det.kmodel"
    anchors = [26,27, 53,52, 75,71, 80,99, 106,82, 99,134, 140,113, 161,172, 245,276]
    hand_det_input_size = [512,512]
    hand_kp_input_size = [256,256]
    confidence_threshold = 0.2
    nms_threshold = 0.5
    labels = ["hand"]

    lcd_backlight = Pin(25, Pin.OUT, drive=7)
    lcd_backlight.value(1)

    init_display(width=display_size[0], height=display_size[1])

    pl = PipeLine(rgb888p_size=rgb888p_size, display_mode=display_mode)
    pl.create()
    display_size = pl.get_display_size()

    hkd = HandKeyPointDet(hand_det_kmodel_path, hand_kp_kmodel_path,
                         det_input_size=hand_det_input_size, kp_input_size=hand_kp_input_size,
                         labels=labels, anchors=anchors,
                         confidence_threshold=confidence_threshold, nms_threshold=nms_threshold,
                         nms_option=False, strides=[8,16,32],
                         rgb888p_size=rgb888p_size, display_size=display_size)

    try:
        while True:
            with ScopedTiming("total", 1):
                img = pl.get_frame()
                det_boxes, hand_res = hkd.run(img)
                hkd.draw_result(pl, det_boxes, hand_res)
                pl.show_image()
                gc.collect()
    except KeyboardInterrupt:
        print("User interrupted program")
    finally:
        hkd.hand_det.deinit()
        hkd.hand_kp.deinit()
        pl.destroy()
        deinit_display()
```



### 5.3.4 Hand Keypoint Classification

#### 5.3.4.1 Experiment Overview

This section presents the hand keypoint classification function of the K230 development board via programming.

#### 5.3.4.2 Program Execution and Download

Locate the file **03_hand_keypoint_class.py** in the [02 Source Code](https://drive.google.com/drive/folders/1I0IsuviYXHj2OUzhsEAdUMpgHTTltCOw?usp=sharing) folder located in the same directory as this document. For specific download steps, refer to [5.3.1 Program Download](#anther5.3.1).

#### 5.3.4.3 Program Outcome

In the transmitted image, the program recognizes the hand and hand joints captured by the camera and infers the corresponding hand gesture.

<img class="common_img" src="..\_static\media\chapter_5\section_12\media\image13.png" width="400px" />

#### 5.3.4.4 Program Analysis

1. The program first imports the inference framework, AI2D preprocessing module, image display module, and hardware control libraries to provide basic support for subsequent image acquisition, model inference, and result display.

```python
from libs.PipeLine import PipeLine
from libs.AIBase import AIBase
from libs.AI2D import Ai2d
from libs.Utils import *
import os, sys, ujson, gc, math
from media.media import *
from media.display import Display  # Ensure SDK support
import nncase_runtime as nn
import ulab.numpy as np
import image
import aicube
from machine import Pin
```

2.  The `init_display()` function initializes the `JD9852` display device based on the LCD display mode, sets the display resolution, and outputs initialization information.

```python
def init_display(width, height):
    Display.init(Display.JD9852, width=320, height=240,to_ide=True)
    print("Initialize LCD display, default resolution: 320x240")
```

3. The `deinit_display()` function is used to release display resources at the end of the program, ensuring hardware state recovery and avoiding resource occupation.

```python
def deinit_display():
    Display.deinit()
    # Release display resources
    print("Release display resources")
```

4. Inheriting from `AIBase`, `HandDetApp` class implements hand object detection function. The class completes configuration of model parameters, anchor boxes, thresholds, and AI2D data format during initialization.

```python
class HandDetApp(AIBase):
    def __init__(self,kmodel_path,labels,model_input_size,anchors,
                 confidence_threshold=0.2,nms_threshold=0.5,nms_option=False,
                 strides=[8,16,32],rgb888p_size=[1920,1080],display_size=[1920,1080],
                 debug_mode=0):
        super().__init__(kmodel_path,model_input_size,rgb888p_size,debug_mode)
        self.kmodel_path = kmodel_path
        self.labels = labels
        self.model_input_size = model_input_size
        self.confidence_threshold = confidence_threshold
        self.nms_threshold = nms_threshold
        self.anchors = anchors
        self.strides = strides
        self.nms_option = nms_option
        self.rgb888p_size = [ALIGN_UP(rgb888p_size[0],16), rgb888p_size[1]]
        self.display_size = [ALIGN_UP(display_size[0],16), display_size[1]]
        self.debug_mode = debug_mode
        self.ai2d = Ai2d(debug_mode)
        self.ai2d.set_ai2d_dtype(nn.ai2d_format.NCHW_FMT,
                                 nn.ai2d_format.NCHW_FMT, np.uint8, np.uint8)
```

5. The `config_preprocess()` method configures the preprocessing pipeline for the hand detection model, mainly completing image centering and padding, size scaling, and AI2D operation graph construction.

```python
    def config_preprocess(self,input_image_size=None):
        with ScopedTiming("set preprocess config", self.debug_mode > 0):
            ai2d_input_size = input_image_size if input_image_size else self.rgb888p_size
            top, bottom, left, right, _ = center_pad_param(self.rgb888p_size, self.model_input_size)
            self.ai2d.pad([0,0,0,0,top,bottom,left,right], 0, [114,114,114])
            self.ai2d.resize(nn.interp_method.tf_bilinear, nn.interp_mode.half_pixel)
            self.ai2d.build([1,3, ai2d_input_size[1], ai2d_input_size[0]],
                            [1,3, self.model_input_size[1], self.model_input_size[0]])
```

6. The `postprocess()` method calls `aicube.anchorbasedet_post_process` to decode, filter and perform NMS on model outputs, yielding the final hand detection bounding boxes.

```python
    def postprocess(self,results):
        with ScopedTiming("postprocess", self.debug_mode > 0):
            dets = aicube.anchorbasedet_post_process(
                results[0], results[1], results[2], self.model_input_size,
                self.rgb888p_size, self.strides, len(self.labels),
                self.confidence_threshold, self.nms_threshold, self.anchors,
                self.nms_option)
            return dets
```

7. The `HandKPClassApp` class is used for hand keypoint inference and gesture classification. It crops the hand region based on the detection box and completes keypoint prediction.

```python
class HandKPClassApp(AIBase):
    def __init__(self,kmodel_path,model_input_size,
                 rgb888p_size=[1920,1080], display_size=[1920,1080], debug_mode=0):
        super().__init__(kmodel_path,model_input_size,rgb888p_size,debug_mode)
        self.kmodel_path = kmodel_path
        self.model_input_size = model_input_size
        self.rgb888p_size = [ALIGN_UP(rgb888p_size[0],16), rgb888p_size[1]]
        self.display_size = [ALIGN_UP(display_size[0],16), display_size[1]]
        self.crop_params = []
        self.debug_mode = debug_mode
        self.ai2d = Ai2d(debug_mode)
        self.ai2d.set_ai2d_dtype(nn.ai2d_format.NCHW_FMT,
                                 nn.ai2d_format.NCHW_FMT, np.uint8, np.uint8)
```

8. The `config_preprocess()` method calculates the cropping region based on the detected hand bounding box and constructs the preprocessing pipeline of the keypoint model.

```python
    def config_preprocess(self,det,input_image_size=None):
        with ScopedTiming("set preprocess config", self.debug_mode > 0):
            ai2d_input_size = input_image_size if input_image_size else self.rgb888p_size
            self.crop_params = self.get_crop_param(det)
            self.ai2d.crop(self.crop_params[0], self.crop_params[1], self.crop_params[2], self.crop_params[3])
            self.ai2d.resize(nn.interp_method.tf_bilinear, nn.interp_mode.half_pixel)
            self.ai2d.build([1,3, ai2d_input_size[1], ai2d_input_size[0]],
                            [1,3, self.model_input_size[1], self.model_input_size[0]])
```

9. The `postprocess()` method maps the keypoint results back to the original image coordinate system and calls `hk_gesture()` to perform gesture category determination.

```python
    def postprocess(self,results):
        with ScopedTiming("postprocess", self.debug_mode > 0):
            results = results[0].reshape(results[0].shape[0]*results[0].shape[1])
            results_show = np.zeros(results.shape, dtype=np.int16)
            results_show[0::2] = results[0::2] * self.crop_params[3] + self.crop_params[0]
            results_show[1::2] = results[1::2] * self.crop_params[2] + self.crop_params[1]
            gesture = self.hk_gesture(results_show)
            results_show[0::2] = results_show[0::2] * (self.display_size[0]/self.rgb888p_size[0])
            results_show[1::2] = results_show[1::2] * (self.display_size[1]/self.rgb888p_size[1])
            return results_show, gesture
```

10. The `hk_gesture()` function calculates the angle between finger joint vectors and combines threshold rules to classify and recognize multiple static gestures.

```python
    def hk_gesture(self,results):
        with ScopedTiming("hk_gesture", self.debug_mode > 0):
            angle_list = []
            for i in range(5):
                angle = self.hk_vector_2d_angle(
                    [(results[0]-results[i*8+4]), (results[1]-results[i*8+5])],
                    [(results[i*8+6]-results[i*8+8]), (results[i*8+7]-results[i*8+9])]
                )
                angle_list.append(angle)
            thr_angle, thr_angle_thumb, thr_angle_s, gesture_str = 65., 53., 49., None
            if 65535. not in angle_list:
                if (angle_list[0]>thr_angle_thumb) and all(a>thr_angle for a in angle_list[1:]):
                    gesture_str = "fist"
                elif all(a<thr_angle_s for a in angle_list):
                    gesture_str = "five"
                elif (angle_list[0]<thr_angle_s) and all(a>thr_angle for a in angle_list[2:]):
                    gesture_str = "gun"
                elif (angle_list[0]<thr_angle_s) and (angle_list[4]<thr_angle_s) and all(a>thr_angle for a in angle_list[2:4]):
                    gesture_str = "love"
                elif (angle_list[0]>5) and all(a<thr_angle_s for a in angle_list[1:]) and all(a>thr_angle for a in angle_list[2:]):
                    gesture_str = "one"
                elif (angle_list[0]<thr_angle_s) and (angle_list[4]<thr_angle_s) and all(a>thr_angle for a in angle_list[1:4]):
                    gesture_str = "six"
                elif (angle_list[0]>thr_angle_thumb) and all(a<thr_angle_s for a in angle_list[1:4]) and (angle_list[4]>thr_angle):
                    gesture_str = "three"
                elif (angle_list[0]<thr_angle_s) and all(a>thr_angle for a in angle_list[1:]):
                    gesture_str = "thumbUp"
                elif (angle_list[0]>thr_angle_thumb) and (angle_list[3]>thr_angle) and (angle_list[4]>thr_angle) and all(a<thr_angle_s for a in (angle_list[1], angle_list[2])):
                    gesture_str = "yeah"
            return gesture_str
```

11. The `HandKeyPointClass` class serves as the overall scheduling module, integrating hand detection, keypoint inference, and gesture classification into a complete workflow.

```python
class HandKeyPointClass:
    def __init__(self,
                 hand_det_kmodel,
                 hand_kp_kmodel,
                 det_input_size,
                 kp_input_size,
                 labels,
                 anchors,
                 confidence_threshold=0.25,
                 nms_threshold=0.3,
                 nms_option=False,
                 strides=[8,16,32],
                 rgb888p_size=[1280,720],
                 display_size=[1920,1080],
                 debug_mode=0):
        self.hand_det_kmodel=hand_det_kmodel
        self.hand_kp_kmodel=hand_kp_kmodel
        self.det_input_size=det_input_size
        self.kp_input_size=kp_input_size
        self.labels=labels
        self.anchors=anchors
        self.confidence_threshold=confidence_threshold
        self.nms_threshold=nms_threshold
        self.nms_option=nms_option
        self.strides=strides
        self.rgb888p_size=[ALIGN_UP(rgb888p_size[0],16), rgb888p_size[1]]
        self.display_size=[ALIGN_UP(display_size[0],16), display_size[1]]
        self.debug_mode=debug_mode
        self.hand_det=HandDetApp(self.hand_det_kmodel, self.labels,
                                 model_input_size=self.det_input_size, anchors=self.anchors,
                                 confidence_threshold=self.confidence_threshold, nms_threshold=self.nms_threshold,
                                 nms_option=self.nms_option, strides=self.strides,
                                 rgb888p_size=self.rgb888p_size, display_size=self.display_size, debug_mode=0)
        self.hand_kp=HandKPClassApp(self.hand_kp_kmodel,
                                    model_input_size=self.kp_input_size,
                                    rgb888p_size=self.rgb888p_size,
                                    display_size=self.display_size)
        self.hand_det.config_preprocess()
```

12. The main function completes hardware initialization, model loading, main loop inference, and result rendering to form a complete experimental workflow.

```python
if __name__=="__main__":
	display_mode = "jd9852"
    display_size = [320,240]
    rgb888p_size = [800, 480]

    hand_det_kmodel_path = "/sdcard/examples/kmodel/hand_det.kmodel"
    hand_kp_kmodel_path = "/sdcard/examples/kmodel/handkp_det.kmodel"
    anchors = [26,27,53,52,75,71,80,99,106,82,99,134,140,113,161,172,245,276]
    hand_det_input_size = [512,512]
    hand_kp_input_size = [256,256]
    confidence_threshold = 0.2
    nms_threshold = 0.5
    labels = ["hand"]

    lcd_backlight = Pin(25, Pin.OUT, drive=7)
    lcd_backlight.value(1)

    init_display(select_display, width=display_size[0], height=display_size[1])

    pl PipeLine(rgb888p_size=rgb888p_size, display_mode=display_mode)
    pl.create()
    display_size = pl.get_display_size()

    hkc = HandKeyPointClass(
        hand_det_kmodel_path,
        hand_kp_kmodel_path,
        det_input_size=hand_det_input_size,
        kp_input_size=hand_kp_input_size,
        labels=labels,
        anchors=anchors,
        confidence_threshold=confidence_threshold,
        nms_threshold=nms_threshold,
        nms_option=False,
        strides=[8,16,32],
        rgb888p_size=rgb888p_size,
        display_size=display_size,
        debug_mode=0
    )

    try:
        while True:
            img = pl.get_frame()
            det_boxes, gesture_res = hkc.run(img)
            hkc.draw_result(pl, det_boxes, gesture_res)
            pl.show_image()
            gc.collect()
    except KeyboardInterrupt:
        print("User interrupted program")
    finally:
        hkc.hand_det.deinit()
        hkc.hand_kp.deinit()
        pl.destroy()
        deinit_display()
```



### 5.3.5 Dynamic Gesture Recognition

#### 5.3.5.1 Experiment Overview

This experiment is based on the K230 vision processing platform, combining a hand detection model and hand keypoint recognition model to achieve real-time hand detection, keypoint localization, and gesture classification in the camera view.

#### 5.3.5.2 Program Execution and Download

Locate the file **04_dynamic_gesture.py** in the [02 Source Code](https://drive.google.com/drive/folders/1I0IsuviYXHj2OUzhsEAdUMpgHTTltCOw?usp=sharing) folder located in the same directory as this document. For specific download steps, refer to [5.3.1 Program Download](#anther5.3.1).

#### 5.3.5.3 Program Outcome

After experiment execution, the system can stably detect the hand area in a real-time video stream and determine the current gesture type based on the geometric relationships between key points.

<img class="common_img" src="..\_static\media\chapter_5\section_15\media\image17.png"  width="500px"/>

#### 5.3.5.4 Program Analysis

1. This program first imports relevant libraries and modules, including the inference framework, display interface, AI preprocessing tools, and hardware control module, to provide foundational environment support for subsequent vision processing and model inference.

```python
from libs.PipeLine import PipeLine
from libs.AIBase import AIBase
from libs.AI2D import Ai2d
from libs.Utils import *
import os, sys, ujson, gc, math
from media.media import *
from media.display import Display
import nncase_runtime as nn
import ulab.numpy as np
import image
import aicube
from machine import Pin
```

2. The function `init_display()` initializes the display device based on the LCD display mode, sets the display resolution, and outputs initialization information.  The function `deinit_display()` releases system display resources.

```python
def init_display(select_display):
    width, height = 320, 240
    Display.init(Display.JD9852, width=320, height=240,to_ide=True)
def deinit_display():
    Display.deinit()
    print("Release display resources")
```

3. This class is used for hand detection tasks. Inheriting from `AIBase`,  it is primarily responsible for model loading, input image preprocessing, and detection result post-processing.

```python
class HandDetApp(AIBase):
    def __init__(self,kmodel_path,labels,model_input_size,anchors,
                 confidence_threshold=0.2,nms_threshold=0.5,nms_option=False,
                 strides=[8,16,32],rgb888p_size=[1920,1080],display_size=[1920,1080],
                 debug_mode=0):
        super().__init__(kmodel_path,model_input_size,rgb888p_size,debug_mode)
        self.labels = labels
        self.model_input_size = model_input_size
        self.confidence_threshold = confidence_threshold
        self.nms_threshold = nms_threshold
        self.anchors = anchors
        self.strides = strides
        self.nms_option = nms_option
        self.rgb888p_size = [ALIGN_UP(rgb888p_size[0],16), rgb888p_size[1]]
        self.display_size = [ALIGN_UP(display_size[0],16), display_size[1]]
        self.ai2d = Ai2d(debug_mode)
        self.ai2d.set_ai2d_dtype(nn.ai2d_format.NCHW_FMT,
                                 nn.ai2d_format.NCHW_FMT, np.uint8, np.uint8)
```

4. This function applies padding and resizing to the input image to meet the input size requirements of the hand detection model and constructs the AI2D preprocessing pipeline.

```python
def config_preprocess(self,input_image_size=None):
    ai2d_input_size = input_image_size if input_image_size else self.rgb888p_size
    top, bottom, left, right, _ = center_pad_param(self.rgb888p_size, self.model_input_size)
    # Process center padding parameters
    self.ai2d.pad([0,0,0,0,top,bottom,left,right], 0, [114,114,114])
    self.ai2d.resize(nn.interp_method.tf_bilinear, nn.interp_mode.half_pixel)
    self.ai2d.build([1,3, ai2d_input_size[1], ai2d_input_size[0]],
                    [1,3, self.model_input_size[1], self.model_input_size[0]])
```

5. This function post-processes the model inference output and combines the anchor and NMS algorithms to obtain the final hand detection bounding box results.

```python
def postprocess(self,results):
    dets = aicube.anchorbasedet_post_process(
        results[0], results[1], results[2], self.model_input_size,
        self.rgb888p_size, self.strides, len(self.labels),
        self.confidence_threshold, self.nms_threshold, self.anchors,
        self.nms_option)
    return dets
```

6. This class is used to implement hand keypoint detection and gesture classification tasks. It obtains hand keypoint coordinates by cropping the hand region and feeding it into the keypoint model.

```python
class HandKPClassApp(AIBase):
    def __init__(self,kmodel_path,model_input_size,
                 rgb888p_size=[1920,1080], display_size=[1920,1080], debug_mode=0):
        super().__init__(kmodel_path,model_input_size,rgb888p_size,debug_mode)
        self.model_input_size = model_input_size
        self.rgb888p_size = [ALIGN_UP(rgb888p_size[0],16), rgb888p_size[1]]
        self.display_size = [ALIGN_UP(display_size[0],16), display_size[1]]
        self.ai2d = Ai2d(debug_mode)
        self.ai2d.set_ai2d_dtype(nn.ai2d_format.NCHW_FMT,
                                 nn.ai2d_format.NCHW_FMT, np.uint8, np.uint8)
```

7. The function crops the hand region from the original image based on the hand detection box and completes the preprocessing configuration required for the keypoint model.

```python
def config_preprocess(self,det,input_image_size=None):
    ai2d_input_size = input_image_size if input_image_size else self.rgb888p_size
    self.crop_params = self.get_crop_param(det)
    self.ai2d.crop(self.crop_params[0], self.crop_params[1],
                   self.crop_params[2], self.crop_params[3])
    self.ai2d.resize(nn.interp_method.tf_bilinear, nn.interp_mode.half_pixel)
    self.ai2d.build([1,3, ai2d_input_size[1], ai2d_input_size[0]],
                    [1,3, self.model_input_size[1], self.model_input_size[0]])
```

8. This function maps normalized coordinates output by the keypoint model back to the original image and display coordinate systems, and calls the gesture recognition logic to obtain the final gesture category.

```python
def postprocess(self,results):
    results = results[0].reshape(results[0].shape[0]*results[0].shape[1])
    results_show = np.zeros(results.shape, dtype=np.int16)
    results_show[0::2] = results[0::2] * self.crop_params[3] + self.crop_params[0]
    results_show[1::2] = results[1::2] * self.crop_params[2] + self.crop_params[1]
    gesture = self.hk_gesture(results_show)
    results_show[0::2] = results_show[0::2] * (self.display_size[0]/self.rgb888p_size[0])
    results_show[1::2] = results_show[1::2] * (self.display_size[1]/self.rgb888p_size[1])
    return results_show, gesture
```

9. This class integrates hand detection and keypoint recognition tasks to achieve a complete pipeline from raw image input to final gesture recognition output.

```python
class HandKeyPointClass:
    def __init__(self, hand_det_kmodel, hand_kp_kmodel,
                 det_input_size, kp_input_size, labels, anchors,
                 confidence_threshold, nms_threshold, nms_option,
                 strides, rgb888p_size, display_size, debug_mode):
        self.hand_det = HandDetApp(hand_det_kmodel, labels,
                                   det_input_size, anchors,
                                   confidence_threshold, nms_threshold,
                                   nms_option, strides,
                                   rgb888p_size, display_size, debug_mode)
        self.hand_kp = HandKPClassApp(hand_kp_kmodel, kp_input_size,
                                      rgb888p_size, display_size)
        self.hand_det.config_preprocess()
```

10. This function is called in the main loop to capture camera images, perform model inference, draw detection and recognition results, and display them on the screen in real time.

```py
if __name__=="__main__":
    display_mode = "jd9852"
    rgb888p_size = [1920,1080]
    lcd_backlight = Pin(25, Pin.OUT, drive=7)
    lcd_backlight.value(1)
    pl=PipeLine(rgb888p_size=rgb888p_size, display_mode=display_mode)
    pl.create()
    display_size=pl.get_display_size()

    hand_det_kmodel_path="/sdcard/examples/kmodel/hand_det.kmodel"
    hand_kp_kmodel_path="/sdcard/examples/kmodel/handkp_det.kmodel"
    gesture_kmodel_path="/sdcard/examples/kmodel/gesture.kmodel"
    hand_det_input_size=[512,512]
    hand_kp_input_size=[256,256]
    gesture_input_size=[224,224]
    confidence_threshold=0.2
    nms_threshold=0.5
    labels=["hand"]
    anchors=[26,27,53,52,75,71,80,99,106,82,99,134,140,113,161,172,245,276]

    dg=DynamicGesture(
        hand_det_kmodel_path, hand_kp_kmodel_path, gesture_kmodel_path,
        det_input_size=hand_det_input_size, kp_input_size=hand_kp_input_size, gesture_input_size=gesture_input_size,
        labels=labels, anchors=anchors, confidence_threshold=confidence_threshold,
        nms_threshold=nms_threshold, nms_option=False, strides=[8,16,32],
        rgb888p_size=rgb888p_size, display_size=display_size
    )
```



### 5.3.6 Rock Paper Scissors

#### 5.3.6.1 Experiment Overview

Based on the K230 vision module and a deep learning model, this experiment implements an interactive rock-paper-scissors game system that integrates hand detection, keypoint extraction, and gesture classification. The system captures real-time images through a camera, detects the area of a single hand, extracts keypoints, and performs gesture recognition. Finally, combined with a random strategy, the system realizes a human-machine rock-paper-scissors game.

#### 5.3.6.2 Program Execution and Download

Navigate to the folder [02 Source Code](https://drive.google.com/drive/folders/1I0IsuviYXHj2OUzhsEAdUMpgHTTltCOw?usp=sharing) under the same directory as this document and locate the file **05_finger_guessing.py**. For detailed download steps, refer to [5.3.1 Program Download](#anther5.3.1).

#### 5.3.6.3 Program Outcome

During the experiment, the system can stably detect the hand in the image and accurately recognize gestures such as fist, open hand, and scissors. Based on the configured number of rounds and rules, it automatically determines the winner and displays the corresponding battle result and prompt information in the center of the screen. The overall operation is smooth, with good real-time performance and interactive experience.

<img class="common_img" src="..\_static\media\chapter_5\section_13\media\image13.png" width="500px"   />

#### 5.3.6.4 Program Analysis

1. This code imports various modules required for system operation, including image acquisition and display, AI inference, matrix operations, and hardware control interfaces, providing basic support for subsequent gesture recognition and display functions.

```python
from libs.PipeLine import PipeLine
from libs.AIBase import AIBase
from libs.AI2D import Ai2d
from libs.Utils import *
import os,sys,ujson,gc,math
from random import randint
from media.media import *
import nncase_runtime as nn
import ulab.numpy as np
import image
import aicube
import aidemo
from media.media import *
from media.display import *
from machine import Pin
```

2. The `init_display()` function sets the display mode and initializes the display output with the corresponding resolution for different display devices. It also provides a display resource release interface to ensure system resource controllability. The `deinit_display()` function frees system resources used by the display.

```python
def init_display():
    width, height = 320, 240
    Display.init(Display.JD9852, width=width, height=height, to_ide=True)
    return width, height

def deinit_display():
    Display.deinit()
    print("Release display resources")
```

3. This section of code implements the image centering and pasting feature to draw the gesture result image at the upper right corner of the screen, avoiding display offset issues caused by resolution changes.

```python
def paste_img(dst, src):
    h = min(src.shape[0], dst.shape[0])
    w = min(src.shape[1], dst.shape[1])
    y0 = 10
    x0 = dst.shape[1] - w - 10
    dst[y0:y0+h, x0:x0+w, :] = src[:h, :w, :]
```

4. This code defines a hand detection class based on an object detection model for hand region localization, including model initialization, image preprocessing, and post-processing operations on detection results.

```python
class HandDetApp(AIBase):
    def __init__(self,kmodel_path,labels,model_input_size,anchors,confidence_threshold=0.2,nms_threshold=0.5,nms_option=False,
                 strides=[8,16,32],rgb888p_size=[1920,1080],display_size=[1920,1080],debug_mode=0):
        super().__init__(kmodel_path,model_input_size,rgb888p_size,debug_mode)
        self.kmodel_path=kmodel_path
        self.labels=labels
        self.model_input_size=model_input_size
        self.confidence_threshold=confidence_threshold
        self.nms_threshold=nms_threshold
        self.anchors=anchors
        self.strides = strides
        self.nms_option = nms_option
        self.rgb888p_size=[ALIGN_UP(rgb888p_size[0],16),rgb888p_size[1]]
        self.display_size=[ALIGN_UP(display_size[0],16),display_size[1]]
        self.debug_mode=debug_mode
        self.ai2d=Ai2d(debug_mode)
        self.ai2d.set_ai2d_dtype(nn.ai2d_format.NCHW_FMT,nn.ai2d_format.NCHW_FMT,np.uint8, np.uint8)

    def config_preprocess(self,input_image_size=None):
        top, bottom, left, right,_ = center_pad_param(self.rgb888p_size,self.model_input_size)
        self.ai2d.pad([0, 0, 0, 0, top, bottom, left, right], 0, [114, 114, 114])
        self.ai2d.resize(nn.interp_method.tf_bilinear, nn.interp_mode.half_pixel)
        self.ai2d.build([1,3,self.rgb888p_size[1],self.rgb888p_size[0]],
                        [1,3,self.model_input_size[1],self.model_input_size[0]])

    def postprocess(self,results):
        dets = aicube.anchorbasedet_post_process(
            results[0], results[1], results[2],
            self.model_input_size, self.rgb888p_size,
            self.strides, len(self.labels),
            self.confidence_threshold, self.nms_threshold,
            self.anchors, self.nms_option)
        return dets
```

5. This code segment defines gesture keypoint classification, calculates finger joint angles based on keypoint coordinates, and completes gesture type determination according to angle thresholds.

```python
class HandKPClassApp(AIBase):
    def __init__(self,kmodel_path,model_input_size,rgb888p_size=[1920,1080],display_size=[1920,1080],debug_mode=0):
        super().__init__(kmodel_path,model_input_size,rgb888p_size,debug_mode)
        self.model_input_size=model_input_size
        self.rgb888p_size=[ALIGN_UP(rgb888p_size[0],16),rgb888p_size[1]]
        self.display_size=[ALIGN_UP(display_size[0],16),display_size[1]]
        self.crop_params=[]
        self.ai2d=Ai2d(debug_mode)

    def hk_vector_2d_angle(self,v1,v2):
        v1_norm = np.sqrt(v1[0]*v1[0] + v1[1]*v1[1])
        v2_norm = np.sqrt(v2[0]*v2[0] + v2[1]*v2[1])
        cos_angle = (v1[0]*v2[0] + v1[1]*v2[1]) / (v1_norm * v2_norm)
        return np.acos(cos_angle) * 180 / np.pi

    def hk_gesture(self,results):
        angle_list=[]
        for i in range(5):
            angle=self.hk_vector_2d_angle(
                [results[0]-results[i*8+4], results[1]-results[i*8+5]],
                [results[i*8+6]-results[i*8+8], results[i*8+7]-results[i*8+9]]
            )
            angle_list.append(angle)
        if angle_list[0]>65 and all(a>65 for a in angle_list[1:]):
            return "fist"
        if all(a<49 for a in angle_list):
            return "five"
        return None
```

6. This code defines the core logic class of the rock-paper-scissors game, integrating hand detection, gesture recognition, and win/loss determination, and generating corresponding display content based on the game state.

```python
class FingerGuess:
    def __init__(self,hand_det_kmodel,hand_kp_kmodel,det_input_size,kp_input_size,labels,anchors,guess_mode=3,
                 rgb888p_size=[320,240],display_size=[320,240]):
        self.guess_mode=guess_mode
        self.five_image=self.read_file("/sdcard/examples/utils/five.bin")
        self.fist_image=self.read_file("/sdcard/examples/utils/fist.bin")
        self.shear_image=self.read_file("/sdcard/examples/utils/shear.bin")
        self.LIBRARY=["fist","yeah","five"]
        self.counts_guess=-1
        self.player_win=0
        self.k230_win=0
```

7. This code segment serves as the main program entry point, completing display initialization, model loading, and pipeline creation. It continuously acquires images, performs inference, and displays results in a loop, and finally releases all resources upon exit.

```python
if __name__=="__main__":
    width, height = init_display()
    display_mode = "jd9852"
    rgb888p_size = [320, 240]
    hand_det_kmodel_path="/sdcard/examples/kmodel/hand_det.kmodel"
    hand_kp_kmodel_path="/sdcard/examples/kmodel/handkp_det.kmodel"
    anchors = [26,27, 53,52, 75,71, 80,99, 106,82, 99,134, 140,113, 161,172, 245,276]
    hand_det_input_size=[512,512]
    hand_kp_input_size=[256,256]
    confidence_threshold=0.2
    nms_threshold=0.5
    labels=["hand"]
    guess_mode = 3
    lcd_backlight = Pin(25, Pin.OUT, drive=7)
    lcd_backlight.value(1)
    pl=PipeLine(rgb888p_size=rgb888p_size,display_mode=display_mode)
    pl.create()
    display_size=pl.get_display_size()

    hkc=FingerGuess(hand_det_kmodel_path,hand_kp_kmodel_path,det_input_size=hand_det_input_size,kp_input_size=hand_kp_input_size,
                    labels=labels,anchors=anchors,confidence_threshold=confidence_threshold,nms_threshold=nms_threshold,nms_option=False,
                    strides=[8,16,32],guess_mode=guess_mode,rgb888p_size=rgb888p_size,display_size=display_size)

    try:
        while True:
            with ScopedTiming("total",1):
                img=pl.get_frame()
                det_boxes,gesture_res=hkc.run(img)
                hkc.draw_result(pl,det_boxes,gesture_res)
                pl.show_image()
                gc.collect()
    except KeyboardInterrupt:
        pass
    finally:
        hkc.hand_det.deinit()
        hkc.hand_kp.deinit()
        pl.destroy()
        deinit_display()
```

## 5.4 License Plate Recognition


<p id ="anther5.4.1"></p>

### 5.4.1 Program Download (Must Read)

#### 5.4.1.1 Preparation

* **Module Connection**

1) Use a Type-C cable to connect the WonderMK vision module to a PC as shown in the figure below.

<img class="common_img" src="..\_static\media\chapter_2\section_1\media\image1.png" width="500px"  />

2) Double-click to open CanMV IDE K230.

<img class="common_img" src="..\_static\media\chapter_2\section_1\media\image3.png"  />

3) Click the connection button at the lower left corner.

<img class="common_img" src="..\_static\media\chapter_2\section_1\media\image4.png"  />

4) Once connected, the icon in the lower left corner of the CanMV IDE software changes to the icon shown in the figure below.

<img class="common_img" src="..\_static\media\chapter_2\section_1\media\image5.png"  />

5) If the connection exceeds 10 seconds, it is a connection failure. Click the cancel button to display the following pop-up window. Click **OK**. Recheck the connection.

<img class="common_img" src="..\_static\media\chapter_2\section_1\media\image6.png"  />

#### 5.4.1.2 Program Execution and Download

The WonderMK vision module program supports two operating modes: online operation and offline operation. The following uses the script **FPIOA.py** as an example.

**Online operation**:
After connection, drag the script to the code editing area of CanMV IDE K230. Then click the run button <img src="..\_static\media\chapter_2\section_1\media\image7.png" class="inline-icon" />  at the bottom left corner to execute the program online, as shown in the figure below.

> [!Note]
>
> **If the above program runs, the program will be lost after disconnection or shutdown and will not be saved to the vision module.**

<img class="common_img" src="..\_static\media\chapter_2\section_1\media\image8.png"  />

**Offline operation**:

1. After connecting, drag the script to the CanMV IDE K230 code editing area. Click **Tools** on the toolbar and select **Save open script to CanMV Board (as main.py)** as shown below.

<img class="common_img" src="..\_static\media\chapter_2\section_1\media\image9.png"  />

2. Then click **Yes**.

<img class="common_img" src="..\_static\media\chapter_2\section_1\media\image10.png"  />

3. After writing is successful, a prompt appears. Click **OK** to save the MicroPython file to the WonderMK Vision Module.

<img class="common_img" src="..\_static\media\chapter_2\section_1\media\image11.png"  />

With this download method, the WonderMK vision module will run the MicroPython file after power-on, enabling offline operation without connection.

### 5.4.2 License Plate Detection

#### 5.4.2.1 Experiment Overview

This experiment implements a real-time license plate recognition system based on the K230 vision module combined with a deep learning license plate detection model. The system captures images through the camera, detects license plates and marks four-corner bounding boxes, and finally displays the recognition results on an LCD or HDMI screen in real time for observation and verification of the model performance.

#### 5.4.2.2 Program Execution and Download

Find the file **01_licence_det.py** in the folder [02 Source Code](https://drive.google.com/drive/folders/1P0_ktOdkA1vBB0cLUq_2-_bQCv2VSX4L?usp=sharing) located in the same directory as this document. For specific download steps, refer to [5.4.1 Program Download](#anther5.4.1).

#### 5.4.2.3 Program Outcome

<img class="common_img" src="..\_static\media\chapter_5\section_16\media\image18.png" width = 400  />

#### 5.4.2.4 Program Analysis

1. This code imports required libraries including image processing, display control, AI inference, hardware interfaces, and mathematical operations to provide basic functions for license plate detection tasks.

```python
from libs.PipeLine import PipeLine
from libs.AIBase import AIBase
from libs.AI2D import Ai2d
from libs.Utils import *
import os, sys, ujson, gc, math
from media.media import *
from media.display import Display
import nncase_runtime as nn
import ulab.numpy as np
import image
import aidemo
from machine import Pin
```

2. This code initializes the display mode and resolution, and creates a function to release display resources.

```python
def init_display(width, height):
    Display.init(Display.JD9852, width=320, height=240, to_ide=True)
    print("Initialize LCD display, default resolution: 320x240")

def deinit_display():
    Display.deinit()
    print("Release display resources")
```

3. This code section defines the class `LicenceDetectionApp` for license plate detection task, including model initialization, image preprocessing, model inference post-processing, and result drawing functions for real-time license plate detection and visualization.

```python
class LicenceDetectionApp(AIBase):
    def __init__(self, kmodel_path, model_input_size, confidence_threshold=0.5, nms_threshold=0.2, 
                 rgb888p_size=[224,224], display_size=[1920,1080], debug_mode=0):
        super().__init__(kmodel_path, model_input_size, rgb888p_size, debug_mode)
        self.kmodel_path = kmodel_path
        self.model_input_size = model_input_size
        self.confidence_threshold = confidence_threshold
        self.nms_threshold = nms_threshold
        self.rgb888p_size = [ALIGN_UP(rgb888p_size[0], 16), rgb888p_size[1]]
        self.display_size = [ALIGN_UP(display_size[0], 16), display_size[1]]
        self.debug_mode = debug_mode
        self.ai2d = Ai2d(debug_mode)
        self.ai2d.set_ai2d_dtype(nn.ai2d_format.NCHW_FMT,
                                 nn.ai2d_format.NCHW_FMT,
                                 np.uint8, np.uint8)
```

4. This code defines the image preprocessing method `config_preprocess()`, which scales the input image to meet the requirements for model input size, ensuring the accuracy of model inference.

```python
    def config_preprocess(self, input_image_size=None):
        with ScopedTiming("set preprocess config", self.debug_mode > 0):
            ai2d_input_size = input_image_size if input_image_size else self.rgb888p_size
            self.ai2d.resize(nn.interp_method.tf_bilinear, nn.interp_mode.half_pixel)
            self.ai2d.build([1,3, ai2d_input_size[1], ai2d_input_size[0]],
                            [1,3, self.model_input_size[1], self.model_input_size[0]])
```

5. This code defines the post-processing function `postprocess()`, which applies confidence filtering and non-maximum suppression to the model output to obtain the final license plate position coordinates.

```python
    def postprocess(self, results):
        with ScopedTiming("postprocess", self.debug_mode > 0):
            det_res = aidemo.licence_det_postprocess(
                results,
                [self.rgb888p_size[1], self.rgb888p_size[0]],
                self.model_input_size,
                self.confidence_threshold,
                self.nms_threshold)
            return det_res
```

6. This section of code defines the function `draw_result()`, which displays detected license plates on the screen annotated with quadrilaterals to complete visual output.

```python
    def draw_result(self, pl, dets):
        with ScopedTiming("display_draw", self.debug_mode > 0):
            pl.osd_img.clear()
            if dets:
                point_8 = np.zeros((8), dtype=np.int16)
                for det in dets:
                    for i in range(4):
                        x = det[i*2+0] / self.rgb888p_size[0] * self.display_size[0]
                        y = det[i*2+1] / self.rgb888p_size[1] * self.display_size[1]
                        point_8[i*2+0] = int(x)
                        point_8[i*2+1] = int(y)
                    for i in range(4):
                        pl.osd_img.draw_line(
                            point_8[i*2+0], point_8[i*2+1],
                            point_8[((i+1)%4)*2+0], point_8[((i+1)%4)*2+1],
                            color=(255, 0, 255, 0), thickness=4)
```

7. This code segment serves as the main program entry, completing display initialization, pipeline creation, model loading, and preprocessing configuration. It acquires images in real time, performs license plate detection, and displays results within a loop. The program also supports interrupt exit and resource release.

```python
if __name__=="__main__":
    display_mode = "jd9852"
    rgb888p_size = [640,640]
    kmodel_path = "/sdcard/examples/kmodel/LPD_640.kmodel"
    confidence_threshold = 0.2
    nms_threshold = 0.2

    lcd_backlight = Pin(25, Pin.OUT, drive=7)
    lcd_backlight.value(1)

    init_display(width=320, height=240)

    pl = PipeLine(rgb888p_size=rgb888p_size, display_mode=display_mode)
    pl.create()
    display_size=pl.get_display_size()

    licence_det = LicenceDetectionApp(
        kmodel_path,
        model_input_size=[640,640],
        confidence_threshold=confidence_threshold,
        nms_threshold=nms_threshold,
        rgb888p_size=rgb888p_size,
        display_size=display_size,
        debug_mode=0)
    licence_det.config_preprocess()

    try:
        while True:
            with ScopedTiming("total", 1):
                img = pl.get_frame()
                res = licence_det.run(img)
                licence_det.draw_result(pl, res)
                pl.show_image()
                gc.collect()
    except KeyboardInterrupt:
        print("User interrupted the program")
    finally:
        licence_det.deinit()
        pl.destroy()
        deinit_display()
```



### 5.4.3 License Plate Number Recognition

#### 5.4.3.1 Experiment Overview

This experiment is based on the K230 vision module to implement an integrated application of license plate detection and license plate number recognition. The system captures images through a camera, uses a deep learning model to detect the license plate position, recognizes license plate text through a recognition model, and visualizes the license plate bounding box and recognition results on a display to achieve automatic license plate recognition.

#### 5.4.3.2 Program Execution and Download

Locate the **02_licence_det_rec.py** file in the folder [02 Source Code](https://drive.google.com/drive/folders/1P0_ktOdkA1vBB0cLUq_2-_bQCv2VSX4L?usp=sharing) located in the same directory as this document. For specific download steps, refer to [5.4.1 Program Download](#anther5.4.1).

#### 5.4.3.3 Program Outcome

When the program runs, the system can recognize vehicle license plates in real time, marking them with colored boxes displayed on the screen. Recognition results update continuously. The program supports different display modes and can safely interrupt and release resources, ensuring high real-time performance and stability.

<img class="common_img" src="..\_static\media\chapter_5\section_16\media\image13.png"  />

#### 5.4.3.4 Program Analysis

1. The program imports required libraries and modules to provide a foundation for license plate detection and recognition, image processing, display control, hardware control, and AI inference.

```python
from libs.PipeLine import PipeLine
from libs.AIBase import AIBase
from libs.AI2D import Ai2d
from libs.Utils import *
import os, sys, ujson, gc, math
from media.media import *
from media.display import Display
import nncase_runtime as nn
import ulab.numpy as np
import image
import aidemo
from machine import Pin
```

2. The program defines the display initialization function `init_display()` and release function `deinit_display()`. The function `init_display()` returns the actual resolution to ensure correct subsequent drawing.

```python
def init_display():
    width, height = 320, 240
    Display.init(Display.JD9852, width=width, height=height, to_ide=True)
    return width, height

def deinit_display():
    Display.deinit()
    print("Release display resources")
```

3. The code defines the license plate detection class `LicenceDetectionApp` by initializing the model path, input and output sizes, confidence threshold as well as non-maximum suppression parameters, and setting the data format of the AI2D preprocessor.

```python
class LicenceDetectionApp(AIBase):
    def __init__(self, kmodel_path, model_input_size, confidence_threshold=0.5, nms_threshold=0.2, rgb888p_size=[224,224], display_size=[1920,1080], debug_mode=0):
        super().__init__(kmodel_path, model_input_size, rgb888p_size, debug_mode)
        self.kmodel_path = kmodel_path
        self.model_input_size = model_input_size
        self.confidence_threshold = confidence_threshold
        self.nms_threshold = nms_threshold
        self.rgb888p_size = [ALIGN_UP(rgb888p_size[0],16), rgb888p_size[1]]
        self.display_size = [ALIGN_UP(display_size[0],16), display_size[1]]
        self.debug_mode = debug_mode
        self.ai2d = Ai2d(debug_mode)
        self.ai2d.set_ai2d_dtype(nn.ai2d_format.NCHW_FMT,
                                 nn.ai2d_format.NCHW_FMT,
                                 np.uint8, np.uint8)
```

4. The program defines the image preprocessing function `config_preprocess()` for the license plate detection task to scale the input image and convert it to the required model format.

```python
    def config_preprocess(self, input_image_size=None):
        with ScopedTiming("set preprocess config", self.debug_mode > 0):
            ai2d_input_size = input_image_size if input_image_size else self.rgb888p_size
            self.ai2d.resize(nn.interp_method.tf_bilinear, nn.interp_mode.half_pixel)
            self.ai2d.build([1,3, ai2d_input_size[1], ai2d_input_size[0]],
                            [1,3, self.model_input_size[1], self.model_input_size[0]])
```

5. The program defines the post-processing function `postprocess()` for license plate detection to perform confidence filtering and non-maximum suppression on the model output and obtain the final detection bounding box coordinates.

```python
    def postprocess(self, results):
        with ScopedTiming("postprocess", self.debug_mode > 0):
            det_res = aidemo.licence_det_postprocess(results,
                                                     [self.rgb888p_size[1], self.rgb888p_size[0]],
                                                     self.model_input_size,
                                                     self.confidence_threshold,
                                                     self.nms_threshold)
            return det_res
```

6. The `LicenceRecognitionApp` class is defined for license plate number recognition. It initializes the character dictionary, model parameters, display dimensions and AI2D preprocessor to implement license plate number recognition capability.

```python
class LicenceRecognitionApp(AIBase):
    def __init__(self, kmodel_path, model_input_size, rgb888p_size=[1920,1080], display_size=[1920,1080], debug_mode=0):
        super().__init__(kmodel_path, model_input_size, rgb888p_size, debug_mode)
        self.kmodel_path = kmodel_path
        self.model_input_size = model_input_size
        self.rgb888p_size = [ALIGN_UP(rgb888p_size[0],16), rgb888p_size[1]]
        self.display_size = [ALIGN_UP(display_size[0],16), display_size[1]]
        self.debug_mode = debug_mode
        self.dict_rec = ["挂", "使", "领", "澳", "港", "皖", "沪", "津", "渝", "冀", "晋", "蒙", "辽", "吉", "黑", "苏", "浙",
                         "京", "闽", "赣", "鲁", "豫", "鄂", "湘", "粤", "桂", "琼", "川", "贵", "云", "藏", "陕", "甘", "青",
                         "宁", "新", "警", "学", "0", "1", "2", "3", "4", "5", "6", "7", "8", "9", "A", "B", "C", "D", "E",
                         "F", "G", "H", "J", "K", "L", "M", "N", "P", "Q", "R", "S", "T", "U", "V", "W", "X", "Y", "Z", "_", "-"]
        self.dict_size = len(self.dict_rec)
        self.ai2d = Ai2d(debug_mode)
        self.ai2d.set_ai2d_dtype(nn.ai2d_format.NCHW_FMT,
                                 nn.ai2d_format.NCHW_FMT,
                                 np.uint8, np.uint8)
```

7. The post-processing function `postprocess` is defined for license plate number recognition. It converts model outputs to character indices and generates the final license plate string.

```python
    def postprocess(self, results):
        with ScopedTiming("postprocess", self.debug_mode > 0):
            output_data = results[0].reshape((-1, self.dict_size))
            max_indices = np.argmax(output_data, axis=1)
            result_str = ""
            for i in range(max_indices.shape[0]):
                index = max_indices[i]
                if index > 0 and (i == 0 or index != max_indices[i - 1]):
                    result_str += self.dict_rec[index - 1]
            return result_str
```

8. The `LicenceRec` class is defined for license plate detection and recognition. By integrating `LicenceDetectionApp` and `LicenceRecognitionApp`, it implements the full workflow covering image acquisition, detection bounding boxes and recognition results.

```python
class LicenceRec:
    def __init__(self,
                 licence_det_kmodel,
                 licence_rec_kmodel,
                 det_input_size,
                 rec_input_size,
                 confidence_threshold=0.25,
                 nms_threshold=0.3,
                 rgb888p_size=[1920,1080],
                 display_size=[1920,1080],
                 debug_mode=0):
        self.licence_det_kmodel = licence_det_kmodel
        self.licence_rec_kmodel = licence_rec_kmodel
        self.det_input_size = det_input_size
        self.rec_input_size = rec_input_size
        self.confidence_threshold = confidence_threshold
        self.nms_threshold = nms_threshold
        self.rgb888p_size = [ALIGN_UP(rgb888p_size[0],16), rgb888p_size[1]]
        self.display_size = [ALIGN_UP(display_size[0],16), display_size[1]]
        self.debug_mode = debug_mode
        self.licence_det = LicenceDetectionApp(self.licence_det_kmodel,
                                               model_input_size=self.det_input_size,
                                               confidence_threshold=self.confidence_threshold,
                                               nms_threshold=self.nms_threshold,
                                               rgb888p_size=self.rgb888p_size,
                                               display_size=self.display_size,
                                               debug_mode=0)
        self.licence_rec = LicenceRecognitionApp(self.licence_rec_kmodel,
                                                 model_input_size=self.rec_input_size,
                                                 rgb888p_size=self.rgb888p_size,
                                                 display_size=self.display_size)
        self.licence_det.config_preprocess()
```

9. The `LicenceRec.run()` method performs license plate detection on the input image, and then extracts the license plate region to recognize character. It finally returns the detection box and recognition result.

```python
    def run(self, input_np):
        det_boxes = self.licence_det.run(input_np)
        imgs_array_boxes = aidemo.ocr_rec_preprocess(input_np,
                                                     [self.rgb888p_size[1], self.rgb888p_size[0]],
                                                     det_boxes)
        imgs_array = imgs_array_boxes[0]
        boxes = imgs_array_boxes[1]
        rec_res = []
        for img_array in imgs_array:
            self.licence_rec.config_preprocess(input_image_size=[img_array.shape[3], img_array.shape[2]])
            licence_str = self.licence_rec.run(img_array)
            rec_res.append(licence_str)
            gc.collect()
        return det_boxes, rec_res
```

10. In the `LicenceRec.draw_result()` method, the detection box and recognition result are drawn on the display. The detection box is represented by colored lines, and the recognition result text is placed below the license plate box.

```python
    def draw_result(self, pl, det_res, rec_res):
        pl.osd_img.clear()
        if det_res:
            point_8 = np.zeros((8), dtype=np.int16)
            for det_index in range(len(det_res)):
                for i in range(4):
                    x = det_res[det_index][i * 2 + 0] / self.rgb888p_size[0] * self.display_size[0]
                    y = det_res[det_index][i * 2 + 1] / self.rgb888p_size[1] * self.display_size[1]
                    point_8[i * 2 + 0] = int(x)
                    point_8[i * 2 + 1] = int(y)
                for i in range(4):
                    pl.osd_img.draw_line(point_8[i * 2 + 0], point_8[i * 2 + 1],
                                         point_8[(i+1) % 4 * 2 + 0], point_8[(i+1) % 4 * 2 + 1],
                                         color=(255, 0, 255, 0), thickness=4)
                text_x = point_8[6]
                text_y = point_8[7] + 20
                pl.osd_img.draw_string_advanced(text_x, text_y, 40, rec_res[det_index], color=(255, 255, 153, 18))
```

11. The main program initializes the display device, `PipeLine`, and `LicenceRec` objects. It then cyclically acquires images, performs license plate detection and recognition, draws results before ensuring resource release.

```python
if __name__ == "__main__":
    # Configuration Constants
    rgb888p_size = [640, 640] # Original image resolution captured by the sensor and passed to the AI model

    licence_det_kmodel_path = "/sdcard/examples/kmodel/LPD_640.kmodel"
    licence_rec_kmodel_path = "/sdcard/examples/kmodel/licence_reco.kmodel"
    licence_det_input_size = [640, 640]
    licence_rec_input_size = [220, 32]
    confidence_threshold = 0.2
    nms_threshold = 0.2

    # Initialize the display device and get the actual display resolution
    actual_display_width, actual_display_height = init_display()
    # Align the width of the actual display resolution to 16 bytes to meet hardware requirements
    actual_display_size = [ALIGN_UP(actual_display_width, 16), actual_display_height]

    lcd_backlight = Pin(25, Pin.OUT, drive=7)
    lcd_backlight.value(1)

    pipeline_display_mode_str = "jd9852"

    # Initialize PipeLine, passing the sensor input resolution and the PipeLine display mode string
    pl = PipeLine(rgb888p_size=rgb888p_size, display_mode=pipeline_display_mode_str)
    pl.create()

    # Initialize LicenceRec, passing the sensor input resolution and the actual display resolution
    lr = LicenceRec(licence_det_kmodel_path, licence_rec_kmodel_path,
                    det_input_size=licence_det_input_size,
                    rec_input_size=licence_rec_input_size,
                    confidence_threshold=confidence_threshold,
                    nms_threshold=nms_threshold,
                    rgb888p_size=rgb888p_size,
                    display_size=actual_display_size, # Use the actual display resolution
                    debug_mode=0)

    try:
        while True:
            with ScopedTiming("total", 1):
                img = pl.get_frame()    # Get the current frame
                det_res, rec_res = lr.run(img) # Infer the current frame
                lr.draw_result(pl, det_res, rec_res) # Draw the inference result
                pl.show_image() # Show the inference effect
                gc.collect()
    except KeyboardInterrupt:
        print("Program interrupted by user")
    except Exception as e:
        print(f"Error occurred during program execution: {e}")
    finally:
        # Ensure all resources are released when the program ends
        lr.licence_det.deinit()
        lr.licence_rec.deinit()
        pl.destroy()
        deinit_display() # Release display resources
```

## 5.5 OCR Detection


<p id ="anther5.5.1"></p>

### 5.5.1 Program Download (Must Read)

#### 5.5.1.1 Preparation

* **Module Connection**

1)  Use a Type-C cable to connect the WonderMK vision module to a PC as shown in the figure below.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image1.png" width="500px"  />

2)  Double-click to open CanMV IDE K230.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image3.png"  />

3) Click the connection button at the lower left corner.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image4.png"  />

4) After successful connection, the icon shown in the figure below appears in the lower left corner of the CanMV IDE software.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image5.png"  />

5) If the connection exceeds 10 seconds, it is considered a connection failure. Click the cancel button, and the following popup appears. Click **OK**. Recheck the connection.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image6.png"  />

#### 5.5.1.2 Program Execution and Download

The WonderMK vision module program supports two operating modes: online operation and offline operation. The following uses the script **FPIOA.py** as an example.

**Online operation**:
After connection, drag the script to the code editing area of CanMV IDE K230. Then click the run button <img   src="../_static/media/chapter_2/section_1/media/image7.png"   class="inline-icon" />  at the bottom left corner to execute the program online, as shown in the figure below.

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

### 5.5.2 OCR Detection

#### 5.5.2.1 Experiment Overview

This experiment is based on the K230 vision module and uses a deep learning model to implement OCR text detection. The system captures real-time images through the camera, detects text regions in the image using the model, and draws red bounding boxes on the display to mark the detected text positions, enabling real-time text detection visualization.

#### 5.5.2.2 Program Execution and Download

Find the file **01_ocr_det.py** in the [02 Source Code](https://drive.google.com/drive/folders/1eqInhBoLpbTMrqxdmz83lC7QGPyFAf_X?usp=sharing) folder under the same directory of this document. For detailed download steps, refer to [5.5.1 Program Download](#anther5.5.1).

#### 5.5.2.3 Program Outcome

The device becomes a real-time text position scanner that detects text by displaying the dynamic images captured by the camera.

<img class="common_img" src="../_static/media/chapter_5/section_17/media/image13.png"  />

#### 5.5.2.4 Program Analysis

1. The program imports necessary libraries and modules to provide basic support for image acquisition, display, AI inference, and data processing.

```python
from libs.PipeLine import PipeLine
from libs.AIBase import AIBase
from libs.AI2D import Ai2d
from libs.Utils import *
import os,sys,ujson,gc,math
from media.media import *
import nncase_runtime as nn
import ulab.numpy as np
import image
import aicube
from machine import Pin
from media.display import Display
```

2. The program defines the OCR text detection class `OCRDetectionApp`. It initializes model path, input size, threshold, and display size, and sets the AI2D data format for basic image preprocessing and inference functions.

```python
class OCRDetectionApp(AIBase):
    def __init__(self,kmodel_path,model_input_size,mask_threshold=0.5,box_threshold=0.2,rgb888p_size=[224,224],display_size=[1920,1080],debug_mode=0):
        super().__init__(kmodel_path,model_input_size,rgb888p_size,debug_mode)
        self.kmodel_path=kmodel_path
        self.model_input_size=model_input_size
        self.mask_threshold=mask_threshold
        self.box_threshold=box_threshold
        self.rgb888p_size=[ALIGN_UP(rgb888p_size[0],16),rgb888p_size[1]]
        self.display_size=[ALIGN_UP(display_size[0],16),display_size[1]]
        self.debug_mode=debug_mode
        self.ai2d=Ai2d(debug_mode)
        self.ai2d.set_ai2d_dtype(nn.ai2d_format.NCHW_FMT,nn.ai2d_format.NCHW_FMT,np.uint8, np.uint8)
```

3. The program defines the image preprocessing function `config_preprocess()` to pad, scale, and convert the input image into the model input format, preparing data for AI model inference.

```python
    def config_preprocess(self,input_image_size=None):
        with ScopedTiming("set preprocess config",self.debug_mode > 0):
            ai2d_input_size=input_image_size if input_image_size else self.rgb888p_size
            top,bottom,left,right,_=letterbox_pad_param(self.rgb888p_size,self.model_input_size)
            self.ai2d.pad([0,0,0,0,top,bottom,left,right], 0, [0,0,0])
            self.ai2d.resize(nn.interp_method.tf_bilinear, nn.interp_mode.half_pixel)
            self.ai2d.build([1,3,ai2d_input_size[1],ai2d_input_size[0]],[1,3,self.model_input_size[1],self.model_input_size[0]])
```

4. The post-processing function for the model output `postprocess()` is defined to convert the model output tensor into coordinates of text detection bounding boxes, enabling text region extraction.

```python
    def postprocess(self,results):
        with ScopedTiming("postprocess",self.debug_mode > 0):
            hwc_array=self.chw2hwc(self.cur_img)
            det_boxes = aicube.ocr_post_process(results[0][:,:,:,0].reshape(-1), hwc_array.reshape(-1),self.model_input_size,self.rgb888p_size, self.mask_threshold, self.box_threshold)
            return det_boxes
```

5. The `chw2hwc()` function is defined to convert the model input format from `CHW` to `HWC` for the post-processing function to process raw image data.

```python
    def chw2hwc(self,features):
        ori_shape = (features.shape[0], features.shape[1], features.shape[2])
        c_hw_ = features.reshape((ori_shape[0], ori_shape[1] * ori_shape[2]))
        hw_c_ = c_hw_.transpose()
        new_array = hw_c_.copy()
        hwc_array = new_array.reshape((ori_shape[1], ori_shape[2], ori_shape[0]))
        del c_hw_
        del hw_c_
        del new_array
        return hwc_array
```

6. The `draw_detection_result()` function is defined to draw detected text boxes on the display and scale them according to the input image and display size.

```python
def draw_detection_result(pl, det_res, rgb888p_size, display_size):
    pl.osd_img.clear()
    if not det_res:
        return

    for det in det_res:
        box_coords = det[1]
        for i in range(4):
            x1 = box_coords[(i * 2)] / rgb888p_size[0] * display_size[0]
            y1 = box_coords[(i * 2 + 1)] / rgb888p_size[1] * display_size[1]
            x2 = box_coords[((i + 1) * 2) % 8] / rgb888p_size[0] * display_size[0]
            y2 = box_coords[((i + 1) * 2 + 1) % 8] / rgb888p_size[1] * display_size[1]
            pl.osd_img.draw_line((int(x1), int(y1), int(x2), int(y2)), color=(255, 0, 0, 255), thickness=5)
```

7. The main program initializes the display device, the `PipeLine` object, and the OCR detector. Then the program enters the main loop to capture camera images in real time, perform text detection, and draw results while ensuring resource release.

```python
if __name__=="__main__":
    # === Parameter Configuration ===
    ocr_det_kmodel_path="/sdcard/examples/kmodel/ocr_det_int16.kmodel"

    # AI processing and model input resolution
    rgb888p_size=[640,360]
    ocr_det_input_size=[640,640]

    # Detection thresholds
    mask_threshold=0.25
    box_threshold=0.3

    # === Display Mode Settings ===
    display_mode = "jd9852"
    print("Display mode: LCD")
    Display.init(Display.JD9852, width=320, height=240, to_ide=True)

    # === Initialization Process ===
    lcd_backlight = Pin(25, Pin.OUT, drive=7)
    lcd_backlight.value(1)
    # Initialize PipeLine, which manages camera and display
    pl=PipeLine(rgb888p_size=rgb888p_size,display_mode=display_mode)
    pl.create()
    display_size=pl.get_display_size()

    # Initialize OCR detector (no longer need main scheduler OCRDetRec)
    ocr_det = OCRDetectionApp(ocr_det_kmodel_path, model_input_size=ocr_det_input_size, mask_threshold=mask_threshold, box_threshold=box_threshold, rgb888p_size=rgb888p_size, display_size=display_size)
    ocr_det.config_preprocess()

    # === Main Loop ===
    try:
        while True:
            with ScopedTiming("total",1):
                # 1. Get current frame from camera
                img = pl.get_frame()

                # 2. Perform text detection on current frame (no recognition step)
                det_results = ocr_det.run(img)

                # 3. Draw detection results (only draw red boxes)
                draw_detection_result(pl, det_results, rgb888p_size, display_size)

                # 4. Display final image
                pl.show_image()

                gc.collect()
    except Exception as e:
        print(f"Program exception occurred: {e}")
    finally:
        # === Resource Release ===
        ocr_det.deinit()
        pl.destroy()
        print("Program exited and all resources have been released.")

```



### 5.5.3 OCR Recognition

#### 5.5.3.1 Experiment Overview

This experiment implements real-time OCR text detection and recognition based on the K230 vision module. The system captures video stream through the camera, detects text regions in the image, then inputs the detected text regions into the recognition model to obtain text content, and finally draws text boxes and recognition results on the display to achieve complete real-time OCR visualization.

#### 5.5.3.2 Program Execution and Download

Locate the file **02_ocr_rec.py** in the folder [02 Source Code](https://drive.google.com/drive/folders/1eqInhBoLpbTMrqxdmz83lC7QGPyFAf_X?usp=sharing) in the same directory as this document. For download steps, refer to [5.5.1 Program Download](#anther5.5.1).

#### 5.5.3.3 Program Outcome

The text is precisely enclosed by a blue rectangular frame. The frame firmly conforms to the actual outline of the text. Even when the text is slanted, the program displays the recognized text in blue font above or near the blue frame almost simultaneously with the enclosure.

<img class="common_img" src="../_static/media/chapter_5/section_18/media/image13.png"  />

#### 5.5.3.4 Program Analysis

1. The program imports required libraries and modules to provide basic functions for image acquisition, display, AI inference, and data processing.

```python
from libs.PipeLine import PipeLine
from libs.AIBase import AIBase
from libs.AI2D import Ai2d
from libs.Utils import *
import os,sys,ujson,gc,math
from media.media import *
import nncase_runtime as nn
import ulab.numpy as np
import image
import aicube
from machine import Pin
from media.display import Display
```

2.  The OCR text detection class `OCRDetectionApp` is defined. It initializes model path, input size, threshold as well as display size and sets AI2D data format for text region detection.

```python
class OCRDetectionApp(AIBase):
    def __init__(self,kmodel_path,model_input_size,mask_threshold=0.5,box_threshold=0.2,rgb888p_size=[224,224],display_size=[1920,1080],debug_mode=0):
        super().__init__(kmodel_path,model_input_size,rgb888p_size,debug_mode)
        self.kmodel_path=kmodel_path
        self.model_input_size=model_input_size
        self.mask_threshold=mask_threshold
        self.box_threshold=box_threshold
        self.rgb888p_size=[ALIGN_UP(rgb888p_size[0],16),rgb888p_size[1]]
        self.display_size=[ALIGN_UP(display_size[0],16),display_size[1]]
        self.debug_mode=debug_mode
        self.ai2d=Ai2d(debug_mode)
        self.ai2d.set_ai2d_dtype(nn.ai2d_format.NCHW_FMT,nn.ai2d_format.NCHW_FMT,np.uint8, np.uint8)
```

3. The `config_preprocess` method is defined to pad, scale, and convert input images into the model input format to prepare data for inference.

```python
    def config_preprocess(self,input_image_size=None):
        with ScopedTiming("set preprocess config",self.debug_mode > 0):
            ai2d_input_size=input_image_size if input_image_size else self.rgb888p_size
            top,bottom,left,right,_=letterbox_pad_param(self.rgb888p_size,self.model_input_size)
            self.ai2d.pad([0,0,0,0,top,bottom,left,right], 0, [0,0,0])
            self.ai2d.resize(nn.interp_method.tf_bilinear, nn.interp_mode.half_pixel)
            self.ai2d.build([1,3,ai2d_input_size[1],ai2d_input_size[0]],[1,3,self.model_input_size[1],self.model_input_size[0]])
```

4. The `postprocess` method is defined to convert model output results into text detection box coordinates for text region extraction.

```python
    def postprocess(self,results):
        with ScopedTiming("postprocess",self.debug_mode > 0):
            hwc_array=self.chw2hwc(self.cur_img)
            det_boxes = aicube.ocr_post_process(results[0][:,:,:,0].reshape(-1), hwc_array.reshape(-1),self.model_input_size,self.rgb888p_size, self.mask_threshold, self.box_threshold)
            return det_boxes
```

5. The `chw2hwc` method is defined to convert the image channel format from CHW to HWC for post-processing calculations.

```python
    def chw2hwc(self,features):
        ori_shape = (features.shape[0], features.shape[1], features.shape[2])
        c_hw_ = features.reshape((ori_shape[0], ori_shape[1] * ori_shape[2]))
        hw_c_ = c_hw_.transpose()
        new_array = hw_c_.copy()
        hwc_array = new_array.reshape((ori_shape[1], ori_shape[2], ori_shape[0]))
        del c_hw_
        del hw_c_
        del new_array
        return hwc_array
```

6. The program defines an OCR text recognition class `OCRRecognitionApp` and then initializes the model path, input size and dictionary file, thus implementing the character recognition function for text regions.

```python
class OCRRecognitionApp(AIBase):
    def __init__(self,kmodel_path,model_input_size,dict_path,rgb888p_size=[1920,1080],display_size=[1920,1080],debug_mode=0):
        super().__init__(kmodel_path,model_input_size,rgb888p_size,debug_mode)
        self.kmodel_path=kmodel_path
        self.model_input_size=model_input_size
        self.dict_path=dict_path
        self.rgb888p_size=[ALIGN_UP(rgb888p_size[0],16),rgb888p_size[1]]
        self.display_size=[ALIGN_UP(display_size[0],16),display_size[1]]
        self.debug_mode=debug_mode
        self.dict_word=None
        self.read_dict()
        self.ai2d=Ai2d(debug_mode)
        self.ai2d.set_ai2d_dtype(nn.ai2d_format.RGB_packed,nn.ai2d_format.NCHW_FMT,np.uint8, np.uint8)
```

7. The `config_preprocess()` and `postprocess()` methods are defined to scale the text region image and parse the inference output, achieving OCR recognition.

```python
    def config_preprocess(self,input_image_size=None,input_np=None):
        with ScopedTiming("set preprocess config",self.debug_mode > 0):
            ai2d_input_size=input_image_size if input_image_size else self.rgb888p_size
            top,bottom,left,right,_=letterbox_pad_param(ai2d_input_size,self.model_input_size)
            self.ai2d.pad([0,0,0,0,top,bottom,left,right], 0, [0,0,0])
            self.ai2d.resize(nn.interp_method.tf_bilinear, nn.interp_mode.half_pixel)
            self.ai2d.build([input_np.shape[0],input_np.shape[1],input_np.shape[2],input_np.shape[3]],[1,3,self.model_input_size[1],self.model_input_size[0]])

    def postprocess(self,results):
        with ScopedTiming("postprocess",self.debug_mode > 0):
            preds = np.argmax(results[0], axis=2).reshape((-1))
            output_txt = ""
            for i in range(len(preds)):
                if preds[i] != (len(self.dict_word) - 1) and (not (i > 0 and preds[i - 1] == preds[i])):
                    output_txt = output_txt + self.dict_word[preds[i]]
            return output_txt
```

8. The program defines the `read_dict()` method to read the OCR character dictionary file and store character mappings in `dict_word` for character conversion of model outputs.

```python
    def read_dict(self):
        if self.dict_path!="":
            with open(self.dict_path, 'r', encoding='gb2312') as file:
                line_one = file.read(100000)
                line_list = line_one.split("\n")
            self.dict_word = {num: char.strip() for num, char in enumerate(line_list)}
```

9. The program defines `OCRDetRec` integration class to combine the detector and recognizer for a complete OCR pipeline including detection, recognition and result drawing functions.

```python
class OCRDetRec:
    def __init__(self,ocr_det_kmodel,ocr_rec_kmodel,det_input_size,rec_input_size,dict_path,mask_threshold=0.25,box_threshold=0.3,rgb888p_size=[1920,1080],display_size=[1920,1080],debug_mode=0):
        self.ocr_det_kmodel=ocr_det_kmodel
        self.ocr_rec_kmodel=ocr_rec_kmodel
        self.det_input_size=det_input_size
        self.rec_input_size=rec_input_size
        self.dict_path=dict_path
        self.mask_threshold=mask_threshold
        self.box_threshold=box_threshold
        self.rgb888p_size=[ALIGN_UP(rgb888p_size[0],16),rgb888p_size[1]]
        self.display_size=[ALIGN_UP(display_size[0],16),display_size[1]]
        self.debug_mode=debug_mode
        self.ocr_det=OCRDetectionApp(self.ocr_det_kmodel,model_input_size=self.det_input_size,mask_threshold=self.mask_threshold,box_threshold=self.box_threshold,rgb888p_size=self.rgb888p_size,display_size=self.display_size,debug_mode=0)
        self.ocr_rec=OCRRecognitionApp(self.ocr_rec_kmodel,model_input_size=self.rec_input_size,dict_path=self.dict_path,rgb888p_size=self.rgb888p_size,display_size=self.display_size)
        self.ocr_det.config_preprocess()
```

10. The program defines the `run()` method to perform OCR detection and recognition on input images and returns bounding box coordinates and recognized text results.

```python
    def run(self,input_np):
        det_res=self.ocr_det.run(input_np)
        boxes=[]
        ocr_res=[]
        for det in det_res:
            self.ocr_rec.config_preprocess(input_image_size=[det[0].shape[2],det[0].shape[1]],input_np=det[0])
            ocr_str=self.ocr_rec.run(det[0])
            ocr_res.append(ocr_str)
            boxes.append(det[1])
            gc.collect()
        return boxes,ocr_res
```

11. The `draw_result()` method is defined to draw detection boxes and recognition results on the display for OCR visualization.

```python
    def draw_result(self,pl,det_res,rec_res):
        pl.osd_img.clear()
        if det_res:
            for j in range(len(det_res)):
                for i in range(4):
                    x1 = det_res[j][(i * 2)] / self.rgb888p_size[0] * self.display_size[0]
                    y1 = det_res[j][(i * 2 + 1)] / self.rgb888p_size[1] * self.display_size[1]
                    x2 = det_res[j][((i + 1) * 2) % 8] / self.rgb888p_size[0] * self.display_size[0]
                    y2 = det_res[j][((i + 1) * 2 + 1) % 8] / self.rgb888p_size[1] * self.display_size[1]
                    pl.osd_img.draw_line((int(x1), int(y1), int(x2), int(y2)), color=(255, 0, 0, 255),thickness=5)

                text_x = det_res[j][0] / self.rgb888p_size[0] * self.display_size[0]
                text_y = det_res[j][1] / self.rgb888p_size[1] * self.display_size[1] - 32
                if text_y < 0: text_y = 0
                pl.osd_img.draw_string_advanced(int(text_x),int(text_y),32,rec_res[j],color=(0,0,255))
```

12. The main program initializes the display device, the `PipeLine` object, and the `OCRDetRec` class. In the loop, the program acquires images in real time, performs OCR, and displays the results before releasing resources.

```python
if __name__=="__main__":
    # AI model paths
    ocr_det_kmodel_path="/sdcard/examples/kmodel/ocr_det_int16.kmodel"
    ocr_rec_kmodel_path="/sdcard/examples/kmodel/ocr_rec_int16.kmodel"
    dict_path="/sdcard/examples/utils/dict.txt"

    # AI model parameters
    rgb888p_size=[640,360]
    ocr_det_input_size=[640,640]
    ocr_rec_input_size=[512,32]
    mask_threshold=0.25
    box_threshold=0.3

    # Set display mode based on the selection at the top
    display_mode = "jd9852"
    print("Display Mode: LCD")
    Display.init(Display.JD9852, width=320, height=240, to_ide=True)

    lcd_backlight = Pin(25, Pin.OUT, drive=7)
    lcd_backlight.value(1)
    # Initialize the media pipeline
    pl=PipeLine(rgb888p_size=rgb888p_size,display_mode=display_mode)
    pl.create()
    display_size=pl.get_display_size()

    # Initialize the OCR main class
    ocr=OCRDetRec(ocr_det_kmodel_path,ocr_rec_kmodel_path,det_input_size=ocr_det_input_size,rec_input_size=ocr_rec_input_size,dict_path=dict_path,mask_threshold=mask_threshold,box_threshold=box_threshold,rgb888p_size=rgb888p_size,display_size=display_size)

    # Start the main loop
    try:
        while True:
            with ScopedTiming("total",1):
                img=pl.get_frame()
                boxes, rec_results = ocr.run(img)
                ocr.draw_result(pl, boxes, rec_results)
                pl.show_image()
                gc.collect()
    except Exception as e:
        print(f"An exception occurred: {e}")
    finally:
        ocr.ocr_det.deinit()
        ocr.ocr_rec.deinit()
        pl.destroy()
        print("Program exited and resources released.")
```

## 5.6 YOLOv8 & YOLOv11

<p id ="anther5.6.1"></p>

### 5.6.1 Program Download (Must Read)

#### 5.6.1.1 Preparations

- **Module Connection**

1) Connect the WonderMK vision module to the PC using a Type-C data cable as shown in the following figure.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image1.png" width="500px"  />

2) Double-click to open CanMV IDE K230.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image3.png"  />

3) Click the connection button in the lower left corner

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image4.png"  />

4) After successful connection, the icon shown below appears in the lower left corner of the CanMV IDE software.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image5.png"  />

If the connection exceeds 10 seconds, it is a connection failure. Click the cancel button, and the following pop-up window appears. Click **OK**. Recheck the connection.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image6.png"  />

#### 5.6.1.2 Program Execution and Download

The WonderMK vision module program supports two operating modes: online operation and offline operation. The following uses the script **FPIOA.py** as an example.

**Online operation**:
After connection, drag the script to the code editing area of CanMV IDE K230. Then click the run button <img   src="../_static/media/chapter_2/section_1/media/image7.png"   class="inline-icon" />  at the bottom left corner to execute the program online, as shown in the figure below.

> [!Note]
>
> **If the above program runs, the program will be lost after disconnection or shutdown and will not be saved to the vision module.**

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image8.png"  />

**Offline operation:**

1. After connection, drag the script to the CanMV IDE K230 code editing area. Click **Tools** on the toolbar and select **Save open script to CanMV Board (as main.py)** as shown below.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image9.png"  />

2. Then click **Yes**.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image10.png"  />

3. After successful writing, a prompt appears. Click **OK** to save the MicroPython file to the WonderMK vision module.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image11.png"  />

With this download method, the WonderMK vision module will run the MicroPython file after power-on, enabling offline operation without connection.

### 5.6.2 Self-Learning Feature

#### 5.6.2.1 Experiment Overview

This experiment implements a self-learning feature collection and recognition system based on the K230 vision module. The system captures real-time images via a camera, extracts features from designated areas, and saves the features as binary files for subsequent recognition. Self-learning of multiple categories of objects is enabled by pressing buttons to start collection or switch categories.

#### 5.6.2.2 Program Execution and Download

Find the file **01_self_learning.py** in the [02 Source Code](https://drive.google.com/drive/folders/15vRvlCrIxEPB3lCAyo2VVUwP30U6iK5T?usp=sharing) folder in the same directory as this document. For the download steps, refer to [5.6.1 Program Download](#anther5.6.1).

#### 5.6.2.3 Program Outcome

After the program runs, feature acquisition can be initiated via a key. The acquisition area is marked with a purple rectangle on the display and prompt information is displayed in real time. After acquisition, the input image can be recognized, displaying the category most similar to the saved features along with the similarity score, thus achieving real-time self-learning and recognition visualization.

<img class="common_img" src="../_static/media/chapter_5/section_19/media/image21.png" width="500px" />

**Original Image:**

<img class="common_img" src="../_static/media/chapter_5/section_19/media/image20.png" width="500px" />

#### 5.6.2.4 Program Analysis

1. The program imports required modules and libraries to provide image processing, display control, AI inference, and hardware interface functions.

```python
from libs.PipeLine import PipeLine
from libs.AIBase import AIBase
from libs.AI2D import Ai2d
from libs.Utils import *
import os, sys, ujson, gc, math, uos
from media.media import *
from media.display import Display
import nncase_runtime as nn
import ulab.numpy as np
import image
import aicube
from machine import Pin
from machine import FPIOA
import time
```

2. The `SelfLearningApp` application class is initialized, and a cropping frame is defined during the class initialization. A fixed 400 × 400 cropping frame is adopted to improve recognition accuracy, enabling the program to focus solely on a small central region of the frame.

```python
class SelfLearningApp(AIBase):
    def __init__(self,kmodel_path,model_input_size,labels,top_k,threshold,features_save_path,rgb888p_size=[224,224],display_size=[1920,1080],debug_mode=0):
        super().__init__(kmodel_path,model_input_size,rgb888p_size,debug_mode)
        self.kmodel_path=kmodel_path
        self.model_input_size=model_input_size
        self.labels=labels
        self.features_save_path=features_save_path
        self.database_path=features_save_path+"features/"
        self.rgb888p_size=[ALIGN_UP(rgb888p_size[0],16),rgb888p_size[1]]
        self.display_size=[ALIGN_UP(display_size[0],16),display_size[1]]
        self.debug_mode=debug_mode
        self.threshold = threshold
        self.top_k = top_k
        self.features=[2,2]
        self.time_one=60
        self.time_all = 0
        self.time_now = 0
        self.category_index = 0
        # For input resolution 1280x720, crop frame is recommended 400x400
        self.crop_w = 400
        self.crop_h = 400
        self.crop_x = self.rgb888p_size[0] / 2.0 - self.crop_w / 2.0
        self.crop_y = self.rgb888p_size[1] / 2.0 - self.crop_h / 2.0
        self.crop_x_osd=0
        self.crop_y_osd=0
        self.crop_w_osd=0
        self.crop_h_osd=0
        self.ai2d=Ai2d(debug_mode)
        self.ai2d.set_ai2d_dtype(nn.ai2d_format.NCHW_FMT,nn.ai2d_format.NCHW_FMT,np.uint8, np.uint8)
        self.learning = False
        self.need_press_to_start = True
        self.data_init()
```

3. `config_preprocess` image preprocessing and feature extraction (Preprocessing & Inference): The hardware accelerator (AI2D) is used to perform three operations: **crop** the central region -> **resize** to the model-specified resolution of 224 × 224 -> **format conversion**.

```python
def config_preprocess(self,input_image_size=None):
    with ScopedTiming("set preprocess config",self.debug_mode > 0):
        ai2d_input_size=input_image_size if input_image_size else self.rgb888p_size
        self.ai2d.crop(int(self.crop_x),int(self.crop_y),int(self.crop_w),int(self.crop_h))
        self.ai2d.resize(nn.interp_method.tf_bilinear, nn.interp_mode.half_pixel)
        self.ai2d.build([1,3,ai2d_input_size[1],ai2d_input_size[0]],[1,3,self.model_input_size[1],self.model_input_size[0]])
```

4. The `draw_result` and the button interaction logic are defined. For example, the key is pressed to first start learning apple, then pressed again to learn banana. After completing learning of all categories, the program starts recognizing the object in the 400 x 400 cropping box in the center of the screen and displays it.

```python
 def draw_result(self,pl,feature):
    pl.osd_img.clear()
    with ScopedTiming("display_draw",self.debug_mode >0):
        # Draw cropping box (center recognition area)
        pl.osd_img.draw_rectangle(self.crop_x_osd,self.crop_y_osd, self.crop_w_osd, self.crop_h_osd, color=(255, 255, 0, 255), thickness = 2)

        if self.need_press_to_start:
            pl.osd_img.draw_string_advanced(10, 10, 20, "Press the key to start learning", color=(255,255,0,0))
        else:
            if self.learning:
                if (self.category_index < len(self.labels)):
                    pl.osd_img.draw_string_advanced(10, 10, 20,
                        "Collecting features: " + self.labels[self.category_index],
                        color=(255,255,0,0))

                    with open(self.database_path + self.labels[self.category_index] + "_" + str(int(self.time_now-1) // self.time_one) + ".bin", 'wb') as f:
                        f.write(feature.tobytes())
                    self.time_now += 1
                    if (self.time_now // self.time_one == self.features[self.category_index]):
                        self.category_index += 1
                        self.time_all -= self.time_now
                        self.time_now = 0
                        self.learning = False
                else:
                    self.learning = False
                    pl.osd_img.draw_string_advanced(10, 10, 20, "Feature collection for all categories completed", color=(255,255,0,0))
            else:
                if self.category_index < len(self.labels):
                    pl.osd_img.draw_string_advanced(10, 10, 20, f"Press the key to learn:{self.labels[self.category_index]}", color=(255,255,0,0))
                else:
                    results_learn = []
                    list_features = os.listdir(self.database_path)
                    for feature_name in list_features:
                        with open(self.database_path + feature_name, 'rb') as f:
                            data = f.read()
                        save_vec = np.frombuffer(data, dtype=np.float)
                        score = self.getSimilarity(feature, save_vec)
                        if (score > self.threshold):
                            res = feature_name.split("_")
                            is_same = False
                            for r in results_learn:
                                if (r["category"] ==  res[0]):
                                    if (r["score"] < score):
                                        r["bin_file"] = feature_name
                                        r["score"] = score
                                    is_same = True
                            if (not is_same):
                                if(len(results_learn) < self.top_k):
                                    evec = {}
                                    evec["category"] = res[0]
                                    evec["score"] = score
                                    evec["bin_file"] = feature_name
                                    results_learn.append( evec )
                                    results_learn = sorted(results_learn, key=lambda x: -x["score"])
                                else:
                                    if( score <= results_learn[self.top_k-1]["score"] ):
                                        continue
                                    else:
                                        evec = {}
                                        evec["category"] = res[0]
                                        evec["score"] = score
                                        evec["bin_file"] = feature_name
                                        results_learn.append( evec )
                                        results_learn = sorted(results_learn, key=lambda x: -x["score"])
                                        results_learn.pop()

                    # Modification: format score to two decimal places (.2f)
                    draw_y = 25
                    for r in results_learn:
                        # Use f-string for formatted output, ensure always two decimal places
                        display_text = f"{r['category']} : {r['score']:.2f}"
                        pl.osd_img.draw_string_advanced(10, draw_y, 25, display_text, color=(255,255,0,0))
                        draw_y += 25
 def getSimilarity(self,output_vec,save_vec):
        tmp = sum(output_vec * save_vec)
        mold_out = np.sqrt(sum(output_vec * output_vec))
        mold_save = np.sqrt(sum(save_vec * save_vec))
        return tmp / (mold_out * mold_save)
```

5. Main loop and key Interaction: The program loads the self-learning model, turns on the screen, and continuously monitors key presses to capture frames. Then the PipeLine is used to draw and display detected object types on the screen. Finally, the program calls the `gc` library to release and free resources.

```python
if __name__=="__main__":
    rgb888p_size=[1280,720]
    kmodel_path="/sdcard/examples/kmodel/recognition.kmodel"
    features_save_path="/sdcard/examples/utils/"
    model_input_size=[224,224]
    labels=["Apple","Banana"]
    top_k=3
    threshold=0.7
    display_mode = "jd9852"
    lcd_backlight = Pin(25, Pin.OUT, drive=7)
    lcd_backlight.value(1)

    pl = PipeLine(rgb888p_size=rgb888p_size, display_mode=display_mode)
    pl.create()

    display_size = pl.get_display_size()

    sl = SelfLearningApp(kmodel_path, model_input_size=model_input_size, labels=labels, top_k=top_k,
                         threshold=threshold, features_save_path=features_save_path,
                         rgb888p_size=rgb888p_size, display_size=display_size, debug_mode=0)

    sl.config_preprocess()

    fpioa = FPIOA()
    fpioa.set_function(21, FPIOA.GPIO21)
    KEY = Pin(21, Pin.IN, Pin.PULL_UP)

    last_pressed_time_ms = 0
    debounce_ms = 50

    try:
        while True:
            with ScopedTiming("total",1):
                img=pl.get_frame()
                res=sl.run(img)

                current_time_ms = time.ticks_ms()
                if KEY.value() == 0:
                    if time.ticks_diff(current_time_ms, last_pressed_time_ms) > debounce_ms:
                        if sl.need_press_to_start:
                            sl.start_learning()
                        elif not sl.learning and sl.category_index < len(sl.labels):
                            sl.next_category()
                        last_pressed_time_ms = current_time_ms
                        while KEY.value() == 0:
                            time.sleep_ms(10)

                sl.draw_result(pl,res)
                pl.show_image()
                gc.collect()

    except KeyboardInterrupt:
        print("Program interrupted by user, exiting...")
    finally:
            try:
                # Clean feature folder
                features_files = os.listdir(sl.database_path)
                for file in features_files:
                    os.remove(sl.database_path + file)
                os.rmdir(sl.database_path)
            except OSError:
                pass
            except Exception as e:
                print("Error cleaning folder:", e)

            print("Releasing hardware resources...")
            try:
                if 'sl' in locals():
                    sl.deinit()
                    del sl  # Explicitly destroy object
            except Exception as e:
                print("AIBase release ignored:", e)

            try:
                if 'pl' in locals():
                    pl.destroy()
                    del pl  # Explicitly destroy object
            except Exception as e:
                print("Pipeline release ignored:", e)

            # Before the program completely exits, manually call a deep garbage collection and give the underlying 100ms reaction time
            print("Performing deep garbage collection...")
            gc.collect()
            time.sleep_ms(100)

            print("Program exited safely.")
```



### 5.6.3 Item Detection

#### 5.6.3.1 Experiment Overview

This experiment is based on the K230 vision platform and YOLOv8 item detection model to achieve real-time multi-target recognition and visual display in the camera image. The system uses Ai2D for image preprocessing, loads kmodel with NNCase for inference, and outputs detection results via LCD, HDMI, or IDE virtual display. It is a complete embedded AI vision detection pipeline experiment.

#### 5.6.3.2 Program Execution and Download

Locate the file **02_Item_detection.py** in the [02 Source Code](https://drive.google.com/drive/folders/15vRvlCrIxEPB3lCAyo2VVUwP30U6iK5T?usp=sharing) folder in the same directory as this document. For the download steps, refer to [5.6.1 Program Download](#anther5.6.1).

#### 5.6.3.3 Program Outcome

After the program, press the key to trigger item detection and recognition. The recognition results are displayed as annotations on the image and compared against a known model to identify the item.

<img class="common_img" src="../_static/media/chapter_5/section_20/media/image13.png" width="500px" />

The sample program is based on YOLOv8n and supports recognition of 80 objects. For details, refer to:

<img class="common_img" src="../_static/media/chapter_5/section_20/media/image14.png"  />

Original Image:

<img class="common_img" src="../_static/media/chapter_5/section_20/media/image15.png"  width="500px"/>

#### 5.6.3.4 Program Analysis

1. This section of code primarily handles library file import and display mode selection variable definition. It provides the dependency environment for subsequent AI inference, image processing, display control, and hardware interfaces. 

```python
from libs.PipeLine import PipeLine
from libs.AIBase import AIBase
from libs.AI2D import Ai2d
from libs.Utils import *
import os,sys,ujson,gc,math
from media.media import *
import nncase_runtime as nn
import ulab.numpy as np
import image
import aidemo
from machine import Pin
```

2. This class inherits from `AIBase` and encapsulates the YOLOv8 object detection pipeline. The constructor initializes the model path, class labels, thresholds, input and output resolutions, color table, and Ai2D preprocessing object. It is the core class for the entire detection task.

```python
class ObjectDetectionApp(AIBase):
    def __init__(self,kmodel_path,labels,model_input_size,max_boxes_num,confidence_threshold=0.5,nms_threshold=0.2,rgb888p_size=[224,224],display_size=[1920,1080],debug_mode=0):
        super().__init__(kmodel_path,model_input_size,rgb888p_size,debug_mode)
        self.kmodel_path=kmodel_path
        self.labels=labels
        # Model input resolution
        self.model_input_size=model_input_size
        # Threshold settings
        self.confidence_threshold=confidence_threshold
        self.nms_threshold=nms_threshold
        self.max_boxes_num=max_boxes_num
        # Image resolution provided by sensor to AI
        self.rgb888p_size=[ALIGN_UP(rgb888p_size[0],16),rgb888p_size[1]]
        # Display resolution
        self.display_size=[ALIGN_UP(display_size[0],16),display_size[1]]
        self.debug_mode=debug_mode
        # Preset color values for detection boxes
        self.color_four=get_colors(len(self.labels))
        # Width-height scaling factor
        self.x_factor = float(self.rgb888p_size[0])/self.model_input_size[0]
        self.y_factor = float(self.rgb888p_size[1])/self.model_input_size[1]
        # Ai2d instance, used for model preprocessing
        self.ai2d=Ai2d(debug_mode)
        # Set the input and output format and type of Ai2d
        self.ai2d.set_ai2d_dtype(nn.ai2d_format.NCHW_FMT,nn.ai2d_format.NCHW_FMT,np.uint8, np.uint8)
```

3. This function configures the model preprocessing pipeline by setting the `input_image_size` parameter and building an Ai2D computation graph to scale the camera input size to the model input size.

```python
def config_preprocess(self,input_image_size=None):
    with ScopedTiming("set preprocess config",self.debug_mode > 0):
        # Initialize the ai2d preprocessing configuration. The default size is the sensor size given to AI. You can modify the input size by setting input_image_size.
        ai2d_input_size=input_image_size if input_image_size else self.rgb888p_size
        top,bottom,left,right,self.scale=letterbox_pad_param(self.rgb888p_size,self.model_input_size)
        # Configure padding preprocessing
        self.ai2d.pad([0,0,0,0,top,bottom,left,right], 0, [128,128,128])
        self.ai2d.resize(nn.interp_method.tf_bilinear, nn.interp_mode.half_pixel)
        self.ai2d.build([1,3,ai2d_input_size[1],ai2d_input_size[0]],[1,3,self.model_input_size[1],self.model_input_size[0]])
```

4. This function performs post-processing on the YOLOv8 output and finally outputs filtered detection box data.

```python
# Custom postprocessing for current task
    def postprocess(self,results):
        with ScopedTiming("postprocess",self.debug_mode > 0):
            new_result=results[0][0].transpose()
            det_res = aidemo.yolov8_det_postprocess(new_result.copy(),[self.rgb888p_size[1],self.rgb888p_size[0]],[self.model_input_size[1],self.model_input_size[0]],[self.display_size[1],self.display_size[0]],len(self.labels),self.confidence_threshold,self.nms_threshold,self.max_boxes_num)
            return det_res
```

5. This section of code instantiates the object recognition model and configures pre-processing, then in the main loop continuously captures images, performs inference, draws segmentation results, refreshes the display, and outputs frame rate information, finally releasing all resources upon exception or exit.

```py
if __name__=="__main__":
    # Add display mode, default is hdmi, optional: hdmi/lcd/lt9611/st7701/hx8399/nt35516/nt35532/gc9503/aml020t/jd9852/ili9806/virt; where hdmi defaults to lt9611, lcd defaults to st7701
    display_mode = "jd9852"
    lcd_backlight = Pin(25, Pin.OUT, drive=7)
    lcd_backlight.value(1)
    # Display resolution, None means using the default resolution of the current display; when using virt, you can manually set it here, e.g., [800, 480]
    display_size=None
    rgb888p_size=[224,224]
    # Model path
    kmodel_path="/sdcard/examples/kmodel/yolov8n_224.kmodel"
    labels = ["person", "bicycle", "car", "motorcycle", "airplane", "bus", "train", "truck", "boat", "traffic light", "fire hydrant", "stop sign", "parking meter", "bench", "bird", "cat", "dog", "horse", "sheep", "cow", "elephant", "bear", "zebra", "giraffe", "backpack", "umbrella", "handbag", "tie", "suitcase", "frisbee", "skis", "snowboard", "sports ball", "kite", "baseball bat", "baseball glove", "skateboard", "surfboard", "tennis racket", "bottle", "wine glass", "cup", "fork", "knife", "spoon", "bowl", "banana", "apple", "sandwich", "orange", "broccoli", "carrot", "hot dog", "pizza", "donut", "cake", "chair", "couch", "potted plant", "bed", "dining table", "toilet", "tv", "laptop", "mouse", "remote", "keyboard", "cell phone", "microwave", "oven", "toaster", "sink", "refrigerator", "book", "clock", "vase", "scissors", "teddy bear", "hair drier", "toothbrush"]
    # Other parameter settings
    confidence_threshold = 0.3
    nms_threshold = 0.4
    max_boxes_num = 30
    # Initialize PipeLine, rgb888p_size is the image resolution passed to AI, display_size is the display resolution
    pl=PipeLine(rgb888p_size=rgb888p_size,display_mode=display_mode, display_size=display_size)
    # Create PipeLine, you can pass sensor_id to select the camera as needed, e.g., pl.create(sensor_id=2)
    pl.create()
    display_size=pl.get_display_size()
    # Initialize custom object detection instance
    ob_det=ObjectDetectionApp(kmodel_path,labels=labels,model_input_size=[224,224],max_boxes_num=max_boxes_num,confidence_threshold=confidence_threshold,nms_threshold=nms_threshold,rgb888p_size=rgb888p_size,display_size=display_size,debug_mode=0)
    ob_det.config_preprocess()
    while True:
        with ScopedTiming("total",1):
            # Get current frame data
            img=pl.get_frame()
            # Inference current frame
            res=ob_det.run(img)
            # Draw result to PipeLine's osd image
            ob_det.draw_result(pl,res)
            # Display current drawing result
            pl.show_image()
            gc.collect()
    ob_det.deinit()
    pl.destroy()
```



### 5.6.4 Item Segmentation 

#### 5.6.4.1 Experiment Overview

This experiment is based on the K230 vision platform and the YOLOv8 instance segmentation model to achieve real-time detection and pixel-level segmentation of targets in the camera view. The system uses Ai2D for image preprocessing, loads the segmentation kmodel with NNCase for inference, and combines custom post-processing with OSD overlay display to realize real-time instance segmentation visualization on the embedded side.

#### 5.6.4.2 Program Execution and Download

Locate the file **03_Item_segmentation.py** in the [02 Source Code](https://drive.google.com/drive/folders/15vRvlCrIxEPB3lCAyo2VVUwP30U6iK5T?usp=sharing) folder in the same directory as this document. For the download steps, refer to [5.6.1 Program Download](#anther5.6.1).

#### 5.6.4.3 Program Outcome

The program runs to detect and identify objects. Object detection and recognition are implemented, and different items are segmented using distinct colors.

<img class="common_img" src="../_static/media/chapter_5/section_21/media/image13.png"  />

#### 5.6.4.4 Program Analysis

1. This section of code mainly completes the import of related function libraries, including AI inference, image preprocessing, display driver, sensor interface, and utility functions. It also defines the hardware control interfaces to be used later, setting up the operating environment for the entire instance segmentation system.

```python
from libs.PipeLine import PipeLine
from libs.AIBase import AIBase
from libs.AI2D import Ai2d
from libs.Utils import *
import os,sys,ujson,gc,math,random
from media.media import *
import nncase_runtime as nn
import ulab.numpy as np
import image
import aidemo
from machine import Pin
```

2. The class inherits from `AIBase` and encapsulates the complete workflow of YOLOv8 instance segmentation tasks. The constructor initializes the model path, class labels, threshold parameters, input and output resolutions, color table, and mask buffer, and creates an Ai2D object for subsequent image preprocessing.

```python
class SegmentationApp(AIBase):
    def __init__(self,kmodel_path,labels,model_input_size,confidence_threshold=0.2,nms_threshold=0.5,mask_threshold=0.5,rgb888p_size=[224,224],display_size=[1920,1080],debug_mode=0):
        super().__init__(kmodel_path,model_input_size,rgb888p_size,debug_mode)
        # Model path
        self.kmodel_path=kmodel_path
        # Segmentation category labels
        self.labels=labels
        # Model input resolution
        self.model_input_size=model_input_size
        # Confidence threshold
        self.confidence_threshold=confidence_threshold
        # NMS threshold
        self.nms_threshold=nms_threshold
        # Mask threshold
        self.mask_threshold=mask_threshold
        # Image resolution from sensor to AI
        self.rgb888p_size=[ALIGN_UP(rgb888p_size[0],16),rgb888p_size[1]]
        # Display resolution
        self.display_size=[ALIGN_UP(display_size[0],16),display_size[1]]
        self.debug_mode=debug_mode
        # Pre-set color values for detection boxes
        self.color_four=get_colors(len(self.labels))
        # Numpy array of segmentation results for aidemo post-processing interface
        self.masks=np.zeros((1,self.display_size[1],self.display_size[0],4))
        # Ai2d instance for model preprocessing
        self.ai2d=Ai2d(debug_mode)
        # Set input and output format and type of Ai2d
        self.ai2d.set_ai2d_dtype(nn.ai2d_format.NCHW_FMT,nn.ai2d_format.NCHW_FMT,np.uint8, np.uint8)
```

3. This function configures the model preprocessing pipeline. It first calculates proportional padding parameters via `center_pad_param`, then uses Ai2D to perform pad and resize operations so that the input image meets the size and aspect ratio requirements of the model.

```python
def config_preprocess(self,input_image_size=None):
    with ScopedTiming("set preprocess config",self.debug_mode > 0):
        # Initialize the ai2d preprocessing configuration. By default, the size from the sensor to the AI is used. You can modify the input size by setting input_image_size
        ai2d_input_size=input_image_size if input_image_size else self.rgb888p_size
        top,bottom,left,right,_=center_pad_param(self.rgb888p_size,self.model_input_size)
        self.ai2d.pad([0,0,0,0,top,bottom,left,right], 0, [114,114,114])
        self.ai2d.resize(nn.interp_method.tf_bilinear, nn.interp_mode.half_pixel)
        self.ai2d.build([1,3,ai2d_input_size[1],ai2d_input_size[0]],[1,3,self.model_input_size[1],self.model_input_size[0]])
```

4. This function implements the post-processing of the segmentation model. It directly calls `aidemo.segment_postprocess` to perform detection box filtering, NMS processing, and segmentation mask generation. The results are written to `self.masks` for display.

```python
def postprocess(self,results):
    with ScopedTiming("postprocess",self.debug_mode > 0):
        # The segment_postprocess interface of aidemo is used here
        seg_res = aidemo.segment_postprocess(results,[self.rgb888p_size[1],self.rgb888p_size[0]],self.model_input_size,[self.display_size[1],self.display_size[0]],self.confidence_threshold,self.nms_threshold,self.mask_threshold,self.masks)
        return seg_res

```

5. This function draws the segmentation result onto the screen OSD layer. It first converts the mask composed of a numpy array into an image overlay display. It then draws the category name and confidence text to achieve visual output.

```python
def draw_result(self,pl,seg_res):
    with ScopedTiming("display_draw",self.debug_mode >0):
        if seg_res[0]:
            pl.osd_img.clear()
            mask_img=image.Image(self.display_size[0], self.display_size[1], image.ARGB8888,alloc=image.ALLOC_REF,data=self.masks)
            pl.osd_img.copy_from(mask_img)
            dets,ids,scores = seg_res[0],seg_res[1],seg_res[2]
            for i, det in enumerate(dets):
                x1, y1, w, h = map(lambda x: int(round(x, 0)), det)
                pl.osd_img.draw_string_advanced(x1,y1-25,16, " " + self.labels[int(ids[i])] + " " + str(round(scores[i],2)) , color=self.color_four[int(ids[i])])
        else:
            pl.osd_img.clear()
```

6. The main program completes segmentation model instantiation and preprocessing configuration and continuously captures images, performs inference, draws segmentation results, and refreshes the display in the main loop.

```python
if __name__=="__main__":
    # Add display mode, default is hdmi, optional hdmi/lcd/lt9611/st7701/hx8399/nt35516/nt35532/gc9503/aml020t/jd9852/ili9806/virt; hdmi defaults to lt9611, lcd defaults to st7701
    display_mode = "jd9852"
    lcd_backlight = Pin(25, Pin.OUT, drive=7)
    lcd_backlight.value(1)
    # Display resolution, None means use the default resolution of the current display; when using virt, it can be manually set here, for example [800, 480]
    display_size=None
    # Model path
    kmodel_path="/sdcard/examples/kmodel/yolov8n_seg_320.kmodel"
    labels = ["person", "bicycle", "car", "motorcycle", "airplane", "bus", "train", "truck", "boat", "traffic light", "fire hydrant", "stop sign", "parking meter", "bench", "bird", "cat", "dog", "horse", "sheep", "cow", "elephant", "bear", "zebra", "giraffe", "backpack", "umbrella", "handbag", "tie", "suitcase", "frisbee", "skis", "snowboard", "sports ball", "kite", "baseball bat", "baseball glove", "skateboard", "surfboard", "tennis racket", "bottle", "wine glass", "cup", "fork", "knife", "spoon", "bowl", "banana", "apple", "sandwich", "orange", "broccoli", "carrot", "hot dog", "pizza", "donut", "cake", "chair", "couch", "potted plant", "bed", "dining table", "toilet", "tv", "laptop", "mouse", "remote", "keyboard", "cell phone", "microwave", "oven", "toaster", "sink", "refrigerator", "book", "clock", "vase", "scissors", "teddy bear", "hair drier", "toothbrush"]
    #Other parameter settings
    confidence_threshold = 0.2
    nms_threshold = 0.5
    mask_threshold=0.5
    rgb888p_size=[320,320]

    # Initialize PipeLine, rgb888p_size is the image resolution passed to AI, display_size is the display resolution
    pl=PipeLine(rgb888p_size=rgb888p_size,display_mode=display_mode, display_size=display_size)
    # Create PipeLine, you can pass sensor_id to select the camera as needed, e.g. pl.create(sensor_id=2)
    pl.create()
    display_size=pl.get_display_size()
    # Initialize custom YOLOv8 segmentation example
    seg=SegmentationApp(kmodel_path,labels=labels,model_input_size=[320,320],confidence_threshold=confidence_threshold,nms_threshold=nms_threshold,mask_threshold=mask_threshold,rgb888p_size=rgb888p_size,display_size=display_size,debug_mode=0)
    seg.config_preprocess()
    while True:
        with ScopedTiming("total",1):
            # Get the current frame data
            img=pl.get_frame()
            # Perform inference on the current frame
            seg_res=seg.run(img)
            # Draw the result to the PipeLine osd image
            seg.draw_result(pl,seg_res)
            # Display the current drawing result
            pl.show_image()
            gc.collect()
    seg.deinit()
    pl.destroy()
```

### 5.6.5 Object Tracking Feature

#### 5.6.5.1 Experiment Overview

This experiment is based on the K230 vision platform and the NanoTracker lightweight object tracking model to achieve real-time single object tracking on the embedded terminal. The system uses a dual-branch cropping network to extract template features and search region features. Then the tracking head network performs object location regression. Combined with button triggering and a countdown mechanism, controllable object initialization and continuous tracking functionality are realized.

#### 5.6.5.2 Program Execution and Download

Locate the file **04_object_detection.py** in the [02 Source Code](https://drive.google.com/drive/folders/15vRvlCrIxEPB3lCAyo2VVUwP30U6iK5T?usp=sharing) folder in the same directory as this document. For the download steps, refer to [5.6.1 Program Download](#anther5.6.1).

#### 5.6.5.3 Program Outcome

After the program runs, the screen displays the image feed. Press the key to learn the object as prompted on the screen. After completion, the object is framed. Moving the object shows a red rectangle always following the framed object.

<img class="common_img" src="../_static/media/chapter_5/section_22/media/image22.png" width =400  />

#### 5.6.5.4 Program Analysis  

1. This section of code imports the functional modules required by the system, including the AI inference framework, image preprocessing, display driver, utility functions, and GPIO control interface, providing underlying support for the subsequent target tracking process.

```python
from libs.PipeLine import PipeLine
from libs.AIBase import AIBase
from libs.AI2D import Ai2d
from libs.Utils import *
import os, sys, ujson, gc, math, time
from media.media import *
from media.display import Display
import nncase_runtime as nn
import ulab.numpy as np
import image
import aidemo
from machine import Pin
from machine import FPIOA
```

2. This section defines display mode selection variables and display initialization and release functions. Through `Display.init`, the output resolution is configured based on different hardware types. At program termination, resources are released through `Display.deinit`.

```python
def init_display(width, height):
    Display.init(Display.JD9852, width=width, height=height,to_ide=True)
    print("Initialize LCD display with default resolution of 800×480")

def deinit_display():
    Display.deinit()
    print("Release display resources")
```

3.  This `TrackerApp`  class is responsible for processing the initial template. When tracking an object is started, it crops the object features from the current frame as a reference for subsequent tracking.

```python
class TrackCropApp(AIBase):
    def __init__(self,kmodel_path,model_input_size,ratio_src_crop,center_xy_wh,rgb888p_size=[1280,720],display_size=[1920,1080],debug_mode=0):
        super().__init__(kmodel_path,model_input_size,rgb888p_size,debug_mode)
        self.kmodel_path=kmodel_path
        self.model_input_size=model_input_size
        self.rgb888p_size=[ALIGN_UP(rgb888p_size[0],16),rgb888p_size[1]]
        self.display_size=[ALIGN_UP(display_size[0],16),display_size[1]]
        self.debug_mode=debug_mode
        self.CONTEXT_AMOUNT = 0.5
        self.ratio_src_crop = ratio_src_crop
        self.center_xy_wh=center_xy_wh
        self.pad_crop_params=[]
        self.ai2d_pad=Ai2d(debug_mode)
        self.ai2d_pad.set_ai2d_dtype(nn.ai2d_format.NCHW_FMT,nn.ai2d_format.NCHW_FMT,np.uint8, np.uint8)
        self.ai2d_crop=Ai2d(debug_mode)
        self.ai2d_crop.set_ai2d_dtype(nn.ai2d_format.NCHW_FMT,nn.ai2d_format.NCHW_FMT,np.uint8, np.uint8)
        self.need_pad=False

    def config_preprocess(self,input_image_size=None):
        with ScopedTiming("set preprocess config",self.debug_mode > 0):
            ai2d_input_size = input_image_size if input_image_size else self.rgb888p_size
            self.pad_crop_params= self.get_padding_crop_param()
            if (self.pad_crop_params[0]!=0 or self.pad_crop_params[1]!=0 or self.pad_crop_params[2]!=0 or self.pad_crop_params[3]!=0):
                self.need_pad=True
                self.ai2d_pad.resize(nn.interp_method.tf_bilinear, nn.interp_mode.half_pixel)
                self.ai2d_pad.pad([0,0,0,0,self.pad_crop_params[0],self.pad_crop_params[1],self.pad_crop_params[2],self.pad_crop_params[3]],0,[114,114,114])
                output_size=[self.rgb888p_size[0]+self.pad_crop_params[2]+self.pad_crop_params[3],
                             self.rgb888p_size[1]+self.pad_crop_params[0]+self.pad_crop_params[1]]
                self.ai2d_pad.build([1,3,ai2d_input_size[1],ai2d_input_size[0]],
                                   [1,3,output_size[1],output_size[0]])

                self.ai2d_crop.resize(nn.interp_method.tf_bilinear, nn.interp_mode.half_pixel)
                self.ai2d_crop.crop(int(self.pad_crop_params[4]),int(self.pad_crop_params[6]),
                                    int(self.pad_crop_params[5]-self.pad_crop_params[4]+1),
                                    int(self.pad_crop_params[7]-self.pad_crop_params[6]+1))
                self.ai2d_crop.build([1,3,output_size[1],output_size[0]],
                                    [1,3,self.model_input_size[1],self.model_input_size[0]])
            else:
                self.need_pad=False
                self.ai2d_crop.resize(nn.interp_method.tf_bilinear, nn.interp_mode.half_pixel)
                self.ai2d_crop.crop(int(self.center_xy_wh[0]-self.pad_crop_params[8]/2.0),
                                    int(self.center_xy_wh[1]-self.pad_crop_params[8]/2.0),
                                    int(self.pad_crop_params[8]),
                                    int(self.pad_crop_params[8]))
                self.ai2d_crop.build([1,3,ai2d_input_size[1],ai2d_input_size[0]],
                                    [1,3,self.model_input_size[1],self.model_input_size[0]])

    def preprocess(self,input_np):
        if self.need_pad:
            pad_output=self.ai2d_pad.run(input_np).to_numpy()
            return [self.ai2d_crop.run(pad_output)]
        else:
            return [self.ai2d_crop.run(input_np)]

    def postprocess(self,results):
        with ScopedTiming("postprocess",self.debug_mode > 0):
            return results[0]

    def get_padding_crop_param(self):
        s_z = round(np.sqrt((self.center_xy_wh[2] + self.CONTEXT_AMOUNT * (self.center_xy_wh[2] + self.center_xy_wh[3])) *
                           (self.center_xy_wh[3] + self.CONTEXT_AMOUNT * (self.center_xy_wh[2] + self.center_xy_wh[3]))))
        c = (s_z + 1) / 2
        context_xmin = np.floor(self.center_xy_wh[0] - c + 0.5)
        context_xmax = int(context_xmin + s_z - 1)
        context_ymin = np.floor(self.center_xy_wh[1] - c + 0.5)
        context_ymax = int(context_ymin + s_z - 1)
        left_pad = int(max(0, -context_xmin))
        top_pad = int(max(0, -context_ymin))
        right_pad = int(max(0, int(context_xmax - self.rgb888p_size[0] + 1)))
        bottom_pad = int(max(0, int(context_ymax - self.rgb888p_size[1] + 1)))
        context_xmin += left_pad
        context_xmax += left_pad
        context_ymin += top_pad
        context_ymax += top_pad
        return [top_pad,bottom_pad,left_pad,right_pad,
                context_xmin,context_xmax,context_ymin,context_ymax,s_z]

    def deinit(self):
        with ScopedTiming("deinit",self.debug_mode > 0):
            del self.ai2d_pad
            del self.ai2d_crop
            super().deinit()
```

4. `TrackSrcApp` is a search region extraction class. During tracking, an object can move, so a larger area within the current frame must be searched. The class is responsible for extracting this search region.

```python
class TrackSrcApp(AIBase):
    def __init__(self,kmodel_path,model_input_size,ratio_src_crop,rgb888p_size=[1280,720],display_size=[1920,1080],debug_mode=0):
        super().__init__(kmodel_path,model_input_size,rgb888p_size,debug_mode)
        self.kmodel_path=kmodel_path
        self.model_input_size=model_input_size
        self.rgb888p_size=[ALIGN_UP(rgb888p_size[0],16),rgb888p_size[1]]
        self.display_size=[ALIGN_UP(display_size[0],16),display_size[1]]
        self.pad_crop_params=[]
        self.CONTEXT_AMOUNT = 0.5
        self.ratio_src_crop = ratio_src_crop
        self.debug_mode=debug_mode
        self.ai2d_pad=Ai2d(debug_mode)
        self.ai2d_pad.set_ai2d_dtype(nn.ai2d_format.NCHW_FMT,nn.ai2d_format.NCHW_FMT,np.uint8,np.uint8)
        self.ai2d_crop=Ai2d(debug_mode)
        self.ai2d_crop.set_ai2d_dtype(nn.ai2d_format.NCHW_FMT,nn.ai2d_format.NCHW_FMT,np.uint8,np.uint8)
        self.need_pad=False

    def config_preprocess(self,center_xy_wh,input_image_size=None):
        with ScopedTiming("set preprocess config",self.debug_mode > 0):
            ai2d_input_size=input_image_size if input_image_size else self.rgb888p_size
            self.pad_crop_params= self.get_padding_crop_param(center_xy_wh)
            if (self.pad_crop_params[0]!=0 or self.pad_crop_params[1]!=0 or self.pad_crop_params[2]!=0 or self.pad_crop_params[3]!=0):
                self.need_pad=True
                self.ai2d_pad.resize(nn.interp_method.tf_bilinear, nn.interp_mode.half_pixel)
                self.ai2d_pad.pad([0,0,0,0,self.pad_crop_params[0],self.pad_crop_params[1],self.pad_crop_params[2],self.pad_crop_params[3]],0,[114,114,114])
                output_size=[self.rgb888p_size[0]+self.pad_crop_params[2]+self.pad_crop_params[3],
                             self.rgb888p_size[1]+self.pad_crop_params[0]+self.pad_crop_params[1]]

                self.ai2d_pad.build([1,3,ai2d_input_size[1],ai2d_input_size[0]],
                                   [1,3,output_size[1],output_size[0]])
                self.ai2d_crop.resize(nn.interp_method.tf_bilinear, nn.interp_mode.half_pixel)
                self.ai2d_crop.crop(int(self.pad_crop_params[4]),int(self.pad_crop_params[6]),
                                    int(self.pad_crop_params[5]-self.pad_crop_params[4]+1),
                                    int(self.pad_crop_params[7]-self.pad_crop_params[6]+1))
                self.ai2d_crop.build([1,3,output_size[1],output_size[0]],
                                    [1,3,self.model_input_size[1],self.model_input_size[0]])
            else:
                self.need_pad=False
                self.ai2d_crop.resize(nn.interp_method.tf_bilinear, nn.interp_mode.half_pixel)
                self.ai2d_crop.crop(int(center_xy_wh[0]-self.pad_crop_params[8]/2.0),
                                    int(center_xy_wh[1]-self.pad_crop_params[8]/2.0),
                                    int(self.pad_crop_params[8]),
                                    int(self.pad_crop_params[8]))
                self.ai2d_crop.build([1,3,ai2d_input_size[1],ai2d_input_size[0]],
                                    [1,3,self.model_input_size[1],self.model_input_size[0]])

    def preprocess(self,input_np):
        with ScopedTiming("preprocess",self.debug_mode>0):
            if self.need_pad:
                pad_output=self.ai2d_pad.run(input_np).to_numpy()
                return [self.ai2d_crop.run(pad_output)]
            else:
                return [self.ai2d_crop.run(input_np)]

    def postprocess(self,results):
        with ScopedTiming("postprocess",self.debug_mode > 0):
            return results[0]

    def get_padding_crop_param(self,center_xy_wh):
        s_z = round(np.sqrt((center_xy_wh[2] + self.CONTEXT_AMOUNT * (center_xy_wh[2] + center_xy_wh[3])) *
                            (center_xy_wh[3] + self.CONTEXT_AMOUNT * (center_xy_wh[2] + center_xy_wh[3])))) * self.ratio_src_crop
        c = (s_z + 1) / 2
        context_xmin = np.floor(center_xy_wh[0] - c + 0.5)
        context_xmax = int(context_xmin + s_z - 1)
        context_ymin = np.floor(center_xy_wh[1] - c + 0.5)
        context_ymax = int(context_ymin + s_z - 1)
        left_pad = int(max(0, -context_xmin))
        top_pad = int(max(0, -context_ymin))
        right_pad = int(max(0, int(context_xmax - self.rgb888p_size[0] + 1)))
        bottom_pad = int(max(0, int(context_ymax - self.rgb888p_size[1] + 1)))
        context_xmin += left_pad
        context_xmax += left_pad
        context_ymin += top_pad
        context_ymax += top_pad
        return [top_pad,bottom_pad,left_pad,right_pad,
                context_xmin,context_xmax,context_ymin,context_ymax,s_z]

    def deinit(self):
        with ScopedTiming("deinit",self.debug_mode > 0):
            del self.ai2d_pad
            del self.ai2d_crop
            super().deinit()
```

5. `TrackerApp` is a tracking decision class. This class receives template features and search region features, calculates their correlation, and outputs new position of the object.

```python
class TrackerApp(AIBase):
    def __init__(self,kmodel_path,crop_input_size,thresh,rgb888p_size=[1280,720],display_size=[1920,1080],debug_mode=0):
        super().__init__(kmodel_path,rgb888p_size,debug_mode)
        self.kmodel_path=kmodel_path
        self.crop_input_size=crop_input_size
        self.thresh=thresh
        self.CONTEXT_AMOUNT = 0.5
        self.rgb888p_size=[ALIGN_UP(rgb888p_size[0],16),rgb888p_size[1]]
        self.display_size=[ALIGN_UP(display_size[0],16),display_size[1]]
        self.debug_mode=debug_mode
        self.ai2d=Ai2d(debug_mode)
        self.ai2d.set_ai2d_dtype(nn.ai2d_format.NCHW_FMT,nn.ai2d_format.NCHW_FMT,np.uint8,np.uint8)

    def config_preprocess(self,input_image_size=None):
        with ScopedTiming("set preprocess config",self.debug_mode > 0):
            pass

    def run(self,input_np_1,input_np_2,center_xy_wh):
        input_tensors=[]
        input_tensors.append(nn.from_numpy(input_np_1))
        input_tensors.append(nn.from_numpy(input_np_2))
        results=self.inference(input_tensors)
        return self.postprocess(results,center_xy_wh)

    def postprocess(self,results,center_xy_wh):
        with ScopedTiming("postprocess",self.debug_mode > 0):
            det = aidemo.nanotracker_postprocess(results[0],results[1],
                                                 [self.rgb888p_size[1],self.rgb888p_size[0]],
                                                 self.thresh,center_xy_wh,self.crop_input_size[0],self.CONTEXT_AMOUNT)
            return det
```

6. `NanoTracker` is a business logic encapsulation class. This class integrates the three app classes mentioned above and adds the countdown logic.

```python
class NanoTracker:
    def __init__(self,track_crop_kmodel,track_src_kmodel,tracker_kmodel,
                 crop_input_size,src_input_size,threshold=0.25,
                 rgb888p_size=[1280,720],display_size=[1920,1080],debug_mode=0):
        self.track_crop_kmodel=track_crop_kmodel
        self.track_src_kmodel=track_src_kmodel
        self.tracker_kmodel=tracker_kmodel
        self.crop_input_size=crop_input_size
        self.src_input_size=src_input_size
        self.threshold=threshold

        self.CONTEXT_AMOUNT=0.5
        self.ratio_src_crop = 0.0
        self.track_x1 = float(600)
        self.track_y1 = float(300)
        self.track_w = float(100)
        self.track_h = float(100)
        self.draw_mean=[]
        self.center_xy_wh = []
        self.track_boxes = []
        self.center_xy_wh_tmp = []
        self.track_boxes_tmp=[]
        self.crop_output=None
        self.src_output=None

        self.seconds = 8
        self.endtime = None  # Initialized to None, countdown starts after external button press
        self.countdown_active = False # New flag: whether the countdown is running
        self.initial_setup_done = False # New flag: whether the first countdown setup is complete

        self.rgb888p_size=[ALIGN_UP(rgb888p_size[0],16),rgb888p_size[1]]
        self.display_size=[ALIGN_UP(display_size[0],16),display_size[1]]
        self.init_param()
```

7. The main function initializes the screen hardware and the model, and then starts recognition and tracking.

```py
if __name__=="__main__":

    display_size = [320,240]

    display_mode = "jd9852"

    init_display(display_size[0], display_size[1])

    rgb888p_size = [1280,720]
    track_crop_kmodel_path = "/sdcard/examples/kmodel/cropped_test127.kmodel"
    track_src_kmodel_path = "/sdcard/examples/kmodel/nanotrack_backbone_sim.kmodel"
    tracker_kmodel_path = "/sdcard/examples/kmodel/nanotracker_head_calib_k230.kmodel"
    track_crop_input_size = [127,127]
    track_src_input_size = [255,255]
    threshold = 0.1
    lcd_backlight = Pin(25, Pin.OUT, drive=7)
    lcd_backlight.value(1)
    pl = PipeLine(rgb888p_size=rgb888p_size,display_mode=display_mode)
    pl.create()
    display_size = pl.get_display_size()

    track = NanoTracker(track_crop_kmodel_path,
                        track_src_kmodel_path,
                        tracker_kmodel_path,
                        crop_input_size=track_crop_input_size,
                        src_input_size=track_src_input_size,
                        threshold=threshold,
                        rgb888p_size=rgb888p_size,
                        display_size=display_size)

    # Set GPIO for button control
    fpioa = FPIOA()
    fpioa.set_function(21, FPIOA.GPIO21)
    KEY = Pin(21, Pin.IN, Pin.PULL_UP)

    last_pressed_time_ms = 0
    debounce_ms = 50
    tracking_enabled = False  # Initial state: not tracking, not counting down

    try:
        while True:
            with ScopedTiming("total",1):
                img = pl.get_frame()

                current_time_ms = time.ticks_ms()
                if KEY.value() == 0: # Check if button is pressed
                    if time.ticks_diff(current_time_ms, last_pressed_time_ms) > debounce_ms:
                        tracking_enabled = not tracking_enabled # Toggle tracking state
                        mode_str = "Tracking Enabled" if tracking_enabled else "Tracking Paused"
                        print(f"Key triggered, switch status:: {mode_str}")
                        last_pressed_time_ms = current_time_ms
                        while KEY.value() == 0: # Wait for button release to prevent repeated triggers
                            time.sleep_ms(10)

                # Pass the current tracking state to the run method of NanoTracker
                output, countdown = track.run(img, tracking_enabled)

                # Call the draw_result method, which will draw corresponding content based on the internal state of NanoTracker
                track.draw_result(pl, output, countdown)

                # Display prompt information only when tracking is not started or paused
                if not tracking_enabled:
                    pl.osd_img.draw_string_advanced(50, 50, 18, "Press key to start/pause tracking", color=(255,255,0,0))

                pl.show_image()
                gc.collect()

    except KeyboardInterrupt:
        print("Program terminated by user")
    finally:
        track.track_crop.deinit()
        track.track_src.deinit()
        track.tracker.deinit()
        pl.destroy()
        deinit_display()
```

## 5.7 Online Model Training


<p id="anther_8_1"></p>

### 5.7.1 Training Data Preparation

The example **7. Touch Function Course - Touch Shutter** is used to collect the corresponding dataset. The detailed steps for capturing and saving the dataset images are provided in the course corresponding to **7. Touch Function Course - Touch Shutter**.

### 5.7.2 Online Training Platform Registration

Online training model address: [https://www.kendryte.com/en/training/dataset](https://www.kendryte.com/en/training/dataset).

1. Go to the Kendryte official website, where registration or login is supported. Registration is used as an example in this case.

<img class="common_img" src="../_static/media/chapter_13/section_1/media/01.png" width="800px"/>

2. Click **Register** to start registration.

<img class="common_img" src="../_static/media/chapter_13/section_1/media/02.png" width="800px"/>

3. Fill in the corresponding personal information and click **Register**.

<img class="common_img" src="../_static/media/chapter_13/section_1/media/03.png" width="800px"/>

### 5.7.3 Starting Online Model Training

1. After successful registration, the account is automatically logged in. Click **Create Dataset** on the right.

<img class="common_img" src="../_static/media/chapter_13/section_1/media/04.png" width="800px"/>

2. Here, taking **Image Detection** as an example, the dataset is created by entering the dataset name and selecting the corresponding recognition and annotation types.

<img class="common_img" src="../_static/media/chapter_13/section_1/media/05.png" width="800px"/>

3. Click the configuration icon in the top right corner.

<img class="common_img" src="../_static/media/chapter_13/section_1/media/06.png" width="800px"/>

4. Click the **Upload Images** button to upload the corresponding dataset to the cloud platform.

<img class="common_img" src="../_static/media/chapter_13/section_1/media/07.png" width="800px"/>

5. Upload the prepared dataset to the model training cloud platform.

<img class="common_img" src="../_static/media/chapter_13/section_1/media/image9.png" width="800px"/>

6. After the image upload is complete, click the **Annotate** button.

<img class="common_img" src="../_static/media/chapter_13/section_1/media/08.png" width="800px"/>

7. Click the **+ new tag** icon to add a tag of the corresponding category.

<img class="common_img" src="../_static/media/chapter_13/section_1/media/09.png" width="800px"/>

8. The **green**, **red**, and **yellow** labels are added for traffic light recognition.

<img class="common_img" src="../_static/media/chapter_13/section_1/media/10.png" width="800px"/>

9. Select the corresponding color label, such as green, and drag the mouse to annotate the object to be detected.

<img class="common_img" src="../_static/media/chapter_13/section_1/media/11.png" width="800px"/>

10. Add the corresponding annotations to all images.

<img class="common_img" src="../_static/media/chapter_13/section_1/media/image14.png" width="800px"/>

11. After all annotations are completed, click the back icon.

<img class="common_img" src="../_static/media/chapter_13/section_1/media/12.png" width="800px"/>

12. Next, click the **Train** button to start model training.

<img class="common_img" src="../_static/media/chapter_13/section_1/media/13.png" width="800px"/>

13. Fill in the corresponding training parameters:

- **Platform:** The K230 is selected here.
- **nncase Version:** The latest version is recommended.
- **Iterations:** This can be adjusted according to the dataset, typically around 200. The training stops when the loss has not decreased significantly for 30 to 50 consecutive epochs, with a change of less than 0.05.
- **Batch Size:** Set the value to 8.
- **Learning Rate:** A value of 0.001 is used.
- **Label Box Limit:** A value of 5 is used, allowing a maximum of 5 target boxes in one image.

<img class="common_img" src="../_static/media/chapter_13/section_1/media/14.png" width="500px"/>

14. After clicking **Confirm**, the system automatically navigates to the training interface. Wait for the training to complete. During peak hours, training may require queuing.

<img class="common_img" src="../_static/media/chapter_13/section_1/media/image18.png" width="800px"/>

15. Since the training is performed in the cloud, closing the webpage or the browser does not affect the training process.

<img class="common_img" src="../_static/media/chapter_13/section_1/media/16.png" width="800px"/>

16. During the training process, the corresponding loss data can be viewed in real time by moving the mouse over the training result chart.

<img class="common_img" src="../_static/media/chapter_13/section_1/media/17.png" width="800px"/>

17. After the training is completed, the registered email address will receive a corresponding notification indicating the end of the model training.

<img class="common_img" src="../_static/media/chapter_13/section_1/media/18.png" width="800px"/>



### 5.7.4 Model Download and Deployment

#### 5.7.4.1 Model Download

1. First, click **Records** on the left, then click **Download** on the right to download the trained model and deployment materials to the local machine.

<img class="common_img" src="../_static/media/chapter_13/section_1/media/19.png" width="800px"/>

2. Extract the downloaded archive to a local directory.

<img class="common_img" src="../_static/media/chapter_13/section_1/media/20.png" width="600px"/>

3. The detailed directory structure of the archive is as follows.

   ```
   **_image_1_2_2.py # 1.2.2 version firmware deployment image inference script，complete code
   **_video_1_2_2.py # 1.2.2 version firmware deployment video inference script，complete code
   **_image_1_3.py # 1.3 version firmware deployment image inference script，highly encapsulated
   **_video_1_3.py # 1.3 version firmware deployment video inference script，highly encapsulated
   README.pdf # official tutorial document
   det_results # verification test results
   mp_deployment_source # micropython deployment resource directory
   |- *.kmodel # kmodel file
   |- deploy_config.json # deployment configuration file
   ```

4. Extract the downloaded compressed package to a local directory. Only the case program and the model files and configuration files in the **mp_deployment_source** folder require attention.

<img class="common_img" src="../_static/media/chapter_13/section_1/media/21.png" width="800px"/>

#### 5.7.4.2 Model Deployment

1. Copy the entire **mp_deployment_source** directory extracted above to the **This PC\CanMV\sdcard** directory on the SD card of the K230 development board.

<img class="common_img" src="../_static/media/chapter_13/section_1/media/22.png" width="800px"/>

2. Navigate to the folder [**5.7 Online Model Training\02 Source Code\03 Dataset**](https://drive.google.com/drive/folders/186sqjxSoz3pYVpyGiUofTUHCWABzyjds?usp=sharing) in the same directory as this course section, and unzip **dataset_45256.zip**.

<img class="common_img" src="../_static/media/chapter_13/section_1/media/23.png" width="800px"/>

3. Open [**5.7 Online Model Training\02 Source Code\03 Dataset\images**](https://drive.google.com/drive/folders/1QlVhST_G3Ok0n7tJ0EsgIh3N8ZQoUCli?usp=sharing), then drag any image in this folder to the SD card path **CanMV\sdcard\mp_deployment_source**.

<img class="common_img" src="../_static/media/chapter_13/section_1/media/image43.png" width="800px"/>

4. Next, rename the image to **test.jpg**.

<img class="common_img" src="../_static/media/chapter_13/section_1/media/image44.png" width="800px"/>

#### 5.7.4.3 Image Inference

There are two versions of image inference, namely **det_image_1_2_2.py** and **det_image_1_3.py**.

##### 5.7.4.3.1 det_image_1_2_2.py

1. Drag the unzipped **det_image_1_2_2.py** into the CanMV IDE.

<img class="common_img" src="../_static/media/chapter_13/section_1/media/image37.png" width="800px"/>

2. Next, the program requires minor modifications to adjust the corresponding path program.

 The path corresponding to the **det_image_1_2_2.py** program needs to be modified here.

Original program:

```python
root_path = "/sdcard/mp_deployment_source/"  # root_path must end with /
config_path = root_path + "deploy_config.json"
image_path = root_path + "test.jpg"
deploy_conf = {}
debug_mode = 1
```

<img class="common_img" src="../_static/media/chapter_13/section_1/media/image41.png" width="800px"/>

Modified to:

```py
root_path = "/sdcard/mp_deployment_source/"  # root_path must end with /
config_path = "/sdcard/mp_deployment_source/deploy_config.json"
image_path = "/sdcard/mp_deployment_source/test.jpg"
deploy_conf = {}
debug_mode = 1
```

<img class="common_img" src="../_static/media/chapter_13/section_1/media/image45.png" width="800px"/>

3. Program Outcome

<img class="common_img" src="../_static/media/chapter_13/section_1/media/image46.png" width="800px"/>

##### 5.7.4.3.2 det_image_1_3.py

1. Drag the extracted **det_image_1_3.py** into CanMV IDE.

<img class="common_img" src="../_static/media/chapter_13/section_1/media/image38.png" width="800px"/>

2. The program then needs slight modification, specifically to the corresponding path program.

Here, the path corresponding to the **det_image_1_3.py** program needs to be modified.

Original program:

```py
img_chw, img_rgb888 = read_image("/sdcard/test.jpg")
rgb888p_size = [img_chw.shape[2], img_chw.shape[1]]
```

<img class="common_img" src="../_static/media/chapter_13/section_1/media/image47.png" width="800px"/>

Modified to:

```py
img_chw, img_rgb888 = read_image("/sdcard/mp_deployment_source/test.jpg")
rgb888p_size = [img_chw.shape[2], img_chw.shape[1]]
```

<img class="common_img" src="../_static/media/chapter_13/section_1/media/image48.png" width="800px"/>

3. Program Outcome

<img class="common_img" src="../_static/media/chapter_13/section_1/media/image49.png" width="800px"/>

#### 5.7.4.4 Video Inference

Video inference has two versions, **det_video_1_2_2.py** and **det_video_1_3.py**.

##### 5.7.4.4.1 det_video_1_2_2.py

1. Drag the extracted **det_video_1_2_2.py** into CanMV IDE.

<img class="common_img" src="../_static/media/chapter_13/section_1/media/image39.png" width="800px"/>

2. The first step is to add `import Pin` for LCD backlight control.

Here, the import section of the **det_video_1_2_2.py**  program needs to include `from machine import Pin`.

Original program:

```python
import gc
import os

import aicube
import image
import nncase_runtime as nn
import ujson
import ulab.numpy as np
from libs.PipeLine import ScopedTiming
from libs.Utils import *
from media.display import *
from media.media import *
from media.sensor import *
```

<img class="common_img" src="../_static/media/chapter_13/section_1/media/image31.png" width="800px"/>

Modified to:

```python
import gc
import os

import aicube
import image
import nncase_runtime as nn
import ujson
import ulab.numpy as np
from libs.PipeLine import ScopedTiming
from libs.Utils import *
from media.display import *
from media.media import *
from media.sensor import *
from machine import Pin  # Add LCD backlight control
```

<img class="common_img" src="../_static/media/chapter_13/section_1/media/image32.png" width="800px"/>



3. Next, modify the display mode.

The display mode of the **det_video_1_2_2.py**  program needs to be modified to set the LCD display mode resolution to 320 x 240.

Original program:

```python
display_mode = "hdmi"
if display_mode == "lcd":
DISPLAY_WIDTH = ALIGN_UP(800, 16)
DISPLAY_HEIGHT = 480
else:
DISPLAY_WIDTH = ALIGN_UP(1920, 16)
DISPLAY_HEIGHT = 1080
```

<img class="common_img" src="../_static/media/chapter_13/section_1/media/image30.png" width="800px"/>

Modified to:

```py
display_mode = "lcd"
DISPLAY_WIDTH = 320
DISPLAY_HEIGHT = 240
```

<img class="common_img" src="../_static/media/chapter_13/section_1/media/image33.png" width="800px"/>

4. Next, the program requires a minor modification to adjust the corresponding path program.

Here, a slight modification is required for the import path of the **det_video_1_2_2.py**  program.

The original program:

```python
root_path = "/sdcard/mp_deployment_source/"
config_path = root_path + "deploy_config.json"
deploy_conf = {}
debug_mode = 1
```

<img class="common_img" src="../_static/media/chapter_13/section_1/media/image27.png" width="800px"/>

Modified to:

```py
root_path = "/sdcard/mp_deployment_source/"
config_path = "/sdcard/mp_deployment_source/deploy_config.json"
deploy_conf = {}
debug_mode = 1
```

<img class="common_img" src="../_static/media/chapter_13/section_1/media/image34.png" width="800px"/>



5. Next, the initialization of the display screen in the program is modified.

The display of the **det_video_1_2_2.py** program has been slightly modified.

Original display method:

```python
if display_mode == "lcd":
   # set to ST7701 display, default 800x480
   Display.init(Display.ST7701, to_ide=True)
else:
   # set to LT9611 display, default 1920x1080
   Display.init(Display.LT9611, to_ide=True)
```

<img class="common_img" src="../_static/media/chapter_13/section_1/media/image35.png" width="800px"/>

Modified JD9852 display method:

```python
Display.init(
  Display.JD9852,
  width=DISPLAY_WIDTH,
  height=DISPLAY_HEIGHT,
  to_ide=1,
  osd_num=1,
  flag=Display.FLAG_ROTATION_90
)

# LCD backlight control（GPIO25）
lcd_backlight = Pin(25, Pin.OUT, pull=Pin.PULL_NONE, drive=7)
lcd_backlight.value(1)
```

<img class="common_img" src="../_static/media/chapter_13/section_1/media/image36.png" width="800px"/>

6. The program outcome is shown in the figure below.

<img class="common_img" src="../_static/media/chapter_13/section_1/media/image29.png" width="800px"/>

##### 5.7.4.4.2 det_video_1_3.py

1. Drag the extracted **det_video_1_3.py** into the CanMV IDE.

<img class="common_img" src="../_static/media/chapter_13/section_1/media/image40.png" width="800px"/>

2. First, the `import Pin` statement is added for LCD backlight control, and the media screen control library is imported via `from media.display import *`.

Original program:

```python
import os, gc
from libs.PlatTasks import DetectionApp
from libs.PipeLine import PipeLine
from libs.Utils import *
```

<img class="common_img" src="../_static/media/chapter_13/section_1/media/image50.png" width="800px"/>

Modified to:

```py
import os, gc
from libs.PlatTasks import DetectionApp
from libs.PipeLine import PipeLine
from libs.Utils import *
from machine import Pin			# add LCD backlight control
from media.display import *		# multimedia screen control
```

<img class="common_img" src="../_static/media/chapter_13/section_1/media/image51.png" width="800px"/>



3. Next, the display mode and image resolution are modified.

Original program:

```python
# Set display mode: options are 'hdmi', 'lcd', 'lt9611', 'st7701', 'hx8399'
# 'hdmi' defaults to 'lt9611' (1920x1080); 'lcd' defaults to 'st7701' (800x480)
display_mode = "lt9611"

# Define the input size for the RGB888P video frames
rgb888p_size = [1280, 720]
```

<img class="common_img" src="../_static/media/chapter_13/section_1/media/image54.png" width="800px"/>

Modified to:

```python
# Set display mode: options are 'hdmi', 'lcd', 'lt9611', 'st7701', 'hx8399'
# 'hdmi' defaults to 'lt9611' (1920x1080); 'lcd' defaults to 'st7701' (800x480)
display_mode = "jd9852"		# Modified to display mode as LCD

# Define the input size for the RGB888P video frames
rgb888p_size = [320, 240]	# Modify image resolution to 320 * 240
```

<img class="common_img" src="../_static/media/chapter_13/section_1/media/image53.png" width="800px"/>


4. Next, modify the display screen initialization in the program.

Original Display Mode:

```py
# Create and initialize the video/display pipeline
pl = PipeLine(rgb888p_size=rgb888p_size, display_mode=display_mode)
pl.create()
display_size = pl.get_display_size()
```

<div align="center"><img class="common_img" src="../_static/media/chapter_13/section_1/media/image55.png" width="800px"/></div>

Revised display mode for JD9852:

```python
# Create and initialize the video/display pipeline
pl = PipeLine(rgb888p_size=rgb888p_size, display_mode=display_mode)

Display.init(Display.JD9852, width=320, height=240, to_ide=1, osd_num=1, flag=Display.FLAG_ROTATION_90)

global lcd_backlight # Declare the global variable 
lcd_backlight = Pin(25, Pin.OUT, pull=Pin.PULL_NONE, drive=7)
lcd_backlight.value(1) # Enable backlight

pl.create()
display_size = pl.get_display_size()
```

<img class="common_img" src="../_static/media/chapter_13/section_1/media/image56.png" width="800px"/>

5. The program outcome is as follows.

   <img class="common_img" src="../_static/media/chapter_13/section_1/media/image57.png" width="800px"/>

## 5.8. Local Model Training (YOLOv8)

### 5.8.1 Experiment Overview

This section describes how to deploy a YOLOv8 environment locally and train the `Cat_and_dog_detection` model using a program, then convert it to `KModel` via `nncase` for deployment to the K230 device.

### 5.8.2 Environment Deployment

The demonstration environment is as follows.

 * System: Windows 10 Professional
 * GPU: NVIDIA GeForce GTX 1650
 * Environment Manager: Miniconda3
 * Conda: 25.11.1

#### 5.8.2.1 Environment Confirmation

The tutorial runs in a Windows environment with an NVIDIA GeForce GTX 1650.

 Confirm the environment

 * With NVIDIA GPU

 If the environment has an NVIDIA GPU, verify whether the GPU driver is installed and whether the driver is too old.

 * Without NVIDIA GPU

 If the environment does not have an NVIDIA GPU, the CPU version of PyTorch can be used.

1. Press **Win + R** on the keyboard, type `cmd` and press **Enter**.

2. Enter `NVIDIA-smi` in the black window and press **Enter**.

##### 5.8.2.1.1 Two Possible Situations 

- **Situation A: A table is displayed** including graphics card model and driver version.
  - **Conclusion:** The driver has been installed. **No** additional installation is required to check the status. Confirm if the graphics card driver is outdated. If outdated, refer to the following driver for update.

<img class="common_img" src="../_static/media/chapter_14/section_1/media/image3.png"  />

- **Situation B: The prompt "not an internal or external command" appears**.
  - **Cause 1:** The NVIDIA graphics card driver is not installed (the most common cause).
  - **Cause 2:** The driver is installed but its path is not added to the system environment variables. In this case the command exists on the computer but the system cannot locate it. Reinstalling the driver typically resolves this environment variables issue.
  - **Cause 3:** The system is not using an NVIDIA graphics card.

##### 5.8.2.1.2 Graphics Card Driver Installation and Update

Go to NVIDIA official website and install [NVIDIA APP](https://www.nvidia.com/en-us/software/nvidia-app/).

- **Operation Method:** After installing the NVIDIA App, first click the **Drivers** at position 1 on the left side, then click the update icon at position 2 in the image, and finally click **DOWNLOAD** at position 3 in the image.

<img class="common_img" src="../_static/media/chapter_14/section_1/media/image4.png"  />

* **Driver Verification:** After the graphics driver is installed,
  * Press the **Win + R** on the keyboard, enter `cmd` and press **Enter**.
  * In the black window, type `NVIDIA-smi` and then press **Enter**.
  * The screen displays a table similar to the image below instead of the prompt "not an internal or external command".

<img class="common_img" src="../_static/media/chapter_14/section_1/media/image3.png"  />



#### 5.8.2.2 Conda Environment Deployment

##### 5.8.2.2.1 Miniconda Installation

* **Download the installation package**: click [Miniconda](https://repo.anaconda.com/miniconda/Miniconda3-latest-Windows-x86_64.exe) or access the installation package file in the same directory.
* **Installation steps:**

1. Double-click the Miniconda3 installation package.

<img class="common_img" src="../_static/media/chapter_14/section_1/media/image5.png"  />

2. Click **Next** to proceed.

   <img class="common_img" src="../_static/media/chapter_14/section_1/media/image6.png"  />

3. Click **I Agree** to accept the agreement.

   <div align="center"><img class="common_img" src="../_static/media/chapter_14/section_1/media/image7.png" /></div>

4. Select **All Users**, then click **Next**.

   <div align="center"><img class="common_img" src="../_static/media/chapter_14/section_1/media/image8.png"  /></div>

5. Select the corresponding download path, then click **Next**.

   <div align="center"><img class="common_img" src="../_static/media/chapter_14/section_1/media/image9.png"  />

6. Check the desired options as needed, then click **Install**.

   <div align="center"><img class="common_img" src="../_static/media/chapter_14/section_1/media/image11.png"  />

7. Click **Next**.

   <div align="center"><img class="common_img" src="../_static/media/chapter_14/section_1/media/image12.png"  />

8. Finally click **Finish**.

   <div align="center"><img class="common_img" src="../_static/media/chapter_14/section_1/media/image13.png"  />

##### 5.8.2.2.2 Installation Check

1. After installation, press **Win** on the keyboard and search for **Anaconda Prompt**.

2. Double-click to run **Anaconda Prompt**.

   <div align="center"><img class="common_img" src="../_static/media/chapter_14/section_1/media/image14.png"  />

3. Enter the following command. If the output `conda 25.11.1` appears, the Conda environment management tool is installed successfully.

```bash
conda -V
```

<img class="common_img" src="../_static/media/chapter_14/section_1/media/image1.png"  />

##### 5.8.2.2.3 Creating Miniconda Environment

1. Due to the recent addition of the **Terms of Service** confirmation step in Anaconda, the current version requires explicit agreement to the terms before using the official mirror source channels. Copy and run the following three commands sequentially in the Anaconda Prompt.

```bash
conda tos accept --override-channels --channel https://repo.anaconda.com/pkgs/main
```

```bash
conda tos accept --override-channels --channel https://repo.anaconda.com/pkgs/r
```

```bash
conda tos accept --override-channels --channel https://repo.anaconda.com/pkgs/msys2
```

<img class="common_img" src="../_static/media/chapter_14/section_1/media/image16.png"  />

2. First, a clean Python environment needs to be created for YOLOv8 to avoid dependency conflicts. Open the terminal (Anaconda Prompt) and execute the following command:

Create the environment named YOLOv8 using Python 3.9.

```bash
conda create -n yolov8 python=3.9 -y
```

<img class="common_img" src="../_static/media/chapter_14/section_1/media/image36.png"  />

Activate the environment.

```bash
conda activate yolov8
```

<img class="common_img" src="../_static/media/chapter_14/section_1/media/image17.png"  />

##### 5.8.2.2.4 Creating and Switching Directories

> [!Note]
>
> **Why create and switch folders on the disk？**
>
> * **To keep paths clear.**
> * **To avoid permission and space issues.**
> * **To facilitate code execution.**
>
> **This course uses E:\dog_and_cat_detection as an example.**

1. **Create a new directory:** Create a new folder on any disk taking **E:\dog_and_cat_detection** as an example.

<img class="common_img" src="../_static/media/chapter_14/section_1/media/image18.png"  />

2. **Switch the directory:** Return to the Anaconda Prompt and enter the following command.

```bash
cd /d E:\dog_and_cat_detection
```

<img class="common_img" src="../_static/media/chapter_14/section_1/media/image37.png"  />

##### 5.8.2.2.5 Installing Git

1. Run the following command to download the git tool.

```bash
conda install -c anaconda git -y
```

<img class="common_img" src="../_static/media/chapter_14/section_1/media/image38.png"  />

2. Run the following command to verify the installation was successful.

```bash
git --version
```

If a message similar to `git version 2.x.x` appears, it indicates successful installation on the computer.

<img class="common_img" src="../_static/media/chapter_14/section_1/media/image20.png"  />

##### 5.8.2.2.6 Installing YOLOv8 and Its Dependencies

> [!Note]
>
> **Perform the corresponding installation steps based on the actual hardware according to the document.**

* #### Version without NVIDIA Graphics Card

  * Clone YOLOv8 repository using git.

    ```bash
    git clone https://github.com/ultralytics/ultralytics.git
    ```

    <img class="common_img" src="../_static/media/chapter_14/section_1/media/image21.png"  />

  * Navigate to the YOLOv8 directory.

    ```bash
    cd ultralytics
    ```

    <img class="common_img" src="../_static/media/chapter_14/section_1/media/image22.png"  />

  * Install dependencies such as PyTorch.

    ```
    pip install -e .
    ```


<img class="common_img" src="../_static/media/chapter_14/section_1/media/image23.png"  />

------

- #### Version with NVIDIA Graphics Card

  Follow this tutorial for the version without NVIDIA graphics card to install YOLOv8 and its dependencies on systems.

  * Uninstall CPU version of PyTorch.

    ```bash
    pip uninstall torch torchvision torchaudio -y
    ```

    <img class="common_img" src="../_static/media/chapter_14/section_1/media/image24.png"  />

  * Install GPU version of PyTorch.

    ```bash
    pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu121
    ```

    <img class="common_img" src="../_static/media/chapter_14/section_1/media/image25.png"  />

  * Verify GPU-Enabled PyTorch.

    ```
    python
    ```

    ```
    import torch
    print(torch.cuda.is_available())
    ```

    Ensure that the output is for `True`

    * If `ModuleNotFoundError: No module named 'torch'` appears, it means:

      1. PyTorch is not installed in the environment where the code is currently running.
      2. PyTorch is installed in environment A, but the code is running in environment B.

    * If `True` appears, it indicates that PyTorch with the GPU version has been successfully installed, the graphics driver version is compatible with the installed CUDA version, and PyTorch has successfully recognized the NVIDIA GPU.
    * If `False` appears:

      1. **Wrong version installed:** The CPU-only version (default download) might have been installed via the standard `pip install torch` which does not include the CUDA library.
      2. **Driver mismatch:** The NVIDIA graphics driver is too old and does not support the installed CUDA version. For example, the driver only supports up to CUDA 11.0, but CUDA 12.1 is installed.
      3. **Hardware issue:** The system has no NVIDIA GPU, or the graphics driver is not installed or is corrupted.

    <img class="common_img" src="../_static/media/chapter_14/section_1/media/image26.png"  />

  * Return to YOLOv8 environment.

    ```bash
    exit()
    ```

    <img class="common_img" src="../_static/media/chapter_14/section_1/media/image19.png"  />

### 5.8.3 Dataset Download and Processing

**Data Sources**

This project uses the **[Oxford-IIIT Pet Dataset](https://www.robots.ox.ac.uk/~vgg/data/pets/)** released by Oxford University.

> **Citation Note:**
> Parkhi, O. M., Vedaldi, A., Zisserman, A., & Jawahar, C. V. (2012). *Cats and dogs*. In 2012 IEEE Conference on Computer Vision and Pattern Recognition.

#### 5.8.3.1 Dataset Download

> [!Note]
>
> * **Dataset download can be performed via direct web link or command line.**
> * **Alternatively, navigate to the dataset folder in the same directory to obtain the provided dataset.**
>
> <img class="common_img" src="../_static/media/chapter_14/section_1/media/image39.png"  />

* **Create and Switch to Directory**

> [!Note]
>
> **Before downloading the dataset, create and switch to the corresponding directory.**

**Why create and switch folders on disk**

* **To keep paths clear.**
* **To avoid permission and space issues.**
* **To facilitate code execution.**

This course uses **E:\dog_and_cat_detection** as an example.

1. **Change Directory:** Return to the terminal Anaconda Prompt and enter the following command.

```bash
cd /d E:\dog_and_cat_detection
```

<img class="common_img" src="../_static/media/chapter_14/section_1/media/image48.png"  />

2. **Create Dataset Storage Directory**

```bash
mkdir pet_data
```

<img class="common_img" src="../_static/media/chapter_14/section_1/media/image29.png"  />

* **Official Website Download Link**

  The resources used are as follows:

  * **Official Website Link:** [Oxford-IIIT Pet Dataset](https://www.robots.ox.ac.uk/~vgg/data/pets/)

  * **Image Dataset:** [images.tar.gz (dataset)](https://www.robots.ox.ac.uk/~vgg/data/pets/data/images.tar.gz)

  * **Annotation Dataset:** [annotations.tar.gz (groundtruth data)](https://www.robots.ox.ac.uk/~vgg/data/pets/data/annotations.tar.gz)

1. Click the download link on the webpage.

<img class="common_img" src="../_static/media/chapter_14/section_1/media/image27.png"  />

2. Waiting for download.

<img class="common_img" src="../_static/media/chapter_14/section_1/media/image28.png"  />

3. Move the downloaded dataset compressed package to the previously created dataset storage path.

<img class="common_img" src="../_static/media/chapter_14/section_1/media/image31.png"  />

* #### Download Conda Environment Commands

1. Navigate to the path where the dataset created above is stored.

```bash
cd pet_data
```

<img class="common_img" src="../_static/media/chapter_14/section_1/media/image32.png"  />

2. Enter the following download command in one operation.

```bash
curl -L -O https://www.robots.ox.ac.uk/~vgg/data/pets/data/images.tar.gz
```

<img class="common_img" src="../_static/media/chapter_14/section_1/media/image33.png"  />

```bash
curl -L -O https://www.robots.ox.ac.uk/~vgg/data/pets/data/annotations.tar.gz
```

<img class="common_img" src="../_static/media/chapter_14/section_1/media/image34.png"  />

#### 5.8.3.2 Dataset Extraction

> [!Note]
>
> **Decompression takes time. Please wait patiently.**

Extract the downloaded ZIP package.

```bash
tar -xf images.tar.gz
```

```bash
tar -xf annotations.tar.gz
```

<img class="common_img" src="../_static/media/chapter_14/section_1/media/image35.png"  />

5.8.3.3 Dataset Processing Script Handling

1. **Script Acquisition:** Go to the source folder in the same directory to obtain the provided dataset processing tutorial **dataset.py** and place it in the dataset directory.

<img class="common_img" src="../_static/media/chapter_14/section_1/media/image40.png"  />

2. **Verify generated dataset.py:** Press keyboard **Win** + **E** keys to open the file manager, use Notepad to open **dataset.py**, and confirm whether the dataset path in **dataset.py** is correct.

<img class="common_img" src="../_static/media/chapter_14/section_1/media/image49.png"  />

3. **Add Library File:** Return to Anaconda Prompt to add the `tqdm` library.

```bash
pip install tqdm
```

<img class="common_img" src="../_static/media/chapter_14/section_1/media/image41.png"  />

4. **Run Script:** Execute the **dataset.py** dataset processing script..

```bash
python dataset.py
```

<img class="common_img" src="../_static/media/chapter_14/section_1/media/image42.png"  />

5. **Confirm the generated data.yaml:**  Press keyboard **Win** + **E** keys to open the file manager, use Notepad to open **data.yaml**, and confirm whether the dataset path in **data.yaml** is correct.

<img class="common_img" src="../_static/media/chapter_14/section_1/media/image43.png"  />



### 5.8.4 Training Cat and Dog Classification with YOLOv8

#### 5.8.4.1 Start Training

1. **Enter the working directory: **Input the following command to return to the YOLOv8 directory.

```bash
cd E:\dog_and_cat_detection\ultralytics
```

<img class="common_img" src="../_static/media/chapter_14/section_1/media/image45.png"  />

2. **Enter the following command to start training:**

```bash
yolo detect train data=E:\dog_and_cat_detection\pet_data\dataset_formatted\data.yaml model=yolov8n.pt epochs=50 imgsz=320 batch=16 device=0 project=runs/train name=pet_k230_v8
```

**Parameter Details:**

- **`yolo detect train`**: Start YOLOv8 training mode.
- **`data=...`**: Specify the location of the dataset configuration file.
- **`model=yolov8n.pt`**: Use the Nano version of the pretrained model.
- **`epochs=50`**: Train the model for 50 epochs on the entire dataset.
- **`imgsz=320`**: Resize images to 320 x 320 pixels for training.
- **`batch=16`**: Process 16 images per batch on the GPU.
- **`device=0`**: Use the first GPU for training.
- **`project/name`**: Save results in the **runs/train/pet_k230_v8** folder

<img class="common_img" src="../_static/media/chapter_14/section_1/media/image44.png"/>

#### 5.8.4.2 Model Validation

1. **Test the trained model by entering the following command:**

```bash
yolo predict model="E:\dog_and_cat_detection\ultralytics\runs\detect\runs\train\pet_k230_v8\weights\best.pt" source="E:\dog_cat_yolov5\images\Abyssinian_1.jpg" imgsz=320
```

**Parameter Details:**

* **`yolo predict`**: Start the **inference prediction mode** of YOLOv8.

* **`model=best.pt`**: Load the model weights with the **best performance** from training.

* **`source=.../Abyssinian_1.jpg`**: Specify the path to the **test image**.

* **`imgsz=320`**: Scale the image to 320 x 320 pixels before inference, which must match the exported K230 input size.

* **`conf=0.25`**: Confidence threshold. Only objects with probability greater than **25%** are displayed by default.

* **`save=True`**: Instruct the program to **save** the image with bounding boxes (enabled by default).

<img class="common_img" src="../_static/media/chapter_14/section_1/media/image46.png"/>

2. **View verification image:** Navigate to **E:\dog_and_cat_detection\ultralytics\runs\detect\predict** to view verification image

<img class="common_img" src="../_static/media/chapter_14/section_1/media/image47.png"/>



### 5.8.5 Converting the Trained Model to kmodel Recognizable by K230

> [!Note]
>
> **Before converting to the `kmodel` model, the `pt` model must first be converted to the `onnx` model.**

#### 5.8.5.1 PT to ONNX

Run the following command. 

> [!Note]
>
> **`Ultralytics` automatically detects and installs missing dependencies in the environment. If the process appears stuck, wait patiently.**

```bash
yolo export model="E:\dog_and_cat_detection\ultralytics\runs\detect\runs\train\pet_k230_v8\weights\best.pt" format=onnx imgsz=320 opset=11 simplify=True
```

<img class="common_img" src="../_static/media/chapter_14/section_1/media/image51.png"/>

#### 5.8.5.2 Conversion Script Preparation

1. Move the file **convert_to_kmodel.py** to **E:\dog_and_cat_detection**.

<img class="common_img" src="../_static/media/chapter_14/section_1/media/image59.png"/>

2. Download and install the core base package of `nncase` from the Python official repository (PyPI).

```bash
pip install nncase
```

<img class="common_img" src="../_static/media/chapter_14/section_1/media/image56.png"/>

3. Display version information for installed `nncase` packages. Confirm version consistency.

```bash
pip show nncase
```

<img class="common_img" src="../_static/media/chapter_14/section_1/media/image52.png"/>

4. Download the K230 driver file.

```bash
curl -L -O https://github.com/kendryte/nncase/releases/download/v2.10.0/nncase_kpu-2.10.0-py2.py3-none-win_amd64.whl
```

<img class="common_img" src="../_static/media/chapter_14/section_1/media/image54.png"/>

5. Install the downloaded **.whl** file to the local system.

```bash
pip install nncase_kpu-2.10.0-py2.py3-none-win_amd64.whl
```

<img class="common_img" src="../_static/media/chapter_14/section_1/media/image55.png"/>

#### 5.8.5.3 Conversion Start

1. Run the conversion script.

```bash
python convert_to_kmodel.py
```

<img class="common_img" src="../_static/media/chapter_14/section_1/media/image57.png"/>

2. After conversion, navigate to the corresponding output file for viewing.

<img class="common_img" src="../_static/media/chapter_14/section_1/media/image58.png"/>



### 5.8.6 Model Deployment

#### 5.8.6.1 Model File Deployment

Move the model file to **This PC\CanMV\sdcard**.

<img class="common_img" src="../_static/media/chapter_14/section_1/media/image50.png"/>

#### 5.8.6.2 Model Program Deployment and Operation

1. Drag **Cat_and_dog_detection.py** into CanMV IDE K230.

<img class="common_img" src="../_static/media/chapter_14/section_1/media/image60.png"/>

2. Click the icon in item 1 to connect the K230 development board. Then click the icon in item 2 in the image to run **Cat_and_dog_detection.py**.

<img class="common_img" src="../_static/media/chapter_14/section_1/media/image61.png"/>

**Effect:**

<img class="common_img" src="../_static/media/chapter_14/section_1/media/image62.png"/>

#### 5.8.6.3 Program Analysis

1. Import Required Library Files

```py
from libs.PipeLine import PipeLine, ScopedTiming
from libs.YOLO import YOLOv8
from media.media import *
from media.sensor import *
from media.display import *
from machine import Pin
import os, sys, gc, time
```

2. Global Variable Definition

```py
lcd_backlight = None # Define backlight global variable to prevent being recycled by GC
```

3. Configuration Area

```py
# Define display resolution
DISPLAY_WIDTH = 320 
DISPLAY_HEIGHT = 240

# Model configuration
KMODEL_PATH = "/sdcard/pet_cat_dog_norm.kmodel"	# Define the path to call the model
LABELS = ["cat", "dog"]	# Define the label list
MODEL_INPUT_SIZE = [320, 320]  # Model training input size
# Define threshold
CONFIDENCE_THRESHOLD = 0.7
NMS_THRESHOLD = 0.5
```

4. Initialization Function

```py
def init_hardware():
    global lcd_backlight # Define backlight

    # Screen initialization (JD9852)
    # to_ide=True enables IDE virtual display
    Display.init(Display.JD9852, width=DISPLAY_WIDTH, height=DISPLAY_HEIGHT, to_ide=True)

    # Backlight control (Pin 25)
    # Assign to global variable to ensure it's not recycled during gc.collect()
    if lcd_backlight is None:
        lcd_backlight = Pin(25, Pin.OUT, pull=Pin.PULL_NONE, drive=7) # Initialize backlight pin
    lcd_backlight.value(1)	# Turn on backlight
    print("JD9852 Backlight ON (Global Ref)")

    # Media manager initialization
    MediaManager.init()

def deinit_hardware():
    # Stop reference
    global lcd_backlight
    try:
        if lcd_backlight:
            lcd_backlight.value(0)
            lcd_backlight = None # Allow recycling
    except: pass

    Display.deinit()
    MediaManager.deinit()
```

5. Main Function

```py
if __name__ == "__main__":
    pl = None
    yolo = None

    try:
        print("System starting...")

        # Basic cleaning
        gc.collect()
        time.sleep_ms(100)

        # Hardware initialization (screen + backlight)
        init_hardware()

        # Parameter configuration
        # Use 320x240 uniformly to avoid scaling overhead
        display_size = [DISPLAY_WIDTH, DISPLAY_HEIGHT]
        rgb888p_size = [DISPLAY_WIDTH, DISPLAY_HEIGHT]

        # Initialize PipeLine
        # Refer to 03_Item_segmentation.py, here use "lcd" mode,
        # But because of manually initialized Display, PipeLine will reuse the initialized display device
        pl = PipeLine(rgb888p_size=rgb888p_size, display_size=display_size, display_mode="jd9852")

        # Create Sensor
        # Use RGB565 format (JD9852 native format) to reduce memory usage
        sensor = Sensor(width=DISPLAY_WIDTH, height=DISPLAY_HEIGHT, format=Sensor.RGB565)
        pl.create(sensor)

        # Initialize YOLOv8
        yolo = YOLOv8(task_type="detect",
                      mode="video",
                      kmodel_path=KMODEL_PATH,
                      labels=LABELS,
                      rgb888p_size=rgb888p_size,         # [320, 240]
                      model_input_size=MODEL_INPUT_SIZE, # [320, 320]
                      display_size=display_size,         # [320, 240]
                      conf_thresh=CONFIDENCE_THRESHOLD,
                      nms_thresh=NMS_THRESHOLD,
                      debug_mode=0)

        yolo.config_preprocess()
        print("YOLOv8 initialized.")

        clock = time.clock()
```

6. Main Loop

```py
while True:
            clock.tick()

            with ScopedTiming("total", 1):
                # Get image
                img = pl.get_frame()

                # Inference
                res = yolo.run(img)

                # Draw result (drawn on OSD layer)
                yolo.draw_result(res, pl.osd_img)

                # Draw FPS
                pl.osd_img.draw_string_advanced(0, 0, 20, "FPS: %.2f" % clock.fps(), color=(255, 0, 0))

                # Display
                pl.show_image()

                # Garbage collection
                # At this time, lcd_backlight is a global variable and will not be collected
                gc.collect()

            # print(clock.fps())

    except Exception as e:
        sys.print_exception(e)

    finally:
        # Resource release
        if yolo: yolo.deinit()
        if pl: pl.destroy()
        deinit_hardware()
        print("Program stopped.")
```

