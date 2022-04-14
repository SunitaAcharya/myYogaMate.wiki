
<img src="https://github.com/SunitaAcharya/myYogaMate/blob/main/image/workflow.png" width="1300" height="600">
<br/><br/>
There are four windows which are yoga pose menu, selected yoga pose, webcam and description window. Each window depicts different functionalities. In first window, yoga pose menu window where all yoga images is shown which gives user to choose their desired image by pressing number keys (1 to 6). After selecting desired image, the algorithm image_show() runs which calculate human key points and angles from image. Simultaneously, image window (second window) and webcam (third window) opens up where it will capture the coordinates of human posing in-front of webcam in real-time and then compare it with the angles of the image chosen and image captured from webcam. If all the angles are same then it will show the pose is correct and pose is incorrect otherwise. We have also added a new feature which is in the fourth window, description window which is a guide for the user who is imitating yoga pose. 
<br/><br/>
<p align="center">
<img src="https://github.com/SunitaAcharya/myYogaMate/blob/main/image/incorrectPose1.png" width="800" height="400">
  </p>
<br/>
Here while comaparing both the angles , when the angles doe not match with eachother it shows red line on that particular part which means the pose of that part is not correct. Hence the pose is incorrect.
<br/>
  <p align="center">
<img src="https://github.com/SunitaAcharya/myYogaMate/blob/main/image/correctPose1.png" width="800" height="400">
  </p>
In this image all the part of the human pose is showing green which means all the angles are matched and hence the pose is correct.