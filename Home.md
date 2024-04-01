# MyGamingList 

***

## Table of contents:

1. Source Files
1. Packages  
1. Architecture
1. Sketch

***

## Source Files:

####   1.1 Game.java

Game.java is a source file that deals with game information. It is a POJO class, that allows us to convert the game info from our database to an object. 

####   1.1.2 MostPlayed.java

MostPlayed.java is a source file that uses the Steam Web API to get IDs of the most played games. It then uses our database to get the information of the game.

####   1.1.3 PopReleases.java

PopReleases.java is a source file that that uses the Steam Web API to get IDs of the most popular released games. It then uses our database to get the information of the game.

####   1.2 Main.java

Main.java is the main project file directly driving the GUI.

####   1.2.1 GUIMain.java

GUIMain.java is the main GUI driver, managing the java frame, the classes GUIMainMenu and GUIGame, and the program header.

####   1.3 GUIMainMenu.java

GUIMainMenu.java is a source file that deals with everything in the main menu.

####   1.3.1 GUIGame.java

GUIGame.java is a source file that deals with everything in the game page.

####   2.1 Database.java

Database.java is an interface that has all fields required to connect to our live database.

####   2.1.1 StubDatabase.java

StubDatabase.java is an interface that has all fields required to connect to our stub database.

####   2.2 GameData.java

GameData.java has the necessary methods that allows us to grab, add, and/or modify game data stored in our live database. These include stats/news as well.

####   2.2.1 StubGameData.java

A subclass to GameData.java that allows us to grab/modify the game data stored in our stub database.

####   2.3 UserImpl.java

UserImpl.java has the necessary that allows us to grab, add, and/or modify user data stored in our live database. 

####   2.3.1 User.java

User.java is a file that deals with the creation of a user object in our application which comes equipped with all the attributes a User has: username, password, Games, Friends, moderator, isPrivate.

####   2.4 Review.java

Review.java is a file that deals with adding and creating user reviews to games. Functions to deal with comments are also here as well.

####   2.4.1 GUIGameReviews.java

GUIGameReviews.java is a file that deals with displaying the reviews for games, or user reviews.

####   2.4.2 GUINewUserReview.java

GUINewUserReview.java is a file that deals with displaying the review creation window, which allows user to write their review.

####   2.5 GUIMyFriends.java

GUIMyFriends.java is a file that deals with displaying the user's friends, their reviews, and also allows users to add friends or make their account private.

####   3.1 TimeData.java

TimeData.java is a file that allows the program to monitor the day. It allows the program to detect when it is the next day.

####   3.2 NewsBlog.java

NewsBlog.java is a file that allows the program to store multiple News Blogs that we get from the Steam API call.

####   3.2.1 News.java

News.java is a file that deals with calling the Steam Web API to get the News Blogs for a certain game.

####   3.2.2 GUIGameNews.java

GUIGameNews.java is a file that deals displaying the multiple News Blogs for a certain game.

####   3.3 ModeratorImpl.java

ModeratorImpl.java is a file that adds moderator functionality to our database. Has functions that creates moderator-type accounts, and store moderator-type account data in our database.

####   3.3.1 Moderator.java

Moderator.java is a file that implements the unique feature a moderator can do, banning a user.

####   3.3.3 BannedUsers.java

BannedUsers.java is a file that allows the program to store the list of banned users from our database.

####   3.3.4 BannedUserList.java

BannedUsers.java is a file that allows the program to get the list of banned users from our database.

####   3.3.5 GUIModerator.java

GUIModerator.java is a file that allows moderators to interact with the unique feature they have, banning a user.

####   3.4 AutoSearch.java

AutoSearch.java is a file that implements autosuggest functionality in the search bar of our program. Uses MongoDB's search indexing and aggregation operators to accomplish.

***

## Packages

### src/main/java

#### mygaminglist

This package holds all the main files our application use. This includes all the source files mentioned above except for the "AutoSearch" class, and the classes that have "Data" or "Impl" in their name.

#### database

This package holds all the sources files that modify, add, and maintain the database.

### src/test/java

#### integration

This package holds the tests that uses multiple modules to test a given scenario. 

Includes TestGameData.java, TestMostPlayedPopReleases.java, TestMyReviews.java, TestReview.java, and TestUsersImpl.java.

#### unit

This package holds the tests that are mostly designed to test certain functions of a class or a single class's functions.

Includes TestGame.java, TestGameStats.java, TestNewsBlog.java, TestSearch.java, TestSort.java, TestTimeData.java, TestUserReviews.java.

***

## Architecture

####  1.1 Internal Components

Internal Components include the classes in the packages of src, and test in addition to the database classes inside the database.

####  1.2 External Components

External components include the lib folder, which is composed of 3 main groups, the testing jars for testing purposes, the Jackson jars for our API, and the MongoDB jars which compose our database. This hasn't changed since Itr 1 but we have included new databases like stub and user.

***

## Sketch

Based on the internal and external components of ver 1.0 - newly adapted to match our new application.

![architectureSketch](https://github.com/AbdelrahmanMerdan/MyGamingList/blob/LoginReview_Test/Documents/(Final)%20architectureSketch)

***

          

 
