page for python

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