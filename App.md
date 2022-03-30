![GUI](https://user-images.githubusercontent.com/82634312/160730901-632eceeb-c6d5-4edf-b80f-559e9db276c1.PNG)

Seed jumper applications are an important factor in motivating users to exercise.  
An application is the closest mobile form to modern people, and is the most effective form of continuing to communicate with users.  
We expect continuous motivation from close contact with user by this.  
  
Our seed jumper app consists of three main parts.
* Main Page  
-Information  
-Exercise  
  
* Garden
* My Page  
  
Each element helps exercise and stimulates the desire to collect, stimulating a sense of accomplishment and motivation.  
It also helps users manage their own exercise records. This is in a different direction from collection (관련 자료가 있었던것으로 기억함. 추가 필요). Additional motivation is required.  
  

# Main Page
## Information
칼로리 소모량과 원형 프로그레스바에 대한 설명을 작성하면 좋을것 같습니다...  

## Exercise
There are two modes of exercise program.
- Challenge
- Endless
The exercise class works through communication with the exercise detection server. For programming information, please visit [here](https://github.com/Jaeuk1211/Seed-jumper/wiki/App#network-connection).  

### Challenge Mode   
In the challenge program, you can choose the difficulty level and genre.  
To play the upper level, lower level should be cleared.  
Through this, users who are not familiar with exercise can gradually increase their exercise intensity. 
  
The challenge mode also provides sound feedback. 
In addition to voice counting, it induces user motivation through music. The type of music can be selected by genre selection.  
Also, the level and genre determine the items that can be obtained after clearing the exercise. Experience various exercise programs and acquire various items. the items can be used on the garden page. 

> Information for exercise programs and itmes:  
>  
> ![programs](https://user-images.githubusercontent.com/82634312/160770390-8a7f252d-a5cc-4d4d-90d4-abfd8dacf81b.PNG)  


### Endless Mode

Endless mode is appropriate to test the user's current athletic ability.  
When entering this mode, an exercise program is recommended based on the user's exercise record.  
This mode does not stop until the user stops exercising. users test their physical and endurance with programs that best suit them.  
     
There are no musical elements like the challenge mode, but it feeds back the user's exercise status through voice counting.  
Endless mode can also acquire items. There is a list of items different from the challenge.
  
# Garden
## field

## items

# My Page
마이페이지 부분 설명...
  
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

