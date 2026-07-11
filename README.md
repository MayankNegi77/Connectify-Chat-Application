# Connectify – Real-Time Chat Application

## Overview

Connectify is a full-stack real-time chat application that allows users to register, authenticate, discover contacts, exchange messages instantly, and share files through a modern web interface.

The project demonstrates the implementation of a complete client-server architecture using React, Node.js, Express, MongoDB, and Socket.IO.


## Features

### User Authentication

* User registration and login
* JWT-based authentication
* Secure route protection
* Cookie-based session handling

### Real-Time Messaging

* Instant message delivery using Socket.IO
* Real-time communication between connected users
* Persistent message storage in MongoDB

### Contact Management

* Search and discover users
* Create conversations with other registered users

### Profile Management

* User profile creation
* Profile image upload support
* Profile information storage in MongoDB

### File Sharing

* Upload and share files in conversations
* File storage through the backend server

### Channel Management

* Create and manage communication channels
* Channel-related APIs and database integration


## Technology Stack

### Frontend

* React.js
* Vite
* JavaScript
* Axios

### Backend

* Node.js
* Express.js

### Database

* MongoDB
* Mongoose

### Real-Time Communication

* Socket.IO

### Additional Libraries

* JWT (JSON Web Token)
* Cookie Parser
* CORS
* Multer (for file uploads)


## Project Architecture

```text
React Frontend
       │
       ▼
Express REST API
       │
       ▼
    MongoDB

Socket.IO
   ▲   ▼
Real-Time Messaging
```


## Folder Structure

```text
Connectify/
│
├── client/
│   ├── src/
│   ├── public/
│   └── package.json
│
└── server/
    ├── controllers/
    ├── middlewares/
    ├── models/
    ├── routes/
    ├── uploads/
    ├── socket.js
    ├── index.js
    └── package.json
```


## Database Collections

The application stores data in MongoDB using Mongoose models.

Typical collections include:

* Users
* Messages
* Channels

Collections are automatically created by MongoDB when data is inserted.


## Installation and Setup

### 1. Clone the Repository

```bash
git clone <repository-url>
```

### 2. Install Backend Dependencies

```bash
cd server
npm install
```

### 3. Install Frontend Dependencies

```bash
cd client
npm install
```

### 4. Configure Backend Environment Variables

Create a `.env` file inside the `server` directory:

```env
PORT=3001
DATABASE_URL=mongodb://127.0.0.1:27017/connectify
ORIGIN=http://localhost:5173
JWT_KEY=your_secret_key
```

### 5. Configure Frontend Environment Variables

Create a `.env` file inside the `client` directory:

```env
VITE_SERVER_URL=http://localhost:3001
```

### 6. Start Backend Server

```bash
cd server
npm run dev
```

Expected output:

```text
Server is running at http://localhost:3001
DB Connection Successful
```

### 7. Start Frontend Application

```bash
cd client
npm run dev
```

Open:

```text
http://localhost:5173
```


## Application Workflow

1. User creates an account.
2. Authentication data is stored securely.
3. Users can search for contacts.
4. Conversations can be initiated between users.
5. Messages are delivered in real time using Socket.IO.
6. Messages and user data are stored in MongoDB.
7. Users can upload profile images and share files.


## Skills Demonstrated

* Full-Stack Web Development
* REST API Development
* Authentication & Authorization
* Real-Time Communication
* MongoDB Database Integration
* Socket Programming with Socket.IO
* File Upload Handling
* Client-Server Architecture


## Author

**Mayank Singh Negi**

B.Tech – Computer Science Engineering
Graphic Era Hill University

GitHub: https://github.com/MayankNegi77
