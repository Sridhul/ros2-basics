# ROS2 Architecture

ROS2 is a distributed robotics middleware.

Main components:

Node – Individual program performing a task  
Topic – Communication channel between nodes  
Publisher – Sends messages to a topic  
Subscriber – Receives messages from a topic  
Service – Request/Response communication  
DDS – Data Distribution Service used for network communication

ROS2 does not use a central master like ROS1.
Nodes automatically discover each other using DDS.
