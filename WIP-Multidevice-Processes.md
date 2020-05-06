Last update Sept 22, 2019

Add Secondary device to any device that’s not a secondary device
* Ensure selected identity device isn’t already a secondary device, it becomes a primary device
* Primary device stops ignoring pairing requests
* Secondary device with no identity, selects registration as secondary device
   * A new identity is created
   * User enters primary key where a pairing request is sent to the primary device
* Primary device on receiving a pair request
   * Prompts user for acceptance
   * If accepted
      * primary devices signs a grant authorization and sends it to the secondary device over DM.
      * A relationship is made between primary/secondary device like a friend request/contact accept but doesn’t use the normal loki friend system
      * We send nickname, contact list, etc? To the secondary device
      * We update the public device map the file server on the primary pub key user object to include the new secondary device
* Secondary device sign the initial signature again and sends it back to the primary device
   * Secondary device updates it’s secondary pub key user object on the file server to show it’s a slave of a primary device
   * The registration is now done.
   * Secondary device official sets something to accept it’s fate
* Begin contact/conversation syncing
   * Primary device sends a list of contacts to the Secondary device
   * Secondary device sends "automatic FRs" to all currently known contacts
      * It doesn't matter that contact have multiple devices, if we add their primary, they will sync to their secondary
   * Secondary device sends a session request to all closed group primary contact is in

[Unpair secondary device from primary device](https://github.com/loki-project/session-protocol-docs/wiki/Device-Linking-&-Unlinking)
* Primary device signs the pairing signature and sends it ?
* If this is the last secondary device on primary, de-escalate primary to normal device


Any type of device receiving a message:
* Make sure we have the latest device map from file server
* Receiving messages is from multi-device?
   * Sender pubkey is currently a friend?
      * Is there a pending friend request?
      * If not already a friend then is sender pubkey is also mapped to someone that is a friend?


[Any type of device sending a message](https://github.com/loki-project/session-protocol-docs/wiki/Multi-Device-Message-Sending):

1. Update the device links for the recipient if needed (i.e. if they're considered out of date).
2. For each destination (master and slave), do the following:

* Determine if an [auto-generated friend request](https://github.com/loki-project/session-protocol-docs/wiki/Auto-Generated-Friend-Requests) should be sent. An AFR should be sent if the friend request for the given destination (i.e. the given device) isn't `FRIENDS` AND the message being sent isn't already a friend request AND the message being sent isn't a transient message (a.k.a. a background/invisible/ephemeral message).
* If yes, send the AFR to the given destination. If no, just send the given message normally.

3. Check that all messages have been sent correctly. If any one of them failed, consider the operation a failure and either retry automatically or give the user the option to retry. Sending the same message multiple times isn't a problem, because the receiving pipeline filters out duplicate messages.
