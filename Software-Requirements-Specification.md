# Software Requirements Specification of Scavenger Hunt Game Using BLE Beacon

Ümmügülsüm Kaşıkçı, Aslıhan Asena Şahin, and Nuri Akseli

(c1311028, c1311054, c1611653)@student.cankaya.edu.tr

Department of Computer Engineering, Çankaya University, Turkey

November 23, 2018


## Table of Contents

1. Introduction
	
	1.1 Purpose

	1.2 Scope

	1.3 Glossary

	1.4 Overview of the Document

2. Overall Description

	2.1 Product Perspective

	2.2 Product Functions

	2.3 User Characteristics

	2.3.1 Players

	2.3.2 Game Creators

	2.2.3 Admin

3. Specific Requirements

	3.1 External Interface Requirements

	3.1.1 User Interfaces

	3.1.2 Hardware Interfaces

	3.1.3 Software Interfaces

	3.1.4 Communications Interfaces

	3.2 System Features

	3.2.1 Log In and Register Features

	3.2.1.1 Introduction of Feature

	3.2.1.2 Stimulus/Response Sequence

	3.2.1.3 Associated Functional Requirements

	3.2.1.3.1 Log In System

	3.2.1.3.2 Registration System 

	3.2.2 Defining Games Features

	3.2.2.1 Introduction of Feature

	3.2.2.2 Stimulus/Response Sequence

	3.2.2.3 Associated Functional Requirements

	3.2.2.3.1 Game System

	3.2.3 Scoreboard Features

	3.2.3.1 Introduction of Feature

	3.2.3.2 Stimulus/Response Sequence

	3.2.3.3 Associated Functional Requirements

	3.2.3.3.1 Scoreboard System

	3.2.4 Beacon Operations Features

	3.2.4.1 Introduction of Feature

	3.2.4.2 Stimulus/Response Sequence

	3.2.4.3 Associated Functional Requirements

	3.2.4.3.1 Beacon Operations

	3.2.5 Tracking and Managing Games Features

	3.2.5.1 Introduction of Feature

	3.2.5.2 Stimulus/Response Sequence

	3.2.5.3 Associated Functional Requirements

	3.2.5.3.1 Tracking System

	3.3 Performance Requirements

	3.4 Design Constraints

	3.4.1 Main Example: Scavenger Hunt Game

	3.4.2 Software Language

	3.4.3 Data Management System

	3.4.4 Determining Location

	3.5 Software System Requirements

	3.5.1 Usability

	3.5.2 Portability

	3.5.3 Performance

	3.5.4 Scalability

	3.5.5 Security

## List of Figures

Figure 1 The Flowchart Diagram of Log In System

Figure 2 The Use Case Diagram of Registration System

Figure 3 The Use Case Diagram of Game System

Figure 4 The Use Case Diagram of Scoreboard System

Figure 5 The Use Case Diagram of Beacon Operations

Figure 6 The Use Case Diagram of Tracking and Managing System

## 1. Introduction
### 1.1 Purpose
The purpose of this document is to define the application that is called the Scavenger Hunt Game Using BLE Beacon. The system is formed with an iBeacon device and a mobile application. This application aims to be a mobile game which is using fun and creative game dynamics in it. Collecting points by doing the specified jobs in the given task list to get the highest point is the goal of this game. This document describes the application. Requirements of the project are given in this document.

### 1.2 Scope
Nowadays, people’s jobs are becoming monotonous and they want to have fun in their daily lives. In work life, people are may not adapt themselves to their works or workplaces. Else, their lives became boring or they just wanted to interest in other stuffs. Therefore, their work efficiency will decrease. This is same for students. Once a student is feeling bored, they do not want to do anything willingly. This mobile application will be a Scavenger Hunt Game’s mobile version so this application will make people’s jobs funnier. Schools and universities can use it to create teams to get done the given tasks. Or, kids can use it just for fun. This application’s main goal is to make everyday life funnier and adapt people to their living space more easily.

