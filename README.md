# 🎥 RU Meet – MERN Video Meeting Application

RU Meet is a full-stack MERN (MongoDB, Express.js, React.js, Node.js) video meeting application inspired by platforms like Zoom and Google Meet.  
It allows users to create and join video meetings with real-time communication using WebRTC and Socket.IO.

---

# 🚀 Features

## 🔐 Authentication
- User Registration
- User Login
- JWT Authentication
- Protected Routes

## 🎥 Video Meeting
- Create Meeting Rooms
- Join Existing Rooms
- Real-time Video Calling
- WebRTC Peer Connection
- Multi-user Support

## 💬 Real-time Communication
- Socket.IO Signaling
- Live Communication
- Real-time Events

## ⚡ Frontend
- React.js UI
- Responsive Design
- Dynamic Routing

## 🗄️ Database
- MongoDB Integration
- User Data Management

---

# 🛠️ Tech Stack

## Frontend
- React.js
- Axios
- React Router DOM
- Socket.IO Client

## Backend
- Node.js
- Express.js
- MongoDB
- Mongoose
- Socket.IO
- JWT
- bcrypt

---

# 📁 Project Structure

```bash
RU_Meet/
│
├── backend/
│   ├── node_modules/
│   ├── routes/
│   ├── models/
│   ├── controllers/
│   ├── server.js
│   └── package.json
│
├── frontend/
│   ├── src/
│   ├── public/
│   └── package.json
│
├── README.md
└── package.json
```

---

# ⚙️ Installation Guide

## 1️⃣ Clone the Repository

```bash
git clone https://github.com/Kowsar-Hossain/RU_Meet.git
cd RU_Meet
```

---

# 🔧 Backend Setup

## Go to Backend Folder

```bash
cd backend
```

## Install Dependencies

```bash
npm install
```

## Create `.env` File

Create a `.env` file inside the `backend` folder.

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
```

## Run Backend Server

```bash
npm run dev
```

OR

```bash
npm start
```

Backend server will run on:

```bash
http://localhost:5000
```

---

# 💻 Frontend Setup

## Open Another Terminal

```bash
cd frontend
```

## Install Dependencies

```bash
npm install
```

## Run Frontend

```bash
npm start
```

Frontend will run on:

```bash
http://localhost:3000
```

---

# ▶️ Run Frontend & Backend Together

## Terminal 1

```bash
cd backend
npm run dev
```

## Terminal 2

```bash
cd frontend
npm start
```

---

# 📡 API Endpoints

## Authentication Routes

### Register User

```http
POST /api/auth/register
```

### Login User

```http
POST /api/auth/login
```

---

# 🔄 How It Works

1. User registers or logs in
2. User creates or joins a meeting room
3. Socket.IO handles signaling
4. WebRTC establishes peer-to-peer connection
5. Users communicate through video/audio in real time

---

# 📦 Important Note

⚠️ Do NOT upload `node_modules/` folder to GitHub.

Add this to `.gitignore`:

```gitignore
node_modules/
.env
```

If already uploaded:

```bash
git rm -r --cached node_modules
git commit -m "Removed node_modules"
git push
```

---

# 🧠 Future Improvements

- Screen Sharing
- Chat System
- Meeting Recording
- Notifications
- Friend System
- Dark Mode
- Deployment Support

---

# 👨‍💻 Author

## Kowsar Hossain

GitHub: https://github.com/Kowsar-Hossain

---

# ⭐ Support

If you like this project:

- Give it a ⭐ on GitHub
- Fork the repository
- Contribute to improve the project

---

# 📜 License

This project is licensed under the MIT License.
