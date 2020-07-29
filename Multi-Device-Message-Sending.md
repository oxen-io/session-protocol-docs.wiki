**TODO: Update for the removal of friend requests and multi device**

This document outlines the multi device message sending flow.

1. Update the device links for the recipient if needed (i.e. if they're considered out of date).
2. For each destination (master and slave), do the following:

* Determine if an [auto-generated friend request](https://github.com/loki-project/session-protocol-docs/wiki/Auto-Generated-Friend-Requests) should be sent. An AFR should be sent if the friend status for the given destination (i.e. the given device) isn't `FRIENDS` AND the message being sent isn't already a friend request AND the message being sent isn't a transient message (a.k.a. a background/invisible/ephemeral message).
* If yes, send the AFR to the given destination. If no, just send the given message normally.

3. Check that all messages have been sent correctly. If any one of them failed, consider the operation a failure and either retry automatically or give the user the option to retry. Sending the same message multiple times isn't a problem, because the receiving pipeline filters out duplicate messages.