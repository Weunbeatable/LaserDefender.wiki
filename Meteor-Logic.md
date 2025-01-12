Logic for how meteors functions, the process taken to get there and some associated scripts 
The logic for the meteor contains the components that build up the meteor and associated values needed for the before and after cycle of the meteor. 
The position when it is destroyed in order to spawn an interactable. 
The list of sprites given to that newly created meteor. 
its spinning value, health and array size taken from the spawner. 
![image](https://github.com/user-attachments/assets/a231d471-7279-43f8-a422-4770ec2656e7)
![image](https://github.com/user-attachments/assets/8bf005bc-6b4e-4c69-ac4d-fb3eafe68c50)

The only action running in update is the spinning logic 
![image](https://github.com/user-attachments/assets/ec07306f-28c5-49a2-8d54-2a5f147b6da5)

Most of the logic is broken down in the ontriggerenter2D, 
Deciding how damage is processed, when to switch states of the asteroids and when to destroy the meteor (assuming it hasn't reached the shredder at the bottom). 
All this logic runs inside of the collider broken down into smaller functions. (Please review script for full logic as the script may be updated leaving parts of this page deprecated). 

Finally an event is triggered containing the position of the asteroid and the type in order to handle the logic for spawning the right type of item. 
![image](https://github.com/user-attachments/assets/4ae14569-126a-4c5d-9539-4953a5c8c3ef)
