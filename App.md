![GUI](https://user-images.githubusercontent.com/82634312/160730901-632eceeb-c6d5-4edf-b80f-559e9db276c1.PNG)

# Main Page
## Exercise
There are two modes of exercise program.
- Challenge
- Endless

There are two modes of exercise program.
In the challenge program, you can choose the difficulty level and genre. Infinite mode recommends a program.  
The exercise class works through communication with the exercise server. For more information, please visit [here](https://github.com/Jaeuk1211/Seed-jumper/wiki/App#network-connection).
  
# Garden

# My Page
  
  
# Network Connection
the application acts as a client in the seed jumper. 
Communication takes place in the exercise class.  
The client receives and displays the progress of the exercise from the server while delivering the exercise program information.  
The information continuously is updated.    

```
MyClientTask myClientTask = new MyClientTask(address, portNum, message);
        myClientTask.execute();
```
Method for the client to initiate communication.  
Put in onCreate() class.  
  
  
```
//socket communication class
public class MyClientTask extends AsyncTask<Void, Void, Void>
```
Socket communication is run by thread.  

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
Write your task in the try syntax.  
This is where connection is run. Seed jumpers tried to keep up with information updates using loop statements.

