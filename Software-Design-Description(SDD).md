# 5.1 Introduction

## 5.1.1 Purpose

The purpose of this project is to develop an innovative real-world mobile multiplayer game that blends laser tag and paintball elements within a unique FPS experience. By leveraging cutting-edge technologies like TensorFlow Lite and Flutter, the aim is to create an immersive gaming environment that transcends traditional virtual setups. The focus on real-world scenarios and body segmentation for hit detection sets this game apart, promising an engaging and authentic player experience.

## 5.1.2 Scope

The scope of this project encompasses the development of a mobile FPS game that integrates seamlessly with the real world. The use of TensorFlow Lite for body segmentation eliminates the need for virtual environments, allowing players to engage in combat within their actual surroundings. The game will feature distinct body regions for hit detection, 3D weapon models with animations, and dynamic gameplay elements driven by player identification through GPS, phone orientation, and image distance estimation. Bluetooth controllers further enhance the gaming experience by enabling physical interactions.

## 5.1.3 Definitions And Acronyms, Abbreviations

### Term
#### Definition
- **Activity Diagram:** A flowchart showing how one activity leads to another activity.
- **Sequence Diagram:** Shows process interactions in the area of software engineering that are time-ordered.
- **Class Diagram:** A graphical notation for building and visualizing object-oriented systems.
- **Software Design Description:** A description of software created to facilitate analysis, planning, implementation, and decision-making.
- **User Interface Design:** The technique designers use to construct interfaces in software or technological devices, focused on appearances or style.
- **Android:** An open source and free mobile operating system based on Linux, developed for use on mobile devices and mobile phones.
- **iOS:** Apple's mobile operating system originally developed for the iPhone but later used on the iPod touch and iPad.
- **User:** Someone that uses a product or service.
- **Application:** Admin
- **Database:** A structured collection of information or data that is often saved electronically in a computer system.
- **Segmentation:** The process of dividing a larger entity or dataset into smaller, more manageable parts, often used in networking or data analysis.
- **Lobby:** A virtual waiting area where users gather before engaging in the main activity, common in online games and chat applications.
- **Screenshot:** A captured image of the current display on a computer or mobile device, widely used for documentation and sharing visual information.
- **Health Point (HP):** Represents the vitality of a character or system in a game or application, indicating remaining life or well-being.
- **Algorithm:** A step-by-step set of rules designed to perform specific tasks or solve problems, foundational in various IT processes.
- **Surrender:** In online gaming or applications, is the voluntary act of ending a game or task before its natural conclusion.
- **Pop-up:** A sudden graphical user interface element that appears on top of current content, commonly used to display information or options.
- **Host:** A computer or device providing resources or services to connected devices, such as a server hosting a website or game session.

## 5.1.4 Motivation

The motivation behind this project is to redefine the mobile gaming experience by merging real-world elements with FPS gameplay. Traditional virtual environments can be limiting, and this project seeks to break free from those constraints. The use of TensorFlow Lite for body segmentation provides a novel approach to hit detection, while the incorporation of Bluetooth controllers adds a tangible and immersive layer to the gaming interaction. The desire is to create a game that not only entertains but also pushes the boundaries of what is possible in mobile gaming, offering players an experience that bridges the gap between the virtual and the real.

# 5.2 Design Approach

This section of the system design includes the system's architectural design, the definition of the problem, the technologies used, user interface design. It also includes diagrams such as Class Diagram, Activity Diagram, Sequence Diagram, and Data Flow Diagram.

## 5.2.1 Class Diagram
![Class Diagram](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Blast-Strike/blob/main/src/Class%20diagram.jpg)

## 5.2.2 Data Flow Diagram 
![Data Flow Diagram](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Blast-Strike/blob/main/src/dfd.png)

## 5.2.3 Activity Diagrams

### 5.2.3.1 Register
![Activity Diagram: Register](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Blast-Strike/blob/main/src/BlastStrikeRegisterActivityDiagram.drawio.png)

### 5.2.3.2 Login 
![Activity Diagram: Login](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Blast-Strike/blob/main/src/BlastStrikeLoginActivityDiagram.drawio.png)

### 5.2.3.3 Join Lobby 
![Activity Diagram: Join Lobby](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Blast-Strike/blob/main/src/BLastStrikeJoinLobbyActivityDiagram.drawio.png)

### 5.2.3.4 Starting Game 
![Activity Diagram: Starting Game](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Blast-Strike/blob/main/src/activity%20start%20game.jpg)

### 5.2.3.5 Select Team
![Activity Diagram: Select Team](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Blast-Strike/blob/main/src/Activity%20join%20team.jpg)

### 5.2.3.6 Set Game Rules 
![Activity Diagram: Set Game Rules](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Blast-Strike/blob/main/src/Activity_set%20game%20rules.jpg)

### 5.2.3.7 Segment Body 
![Activity Diagram: Segment Body](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Blast-Strike/blob/main/src/SegmentBody.png)

### 5.2.3.8 Segment Hit 
![Activity Diagram: Segment Hit](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Blast-Strike/blob/main/src/SegmentHitted.png)

### 5.2.3.9 Take Screenshoot
![Activity Diagram: Take Screenshoot](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Blast-Strike/blob/main/src/TakeScreenshot.png)

