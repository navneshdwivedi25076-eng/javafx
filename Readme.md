# Multi-Client Chat Application (JavaFX + Socket)

## 📌 Overview

This project is a **JavaFX-based multi-client chat application** using **Java Sockets**.
It allows multiple clients to connect to a server and communicate in real-time.

Each client runs in a **separate window (Stage)** and can send/receive messages from other clients.

---

## 🚀 Features

* Create multiple clients using a button
* Each client has a unique name
* Separate window for each client
* Real-time messaging using sockets
* Multi-client support (thread-based server)
* Simple and user-friendly UI using JavaFX

---

## 🛠️ Technologies Used

* Java
* JavaFX
* Socket Programming (`java.net.Socket`, `ServerSocket`)
* Multithreading

---

## 📂 Project Structure

```
project/
│
├── Server.java          # Handles multiple clients
├── MainApp.java         # Main UI (create clients)
├── ClientWindow.java    # Individual client window
└── README.md
```

---

## ⚙️ How It Works

1. Server starts and listens on a port.
2. Client connects using IP address and port.
3. Each client sends its name to server.
4. Server broadcasts messages to all clients.
5. Communication happens in real-time.

---

## ▶️ How to Run

### Step 1: Run Server

```
javac Server.java
java Server
```

### Step 2: Run Client Application

```
javac MainApp.java
java MainApp
```

### Step 3: Create Clients

* Enter client name
* Click **Create Client**
* New window will open
* Start chatting

---

## 🧠 Key Concepts Used

* Stage, Scene, Node (JavaFX)
* GridPane / VBox layouts
* Event Handling
* Multithreading
* Client-Server Architecture

---

## ⚠️ Important Notes

* Start server before clients
* Default port: `5000`
* Multiple clients run in same application
* Do NOT call `launch()` multiple times

---

## 📸 Future Improvements

* Private messaging (client-to-client)
* Login system (Admin/Teacher/Student)
* Quiz integration
* Message timestamps
* Better UI design

---

## 📚 Learning Outcome

* Understanding JavaFX UI design
* Working with sockets
* Handling multiple clients
* Real-time communication concepts

---

## 👨‍💻 Author

Priyanshu Dwivedi

---
