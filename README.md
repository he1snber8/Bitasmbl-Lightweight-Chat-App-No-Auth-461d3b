# Bitasmbl-Lightweight-Chat-App-No-Auth-461d3b

## Description
Build a web application that allows users to join anonymous chatrooms and exchange messages in real-time using WebSockets. The focus is on fast communication, simple interface, and responsive updates without requiring user registration.

## Tech Stack
- FastAPI
- Blazor
- Socket.IO

## Requirements
- Allow users to join chatrooms without authentication
- Send and receive messages in real-time using WebSockets
- Display messages with timestamps and user identifiers (anonymous)
- Handle multiple chatrooms simultaneously
- Gracefully handle disconnected users and reconnections

## Installation
- git clone https://github.com/he1snber8/Bitasmbl-Lightweight-Chat-App-No-Auth-461d3b.git
- Install FastAPI and Socket.IO Python dependencies
- Set up Blazor project dependencies

## Usage
- Run FastAPI backend server
- Run Blazor frontend
- Open the app in a browser and join a chatroom

## Implementation Steps
1. Set up FastAPI app with WebSocket routes using Socket.IO.
2. Define in-memory structures to track chatrooms and anonymous users.
3. Implement message broadcast per chatroom with timestamps and anonymous identifiers.
4. Handle WebSocket connect, disconnect, and reconnection logic.
5. Create Blazor components for chatroom list, join form, and message view.
6. Integrate Blazor with Socket.IO client for real-time updates.
7. Style the UI for a simple, responsive chat experience.

## API Endpoints
- WebSocket: /ws/chat/{roomId}