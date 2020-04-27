⚠️ This is a bad approach and we should come up with a better way of solving the underlying issue. ⚠️

The "Please accept to enable messages to be synced across devices" message that sometimes comes up in the app is an auto-generated friend request (AFR) used for multi device purposes. This document outlines when this AFR is supposed to be sent and why.

**Scenario 1:**

Let's say Alice and Bob have an ongoing conversation. Alice now links a device. Let's call Alice's master device A1 and her slave device A2, and let's call Bob's device B. When Alice links A2 to A1, A2 needs to somehow establish a session with B (it already established a session with A1 when the devices were linked (TODO: link to docs on this topic)). How does it do this?

As part of the linking process, A2 should've received a contact sync from A1. Upon receiving this contact sync, A2 should send out AFRs to the subset of the contacts it received from A1 for which it doesn't yet have a session (in theory this should be all of them). In the scenario outlined above, this subset should include B. Upon receiving A2's AFR, B should realize that A2 is linked to A1 and [therefore auto-accept it](https://github.com/loki-project/session-protocol-docs/wiki/Friend-Requests).

Ideally the AFR shouldn't appear to B at all in this case. It's auto-accepted anyway and it's very confusing to the user when it shows up.

**Scenario 2:**

Alice hasn't ever messaged Bob. Now she links a device and starts chatting to Bob from either her master device or her slave device. Bob receives the friend request, checks the file server for device links belonging to Alice, and realizes that Alice has 2 devices. He always puts the received friend request in a thread associated with Alice's master device's public key. When he accepts the friend request, that message is sent to both of Alice's devices. The device that actually sent the friend request will interpret this as a friend request accepted message. The other device will ignore it as per the [Friend Request protocol](https://github.com/loki-project/session-protocol-docs/wiki/Friend-Requests). If the device that just ignored Bob's friend request accepted message now send a message to Bob, that will create a friend request that Bob will auto-accept. If, on the other hand, Bob sends another message before this happens, that message will also be ignored.

**Scenario 3:**

Alice's master device (A1) and slave device (A2) are linked. A1 has a session with Bob (B), but A2 doesn't. B now tries to send a message to A1. B realizes that A1 linked A2 and sends an AFR to A2 (the message to A1 just gets sent as usual). On A2 the AFR will now come up, and the user will need to manually accept for messages to be synced across their devices. This is the only scenario in which the user should be prompted to accept an AFR.