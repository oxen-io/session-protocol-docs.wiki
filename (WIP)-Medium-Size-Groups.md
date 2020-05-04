### Overview

Medium-size groups use a separate identity on the network for each group. Every message is sent to the swarm of that identity. This means that every group participant now needs to listen for messages with that identity as destination (in addition to the participants' primary identity).

Each message is encrypted once, so the same ciphertext is shared between members. Each member keeps track of every other member's (as well as their own) "Sender Key" used for encrypting/decrypting messages coming from that member. Sender keys are ratcheted on every message providing *forward secrecy* akin to Signal's protocol. The main difference is the lack of *self-healing* property since the additional DH steps from Signal's protocol are impractical for groups.

### Group Creation

The group's creator (*Alice*) generates an *x25519* keypair, the public component of which becomes the new group's identifier (`groupId`). All regular text messages in that group will be sent with `groupId` as the destination to its corresponding swarm. Every member of the group will generate a unique *senderKey* (e.g. using `libsignal.crypto.getRandomBytes(32)`). Alice generates this key at the time of group creation, while other members generate it as soon as they receive a `MediumGroupUpdate` message for the first time.

### Sender Keys and Multidevice

