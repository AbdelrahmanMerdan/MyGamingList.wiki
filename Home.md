# MyGamingList Wiki Version 1.0 (Itr 0 & 1) 

***

## Table of contents:

1. Major Source Files
1. Packages  
1. Architecture
1. Sketch


***

## 1: Major Source Files;

####   1.1 Game.java

Game.java is a source file that deals with getting game information. It has multiple methods including a constructor, and initializing the various fields of the game object. In the constructor, Game, we call the API which handles the request to get a game based on the ID given and from there we set the various fields to that of the game requested  

####   1.2 Menus.java

Menus.java is a source file that deals with displaying the menu as a graphical interface. It has one method, menus, which creates a menu which has a variety of information like "Home", "Friends", "Search", etc. 

####   1.3 GUI.java

GUI.java is a source file that deals with displaying the common style between each of our different pages. It has one method, GUI, which defines the basic GUI object that holds all the common features that each of the pages will contain.

####   1.4 GUIStore.java

GUIStore.java is a source file that stores all the components of the GUI in panels and creates, sets the default values, and displays them as a GUI. Things include, "Most Played", "Highest Rated", etc. 

####   1.5 TestGame.java

TestGame.java is a source file that deals with testing the class of Game.java. 

***

## 2: Packages

No files are currently stored under a package yet since there haven't been any dependencies integrated yet.

***

## 3: Architecture

####  1.1 Internal Components

Internal Components include the GUI, User and Game classes. More specifically the classes include but may not be limited to GUIStore.java, GUI.java, Menus.java, and Description.java.

####  1.2 External Components

External components include the lib folder, which includes a json jar file. This is the file that contains the API we use to get games into our database. So far, the Game class uses the lib but other classes also use the information contained in the game class - like the GUI classes to display the information which the game class processed from the external library.

***

## 4; Sketch

Based on the internal and external components

***

          

 