### 5.2.3.10 Calculate Max Distance 
![Activity Diagram: Calculate Max Distance](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Blast-Strike/blob/main/src/calculateMasxdist.png)

### 5.2.3.11 Get GPS Values 
![Activity Diagram: Get GPS Values](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Blast-Strike/blob/main/src/getgpsval.png)

### 5.2.3.12 Hit 
![Activity Diagram: Hit](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Blast-Strike/blob/main/src/hit%20activity%20diagram.png)

### 5.2.3.13 Surrender 
![Activity Diagram: Surrender](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Blast-Strike/blob/main/src/surrender%20activity%20diagram.png)

### 5.2.3.14 Vote
![Activity Diagram: Vote](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Blast-Strike/blob/main/src/vote%20activity%20diagram.png)

## 5.2.4 Sequence Diagrams 

### 5.2.4.1 Register 
![Sequence Diagram: Register](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Blast-Strike/blob/main/src/BlastStrikeRegisterSequenceDiagram.drawio.png)

### 5.2.4.2 Login 
![Sequence Diagram: Login](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Blast-Strike/blob/main/src/BlastStikreLoginSequennceDiagram.drawio.png)

### 5.2.4.3 Join Lobby 
![Sequence Diagram: Join Lobby](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Blast-Strike/blob/main/src/BlastStrikeJoinLobbySequenceDiagram.drawio%20(1).png)

### 5.2.4.4 Take Screenshot 
![Sequence Diagram: Take Screenshot](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Blast-Strike/blob/main/src/Take%20Screenshot-SeqDiag.png)

### 5.2.4.5 SegmentHitted 
![Sequence Diagram: SegmentHitted](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Blast-Strike/blob/main/src/IsHit-SeqDiag.png)

### 5.2.4.6 Segment Body 
![Sequence Diagram: Segment Body](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Blast-Strike/blob/main/src/BodySegment-SeqDiag.png)

### 5.2.4.7 Get GPS Values
![Sequence Diagram: Get GPS Values](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Blast-Strike/blob/main/src/gps_ss.png)

### 5.2.4.8 Calculate Max Distance 
![Sequence Diagram: Calculate Max Distance](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Blast-Strike/blob/main/src/calculatemax_ss.png)

### 5.2.4.9 Hit
![Sequence Diagram: Is Hitted](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Blast-Strike/blob/main/src/hit.drawio.png)

### 5.2.4.10  Surrender 
![Sequence Diagram: Surrender](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Blast-Strike/blob/main/src/surrender%20Seq%20diagram.drawio.png)

### 5.2.4.11 Vote 
![Sequence Diagram: Vote](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Blast-Strike/blob/main/src/Vote%20Seq%20diagram.drawio.png)

### 5.2.4.12 Start Game
![Sequence Diagram: Start Game](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Blast-Strike/blob/main/src/Seqeunce%20start%20game.jpg)

### 5.2.4.13 Set Game Rule 
![Sequence Diagram: Set Game Rule](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Blast-Strike/blob/main/src/Seqeunce_set%20game%20rules.jpg)

### 5.2.4.14 Select Team 
![Sequence Diagram: Join Team](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Blast-Strike/blob/main/src/Sequence%20join%20team.jpg)

## 5.2.5 User Interface Design

### 5.2.5.1 Register Page
![UI: Register Page](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Blast-Strike/blob/main/src/Register.png)

### 5.2.5.2 Login Page
![UI: Login Page](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Blast-Strike/blob/main/src/login%20blaststrike.png)

### 5.2.5.3 Create Lobby Page
![UI: Create Lobby Page](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Blast-Strike/blob/main/src/Create%20Lobby.png)

### 5.2.5.4 Join Lobby Page
![UI: Join Lobby Page](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Blast-Strike/blob/main/src/Jo%C4%B1n%20Lobby.png)

### 5.2.5.5 Lobby Page
![UI: Lobby Page](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Blast-Strike/blob/main/src/LobbyUI.png)

### 5.2.5.6 Game
![UI: Game](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Blast-Strike/blob/main/src/InGameUI.png)

### 5.2.5.7 Game Options
![UI: Game Options](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Blast-Strike/blob/main/src/Options.png)

# 6 Conclusion
This game project is developed with the goal of bringing the real-world experience and excitement of laser tag/paintball to the mobile gaming platform. At its core, the project aims to provide a laser tag/paintball experience and enhance interaction among players.
The minimum feature set of the project includes real-time body segmentation using TensorFlow Lite for instant scene hit detection, player identification based on GPS location and phone orientation, the ability for players to shoot using Bluetooth controllers, and an AMQP-based message queue structure. These features will form the foundational dynamics of the game, integrating real-world interaction into the mobile gaming experience.
The project can be expanded during development by adding more features. For example, additional features such as purchasing skins for the on-screen weapon model, using different weapon models, and introducing features to alter in-game dynamics could be considered. This could enhance the long-term appeal of the game and provide players with various options.
Flutter, React Native, or Unity are considered as development platforms due to their support for tflite. This ensures that the game can be published on different mobile platforms.
This project aims to deliver an innovative experience by combining both physical interaction and mobile gaming, offering players a unique and engaging experience.