# Signal

Since Signal uses a centralised server, resetting a session is easy as the pre keys can be easily fetched. The process is as follows:

1. `A` deletes all their sessions and sends an `end session` message to `B`
	  - `A` contacts the server and creates a new session
2. `B` gets this message and deletes all sessions

...after some time...

3. `B` sends a message with a newly created session
	  - `B` contacted the server and established this
4. `A` and `B` now have the same session, so they can delete any archived ones

# Loki

Loki doesn't have a centralised server and thus we need to change the process above. 

We have to introduce a session reset state (let's call it `sessionState`) which can take the following states:
- `none` - no session reset is in progress
- `initiated` - we've initiated a session reset
- `received` - we've received a session reset from the other user

The new process is as follows:

1. `A` sends an `end session` message with an attached `PreKeyBundle` and archives its own session.
	  - `sessionState = initiated`
	  - the session is archived and not deleted, as we could still get a message from `B` using the old session that we'd then still want to be able to decrypt
	  - the user sees `session reset in progress`
2. `B` gets this message, saves the `PreKeyBundle` and archives its own sessions
	  - `sessionState = received`
	  - `B` sends an empty message (a background message), which will trigger a new session to be created
	  - `B` deletes the `PreKeyBundle` once the session has been created
	  - the user sees `session reset in progress`
3. `A` and `B` both follow the routine below when receiving messages

**Upon receiving a `PreKey` or `CipherText` message:**
  - **store the current active session as** `PS` (Previous session in the context of the logic below)
  - decrypt the message
    - decrypting a message can cause the active session to change
  - if `sessionState == none` then it means that we haven't started a session reset
    - return early
  - **get the current active session as** `CS`
  - if `PS` is `null` then abort (we didn't have a session before)
  - if `CS != PS` then sessions were changed
    - if `sessionState == received` then it means that the sender used an old session to contact us; we need to wait for them to use the new one
      - archive `CS` and set the session to `PS`
    - if `sessionState == initiated` then it means that the sender acknowledged our session reset and sent a message with a new session
      - delete all session except `CS`
      - `sessionState = none`
      - send an empty message to confirm session adoption
      - the user sees `session reset done`
  - if `CS == PS` then the sessions were the same
    - if `sessionState == received` then it means that the new session we created is the one the sender used for sending the message (we have successfully adopted the new session)
      - delete all sessions except `PS`
      - `sessionState = none`
      - the user sees `session reset done`