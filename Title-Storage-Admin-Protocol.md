# TitleStorageAdminProtocol

| Method ID | Method Name |
|-----------|-------------|
| 1 | [GetContentTypesDescription](#1-getcontenttypesdescription) |
| 2 | [GetContentTypeDescription](#2-getcontenttypedescription) |
| 3 | [BrowseContents](#3-browsecontents) |
| 4 | [GetContentDetails](#4-getcontentdetails) |
| 5 | [CreateContentAndGetUploadInformation](#5-createcontentandgetuploadinformation) |
| 6 | [RemoveContent](#6-removecontent) |
| 7 | [UpdateContentMetaData](#7-updatecontentmetadata) |
| 8 | [ContentInsertionCompleted](#8-contentinsertioncompleted) |

# (1) GetContentTypesDescription

## Request
This method does not take any parameters.

## Response

| Type | Name |
|------|------|
| qlist<ContentTypeDescription> | contentDescriptions |

# (2) GetContentTypeDescription

## Request

| Type | Name |
|------|------|
| string | contentType |

## Response

| Type | Name |
|------|------|
| qlist<ContentTypeExtensionField> | extensionFields |

# (3) BrowseContents

## Request
This method does not take any parameters.

## Response

| Type | Name |
|------|------|
| qlist<AdminTitleContent> | contents |

# (4) GetContentDetails

## Request

| Type | Name |
|------|------|
| uint32 | contentId |

## Response

| Type | Name |
|------|------|
| any<Data,string> | details |

# (5) CreateContentAndGetUploadInformation

## Request

| Type | Name |
|------|------|
| string | name |
| string | description |
| string | key |
| datetime | dateAvailable |
| datetime | dateExpired |
| uint32 | flags |
| uint32 | extendedFlags |
| string | contentType |
| any<Data,string> | extension |
| string | mime |

## Response

| Type | Name |
|------|------|
| uint32 | contentId |
| string | uploadURL |
| string | uploadMimeType |
| std_map<string,string> | uploadBody |

# (6) RemoveContent

## Request

| Type | Name |
|------|------|
| uint32 | contentId |

## Response
This method does not return anything.

# (7) UpdateContentMetaData

## Request

| Type | Name |
|------|------|
| uint32 | contentId |
| string | name |
| string | description |
| datetime | dateAvailable |
| datetime | dateExpired |
| uint32 | flags |
| uint32 | extendedFlags |
| any<Data,string> | extension |

## Response
This method does not return anything.

# (8) ContentInsertionCompleted

## Request

| Type | Name |
|------|------|
| uint32 | contentId |
| uint32 | contentSize |

## Response
This method does not return anything.

# Types

## ContentTypeExtensionField ([Structure](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#structure))

| Type | Name |
|------|------|
| string | m_FieldName |
| string | m_FieldType |

## ContentTypeDescription ([Structure](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#structure))

| Type | Name |
|------|------|
| string | m_ContentType |
| qlist<ContentTypeExtensionField> | m_extensionFields |

## ContentDescription ([Structure](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#structure))

| Type | Name |
|------|------|
| string | m_ContentDisplayName |
| string | m_ContentDescription |

## AdminTitleContent ([Structure](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#structure))

| Type | Name |
|------|------|
| uint32 | m_id |
| string | m_name |
| ContentDescription | m_contentDescription |
| uint32 | m_flags |
| uint32 | m_extendedFlags |
| datetime | m_dateAvailable |
| datetime | m_dateExpired |
| string | m_contentType |
| string | m_downloadURL |