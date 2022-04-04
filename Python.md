Page for python

# Python function

There are 3 functions in the Python program [detectPose(), calculateAngle(), classifyPose()].

We have modified 'GoogleMediapipe' and got some insights from 'Bleed AI''s YouTube Video [Real-Time 3D Pose Detection & Pose Classification | Mediapipe | OpenCV | Python]

<img width="1026" alt="스크린샷 2022-04-04 오후 7 51 35" src="https://user-images.githubusercontent.com/76028521/161529273-012382a7-f611-4fc8-96ab-0044269456b3.png">

## detectPose()

'''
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
'''

## calculateAngle()

'''
'''

## classifyPose()

'''
'''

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