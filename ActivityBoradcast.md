# Initiate with a client sending ACTIVITY_MESSAGE

## onReceiveActivityMessage()
only one server directly connects with client who sends ACTIVITY_MESSAGE will call this function
1. Transform ACTIVITY_MESSAGE to ACTIVITY_BROADCAST
2. Send ACTIVITY_BROADCAST to all directly connected servers except who send ACTIVITY_BROADCAST to this server
3. Send ACTIVITY_BROADCAST to all directly connected clients (use Message queue)

## onReceiveActivityBroadcast()
In most case, server will receive ACTIVITY_BROADCAST from other servers. NEVER from a client.
1. Send ACTIVITY_BROADCAST to all directly connected servers except who send ACTIVITY_BROADCAST to this server
2. Send ACTIVITY_BROADCAST to all directly connected clients (use Message queue)