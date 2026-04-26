# 💬 MERN Chat App

A real-time chat application built using the MERN stack (MongoDB, Express, React, Node.js) with cloud media support.

---

## 🚀 Features

* Real-time messaging
* User authentication (login/signup)
* Image sharing (Cloudinary integration)
* Responsive UI
* Scalable backend with REST APIs

---

## 🛠️ Tech Stack

* **Frontend:** React (Vite)
* **Backend:** Node.js, Express
* **Database:** MongoDB Atlas
* **Cloud Services:** Cloudinary
* **Realtime:** Socket.io

---

## 📦 Installation & Setup

### 1️⃣ Prerequisites

* Install Node.js: https://nodejs.org/en/download/
* MongoDB Atlas account: https://www.mongodb.com/cloud/atlas/register
* Cloudinary account: https://cloudinary.com/users/register_free

---

## ⚙️ Environment Variables

Create a `.env` file inside the **server** folder and add:

```env
MONGO_URI=your_mongodb_connection_string
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
PORT=5000
JWT_SECRET=your_secret_key
```

---

## ▶️ Run the Project

### 🔹 Start Server

```bash
cd server
npm install
npm run server
```

---

### 🔹 Start Client

⚠️ Make sure the server is running before starting the client.

```bash
cd client
npm install
npm run dev
```

---

## 📁 Project Structure

```
mern-chat-app/
│
├── client/     # React frontend
├── server/     # Node.js backend
└── README.md
```

---

## 🙌 Acknowledgements

* MongoDB Atlas
* Cloudinary
* Node.js & React communities

---
