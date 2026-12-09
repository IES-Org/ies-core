# Changelog

**Repository:** `Information Exchange Standard (IES) - Core Ontology`  
**Description:** `Tracks all notable changes, and version history following Semantic Versioning.`

All notable changes to this project will be documented in this file.

This project follows **Semantic Versioning (SemVer)** ([semver.org](https://semver.org/)), using the format:

`[MAJOR].[MINOR].[PATCH]`

For ontology development, Semantic Versioning is interpreted as follows:

- **MAJOR** (`X.0.0`) - Changes that are not backward-compatible and may require users to update data, queries, mappings, integrations or implementations.
- **MINOR** (`0.X.0`) - Backward-compatible additions or enhancements to the ontology.
- **PATCH** (`0.0.X`) - Backward-compatible corrections that do not materially change the intended ontology model.

---

## [0.2.0] - 2026-12-18

### Added
- `PlaceOnEarth` class, a `State` that is a physical chunk of the Earth providing a useful subdivision for locating other states within, e.g. countries, continents, economic areas, buildings. It replaces `RegionOfEarth` and also stands in for the general class `Location` (See the note below)
- `GeodeticPlace` class, a `State` at rest relative to a frame of reference such as the Earth, one of its tectonic plates, or the Moon. It is what a coordinate, a line on a map or a boundary polygon picks out, and is the IES superclass that grounds `geo:Geometry`
- `SetOfGeodeticPlaces`, the powertype of `GeodeticPlace`
- `SetOfCRSPlaces`, a coordinate reference system (CRS) treated as the set of all geodetic places that can be expressed in it
- `hasGeodeticCounterpart`, a counterpart relation which grounds `geo:hasGeometry` into IES
- `inCRS`, a sub-property of `rdf:type` with domain `GeodeticPlace` and range `SetOfCRSPlaces`. It mirrors a property under consideration for GeoSPARQL and will be swapped for that property when it is published
- `geo:Geometry` is declared a subclass of `GeodeticPlace`, and `geo:hasGeometry` a sub-property of `hasGeodeticCounterpart`
- Updated reference to ies-top terms that have changed e.g. `SpatiotemporalExtent` to `RegularSpacetimeExtent`
- Changes to the Location hierarchy: `Country` now extends `PlaceOnEarth`; `GeographicFeature`, `RegionOfCountry` and `RealEstate` are now narrower concepts of `PlaceOnEarth`
- `RealEstate` given a definition and `Address`, `Facility` and `PartOfFacility` definitions reworded in terms of `RealEstate`
- `GeoIdentity` and `RegionalConstituency` definitions reworded to refer to places on Earth


### Changes
- Update IES-Core inline with the changes made in RC2 of IES-Top including updating references to IES-Top terms that have changed e.g. SpatiotemporalExtent to RegularSpacetimeExtent and migrating instances of rdf:Property to use either owl:ObjectProperty or owl:DataTypeProperty. This is inline with what was previously used in the RDF serialization of IES version 4 and onwards
- `ParticipationInGoverance` renamed to `ParticipationInGovernance` (typo)
- Licence header in TTL fixed
- Fixed the ontology declaration at the top of the TTL - previously the ontology was declared twice, once under the namespace prefix
- `versionOf` and `format` now are `rdfs:subProperty rdfs:subClassOf`
- `hasSex` domain is now `LivingOrganism`
- `category` domain is now `Thing`

### Removed
- `Location` removed. See the note below
- `GeoPoint`, `Latitude`, `Longitude`, `Easting` and `Northing` removed. Coordinates are now carried by GeoSPARQL geometry literals rather than by IES identifier classes
- `RegionOfEarth`, merged into `PlaceOnEarth`
- `hasGeoSparqlRepresentation` (which was a placeholder from RC1), superseded by `hasGeodeticCounterpart`
- removed redundant subclass of `ies_core:Gender` - was `rdfs:subClassOf ies_top:SetOfStates` as well as `rdfs:subClassOf ies_core:SetOfLivingOrganisms`

## [0.1.0] - 2025-10-10

### Added
- Initial ontology structure in RDF
- ODM-UML Diagrams and descriptions

[keep-change-log]: https://keepachangelog.com/en/1.0.0/
[semver]: https://semver.org/spec/v2.0.0.html
[0.1.0]: https://github.com/IES-Org/ies-core/releases/tag/v0.1.0

---

## How to Update This Changelog

1. When making changes, update this file under the **Unreleased** section.
2. Before a new release, move changes from **Unreleased** to a new dated section with a version number.
3. Follow **Semantic Versioning** rules to categorise changes correctly.

---

**Maintained as part of the Information Exchange Standard initiative.**

© Crown Copyright. This work forms part of the Information Exchange Standard initiative and is currently under the custodianship of the UK's Department for Business, Innovation, Science and Trade (BIST), acting on behalf of a cross-government group of stakeholders.
  
Licensed under the Open Government Licence v3.0.

For full licensing terms, see [OGL_LICENSE.md](OGL_LICENSE.md).