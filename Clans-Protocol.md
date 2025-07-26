# ClansProtocol

| Method ID | Method Name |
|-----------|-------------|
| 1 | [CreateClan](#1-createclan) |
| 2 | [UpdateClan](#2-updateclan) |
| 3 | [GetClanList](#3-getclanlist) |
| 4 | [DeleteClan](#4-deleteclan) |
| 5 | [InviteToClan](#5-invitetoclan) |
| 6 | [InviteToClanWithName](#6-invitetoclanwithname) |
| 7 | [RemoveClanInvite](#7-removeclaninvite) |
| 8 | [JoinClan](#8-joinclan) |
| 9 | [LeaveClan](#9-leaveclan) |
| 10 | [GetClanInvites](#10-getclaninvites) |
| 11 | [ChangeClanRole](#11-changeclanrole) |
| 12 | [ChangeClanRolePriv](#12-changeclanrolepriv) |
| 13 | [GetCurUserClan](#13-getcuruserclan) |
| 14 | [GetClanMembers](#14-getclanmembers) |
| 15 | [SetClanRoom](#15-setclanroom) |
| 16 | [DownloadClanRoomInfo](#16-downloadclanroominfo) |
| 17 | [JoinClanRoom](#17-joinclanroom) |
| 18 | [SetClanRoomState](#18-setclanroomstate) |
| 19 | [GetClanLeaderboard](#19-getclanleaderboard) |
| 20 | [SetClanProperty](#20-setclanproperty) |
| 21 | [RemoveClanEvent](#21-removeclanevent) |
| 22 | [SetClanEvent](#22-setclanevent) |
| 23 | [GetClanEvents](#23-getclanevents) |
| 24 | [ChangeEventType](#24-changeeventtype) |
| 25 | [SendClanMessage](#25-sendclanmessage) |
| 26 | [GetClanIds](#26-getclanids) |
| 27 | [GetClanTags](#27-getclantags) |
| 28 | [GetClanInvitesWithNames](#28-getclaninviteswithnames) |
| 29 | [Unknown](#29-unknown)|
| 30 | [Unknown](#30-unknown)|
| 31 | [Unknown](#31-unknown)|
| 32 | [Unknown](#32-unknown)|
| 33 | [Unknown](#33-unknown)|

# (1) CreateClan

## Request
| Type | Name |
|------|------|
| string | unkString1 |
| string | unkString2 |
| string | unkString3 |

## Response
| Type | Name |
|------|------|
| uint32 | unkUint1 |
| uint32 | unkUint2 |

# (2) UpdateClan

## Request
| Type | Name |
|------|------|
| string | unkString1 |
| string | unkString2 |
| uint8 | unkByte |

## Response
| Type | Name |
|------|------|
| uint32 | unkUint |

# (3) GetClanList

## Request
| Type | Name |
|------|------|
| List\<uint32\> | clanIds |

## Response
| Type | Name |
|------|------|
| List\<Clan\> | clans |

# (4) DeleteClan

## Request
This method does not take any parameters.

## Response
| Type | Name |
|------|------|
| uint32 | unkUint |

# (5) InviteToClan

## Request
| Type | Name |
|------|------|
| uint32 | unkUint1 |
| uint32 | unkUint2 |

## Response
| Type | Name |
|------|------|
| uint32 | unkUint |

# (6) InviteToClanWithName

## Request
| Type | Name |
|------|------|
| string | unkString |
| uint32 | unkUint |

## Response
| Type | Name |
|------|------|
| uint32 | unkUint |

# (7) RemoveClanInvite

## Request
| Type | Name |
|------|------|
| uint32 | unkUint1 |
| uint32 | unkUint2 |

## Response
| Type | Name |
|------|------|
| uint32 | unkUint |

# (8) JoinClan

## Request
| Type | Name |
|------|------|
| uint32 | unkUint |

## Response
| Type | Name |
|------|------|
| uint32 | unkUint |

# (9) LeaveClan

## Request
| Type | Name |
|------|------|
| uint32 | unkUint |

## Response
| Type | Name |
|------|------|
| uint32 | unkUint |

# (10) GetClanInvites

## Request
| Type | Name |
|------|------|
| uint32 | unkUint |

## Response
| Type | Name |
|------|------|
| List\<[ClanInvite](#claninvite-structure)\> | invites |
| uint32 | unkUint |

# (11) ChangeClanRole

## Request
| Type | Name |
|------|------|
| uint32 | unkUint1 |
| uint32 | unkUint2 |

## Response
| Type | Name |
|------|------|
| uint32 | unkUint |

# (12) ChangeClanRolePriv

## Request
| Type | Name |
|------|------|
| uint32 | unkUint1 |
| uint32 | unkUint2 |

## Response
| Type | Name |
|------|------|
| uint32 | unkUint |

# (13) GetCurUserClan

## Request
This method does not take any parameters.

## Response
| Type | Name |
|------|------|
| uint32 | unkUint |

# (14) GetClanMembers

## Request
| Type | Name |
|------|------|
| uint32 | unkUint |

## Response
| Type | Name |
|------|------|
| List\<[ClanMember](#clanmember-structure)\> | clanMembers |

# (15) SetClanRoom

## Request
| Type | Name |
|------|------|
| uint32 | unkUint |
| string | unkString |
| uint8 | unkByte1 |
| uint8 | unkByte2 |
| uint8 | unkByte3 |

## Response
| Type | Name |
|------|------|
| uint32 | unkUint |

# (16) DownloadClanRoomInfo

## Request
| Type | Name |
|------|------|
| uint8 | unkByte1 |
| uint8 | unkByte2 |

## Response
| Type | Name |
|------|------|
| List\<[ClanRoom](#clanroom-structure)\> | clanRooms |

# (17) JoinClanRoom

## Request
| Type | Name |
|------|------|
| uint8 | unkByte |

## Response
This method does not return anything.

# (18) SetClanRoomState

## Request
| Type | Name |
|------|------|
| uint32 | unkUint |
| uint8 | unkByte1 |
| uint8 | unkByte2 |

## Response
This method does not return anything.

# (19) GetClanLeaderboard

## Request
| Type | Name |
|------|------|
| uint8 | unkByte |
| uint32 | unkUint1 |
| uint32 | unkUint2 |

## Response
| Type | Name |
|------|------|
| List\<[LeaderboardEntry](#leaderboardentry-structure)\> | leaderboard |
| uint32 | unkUint1 |
| uint32 | unkUint2 |

# (20) SetClanProperty

## Request
| Type | Name |
|------|------|
| uint32 | unkUint |
| List\<[ClanProperty](#clanproperty-structure)\> | props |

## Response
This method does not return anything.

# (21) RemoveClanEvent

## Request
| Type | Name |
|------|------|
| uint32 | unkUint |

## Response
| Type | Name |
|------|------|
| uint32 | unkUint |

# (22) SetClanEvent

## Request
| Type | Name |
|------|------|
| [ClanEvent](clanevent-structure) | clanEvent |

## Response
| Type | Name |
|------|------|
| uint32 | unkUint |

# (23) GetClanEvents

## Request
| Type | Name |
|------|------|
| uint32 | unkUint |
| uint8 | unkByte |
| [DateTime](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#datetime) | dateTime1 |
| [DateTime](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#datetime) | dateTime2 |

## Response
| Type | Name |
|------|------|
| List\<[ClanEvent](#clanevent-structure)\> | clanEvents |

# (24) ChangeEventType

## Request
| Type | Name |
|------|------|
| uint32 | unkUint |
| uint8 | unkByte |

## Response
| Type | Name |
|------|------|
| uint32 | unkUint |

# (25) SendClanMessage

## Request
| Type | Name |
|------|------|
| uint8 | unkByte1 |
| uint32 | unkUint1 |
| uint32 | unkUint2 |
| uint8 | unkByte2 |
| uint8 | unkByte3 |
| bool | unkBool |
| uint32 | unkUint3 |
| string | message |

## Response
This method does not return anything.

# (26) GetClanIds

## Request
| Type | Name |
|------|------|
| List\<uint32\> | pids |

## Response
| Type | Name |
|------|------|
| List\<uint32\> | clanIds |

# (27) GetClanTags

## Request
| Type | Name |
|------|------|
| List\<uint32\> | pids |

## Response
| Type | Name |
|------|------|
| List\<string\> | clanTags |

# (28) GetClanInvitesWithNames

## Request
| Type | Name |
|------|------|
| uint32 | unkUint |

## Response
| Type | Name |
|------|------|
| List\<[NamedClanInvite](#namedclaninvite-structure)\> | invites |
| uint32 | unkUint |

# (29) Unknown

## Request
| Type | Name |
|------|------|
| uint32 | unkUint |

## Response
| Type | Name |
|------|------|
| List\<[UnknownClanType ](#unknownclantype-structure)\> | someList |

# (30) Unknown

## Request
| Type | Name |
|------|------|
| uint32 | unkUint |
| string | unkString |

## Response
| Type | Name |
|------|------|
| uint32 | unkUint |

# (31) Unknown

## Request
| Type | Name |
|------|------|
| string | unkString |

## Response
| Type | Name |
|------|------|
| List\<Clan\> | clans |

# (32) Unknown

## Request
| Type | Name |
|------|------|
| uint32 | unkUint |
| uint8 | unkByte |

## Response
| Type | Name |
|------|------|
| uint32 | unkUint |

# (33) Unknown

## Request
| Type | Name |
|------|------|
| string | unkString |

## Response
| Type | Name |
|------|------|
| List\<Clan\> | clans |

# Types

## Clan ([Structure](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#structure))
| Type | Name |
|------|------|
| uint32 | unkUint |
| string | unkString1 |
| string | unkString2 |
| string | unkString3 |
| uint8 | unkByte |
| List\<uint16\> | someShorts |
| List\<uint32\> | someUints |
| string | unkString4 |

## ClanInvite ([Structure](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#structure))
| Type | Name |
|------|------|
| uint32 | unkUint1 |
| uint32 | unkUint2 |
| uint32 | unkUint3 |
| [DateTime](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#datetime) | dateTime |

## ClanMember ([Structure](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#structure))
| Type | Name |
|------|------|
| uint32 | unkUint1 |
| uint8 | unkByte1 |
| [DateTime](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#datetime) | dateTime1 |
| [DateTime](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#datetime) | dateTime2 |
| string | unkString |
| uint8 | unkByte2 |

## ClanRoom ([Structure](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#structure))
| Type | Name |
|------|------|
| uint8 | unkByte1 |
| uint8 | unkByte2 |
| string | unkString |

## LeaderboardEntry ([Structure](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#structure))
| Type | Name |
|------|------|
| uint32 | unkUint |
| string | unkString |
| List\<[LeaderboardStat](#leaderboardstat-structure)\> | stats |

## LeaderboardStat ([Structure](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#structure))
| Type | Name |
|------|------|
| uint32 | unkUint |
| uint8 | unkByte |

## ClanProperty ([Structure](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#structure))
| Type | Name |
|------|------|
| uint32 | unkUint |
| uint8 | unkByte1 |
| uint8 | unkByte2 |

## ClanEvent ([Structure](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#structure))
| Type | Name |
|------|------|
| uint32 | unkUint1 |
| uint32 | unkUint2 |
| uint32 | unkUint3 |
| string | unkString |
| uint8 | unkByte |
| [DateTime](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#datetime) | dateTime1 |
| [DateTime](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#datetime) | dateTime2 |

## NamedClanInvite ([Structure](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#structure))
| Type | Name |
|------|------|
| uint32 | unkUint1 |
| uint32 | unkUint2 |
| uint32 | unkUint3 |
| string | name |
| [DateTime](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#datetime) | dateTime |

## UnknownClanType ([Structure](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#structure))
| Type | Name |
|------|------|
| string | unkString |
| [DateTime](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#datetime) | dateTime |