With a proposal to increase TTL of messages on storage servers to 1 week, we can also safely use a more decentralised approach with multi-device.

This proposal will outline a strategy that can be implemented along with any pros, cons and edge cases that will need to be taken into consideration over our current implementation.

## Current Implementation

The current multi-device solution uses the loki file server to store device mappings so that anyone with your session id can view and communicate with all of your devices. This is not ideal as it means that we essentially have a central server in a decentralised environment. If for some reason there is a problem on the server or it goes down, multi-device will be very unreliable or it may stop working all together. 

It also currently complicates the code as you essentially have to fetch the device mappings every-time you send or receive a message to ensure that you have the correct mappings. This is not ideal as it means there are always network calls going to the file server. To alleviate this, we use a local cache which updates every X minutes to throttle the calls.

![current-implementation](https://user-images.githubusercontent.com/4365065/80046263-7b8c7500-854d-11ea-9e4c-f9a38420dda7.png)

## New Proposal

## Drawbacks

### Edge cases