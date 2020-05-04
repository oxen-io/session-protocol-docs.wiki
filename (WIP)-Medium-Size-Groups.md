### Overview

Medium-size groups use a separate identity on the network for each group. Every message is sent to the swarm of that identity. This means that every group participant now needs to listen for messages with that identity as destination (in addition to the participants' primary identity).

Each message is encrypted once, so the same ciphertext is shared between members. Each member keeps track of every other member's (as well as their own) "Sender Key" used for encrypting/decrypting messages coming from that member. Sender keys are ratcheted on every message providing *forward secrecy* akin to Signal's protocol. The main difference is the lack of *self-healing* property since the additional DH steps from Signal's protocol are impractical for groups.

### Group Creation

The group's creator (*Alice*) generates an *x25519* keypair, the public component of which becomes the new group's identifier (`groupId`). She also generates a unique *senderKey* (e.g. using `libsignal.crypto.getRandomBytes(32)`). *Alice* then creates a `MediumGroupUpdate` message, containing `groupName`, her `senderKey`, `groupMembers` and other optional group info. This message is sent to every group member using established encrypted channels (pairwise Signal sessions).

Group members will receive a `MediumGroupUpdate` message, record Alice's `senderKey` and generate their own sender keys, which they then share with other members using pairwise Signal sessions. If a pairwise session does not yet exist, it will be first requested with a `SessionRequest` message that member of the same group automatically accept.

Once all members have each others sender keys, they can start exchanging messages.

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

Finally, `ciphertext` and `keyIdx` are wrapped in a MediumGroupCiphertext and sent to the swarm for `groupId`.

### Message Receiving

Members of a group listen to messages to `groupId` and attribute such messages to the corresponding conversation. Say of `Bob` is a member and receives a group message.
Once *Bob* knows the sender of the message, he looks up the corresponding sender key using (`groupId`, `senderIdentity`).
Along with the key, *Bob* obtains:
- `messageKeys` -- a map of unused message keys for decrypting out-of-order messages;
- `curKeyIdx` -- the index of the current chain key.

Normally, if messages arrive in the right order, `keyIdx = curKeyIdx + 1`, so *Bob* would step the ratchet once obtaining current `messageKey` which could be used to decrypt the incoming message. However, if `keyIdx > curKeyIdx + 1`, the ratchet steps `keyIdx - curKeyIdx` until current `messageKey` is derived. Message keys that cannot be immediatly used are saved to the database into `messageKeys`. Finally, if `keyIdx <= curKeyIdx`, *Bob* should be able to find the right key previously derived in `messageKeys`.



### Sender Keys and Multidevice

