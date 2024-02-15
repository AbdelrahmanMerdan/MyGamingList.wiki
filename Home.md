# MyGamingList Wiki Version 1.0 (Itr 0 & 1) 

***

## Table of contents:

1. Major Source Files
1. Packages  
1. Architecture
1. Sketch


***

## 1: Major Source Files;

####   1.1 Description.java

Description.java is a source file that deals with getting game information. It has two methods main, and getId. In the main method, we create an HTTP object that sends the request to get the game specified to the API. From there, the getId method handles the request and receives a string body which contains the game information. 

####   1.2 Menus.java

Menus.java is a source file that deals with displaying the menu as a graphical interface. It has one method, menus, which creates a menu which has a variety of information like "Home", "Friends", "Search", etc. 

####   1.3 GUI.java

GUI.java is a source file that deals with displaying the common style between each of our different pages. It has one method, GUI, which defines the basic GUI object that holds all the common features that each of the pages will contain.

####   1.4 GUIStore.java

GUIStore.java is a source file that stores all the components of the GUI in panels and creates, sets the default values, and displays them as a GUI. Things include, "Most Played", "Highest Rated", etc. 

***

## 2: Packages

No files are currently stored under a package yet since there haven't been any dependencies integrated yet.

***

## 3: Architecture

####  1.1 Internal Components

Internal Components include the GUI, User and Game classes. More specifically the classes include but may not be limited to GUIStore.java, GUI.java, Menus.java, and Description.java.

####  1.2 External Components

External components include the Game classes. More specifically the only class as of now that uses external dependencies like an API is the Description.java which makes a call to Steams Rapid API. 

***

## 4; Sketch

Based on the internal and external components

***

          

 
