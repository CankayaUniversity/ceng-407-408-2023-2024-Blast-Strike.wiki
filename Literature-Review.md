-ABSTRACT PART-
<br>

-INTRODUCTION-
<br>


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
AWS has everything that’s needed for this infrastructure. Of course, a similar infrastructure could be built using other big cloud providers, but AWS has a huge amount of documentation and a large community, so it doesn’t take much time to solve every small problem. But if we neglect this dynamic scaling, DigitalOcean looks like a better option thanks to its simple virtual machine configuration and pricing policy.


<br>
<br>

<h2>4.GPS Tracking</h2>
<br>

GPS tracking relies on a network of 24 satellites orbiting the Earth and ground-based devices. It enables the precise determination of the location of an individual or object on Earth. The system collects and utilizes three distinct sets of data: positioning, navigation, and timing. GPS tracking systems collect location data, providing the ability to track and trace movements, analyze routes, and monitor the real-time location of assets or individuals. GPS tracking technology provides precise and near real-time location information, enabling businesses, governments, and individuals to make informed decisions, enhance safety measures, and optimize operations.


<h3>4.1 React Native (Geolocation Module)</h3>

React Native Geolocation is a module that provides an interface for accessing the device's geolocation services in React Native applications. It allows us to retrieve the device's current location (latitude and longitude). It enables them to track changes in location, monitor user movement, and integrate location-based features within their applications. Through the React Native Geolocation module, we can create location-aware applications, ranging from mapping and navigation apps to services that offer location-based content, all while adhering to user privacy and permission standards.

<h3>4.2 Flutter (Location Module)</h3>
The location module in Flutter is a package that enables us to access and manage geolocation services. This package provides functionalities to retrieve the device's location, monitor location changes, and incorporate location-based features. The location package offers a simplified and platform-independent API for handling location services across IOS and Android devices. We can request permissions, obtain the current device location (latitude and longitude), track movement, and implement various location-aware features.

<h3>4.3 Utilizing Cross-Platform Capabilities (Android and IOS)</h3>
Both the React Native Geolocation and Flutter's location modules are usable on both IOS and Android platforms. Both modules provide cross-platform compatibility, enabling the activation of location services, retrieving location data, monitoring location changes, and implementing location-based functionalities for both mobile operating systems. This allows for a cross-platform development experience with similar or identical functionalities across both IOS and Android devices.








<h2>8.References</h2>
[1] https://betterprogramming.pub/real-time-game-server-internals-basic-theory-architecture-optimization-auto-scaling-b2070aa803d9 <br>
[2.1] https://www.azuga.com/blog/what-is-gps-tracking-and-how-does-it-work <br>
[2.2] https://blog.logrocket.com/react-native-geolocation-complete-tutorial/ <br>
[2.3] https://pub.dev/packages/location