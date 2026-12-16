# CDIF Discovery Profile — Implementation Guide

# Table of contents

- [Purpose and scope](#purpose-and-scope)
- [Conformance](#conformance)
  - [Validation](#validation)
- [Provenance of the artefacts](#provenance-of-the-artefacts)
- [Classes](#classes)
  - [Dataset Properties added by Discovery Profile](#dataset-properties-added-by-discovery-profile)
  - [dqv:QualityMeasurement](#dqvqualitymeasurement)
  - [GeoCoordinates](#geocoordinates)
  - [GeoShape](#geoshape)
  - [Place](#place)
  - [PropertyValueSpecification](#propertyvaluespecification)
  - [sf:SimpleFeature](#sfsimplefeature)
  - [time:Instant](#timeinstant)
  - [time:Proper Interval](#timeproper-interval)
  - [time:TimePosition](#timetimeposition)
- [Value types](#value-types)
  - [Object reference](#object-reference)
  - [Defined Term](#defined-term)

# Purpose and scope

[^ Back to TOC](#table-of-contents)

The **CDIF Discovery profile module** (`cdifDiscovery`) defines optional properties measurement technique, spatial and temporal coverage, and quality measurements to extend the core profile with properties useful for describing a subset of resources, but are not generally applicable.

# Conformance

[^ Back to TOC](#table-of-contents)

A resource conforms to the CDIF Discovery profile when its catalogue record declares conformance the Discovery profile identifier. The catalogue record is carried on `schema:subjectOf` as a `dcat:CatalogRecord`:

```json
"schema:subjectOf": {
  "@id": "https://example.org/metadata/record-1",
  "@type": ["schema:Dataset"],
  "schema:additionalType": [{"@id": "dcat:CatalogRecord"}],
  "schema:about": {"@id": "https://example.org/dataset/1"},
  "dcterms:conformsTo": [
    {"@id": "https://w3id.org/cdif/core/2.0"},
    {"@id": "https://w3id.org/cdif/discovery/2.0"}
  ]
}
```

A record conforming to several profiles lists every profile IRI in `dcterms:conformsTo`.

Other properties added in the discovery profile are optional; conformance only requires that the constraints on the properties in the JSON schema and SHACL rules are satisfied.

`schema:subjectOf` is required, and its `dcterms:conformsTo` must include `https://w3id.org/cdif/discovery/2.0`; that pin is what this module adds to the catalogue record. The other mandatory properties of a CDIF record (`@id`, `@type`, `name`, `identifier`, `dateModified`, `license` or `conditionsOfAccess`, `url` or `distribution`, and the `https://w3id.org/cdif/core/2.0` declaration on `schema:subjectOf`) come from the core profile (`cdifCore`), which this module does not include. Validate a complete discovery record against the CoreDiscovery composite (cdifCore + cdifDiscovery), published as [doc-corediscovery](https://github.com/Cross-Domain-Interoperability-Framework/doc-corediscovery).

## Validation

[^ Back to TOC](#table-of-contents)

Two validators ship with this repository:
- **JSON Schema** — `cdifDiscoveryStructuredSchema.json` (Draft 2020-12), generated from the source register.
- **SHACL** — `discoveryRules.shacl`, a self-contained shapes graph merged from every composing building block plus the profile-level shapes, usable standalone.

```bash
# JSON Schema (frames first, then validates)
python FrameAndValidate.py examples/exampleCDIFDiscovery.json --validate \
  --schema cdifDiscoveryStructuredSchema.json --frame cdifDiscovery-frame.jsonld
```

Validation is **open-world**: properties not described by the profile are allowed and do not cause failures. This lets domain extensions and source-specific properties coexist with the CDIF core.

# Provenance of the artefacts

[^ Back to TOC](#table-of-contents)

The schema and SHACL files in this repository are generated from the canonical source register, [metadataBuildingBlocks](https://github.com/Cross-Domain-Interoperability-Framework/metadataBuildingBlocks):

- `cdifDiscoveryStructuredSchema.json` ← `tools/resolve_schema.py cdifDiscovery`
- `discoveryRules.shacl` ← `tools/validate_shacl.py cdifDiscovery --emit-shapes`

Artefacts for the core profile are in this [Github repository](https://github.com/Cross-Domain-Interoperability-Framework/profile-discovery/tree/main) (TBD--update link to release tag)

# Classes

[^ Back to TOC](#table-of-contents)

The profile module defines, or constrains, the following classes. The first is the dataset itself, to which this module adds properties; the others are the types those properties take as values.

|class|`@type` token|role|
|-|-|-|
|[schema:Dataset](#dataset-properties-added-by-discovery-profile)|`schema:Dataset`|The resource the record describes. This module adds the optional discovery properties to it.|
|[dqv:QualityMeasurement](#dqvqualitymeasurement)|`dqv:QualityMeasurement`|A quality measurement reported to assess the resource.|
|[GeoCoordinates](#geocoordinates)|`schema:GeoCoordinates`|A point location, as a Place's `geo`.|
|[GeoShape](#geoshape)|`schema:GeoShape`|A bounding box or line, as a Place's `geo`.|
|[Place](#place)|`schema:Place`|A named or geolocated place; the value of `spatialCoverage`.|
|[PropertyValueSpecification](#propertyvaluespecification)|`schema:PropertyValueSpecification`|A `variableMeasured` item that specifies a variable rather than reporting a value.|
|[sf:SimpleFeature](#sfsimplefeature)|an `sf:` geometry type, e.g. `sf:Point`|A WKT geometry; the value of a Place's `geosparql:hasGeometry`.|
|[time:Instant](#timeinstant)|`time:Instant`|A bound of a time:ProperInterval.|
|[time:ProperInterval](#timeproper-interval)|`time:ProperInterval`|A time interval; the object form of `temporalCoverage`.|
|[time:TimePosition](#timetimeposition)|`time:TimePosition`|The numeric position of a time:Instant in a temporal reference system.|

Values that are structures rather than classes in their own right — object references, `schema:DefinedTerm` — are described under [Value types](#value-types).

## Dataset Properties added by Discovery Profile

[^ Back to TOC](#table-of-contents)

The `schema:Dataset` that the record describes. This module adds the following optional discovery properties to it; the remaining Dataset properties come from the core profile. The catalogue record's discovery conformance declaration on `schema:subjectOf` is described under [Conformance](#conformance).

|property|cardinality|content|
|-|-|-|
|`schema:measurementTechnique`|Optional, Repeatable|string, [object reference](#object-reference), [DefinedTerm](#defined-term), or skos:Concept (inline, with skos:prefLabel, skos:definition and skos:inScheme)|
|`schema:variableMeasured`|Optional, Repeatable|schema:PropertyValue or [PropertyValueSpecification](#propertyvaluespecification)|
|`schema:spatialCoverage`|Optional, Repeatable|[Place](#place)|
|`schema:temporalCoverage`|Optional, Repeatable|string (ISO 8601) or [time:ProperInterval](#timeproper-interval)|

### schema:measurementTechnique

* **Cardinality:** Optional, Repeatable
* **Content:** string, [object reference](#object-reference), [DefinedTerm](#defined-term), or skos:Concept (inline, with skos:prefLabel, skos:definition and skos:inScheme)
* **Description:** The technique, technology, or methodology used for measurement or determination of the dataset values.

### schema:variableMeasured

* **Cardinality:** Optional, Repeatable
* **Content:** schema:PropertyValue or [PropertyValueSpecification](#propertyvaluespecification)
* **Description:** What the dataset measures (e.g. temperature, pressure). Each item requires `@type` and `name`; its properties are tabulated in the variableMeasured column of the [PropertyValue table in the CDIF Core guide](https://github.com/Cross-Domain-Interoperability-Framework/profile-core/blob/main/CDIFCoreImplementationGuide.md#polymorphism-of-propertyvalue).

### schema:spatialCoverage

* **Cardinality:** Optional, Repeatable
* **Content:** [Place](#place)
* **Description:** Geographic extent of the resource content.

### schema:temporalCoverage

* **Cardinality:** Optional, Repeatable
* **Content:** string (ISO 8601) or [time:ProperInterval](#timeproper-interval)
* **Description:** Temporal extent of the resource content. A string is an ISO 8601 calendar date, dateTime, or time interval with calendar date bounds (e.g. '2018-01-22/2018-03-01'). Use a time:ProperInterval for an interval bounded by named eras or numeric ages, or for a calendar-date interval that needs a description.

## dqv:QualityMeasurement

[^ Back to TOC](#table-of-contents)

A quality measurement reported to assess the resource: it names the measure and gives its value. The item type of the Dataset's `dqv:hasQualityMeasurement`.

|property|cardinality|content|
|-|-|-|
|`@type`|**Required**, Repeatable|string:uri; must include \'dqv:QualityMeasurement\'|
|`dqv:isMeasurementOf`|**Required**|string, [object reference](#object-reference), [DefinedTerm](#defined-term), or skos:Concept|
|`dqv:value`|**Required**|string, [object reference](#object-reference), [DefinedTerm](#defined-term), or skos:Concept|

### @type

* **Cardinality:** Required, Repeatable
* **Content:** string:uri; must include \'dqv:QualityMeasurement\'

### dqv:isMeasurementOf

* **Cardinality:** Required
* **Content:** string, [object reference](#object-reference), [DefinedTerm](#defined-term), or skos:Concept
* **Description:** specifies the quality measure type whose value is specified in this QualityMeasurement. A quality measurement names one measure, the one its `dqv:value` reports.

### dqv:value

* **Cardinality:** Required
* **Content:** string, [object reference](#object-reference), [DefinedTerm](#defined-term), or skos:Concept
* **Description:** specifies the value of the measure specified Use a `schema:DefinedTerm` for a result taken from a vocabulary.

## GeoCoordinates

[^ Back to TOC](#table-of-contents)

A point location specified with latitude and longitude in decimal degrees, using the WGS84 spatial reference system.

|property|cardinality|content|
|-|-|-|
|`@type`|**Required**, Repeatable|string:uri; must include \'schema:GeoCoordinates\'|
|`schema:latitude`|**Required**|number|
|`schema:longitude`|**Required**|number|

### @type

* **Cardinality:** Required, Repeatable
* **Content:** string:uri; must include \'schema:GeoCoordinates\'

### schema:latitude

* **Cardinality:** Required
* **Content:** number
* **Description:** Decimal degrees, value \>=-90 and \<= 90.

### schema:longitude

* **Cardinality:** Required
* **Content:** number
* **Description:** east-longitude coordinate in decimal degrees. Value must be \>= -180 and \<= 180.

## GeoShape

[^ Back to TOC](#table-of-contents)

CDIF limits schema:GeoShape to a box or line (schema.org includes other options). Point locations are tuples of {latitude east-longitude} (y x). (documentation from [Science on Schema.org](https://github.com/ESIPFed/science-on-schema.org/blob/develop/guides/Dataset.md#spatial-coverage) see details there)

|property|cardinality|content|
|-|-|-|
|`@type`|**Required**, Repeatable|string:uri; must include \'GeoShape\'|
|`schema:box`|Required if no line|string|
|`schema:line`|Required if no box|string|

### @type

* **Cardinality:** Required, Repeatable
* **Content:** string:uri; must include \'GeoShape\'

### schema:box

* **Cardinality:** Required if no line
* **Content:** string
* **Description:** A rectangular (in lat-long space) extent specified by two points, the first in the lower left (southwest) corner and the second in the upper right (northeast) corner. The schema.org [GeoShape](https://schema.org/GeoShape) documentation states *Either whitespace or commas can be used to separate latitude and longitude; whitespace should be used when writing a list of several such points*.\" Since the box is a list of points, a space should be used to separate the latitude and longitude values. The two corner coordinate points are separated by a space. \'East longitude\' means positive longitude values are east of the prime (Greenwich) meridian.

### schema:line

* **Cardinality:** Required if no box
* **Content:** string
* **Description:** a series of two or more points. Use for extents like a ship track, flight path, or foot traverse.

## Place

[^ Back to TOC](#table-of-contents)

A named or geolocated place; the value of `spatialCoverage`. At least one of name, identifier, geo, or geosparql:hasGeometry is required. `alternateName` and `additionalType` may also be given.

|property|cardinality|content|
|-|-|-|
|`schema:name`|Required if no identifier, geo, or geosparql:hasGeometry|string or [DefinedTerm](#defined-term)|
|`schema:identifier`|Required if no name, geo, or geosparql:hasGeometry|string or schema:PropertyValue (as defined in the CDIF Core guide)|
|`schema:geo`|Required if no name, identifier, or geosparql:hasGeometry|[GeoCoordinates](#geocoordinates) or [GeoShape](#geoshape)|
|`geosparql:hasGeometry`|Required if no name, identifier, or geo|[sf:SimpleFeature](#sfsimplefeature)|
|`@type`|**Required**, Repeatable|string:uri; must include \'schema:Place\'|

### @type

* **Cardinality:** Required, Repeatable
* **Content:** string:uri; must include \'schema:Place\'

### schema:name

* **Cardinality:** Required if no identifier, geo, or geosparql:hasGeometry
* **Content:** string or [DefinedTerm](#defined-term)
* **Description:** A place name for the location, either as a string or a DefinedTerm from a gazetteer.

### schema:identifier

* **Cardinality:** Required if no name, geo, or geosparql:hasGeometry
* **Content:** string or schema:PropertyValue (as defined in the CDIF Core guide)
* **Description:** Formal identifier for the place (e.g. a ROR identifier for a facility).

### schema:geo

* **Cardinality:** Required if no name, identifier, or geosparql:hasGeometry
* **Content:** [GeoCoordinates](#geocoordinates) or [GeoShape](#geoshape)
* **Description:** A single point location, bounding box, or line.

### geosparql:hasGeometry

* **Cardinality:** Required if no name, identifier, or geo
* **Content:** [sf:SimpleFeature](#sfsimplefeature)
* **Description:** A single geometry object. The location should be the same as the geo point, or contained within the geo bounding box.

## PropertyValueSpecification

[^ Back to TOC](#table-of-contents)

Description of the kind of value expected for a variable, rather than an observed
result. A `schema:variableMeasured` item may be typed `schema:PropertyValueSpecification`
instead of `schema:PropertyValue` when it states the permitted range, default or unit
of a variable -- as a protocol or method description does -- and otherwise carries the
same properties as any other `variableMeasured` item.

**Not the same as an API query parameter.** `schema:PropertyValueSpecification` is also
used for the parameters of a `schema:potentialAction` on a WebAPI distribution, where it
carries `schema:valueName`, `schema:valueRequired` and `schema:valuePattern`. Those three
properties belong to that use only and are not part of a `variableMeasured` item. They are
documented in the [CDIF Core profile](https://github.com/Cross-Domain-Interoperability-Framework/profile-core/blob/main/CDIFCoreImplementationGuide.md#propertyvaluespecification),
which owns the WebAPI and Action shapes and reaches them from `query-input`.

|property|cardinality|content|
|-|-|-|
|`@type`|**Required**, Repeatable|string:uri; must include `'PropertyValueSpecification'`|
|`schema:description`|Optional|string|

### @type

* **Cardinality:** Required, Repeatable
* **Content:** string:uri; must include `'PropertyValueSpecification'`

### schema:description

* **Cardinality:** Optional
* **Content:** string
* **Description:** Explanation of the meaning of the variable, its range of values, datatype, etc.

## sf:SimpleFeature

[^ Back to TOC](#table-of-contents)

The value of a [Place](#place)'s `geosparql:hasGeometry`: a single object (not an array), optional on the Place.

|property|cardinality|content|
|-|-|-|
|`geosparql:asWKT`|**Required**, Repeatable|array of one or more typed strings, each {\"@type\": \"geosparql:wktLiteral\", \"@value\": string}|
|`@type`|**Required**|array holding exactly one `sf:` geometry type|

### @type

* **Cardinality:** Required
* **Content:** array holding one string
* **Description:** an array holding exactly one of sf:Point, sf:LineString, sf:Polygon, sf:MultiPoint, sf:MultiLineString, sf:MultiPolygon or sf:GeometryCollection (sf: is http://www.opengis.net/ont/sf#). The JSON Schema rejects a geometry without it or with any other type; SHACL reports a Warning. See https://opengeospatial.github.io/ogc-geosparql/geosparql11/sf_geometries.ttl

### geosparql:asWKT

* **Cardinality:** Required, Repeatable
* **Content:** array of one or more typed strings, each {\"@type\": \"geosparql:wktLiteral\", \"@value\": string}
* **Description:** geosparql specifies that a well known text (WKT) geometry object has an \@value that is a WKT string (e.g. \'POINT(-76 -18)\'), and an \@type \"geosparql:wktLiteral\". Give \@type as a single string; the array form is deprecated (invalid JSON-LD). The coordinate reference system is CRS84 (longitude then latitude) unless the string starts with another CRS IRI in angle brackets, e.g. `<http://www.opengis.net/def/crs/EPSG/0/4326> POINT(-18 -76)`. The value is an array, even for one string; repeat it to give the same geometry in more than one coordinate reference system.

## time:Instant

[^ Back to TOC](#table-of-contents)

A bound of a [time:ProperInterval](#timeproper-interval), located either by a numeric position in a temporal reference system or by a calendar date. In an interval bounded only by instants, both bounds use the same form; beside a named era, each bound may be either.

|property|cardinality|content|
|-|-|-|
|`@type`|**Required**, Repeatable|string:uri; must include \'time:Instant\'|
|`time:inTimePosition`|Choice-one of time:inTimePosition, time:inXSDDate is required|[time:TimePosition](#timetimeposition)|
|`time:inXSDDate`|Choice-one of time:inTimePosition, time:inXSDDate is required|string (xsd:date, YYYY-MM-DD)|

### @type

* **Cardinality:** Required, Repeatable
* **Content:** string:uri; must include \'time:Instant\'

Choice:

### time:inTimePosition

* **Cardinality:** Choice-one of time:inTimePosition, time:inXSDDate is required
* **Content:** [time:TimePosition](#timetimeposition)
* **Description:** numeric position of the instant in a temporal reference system, for intervals with numeric age bounds

OR:

### time:inXSDDate

* **Cardinality:** Choice-one of time:inTimePosition, time:inXSDDate is required
* **Content:** string (xsd:date, YYYY-MM-DD)
* **Description:** calendar date of the instant, as an xsd:date (YYYY-MM-DD, optionally with a time zone offset), for intervals with calendar date bounds

## time:Proper Interval

[^ Back to TOC](#table-of-contents)

Intervals can be bounded by named ordinal eras (e.g. Jurassic, Tang dynasty, Palaeolithic) identified by URI, by numeric bounds that are time coordinates in a specified reference system (a time:Instant located by the TimePosition data type), or by calendar dates (a time:Instant located by an xsd:date). The calendar-date form is the object alternative to an ISO 8601 interval string, for when the interval needs a description. This implementation is a simplified profile based on the [W3C OWL time specification](https://www.w3.org/TR/owl-time/), using the [http://www.w3.org/2006/time#](http://www.w3.org/2006/time) namespace, which is included in the default context for this profile.

|property|cardinality|content|
|-|-|-|
|`@type`|**Required**, Repeatable|string:uri; must include \'time:ProperInterval\'|
|`time:intervalStartedBy`|Choice-at least one of time:intervalFinishedBy, time:intervalStartedBy is required|[object reference](#object-reference) to a named era, e.g. `{"@id": "isc:LowerDevonian"}`|
|`time:intervalFinishedBy`|Choice-at least one of time:intervalFinishedBy, time:intervalStartedBy is required|[object reference](#object-reference) to a named era, e.g. `{"@id": "isc:LowerDevonian"}`|
|`time:hasBeginning`|Choice-at least one of time:hasBeginning, time:hasEnd is required|[time:Instant](#timeinstant)|
|`time:hasEnd`|Choice-at least one of time:hasBeginning, time:hasEnd is required|[time:Instant](#timeinstant)|
|`schema:description`|Optional|string|

### @type

* **Cardinality:** Required, Repeatable
* **Content:** string:uri; must include \'time:ProperInterval\'

### schema:description

* **Cardinality:** Optional
* **Content:** string
* **Description:** Text description of the time interval. If defined by an ISO8601 time interval string, put that here.

Choice:

### time:intervalStartedBy

* **Cardinality:** Choice-at least one of time:intervalFinishedBy, time:intervalStartedBy is required
* **Content:** [object reference](#object-reference) to a named era, e.g. `{"@id": "isc:LowerDevonian"}`
* **Description:** identifier for a named time ordinal era that is older bound of time interval, e.g. \'isc:LowerDevonian\'

### time:intervalFinishedBy

* **Cardinality:** Choice-at least one of time:intervalFinishedBy, time:intervalStartedBy is required
* **Content:** [object reference](#object-reference) to a named era, e.g. `{"@id": "isc:LowerDevonian"}`
* **Description:** identifier for a named time ordinal era that is younger bound of time interval, e.g. \'isc:LowerDevonian\'

OR:

### time:hasBeginning

* **Cardinality:** Choice-at least one of time:hasBeginning, time:hasEnd is required
* **Content:** [time:Instant](#timeinstant)
* **Description:** Temporal position for the beginning (older bound) of the interval, located by a numeric value in a temporal reference system or by a calendar date

### time:hasEnd

* **Cardinality:** Choice-at least one of time:hasBeginning, time:hasEnd is required
* **Content:** [time:Instant](#timeinstant)
* **Description:** Temporal position for the end (younger bound) of the interval, located by a numeric value in a temporal reference system or by a calendar date

## time:TimePosition

[^ Back to TOC](#table-of-contents)

The numeric position of a [time:Instant](#timeinstant) in a temporal reference system; the value of `time:inTimePosition`.

|property|cardinality|content|
|-|-|-|
|`@type`|**Required**, Repeatable|string:uri; must include \'time:TimePosition\'|
|`time:hasTRS`|**Required**|string.uri or [object reference](#object-reference)|
|`time:numericPosition`|**Required**|number|

### @type

* **Cardinality:** Required, Repeatable
* **Content:** string:uri; must include \'time:TimePosition\'

### time:hasTRS

* **Cardinality:** Required
* **Content:** string.uri or [object reference](#object-reference)
* **Description:** identifier for a temporal reference system; default is million years before present as a decimal number. Default is http://www.opengis.net/def/crs/OGC/0/ChronometricGeologicTime

### time:numericPosition

* **Cardinality:** Required
* **Content:** number
* **Description:** Number that locates a temporal position in the reference frame defined by the hasTRS property.

# Value types

[^ Back to TOC](#table-of-contents)

These foundational types are referenced by property descriptions throughout this guide. Definitions are reproduced here so the Discovery IG stands alone; the canonical sources are the Core profile IG and the CDIF Handbook.

## Object reference

[^ Back to TOC](#table-of-contents)

Linked data is implemented in rdf using URIs to reference objects that might be located in other parts of a graph, or remotely and accessed online. In the JSON-LD implementation, simply using a URI string as the value of a property does not create such a link—the value is simply a string, not the object referenced by the URI. An "object ref" is always a string containing the id of the referenced object. Thus

*"schema:funder": "<https://ror.org/021nxhr62>"*

does not create a link. Object references are implemented in JSON-LD as objects that have a single node identifier as their property.

*"schema:funder": { "@id": "https://ror.org/021nxhr62" }*

is the correct syntax to implement an object reference. Throughout this document, if 'object reference' is included as a value type for a property, be aware that instance documents might simply have this kind of object as the property value.

## Defined Term

[^ Back to TOC](#table-of-contents)

A `schema:DefinedTerm` represents a concept drawn from a controlled vocabulary, providing a human-readable name together with a resolvable identifier and a link to the vocabulary that defines it.

|property|cardinality|content|
|-|-|-|
|`@type`|**Required**, Repeatable|string.uri; must include 'DefinedTerm'|
|`schema:name`|Required if no identifier or termCode|string|
|`schema:identifier`|Required if no name or termCode|string.uri or schema:PropertyValue (as defined in the CDIF Core guide)|
|`schema:termCode`|Required if no name or identifier|string|
|`schema:inDefinedTermSet`|Optional|string or [object reference](#object-reference)|

### @type

* **Cardinality:** Required, Repeatable
* **Content:** string.uri; must include 'DefinedTerm'

### schema:name

* **Cardinality:** Required if no identifier or termCode
* **Content:** string
* **Description:** label for the term

### schema:identifier

* **Cardinality:** Required if no name or termCode
* **Content:** string.uri or schema:PropertyValue (as defined in the CDIF Core guide)
* **Description:** an identifier string or PropertyValue object specifying the identifier for a term

### schema:termCode

* **Cardinality:** Required if no name or identifier
* **Content:** string
* **Description:** A representative code for this keyword in the controlled vocabulary. Analogous to `skos:Notation`.

### schema:inDefinedTermSet

* **Cardinality:** Optional
* **Content:** string or [object reference](#object-reference)
* **Description:** Name for the controlled vocabulary responsible for this keyword.
