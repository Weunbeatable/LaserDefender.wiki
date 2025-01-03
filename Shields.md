Implemented similarly to The health mechanic, shields will sit on top of the player or enemies at all times. 
Shields will function in Three main archetypes 
Replenishing,
non replenishing
Reflectors
Reflectors will be a subcategory of non-replenishing, to avoid complexity I won't be adding replenishing reflectors which could force certain gameplay moments. 

Shields that replenish will be set on a timer. 
non replenishing shields will only be able to regain if you encounter a container that does so. 
Reflectors will continue to reflect projectile trajectories until they are depleted. (calculations for depletion logic will be implemented at a later date separately). 

![image](https://github.com/user-attachments/assets/a9060ab4-a1b6-453c-bbad-177766aef8d6)

There are multiple exposed fields, these fields encompass the logic of the shields and external parameters like material properties or accompanied sound effects. 
![image](https://github.com/user-attachments/assets/c7ebc47a-12ac-4c15-90f5-1778fa33aa7d)


There are also a set of exposed properties to make it easier to reference the shield component in different areas of the codebase and expose new gameplay opportunities.  (this will also help with the 3D pilot view in the future). 
![image](https://github.com/user-attachments/assets/30153bd4-c6f3-4968-982c-7d822d653906)

Most fields will be exposed in the Inspector for more efficient design. 