This document will outline the message sending refactor on Desktop which should make the code much simpler and more robust. The changes below are also made with the proposal to split sessions from friend requests in mind.

# Outgoing Messages

Currently we build messages manually and sometimes messages also get converted into other messages which make it harder to test and debug. We should adopt a system where messages are hardcoded and thus we can know from a glance what message is being sent exactly without having to worry about what other things the message needs.

The diagram below outlines how we can use OOP to construct immutable messages. Messages should be able to construct by themselves without having a dependency other things.

This also means that the old way of adding attachments will need to be replaced. Messages need to be given their attachment pointers, so it's up to the code making the message to upload attachments and give the pointer to the message.

With the structure below, it will make it easy to create new messages if needed.

![message_sender-Messages](https://user-images.githubusercontent.com/4365065/82003016-a7110400-96a2-11ea-8fae-268c0a9666ed.jpg)

# Message Sending

Message sending will be completely replaced from Signals implementation. The design goal was to split the responsibility of the message sender where possible while also adding in the proposal to have a message sending queue. This queue allows us to save pending messages offline and try to ensure messages get send to the user once a session is established.


![message_sender-MessageSender](https://user-images.githubusercontent.com/4365065/82003106-dde71a00-96a2-11ea-9338-16d83f7aaca5.png)
