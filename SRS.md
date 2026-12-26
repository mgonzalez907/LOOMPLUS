# LoomPlus - Software Requirements Specifications

## 1. Overview
| Component | Scope | Purpose |
|---|---|---|
| `LoomPlus` | **Required** | Interactive User Interface to browse local Database created via typescript and React.|
| `WebParser-ChromeExtention`         | **Required**      | Access pages via chrome addon to directly target html/xml tag data from the current site to seamlessly mount onto `WebParser` Component alongside associated user assigned metadata.|
| `WebParser` | **Required** | The creation of database formated data through the use of parsing and extraction from any html/xml website via the `BeautifulSoup` Library. All data will be saved fully offline to be transfered to `MySQL Database` component|
| `MySQL Database`          | **Required**      | The main database housing all stored information and main communicator with LoomPlus to access stored offline sotrage from local device. May also be used to store new data pulled using `DataBaseInformer` when local device is available to access the internet.         |
| `CrossHairs` | **Optional** | Select target websites/pages to execute DataBaseInformer within set Boundary (current page/page range/entire website) Asks user to select text/images that corolate with default and/or user customized tags to be stoed into `MySQL Database`|
|

## 2. Program Architecture
![Diagram](doc/ProgramArchitectureV1.0.jpg)
