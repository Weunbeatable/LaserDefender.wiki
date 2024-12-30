This system has been refactored to allow for a more streamline and re-usable approach. 
Taking inspiration from past games and PFF. The damage dealer component is left untouched.
Health is no longer a priority of the respective player or enemy classes. Instead it is given to a health component. 
Values relating to health and processing damage done are all kept on the health component. All the health component does is process health.
This allows for separation of concerns and allows the respective classes to act more as hubs/ managers for other scripts interacting with it resulting in less code in one script and more manageable maintenance. 

This extensibility also allows for adding the health component to virtually anything (sealed powerups) shields etc. Allowing for more creativity and freedom down the line and less re-writing of code. Samples of the old code and current system can be found below. 

> 
***Old implementation seen on player class
![image](https://github.com/user-attachments/assets/c40038c3-19d1-4ed4-a8be-8b9e3b6cdedb)

![image](https://github.com/user-attachments/assets/4885fc20-de5b-4a1f-900d-69c7997d3376)


Here the player health componenet was built in resulting in processing of players health stat and damage in one place. This works fine for a smaller system but it means the same was done to the enemy classes and to any object that would have been made. 


***
The same can be seen with displaying text
![image](https://github.com/user-attachments/assets/41dcfd37-5b86-4080-b2ce-92558941a54e)


Now concerns have been separated and there is a  dedicated health class that manages all things relating to health. 
![image](https://github.com/user-attachments/assets/0e5123aa-6d6f-4fb1-8dcd-81393625158d)
![image](https://github.com/user-attachments/assets/c9cd60d9-2637-48ae-b1f2-44bfbfdb2758)
![image](https://github.com/user-attachments/assets/3bf7a54e-71bc-46ab-b328-90dd8e0091eb)


Now health related values are separated. and event delegates have been introduced to allow separation on dying  logic, this allows for easier handling of systems. Also making it easier to configure expected reactions to different state changes in the game. 


