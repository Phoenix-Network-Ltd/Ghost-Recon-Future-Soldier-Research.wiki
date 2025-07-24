# UbiNewsProtocol

| Method ID | Method Name |
|-----------|-------------|
| 1 | [GetChannel](#1-getchannel) |
| 2 | [GetNewsHeaders](#2-getnewsheaders) |
| 3 | [GetNewsMessages](#3-getnewsmessages) |

# (1) GetChannel

## Request
This method does not take any parameters.

## Response

| Type | Name |
|------|------|
| NewsChannel | newsChannel |

# (2) GetNewsHeaders

## Request

| Type | Name |
|------|------|
| ResultRange | range |

## Response

| Type | Name |
|------|------|
| qlist\<NewsHeader\> | newsHeaders |

# (3) GetNewsMessages

## Request

| Type | Name |
|------|------|
| ResultRange | range |

## Response

| Type | Name |
|------|------|
| qlist\<NewsMessage\> | newsMessages |