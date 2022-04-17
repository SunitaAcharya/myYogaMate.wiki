<br/>
<br/>* Threads: The thread is a process by which the system executes code. A system can include only one thread or multiple threads. Multi-threading can execute different tasks at the same time. This prevents thread blocking and enhances efficiency. In this application, we used two threads, one for the image window and the other for the camera window. The analyzing and showing processes of each pose window are executed in their own thread. We also used mutex to avoid these two threads interplaying with each other.
<br/>
<br/>* Process time: The analysis of both images and webcam is in real-time without blocks. The processing time of each frame is approximately between 10-100ms, which is based on the image pixel and the ambient brightness of the webcam.