### 1.3 Glossary
![1](https://user-images.githubusercontent.com/44158744/48958028-86646400-ef6d-11e8-8511-e23bb402a638.png)

### 1.4 Overview of the Document
In this document, we indicated the main parts of Scavenger Hunt Game. We explained the goals of our mobile application and described how the mobile application would work. We mentioned about the functionalities of the system. Both functional and non-functional requirements are mentioned in different sections.

## 2. Overall Description
### 2.1 Product Perspective
As mentioned earlier, this application is mobile version of the Scavenger Hunt Game. So, it has similar rules in this application. Users have some roles like becoming players or game creators. Game creators create areas and give some missions to their players. Then, players try to do the given missions with Bluetooth Low Energy Beacons and try to earn points to get the highest score. BLE Beacons just provide the necessary GPS signals and with this signal the system confirms that the task has been completed. In this way, people interact with each other and they strengthen the relationships between them.

### 2.2 Product Functions
The main purpose of the Scavenger Hunt Game Using BLE Beacon project is to maximize work efficiency and make people happy. In this way, people’s life quality can increase and people can build stronger relationships with each other. With this application people can have:
* Skill of work sharing
* Time management
* Easily adapt to group work
* Competitive spirit.

For doing all of these, the application should be dynamic, it cannot be static. Also, it will have security functions to secure users’ informations and it will have easy to use interface to be playable by every age user.

### 2.3 User Characteristics
### 2.3.1 Players
Players must have register to the mobile application as players.

Players must know how to use the mobile application.

### 2.3.2 Game Creators
Game creators must have register to the mobile application as game creators.

Game creators must know how to use the mobile application.

### 2.2.3. Admin
Admin must have knowledge about software development life cycle.

Admin must have knowledge about Android platform.

## 3. Specific Requirements
### 3.1 External Interface Requirements
### 3.1.1 User Interfaces
The user interface will be worked on mobile devices which has Android operating system version 7.0 or above.

### 3.1.2 Hardware Interfaces
The application will be required mobile devices with Bluetooth hardware on it because BLE Beacon is a Bluetooth technology device.

### 3.1.3 Software Interfaces
There are not any external software interface requirements.

### 3.1.4 Communications Interfaces
There are not any external communications interface requirements.

### 3.2 System Features
### 3.2.1 Log In and Register Features
### 3.2.1.1 Introduction of Feature
This feature is about how to access to the system. All users need to register first to use the system. They also have their own authority. This authority used to perform access control in the system; and, if they use their own information correctly, they can get into the system. Admin has the ability to manage the users and their authority.

### 3.2.1.2 Stimulus/Response Sequence
Stimulus: A user attempts to get into the system.

Response: The system authenticates the user.

***

Stimulus: A user attempts to register in the system.

Response: The system check the user already registered.

***

Stimulus: Admin attempts to change a user’s authority as admin.

Response: The user is admin now.

### 3.2.1.3 Associated Functional Requirements
### 3.2.1.3.1 Log In System
**Description:** In log in system, all actors are able to log in to the system; and, if they gave wrong informations to the system, there will be a log in exception to protect system’s safety. And also, all actors are able to change their passwords and log out from the system. The flowchart diagram of log in system is shown in Figure 1.

![f0](https://user-images.githubusercontent.com/44158744/48958323-3b4b5080-ef6f-11e8-9406-9a2de1b67411.png)
_Figure 1 The Flowchart Diagram of Log In System_

3.2.1.3.2 Registration System
Description: In registration system, players can register as a player or game creator; but no supervisor can register, because supervisors need to take this authority form another supervisor. The use case of registration system is shown in Figure 2.

![f1](https://user-images.githubusercontent.com/44158744/48958342-5d44d300-ef6f-11e8-9e23-25747f748b25.png)
_Figure 2 The Use Case Diagram of Registration System_

### 3.2.2 Defining Games Features
### 3.2.2.1 Introduction of Feature
This feature can be count as basic element of the system. In this feature, game creators decide which missions will be in the game areas; and the players who are registered to a specific area will try to do the missions. If the mission is about taking a photo, game creators will control the photos and give points to players; but if game creators just want players to spend some time in somewhere, the system will determine players’ time and give their points automatically.

### 3.2.2.2 Stimulus/Response Sequence
Stimulus: A game creator attempts to add a mission to the system.

Response: The mission is added for his/her players.

***

Stimulus: A player attempts to upload a photo for mission.

Response: The photo is uploaded to the system.

***

Stimulus: A game creator attempts to change a mission.

Response: The mission is changed.

### 3.2.2.3 Associated Functional Requirements
### 3.2.2.3.1 Game System
**Description:** In missions system, game creators can give a mission, change its points or change all of it, and players can do the missions and they can upload a photo. The use case diagram of game system is shown in Figure 3.

![f2](https://user-images.githubusercontent.com/44158744/48958371-8bc2ae00-ef6f-11e8-9a48-4141a943feac.png)
_Figure 3 The Use Case Diagram of Game System_

### 3.2.3 Scoreboard Features
### 3.2.3.1 Introduction of Feature
This feature can be count as the goal of the system. When players do their missions correctly, they gain mission points. This game can count as a competitive game with the scoreboard, because if a player complete all of the missions correctly, he/she gains the highest score and see himself/herself at the top of his game’s scoreboard.

### 3.2.3.2 Stimulus/Response Sequence
Stimulus: A game creator attempts to see the scoreboard.

Response: The system shows the scoreboard that belongs to his areas to the game creator.

***

Stimulus: A player attempts to see the scoreboard.

Response: The system shows the scoreboard to the player.

### 3.2.3.3 Associated Functional Requirements
### 3.2.3.3.1 Scoreboard System
**Description:** In this feature, players can track their score and they can compare their scores with others. Also, game creators can see the scoreboard that belongs to their areas and they can see who their champion is. The use case diagram of scoreboard system is shown in Figure 4.

![f3](https://user-images.githubusercontent.com/44158744/48958387-ae54c700-ef6f-11e8-97b4-56fd72a73db7.png)
_Figure 4 The Use Case Diagram of Scoreboard System_

### 3.2.4 Beacon Operations Features
### 3.2.4.1 Introduction of Feature
This feature can be used to identify areas and it is used to understand the players which are in these areas during the missions. In this way, the system verifies the players’ locations and it determines when players begin to their missions.

### 3.2.4.2 Stimulus/Response Sequence
Stimulus: A game creator attempts to add a beacon.

Response: Beacon added in to the system.

***

Stimulus: A player attempts to end his/her mission.

Response: The system verifies his/her location and ends his/her mission.

### 3.2.4.3 Associated Functional Requirements
### 3.2.4.3.1 Beacon Operations
**Description:** In the beacon system, game creators can add beacons to symbolize the areas or eject a beacon. And, players can connect them with their device’s Bluetooth module. After that, when a player starts to do a mission, the system will check the player’s location. The use case diagram of beacon operations is shown in Figure 5.

![f4](https://user-images.githubusercontent.com/44158744/48958411-cdebef80-ef6f-11e8-8434-ce3d6b557ea5.png)
_Figure 5 The Use Case Diagram of Beacon Operations_

### 3.2.5 Tracking and Managing Games Features
### 3.2.5.1 Introduction of Feature
In this feature, game creators can follow their mission’s success and they can decide to make the missions harder or easier than before; and players can track his/her own report. Also, game creator can open his/her area and manage it. If something goes wrong, the system admin can close the areas.

### 3.2.5.2 Stimulus/Response Sequence
Stimulus: A game creator attempts to track his/her missions’ situation.

Response: The system shows a report to the game creator.

***

Stimulus: A supervisor attempts to close an area.

Response: The area is closed in the system.

### 3.2.5.3 Associated Functional Requirements
### 3.2.5.3.1 Tracking System
**Description:** In this feature, game creators can track the players and see how many player can do or cannot do his/her missions. Also, players can see the report that shows their performance in the missions. In addition, game creators can open an area and close areas. Also, the system admin can close the areas. The use case diagram of the tracking and managing system is shown in Figure 6.

![f5](https://user-images.githubusercontent.com/44158744/48958430-f247cc00-ef6f-11e8-98a9-74a24ea3448c.png)
_Figure 6 The Use Case Diagram of Tracking and Managing System_

### 3.3 Performance Requirements
For the Scavenger Hunt Game to work properly, user’s device must not be on battery safe mode; because in this mode, Bluetooth module cannot work stable and Bluetooth must be always on. Also, players must be in the range of beacon device to end his/her missions. If beacon’s signal is low, system may not approve the missions.

### 3.4 Design Constraints
### 3.4.1 Main Example: Scavenger Hunt Game
This game will be a mobile application of scavenger hunt game, so the rules will be similar with it.

### 3.4.2 Software Language
All coding parts will be done in standards of Android programming.

### 3.4.3 Data Management System
For database, Google’s firebase system will be used.

### 3.4.4 Determining Location
BLE Beacon devices used for determining location.

### 3.5 Software System Requirements
### 3.5.1 Usability
The mobile application will have easy interfaces and it will be used easily by any user.

### 3.5.2 Portability
Scavenger Hunt game must work in every current Android device. It is designed for the devices with Android version 7.0 and above, so it must work properly with current version of Android platform.

### 3.5.3 Performance
The mobile application must open in maximum three seconds, work without freezing and respond as fast as it can. 

### 3.5.4 Scalability
The mobile application will not need so powerful hardware, so it will work properly on standard Android devices.

### 3.5.5 Security
In this mobile application, users must log in to get into the system and user’s information will store safely in the system. Therefore, other users cannot access it. BLE Beacon devices work in one direction, so it will not give a location information to other users.