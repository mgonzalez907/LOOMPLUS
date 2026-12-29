# LoomPlus - Software Requirements Specifications

## 1. Overview

## 2. Components
| Component | Scope | Purpose |
|---|---|---|
| `LoomPlus` | **Required** | Interactive User Interface to browse local Database created via typescript and React.|
| `WebParser-ChromeExtention`         | **Required**      | Access pages via chrome addon to directly target html/xml tag data from the current site to seamlessly mount onto `WebParser` Component alongside associated user assigned metadata.|
| `WebParser` | **Required** | The creation of database formated data through the use of parsing and extraction from any html/xml website via the `BeautifulSoup` Library. All data will be saved fully offline to be transfered to `MySQL Database` component.|
| `MySQL-Database`          | **Required**      | The main database housing all stored information and main communicator with LoomPlus to access stored offline sotrage from local device. May also be used to store new data pulled using `DataBaseInformer` when local device is available to access the internet.         |
| `CrossHairs` | **Optional** | Select target websites/pages to execute DataBaseInformer within set Boundary (current page/page range/entire website) Asks user to select text/images that corolate with default and/or user customized tags to be stoed into `MySQL Database`.|
| `LoomMaker`          | **Optional**      | Addition to LoomPlus component to enable the capability of creating/editing custom loom patterns.       |

## 2. Program Architecture
![Diagram](doc/ProgramArchitectureV2.0.jpg)

## 3 User requirements

| ID | Requirement |
|---|---|
|`UR-001`|The user shall be able to save targeted html tags and their cotnained info               |
|`UR-002`    |A user shall be able to access saved info via an offline database with the application of user filters through queries               |
|`UR-003`    |The user shall be able to create custom created tags to appoint them to user selected database elements             |
|`UR-004`    |A WebParser user shall recieve an understandable error if an unexpected error occures while parsing the webpage and allow user inttervention to resolve without crashing.             |
|`UR-005`    |The WebParser shall be able to proerply handle mixed forms of html/xml to properly handle and formated to be entered into the database            |
|`UR-006`    |LoomPlus will handle existing files and update `MySQL-Database` when required upon booting             |
|`UR-007`    |If `CrossHairs` is implemented, the user will be able to assign an automated structure that components `WebParser-ChromeExtention`, `WebParser` will follow for a select range of webpages.             |
|`UR-008`    |If `LoomMaker` is implemented, the user will be able to create custom patterns with neccessary tools to customize ideal loom patterns via a sizable canvas to be saved into the database.             |

## 4 LoomPlus requirements

## 5 WebParser-ChromeExtention

## 6 WebParser

## 7 MySQL-Database

## 8 CrossHairs
