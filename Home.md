# MyGamingList Wiki Version 2.0 (Itr 0 & 1 & 2) 

***

## Table of contents:

1. Major Source Files
1. Packages  
1. Architecture
1. Sketch

***

## 1: Source Files;

####   1.1 Game.java

Game.java is a source file that deals with getting game information. It has multiple methods including a constructor, and initializing the various fields of the game object. In the constructor, Game, we call the Steam web API which handles the request to get a game based on the ID given and from there we set the various fields to that of the game requested.  

####   1.2 MostPlayed.java

MostPlayed.java is a source file that has 10 of the most played games on Steam which was obtained via the Steam Web API. This will act as a stub database. 

####   1.3 PopReleases.java

PopReleases.java is a source file that has 10 of the most popular released games on Steam which was obtained via the Steam Web API. This will act as another stub database. 

####   1.4 Review.java

Review.java is a source file that focuses on leaving reviews on the application. Where a user can go to a game and then leave a review for the game on the page. The file is a work in progress as it is for iteration 2.

####   1.5 Main.java

Main.java is the main project file directly driving the gui.

####   1.6 TestMostPlayedPopReleases.java

TestMostPlayedPopReleases.java is a source file that deals with testing the classes of MostPlayed and PopReleases.  

####   1.7 GUIMain.java

GUIMain.java is the main GUI driver, managing the java frame, the classes GUIMainMenu and GUIGame, and the program header.

####   1.8 GUIMainMenu.java

GUIMainMenu.java is a source file that deals with everything in the main menu.

####   1.9 GUIGame.java

GUIGame.java is a source file that deals with everything in the game page.

####   1.9.1 Database.java

Database.java is a file inside the database folder that contains the database of games that we use for our application. It includes methods that can get a game inside the database, update various game information and add a game to our database.  

***

## 2: Packages

#### src

src is a package that holds the majority of our files for application use. This includes quite a bit of files which include Review.java, PopReleases.java, MostPlayed.java, Game.java, Main.java, GUIGame.java, GUIMain.java, and GUIMainMenu.java.

#### test

test is a package that holds all the JUnit Test files. This includes TestGame.java, TestDatabase.java, and TestMostPlayedPopReleases. 

#### database

database is a package that holds the database functionality when it comes to adding, modifying, and accessing games in our application. The package includes Database.java

***

## 3: Architecture

####  1.1 Internal Components

Internal Components include the classes in the packages of src, and test in addition to the Database.java class inside the database 

####  1.2 External Components

External components include the lib folder, which includes a json jar file. This file contains the API we use to get games into our database. So far, all the classes inside the src and test folder use the library for their purposes. 

***

## 4; Sketch

Based on the internal and external components

![architectureSketch](https://github.com/AbdelrahmanMerdan/MyGamingList/assets/158077739/fab02389-f7f1-4981-b437-1a491c96bbf8)

***

          

 
