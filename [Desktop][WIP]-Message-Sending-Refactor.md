This document will outline the message sending refactor on Desktop which should make the code much simpler and more robust. The changes below are also made with the proposal to split sessions from friend requests in mind.

# Outgoing Messages

Currently we build messages manually and sometimes messages also get converted into other messages which make it harder to test and debug. We should adopt a system where messages are hardcoded and thus we can know from a glance what message is being sent exactly without having to worry about what other things the message needs.

The diagram below outlines how we can use OOP to construct immutable messages. Messages should be able to construct by themselves without having a dependency other things.

This also means that the old way of adding attachments will need to be replaced. Messages need to be given their attachment pointers, so it's up to the code making the message to upload attachments and give the pointer to the message.

With the structure below, it will make it easy to create new messages if needed.

![message_sender-Messages](https://user-images.githubusercontent.com/4365065/82003016-a7110400-96a2-11ea-8fae-268c0a9666ed.jpg)

# Message Sending

Message sending will be completely replaced from Signals implementation. The design goal was to split the responsibility of the message sender where possible while also adding in the proposal to have a message sending queue. This queue allows us to save pending messages offline and try to ensure messages get send to the user once a session is established.

![message_sender-MessageSender](https://user-images.githubusercontent.com/4365065/82004987-8f884a00-96a7-11ea-8c48-ae543b3103be.png)

## Message Queue
The message queue is responsible for sending messages in an orderly fashion. If messages require a session, it ensures that a session is established before processing and sending the message. In the cases where session is not required (Medium group messages), it can process the messages straight away. 

It is also responsible for queueing messages for multi device and creating sync messages.

It relies upon `PendingMessageCache` to cache messages in the case where we are waiting for a session to be established.

### Promises

One major change is that a promise will not be returned. Instead events will be fired when messages have been sent or failed to send. If the promise functionality is needed then it can be simply done by using the message's `identifier` as follows:
```
message = SomeOutgoingContentMessage()
sendPromise = new Promise(resolve, reject) {
    MessageQueue.onSuccess { (data)
        if data.identifier == message.identifier
            resolve()
    }
    MessageQueue.onFailure { (data, error)
        if data.identifier == message.identifier
            reject(error)
    }
    MessageQueue.send(device, message)
}
await sendPromise
 
```

### Pseudo Code

#### sendUsingMultiDevice(user, message)

```
if message is a Sync Message
    sendSyncMessage(message)
    return 

devices = getLinkedDevices(user)
if SyncMessage.canSync(message) // Done this way because Sync message can only take in specific messages
    remove our devices from `devices`
    sendSyncMessage(message)
    
for each device
    queue(device, message)        
```

#### send(device, message)
```
if message is a Sync Message
    sendSyncMessage(message)
    return 

if message is Session Request
    SessionManager.sendSessionRequest(device, message)
    return

if SyncMessage.canSync(message)
    sendSyncMessage(message)
    // If we sent a sync message to our device then don't queue it up
    if `device` is our device
        return

queue(device, message)
```

#### sendSyncMessage(message)
```
if message is not SyncMessage and !SyncMessage.canSync(message)
    return

for each of our device excluding current device:
    syncMessage = SyncMessage.from(message) // A sync message from a sync message is itself
    queue(device, syncMessage)
```

#### queue(device, message)
```
if message is Session Request
    SessionManager.sendSessionRequest(device, message)
    return

PendingMessageCache.addPendingMessage(device, message)
processPending(device)
```

#### processPending(device)
```
messages = PendingMessageCache.getPendingMessages(device)
for each message:
    if SessionManager.hasSession()
        promise = addToQueue(device, MessageSender.send(message))
        promise.then().catch() // Add or remove from pending message cache on success and failure
    else
        SessionManager.sendSessionRequestIfNeeded()
        return // Don't process any more messages
```

# PendingMessageCache

This is an abstraction for storing pending messages. Ideally we want to store pending messages in the database so that on next launch we can re-send the pending messages, but we don't want to constantly fetch pending messages from the database. Thus we have an intermediary cache which will store pending messages in memory and sync its state with the database on modification (add or remove).

# Session Manager

This class as it is named handles all the session related stuff. Ideally we want to call this directly when we want to send a session request but there could be cases where it's forgotten and the message queue is used instead. To fix that we handle those specific cases in the message queue and forward them to this manager.

This will also be used in the receiving pipeline.
