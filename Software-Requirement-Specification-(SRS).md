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

## Contents
1. [Introduction](#1-introduction)
   1.1 [Purpose of This Document](#11-purpose-of-this-document)
   1.2 [Scope of This Project](#12-scope-of-this-project)
   1.3 [Glossary](#13-glossary)
2. [Overall Description](#2-overall-description)
   2.1 [Product Perspective](#21-product-perspective)
   2.2 [User Characteristics](#22-user-characteristics)
3. [Requirements Specification](#3-requirements-specification)
   3.1 [External Interface Requirements](#31-external-interface-requirements)
   3.2 [Functional Requirements](#32-functional-requirements)
   3.3 [Non-functional Requirements](#33-non-functional-requirements)
4. [Use Cases](#4-use-cases)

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

| TERM                 | DEFINITION                                                                                   |
|----------------------|----------------------------------------------------------------------------------------------|
| Mobile Game          | A mobile game, or smartphone game, is a video game that is typically played on a mobile phone.|
| FPS(First-Person Shooter)| A type of video game in which the player views the action through the eyes of a character and has to attack enemies|
| Android              | A type of operating system, designed for mobile devices, which controls the way the device works and runs apps|
| iOS                  | iOS is a mobile operating system developed by Apple                                            |
| GPS                  | A system by which signals are sent from satellites to a special device, used to show the position of a person or thing on the surface of the earth very accurately|
| Geolocation         | The process or technique of finding the exact location of a person or device using the internet|
| Flutter              | Flutter is an open-source UI software development kit created by Google. |
| NodeJS              | Node.js is a cross-platform, open-source JavaScript runtime environment that can run on Windows, Linux, Unix, macOS, and more.|
| Database            | An organized set of data that is stored in a computer and can be looked at and used in various ways|
| SRS                 | A software requirements specification is a description of a software system to be developed.|
| User Interface(UI)  | The way a computer gives information to a user or receives instructions from a user|
| AMQP                | The Advanced Message Queuing Protocol is an open standard application layer protocol for message-oriented middleware.|
| Tensorflow Lite     | TensorFlow Lite is a set of tools that enables on-device machine learning by helping developers run their models on mobile, embedded, and edge devices.|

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
