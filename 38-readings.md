There are other things you can do with socket i.o other than make a messaging application.

Websocket is internet communication protocol that provides a full-duplex channel over a single TCP connection

This allows the application to separate the view and controller by events which makes it much more responsive.

socket.io does not jive with a websocket connection because io adds stuff to the web socket objects, so io uses websocket but alters it.

By using a react with a socket.io we can set state to react to an event from socket.io, which will update the viewer whenever an event happens creating a very responsive application that delivers a responsive user experience.

The author recommends learning about the node.js event driven architecture. 