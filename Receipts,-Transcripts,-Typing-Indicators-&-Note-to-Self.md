**TODO: Update for the removal of friend requests and multi device**

Signal sends various types of receipts and transcripts, along with typing indicators. This document outlines how we modified the behavior of these and why.

**Receipts:**

We only send receipts (of any kind) if we're friends with the other user and the thread in question isn't a group thread. The reason is that a receipt that is sent before two users are friends could be interpreted as a friend request accepted message.

**Typing indicators:**

The behavior for typing indicators is identical for the same reason.

**Transcripts:**

Signal sends a transcript if recipient updates are enabled and if the message transcript hasn't been synced yet. We follow this logic and also add the condition that the thread in question isn't an **open** group.

**Note to Self:**

This works basically the same as how Signal does it, which is as follows:

* Just send a sync message with a delivery receipt if a message is considered a note to self
* Don't mark note to self messages as read (or sent) until the sync transcript is sent

We modified this slightly as follows:

* Take into account multi device when determining if a message is a note to self
* Take into account multi device when sending the sync message (but exclude the current device)
* Ignore note to self logic for device link messages