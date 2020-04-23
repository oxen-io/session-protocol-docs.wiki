With a proposal to increase TTL of messages on storage servers to 1 week, we can also safely use a more decentralised approach with multi-device.

This proposal will outline a strategy that can be implemented along with any pros, cons and edge cases that will need to be taken into consideration over our current implementation.

# Current Implementation

The current multi-device solution uses the loki file server to store device mappings so that anyone with your session id can view and communicate with all of your devices. This is not ideal as it means that we essentially have a central server in a decentralised environment. If for some reason there is a problem on the server or it goes down, multi-device will be very unreliable or it may stop working all together. 

It also currently complicates the code as you essentially have to fetch the device mappings every-time you send or receive a message to ensure that you have the correct mappings. This is not ideal as it means there are always network calls going to the file server. To alleviate this, we use a local cache which updates every X minutes to throttle the calls.

![current-implementation](https://user-images.githubusercontent.com/4365065/80046263-7b8c7500-854d-11ea-9e4c-f9a38420dda7.png)

# New Proposal

This new method involves sending a `Devices` message which basically contains an array of device mappings to the other user. This message is sent if the following occurs:
- User establishes new session with another
    - New friend
    - Session reset
    - Group session request
- User added or removed a device
- `X` amount of days have passed before previous message, where `X` <= Max TTL

The last 2 cases send a message to all the friends of the current user.

Upon receiving a `Devices` message, all a user has to do is verify the mappings and store them in the database. Any subsequent message send/receive can then use this local copy until another `Devices` message is received.

If a user stays offline for more than `X` days, the other user will still have a local copy until they send a new updated mapping over and thus still ensure messages get sent correctly.

## Establishing sessions
![mermaid-diagram-20200423111920](https://user-images.githubusercontent.com/4365065/80048714-4a637300-8554-11ea-9a27-b551a47dbd0c.png)

## Adding or removing devices
![mermaid-diagram-20200423111920](https://user-images.githubusercontent.com/4365065/80049007-28b6bb80-8555-11ea-8ded-4cc3145a2e7f.png)

## X Days have passed
![mermaid-diagram-20200423112849](https://user-images.githubusercontent.com/4365065/80049207-9cf15f00-8555-11ea-99fa-191e1186f2ce.png)

# Drawbacks

## Too many messages

This is one of the biggest drawbacks to the strategy above. There are a lot of `Devices` messages being sent back and forth. There are a few ways we can mitigate this problem:
1. Send the devices in the background messages that gets sent after adopting a new session
    - This would mean that the TTL for messages and `Devices` message has to match.
2. When sending a `Devices` message, store the timestamp for when it was sent and only re-send the devices after X days have passed from the stored timestamp.

These messages also need to be sent to every friend you have. This will be doubled if you link a new device as the new device will also share its own devices when a new session has been established.

We can make it so we only send `Devices` messages if:
- We are adding or removing a device
- If we have linked devices

This should cut down the messages if you don't use multi-device at all.

## Edge cases

There are also a few edge cases that we need to handle.

### Alice and Bob stay offline enough to miss the device messages
The setup for this edge case is as following:
- Alice and Bob are friends
- Bob is offline
- Alice adds a device and sends Bob a `Devices` message with a TTL of 3 days
- Alice goes offline

[4 days pass]

- Bob comes online

In this situation, Alice can't send any new `Devices` message as they haven't been online after sending out the initial message. Meanwhile Bob came online but missed the message because it had expired on the storage server.
Bob now thinks that Alice doesn't have any other devices, when in fact Alice does have one.

#### Possible solution

This can be resolved by increasing the TTL of the `Devices` message further but this would also mean we have multiple `Devices` messages living in a swarm which are redundant as newer `Devices` messages are the ones that we would use.


### Device de-sync
The setup for this edge case is as following:
- Alice has 2 devices `A` and `A1`
- Bob has 1 device `B`
- `A` and `A1` send their device mappings to `B` with TTL of 3 days
- `A1` goes offline for 4 days
- `A` unlinks `A1` and sends a new mapping to `B`
- `A1` comes online
- `A1` sees it hasn't sent a message to `B` in 3 days
- `A1` sends `Devices` message to `B`

In this situation `B` has out of sync states. In its database it says that `A` has no devices, but it received a message from `A1` which says that it is linked to `A`. Which message should `B` believe?

#### Possible solution
When `B` receives a mapping, it will consult its local database first. If the device mapping is from a slave device then it will check to see if the mapping is present on the master device. If it is then we know the device mapping is valid. If it isn't present then we can discard it.

This solution has its own drawback.
- `B` is not friends with `A` or `A1`
- `A1` becomes friends with `B` and sends them their device mappings
- `B` sees that `A1` is a slave device so it consults its local database and sees that it doesn't have mappings for `A`
- `B` discards the mapping

This can maybe be solved by checking if `B` is friends with `A` and only discarding it if it is, though there probably is another down side to this method too.

### Open groups

Currently open groups use the mappings on the file server to map messages from a slave device to a master device. Making it decentralised will break this.

#### Possible solution
Alice generates a unique identifier and links it with her open group account. Each device she owns will use this identifier when sending messages and so the open group server can map it to the correct user and return the message with the correct user profile.

