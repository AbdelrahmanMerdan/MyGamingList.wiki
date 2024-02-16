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

####   1.2 MostPlayed.java

MostPlayed.java is a source file that deals with getting the most played games in our database. It works similar to Game.java when it comes to calling the API to handle the request to get the most played games.

####   1.3 TopReleases.java

TopReleases.java is a source file that deals with getting the top-released games in our database. It works similarly to Game.java when it comes to calling the API to handle the request to get the top released games.

####   1.4 Review.java

Review.java is a source file that focuses on leaving reviews on the application. Where a user can go to a game and then leave a review for the game on the page. The file is a work in progress as it is for iteration 2.

####   1.5 TestGame.java

TestGame.java is a source file that deals with testing the class of Game.java. 

***

## 2: Packages

#### scr

scr is a package that holds all of the files that are not the test cases. This includes Review.java, TopReleases.java, MostPlayed.java, and Game.java.

#### test

test is a package that holds one file - TestGame.java.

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

          

 
