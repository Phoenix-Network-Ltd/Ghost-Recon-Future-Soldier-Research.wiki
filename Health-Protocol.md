# HealthProtocol

| Method ID | Method Name |
|-----------|-------------|
| 1 | [PingDaemon](#1-pingdaemon) |
| 2 | [PingDatabase](#2-pingdatabase) |
| 3 | [RunSanityCheck](#3-runsanitycheck) |
| 4 | [FixSanityErrors](#4-fixsanityerrors) |

# (1) PingDaemon

## Request
This method does not take any parameters.

## Response

| Type | Name |
|------|------|
| bool | %retval% |

# (2) PingDatabase

## Request
This method does not take any parameters.

## Response

| Type | Name |
|------|------|
| bool | %retval% |

# (3) RunSanityCheck

## Request
This method does not take any parameters.

## Response

| Type | Name |
|------|------|
| bool | %retval% |

# (4) FixSanityErrors

## Request
This method does not take any parameters.

## Response

| Type | Name |
|------|------|
| bool | %retval% |

# MonitoringProtocol

| Method ID | Method Name |
|-----------|-------------|
| 1 | [PingDaemon](#1-pingdaemon) |
| 2 | [GetClusterMembers](#2-getclustermembers) |

# (1) PingDaemon

## Request
This method does not take any parameters.

## Response

| Type | Name |
|------|------|
| bool | %retval% |

# (2) GetClusterMembers

## Request
This method does not take any parameters.

## Response

| Type | Name |
|------|------|
| std_list<string> | strValues |

# NotificationProtocol

| Method ID | Method Name |
|-----------|-------------|
| 1 | [ProcessNotificationEvent](#1-processnotificationevent) |

# (1) ProcessNotificationEvent

## Request

| Type | Name |
|------|------|
| NotificationEvent | oEvent |

## Response
This method does not return anything.