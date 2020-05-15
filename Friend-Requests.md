# What's a Friend Request?

A friend request ("session request" in the UI) is just a regular message, except that it has a [pre key](https://signal.org/docs/specifications/x3dh/#the-x3dh-protocol) attached to it along with the sender's display name (but not her profile picture), and that it's limited to text (i.e. no pictures, audio messages, etc.).

**Why do they have pre keys attached?**

The Signal protocol uses pre keys to establish a secure session. The way Signal does it is like this:

1. Bob publishes his identity key and pre keys to a server.
2. Alice fetches a pre key bundle from the server, and uses it to send an initial message to Bob.
3. Bob receives and processes Alice's initial message.

We don't have a central server, so for us the protocol looks like:

1. Alice generates a pre key bundle for Bob and attaches it to her initial message to Bob.
2. Bob received and processes Alice's initial message.

For a deeper understanding of pre keys and how they're used by the Signal protocol, see [The X3DH Key Agreement Protocol](https://signal.org/docs/specifications/x3dh/).

**Why do they have the sender's display name attached (but not her profile picture)?**

This is just so that we can tell Bob who sent him the friend request. We don't want to attach the profile picture though, because Alice could be a stranger to Bob and we don't want her to be able to send unsolicited content.

**Why just text and no pictures, audio messages, etc.?**

Again, we don't want Alice to be able to send Bob unsolicited content. Bob needs to confirm that he indeed knows Alice and wants to be friends before we allow anything other than text to be exchanged.

# Friend Request Protocol

The app maintains a friend request status for each user. This is currently being re-worked, so let's wait with updating this section further until the new implementation has been decided.

**State diagram:**

To help visualize how this works, the state diagram for the friend request protocol:

![](https://github.com/loki-project/session-protocol-docs/blob/master/images/friend_request_state_diagram.png)

**Accepting a friend request:**

To accept Alice's friend request Bob sends Alice a "friend request accepted" message (this is just a background message). In sending this message, Bob uses the pre key bundle she sent him earlier to establish a session with Alice. This automatically triggers Bob to send a message back to Alice containing the information needed for her to establish her session with Bob (as per the Signal protocol). After establishing his session with Alice, Bob discards his pre key bundle. When Alice receives Bob's friend request accepted message, she marks Bob as a friend.

**Declining a friend request:**

When the user declines a friend request, the pre key bundle associated with that contact is removed. This is because when we send a message, we check to see if we have a pre key bundle for the contact the message is aimed at. If we do then we start processing it to establish a session. Deleting the pre key bundle ensures that if we send a new message to the other user after having declined their friend request, it restarts the friend request process from scratch.

**Auto-accepting a friend request:**

Alice can auto-accept Bob's friend request if, upon receiving Bob's friend request, she realizes that she in fact already sent Bob a friend request. 

This can happen if Alice sent Bob a friend request, Bob declined, but then Bob changed his mind and sent a friend request to Alice. In this case we want Alice to auto-accept the request and send a friend request accepted message back to Bob. We don't check that sending the friend request accepted message is successful. Even if it fails, Alice's friend request status for Bob will now be `FRIENDS` making it possible for her to send messages to Bob. Next time Bob receives a message, his friend request status for Alice will be updated to `FRIENDS`. If we **do** check for a successful send before updating Alice's friend request status for Bob to `FRIENDS`, we can end up in a deadlock where both users' friend request statuses are `PENDING`.

**Group chats**

Closed groups use [session requests](https://github.com/loki-project/session-protocol-docs/wiki/Message-Types) to establish sessions where needed and should not use the friend request system in any way. Open groups have nothing to do with friend requests either and shouldn't use the friend request system in any way.

**Multi device:**

* The app should auto-accept any friend requests from the user's own linked devices.
* Alice should accept a friend request from one of Bob's linked devices if she's already friends with another one of his linked devices.
* When Alice accepts Bob's friend request, she should accept all outstanding friend requests with Bob's linked devices and try to establish sessions with the subset of Bob's devices that haven't sent a friend request using auto-generated friend requests.
* [The dreaded "Please accept to enable messages to be synced across devices" message](https://github.com/loki-project/session-protocol-docs/wiki/Auto-Generated-Friend-Requests). This is its own can of worms and deserves its own documentation page.
* Upon sending or receiving a friend request accepted message, a device should send a contact sync message to its linked devices.

**Disabling the input bar:**

* As mentioned before friend requests have nothing to do with groups, so if the thread in question is a group thread the input bar should always be enabled (including the attachments button).
* If Alice is friends with **any** of Bob's linked devices, or if the thread in question is a note to self thread, the input bar (including the attachments button) should be enabled and say "Message".
* Otherwise, if **none** of Bob's linked devices' friend request statuses are `PENDING` for Alice (i.e. no friend request has been sent), the input bar should be enabled and say "Message", but the attachments button should be disabled to prevent unsolicited content from being sent.
* Otherwise, if the friend request status is `PENDING` for **any** of the other user's linked devices, the input bar (including the attachments button) should be disabled and say "Pending session request".

**Corner cases and notes:**

* If Alice is already friends with Bob, but then receives a friend request from Bob, she shouldn't update her friend request status for Bob. Otherwise the following situation can occur: Alice and Bob are friends. Bob loses his database and his friend request status is reset to `NONE`. Bob now sends Alice a friend request. Alice's thread's friend request status is changed from `FRIENDS` to `PENDING`. (TODO: add a note about the pre key bundle stuff that happens in the background here)
* It's important that the app ignores friend request from before the user restored from seed (i.e. recovery phrase). Otherwise all sorts of nasty can happen.
* We shouldn't be able to skip from `NONE` to `FRIENDS`, so if a friend request acceptance message comes in and the friend request status for the other user is `NONE`, it should be ignored.
* There should only ever be one outstanding friend request for a user. If a friend request is received while an existing friend request is already outstanding, the old friend request should be removed.
* Friend request status is maintained per device and not per user. Keep this in mind when updating friend request status during message sending and receiving.
* Make sure to roll back the friend request status to what it was before in case of a failed friend request message (not if a friend request accepted message failed).

# Further Reading

* [The Session Whitepaper](https://arxiv.org/pdf/2002.04609.pdf). Particularly sections 4.7 and 4.8.
* [The X3DH Key Agreement Protocol](https://signal.org/docs/specifications/x3dh/)
* [The Double Ratchet Algorithm](https://signal.org/docs/specifications/doubleratchet/)