# SearchFriendsProtocol

| Method ID | Method Name |
|-----------|-------------|
| 1 | [SearchFriends](#1-searchfriends) |

# (1) SearchFriends

## Request

| Type | Name |
|------|------|
| string | partOfName |

## Response

| Type | Name |
|------|------|
| std_list<FoundFriend> | foundList |

# Types

## FoundFriend ([Structure](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#structure))

| Type | Name |
|------|------|
| uint32 | m_pid |
| string | m_strName |