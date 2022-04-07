# References

<img width="361" alt="스크린샷 2022-04-07 오후 6 31 52" src="https://user-images.githubusercontent.com/76028521/162168657-e4035bde-ae5c-4c11-956c-8eb46a3b4ca5.png">
<img width="361" alt="스크린샷 2022-04-07 오후 6 35 01" src="https://user-images.githubusercontent.com/76028521/162169288-dc8b4af6-5cd9-4691-bb3e-6c34e8988e4f.png">


We used python library 'OpenCV'. 

Also, we have modified 'GoogleMediapipe' and got some insights from 'Bleed AI''s YouTube Video [Real-Time 3D Pose Detection & Pose Classification | Mediapipe | OpenCV | Python]

### OpenCV

OpenCV (Open Source Computer Vision Library) is a library of programming functions mainly aimed at real-time computer vision. Originally developed by Intel, it was later supported by Willow Garage then Itseez (which was later acquired by Intel). The library is cross-platform and free for use under the open-source Apache 2 License. Starting with 2011, OpenCV features GPU acceleration for real-time operations.

(Decription from Wikipedia)

### Google Mediapipe

Human pose estimation from video plays a critical role in various applications such as quantifying physical exercises, sign language recognition, and full-body gesture control. For example, it can form the basis for yoga, dance, and fitness applications. It can also enable the overlay of digital content and information on top of the physical world in augmented reality.

MediaPipe Pose is a ML solution for high-fidelity body pose tracking, inferring 33 3D landmarks and background segmentation mask on the whole body from RGB video frames utilizing our BlazePose research that also powers the ML Kit Pose Detection API. Current state-of-the-art approaches rely primarily on powerful desktop environments for inference, whereas our method achieves real-time performance on most modern mobile phones, desktops/laptops, in python and even on the web.

(Decription from Google MediaPipe - Pose)

#

<img width="1250" alt="스크린샷 2022-04-07 오후 6 28 58" src="https://user-images.githubusercontent.com/76028521/162168063-8f83d3c8-3a9e-4f68-9162-e54747a257b7.png">

32 body joints can be recognized, and the recognized joints are displayed on the camera. (drawn lines and points are called landmarks)

After setting a certain standard, the poses are classified using the angles of each landmark.


# Python function

There are 3 functions in the Python program [detectPose(), calculateAngle(), classifyPose()].

<img width="1026" alt="스크린샷 2022-04-04 오후 7 51 35" src="https://user-images.githubusercontent.com/76028521/161529273-012382a7-f611-4fc8-96ab-0044269456b3.png">

## detectPose()

This function performs pose detection on an image.

Args:
    
image: The input image with a prominent person whose pose landmarks needs to be detected.
    
pose: The pose setup function required to perform the pose detection.
    
display: A boolean value that is if set to true the function displays the original input image, the resultant image, and the pose landmarks in 3D plot and returns nothing.

Returns:
    
output_image: The input image with the detected pose landmarks drawn.
    
landmarks: A list of detected landmarks converted into their original scale.

    # Create a copy of the input image.
    output_image = image.copy()

    # Convert the image from BGR into RGB format.
    imageRGB = cv2.cvtColor(image, cv2.COLOR_BGR2RGB)

    # Perform the Pose Detection.
    results = pose.process(imageRGB)

    # Retrieve the height and width of the input image.
    height, width, _ = image.shape

    # Initialize a list to store the detected landmarks.
    landmarks = []

    # Check if any landmarks are detected.
    if results.pose_landmarks:

        # Draw Pose landmarks on the output image.
        mp_drawing.draw_landmarks(image=output_image, landmark_list=results.pose_landmarks,
                                  connections=mp_pose.POSE_CONNECTIONS)

        # Iterate over the detected landmarks.
        for landmark in results.pose_landmarks.landmark:
            # Append the landmark into the list.
            landmarks.append((int(landmark.x * width), int(landmark.y * height),
                              (landmark.z * width)))

    # Return the output image and the found landmarks.
    return output_image, landmarks

    


## calculateAngle()

This function calculates angle between three different landmarks.

Args:

landmark1: The first landmark containing the x,y and z coordinates.

landmark2: The second landmark containing the x,y and z coordinates.

landmark3: The third landmark containing the x,y and z coordinates.

Returns:
    
angle: The calculated angle between the three landmarks.

    # Get the required landmarks coordinates.
    x1, y1, _ = landmark1
    x2, y2, _ = landmark2
    x3, y3, _ = landmark3

    # Calculate the angle between the three points
    angle = math.degrees(math.atan2(y3 - y2, x3 - x2) - math.atan2(y1 - y2, x1 - x2))

    # Check if the angle is less than zero.
    if angle < 0:
        # Add 360 to the found angle.
        angle += 360

    # Return the calculated angle.
    return angle

## classifyPose()

This function decides jump poses depending upon the angles of various body joints.

Args:

landmarks: A list of detected landmarks of the person whose pose needs to be classified.
    
