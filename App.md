![GUI](https://user-images.githubusercontent.com/82634312/160730901-632eceeb-c6d5-4edf-b80f-559e9db276c1.PNG)

# Network Connection
This is a page for guide coonection structure.
- OverView
- Server
- Client

## Overview
![connection_structure](https://user-images.githubusercontent.com/82634312/160727611-4c0b3707-7edc-4c53-a395-7be767df8fe5.PNG)

The connection to the seed-jumper basically uses socket communication, and the client receives information from the server.  
Information will continue to be updated via communication.  

First, when the server opens the connection and waits for a request, the client sends the request and receives an answer.  
*So, the server must be open for connection.*

## Server
For seed jumpers, the Python program (exercise detection) plays the role of the server.  
This program checks the progress of exercise and generates information primarily. The information is communicated to the client via a connection.  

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

```
 conn, addr = s.accept()
    print('Connected by?!', addr)
    data = conn.recv(1024)
    result = data.decode("utf-8")
    print('rcv :', result, "len: ", len(data))
```

```
 output = str(percent) + "#" + str(combo)
        conn.sendall(output.encode())
        #print("percent: ", percent)
        conn.close()
```

## Client
```
MyClientTask myClientTask = new MyClientTask("127.0.01", 7777, message);
        myClientTask.execute();
```
```
//socket communication class
public class MyClientTask extends AsyncTask<Void, Void, Void>
```

```
@Override
        protected Void doInBackground(Void... arg0) {

            try {
                while(percent < n)
                {
                   //put your code...
                        }
                    });
                }

                socket.close();

            } catch (UnknownHostException e) {
            } finally{
                if(socket != null){
                    try {
                        socket.close();
                    } catch (IOException e) {
                        // TODO Auto-generated catch block
                        e.printStackTrace();
                    }
                }
            }
            return null;
        }
```
```
//socket communication class
    public class MyClientTask extends AsyncTask<Void, Void, Void>
```
```
//socket communication class
    public class MyClientTask extends AsyncTask<Void, Void, Void>
```
```
//socket communication class
    public class MyClientTask extends AsyncTask<Void, Void, Void>
```
