[Link to serialized dictionary influence](https://www.youtube.com/watch?v=x-ejym1WdjE)

## **Serializing Dictionaries for Asteroids**
As a custom solution serializing dictionaries allowing for easy updating and editing since serializing dictionaries is not a default option in Unities Inspector and paying for it (even though I already did...) would have been.... a waste... of ... money...

*Ahem*
The serialized dictionary is broken into two pure C# serializable classes that are added to the end of the meteor spawn script. 

### Dictionary fields 
The fields that will used for the dictionary, (the key value pairs) 
![image](https://github.com/user-attachments/assets/d6220db7-44a1-4caf-a195-36838a83ed15)


### Meteor damage values 
The values that represent the different damage levels for the meteors (meteors will have different stages to break into and an associated amount of damage
that they will take). 
![image](https://github.com/user-attachments/assets/40499591-eba8-4d79-ac75-8ef603090e7f)


This script contains one function and array. The purpose is to take the items passed into the array (which is serailizable and visible in the inspector) and passing them to the dictionary allowing for a serialized dictionary. 

This implementation allows for easy use in other scripts. Like the implementation seen here in the spawner. 
![image](https://github.com/user-attachments/assets/ac6e552d-5e6e-4b91-a071-7f9a0ac8b03e)

![image](https://github.com/user-attachments/assets/78d83b80-49e4-43b7-8605-b34f950f640b)

