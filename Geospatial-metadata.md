> **Note (April 2026):** The "CKAN support?" column in the table below reflects the legacy catalog architecture and is no longer relevant. This page is otherwise current as a reference for geospatial metadata standards.


Geospatial metadata is a type of metadata for geographic data and information. In the US, it is largely defined by [ISO 19115-1:2014](https://www.iso.org/obp/ui/#iso:std:iso:19115:-1:ed-1:v1:en). Geospatial metadata does not need to be digital and 19115 includes non-digital definitions. FGDC provides a useful [ISO metadata overview](https://www.fgdc.gov/metadata/iso-suite-of-geospatial-metadata-standards).

Things to keep in mind:

- [ISO 19139](https://www.iso.org/obp/ui/#iso:std:iso:ts:19139:ed-1:v1:en) defines the XML schema representation of ISO 19115.
- ISO standards are revised every few years so ISO 19115-2:2014 has replaced ISO 19115-2:2009


## Digital metadata standards

Name | Title | a.k.a. | [Endorsed by FGDC?](https://www.fgdc.gov/metadata/iso-suite-of-geospatial-metadata-standards) | CKAN support? | Comments
---- | ----------- | --- | ------------ | --- | ---
[CSDGM](https://www.fgdc.gov/metadata/csdgm-standard) | Content Standard for Digital Geospatial Metadata || &#x2713; | &#x2713; | Published in 1998, is considered a legacy format. FGDC encourages using ISO standards instead.
[ISO 19139-1](https://www.iso.org/obp/ui/#iso:std:iso:ts:19139:-1:ed-1:v1:en) | Geographic information — XML schema implementation | ISO 19115-1 | &#x2713; | &#x2713; |
[ISO 191139-2](https://www.iso.org/obp/ui/#iso:std:iso:ts:19139:-2:ed-1:v1:en) | Geographic information — Metadata — XML schema implementation — Part 2: Extensions for imagery and gridded data | 19115-2 ||
[ISO 19115-3](https://www.iso.org/obp/ui/#iso:std:iso:ts:19115:-3:ed-1:v1:en) | Geographic information — Metadata — Part 3: XML schema implementation for fundamental concepts |||| Support for CKAN requires support from [OWSLib](https://github.com/geopython/OWSLib/issues/560) and [ckanext-spatial](https://github.com/ckan/ckanext-spatial/issues/212) [GSA/data.gov#764](https://github.com/GSA/data.gov/issues/764). Replaces 19139-1 and 19139-2.


## Other standards

- [ISO 19115-1](https://www.iso.org/obp/ui/#iso:std:iso:19115:-1:ed-1:v1:en) defines metadata for geographic information, replaced [ISO 19115:2003](https://www.iso.org/obp/ui/#iso:std:iso:19115:ed-1:v1:en).
- [ISO 19115-2](https://www.iso.org/obp/ui/#iso:std:iso:19115:-2:ed-2:v1:en) extends ISO 19115-1 for acquisition and processing, formerly named [Part 2: Extensions for imagery and gridded data](https://www.iso.org/obp/ui/#iso:std:iso:19115:-2:ed-1:v1:en).
- [ISO 19139](https://www.iso.org/obp/ui/#iso:std:iso:ts:19139:ed-1:v1:en) defines XML schema for ISO 19115. Replaced by ISO 19139-1.