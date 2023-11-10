<p align = "center">
<img src="https://img.freepik.com/premium-vector/people-play-paintball-game-flat-vector-illustration-cartoon-player-fighter-warrior-characters-shooting-with-marker-gun-weapons-playing-paintball-military-sport-fight_169479-1195.jpg" alt="Paintball">
</p>

## Contents

- [Abstract Part](#abstract-part)
- [Introduction](#introduction)
  - [1. Mobile Development](#1-mobile-development)
    - [1.1 Flutter](#11-flutter)
    - [1.2 Unity](#12-unity)
  - [2. Body Segmentation](#2-body-segmentation)
    - [2.1 PyTorch](#21-pytorch)
    - [2.2 YOLO](#22-yolo)
    - [2.3 Tensorflow](#23-tensorflow)
      - [2.3.1 Tensorflow Lite](#231-tensorflow-lite)
      - [2.3.2 BodyPix](#232-bodypix)
      - [2.3.3 MediaPipe](#233-mediapipe)
  - [3. Network](#3-network)
    - [3.1 TCP (Transmission Control Protocol)](#31-tcp-transmission-control-protocol)
    - [3.2 UDP (User Datagram Protocol)](#32-udp-user-datagram-protocol)
    - [3.3 AMQP (Advanced Message Queuing Protocol)](#33-amqp-advanced-message-queuing-protocol)
    - [3.4 Why AWS?](#34-why-aws)
  - [4. GPS Tracking](#4-gps-tracking)
    - [4.1 React Native (Geolocation Module)](#41-react-native-geolocation-module)
    - [4.2 Flutter (Location Module)](#42-flutter-location-module)
    - [4.3 Utilizing Cross-Platform Capabilities (Android and IOS)](#43-utilizing-cross-platform-capabilities-android-and-ios)
  - [5. AI Tools for Mobile App Development](#5-ai-tools-for-mobile-app-development)
    - [5.1 Google’s Machine Learning Kit](#51-googles-machine-learning-kit)
    - [5.2 Firebase](#52-firebase)
    - [5.3 CoreML](#53-coreml)
- [6. Conclusion](#6-conclusion)
- [7. Related Works](#7-related-works)
- [8. References](#8-references)

<h2> Abstract Part </h2>
<br>
This report delves into the comprehensive analysis and integration of network, mobile technology, GPS tracking, body segmentation, and an AI module within a mobile application framework. The amalgamation of these components aims to propel the functionality and user experience of mobile applications to new heights. The network section assesses the robustness and efficiency of network connectivity, emphasizing the pivotal role it plays in the seamless operation of mobile applications. Subsequently, the mobile segment scrutinizes the evolving landscape of mobile technology, focusing on enhancing user interactions and accessibility.
Moreover, the GPS tracking section elucidates the significance of location-based services, exploring their integration and impact on mobile applications, particularly in improving user engagement. The body segmentation component investigates cutting-edge technology employed in mobile applications to discern and interpret body movements, contributing to augmented reality experiences. Lastly, the AI module expounds on the incorporation of artificial intelligence, elucidating its role in optimizing and personalizing user experiences within the mobile application domain.
This report provides a comprehensive overview of the intricate interplay between network infrastructure, mobile technology, GPS tracking, body segmentation, and artificial intelligence, highlighting their synergistic contribution to the evolution of mobile applications.

<br>
<h2> Introduction </h2>
<br>
The gaming industry is on the brink of a significant evolution with the advent of a multiplayer mobile gaming experience that emulates the thrill of laser tag and paintball within a digital platform. This project endeavors to create an innovative FPS (First Person Shooter) game, merging the excitement of these real-world activities with cutting-edge technology, specifically designed for mobile devices.

Distinct from conventional FPS games, this multiplayer experience sidesteps the necessity for virtual environments and three-dimensional player models. Instead, it leverages real-time body segmentation for shooting detection, allowing damage calculations based on segmented body parts such as head, limbs, and torso. Tensorflow Lite (tflite) is the proposed tool for the segmentation, while the game's structure could be developed using platforms that support tflite, including Flutter, React Native, or Unity.

In addition to the segmentation feature, the game will integrate a 3D model of a weapon within the game scene, complete with animations. Upon hitting a player, a visual indicator in the form of a red frame surrounding the screen will warn the affected player, accompanied by an in-game shooting effect. Sound effects, particularly firing sounds, will complement the visual cues. As the game seeks to create an immersive experience, real-world sound effects suffice, eliminating the need for additional sound generation.

Player identification within the game scene will be determined using a combination of GPS location, the orientation of the player's device, and an estimated distance from the captured image. This identification will influence gameplay dynamics, where damage incurred and points gained by the shooter will be calculated accordingly.

To heighten the gaming experience, the game will also support firing commands via a Bluetooth controller, allowing players to use compatible Bluetooth weapon controllers during gameplay.

The game setup emulates dynamics akin to popular games like Kahoot, where one player initiates the game while others join and form teams.

For real-time in-game information sharing, the game will employ an AMQP-based message queue structure, ensuring seamless communication between players. Alternatively, different structures may be considered during development stages.

While these outlined features serve as the baseline, the game’s potential for future expansions includes the ability to purchase skins for the in-game weapon models and later diversifying features with different weapon types (machine guns, shotguns, flamethrowers, etc.). Design considerations for these modifiable in-game dynamics are under contemplation, ensuring adaptability and variability within the gaming environment.

<h2>1.Mobile Development</h2>
<br>
Mobile development in Unity and Flutter refers to the process of creating mobile apps using the Unity game engine and the Flutter cross-platform UI framework.

Unity is a popular game engine that provides a powerful set of tools for creating 2D and 3D games. It also has a number of features that make it well-suited for mobile development, such as support for native rendering and input, as well as a number of pre-built assets and tools.

Flutter is a cross-platform UI framework that allows developers to create native-looking apps for iOS and Android from a single codebase. It is known for its fast development speed, expressive syntax, and rich widget library.
</br>
<h3>1.1 Flutter</h3>
<br>


Flutter is a popular choice for cross-platform mobile app development due to its versatility and consistent user experience on both Android and iOS.

Frontend Programming: Flutter's front-end development centers around creating the user interface (UI) and managing user interactions. It utilizes the Dart programming language, known for its speed and reliability.

Widgets: Flutter's UI is built using widgets, which are highly customizable and combinable building blocks for designing various app components. This modularity makes it easy to create visually appealing and responsive interfaces.

Backend Programming: While Flutter primarily focuses on the client-side (frontend), the server-side or backend of a mobile app is equally crucial. Flutter can be integrated with various backend technologies and services.

REST APIs: Flutter apps often communicate with remote servers through RESTful APIs for data retrieval and updates. Backend developers use technologies like Node.js, Python, Ruby on Rails, etc., to create these APIs.

Databases: Data storage and management are critical on the backend. Developers typically use databases such as MySQL, PostgreSQL, or NoSQL databases like MongoDB.

Server-Side Logic: The backend handles business logic, authentication, and data processing. Technologies like Express.js, Django, or Flask can be used for this purpose.

Authentication and Security: Backend development ensures data security and implements user authentication systems, safeguarding user data.

TenserFlow Lite in Flutter:TensorFlow Lite [1] is a lightweight version of Google's machine learning framework optimized for mobile and edge devices. Combining Flutter with TensorFlow Lite allows developers to integrate machine learning capabilities seamlessly into their mobile applications.

AR in Flutter:Augmented Reality (AR) in Flutter involves integrating AR features into mobile applications using the Flutter framework. AR enhances the real-world environment by overlaying digital content, creating interactive and immersive experiences. It supports both ArCore(for android) and Arkit(for ios)[2]  


In summary, Flutter offers a comprehensive solution for both frontend and backend development, making it a well-rounded choice for cross-platform mobile app development.
</br>

<h3>1.2 Unity</h3>

<br>

Unity is a versatile game engine and development platform that can be extended to create augmented reality (AR) applications by integrating TensorFlow, an open-source machine learning framework. Here's an extended overview:

Cross-Platform Development: Unity supports a wide range of platforms, including mobile devices, desktop, consoles, and AR/VR headsets, making it an ideal choice for creating AR experiences that reach a broad audience.

AR Foundation: Unity's AR Foundation framework simplifies AR app development by offering a consistent environment for both Android ARCore and iOS ARKit, reducing platform-specific challenges.

TensorFlow: TensorFlow, developed by Google, is a robust machine learning framework suitable for various tasks, including image recognition and natural language processing. When integrated with Unity, it brings machine learning capabilities to AR applications.

Object Recognition: TensorFlow can be used to train models for object recognition, allowing AR applications to understand and interact with the real world, providing context-aware experiences.

Augmented Reality (AR): AR enhances the user's perception of the real world by overlaying digital content through a device's camera.

Object Tracking: AR apps can track and recognize physical objects in real time, providing information, instructions, or entertainment.

Gesture Recognition: Gesture recognition in AR applications enables users to interact with virtual objects and control them.

Machine Learning in AR: TensorFlow's [3] machine learning capabilities can make AR applications smarter by analyzing real-world data and providing context-aware experiences, such as real-time language translation or object identification.

In summary, Unity, in conjunction with TensorFlow, empowers developers to create versatile and intelligent AR applications with object recognition, tracking, and gesture control, enhancing the user's interaction with the real world.
</br>

<h2>2.Body Segmentation</h2>
<img src="https://1.bp.blogspot.com/-dFZsWBae_xw/Xc7hlKNnD5I/AAAAAAAAA6E/_i9OArOmEJwtopFGT2wat1jnhDgYDsR6ACLcBGAsYHQ/s1600/5.png" alt="BodySegmentation" width = 1280 height = 720>

Body segmentation refers to the process of identifying and isolating individual body parts or segments in an image or video. It is also known as human parsing. This typically includes tasks such as segmenting the human body into different regions, such as the head, torso, arms, and legs [4]. In the body segmentation we can use a lot of different Deep Learning tools. Such as, Tensorflow, PyTorch, YOLO etc. We will examine all three tools, but our main focus will be tensorflow.
<br>

<h3>2.1 PyTorch</h3>
PyTorch is a machine learning framework based on the Torch library, used for applications such as computer vision and natural language processing, originally developed by Meta AI and now part of the Linux Foundation umbrella. It is free and open-source software released under the modified BSD license. In PyTorch we can do image segmentation with using Convolutional Neural Network (CNN).

<h3>2.2 YOLO </h3>
You Only Look Once (YOLO) is one of the most popular model architectures and object detection algorithms. It uses one of the best neural network architectures to produce high accuracy and overall processing speed, which is the main reason for its popularity. In YOLIO we can do image segmentation with using YOLO-NAS.

YOLO-NAS is the latest state-of-the-art object detection model released by Deci AI. The model was generated by deci technology, Deci’s Neural Architecture Search engine. YOLO-NAS surpasses other object detection models in terms of speed and accuracy. In building YOLO-NAS, Deci sought to high-quality some key limiting factors of current YOLO models, such as inadequate quantization support and insufficient accuracy-latency tradeoff.

<h3>2.3 Tensorflow </h3>
TensorFlow is a free and open-source software library for machine learning and artificial intelligence. It can be used across a range of tasks but has a particular focus on training and inference of deep neural networks.

<h4>2.3.1 Tensorflow Lite</h4>
TensorFlow Lite lets you run TensorFlow machine learning (ML) models in your Android apps. The TensorFlow Lite system provides prebuilt and customizable execution environments for running models on Android quickly and efficiently, including options for hardware acceleration. We can use BodyPix [5]  and MediaPipe [6] with Tensorflow Lite in the mobile devices.

<h4>2.3.2 BodyPix</h4> 
BodyPix is an open-source machine learning model developed by Google that allows for the estimation of human bodies in images and videos. It enables the real-time segmentation of a person's body into distinct parts, such as the left arm, right arm, torso, and legs, without the need for specialized depth sensors. BodyPix is particularly known for its ability to provide detailed and accurate body segmentation in real time.

Key features of BodyPix include:
<ol>
 <li> Real-Time Performance: BodyPix is designed to operate in real time, making it suitable for various interactive applications and experiences.

 <li> Detailed Body Segmentation: It can accurately identify and segment various body parts, allowing for precise analysis and manipulation of body-related data.

 <li> Compatibility and Flexibility: The model is compatible with various platforms and can be integrated into different applications and frameworks.

Customization and Training: BodyPix allows for model customization and further training to adapt to specific use cases and requirements.
</ol>
BodyPix has found applications in diverse fields, including virtual try-on experiences, fitness applications, augmented reality effects, and virtual backgrounds in video conferencing. Its accurate body segmentation capabilities have made it a popular tool for developers and researchers working on human-centric applications and projects.

<h4>2.3.3 MediaPipe</h4> 
MediaPipe is an open-source framework for building multimodal (audio, video, and other time series data) applied machine learning pipelines. It was developed by Google Research and offers customizable solutions for researchers and developers. MediaPipe provides cross-platform support and processing capabilities for a variety of use cases, including object detection, face detection, hand tracking, pose estimation, and more.

Some key features and components of MediaPipe include:

<ol>
 <li> Cross-Platform Support: MediaPipe supports various platforms, including Android, iOS, and desktop environments, allowing developers to deploy machine learning models across different devices.

 <li> Modular Architecture: It provides a modular and flexible architecture that enables the development of complex pipelines for processing multimedia data.

 <li> Pre-Trained Models and Customization: MediaPipe offers pre-trained models for various tasks, as well as the ability to customize and train models to meet specific requirements.

 <li> Real-Time Processing: It is designed to support real-time processing of audio and video data, making it suitable for applications that require immediate analysis and feedback.

 <li> Efficient Neural Network Inference: MediaPipe incorporates efficient neural network inference on various hardware, making it suitable for edge computing and mobile applications.
</ol>

MediaPipe has gained popularity within the computer vision and machine learning communities for its versatility and ease of use in developing complex multimedia applications and solutions. It has been widely used in various fields, including augmented reality, virtual reality, robotics, and human-computer interaction.


<h2>3.Network</h2>
<br>


A network is a system of interconnected devices or computers that enables them to communicate and share data with each other, either locally or over long distances. In the context of gaming, networks play a crucial role in connecting players, servers, and gaming platforms together. They facilitate online multiplayer experiences, allowing players from around the world to compete or cooperate in real-time, enhancing the social aspect of gaming. A robust and low-latency network is essential for smooth gameplay, ensuring that game data, such as player actions and updates, can be transmitted quickly and accurately. Without a reliable network, online gaming experiences would be hindered by lag, disconnections, and poor performance, making it a fundamental component for the success and enjoyment of modern video games.

<h3>3.1 TCP (Transmission Control Protocol)</h3>
TCP is not always suitable for gaming networks due to its inherent reliability features. While TCP ensures that data packets are delivered accurately and in the correct order, it also introduces latency, or delay, in the transmission process. In fast-paced online games, such as first-person shooters or real-time strategy games, low latency is crucial for a responsive and smooth gaming experience.

<h3>3.2 UDP (User Datagram Protocol)</h3>
UDP is suitable for gaming networks when low latency is crucial. It offers faster data transmission but sacrifices some reliability. In real-time, fast-paced games, such as first-person shooters, low latency provided by UDP ensures a more responsive and smoother gaming experience, even if occasional packet loss may occur.

<h3>3.3 AMQP (Advanced Message Queuing Protocol)</h3>
AMQP is suitable for gaming networks because it enables efficient and reliable communication between game servers, players, and other components. It provides asynchronous messaging, allowing game systems to exchange data and events without waiting for immediate responses. AMQP's queuing mechanism ensures reliable message delivery, making it ideal for handling real-time events, player interactions, and game state updates. By facilitating seamless communication and coordination in gaming networks, AMQP enhances the overall gaming experience for players.

<h3>3.4 Why AWS?</h3>
<img src="https://www.simplilearn.com/ice9/free_resources_article_thumb/what_is_aws.jpg" alt="Example Image">
<br>
AWS has everything that’s needed for this infrastructure. Of course, a similar infrastructure could be built using other big cloud providers, but AWS has a huge amount of documentation and a large community, so it doesn’t take much time to solve every small problem. But if we neglect this dynamic scaling, DigitalOcean looks like a better option thanks to its simple virtual machine configuration and pricing policy [7].
<br>
<br>
<p align="center">Throughput (Mbps) vs time (Seconds) for noncompeting flows</p>

<p align="center">
  <img src="https://web.cecs.pdx.edu/~jsnow/wireless_performance/tcp_vs_udp.png" 
    alt="Example Image">
</p>
<br>

<br>
<br>

<h2>4.GPS Tracking</h2>
<br>

GPS tracking relies on a network of 24 satellites orbiting the Earth and ground-based devices. It enables the precise determination of the location of an individual or object on Earth. The system collects and utilizes three distinct sets of data: positioning, navigation, and timing. GPS tracking systems collect location data, providing the ability to track and trace movements, analyze routes, and monitor the real-time location of assets or individuals. GPS tracking technology provides precise and near real-time location information, enabling businesses, governments, and individuals to make informed decisions, enhance safety measures, and optimize operations [8].

<p align="center">
<img src="https://svarioda.lt/img/bba877b95e2bb2d39c17d1c7c1c5346f.jpg" alt="GPS" width = 1280 height = 720>
</p>

<h3>4.1 React Native (Geolocation Module)</h3>

React Native Geolocation is a module that provides an interface for accessing the device's geolocation services in React Native applications. It allows us to retrieve the device's current location (latitude and longitude). It enables them to track changes in location, monitor user movement, and integrate location-based features within their applications. Through the React Native Geolocation module, we can create location-aware applications, ranging from mapping and navigation apps to services that offer location-based content, all while adhering to user privacy and permission standards [9].

<h3>4.2 Flutter (Location Module)</h3>
The location module in Flutter is a package that enables us to access and manage geolocation services. This package provides functionalities to retrieve the device's location, monitor location changes, and incorporate location-based features. The location package offers a simplified and platform-independent API for handling location services across IOS and Android devices. We can request permissions, obtain the current device location (latitude and longitude), track movement, and implement various location-aware features [10].

<h3>4.3 Utilizing Cross-Platform Capabilities (Android and IOS)</h3>
Both the React Native Geolocation and Flutter's location modules are usable on both IOS and Android platforms. Both modules provide cross-platform compatibility, enabling the activation of location services, retrieving location data, monitoring location changes, and implementing location-based functionalities for both mobile operating systems. This allows for a cross-platform development experience with similar or identical functionalities across both IOS and Android devices.


<br>
<br>

<h2>5.AI Tools for Mobile App Development</h2>
<br>

In the ever-evolving landscape of mobile app development, developers are constantly seeking ways to enhance user experiences and streamline development processes. In this quest for improvement, Artificial Intelligence (AI) has emerged as a transformative force. AI tools have revolutionized the way mobile apps are created and used, offering developers a powerful set of capabilities to build smarter, more efficient, and user-centric applications. 

<h3>5.1 Google’s Machine Learning Kit</h3>
Google's Machine Learning Kit stands out as the most extensively employed AI-driven software development tool in the current market. This sophisticated yet user-friendly tool serves as a conduit for Google's formidable machine learning capabilities, specifically tailored for mobile developers. Functioning as Google's Software Development Kit (SDK) for app development, ML Kit facilitates the seamless integration of machine learning functionalities into mobile applications. Compatible with both Android and iOS devices, ML Kit contributes to a more immersive and personalized user experience. Notably, the processing tasks of ML Kit occur locally on the device, ensuring swift performance for real-time applications, such as camera-input processing. Its offline functionality allows for the processing of images and text, maintaining data on the device. Additionally, ML Kit is offered free of charge and seamlessly interfaces with other cloud AI services from Google, such as Google Cloud Vision AI. <br> <br>

It is possible to add AI-powered features to your product, such as: <br>
-Barcode scanning <br>
-Text recognition <br>
-Face recognition <br>
-Real-time object recognition and tracking <br>
-Digital ink recognition [11-12] <br> <br>

The ML Kit for Flutter by Google comprises a collection of Flutter plugins designed to empower Flutter applications in leveraging Google's independent ML Kit. Furthermore, the integration of ML Kit with Unity is also a viable option [13-14].

<h3>5.2 Firebase</h3>
Firebase Machine Learning serves as a mobile SDK that seamlessly integrates Google's advanced machine learning capabilities into both Android and Apple applications, offering a potent and user-friendly solution. Regardless of your level of experience with machine learning, you can easily implement the desired functionality with just a few lines of code. Additionally, Firebase ML offers convenient APIs, enabling the utilization of custom TensorFlow Lite models within your mobile apps. Furthermore, it allows the configuration of Flutter applications and Unity projects to establish connections with Firebase [15-16-17].

<h3>5.3 CoreML</h3>
CoreML stands as Apple's framework, providing the means to incorporate machine learning (ML) models into your iOS application. It is both cost-free and harmonizes seamlessly with Apple's array of frameworks and development tools. The key benefit of CoreML lies in its simplification of the ML model integration process into your application, featuring a user-friendly drag-and-drop interface for enhanced ease of use.
CoreML allows for the utilization of your customized ML model within your application. Leveraging the Create ML feature enables the development of a tailored model trained on your specific data, and it also supports the import of models from external training libraries. The process involves converting these models into the CoreML format using CoreML Tools or seamlessly integrating the model directly into your application through top-level APIs. <br> <br>

It’ll allow you to add functionalities to your app, such as: <br>
-Text processing and analysis <br>
-Converting audio to text <br>
-Image recognition and analysis <br>
-Sound analysis <br>
-Sentiment analysis <br>
-Audio transcription <br>
-Face recognition <br>
-Barcode recognition [11] <br>

<h2>6.Conclusion</h2>

In this article, we examined our mobile game application Blast Strike which users can play interactive first person shooter game on their mobile phones with their friends or family. Blast Strike serves a great environment for playing real time first person shooter game to the users.

This report explores the integration of essential components—network infrastructure, mobile technology, GPS tracking, body segmentation, and artificial intelligence—within the framework of mobile applications. The overarching goal is to showcase how these elements can collaboratively enhance user experiences and functionality. The discussion encompasses network protocols, cross-platform mobile development using Flutter and Unity, real-time body segmentation tools like TensorFlow Lite, GPS tracking capabilities in React Native and Flutter, and the integration of artificial intelligence through tools like Google's ML Kit, Firebase, and CoreML. This holistic exploration illustrates the collective impact of these technologies in shaping the landscape of mobile applications, showcasing their versatility and potential across various applications beyond the specific example of a First Person Shooter (FPS) game.

Overall, Blast Strike offers quite unique features to the users. It's a great approach to creating a real time environment that users can play  first person shooter game with their companies. If you're looking for an experience like laser tag or paintball that you can quickly play with your friends on your mobile phone, Blast Strike is worth checking out.

As mentioned, there is no mobile application game on the market like our ones. There are several distinct applications that includes body segmentation, gps tracking and AI models. However, our game is aiming to mix all important feautures and expose a great user friendly mobile application. 

</br>



<h2>7.Related Works</h2>
In our quest for innovation, we conducted an in-depth analysis of projects that mirror our objectives and technological direction. Below, we present a curated list of select examples within the mobile application domain, each with its distinct approach and technological integration.

 <h3>AR Warriors</h3>
  It is a free mobile app that allows players to battle each other in the real world using their smartphones. The game uses AR technology to overlay digital characters and objects onto the user's camera view, creating a seamless experience where players can feel like they are actually fighting in a real battle. However, it is not exist on the google play store or app store.

AR Warriors features a variety of game modes, including team deathmatch, capture the flag, and free-for-all. Players can also choose from a variety of different weapons and equipment, each with its own unique strengths and weaknesses.

AR Warriors is a popular AR game that has been praised for its innovative gameplay and immersive experience. It is a great option for anyone looking for a fun and challenging new way to play mobile games. 
 <li>https://ar-warriors-weapon-camera-augmented-shooter.softonic.com.tr/android
 (Youtube link :https://youtu.be/x20IrgAKuZw)</li>
 <h3>demo1</h3>

 <li>https://jtiulm.ti.ft.ulm.ac.id/index.php/jtiulm/article/view/50/46</li>
 <li>https://www.theseus.fi/bitstream/handle/10024/337183/Korhola_Samuli.pdf?sequence=2&isAllowed=y</li>




<h3>8.References</h3>
[1] Tflite_flutter: Flutter Package (2023) Dart packages. Available at: https://pub.dev/packages/tflite_flutter (Accessed: 09 November 2023). <br>
[2] Ar_flutter_plugin: Flutter Package (2022) Dart packages. Available at: https://pub.dev/packages/ar_flutter_plugin (Accessed: 09 November 2023). <br>
[3] asus4 (no date) Asus4/TF-Lite-Unity-sample: Tensorflow Lite samples on Unity, GitHub. Available at: https://github.com/asus4/tf-lite-unity-sample#tensorflow-lite-for-unity-samples (Accessed: 09 November 2023). <br>
[4]Body segmentation in machine learning: Applications &amp; datasets (2023) Datagen. Available at: https://datagen.tech/guides/pose-estimation/body-segmentation/ (Accessed: 09 November 2023).  <br>
[5] [updated] BodyPix: Real-time person segmentation in the browser with tensorflow.js (no date) The TensorFlow Blog. Available at: https://blog.tensorflow.org/2019/11/updated-bodypix-2.html (Accessed: 09 November 2023).  <br>
[6] Body segmentation with MediaPipe and Tensorflow.js (no date) The TensorFlow Blog. Available at: https://blog.tensorflow.org/2022/01/body-segmentation.html (Accessed: 09 November 2023).  <br>
[7] Elivanov, A. (2022) Real-time game server internals: Basic theory, architecture, optimization, auto-scaling, Medium. Available at: https://betterprogramming.pub/real-time-game-server-internals-basic-theory-architecture-optimization-auto-scaling-b2070aa803d9 (Accessed: 09 November 2023).  <br> 
[8]What is GPS tracking and how does it work?: Azuga (2023) RSS. Available at: https://www.azuga.com/blog/what-is-gps-tracking-and-how-does-it-work (Accessed: 09 November 2023). <br>
[9]Oaikhenan, E. (2022) React native geolocation: A complete tutorial, LogRocket Blog. Available at: https://blog.logrocket.com/react-native-geolocation-complete-tutorial/ (Accessed: 09 November 2023). <br>
[10] Location: Flutter package (2023) Dart packages. Available at: https://pub.dev/packages/location (Accessed: 10 November 2023). <br>
[11]Agency, D. (2022) Best Mobile App Design Tools for developers, DECODE. Available at: https://decode.agency/article/mobile-app-design-tools/ (Accessed: 8 November 2023).   <br>
[12]Expertappdevs (2022) Top 13 Artificial Intelligence Mobile App Development tools, Medium. Available at: https://medium.com/@expertappdevs/top-13-artificial-intelligence-mobile-app-development-tools-b65daea09794 (Accessed: 8 November 2023).  <br>
[13]Location: Flutter package (2023) Dart packages. Available at: https://pub.dev/packages/location (Accessed: 8 November 2023).<br>
[14]AbhijEet Kumar (2023) Is it possible to integrate a Google ML kit with Unity?, Quora. Available at:  (Accessed: 8 November 2023).  <br>
[15]Firebase Machine learning&nbsp; |&nbsp; firebase ML (no date) Google. Available at: https://firebase.google.com/docs/ml (Accessed: 8 November 2023). <br>
[16]Firebase Machine learning&nbsp; |&nbsp; firebase ML (no date) Google. Available at: https://firebase.google.com/docs/flutter/setup?platform=ios (Accessed: 8 November 2023). <br>
[17]Firebase Machine learning&nbsp; |&nbsp; firebase for unity (no date) Google. Available at: https://firebase.google.com/docs/unity/setup (Accessed: 8 November 2023). <br>