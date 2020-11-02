Signal sends various types of receipts and transcripts, along with typing indicators. This document outlines how we modified the behavior of these and why.

**Receipts:**

We only send receipts (of any kind) if the thread in question isn't a group thread.

**Typing indicators:**

The behavior for typing indicators is identical to that of receipts, except that we also wait until at least one visible message has been sent before we start sending typing indicators.

**Transcripts:**

Signal sends a transcript if recipient updates are enabled and if the message transcript hasn't been synced yet. We follow this logic and also add the condition that the thread in question isn't an open group.

**Note to Self:**

This works basically the same as how Signal does it, which is as follows:

* Just send a sync message with a delivery receipt if a message is considered a note to self
* Don't mark note to self messages as read (or sent) until the sync transcript is sent