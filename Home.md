# **User Guide:**

**Buttons:**
The "Spawn Male" and "Spawn Female" buttons spawn their respective prefabs into the game. Those characters are assigned a random name in Start() when they're instantiated.
The "Sing for the dead" button makes all living (currently active) vikings sing a randomly selected song featuring the name of one of their fallen brothers or sisters.

![image](https://github.com/user-attachments/assets/2fdbe569-a5d9-4367-997b-bf8deeb40591)


**Name list:**
The list of names is created as a text file at game start. This is done through the "NameGeneratorScript.cs" script. 
It should work exactly the same with any number of names in the file and the names can be changed to anything. The script is attached to the "NameGenerator" game object.

![image](https://github.com/user-attachments/assets/d721b2dd-a4a6-44ac-b42e-9d831ff2a46a)


**Song list:**
The song list can be accessed through the "DialogueScript.cs" script that is attached to the "DialogueManager" game object. These songs should be set in the inspector with the current functionality.
The way it works it the script takes the first part of the song from the "Unused Songs 1" list, and the second part of the song from "Unused Songs 2". Between them is a randomly selected character name of a character that has been destroyed (or "died").
For a character to die currently, you need to click on them with the mouse, upon which you will find them added to the "Fallen Names" list in the Name Generator Script.

![image](https://github.com/user-attachments/assets/6643b16d-0192-4d6c-9dd2-68ed21cfe8f9)

