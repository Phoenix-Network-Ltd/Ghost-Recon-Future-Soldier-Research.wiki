# FriendMessagesExtensionServiceProtocol

| Method ID | Method Name |
|-----------|-------------|
| 1 | [SendFriendInvitationMessage](#1-sendfriendinvitationmessage) |
| 2 | [ReceiveFriendInvitationMessages](#2-receivefriendinvitationmessages) |
| 3 | [RemoveFriendInvitationMessage](#3-removefriendinvitationmessage) |

# (1) SendFriendInvitationMessage

## Request

| Type | Name |
|------|------|
| uint32 | receiptPid |
| string | messageBody |

## Response
This method does not return anything.

# (2) ReceiveFriendInvitationMessages

## Request
This method does not take any parameters.

## Response

| Type | Name |
|------|------|
| std_list<FriendInvitationMessage> | messages |

# (3) RemoveFriendInvitationMessage

## Request

| Type | Name |
|------|------|
| uint32 | senderPid |

## Response
This method does not return anything.

# Types

## FriendInvitationMessage ([Structure](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#structure))

| Type | Name |
|------|------|
| uint32 | m_senderPid |
| string | m_message |