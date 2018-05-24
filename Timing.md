# Timing function
To guarantees that an activity message sent by a client reaches all clients that are connected to the network at the time that the message was sent

## Connection class
* Add property: connTime -- recording the time of incoming connection establishment

## ControlHelper 
**broadcastAct**: the processed JsonObject contains info to broadcast
* The time server receive an ACTIVITY_MESSAGE (not ACTIVITY_BROADCAST),a time mill will be created.
* The time mill recording time of the initial broadcast message will be added to **broadcastAct**, passed to other server.
* The time mill property will be removed from **broadcastAct** after broadcast to server as well as before broadcast to client.

**clientBroadcast**: only connections whose connTime no more than time mill (indicates time receiving initial broadcast message) will receive broadcast message.

