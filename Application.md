![pages](https://user-images.githubusercontent.com/79966717/161407895-a5721950-8300-4e1e-ad74-4bbef4c06a03.JPG)

Seed jumper application is an important factor in motivating users to exercise.  
An application is the closest mobile form to modern people, and is the most effective form of continuing to communicate with users.  
We expect continuous motivation from close contact with user by this.  
  
_**Our Seed Jumper app consists of three main parts.**_
* **Main Page**  
-Calorie Consumption Check  
-Exercise  
* **Garden**  
* **My Page**  
  
Each element helps exercise and stimulates the desire to collect, stimulating a sense of accomplishment and motivation. It also helps users manage their own exercise records.  

The reason for the low usability of the existing healthcare applications is that it is not easy for users to use mobile healthcare applications and there is no strong motivation for continuing health care or positive changes in health. _(양희원 (2018).소비자의 스마트폰 사용행태 분석과 모바일 헬스케어 어플리케이션의 기능 및 사용의도에 대한 연구. 석사학위, 대전대학교 대학원, 13)_  
Interaction with users, which was lacking in existing applications, is designed so that users can respond to feedback in real time through sensory feedback and game elements. During exercise, it responds to auditory feedback to achieve a goal, and creates an exercise application so that interaction and motivation can occur immediately through scores and rankings that are checked after exercise is over. _(최낙환, 정연찬 (2018). 셀프 트레이닝을 위한 피트니스 디바이스 개발에 관한 연구. 한국HCI학회 학술대회, 193-196)_  
We try to improve the problems of the existing application. It should be differentiated from existing products in terms of exercise effect and motivation.

# 1. Main Page  
Through a simple application UI, user can use the app conveniently.  
It consists of a **calorie consumption check** part and an **exercise mode selection** part.

## Calorie Consumption Check
User can check _how many calories they burned today_ in the text view at the top, and easily check _how many calories they have reached their planned calories burned_ through a circular progress bar.

The planned calorie consumption can be set through the exercise scheduler on **My Page**.

## Exercise
There are two modes of exercise program.
- **Challenge**
- **Endless**

The exercise class works through communication with the exercise detection server.  
For programming information, please visit [here](https://github.com/Jaeuk1211/Seed-jumper/wiki/App#network-connection).  

> ### Challenge Mode   
In the challenge program, you can choose the **difficulty level** and **genre**.  
To play the upper level, lower level should be cleared.  
Through this, users who are not familiar with exercise can gradually increase their exercise intensity. 
  
The challenge mode also provides sound feedback. 
In addition to voice counting, it induces user motivation through music. The type of music can be selected by genre selection.  
Also, the level and genre determine the items that can be obtained after clearing the exercise. Experience various exercise programs and acquire various items. the items can be used on the garden page. 

> _**Information for exercise programs and items:**_  
>  
> ![programs](https://user-images.githubusercontent.com/82634312/160770390-8a7f252d-a5cc-4d4d-90d4-abfd8dacf81b.PNG)  


> ### Endless Mode

Endless mode is appropriate to test the user's current athletic ability.  
When entering this mode, an exercise program is recommended based on the user's exercise record.  
This mode does not stop until the user stops exercising. users test their physical and endurance with programs that best suit them.  
     
There are no musical elements like the challenge mode, but it feeds back the user's exercise status through voice counting.  
Endless mode can also acquire items. There is a list of items different from the challenge.  


# 2. Garden
![garden](https://user-images.githubusercontent.com/82634312/161898727-de345a80-2b55-476f-bc6a-776c0855dec6.png)  
   
This is a space where you can use the items obtained by the achievement of the exercise program.  
Users can decorate their own gardens with items they own.   
The Garden page supports fields where items can be placed, item selection slots, and deletion.  
All garden information is stored and managed in a user-specific database.
## field
![field](https://user-images.githubusercontent.com/82634312/161897009-b80ad19a-94a0-4865-8774-04714eafe3d4.png)  
The garden is made up of squares of 3×3. Users can place and decorate up to 9 items.  
If the user tries to place nine or more items, a guide message is output.  
When the field does not have any items, a message is output even if you press the delete button.  
   
Garden field information changed by the user is stored in real time.  
That is, the user's garden is accurately stored by storing the garden information immediately after the change.


## items
![recyclerView](https://user-images.githubusercontent.com/82634312/161897366-58ac72ca-3188-4c31-8796-16db2bdb5a84.png)  

Items appear in the RecyclerView at the bottom of the screen.  
Items can be checked through scrolling in the horizontal direction.  
The button at the top of the RecyclerView indicates the type of item.  
Plant items can be checked when the pot icon is in the state. the house icon state can check the list of garden objects.  
   
All items are initially unavailable. The item at this time is shown as a lock image.  
Each item has a release condition, so items are acquired step by step according to the user's exercise achievement.  
Item information held by the user is stored in a database.  
   
    
    
> _**Images for items:**_  
>  
> ![items](https://user-images.githubusercontent.com/82634312/161897831-ade483ac-4943-45cd-97be-b8458f4fbf0c.png)  

# 3. My Page
It consists of the exercise history and performance.  
The contents user can check are as follows:
* **Exercise Scheduler**
* **Total Exercise Records**
* **Change User Information**

> ## Exercise Scheduler  
![scheduler](https://user-images.githubusercontent.com/79966717/161408268-2e4fec8b-267d-459e-b704-0ebd20ef8ed6.JPG)  
User can enter a planned calorie consumption for each date and leave a note. Through the memo box, the user can leave a record of the day's exercise sepecifically. User can manage the exercise goals and records for each date in detail.

> ## Total Exercise Records  
The accumulated total exercise records stored in the application are shown.  
![imageCapture](https://user-images.githubusercontent.com/79966717/161408033-bd24f1c8-c7b5-495a-a7ed-cb7468679275.JPG)  

The contents included in the total exercise records are **the accumulated total exercise time**, **the accumulated total number of skipping ropes**, and **the accumulated total calorie consumption**. Records are continuously updated as user exercises.

> ## Change User Information  
![modifyInfoPage](https://user-images.githubusercontent.com/79966717/161408001-91ce2198-d9f4-42a7-90fb-d39b31d00a61.JPG)  
Users can change their name, password, and weight.  
Entering the current weight accurately helps users calculate their exact calories burned. (If not entered, calories are calculated based on the basic weight of 55kg.)
  

# 4. Network Connection
The application acts as a client in the seed jumper. 
Communication takes place in the exercise class.  
The client receives and displays the progress of the exercise from the server while delivering the exercise program information.  
The information continuously is updated.    

## Start Connection  
```
MyClientTask myClientTask = new MyClientTask(address, portNum, message);
        myClientTask.execute();
```
Method for the client to initiate communication.  
Put in onCreate() class.  
   
### MyClientTask()  
```
//socket communication class
public class MyClientTask extends AsyncTask<Void, Void, Void>
```
Socket communication is run by thread.  

## doInBackground()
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

