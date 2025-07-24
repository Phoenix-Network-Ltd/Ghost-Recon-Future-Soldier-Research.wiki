# TitleStorageProtocol

| Method ID | Method Name |
|-----------|-------------|
| 1 | [BrowseContents](#1-browsecontents) |
| 2 | [BrowseContentsByType](#2-browsecontentsbytype) |
| 3 | [GetContentDetails](#3-getcontentdetails) |
| 4 | [DownloadContent](#4-downloadcontent) |

# (1) BrowseContents

## Request

| Type | Name |
|------|------|
| uint32 | flags |
| byte | flagsMaskType |
| uint32 | extendedFlags |
| byte | extendedFlagsMaskType |

## Response

| Type | Name |
|------|------|
| qlist<TitleContent> | contents |

# (2) BrowseContentsByType

## Request

| Type | Name |
|------|------|
| string | contentType |
| uint32 | flags |
| byte | flagsMaskType |
| uint32 | extendedFlags |
| byte | extendedFlagsMaskType |

## Response

| Type | Name |
|------|------|
| qlist<any<Data,string>> | contents |

# (3) GetContentDetails

## Request

| Type | Name |
|------|------|
| uint32 | contentID |

## Response

| Type | Name |
|------|------|
| any<Data,string> | details |

# (4) DownloadContent

## Request

| Type | Name |
|------|------|
| uint32 | contentID |

## Response

| Type | Name |
|------|------|
| string | proto |
| string | host |
| string | path |

# Types

## TitleContent ([Structure](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#structure))
Extends `Data`.

| Type | Name |
|------|------|
| uint32 | id |
| string | name |
| string | description |
| int64 | size |
| string | contentType |
| uint32 | flags |
| uint32 | extendedFlags |