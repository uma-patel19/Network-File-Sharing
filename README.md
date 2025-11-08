🖧 Network File Sharing System (C++)
📘 Overview

This project implements a network-based file sharing system using C++ sockets, allowing clients and servers to communicate, transfer files, and manage uploads/downloads securely. It demonstrates key networking principles and includes features such as authentication and encryption for safe data transfer.

🎯 Objective

Develop a networked file sharing application with a server–client architecture, enabling bidirectional file transfers and secure communication over sockets.

🗓️ Day-wise Implementation
🧩 Day 1 — Server-Client Communication

Established basic TCP socket communication between client and server.

Verified message exchange functionality.

📁 Day 2 — File Listing and Selection

Implemented file listing feature on the server side.

Client can view available files and select one for download.

📤 Day 3 — File Transfer (Server → Client)

Enabled file download functionality.

Client requests file; server sends it in chunks over sockets.

📥 Day 4 — File Upload (Client → Server)

Added file upload functionality allowing clients to send files to the server.

Implemented file integrity checks and error handling.

🔐 Day 5 — Security (Authentication & Encryption)

Added basic user authentication (username/password).

Introduced simple XOR-based encryption for secure data transmission.

⚙️ Technologies Used

Language: C++

Concepts: Socket Programming, File I/O, Multithreading

Protocol: TCP/IP

Encryption: Basic XOR-based encryption

🏗️ Project Structure
Network-File-Sharing/
│
├── server.cpp          # Handles connections, file listing, and file transfers
├── client.cpp          # Requests files, uploads, and manages authentication
├── files/              # Folder containing files available for sharing
├── README.md           # Project documentation
└── Makefile (optional) # For compiling both server and client

🚀 How to Run
1️⃣ Compile both files:
g++ server.cpp -o server
g++ client.cpp -o client

2️⃣ Run the Server:
./server

3️⃣ Run the Client:
./client

4️⃣ Follow On-screen Prompts:

Login or register

View available files

Download or upload as desired

🔒 Security Features

Username/password authentication

Encrypted data transmission

Basic input validation to prevent unauthorized access

🧠 Learning Outcomes

Understanding of socket programming

Hands-on experience with client-server communication

Implementation of file transfer protocols and basic encryption

📸 Screenshots

(Add screenshots here of your terminal showing server-client connection and file transfers)

👨‍💻 Author

Uma Patel
✨ Developed as part of Local Socket Programming (LSP) Assignment 4
