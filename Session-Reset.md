# Signal

Since Signal uses a centralized server, resetting a session is easy (the pre keys can just be fetched from the server). The process is as follows:

1. `A` deletes all their sessions and sends an `EndSession` message to `B`
	  - `A` contacts the server and creates a new session
2. `B` gets this message and deletes all sessions it has for `A`

...after some time...

3. `B` sends a message with a newly created session
	  - `B` contacted the server and established this
4. `A` and `B` now have the same session, so they can delete any archived ones

# Loki

Loki doesn't have a centralized server and thus the process outlined above needs to be changed.

We have to introduce a session reset state (let's call it `SessionState`) which can take on the following values:
- `none` - no session reset is in progress
- `initiated` - we've initiated a session reset
- `received` - we've received a session reset from the other user

The new process is as follows:

1. `A` sends an `EndSession` message with an attached `PreKeyBundle` and archives its own session.
	  - `sessionState = initiated`
	  - the session is archived but not deleted, as we could still get a message from `B` using the old session that we'd then still want to be able to decrypt
	  - the user sees `session reset in progress`
2. `B` gets this message, saves the `PreKeyBundle` and archives its own sessions
	  - `sessionState = received`
	  - `B` sends an empty message (a background message), which will trigger a new session to be created
	  - `B` deletes the `PreKeyBundle` once the session has been created
	  - the user sees `session reset in progress`
3. `A` and `B` both follow the routine detailed below when receiving `PreKey` or `CipherText` messages

**Upon receiving a `PreKey` or `CipherText` message:**

  - **store the currently active session as `PS`** (previous session in the context of the logic below)
  - decrypt the message
    - decrypting a message can cause the active session to change
  - if `sessionState == none` then it means that we haven't started a session reset; abort
  - **get the currently active session as `CS`**
  - if `PS` is `null` then we didn't have a session before; abort
  - if `CS != PS` then sessions were changed
    - if `sessionState == received` then it means that the sender used an old session to contact us; we need to wait for them to use the new one
      - archive `CS` and set the session to `PS`
    - if `sessionState == initiated` then it means that the sender acknowledged our session reset and sent a message with a new session
      - delete all sessions except for `CS`
      - `sessionState = none`
      - send an empty message to confirm session adoption
      - the user sees `session reset done`
  - if `CS == PS` then the sessions were the same
    - if `sessionState == received` then it means that the new session we created is the one the sender used for sending the message (we have successfully adopted the new session)
      - delete all sessions except for `PS`
      - `sessionState = none`
      - the user sees `session reset done`