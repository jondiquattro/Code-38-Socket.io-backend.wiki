in socket i/o you can send and receive data using events.

One way to get an acknowledge of an event is by passing a call back function.

broadcast sends a message to everyone connected except the connection that sent the broadcast.

Socket i/o allows you to namespace your socket (connection) which assigns an endpoint to your socket.

the '/' from your url is the default endpoint

each namespace emits a connection event that receives a socket instance as a parameter

in each namespace you can create a room

once in a room you can transmit to the members by either using the "in" or "to"
