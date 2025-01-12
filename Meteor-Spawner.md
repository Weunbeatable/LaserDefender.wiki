Here is a breakdown of the spawner. 

It is important to note like the interactable spawner the Meteor Spawner is a single instance on any level. It runs on the singleton principle so a static instance of the class is available for easy referencing. 
![image](https://github.com/user-attachments/assets/8522a86f-81ff-4c33-907f-a5ca8572c626)


The spawner handles the type of meteor to spawn, arrays containing the sprites that are used to construct the meteors and their associated levels. 
The bounds of the collider used to spawn the meteors 
and various randomizers that control how meteors are spawned and their frequency (these values are exposed to ensure easy editing in the inspector). 

![image](https://github.com/user-attachments/assets/fe0ec7cc-8561-4f8e-9bfc-da6e989bd31f)

The main logic of the spawner is handled in one function _Create_Meteor_Logic(). This function is called whenever a timer reaches 0 allowing for the creation of a new asteroid. 

![image](https://github.com/user-attachments/assets/e7d5c2c9-3964-4616-b058-1944cb8fe282)


Finally there are various Getters to allow for access to these values and variables in other functions. 

![image](https://github.com/user-attachments/assets/b720c45c-5212-4191-b8b0-1ab4d741f6fe)