output_image: A image of the person with the detected pose landmarks drawn.
    
display: A boolean value that is if set to true the function displays the resultant image with the pose label written on it and returns nothing.

Returns:

output_image: The image with the detected pose landmarks drawn and label & combo written.
    
label: The status that you are jumping or not.

    # Initialize the label of the pose. It is not known at this stage.
    label = 'Not jumping'

    # Specify the color (Red) with which the label will be written on the image.
    color = (0, 0, 255)

    # Calculate the required angles.
    # ----------------------------------------------------------------------------------------------------------------

    # Get the angle between the left shoulder, elbow and wrist points.
    left_elbow_angle = calculateAngle(landmarks[mp_pose.PoseLandmark.LEFT_SHOULDER.value],
                                      landmarks[mp_pose.PoseLandmark.LEFT_ELBOW.value],
                                      landmarks[mp_pose.PoseLandmark.LEFT_WRIST.value])

    # Get the angle between the right shoulder, elbow and wrist points.
    right_elbow_angle = calculateAngle(landmarks[mp_pose.PoseLandmark.RIGHT_SHOULDER.value],
                                       landmarks[mp_pose.PoseLandmark.RIGHT_ELBOW.value],
                                       landmarks[mp_pose.PoseLandmark.RIGHT_WRIST.value])

    # Get the angle between the left elbow, shoulder and hip points.
    left_shoulder_angle = calculateAngle(landmarks[mp_pose.PoseLandmark.LEFT_ELBOW.value],
                                         landmarks[mp_pose.PoseLandmark.LEFT_SHOULDER.value],
                                         landmarks[mp_pose.PoseLandmark.LEFT_HIP.value])

    # Get the angle between the right hip, shoulder and elbow points.
    right_shoulder_angle = calculateAngle(landmarks[mp_pose.PoseLandmark.RIGHT_HIP.value],
                                          landmarks[mp_pose.PoseLandmark.RIGHT_SHOULDER.value],
                                          landmarks[mp_pose.PoseLandmark.RIGHT_ELBOW.value])

    # Get the angle between the left hip, knee and ankle points.
    left_knee_angle = calculateAngle(landmarks[mp_pose.PoseLandmark.LEFT_HIP.value],
                                     landmarks[mp_pose.PoseLandmark.LEFT_KNEE.value],
                                     landmarks[mp_pose.PoseLandmark.LEFT_ANKLE.value])

    # Get the angle between the right hip, knee and ankle points
    right_knee_angle = calculateAngle(landmarks[mp_pose.PoseLandmark.RIGHT_HIP.value],
                                      landmarks[mp_pose.PoseLandmark.RIGHT_KNEE.value],
                                      landmarks[mp_pose.PoseLandmark.RIGHT_ANKLE.value])

    # ----------------------------------------------------------------------------------------------------------------

    leftFoot = landmarks[mp_pose.PoseLandmark.LEFT_FOOT_INDEX.value]
    rightFoot = landmarks[mp_pose.PoseLandmark.RIGHT_FOOT_INDEX.value]

    if left_shoulder_angle > 35 and left_shoulder_angle < 55 and right_shoulder_angle > 35 and right_shoulder_angle < 55:
        # Check if one leg is straight.
        if left_knee_angle > 170 and left_knee_angle < 190 and right_knee_angle > 170 and right_knee_angle < 190:
            if 550 < leftFoot[1] and leftFoot[1] < 610 and 550 < rightFoot[1] and rightFoot[1] < 610:
                label = 'Jump!'

                # ----------------------------------------------------------------------------------------------------------------

    # Check if the pose is classified successfully
    if label != 'Not jumping':
        # Update the color (to green) with which the label will be written on the image.
        color = (0, 255, 0)

    # Write the label on the output image.
    cv2.putText(output_image, label, (10, 30), cv2.FONT_HERSHEY_PLAIN, 2, color, 2)

    # Return the output image and the classified label.
    return output_image, label

    

# Network Connection
For seed jumpers, the Python program (exercise detection) plays the role of the server.  
This program checks the progress of exercise and generates information primarily. The information is communicated to the client via a connection.  
  
First, when the server opens the connection and waits for a request, the client sends the request and receives an answer.  
*So, the server must be open for connection.*

```
HOST = ""
PORT = 7777
s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
print('socket created')
s.bind((HOST, PORT))
print('Socket bind complete')
s.listen(1)
print('socket now listening...')
```
Open the socket server and wait for the client's request.  

```
 conn, addr = s.accept()
    print('Connected by?!', addr)
    data = conn.recv(1024)
    result = data.decode("utf-8")
    print('rcv :', result, "len: ", len(data))
```
The detection also starts at the request of the client.  
Client has exercise program information.  

```
 output = str(percent) + "#" + str(combo)
        conn.sendall(output.encode())
        #print("percent: ", percent)
        conn.close()
```
Communicate the progress of the exercise to the client.  
- In *Endless* mode, percentage information is not transmitted.  