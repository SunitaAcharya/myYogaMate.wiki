
<img src="https://github.com/SunitaAcharya/myYogaMate/blob/main/image/workflow.png" width="1300" height="600">
<br/><br/>
When running this application, there are three windows which are the yoga pose menu, a selected yoga pose with descriptions, and a webcam window. Each window depicts different functionalities. The first window is the yoga pose menu window where all yoga images are shown. This menu window helps users to choose their desired image by pressing the number keys (1 to 6). After selecting the desired image, the algorithm image_show() and image_processor() run, which calculate human key points and angles from the image. Simultaneously, the image window (second window) and webcam (third window) open up where it will capture the coordinates of humans posing in front of the webcam in real-time and then compare it with the angles of the image chosen and the image captured from the webcam. If all the angles are the same then the camera window will show 'the pose is correct' or 'the pose is incorrect'. We have also added a new feature which is in the image window, the description window which is a guide for the user who is imitating yoga poses. 
<br/><br/>
<p align="center">
<img src="https://github.com/SunitaAcharya/myYogaMate/blob/main/image/uml.png" width="800" height="600">
  </p>
<br/>
<br/>image_helper.cpp: It includes all the functions that can help the image_processor and image_show to implement their functions. For example, checking the image type (source_check function), detecting the key pressed by users (key_check function), resizing output windows (cv_resize function), and showing remainder statement (pose_alert function).
image_processor.cpp: Image processor can show the body keypoints and joint lines. Also, it can calculate and compare the pose of the user with the image. It includes the functions of initialization, angle calculation and comparison, and drawing of joint points and lines.
image_show.cpp: This part focuses on showing the homepage, image window, and camera window in real time.
pose_engine.cpp: It sets model information and input parameters for Tensor flow and returns the result from Tensor flow.

<br/><br/>
<p align="center">
<img src="https://github.com/SunitaAcharya/myYogaMate/blob/main/image/incorrectPose1.png" width="800" height="400">
  </p>
<br/>
Here, while comparing both the angles , when the angles does not match with each other, it shows red line on that particular part. The red line means the pose of that part is not correct. Hence the pose is incorrect.
<br/>
<br/>
  <p align="center">
<img src="https://github.com/SunitaAcharya/myYogaMate/blob/main/image/correctPose1.png" width="800" height="400">
  </p>
<br/>
In this image, all the parts of the human pose are showing green, which means all the angles are matched, and hence the pose is correct.
We have also added a new window which is a guide for the user. This window shows a detailed description of yoga poses and how to do these poses correctly.