# GR5AwardProtocol

| Method ID | Method Name |
|-----------|-------------|
| 1 | [GetGrantedAwardsCount](#1-getgrantedawardscount) |
| 2 | [GetGrantedAwards](#2-getgrantedawards) |
| 3 | [GrantAwards](#3-grantawards) |
| 4 | [Unknown](#4-unknown) |
| 5 | [Unknown](#5-unknown) |
| 6 | [Unknown](#6-unknown) |
| 7 | [Unknown](#7-unknown) |
| 8 | [Unknown](#8-unknown) |

# (1) GetGrantedAwardsCount

## Request
| Type | Name |
|------|------|
| uint32 | unkUint |

## Response
| Type | Name |
|------|------|
| uint32 | awardsCount |

# (2) GetGrantedAwards

## Request
| Type | Name |
|------|------|
| uint32 | unkUint |
| [ResultRange](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#resultrange-structure) | range |

## Response
| Type | Name |
|------|------|
| List\<[GR5_Award](#gr5_award-structure)\>| awards |

# (3) GrantAwards

## Request
| Type | Name |
|------|------|
| List\<uint32\>| awardIds |

## Response
This method does not return anything.

# (4) Unknown

## Request
| Type | Name |
|------|------|
| List\<uint32\>| unkUints |

## Response
| Type | Name |
|------|------|
| uint32| unkUint |

# (5) Unknown

## Request
| Type | Name |
|------|------|
| List\<uint32\>| unkUints |
| [ResultRange](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#resultrange-structure) | range |

## Response
| Type | Name |
|------|------|
| List\<uint32\>| unkUints |

# (6) Unknown

## Request
| Type | Name |
|------|------|
| List\<uint32\>| unkUints |

## Response
| Type | Name |
|------|------|
| List\<[UnkAwardType1](#unkawardtype1-structure)\>| unkList |

# (7) Unknown

## Request
This method does not take any parameters.

## Response
| Type | Name |
|------|------|
| uint32| unkUint |

# (8) Unknown

## Request
| Type | Name |
|------|------|
| [ResultRange](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#resultrange-structure) | range |

## Response
| Type | Name |
|------|------|
| List\<[UnkAwardType2](#unkawardtype2-structure)\>| unkList |

# Types

## GR5_Award ([Structure](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#structure))

| Type | Name |
|------|------|
| uint32 | unkUint1 |
| uint32 | unkUint2 |

## UnkAwardType1 ([Structure](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#structure))

| Type | Name |
|------|------|
| uint32 | unkUint1 |
| [String](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#string) | unkString1 |
| [qBuffer](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#qbuffer) | buffer |
| [String](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#string) | unkString2 |
| [String](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#string) | unkString3 |
| [UnkAwardType2](#unkawardtype2-structure) | obj |

## UnkAwardType2 ([Structure](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#structure))

| Type | Name |
|------|------|
| uint32 | unkUint |
| [String](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#string) | unkString |