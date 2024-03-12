# MyGamingList Wiki Version 2.7 (Itr 0 & 1 & 2) 

***

## Table of contents:

1. Major Source Files
1. Packages  
1. Architecture
1. Sketch

***

## 1: Source Files;

####   1.1 Game.java

Game.java is a source file that deals with game information. It is a POJO class, that allows us to convert the game info from our database to an object. 

####   1.2 MostPlayed.java

MostPlayed.java is a source file that uses the Steam Web API to get IDs of the most played games. It then uses our database to get the information of the game.

####   1.3 PopReleases.java

PopReleases.java is a source file that that uses the Steam Web API to get IDs of the most popular released games. It then uses our database to get the information of the game.

####   1.4 Main.java

Main.java is the main project file directly driving the GUI.

####   1.5 GUIMain.java

GUIMain.java is the main GUI driver, managing the java frame, the classes GUIMainMenu and GUIGame, and the program header.

####   1.6 GUIMainMenu.java

GUIMainMenu.java is a source file that deals with everything in the main menu.

####   1.7 GUIGame.java

GUIGame.java is a source file that deals with everything in the game page.

####   1.8. Database.java

Database.java is an interface that has all fields required to connect to our live database.

####   1.81. StubDatabase.java

StubDatabase.java is an interface that has all fields required to connect to our stub database.

####   1.82. GameData.java

GameData.java has the necessary methods that allows us to grab, add, and/or modify game data stored in our live database.

####   1.83. StubGameData.java

A subclass to GameData.java that allows us to grab/modify the game data stored in our stub database.

####   1.84. UserImpl.java

UserImpl.java has the necessary that allows us to grab, add, and/or modify user data stored in our live database. 

####   1.9. User.java

User.java is a file that deals with the creation of a user object in our application which comes equipped with the username and password fields.

***

## 2: Packages

#### src

src is a package that holds the majority of our files for application use. This includes quite a bit of files which include Review.java, PopReleases.java, MostPlayed.java, Game.java, Main.java, GUIGame.java, GUIMain.java, and GUIMainMenu.java for starters. Since our last release we have added in more classes and new GUI to expand our application, like User.java, and Review.java, which deal with user objects and making comments and reviews about a game.

#### test

test is a package that holds all the JUnit Test files. This includes TestGame.java, TestDatabase.java, TestMostPlayedPopReleases, TestReview.java, and TestUsersImpl.java which have been split up into unit testing and integration test folders as needed.

#### database

database is a package that holds the database functionality when it comes to adding, modifying, and accessing games in our application. The package includes Database.java., GameData.java, StubDatabase.java, StubGameData.java, and UsersImpl.java.

***

## 3: Architecture

####  1.1 Internal Components

Internal Components include the classes in the packages of src, and test in addition to the database classes inside the database.

####  1.2 External Components

External components include the lib folder, which is composed of 3 main groups, the testing jars for testing purposes, the Jackson jars for our API, and the MongoDB jars which compose our database. This hasn't changed since Itr 1 but we have included new databases like stub and user.

***

## 4: Sketch

Based on the internal and external components of ver 1.0 - newly adapted to match our new application.

![architectureSketch](https://github.com/AbdelrahmanMerdan/MyGamingList/blob/LoginReview_Test/Documents/(New)%20architectureSketch)

***

          

 
