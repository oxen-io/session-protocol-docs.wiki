**TODO: Update for the removal of friend requests and multi device**

This document outlines the device linking and unlinking flows.

# Linking

1. The device linking view is opened on the master device (found in the settings), prompting the app to start listening for device linking requests.
2. The device linking view is opened on the slave device (on the landing screen, i.e. before signup), prompting the app to create a temporary public key, send a [device link request](https://github.com/loki-project/session-protocol-docs/wiki/Message-Types), and start polling for messages.

...the device link request is sent from the slave device to the master device...

3. After receiving the device link request, the user authorizes on the master device.
    - The master device stops listening for device link requests.
    - The master device signs the device link with their authorization.
    - The master device attempts to upload the device link to the file server.
        - If this failed, stop and ask the user to check their internet connection.
    - The master device attempts to send the authorized device link to the slave device.
        - If this failed, attempt to remove the device link again from the file server, stop and ask the user to check their internet connection.
    - The master device attempts to sync all closed groups and open groups to the slave device, and only after it has attempted the closed groups sync does it sync the master device's contacts (this is so that we avoid AFRs as much as possible).
4. Upon receiving the device link authorization, the slave device also attempts to upload the device link to the file server (it's acceptable if this fails).

**Notes:**
* If the slave device cancels during the device linking process, it must remove the temporary public key it created.

# Unlinking

Unlinking can essentially happen in two ways: either the master device unlinks the slave device or the slave device simply deletes all its data. We'll just discuss the first case here as the second is trivial.

In the app settings, a master device can unlink a slave device. The flow for this is:

* The master device attempts to remove the device link on the file server.
    - If this failed, stop and ask the user to check their internet connection.
* The master device sends an [unlink device message](https://github.com/loki-project/session-protocol-docs/wiki/Message-Types) to the slave device.
* Regardless of whether this succeeds or fails, delete all sessions with the slave device.

TODO: We should probably check that sending the unlink device message was actually successful.

* Upon receiving the unlink device message, the slave device checks that it was sent by the master device. 
* It then checks that it has the device link in question in its database.
* It then gets the device links for itself from the file server, and checks that the device link in question IS there.

Note that the device link as seen from the master device's perspective has been deleted at this point, but the device link as seen from the slave perspective hasn't (yes, there are two copies of essentially the same device link).

* The slave device attempts to remove its own device link from the file server (it's acceptable if this fails).
* It then deletes all its local data and resets the app.