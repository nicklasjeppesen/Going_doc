# WebSocket

- [Introduction](#introduction)
- [Creating a hub](#creating-a-hub)
- [Registering a hub](#registering-a-hub)
- [Middleware](#middleware)
- [Authenticated user](#authenticated-user)
- [Storing clients](#storing-clients)
  - [Hub storage](#hub-storage)
  - [Rooms](#rooms)
- [Receiving messages](#receiving-messages)
- [Errors and panics](#errors-and-panics)
- [Sending messages](#sending-messages)
  - [From hub to client](#from-hub-to-client)
  - [To all clients in a room](#to-all-clients-in-a-room)
  - [To specific users](#to-specific-users)
  - [From controller to hub](#from-controller-to-hub)
- [App-to-socket messaging](#app-to-socket-messaging)
- [Frontend](#frontend)


## Introduction

Going implements WebSocket support using a hub-based architecture with room management, event routing, and integration with the application layer via an internal channel system.


## Creating a hub

Run the CLI command to generate a hub:

```
art make:hub post
```

This creates a new hub at `myapp/internal/app/http/hubs/post.go`:

```go
package hubs

import (
    "github.com/nicklasjeppesen/going_internal/super/channels"
    socket "github.com/nicklasjeppesen/going_internal/super/socket"
)

type PostHub struct {
    socket.BaseHub
}

// Register event handlers
func (post *PostHub) RegisterRoutes() {
    post.On("sendMessage", post.handleNewMessage)
}

// Handle incoming messages from clients
func (post *PostHub) handleNewMessage(parameters []string, client *socket.Client) error {
    // Handle the message
    return nil
}

// Handle client disconnection
func (post *PostHub) CancelConnection(client *socket.Client) {
}

// Handle messages sent from the application (controllers/jobs)
func (post *PostHub) AppReceiver(message channels.Socket) {

}
```

### Event-based routing

Use `On(event, callback)` to register event handlers. When a client sends a message with a specific action, the corresponding handler is called:

```go
func (post *PostHub) RegisterRoutes() {
    post.On("sendMessage", post.handleNewMessage)
    post.On("typing", post.handleTyping)
    post.On("joinRoom", post.handleJoinRoom)
}
```


## Registering a hub

Go to the socket route file at `myapp/internal/routes/socket.go`:

```go
func Socketrouter(socketRouter socket.Router) socket.Router {
    socketRouter.MapHub("/ws/post", &hubs.PostHub{})
    return socketRouter
}
```


## Middleware

Add optional middleware to your WebSocket routes:

```go
func Socketrouter(socketRouter socket.Router) socket.Router {
    socketRouter.MapHub("/ws/post", &hubs.PostHub{}, middleware.JWTMiddleware)
    return socketRouter
}
```


## Authenticated user

The client has the same `Auth` as a request, with the user a middleware such as `JWTMiddleware` found:

```go
func (post *PostHub) handleNewMessage(parameters []string, client *socket.Client) error {
    userID, err := client.Auth.ID() // int64, and an error when nobody is logged in
    if err != nil {
        return err
    }
    // Use userID...
    return nil
}
```

`client.Auth.UserIdAsString()` gives the id as text, and `""` when nobody is logged in.


## Storing clients

### Hub storage

Add a client to the hub to be able to reach its user later:

```go
func (message *MessageHub) RegisterRoutes() {
    message.On("RegisterUser", message.RegisterUser)
}

func (message *MessageHub) RegisterUser(contents []string, client *socket.Client) error {
    if _, err := client.Auth.ID(); err != nil {
        return err // not logged in
    }
    message.AddClient(client)
    return nil
}
```

The hub keeps every open connection of a user, one for each tab or device. It removes a connection by itself when it closes, so `CancelConnection` doesn't have to.

- `AddClient(client)` - Add the connection under its user's id
- `SendToUser(userID, command, contents...)` - Send to all the user's connections. Returns false when none of them got it, for example because the user is offline
- `ClientsFor(userID)` - The user's open connections
- `IsOnline(userID)` - Whether the user has at least one

The user's id is text here, as `client.Auth.UserIdAsString()` returns it.

### Rooms

Going supports rooms for grouping clients:

```go
func (message *MessageHub) JoinRoom(contents []string, client *socket.Client) error {
    // Finds the room with this ID, or creates it
    room := message.Rooms.CreateRoomWithCustomUUID("messageRoom", "custom-id-123")

    // Or create a room with a random UUID
    // room := message.Rooms.CreateRoom("messageRoom")

    return message.Rooms.AddClientToRoom(client, room.ID)
}
```

Check that the user may join before you add the client. A client is taken out of its rooms when its connection closes.

Room operations:
- `CreateRoom(name)` - Create a room with a random UUID
- `CreateRoomWithCustomUUID(name, uuid)` - Find the room with a specific ID, or create it
- `Getroom(roomId)` - Get a room by ID, or `nil` when there is none
- `AddClientToRoom(client, roomId)` - Add a client to a room
- `RemoveClientFromRoom(client, room)` - Remove a client from a room
- `RemoveClientFromRooms(client)` - Remove a client from all rooms


## Receiving messages

The first parameter is an array of strings containing all inputs the user sent. **Always check if the array is nil:**

```go
func (post *PostHub) handleNewMessage(parameters []string, client *socket.Client) error {
    if len(parameters) == 0 {
        return nil
    }
    input := parameters[0]
    fmt.Println("Input from user:", input)
    return nil
}
```


## Errors and panics

Return an error from a handler when something goes wrong. It is [logged](logging.md) as `websocket handler failed`, with the hub, the event and the client's id (from v0.1.24):

| What happened | Level |
|---|---|
| The handler returned an error | error |
| The hub has no handler for the event | warn |
| The client had already left when the handler answered | info |

- **The browser isn't told.** Send a message yourself if the page should show that it failed.
- **The connection stays open**, also after a panic, and the client stays in its rooms.
- **A panic** in a handler, in `AppReceiver` or in `CancelConnection` is logged with its stack trace, and the other clients still get their messages. Before v0.1.24 it stopped the whole app.
- **Unlock with `defer`.** After a panic, a lock taken without it stays locked.
- **What a client sent is never logged**, but the text of your error is. Keep secret values out of it.


## Sending messages

### From hub to client

Send a message to a specific client:

```go
func (messagehub *MessageHub) SendMessage(contents []string, client *socket.Client) error {
    return client.SendMessage("newMessage", "Hello from the server")
}
```

### To all clients in a room

```go
func (message *MessageHub) TellRoom(contents []string, client *socket.Client) error {
    room := message.Rooms.Getroom("custom-id-123")
    if room == nil {
        return errors.New("there is no such room")
    }
    room.SendMessage("newUser", client.GetId())
    return nil
}
```

`room.GetClients()` returns the clients in the room. Use it instead of `room.Clients`, which other connections change at the same time.

### To specific users

Send to the users by their id. They must have been added with `AddClient`, see [Hub storage](#hub-storage):

```go
func (messagehub *MessageHub) SendToChat(contents []string, client *socket.Client) error {
    if len(contents) == 0 {
        return nil
    }
    chat := db.Chat{}.DB(context.Background()).Where("id", contents[0]).With("Users").First()
    if chat.IsEmpty() {
        return errors.New("there is no such chat")
    }
    for _, member := range chat.Users().Items() {
        messagehub.SendToUser(fmt.Sprint(member.Id), "newMessage", "Hello")
    }
    return nil
}
```

The browser chose the id, so check that the user belongs to the chat.

### From controller to hub

Send a message from a controller to a hub using the channels package:

```go
package controller

import "github.com/nicklasjeppesen/going_internal/super/channels"

var websocketChannel = channels.WebSocketMessageProvider{}

type PostController struct {
    ControllerBase
}

func (c *PostController) SocketPost() Result {
    // send a message to the hub that handles this URL
    websocketChannel.SendMessageToSocket(channels.Socket{
        URL:     "/ws/post",
        Message: "newPost",
        Data: map[string]any{
            "userID": "7",
            "title":  "Hello",
        },
    })
    return Response.Print("Just sent a message to the socket")
}
```

This triggers the `AppReceiver` method in your hub that handles the `/ws/post` URL.


## App-to-socket messaging

The `channels` package provides a bridge between application code (controllers, jobs, listeners) and WebSocket hubs. `SendMessageToSocket` on a `channels.WebSocketMessageProvider` sends the message through an internal channel to the `AppReceiver` method of the hub with that URL. A [job](jobs.md#websocket-integration) has the method itself: `job.SendMessageToSocket(…)`.

```go
func (post *PostHub) AppReceiver(message channels.Socket) {
    // message.URL contains the target URL
    // message.Message contains the action name
    // message.Data contains the payload

    userID, _ := message.Data["userID"].(string)
    post.SendToUser(userID, message.Message, message.Data["title"])
}
```

To reach everyone who looks at the same thing, put them in a [room](#rooms) and send to the room.

This is useful for sending real-time notifications from background jobs or controllers to connected WebSocket clients.


## Frontend

Going includes a JavaScript WebSocket client. Include it in your page:

```html
<script>
const socket = new GOSocket("wss://" + document.location.host + "/ws/post")

socket.onOpen(() => {
    console.log("WebSocket connection opened");
    socket.invoke("RegisterUser");
})

socket.onClose(() => {
    console.log("WebSocket connection closed");
})

socket.on("sendMessage", function(message) {
    console.log("Message from server:", message)
})

socket.on("newNotification", function(data) {
    console.log("Notification:", data)
})

socket.start()

// Send a message to the server
function callServer() {
    socket.invoke("sendMessage", "input from browser")
}
</script>
```

`wss://` is for a page on HTTPS, which is what a Going app uses. The browser refuses `ws://` there.

### JavaScript API

- `new GOSocket(url)` - Create a new WebSocket connection
- `socket.start()` - Open the connection
- `socket.onOpen(callback)` - Called when connection opens
- `socket.onClose(callback)` - Called when connection closes
- `socket.on(event, callback)` - Listen for server events
- `socket.invoke(action, ...args)` - Send a message to the server
