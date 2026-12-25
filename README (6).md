# MissMe

A chat app in two parts: an Expo React Native client and an Express plus MongoDB backend in `api/`.

## What it does

- Register and log in with email and password. The API hashes passwords with bcrypt, returns a JWT, and the app keeps it in AsyncStorage.
- Search for users, send a friend request, accept or reject incoming requests, and see your friends and your sent requests.
- Open a conversation, send text and photos picked with expo-image-picker, and delete messages.
- Users and messages are stored in MongoDB through Mongoose, and authentication uses Passport's local strategy.

## Screens

Login, Register, Home, Chats, ChatMessages and Friends, with shared pieces in `components/`: FriendRequest, User, UserChat.

## API

`api/index.js` is a standalone Express server on port 8000.

| Method | Route |
|---|---|
| POST | `/register`, `/login` |
| GET | `/users/:userId`, `/friends/:userId`, `/accepted-friends/:userId` |
| POST | `/friend-request`, `/friend-request/accept` |
| GET | `/friend-request/:userId`, `/friend-requests/sent/:userId` |
| POST | `/messages`, `/deleteMessages` |
| GET | `/messages/:senderId/:recepientId` |

## Running it

Backend first:

```bash
cd api
npm install
node index.js
```

Two things to change before it runs anywhere other than the machine it was written on: the server binds to a hardcoded LAN address (`192.168.1.171`), and it needs a MongoDB connection string. Set the listen address to `0.0.0.0` and point it at your own database.

Then the client:

```bash
npm install
npx expo start
```

The client calls the same LAN address, so set that to your machine's IP first. Two test images are committed in `api/files/` from earlier runs.
