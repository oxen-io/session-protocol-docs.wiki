### Overview

Medium-size groups use a separate identity on the network for each group. Every message is sent to the swarm of that identity. This means that every group participant now needs to listen for messages with that identity as destination (in addition to the participants' primary identity).

Each message is encrypted once, so the same ciphertext is shared between members. Each member keeps track of every other member's (as well as their own) "Sender Key" used for encrypting/decrypting messages coming from that member. Sender keys are ratcheted on every message providing *forward secrecy* akin to Signal's protocol. The main difference is the lack of *self-healing* property since the additional DH steps from Signal's protocol are impractical for groups.

### Group Creation

The group's creator (*Alice*) generates an *x25519* keypair, the public component of which becomes the new group's identifier (`groupId`). All regular text messages in that group will be sent with `groupId` as the destination to its corresponding swarm. Every member of the group will generate a unique *senderKey* (e.g. using `libsignal.crypto.getRandomBytes(32)`). Alice generates this key at the time of group creation, while other members generate it as soon as they receive a `MediumGroupUpdate` message for the first time.

### Message Sending

Alice steps the ratchet once using her *Sender Key* as `chainKey` used to generate the next chain key and a message key using HKDF (the `chainKey` is used as the key in a keyed hash function with `[1]` or `[2]` as single byte data buffers):
```
messageKey = HMAC-SHA-256(chainKey, [1])
chainKey = HMAC-SHA-256(chainKey, [2])
```

Each such step increments the message count `keyIdx` (starts at `0`), which is sent alongside ciphertext so that the recipients can handle out-of-order or missing messages.
The plaintext is then encrypted with `messageKey` we derived in the previous step using `AES-GCM`.

```
const ciphertext = await libloki.crypto.EncryptGCM(messageKey, plaintext);
```

Each access to the same ratchet (corresponding to the same `groupId`/`senderIdentity` pair) must be serialised to avoid data races (could result in the same key being reused for multiple messages).


### Sender Keys and Multidevice

