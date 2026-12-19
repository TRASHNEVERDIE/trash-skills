---
name: websocket-apps
description: Build realtime features with WebSockets covering auth, rooms, reconnection, and scaling.
---

# WebSocket Apps

## When to use

- Adding chat, live notifications, presence, or collaborative editing.
- Choosing between raw WebSockets, Socket.IO, and server-sent events.
- Authenticating socket connections and authorising room access.
- Handling reconnection, heartbeats, and missed messages.
- Scaling beyond one server with a pub/sub backplane.

## Workflow

1. Confirm you need bidirectional realtime; for one-way server updates, server-sent events (SSE) are simpler and reconnect automatically.
2. Authenticate during the handshake (token in a header or short-lived ticket), and reject unauthenticated connections before accepting them.
3. Define a small message protocol: `{ type, payload }` envelopes with versioned event names, validated on the server.
4. Authorise every room join and message against the user's permissions; never trust a client-supplied room or user id.
5. Implement heartbeat ping/pong to detect dead connections and clean up presence state.
6. Handle reconnection on the client with exponential backoff and jitter, then re-join rooms and request missed events since a last-seen id.
7. Persist important messages in the database first, then broadcast; sockets are transport, not storage.
8. Rate-limit messages per connection and cap payload size to prevent abuse.
9. For multiple server instances, add a Redis (or similar) pub/sub adapter so events reach clients on other nodes.
10. Test with two clients: join, message, disconnect mid-flow, reconnect, and verify no duplicates or lost messages.

```js
// Server (Socket.IO style)
io.use(async (socket, next) => {
  const user = await verifyToken(socket.handshake.auth.token);
  if (!user) return next(new Error("unauthorized"));
  socket.data.user = user;
  next();
});

io.on("connection", (socket) => {
  socket.on("room:join", async (roomId) => {
    if (!(await canAccess(socket.data.user, roomId))) return;
    socket.join(roomId);
  });

  socket.on("message:send", async ({ roomId, text }) => {
    if (!socket.rooms.has(roomId)) return;
    const saved = await saveMessage(roomId, socket.data.user.id, text);
    io.to(roomId).emit("message:new", saved);
  });
});
```

## Quality checks

- [ ] Unauthenticated connections are rejected at handshake.
- [ ] Users cannot join rooms or read messages they have no access to.
- [ ] Client reconnects with backoff and recovers missed messages.
- [ ] Dead connections are detected and presence is cleaned up.
- [ ] Message size and rate limits are enforced server-side.
- [ ] Works across two server instances if you run more than one.

## Pitfalls

- Trusting client-sent user ids or room names without authorisation checks.
- Keeping critical state only in socket memory, lost on restart or scale-out.
- No reconnection logic, so a brief network drop kills the feature until refresh.
- Broadcasting to everyone instead of scoping to rooms.
- Forgetting sticky sessions or a pub/sub adapter when load-balancing.
- Sending huge payloads over the socket instead of fetching via HTTP.
