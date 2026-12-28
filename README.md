# Chat App

A real-time chat app built with **Angular + Ionic** on the frontend and **Apollo Server + GraphQL + MongoDB** on the backend.

Users can sign up, log in, and send messages that appear live for everyone in the chat.

- [Demo video](https://youtu.be/ICd11dVxm68)
- Features: user registration, JWT login, chat history, live message updates (polling), message sending

![Screenshot](./img.png)

## Tech Stack

| Layer    | Technologies |
| -------- | ------------ |
| Frontend | Angular 11, Ionic 5, Apollo Client (`apollo-angular`) |
| Backend  | Node.js, TypeScript, Apollo Server 2, GraphQL 15, Mongoose |
| Database | MongoDB |
| Auth     | bcrypt, JSON Web Tokens |

## Project Structure

```
.
├── backend/              # GraphQL API
│   ├── schema.graphql    # GraphQL schema
│   └── src/
│       ├── index.ts      # Apollo Server + MongoDB connection
│       ├── resolvers.ts  # Queries, mutations, subscriptions
│       └── schemas/      # Mongoose models (User, Message)
├── frontend/             # Ionic/Angular app
│   └── src/app/
│       ├── cadastro/     # Registration page
│       ├── login/        # Login page
│       ├── home/         # Chat page
│       └── services/     # GraphQL + auth services
└── img.png
```

## Prerequisites

- [Node.js](https://nodejs.org/) (v14 or v16 recommended)
- [MongoDB](https://www.mongodb.com/) running locally on `mongodb://localhost:27017`
- Angular CLI / Ionic CLI (optional; `npm start` uses the local CLI)

## Getting Started

### 1. Backend

```bash
cd backend
npm install
```

Create `backend/.env` with a secret for signing JWTs:

```env
PRIVATE_KEY=your_secret_key
```

Start MongoDB, then run the server:

```bash
npm run dev
```

The API starts at `http://localhost:4000` (GraphQL endpoint at `/`, subscriptions at `/subscriptions`).

### 2. Frontend

```bash
cd frontend
npm install
```

The Apollo endpoint is configured in `frontend/src/app/app.module.ts`. Point it at your backend:

```ts
uri: 'http://localhost:4000'
```

Then start the dev server:

```bash
npm start
```

Open `http://localhost:4200` in the browser.

## GraphQL API

Schema: [`backend/schema.graphql`](./backend/schema.graphql)

### Queries

| Query               | Description                |
| ------------------- | -------------------------- |
| `users`             | List all users             |
| `user(id: ID!)`     | Get a user by ID           |
| `chat`              | List messages with authors |

### Mutations

| Mutation                                                     | Description                |
| ------------------------------------------------------------ | -------------------------- |
| `createUser(name, email, senha)`                             | Register a new user        |
| `login(login: { email, senha })`                             | Log in and receive a token |
| `sendMessage(userID, content)`                               | Send a chat message        |
| `deleteUser(id)`                                             | Remove a user              |

> Note: `senha` is Portuguese for "password".

### Subscriptions

| Subscription  | Description                                  |
| ------------- | -------------------------------------------- |
| `messageSent` | Fires when a new message is sent (WebSocket) |

## Notes

- The chat UI currently fetches messages by polling `chat` every 300 ms, so it works over plain HTTP.
- The backend currently hardcodes the MongoDB URL (`mongodb://localhost:27017/graphqlnode`); change it in `backend/src/index.ts` if needed.
- Passwords are hashed with bcrypt before being stored.
