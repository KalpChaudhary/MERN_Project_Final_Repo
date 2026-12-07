# MERN Social Network

**A full-stack social media app with posts, friends, stories, profiles and real-time chat, built on the MERN stack.**

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![Node](https://img.shields.io/badge/Node.js-Express-339933?logo=nodedotjs&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose-47A248?logo=mongodb&logoColor=white)
![Socket.io](https://img.shields.io/badge/Realtime-Socket.io-010101?logo=socketdotio&logoColor=white)

My final MERN project: a complete client and API with authentication, media uploads and live messaging.

## Features

- **Authentication**: register and login with bcrypt-hashed passwords and JWT sessions
- **Feed and posts** with image uploads stored in MongoDB GridFS
- **Friends** and user profiles
- **Stories** and loading skeletons for a smooth feed
- **Real-time chat** over Socket.io
- **API hardening and logging**: Helmet, CORS and Morgan

## Tech stack

| Layer | Tools |
|---|---|
| Client | React 18, Redux Toolkit, Material UI, Formik |
| Server | Node.js, Express, Mongoose, Socket.io |
| Auth and files | JWT, bcrypt, Multer + GridFS |
| Database | MongoDB |

## Getting started

```bash
git clone https://github.com/KalpChaudhary/MERN_Project_Final_Repo.git
cd MERN_Project_Final_Repo

# API
cd server && npm install
# create a .env with your MongoDB connection string, JWT secret and port (see server/index.js)
npm start

# Client (new terminal)
cd client && npm install
npm start
```

## Structure

```
client/src/scenes/   Login, Home, Profile, Chat, Navbar
client/src/components/  Reusable UI
server/              Express API, models, routes, sockets
```

---

Built by [Kalp Chaudhary](https://github.com/KalpChaudhary).
