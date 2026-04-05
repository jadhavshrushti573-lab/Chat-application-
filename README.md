# Chat-application-
One program acts as Server Another acts as Client They communicate using TCP sockets.
A Chat Application is a software system that enables real-time communication between multiple users over a network. This project is typically developed using Java Socket Programming, where a server manages connections and multiple clients interact with each other.


🎯 Objective
The main objective of this project is to:
Provide instant messaging between users.
Enable multi-client communication.
Demonstrate concepts of networking, multithreading, and client-server architecture.


🏗️ System Architecture
The chat application follows a Client-Server Model:
Server:
Handles multiple client connections
Receives messages from one client
Broadcasts messages to all connected clients
Client:
Connects to the server
Sends and receives messages
Provides a user interface (console or GUI)


⚙️ Technologies Used
Programming Language: Java
Concepts: Socket Programming, Multithreading
Libraries: java.net, java.io
Optional: Swing/JavaFX for GUI


🔑 Key Features
💬 Real-time messaging
👥 Multi-client support
🔄 Message broadcasting
🔐 User identification (username)
🚪 Join/Leave notifications
🖥️ Simple GUI (optional)


🔄 Working Process
Server starts and listens on a specific port
Clients connect to the server using IP address and port
Each client runs on a separate thread
When a client sends a message:
Server receives it
Server forwards it to all other clients
Messages are displayed instantly on all connected clients


📊 Applications
Online chatting systems
Customer support systems
Team collaboration tools
Messaging platforms like WhatsApp or Telegram (basic concept)


🚀 Conclusion
The Chat Application project is a great way to understand network communication in Java. It helps in learning how multiple users can interact simultaneously using threads and sockets, which is the foundation of many modern messaging apps.
