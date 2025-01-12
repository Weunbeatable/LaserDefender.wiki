Runs similarly to the Meteor spawner, differences being it doesn't Need a dictionary for values and it spawns in the position received from the destroyed asteroid. 
The logic is separated from update and runs on enable and disable via an event call

The Interactable that are meant to spawn are cached in arrays for the separate types so they can be called quicker upon instantiation 
![image](https://github.com/user-attachments/assets/1a9ff77e-5a3c-46fd-89be-2548692569ef)

Once the event is called a function that handles spawning of the correct type is called 

![image](https://github.com/user-attachments/assets/22a4c321-136d-4c3f-a120-e8d97534a893)
To see full function call and updated implementation please see script. 
