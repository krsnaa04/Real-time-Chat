# Real-Time Chat App

A simple real-time chat application built with **Node.js**, **Express**, and **Socket.IO**.  
Users can open the app in multiple browser tabs and send messages that are instantly broadcast to every connected client.

## Features

- Real-time message broadcasting with Socket.IO
- Express server for serving the frontend
- Simple browser-based chat interface
- No database required
- Lightweight beginner-friendly project structure

## Tech Stack

- Node.js
- Express.js
- Socket.IO
- HTML
- JavaScript

## Project Structure

```text
real-time-chat/
|-- index.js
|-- package.json
|-- package-lock.json
|-- README.md
|-- .gitignore
|-- public/
|   |-- index.html
```

## Installation

Clone the repository:

```bash
git clone <your-repository-url>
```

Go to the project folder:

```bash
cd real-time-chat
```

Install dependencies:

```bash
npm install
```

## Usage

Start the server:

```bash
node index.js
```

Open the app in your browser:

```text
http://localhost:9000
```

To test real-time chat, open the same URL in two browser tabs or two different browsers. Send a message from one tab and it will appear in all connected tabs.

## How It Works

The Express server serves the frontend from the `public` folder. Socket.IO creates a real-time connection between the browser and the server.

When a user sends a message:

1. The browser emits a `user-message` event.
2. The server receives the message.
3. The server broadcasts the message to all connected clients using the `message` event.

## Socket Events

| Event | Direction | Description |
| --- | --- | --- |
| `user-message` | Client to server | Sends a chat message from the browser |
| `message` | Server to clients | Broadcasts the chat message to every connected client |

## Dependencies

```json
{
  "express": "^5.2.1",
  "socket.io": "^4.8.3"
}
```

## Author

Created by Krishna Rajbhar.
