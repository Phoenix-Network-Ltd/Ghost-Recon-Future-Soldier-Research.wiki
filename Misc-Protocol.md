# MiscProtocol

| Method ID | Method Name |
|-----------|-------------|
| 1 | [GetUniqueKey](#1-getuniquekey) |
| 2 | [SendGenericEvent](#2-sendgenericevent) |
| 3 | [GetGenericSettings](#3-getgenericsettings) |
| 4 | [UnlockPrivilegeFull](#4-unlockprivilegefull) |
| 5 | [UnlockPrivilegeTrial](#5-unlockprivilegetrial) |

# (1) GetUniqueKey

## Request
This method does not take any parameters.

## Response
| Type | Name |
|------|------|
| uint64 | key |

# (2) SendGenericEvent

## Request
| Type | Name |
|------|------|
| uint32| unkUint1 |
| uint32| unkUint2 |
| uint32| unkUint3 |

## Response
This method does not return anything.

# (3) GetGenericSettings

## Request
This method does not take any parameters.

## Response
| Type | Name |
|------|------|
| List\<[GenericSetting](#genericsetting-structure)\> | settings |

# (4) UnlockPrivilegeFull

## Request
| Type | Name |
|------|------|
| uint32 | privilege |

## Response
This method does not return anything.

# (5) UnlockPrivilegeTrial

## Request
| Type | Name |
|------|------|
| uint32 | privilege |

## Response
This method does not return anything.

# Types

## GenericSetting ([Structure](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#structure))

| Type | Name |
|------|------|
| uint32 | unkUint1 |
| uint32 | unkUint2 |
