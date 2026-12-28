# Ko-Draw

### Introduction

A collaborative web whiteboard for drawing, editing, saving and sharing canvases in real time.

### Tech stack

React, Node.js, Express, MongoDB and Socket.IO

### Team Members

- Ashish Verma ([GitHub](https://github.com/verma-verse))
- Amit Kumar
- Priyanshu Raj ([GitHub](https://github.com/codechampriyanshu))

### Features

#### Basic whiteboard with all paint features:

- Insert images, text.
- Fancy toolbar including color picker, pen, smileys.
- Text editor with many fonts

#### Collaboration:

- Show the cursors of everyone.
- Realtime drawing.
- Show online users/collaborators.
- Maintain the versions of the whiteboard.
- Link Sharing with various modes like restricted, view, edit, etc.

### Libraries

- socket.io - for realtime sharing
- express - for creating server
- moongoose- For MongoDB data access
- dotenv - for loading environment variables
- bcrypt - for password hashing


## Architecture

```mermaid
flowchart LR
    A[React client] <-->|HTTP / Socket.IO| B[Express server]
    B <-->|Mongoose| C[(MongoDB)]
    B <-->|Socket.IO| D[Other connected clients]
```

## Local development

This is a 2022 college project. Use a Node.js version compatible with the checked-in lockfiles and an isolated MongoDB database. The original dependencies have not been upgraded.

1. Install server dependencies: `cd server && npm ci`.
2. Set `DB` to a local MongoDB connection URI in a local `.env` file. Inspect the server authentication and mail configuration for any additional required environment variables; use development-only credentials.
3. Start the backend with `npm start` from `server/` (the `PORT` variable controls the listen port).
4. In a separate terminal, run `cd client && npm ci && npm start`. Check the client API configuration and point it at your local server rather than any deployed service.

The client build can be checked with `npm run build`. The server currently has no implemented npm test command. Do not deploy this historical prototype without reviewing dependencies, authentication, CORS and access control.
