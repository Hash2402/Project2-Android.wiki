# Project 2
Names: Harsh Sharma, Jagjot Nijjar, Jaskaran Singh Sabharwal

# Section 1 Execution Instructions: 

Open Android Studio
On the launch page, click Get From VCS.
![Screenshot 2024-12-02 185043](https://github.com/user-attachments/assets/5428a75e-291c-4b07-9412-9e3b43566155)

Enter the URL for the repository and click on Clone at the bottom right.
![Screenshot 2024-12-02 185130](https://github.com/user-attachments/assets/e99ab43b-0767-478c-9418-0cd09858bac6)

If necessary, change the directory where it is cloned.
Trust the project if Android Studio asks.
Android Studio should then look like this.
![Screenshot 2024-12-02 185501](https://github.com/user-attachments/assets/efff8a48-8511-495e-8a12-18860beb2042)

The files and source code are under the app directory.
Android Studio should automatically get a Run Configuration set up.
Go to this drive link: https://drive.google.com/drive/folders/1rZVB9Dh-lqj8xiCHi6oYnntw0XxviF3-
and retrieve the YOLO_actual_final.tflite model file.
Right click on the app directory and click on New > Directory.
![Screenshot 2024-12-02 191035](https://github.com/user-attachments/assets/6ccd369e-e51f-4da0-8205-e8447ef828e0)

Type src/main/assets and press Enter.
![Screenshot 2024-12-02 192026](https://github.com/user-attachments/assets/8ec3df4e-48a3-41d6-8234-1d190b92e565)

Right click on assets and go to Open In > Explorer
![Screenshot 2024-12-02 192237](https://github.com/user-attachments/assets/4a7c1dce-d1ba-4afe-babe-27692b004ad8)

![Screenshot 2024-12-02 192205](https://github.com/user-attachments/assets/b97ebf88-39a1-4c85-920c-78f652b9f846)

Drag the model file into the assets folder
The assets folder should look like this
![Screenshot 2024-12-02 192535](https://github.com/user-attachments/assets/ad6e4f43-9b4f-4589-af44-1d92bff3e7f0)

Open the Device Manager icon (blue in the picture) and ensure a virtual or physical device is selected.
![Screenshot 2024-12-02 185722](https://github.com/user-attachments/assets/09400c73-607e-470f-bade-1bc6499c8c7f)

Click on the Play button to the right of app to build and launch the application.
The app will compile, install, and automatically open on the device.
![Screenshot 2024-12-02 192616](https://github.com/user-attachments/assets/44951a65-e9c1-4a9f-b4a2-ce82220d2c57)

At the bottom left, click on the LogCat icon to view the logs of the app running.
You can then use the app on the device.

# Section 2 Code Description
 A describing how code is structured and the state of how it works. Give a description for each filename listed. 
The code contains the following files and classes:
- BitmapUtils
- extractBoundingBoxes
- HoopDetector
- MainActivity
- ModelManager
- PhysicsCalculator
- ResultsActivity
- TrajectoryTracker
- VideoProcessor

The MainActivity and ResultsActivity classes contain the functionality of the UI in the application.
BitmapUtils contains utility functions for working with image bitmaps.
extractBoundingBoxes contains the functions to take the model’s raw output and transform it into proposed bounding boxes.
HoopDetector contains the logic to check if the shot has scored.
ModelManager contains the logic for loading the model file and running it.
PhysicsCalculator contains many of the functions for calculating the analyses of the shot.
TrajectoryTracker converts the bounding boxes into a trajectory to be used in the PhysicsCalculator.
VideoProcessor takes a given video and breaks it down into frames. It is also where many of the other classes are instantiated and used to process the results.

# Section 3 Testing:
 here you give screen shots of you running the various stages of the program as detailed here: 

## section 3.1: Starting Application
![Screenshot_20241202-193610](https://github.com/user-attachments/assets/76881d0a-c804-429f-820a-3439b18a371a)

![Screenshot_20241202-193852](https://github.com/user-attachments/assets/326ca311-20fa-4434-bc9e-65ea72546382)

## section 3.2 Usage
To use the application, click on Select Video and choose a video from your camera roll. Then, simply hit upload and the analysis will begin. You can alternatively click Start to record a video and then again hit upload to analyze it.

Active Video
Click on Select Video and select a video from your Camera Roll
![Screenshot_20241202-194120](https://github.com/user-attachments/assets/6d38b1f0-685c-4a33-b774-5506d32a519a)

Click on Upload

### Results 
![Screenshot_20241202-194312](https://github.com/user-attachments/assets/d62d572f-4a95-40bb-b269-854f48514f54)

# Section 4 Comments 
The core functionality of the application is there though some of the implementation details are lacking or missing. 
The start value is simply the first detection as opposed to the first detection that fits the parabolic shape.
The parabola fitting itself uses Least Squares Regression as opposed to an algorithm that filters out outliers.
The ball position is sampled independently of the hoop position so significant movements of the camera will reduce the accuracy of the system.
The model itself is not the best and requires tuning the confidence threshold to get a good set of detections.
Due to the hardware, the frame-by-frame sampling has to be done at a relatively low framerate to get the result in a reasonable time. We used a framerate of 10 which means a video at a higher framerate loses some of the details, overall resulting in less points on the trajectory and less likely results.
As a result of this, the velocity and angle in the results may not be accurate.
The optimal path calculation tests angles in different intervals, meaning that occasionally the optimal path might be missed when testing different proposed angles.


# Section 5 Youtube video
[https://youtu.be/ynHgOYqxcXM4](https://youtu.be/ynHgOYqxcXM4)

