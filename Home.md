# Seed Jumper

Seed jumper is a posture recognition jump rope program using CV libraries. In the linked app, you can monitor your exercise status, acquire seeds or plants as a reward for exercise, and decorate your personal garden with the acquired content.  
  
[[Presentation for Introduction]](https://youtu.be/vjxQtxIVHcM)

# Motivation
![intro](https://user-images.githubusercontent.com/82634312/160761510-62952cf6-7481-4038-bc34-6c416e3525c3.PNG)
# System Architecture
![systemStructure](https://user-images.githubusercontent.com/82634312/160762305-ae12635d-7ba6-43a2-bd9a-8d290d8a3e24.PNG)


# Network Connection
This is a page for guide connection structure.

![connection_structure](https://user-images.githubusercontent.com/82634312/160727611-4c0b3707-7edc-4c53-a395-7be767df8fe5.PNG)

The connection to the seed-jumper basically uses socket communication, and the client receives information from the server.  
The Python program (exercise detection) plays the role of the server. Therefore, the application acts as a client in the seed jumper.  
  
Information will continue to be updated via communication. 
- [Server](https://github.com/Jaeuk1211/Seed-jumper/wiki/Python#network-connection) 
- [Client](https://github.com/Jaeuk1211/Seed-jumper/wiki/App#network-connection)  


# DataBase
![firebase](https://upload.wikimedia.org/wikipedia/commons/thumb/b/bd/Firebase_Logo.png/1200px-Firebase_Logo.png)
Google Firebase is a Google-backed application development software that enables developers to develop iOS, Android and Web apps. Firebase provides tools for tracking analytics, reporting and fixing app crashes, creating marketing and product experiment. Firebase is categorized as a NoSQL database program, which stores data in JSON-like documents.

We use Firebase to store and manage our users' exercise records efficiently.