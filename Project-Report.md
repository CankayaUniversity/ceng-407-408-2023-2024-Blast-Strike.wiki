# ÇANKAYA UNIVERSITY COMPUTER ENGINEERING
## CENG 407
## BLASTSTRIKE SOFTWARE REQUIREMENT SPECIFICATION (SRS)

### GROUP 13
#### TEAM MEMBERS
- Nadide Solmaz 201911056
- Seyit Koyuncu 201911036
- Zeynep Deniz Dönmez 202011012
- Alperen Kaan Salt 201911052
- Mehmet Emir Hocaoğlu 201911029

# Contents

## 1. Introduction
   - 1.1 [Purpose of This Document](#11-purpose-of-this-document)
   - 1.2 [Scope of This Project](#12-scope-of-this-project)
   - 1.3 [Glossary](#13-glossary)

## 2. Overall Description
   - 2.1 [Product Perspective](#21-product-perspective)
   - 2.2 [User Characteristics](#22-user-characteristics)

## 3. Requirements Specification
   - 3.1 [External Interface Requirements](#31-external-interface-requirements)
   - 3.2 [Functional Requirements](#32-functional-requirements)
   - 3.3 [Non-functional Requirements](#33-non-functional-requirements)

## 4. Use Cases
   - [Use Cases](#4-use-cases)

## 5. Design Approach
   - 5.1 [Class Diagram](#51-class-diagram)
   - 5.2 [Dataflow Diagram](#52-dataflow-diagram)
   - 5.3 [Activity Diagrams](#53-activity-diagrams)
     - 5.3.1 [Register](#531-register)
     - 5.3.2 [Login](#532-login)
     - 5.3.3 [Join Lobby](#533-join-lobby)
     - 5.3.4 [Start Game](#534-start-game)
     - 5.3.5 [Select Team](#535-select-team)
     - 5.3.6 [Set Game Rules](#536-set-game-rules)
     - 5.3.7 [Segment Body](#537-segment-body)
     - 5.3.8 [Segment Hit](#538-segment-hit)
     - 5.3.9 [Take Screenshot](#539-take-screenshot)
     - 5.3.10 [Calculate Max Distance](#5310-calculate-max-distance)
     - 5.3.11 [Get GPS Values](#5311-get-gps-values)
     - 5.3.12 [Hit](#5312-hit)
     - 5.3.13 [Surrender](#5313-surrender)
     - 5.3.14 [Vote](#5314-vote)
   - 5.4 [Sequence Diagrams](#54-sequence-diagrams)
     - 5.4.1 [Register](#541-register)
     - 5.4.2 [Login](#542-login)
     - 5.4.3 [Join Lobby](#543-join-lobby)
     - 5.4.4 [Select Team](#544-select-team)
     - 5.4.5 [Start Game](#545-start-game)
     - 5.4.6 [Set Game Rules](#546-set-game-rules)
     - 5.4.7 [Segment Body](#547-segment-body)
     - 5.4.8 [Segment Hit](#548-segment-hit)
     - 5.4.9 [Take Screenshot](#549-take-screenshot)
     - 5.4.10 [Calculate Max Distance](#5410-calculate-max-distance)
     - 5.4.11 [Get GPS Values](#5411-get-gps-values)
     - 5.4.12 [Hit](#5412-hit)
     - 5.4.13 [Surrender](#5413-surrender)
     - 5.4.14 [Vote](#5414-vote)
   - 5.5 [User Interface Design](#55-user-interface-design)
     - 5.5.1 [Login Page](#551-login-page)
     - 5.5.2 [Register Page](#552-register-page)
     - 5.5.3 [Create Lobby Page](#553-create-lobby-page)
     - 5.5.4 [Join Lobby Page](#554-join-lobby-page)
     - 5.5.5 [Lobby Page](#555-lobby-page)
     - 5.5.6 [Game](#556-game)
     - 5.5.7 [Game Options](#557-game-options)

## 6. Conclusion



## 1. Introduction

### 1.1 Purpose of This Document
The primary purpose of this document is to provide a clear and detailed understanding of the scope, objectives, and technical specifications of BlastStrike. It serves as a foundational reference for the development team, stakeholders, and any external entities involved in the creation and enhancement of BlastStrike. The scope of this SRS encompasses the entire development lifecycle of BlastStrike, from conceptualization to deployment. It details the core functionalities, system architecture, user interactions, and technical requirements essential for the successful implementation of the gaming application.

### 1.2 Scope of the Project
Imagine an exhilarating real-world mobile game that combines the thrill of laser tag or paintball with cutting-edge technology. This multiplayer FPS (First Person Shooter) mobile game takes the gaming experience to a new level, integrating elements of augmented reality seamlessly into the real world.

The game leverages FPS elements, creating a virtual environment without the need for 3D player models. Instead, real-time body segmentation in the scene allows for accurate hit detection. Tensorflow-lite, PyTorch, or Yolo will be utilized for segmentation, and the application structure fully supports Tensorflow-lite. The game can be developed using Flutter.

Players will experience the immersive feel of the game with a 3D model gun integrated into the scene, complete with animations. Hit players will have their screen frames turn red, providing immediate visual feedback and enhancing the overall stimulation. A shooting effect on the screen, coupled with firing sounds, creates a realistic and engaging environment. Given the real ambient sounds, there's no need for additional sound production.

Player positioning is determined by GPS location, phone perspective, and image distance estimation. Damage calculation is segmented based on head, arm/leg, and body hits. Points are awarded to the shooter, and game dynamics evolve as players engage in battles.

For a versatile gaming experience, the game accepts fire requests through Bluetooth controllers, transforming smartphones into weapon controllers. Bluetooth-enabled weapon controllers enhance the overall gaming interface.

A player initiates the game, and others join, forming teams similar to dynamics seen in games like Kahoot. This setup ensures an inclusive and engaging gaming experience.

An AMQP-based message queue structure facilitates real-time information sharing during gameplay. Alternative structures may be explored and decided upon during development for optimal performance.

While the described features form the core of the game, future updates may include additional elements such as purchasing weapon skin options and introducing different weapon models (e.g., machine gun, shotgun, flamethrower). These features promise to add diversity and excitement, altering in-game dynamics.

In essence, this game blends the real and virtual worlds, providing players with a unique and immersive gaming experience that goes beyond traditional boundaries.

# 1.3 Glossary

| TERM                        | DEFINITION                                                                                   |
|-----------------------------|----------------------------------------------------------------------------------------------|
| Mobile Game                 | A mobile game, or smartphone game, is a video game that is typically played on a mobile phone.|
| FPS(First-Person Shooter)   | A type of video game in which the player views the action through the eyes of a character and has to attack enemies|
| Android                     | A type of operating system, designed for mobile devices, which controls the way the device works and runs apps|
| iOS                         | iOS is a mobile operating system developed by Apple                                            |
| GPS                         | A system by which signals are sent from satellites to a special device, used to show the position of a person or thing on the surface of the earth very accurately|
| Geolocation                | The process or technique of finding the exact location of a person or device using the internet|
| Flutter                     | Flutter is an open-source UI software development kit created by Google. |
| NodeJS                     | Node.js is a cross-platform, open-source JavaScript runtime environment that can run on Windows, Linux, Unix, macOS, and more.|
| Database                   | An organized set of data that is stored in a computer and can be looked at and used in various ways|
| SRS                        | A software requirements specification is a description of a software system to be developed.|
| User Interface(UI)         | The way a computer gives information to a user or receives instructions from a user|
| AMQP                       | The Advanced Message Queuing Protocol is an open standard application layer protocol for message-oriented middleware.|
| Tensorflow Lite            | TensorFlow Lite is a set of tools that enables on-device machine learning by helping developers run their models on mobile, |
| Activity Diagram           | A flowchart showing how one activity leads to another activity.|
| Sequence Diagram           | Shows process interactions in the area of software engineering that are time-ordered.|
| Class Diagram              | A graphical notation for building and visualizing object-oriented systems.|
| Software Design Description | A description of software created to facilitate analysis, planning, implementation, and decision-making.|
| User Interface Design       | The technique designers use to construct interfaces in software or technological devices, focused on appearances or style.|
| Android                    | An open-source and free mobile operating system based on Linux, developed for use on mobile devices and mobile phones.|
| iOS                        | Apple's mobile operating system originally developed for the iPhone but later used on the iPod touch and iPad.|
| User                       | Someone that uses a product or service.|
| Application                | Admin|
| Database                   | A structured collection of information or data that is often saved electronically in a computer system.|
| Segmentation               | The process of dividing a larger entity or dataset into smaller, more manageable parts, often used in networking or data analysis.|
| Lobby                      | A virtual waiting area where users gather before engaging in the main activity, common in online games and chat applications.|
| Screenshot                 | A captured image of the current display on a computer or mobile device, widely used for documentation and sharing visual information.|
| Health Point (HP)          | Represents the vitality of a character or system in a game or application, indicating remaining life or well-being.|
| Algorithm                  | A step-by-step set of rules designed to perform specific tasks or solve problems, foundational in various IT processes.|
| Surrender                  | In online gaming or applications, is the voluntary act of ending a game or task before its natural conclusion.|
| Pop-up                     | A sudden graphical user interface element that appears on top of current content, commonly used to display information or options.|
| Host                       | A computer or device providing resources or services to connected devices, such as a server hosting a website or game session.|

# 2. OVERALL DESCRIPTION

## 2.1 Product Perspective
BlastStrike emerges as a cutting-edge mobile gaming phenomenon, seamlessly fusing the excitement of laser tag and paintball into a captivating real-world experience. This multiplayer extravaganza is meticulously crafted to deliver an unparalleled blend of physical and virtual interactions, promising an adrenaline-pumping adventure for players of all levels.

## 2.2 User Characteristics

### 2.2.1 Demographics:

**Age Group:**
The target age group for BlastStrike is 18-35, catering to young adults and gaming enthusiasts.

**Geographical Location:**
Primarily aimed at users in North America, Europe, and Asia where online multiplayer gaming is popular.

### 2.2.2 Technical Proficiency:

**Technical Background:**
Users are expected to have a moderate to beginner level of gaming experience, comfortable with FPS elements.

**Device Familiarity:**
Assumes familiarity with mobile devices and gaming platforms like iOS and Android.

### 2.2.3 Gaming Preferences:

**Genre Preferences:**
Targeting users who enjoy action-packed FPS and multiplayer gaming experiences.

**Multiplayer Experience:**
Designed for users who prefer intense and competitive multiplayer battles.

### 2.2.4 Accessibility Requirements:

**Device Accessibility:**
Compatible with a range of modern smartphones to ensure accessibility for a broad user base.

**Language Preferences:**
Initially available in English, with plans for localization based on user demand.

### 2.2.5 Gaming Behavior:

**Frequency of Play:**
Intended for regular gameplay, with features that cater to both short and extended gaming sessions.

**Preferred Session Length:**
Designed for engaging sessions of 15-30 minutes, suitable for on-the-go gaming.

# 3. REQUIREMENTS SPECIFICATION  

## 3.1 External Interface Requirements 

### 3.1.1 User Interface  

The user interface of our application will be clear and user-friendly. This application can work on both IOS and Android based mobile devices. Users who will play the game firstly select or create a game room from the main menu. After users are in a lobby, they can chat with each other from the chatbox and set their status to ready. After every user is ready, the host can start the game from the start button. After the game starts, the main interface becomes the view of the front camera and some UI elements related to the game. Users who play the game will see a small crossover in the middle of the screen, shooting button, reloading button, and settings. After the game ends, users return to the lobby. 

### 3.1.2 Hardware Interface 

This application works on all mobile devices based on IOS and Android. Server and client will communicate through TCP protocol on the register, login, chat, and lobby operations. AMQP will be used for in-game communication between server and client. 

### 3.1.3 Software Interface  

In our mobile application, it is written with React Native, which is used with React.js for the front end. HTML, CSS, JavaScript programming languages are mainly used in the development process of the application, and Node.js is used for the back end. 

### 3.1.4 Communication Interface  

IOS and Android based mobile devices must have an internet connection in order for the application to reach locations. Besides, users should allow the system to access their camera. 

## 3.2 Functional Requirements 

### 3.2.1 System and Mobile Application Requirements 

#### 3.2.1.1 Geolocation Integration: 

The system should utilize the mobile device's GPS capabilities to determine the player's real-world location. Geolocation data should be accurate and updated in real-time during gameplay. 

#### 3.2.1.2 Camera Integration: 

The game should access the mobile device's camera to capture the real-world environment. The camera should provide a clear and responsive feed for an immersive gaming experience. 

#### 3.2.1.3 Multiplayer Support: 

The game may support multiplayer functionality, allowing players to compete against each other in real-time. Multiplayer features might include cooperative missions, competitive challenges, or team-based gameplay. 

#### 3.2.1.4 Score Table: 

The game should track the score of each player individually and also each team to decide which team wins the game. 

#### 3.2.1.5 User Registration: 

Users can register by providing necessary information (name, email, password). The system validates input. Upon successful registration, a unique user ID is generated. Clear error messages are provided for registration failures. 

#### 3.2.1.6 User Login: 

Registered users can log in using their email address and their password. The system verifies the entered credentials against the stored user information. Successful login grants the user access to the application. In case of unsuccessful login attempts, the system provides appropriate error messages. 

#### 3.2.1.7 Lobby Creation: 

The system shall allow logged-in users to create multiplayer game lobbies. Upon lobby creation, the system shall generate a unique ID for each lobby. 

#### 3.2.1.8 Friend Management: 

The system displays the online/offline status of users' friends. Notifications are sent for friend requests to the users. 

#### 3.2.1.9 Join Lobbies: 

The system shall allow users to join existing multiplayer game lobbies via request and entering a unique room id from the join button on the menu. 

#### 3.2.1.10 Shoot Mechanism: 

Users can initiate a shooting action by clicking the "shoot" button during a match. The system shall detect if there is a player at the targeted area via using GPS location of current players and distance between 2 users. 

#### 3.2.1.11 Lobby Chat Feature: 

The system shall provide a chat feature in the lobby for users to communicate before the game starts. Users shall be able to send and receive messages in a general chat within the lobby. 

#### 3.2.1.12 Team Selection in Lobby: 

The system shall include a team selection feature in the lobby, enabling players to choose their teams before the game begins. Users shall have the ability to select the team of their choice during the team selection phase. 

#### 3.2.1.13 Team Selection in Lobby: 

The system shall include a team selection feature in the lobby, enabling players to choose their teams before the game begins. Users shall have the ability to select the team of their choice during the team selection phase. 

#### 3.2.1.14 Weapon Customization: 

The system shall provide a weapon customization feature, enabling users to personalize their weapons. Users shall have access to a menu or interface where they can customize their weapons. 

#### 3.2.1.15 Game Quit Option: 

The system shall provide a "Quit Game" option for users during an ongoing game. Users shall have the ability to initiate the game quit process. 

#### 3.2.1.16 Ammo Reload Functionality: 

Users shall trigger the ammo reload by a specific input command or button The system shall include functionality that allows users to reload their ammunition during gameplay. 

#### 3.2.1.17 Respawn Timer: 

Users can respawn after a specified duration following their death. 

#### 3.2.1.18 Surrender Mechanism: 

If a majority of team members vote to surrender, the opposing team may concede the match. 

#### 3.2.1.19 Custom Game Settings: 

The host can set and customize game parameters in the lobby game mode, player count, and win conditions.
## 3.3 NON FUNCTIONAL REQUIREMENTS

### 3.3.1. Performance:

The game shall provide a smooth and responsive experience, with minimal latency between real-world actions and in-game responses. Loading times for the game should be waitable to ensure quick entry into matches.

### 3.3.2. Scalability:

The game server infrastructure must be scalable to accommodate a growing number of players, ensuring a consistent experience even during peak usage times.

### 3.3.3. Reliability:

The game shall have robust error handling and recovery mechanisms to minimize the impact of unexpected errors or crashes.

### 3.3.4. Security:

Player data, including GPS coordinates, shall be transmitted and stored securely to protect user privacy. The game shall implement anti-cheat measures to ensure fair play and discourage cheating or exploiting vulnerabilities.

### 3.3.5. Compatibility:

The game shall be compatible with a wide range of mobile devices, ensuring a consistent experience across different screen sizes and hardware specifications.

### 3.3.6. Network Connectivity:

The game shall be optimized for various network conditions, including 3G, 4G, and Wi-Fi, to accommodate players with different connectivity options.

### 3.3.7. Cross-Platform Compatibility:

The game shall support cross-platform play between iOS and Android devices.

### 3.3.8. User Experience (UX):

The game shall have an intuitive and user-friendly interface, with controls optimized for mobile devices.

### 3.3.9. Compliance:

The game shall comply with relevant privacy regulations and guidelines governing the collection and use of location-based data.

### 3.3.10. Database Scalability:

The system should be able to scale the database to accommodate a growing user base.

### 3.3.11. Server Scalability:

The game server infrastructure should scale horizontally to handle increasing traffic.

## 4. Use Cases

# System Diagram
![Diagram 1](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Blast-Strike/blob/main/src/1.png)
<br>
# Enable Devices Use Case Diagram
![Diagram 2](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Blast-Strike/blob/main/src/2.png)
<br>
# Login Use Case Diagram
![Diagram 3](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Blast-Strike/blob/main/src/3.png)
<br>
# Lobby Use Case Diagram
![Diagram 4](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Blast-Strike/blob/main/src/4.png)
<br>
# In-game Use Case Diagram
![Diagram 5](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Blast-Strike/blob/main/src/5.png)
<br>

| Use case Number | UC-1 |
|-----------------|------|
| Use case Name   | Register |
| Actor           | User, Database |
| Description     | After downloading the mobile application to their phones, new users register to the application by providing the necessary information. If the registration is successful, users can log in to the system and start using the application. |
| Precondition    | - The user must download the application to their phone. \n- The user does not need to be registered with the application before. \n- User must have their own email address or phone number for the verification code. |
| Scenario        | - The register button on the login page directs the user to the registration page. \n- The user enters personal information such as name, surname, username, e-mail, on the registration screen. \n- The user enters the verification code into the application. \n- The authenticated user logs into the application and information saved to the DataBase. |
| Postcondition   | The user can access the login page in the application. |
| Exceptions      | - 2.1 If the user enters invalid or incomplete information, the system prompts the user to renew the information with a warning. \n- 2.2 When a registered user's e-mail or username is taken by other users before, the system prompts "There is a registered user for this e-mail or username". |
| Related Use Cases| - |

| Use case Number | UC-2 |
|-----------------|------|
| Use case Name   | Login |
| Actor           | User, Database |
| Description     | After the user registers to the application, s/he can log in to the application with her password using her e-mail address or phone number. |
| Precondition    | - User must be registered. \n- The user must enter the correct e-mail, and password. |
| Scenario        | - The user enters the application \n- After the user enters the information for login, the system sends a verification code to the email for authentication. \n- The user enters the verification code into the application. \n- The authenticated user logs into the application if the information matches the information in the database. |
| Postcondition   | The user can access the main page of the app. |
| Exceptions      | - 2.1 The user who enters incorrect information while logging in is warned by the system. \n- 2.2 System displays an error message. \n- 3.1 If the user writes the wrong verification code, the user cannot create the account. |

| Use case Number | UC-3 |
|------------------|------|
| Use case Name   | Forgot Password |
| Actor           | User, Database |
| Description     | When the user forgets the password s/he created while logging into the application, s/he can change it with the 'forgot password'. In order for the user to change his password, he must confirm what he wants with the e-mail or phone number s/he has given to the application. |
| Precondition    | User should be logged in. |
| Scenario        | 1. The user presses the forgot password button. 2. The system asks the user for verification to make sure that the user made this request. 3. As a result of the verification, the user changes his/her password and Database update. |
| Postcondition   | The user can access the login page in the application. |
| Exceptions      | If the user cannot reach the e-mail address or phone number that he/she provided while registering, he/she can log in using the code the system gave the user during the first verification. |
| Related Use Cases | UC-2 |


| Use case Number | UC-4 |
|------------------|------|
| Use case Name   | Enable GPS |
| Actor           | User(Host), System |
| Description     | The user must allow location access to use the app. |
| Precondition    | The user needs to turn on the location services available on their phone. |
| Scenario        | 1. The user opens the application. 2. The user turns on location services on his phone. 3. The user allows the application to access the location. 4. The user starts using the application. |
| Postcondition   | The system can access user’s location information to play the game. |
| Exceptions      | 1.2- The User can enable location service. 1.3- System displays an error message. |
| Related Use Cases | - |


| Use case Number | UC-5 |
|------------------|------|
| Use case Name   | Enable Camera |
| Actor           | User, System |
| Description     | The user must allow camera access to use the app. |
| Precondition    | The user needs to turn on the camera services available on their phone. |
| Scenario        | 1. The user logs into the application. 2. The user turns on camera services on his phone. 3. The user allows the application to access the camera. 4. The user starts using the application. |
| Postcondition   | The system can access user’s camera information to play the game. |
| Exceptions      | The user may try to log in and use the application without turning on the camera services, this should send error messages |
| Related Use Cases | UC-1, UC-2 |

| Use case Number | UC-6 |
|------------------|------|
| Use case Name   | Creating a Lobby |
| Actor           | User(Host), System, Database |
| Description     | After logged into the system, the user should create a new lobby for starting a multiplayer game as a host. |
| Precondition    | 1. The User should be logged into the system. 2. The User should enable GPS location. 3. The User should enable the camera. |
| Scenario        | 1. The User clicks the "Create Lobby" button. 2. System directs the user to the game lobby and indicates the user as "Host". 3. System gives a unique ID to the lobby. 4. System sends a unique ID to the database. 5. Database keeps the ID. |
| Postcondition   | - The User can invite friends and start a game. - The User can set the game rules. - The User can make team selection. - The User can chat with other players. - The user can start the game. - The user can quit from the lobby. |
| Exceptions      | 1.1- The User cannot connect to the system. 1.2- System displays an error message. |
| Related Use Cases | UC-1, UC-2, UC-4, UC-5, UC-8, UC-20 |

| Use case Number | UC-7 |
|------------------|------|
| Use case Name   | Adding a Friend |
| Actor           | User, System, Database |
| Description     | Users should be able to add new friends and see their status as Offline or Online. |
| Precondition    | User should be logged in. |
| Scenario        | 1. User clicks the "Add Friends" button. 2. System opens a new pop-up screen including a row for user ID. 3. User enters the ID of the user they want to add as a friend and clicks the "Add Friend" button. 4. System sends a notification to the other user with the entered ID. 5. Invited User clicks the "Yes" button for adding a friend request. 6. System sends Users' IDs to the database. 7. Database keeps records of the IDs. |
| Postcondition   | User can invite friends from their friend list in the lobby. |
| Exceptions      | 3.1- User enters an invalid ID. 3.2- System sends an error message. 5.1- Invited User clicks the "No" button. 5.2- System does not add those users as friends. |
| Related Use Cases | UC-1, UC-2, UC-4, UC-5, UC-8 |


| Use case Number | UC-8 |
|------------------|------|
| Use case Name   | Attending to a Lobby |
| Actor           | User, System, Database |
| Description     | Users should be able to join lobbies. |
| Precondition    | User should be logged in. |
| Scenario        | 1. The user clicks the "Join Lobby" button. 2. System shows a pop-up screen including a lobby ID row. 3. The user enters the lobby ID. 4. System sends the lobby ID to the database. 5. Database checks if there is a room with that ID. 6. Database returns true to the system. 7. System shows the lobby screen to the user. 8. The user is able to see other participants in the lobby. |
| Postcondition   | - The User can play the game with other participants. - The User can make team selection. - The User can chat with other players. - The user can quit from the lobby. |
| Exceptions      | 3.1- User enters an invalid ID. 3.2- System shows an error message. 5.1- Database returns false to the system. 5.2- System displays "Lobby does not exist" message. |
| Related Use Cases | UC-1, UC-2, UC-4, UC-5, UC-9, UC-10 |

| Use case Number | UC-9 |
|------------------|------|
| Use case Name   | Invite Friend |
| Actor           | User |
| Description     | The user invites friends by their unique user IDs or from the friend list. |
| Precondition    | - The user needs to be logged in. - The user must have the invited user’s ID or have it as a friend user. |
| Scenario        | 1. The user clicks the invite button on the lobby. 2. A pop-up shows up to select a friend or enter a user ID. 3. The user selects a user from the friend list or enters a user ID. 4. Lobby invite request shows up on the other user. |
| Postcondition   | 2.1- The user to whom we sent the invite request should accept or reject the invite from the pop-up. |
| Exceptions      | - The user may enter a wrong or false ID; in this case, the system will inform the user about the error. |
| Related Use Cases | UC-1, UC-2, UC-4, UC-5, UC-6, UC-7 |

| Use case Number | UC-10 |
|------------------|-------|
| Use case Name    | Starting Game |
| Actor            | User, Database |
| Description      | The user creates or joins a room to play the game. |
| Precondition     | - The user needs to log in. \n- The user must be in a lobby. |
| Scenario         | - The user clicks the ready button on the lobby if the host is not itself. \n- The user clicks the start button on the lobby if the host is itself. \n- System creates a game for current lobby players in the database. |
| Postcondition    | The users are able to play the game. |
| Exceptions       | 3.1- System cannot start a game at the server; in this case, the lobby will be informed about the error. |
| Related Use Cases | UC-1, UC-2, UC-4, UC-5, UC-8, UC-9 |

| Use case Number | UC-11 |
|------------------|-------|
| Use case Name    | Shooting |
| Actor            | User, Database |
| Description      | The user clicks the shoot button during a match. |
| Precondition     | - The user needs to log in. \n- The user must be in a game. \n- The user must be alive. |
| Scenario         | - The user clicks the shoot button. \n- System detects if there is a player at the shot area. \n  - If there is a body, the system detects the user from the current location and calculates the distance between the two users. \n  - Else, do nothing. \n- The system decides which user got hit. \n- The system updates the database information about the user who got hit. |
| Postcondition    | - If the user got hit and falls below 0 health points, the system will count them as dead for a specific time period. \n- The user who got hit loses health points. |
| Exceptions       | 3.1- System cannot detect a user. |
| Related Use Cases | UC-1, UC-2, UC-4, UC-5, UC-10, UC-16, UC-17 |

| Use case Number | UC-12 |
|------------------|-------|
| Use case Name    | Chatting in the lobby |
| Actor            | User |
| Description      | Chatting in the lobby allows users to communicate with each other and interact in the general chat before the game starts. |
| Precondition     | - Users need to have logged into the application. \n- Users are required to have a game identity and join the game lobby. |
| Scenario         | 1. The users enter the chat section within the lobby. \n2. The user greets others or initiates a conversation in the general chat room. \n3. Users can use private messaging to make tactical plans or share strategies with other users. |
| Postcondition    | - When the game starts and the lobby process concludes, the chat history within the lobby is saved. \n- The user's communication and chat history become inaccessible once the game begins or the lobby is closed. |
| Exceptions       | If a user loses connection, the system sends an error message. |
| Related Use Cases | UC-1, UC-2, UC-4, UC-5 |

| Use case Number | UC-13 |
|------------------|------------|
| Use case Name | Team selection in lobby |
| Actor | User, Database |
| Description | Team selection in the lobby refers to a feature that allows players to choose their teams before the game starts. This case enables users to select the team of their choice and balance the teams as they see fit. |
| Precondition | Players need to have logged into the application. Users are required to have a game ID and join the game lobby. |
| Scenario | 1. The user is directed to the team selection screen. 2. From the database, users review available teams and team information. 3. The user selects their team. 4. The game automatically balances the teams and updates information of the team on the database. 5. Before the game starts, users review the information related to their selected team. |
| Postcondition | The teams chosen by users and the number of users are organized to ensure a balanced and fair gaming experience. Once the team selection is completed, the chosen team information of users is displayed on the team lobby. |
| Exceptions | If a user makes an invalid selection on the team selection screen, the system sends an error message. If a user loses connection, the system sends an error message. |
| Related Use Cases | UC-1, UC-2, UC-4, UC-5, UC-10 |

| Use case Number | UC-14 |
|------------------|------------|
| Use case Name | Weapon Customization |
| Actor | User, System |
| Description | Weapon customization usage case refers to a feature that allows users to personalize their weapons. |
| Precondition | The User must be logged into the application. The User is required to have a game ID. |
| Scenario | 1. The user opens the in-game menu pop-up. 2. The user is directed to the weapon customization section from the in-game menu. 3. The user reviews the available weapon options and customization features. 4. The user selects the appearance of their weapon. 5. The user saves and applies the chosen customizations. 6. The system closes the pop-up. |
| Postcondition | When weapon customization is completed, the changes made by players are saved. |
| Exceptions | - If a user encounters a technical error during weapon customization, the system sends an error message. - If a user experiences a connection issue while saving the chosen customizations, the system sends an error message. |
| Related Use Cases | UC-1, UC-2, UC-4, UC-5, UC-10, UC-18 |

| Use case Number | UC-15 |
|------------------|------------|
| Use case Name | Quitting Game |
| Actor | User, System |
| Description | The user can quit from the current playing game. |
| Precondition | The user must be logged in to the app. The user must be in the game. |
| Scenario | 1. User clicks menu/settings button. 2. In the opening menu, the user clicks the quit game button. 3. The user quits the game. 4. The System directs the user to the main menu. |
| Postcondition | - |
| Exceptions | 1. User clicks the return button. 2. The System closes the menu, and the user returns to the game. |
| Related Use Cases | UC-1, UC-2, UC-4, UC-5, UC-10, UC-18 |

| Use case Number | UC-16 |
|------------------|------------|
| Use case Name | Reloading Ammo |
| Actor | User, System, Database |
| Description | The user can reload their ammo. |
| Precondition | The user must be logged in to the app. The user must be in the game. |
| Scenario | 1. User clicks reload ammo button. 2. The system sends a message to the database about refilling the user's ammo with the user ID. 3. The Database updates the record and sends a message to the system. 4. System updates the amount of ammo information for the user. 5. The user's ammo is reloaded. 6. If the user's ammo finishes, the system refills the user's ammo. |
| Postcondition | The user's ammo is reloaded and at the maximum number. |
| Exceptions | If the user's ammo is finished, the system automatically reloads the ammo (1.1). |
| Related Use Cases | UC-1, UC-2, UC-4, UC-5, UC-10, UC-5 |

| Use case Number | UC-17 |
|------------------|------------|
| Use case Name | Respawning |
| Actor | User, System |
| Description | The user can respawn after 10 seconds after death. |
| Precondition | The user must be logged in to the app. The user must be in the game. The user must be dead. |
| Scenario | 1. The System disables the reload and shoot buttons for 10 seconds. 2. The system shows a clock timer representing the remaining time for respawning. 3. The user waits for 10 seconds. 4. The System enables the buttons. 5. User continues to play with full health and full ammo. |
| Postcondition | The user's scores are updated. |
| Exceptions | If the user tries to use reload ammo or fire button while waiting for 10 seconds, the system returns "You cannot use buttons when you die" to the user (1.1). |
| Related Use Cases | UC-1, UC-2, UC-4, UC-5, UC-10, UC-11 |

| Use case Number | UC-18 |
|------------------|------------|
| Use case Name | Show Menu |
| Actor | User, System |
| Description | The user presses the "Show Menu" option during the game. |
| Precondition | The user must be logged in. Users are required to have a game id and join the game lobby. |
| Scenario | 1. The user presses the "Show Menu" button. 2. The system opens a pop-up page. 3. The user selects one of the following options: Settings, Resume, Quit. 4. The user presses the button of the selected option. 5. The system closes the pop-up screen. |
| Postcondition | The page is loaded according to the user's selection. If the "Setting" button is pressed, the system opens a pop-up page including settings of the game. The user can only alter the settings like sound, brightness. Other settings can only be altered by the host of the game. If the "Resume" button is pressed, the user continues playing. If the "Quit" button is pressed, the user quits the game. |
| Exceptions | - |
| Related Use Cases | UC-1, UC-2, UC-4, UC-5, UC-10, UC-15 |

| Use case Number | UC-19 |
|------------------|------------|
| Use case Name | Surrender |
| Actor | User, System |
| Description | One of the opposing teams may surrender if the majority of the team users vote for surrender. |
| Precondition | The user must be logged in. Users are required to have a game id and join the game lobby. The user must be in the game. |
| Scenario | 1. One of the users offers to surrender by clicking the "Surrender" button on the screen. 2. The system opens a pop-up page on each team member's screen. 3. Rest of the team members vote whether to surrender or not. 4. The system closes the pop-up page. |
| Postcondition | If the majority of team members vote for "Surrender," the game ends, and the opposing team wins. If not, the game continues. |
| Exceptions | If the votes for "Surrender" and "Not surrender" have a tie, then the team captain decides whether to surrender or not. |
| Related Use Cases | UC-1, UC-2, UC-4, UC-5, UC-10 |


| Use case Number | UC-20 |
|------------------|------------|
| Use case Name | Set Game Rules |
| Actor | User |
| Description | The host sets the rules of the game in the lobby before starting the game. |
| Precondition | The user must be logged in as the host. The user should create a lobby. |
| Scenario | 1. The system opens a pop-up including game rules after creating the lobby. 2. The user selects the rules of the game. 3. The system saves rules and closes the pop-up. |
| Postcondition | The rules of the game are set. |
| Exceptions | - |
| Related Use Cases | UC-1, UC-2, UC-4, UC-5, UC-6 |


# 5 Design Approach

This section of the system design includes the system's architectural design, the definition of the problem, the technologies used, user interface design. It also includes diagrams such as Class Diagram, Activity Diagram, Sequence Diagram, and Data Flow Diagram.

## 5.1 Class Diagram
![Class Diagram](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Blast-Strike/blob/main/src/Class%20diagram.jpg)

## 5.2 Data Flow Diagram 
![Data Flow Diagram](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Blast-Strike/blob/main/src/dfd.png)

## 5.3 Activity Diagrams

### 5.3.1 Register
![Activity Diagram: Register](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Blast-Strike/blob/main/src/BlastStrikeRegisterActivityDiagram.drawio.png)

### 5.3.2 Login 
![Activity Diagram: Login](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Blast-Strike/blob/main/src/BlastStrikeLoginActivityDiagram.drawio.png)

### 5.3.3 Join Lobby 
![Activity Diagram: Join Lobby](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Blast-Strike/blob/main/src/BLastStrikeJoinLobbyActivityDiagram.drawio.png)

### 5.3.4 Starting Game 
![Activity Diagram: Starting Game](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Blast-Strike/blob/main/src/activity%20start%20game.jpg)

### 5.3.5 Select Team
![Activity Diagram: Select Team](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Blast-Strike/blob/main/src/Activity%20join%20team.jpg)

### 5.3.6 Set Game Rules 
![Activity Diagram: Set Game Rules](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Blast-Strike/blob/main/src/Activity_set%20game%20rules.jpg)

### 5.3.7 Segment Body 
![Activity Diagram: Segment Body](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Blast-Strike/blob/main/src/SegmentBody.png)

### 5.3.8 Segment Hit 
![Activity Diagram: Segment Hit](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Blast-Strike/blob/main/src/SegmentHitted.png)

### 5.3.9 Take Screenshot
![Activity Diagram: Take Screenshoot](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Blast-Strike/blob/main/src/TakeScreenshot.png)

### 5.3.10 Calculate Max Distance 
![Activity Diagram: Calculate Max Distance](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Blast-Strike/blob/main/src/calculateMasxdist.png)

### 5.3.11 Get GPS Values 
![Activity Diagram: Get GPS Values](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Blast-Strike/blob/main/src/getgpsval.png)

### 5.3.12 Hit 
![Activity Diagram: Hit](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Blast-Strike/blob/main/src/hit%20activity%20diagram.png)

### 5.3.13 Surrender 
![Activity Diagram: Surrender](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Blast-Strike/blob/main/src/surrender%20activity%20diagram.png)

### 5.3.14 Vote
![Activity Diagram: Vote](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Blast-Strike/blob/main/src/vote%20activity%20diagram.png)

## 5.4 Sequence Diagrams 

### 5.4.1 Register 
![Sequence Diagram: Register](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Blast-Strike/blob/main/src/BlastStrikeRegisterSequenceDiagram.drawio.png)

### 5.4.2 Login 
![Sequence Diagram: Login](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Blast-Strike/blob/main/src/BlastStikreLoginSequennceDiagram.drawio.png)

### 5.4.3 Join Lobby 
![Sequence Diagram: Join Lobby](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Blast-Strike/blob/main/src/BlastStrikeJoinLobbySequenceDiagram.drawio%20(1).png)

### 5.4.4 Take Screenshot 
![Sequence Diagram: Take Screenshot](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Blast-Strike/blob/main/src/Take%20Screenshot-SeqDiag.png)

### 5.4.5 SegmentHitted 
![Sequence Diagram: SegmentHitted](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Blast-Strike/blob/main/src/IsHit-SeqDiag.png)

### 5.4.6 Segment Body 
![Sequence Diagram: Segment Body](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Blast-Strike/blob/main/src/BodySegment-SeqDiag.png)

### 5.4.7 Get GPS Values
![Sequence Diagram: Get GPS Values](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Blast-Strike/blob/main/src/gps_ss.png)

### 5.4.8 Calculate Max Distance 
![Sequence Diagram: Calculate Max Distance](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Blast-Strike/blob/main/src/calculatemax_ss.png)

### 5.4.9 Hit
![Sequence Diagram: Is Hitted](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Blast-Strike/blob/main/src/hit.drawio.png)

### 5.4.10  Surrender 
![Sequence Diagram: Surrender](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Blast-Strike/blob/main/src/surrender%20Seq%20diagram.drawio.png)

### 5.4.11 Vote 
![Sequence Diagram: Vote](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Blast-Strike/blob/main/src/Vote%20Seq%20diagram.drawio.png)

### 5.4.12 Start Game
![Sequence Diagram: Start Game](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Blast-Strike/blob/main/src/Seqeunce%20start%20game.jpg)

### 5.4.13 Set Game Rule 
![Sequence Diagram: Set Game Rule](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Blast-Strike/blob/main/src/Seqeunce_set%20game%20rules.jpg)

### 5.4.14 Select Team 
![Sequence Diagram: Join Team](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Blast-Strike/blob/main/src/Sequence%20join%20team.jpg)

## 5.5 User Interface Design

### 5.5.1 Register Page
![UI: Register Page](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Blast-Strike/blob/main/src/Register.png)

### 5.5.2 Login Page
![UI: Login Page](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Blast-Strike/blob/main/src/login%20blaststrike.png)

### 5.5.3 Create Lobby Page
![UI: Create Lobby Page](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Blast-Strike/blob/main/src/Create%20Lobby.png)

### 5.5.4 Join Lobby Page
![UI: Join Lobby Page](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Blast-Strike/blob/main/src/Jo%C4%B1n%20Lobby.png)

### 5.5.5 Lobby Page
![UI: Lobby Page](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Blast-Strike/blob/main/src/LobbyUI.png)

### 5.5.6 Game
![UI: Game](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Blast-Strike/blob/main/src/InGameUI.png)

### 5.5.7 Game Options
![UI: Game Options](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Blast-Strike/blob/main/src/Options.png)

# 6 Conclusion
This game project is developed with the goal of bringing the real-world experience and excitement of laser tag/paintball to the mobile gaming platform. At its core, the project aims to provide a laser tag/paintball experience and enhance interaction among players.
The minimum feature set of the project includes real-time body segmentation using TensorFlow Lite for instant scene hit detection, player identification based on GPS location and phone orientation, the ability for players to shoot using Bluetooth controllers, and an AMQP-based message queue structure. These features will form the foundational dynamics of the game, integrating real-world interaction into the mobile gaming experience.
The project can be expanded during development by adding more features. For example, additional features such as purchasing skins for the on-screen weapon model, using different weapon models, and introducing features to alter in-game dynamics could be considered. This could enhance the long-term appeal of the game and provide players with various options.
Flutter, React Native, or Unity are considered as development platforms due to their support for tflite. This ensures that the game can be published on different mobile platforms.
This project aims to deliver an innovative experience by combining both physical interaction and mobile gaming, offering players a unique and engaging experience.