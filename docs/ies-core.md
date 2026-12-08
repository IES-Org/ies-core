[back to readme](../README.md)

Crown Copyright (c) 2026
# <img src="../assets/images/IES-logo-dark.png" alt="IES Logo" width="50" align="absmiddle"> Core

# version: 0.2.0 (RC2)
## Contents
* Introduction Diagrams
    * [Core Overview](#9f186615-53a2-4a74-ac80-e53c1c9a001d)
    * [Where and When](#0413ea99-33f2-49f1-8418-3b75ee5ff050)
    * [Start and End](#fdb5987c-8a05-489a-867b-5a6a7eaafdeb)
    * [Time (1 of 2)](#3dcf73cb-fceb-4a67-9396-4b542f0ffcf1)
    * [Time (2 of 2)](#7be3bcf2-11b5-42b9-9446-b35daba1be5d)
    * [Activity and System](#79be5410-50ed-4e9c-9592-304861a72139)
    * [Extending IES](#ca422cac-e649-4756-b763-03a81d8217fb)
    * [Signs and Representations](#58decf6f-1b09-42e6-89d8-3959b521b231)
    * [Names and Identifiers](#f9eac7d7-f1dd-422b-a80e-fb97ace0a84b)
    * [Characteristics and Measures](#aba20bac-eae4-4a59-8772-e34a670e6042)
    * [Disposition](#cbe62e9d-537c-4f33-a2db-9679c2058565)
    * [Stuff and Count](#9382b5ff-d811-4425-977d-ceab0b83fb19)
    * [Similarity and The Same](#d169e6c9-8611-4dd0-85e5-d86967c8672e)
    * [Attributes](#deb8172a-8c96-43bc-92f8-4e1d743224fb)
    * [Source Reference](#f210348a-622d-4fcd-93b1-4445beb53ff2)
    * [Living Organism](#2d551fc7-99e0-44d4-940f-e9980de110ae)
    * [Human-made Artefact](#088dcb60-cec5-4ed8-a9c2-5b1ff7fde43c)
    * [Location](#9af0242c-d01a-44de-a965-cd93454b4e7f)
    * [Document](#e92412a1-25ed-4292-b471-da70de7ed415)
    * [Ticket](#47ba2ddf-565b-41e1-9387-514f930a6237)
* [System](#7782e49b-2f99-4ecd-9004-edee21511b5e)
    * [Person](#4f034e11-1204-44ad-9aec-964a5606aed9)
    * [Organization](#ee1b43fc-5dc3-4d3e-89c5-823796afb292)
    * [Vehicle](#6bac87b0-55e0-4007-8ad3-581d71535af7)
    * [Information Processing System](#b94dd74f-76c9-42dd-924f-a4ea6a67721a)
* [Activity](#f3f615f8-6a4e-40c2-877f-64cb00106225)
    * [Communication and Attendance](#5948de5e-2ae1-40d7-8e86-1b834b13c3f2)
    * [Account](#4a863e14-82df-4fa0-bc71-b827e830b362)
    * [Presence](#20b67908-c35f-4716-8357-9c769f908710)
    * [Entitlement and Ownership](#06752635-fe0c-4643-9e62-c8f9c1441d45)
    * [Exchange](#9b1fa0e6-bb23-41a3-b971-19f5715852eb)
    * [Movement](#9036fe4f-4133-4a19-a062-32650783ed2d)
    * [Governance](#414d32e6-6055-449d-82f6-1897789b6be8)
    * [Observation](#87163cdc-9f54-4649-aec8-4753fd92e4d2)
    * [Assessment](#9871bdeb-c2f2-4e9f-bd30-b476fca46bf0)
    * [Access](#230d023f-7c2e-48ab-9de5-4788e484dba1)
    * [Lifecycle](#bcfbc5c8-7d3d-47d8-a13a-d810975bbf3d)
* [All Resources](#d12ccf4d-601b-4ae3-b1bc-b44e8f47c996)
## <a id="9f186615-53a2-4a74-ac80-e53c1c9a001d"></a>Core Overview
![Core Overview Diagram](diagrams/UML_ID_9F186615_53A2_4a74_AC80_E53C1C9A001D.png)

### IES elements in this diagram:

* [Activity](#443e9eac-efa7-4a34-8299-27822a193d5d)
* [Actor](#91dc289a-74a8-40b9-b737-feaa7424bc6c)
* [Artefact](#221ba44e-7562-4b00-bb1d-7c246d738fe1)
* [CoLocation](#57160f30-618c-4b30-b817-be952b309052)
* [FusionOfIntegralParts](#519227c7-5c84-4ae0-8e44-b6eeb29e4f58)
* [GeodeticPlace](#d582e991-d08e-4a36-b98d-45a51013fb36)
* [HumanMadeSystem](#f6b05d87-5fd9-437d-b2b2-366407489912)
* [Installed](#9f9982b7-12c3-432a-b5cc-0195eb5708b1)
* [IntermittentTimespan](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#ed41858d-a919-4e57-9c60-e2333556c826) (ies-top)
* [LivingOrganism](#a2c20353-f683-4d31-a7dd-455813527f4b)
* [LivingSystem](#35ca2c27-e7a2-465a-b529-ab9afbb1b25c)
* [Participation](#b47636e7-e6c4-456f-b755-8ad164240a33)
* [ParticularPeriod](#244a8229-b9b1-4a12-9d19-aa0eb090397e)
* [Period](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#d77a3301-53bb-4820-a86a-f7c6a0d4c9a4) (ies-top)
* [PlaceOnEarth](#55e04625-48ec-4b77-8150-4c8324594ad5)
* [RecurringTimespan](#6b68585b-ab19-48a0-8254-1d6768f88833)
* [ReplaceableLifespan](#d71ca01c-58a9-48a5-b92c-589df7519f47)
* [Sign](#0600cef2-32e9-4cbd-899a-1319379aebab)
* [State](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#885fc001-7738-47ab-8870-30d004a57180) (ies-top)
* [System](#a0cf4d1d-294d-41ca-8baa-b8bc12efe9b2)
* [Timespan](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#b9900e87-e85c-4378-8afe-d3a5ef0168a0) (ies-top)

IES-Core is built upon IES-Top providing a common foundational layer of patterns and concepts useful for expressing information in all manner of domains. Patterns such as Activities, Systems, Characteristics and Representations. This also includes lower-level concepts like Persons, Vehicles etc. Core is the mid-level ontology which will be the replacement of the top layers of IES4. Domain specific ontologies are expected to be built upon IES-Core.

IES-Core extends IES-Top into 3 major ways.
<ol>
	<li>It extends <i>State</i> to allow us to talk about familiar tangible individuals -known as <i>Entities </i>in IES4. These include living individuals (<i>LivingOrganism</i>), human-made objects (<i>Artefact</i>), places (<i>PlaceOnEarth </i>and <i>GeodeticPlace</i>), individuals capable of conscious action or can effect change on the world (<i>Actor</i>) and individuals that symbolize or signify other individuals (<i>Sign</i>). These categories can naturally overlap, for example, a person is both a <i>LivingOrganism</i> and an <i>Actor</i>. IES-Core embraces such multiple inheritance, producing a flatter, more flexible hierarchy than IES4.</li>
	<li>It extends <i>State</i> to provide mechanisms to describe how states combine (fuse) to form new states of interest: an <i>Activity</i> (<i>Event</i> in IES4), which is a fusion of temporal parts (<i>Participations</i>) of other states (e.g. participations of persons to make a <i>Meeting)</i>; <i>System, </i>which is the fusion of dependent states of which make up a system and which cannot exist without (e.g. a motorized road vehicle - made up of an engine, a chassis and wheels). Note, even seemingly tangible individuals can be treated as a <i>Systems</i> - e.g. <i>Vehicle</i>, is both an <i>Artefact</i> and a <i>System.</i> It is often useful with systems to see their parts as being <i>Installed</i> or removed but also call out the identity of dependent parts that endure. This persistence lets us refer to those parts even when they're temporarily uninstalled - for instance, the front-right wheel of a car, regardless of which actual wheel is installed at a given time. <i>ReplaceableLifespan</i> provides this timeless component but also can be used for other individuals that are replaceable outside systems e.g. the CEO of a company or the head of state of a nation.</li>
	<li>Extends <i>Timespans</i> to represent timestamps, periods, durations, and recurrences in a 4D-faithful manner, while ensuring interoperability with common computer standards such as ISO 8601.</li>
</ol>

## <a id="0413ea99-33f2-49f1-8418-3b75ee5ff050"></a>Where and When
![Where and When Diagram](diagrams/UML_ID_0413EA99_33F2_49f1_8418_3B75EE5FF050.png)

### IES elements in this diagram:

* [Actor](#91dc289a-74a8-40b9-b737-feaa7424bc6c)
* [Artefact](#221ba44e-7562-4b00-bb1d-7c246d738fe1)
* [isPartOf](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#b51571e4-8ac5-4387-bb47-ab110e15f586) (ies-top)
* [isTemporalPartOf](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#91245399-d5d7-4ad7-a8da-c0db2f9e4332) (ies-top)
* [LivingOrganism](#a2c20353-f683-4d31-a7dd-455813527f4b)
* [LivingSystem](#35ca2c27-e7a2-465a-b529-ab9afbb1b25c)
* [ParticularPeriod](#244a8229-b9b1-4a12-9d19-aa0eb090397e)
* [Period](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#d77a3301-53bb-4820-a86a-f7c6a0d4c9a4) (ies-top)
* [Person](#673a1da9-3a5d-4310-9752-f0899f31de5d)
* [PersonOrOrganization](#cc6c3605-ccf7-4f23-af4c-0be46f1fb5f5)
* [PlaceOnEarth](#55e04625-48ec-4b77-8150-4c8324594ad5)
* [State](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#885fc001-7738-47ab-8870-30d004a57180) (ies-top)
* [Timespan](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#b9900e87-e85c-4378-8afe-d3a5ef0168a0) (ies-top)

Because IES is a 4D ontology, it treats time and space - in fact, spacetime - in a unified way. If something happens entirely within a location, it is part of that location. If a person walks through a location, there is a temporal chunk of them that is part of that location. Similarly, if something happens in a particular period of time, it is part of that period of time. Everything we describe about physical entities use <i>State</i>, whether referring to properties that span an entire lifetime (e.g., a person's ethnicity) or to a brief interval (e.g., the color of their hair when they dyed it in teenhood). In IES-Core we call out whole-life states using specific subtypes of <i>State</i> like <i>Person</i> and <i>Vehicle</i>. They themselves are made up of many states, each representing a temporal part of the whole. 
In the example presented here, we articulate three different locations in Fred's life. These are three temporal parts of Fred - i.e. a different point in his life. The complete, lifelong Fred is represented by an instance of <i>Person</i>, while his three temporal parts are represented by <i>States</i>. In IES4 these would have been instances of <i>PersonState</i>, but IES-Core simplifies this: the relationship to the whole (a Person, in this case) implies the specific type of state (PersonState).


## <a id="fdb5987c-8a05-489a-867b-5a6a7eaafdeb"></a>Start and End
![Start and End Diagram](diagrams/UML_ID_FDB5987C_8A05_489a_867B_5A6A7EAAFDEB.png)

### IES elements in this diagram:

* [ActiveParticipation](#b3358483-a264-4412-9d00-ba82e3752cd7)
* [Arrival](#93ed6955-f6b9-4d4e-b174-10550153761a)
* [Artefact](#221ba44e-7562-4b00-bb1d-7c246d738fe1)
* [BirthState](#63855454-6ab8-44fb-b61e-83d442b44fd0)
* [Created](#0ab30909-6d5a-4ff0-8456-888c7204054e)
* [DeathState](#31b164c8-443c-4457-a4d3-eabed321fd93)
* [Departure](#9d283645-51ed-46ad-8cc5-284c372fcf12)
* [Destroyed](#a9ee8f29-2561-4b09-aec0-142de9beb778)
* [isAFinishOf](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#291c902a-0cac-467e-9c3a-ad8ee537cb3d) (ies-top)
* [isAStartOf](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#c939a967-d8a7-4a4b-bac3-ca1631a54b82) (ies-top)
* [isPartOf](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#b51571e4-8ac5-4387-bb47-ab110e15f586) (ies-top)
* [isTemporalPartOf](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#91245399-d5d7-4ad7-a8da-c0db2f9e4332) (ies-top)
* [LivingOrganism](#a2c20353-f683-4d31-a7dd-455813527f4b)
* [Participation](#b47636e7-e6c4-456f-b755-8ad164240a33)
* [State](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#885fc001-7738-47ab-8870-30d004a57180) (ies-top)

The starts and ends of an individual are special temporal parts of that individual. They are the portions of that individual that exist at its start and at its finish. These are temporal parts that relate to the whole using special forms of the <i>isTemporalPartOf</i> property - <i>isAStartOf</i> or and <i>isAFinishOf</i>. The naming of these relations - implying that they are one of many, is deliberate. From a 4D perspective a single entity can have multiple intervals that mark its beginning - for example Birth and Childhood are well understood starts of a person. Likewise, same goes for ends. While a person's life is considered at its end at death, we may also speak of an ending in terms of adulthood but equally or, sadly, in some cases, childhood or even at birth.
Generally, the temporal part which is either the start or end of a state is itself an instance of <i>State</i>, however there are special start states and end states we call out. They include <i>BirthState</i> and <i>DeathState</i> for <i>LivingOrganisms</i> like <i>Person</i>; <i>Departure</i> and <i>Arrival</i> for bounding the start and end of a moving individual (see Movement for more details) and; <i>Created</i> and <i>Destroyed</i> which is common for human-made individuals (<i>Artefacts</i>). <i>Created</i> and <i>Destroyed</i> states also are complimented by the Activities of <i>Create</i> and <i>Destroy</i> and allows the articulation of who was involved in the creation or destruction (see Lifecycle for more details).
The use of the <i>isAStartOf</i> and <i>isAFinishOf</i> relations in combination with the <i>after</i> relation allow complex temporal logic to be expressed using very simple constructs - e.g. states starting before others, ending before others, etc.

## <a id="3dcf73cb-fceb-4a67-9396-4b542f0ffcf1"></a>Time (1 of 2)
![Time (1 of 2) Diagram](diagrams/UML_ID_3DCF73CB_FCEB_4a67_9396_4B542F0FFCF1.png)

### IES elements in this diagram:

* [ArbitraryPeriod](#76f0e234-ca6e-40b7-905e-8d5c30f24209)
* [attribute](#4ac55554-9e8c-43a4-baf8-5cc912a6be07)
* [couple](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#85feafd9-50a0-42ea-9cc7-8dc7b055f47b) (ies-top)
* [duration](#482f061e-4262-40f8-87b9-b099d9ac7f7b)
* [endBoundOfSet](#20732e8a-a42b-4cf5-be38-c005a2be6b46)
* [hasICalRepresentation](#f624db5f-59ec-437f-97b2-e52a0306e074)
* [ICalRepresentation](#fb6ffbda-2dac-4524-920f-16d6bd69e109)
* [IntermittentTimespan](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#ed41858d-a919-4e57-9c60-e2333556c826) (ies-top)
* [isAFinishOf](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#291c902a-0cac-467e-9c3a-ad8ee537cb3d) (ies-top)
* [isAStartOf](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#c939a967-d8a7-4a4b-bac3-ca1631a54b82) (ies-top)
* [iso8601DurationRepresentation](#098e6261-4d32-475c-8de1-33daa558d478)
* [iso8601PeriodRepresentation](#75dbf1ee-2c1f-4131-95e2-1d476a1eae31)
* [isPartOf](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#b51571e4-8ac5-4387-bb47-ab110e15f586) (ies-top)
* [isRepresentedAs](#37400026-3e6b-4960-a8e8-832c55ddb10f)
* [isTemporalPartOf](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#91245399-d5d7-4ad7-a8da-c0db2f9e4332) (ies-top)
* [ParticularPeriod](#244a8229-b9b1-4a12-9d19-aa0eb090397e)
* [Period](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#d77a3301-53bb-4820-a86a-f7c6a0d4c9a4) (ies-top)
* [RecurringTimespan](#6b68585b-ab19-48a0-8254-1d6768f88833)
* [Representation](#a4a8f4f5-edc5-48a9-a926-024a25801f5f)
* [SelfConnectedState](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#40eb16bc-a0c9-4d17-bce2-e94c8d4249f1) (ies-top)
* [SelfDisconnectedState](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#0c7b7816-2469-49a3-bb1b-215591f1bf60) (ies-top)
* [SetOfStates](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#e25c3b00-4ca3-40f4-9443-15c9dc4ee972) (ies-top)
* [SetOfStatesWithParticularDuration](#0dea64c8-e003-488f-b9e6-a8178fc65be7)
* [SetOfTimeBoundedStates](#18182b3f-22e3-4682-a4ce-5bd09e6c3c09)
* [startBoundOfSet](#8343be41-469d-40b8-bff2-1c3b78488d6f)
* [State](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#885fc001-7738-47ab-8870-30d004a57180) (ies-top)
* [TemporallyIntermittentState](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#54795bb4-0a44-4837-ad45-2e51ede3dd2f) (ies-top)
* [TemporallyUninterruptedState](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#01fbe830-dc8b-4c9d-8cda-d8d2bfd22dfe) (ies-top)
* [Timespan](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#b9900e87-e85c-4378-8afe-d3a5ef0168a0) (ies-top)

The big advantage to a 4D ontology is that time is treated the same way as space. This allows complex temporal logic information to be expressed using very simple constructs. <i>Timespans </i>are treated like any other state -e.g. assembled with <i>isPartOf </i>relationships. Technically, <i>Timespans </i>only differ from other states in that they are all of the universe during a time interval, or put another way, temporal parts of the universe.
<i>Timespans </i>come in two major forms, continuous, uninterrupted stretches of time known as <i>Periods</i> and interrupted or gappy timespans which are known as <i>IntermittentTimespans</i>.
IES-Core also allows a <i>duration</i> to be specified even when the precise start and end are not known - e.g. we can specify a meeting lasted an hour and took place on a particular day, but we don't know what time it began and ended.

## <a id="7be3bcf2-11b5-42b9-9446-b35daba1be5d"></a>Time (2 of 2)
![Time (2 of 2) Diagram](diagrams/UML_ID_7BE3BCF2_11B5_42b9_9446_B35DABA1BE5D.png)

### IES elements in this diagram:


He we demonstrate with examples, how ParticularPeriods, ArbitraryPeriods, RecurringTimespans, and Durations are used.

ParticularPeriods: To prevent duplicate ParticularPeriods being created, the URI of each instance should reflect the ISO8601 datetime in Coordinated Universal Time (encoded without punctuation). So, for example, the URI for January 2008 would be http://iso8601.iso.org#200801. To enable querying the attribute <i>iso8601PeriodRepresentation</i> must also be provided. Its value shall be a literal string encoded in UTC (Coordinated Universal Time) but unlike the URI, it must be punctuated. For example: "2007-01-18T15:30:00"

ArbitraryPeriods: These are used for period of time that cannot be expressed directly as calendar dates. They are defined by specifying their start and end using ParticularPeriods. See the Astronomical Summer 2025 example provided.

RecurringTimespans: These support the expression of recurrences (e.g. "every Tuesday from 28 August 2018 to 2 October 2018" or "13:00 to 14:00 every day from 27 June 2016 to 2 October 2024"). RecurringTimespans are paired with a special form of Representation called ICalRepresentation which allows the expression of the complex recurrences using the iCal RDF ontology. Only three iCal RDF predicates shall be used in this regard: 
- ical:rrule defines the recurrence (e.g., FREQ=WEEKLY;INTERVAL=1;BYDAY=MO;UNTIL=20250930T000000Z)
ical:dtstart and ical:dtend define the start and end of the first known instance of the recurrence.
In the example provides these three properties together describe a recurring timespan of every Monday from 09:00 to 09:59.
A RecurringTimespan is bounded by start and end ParticularPeriods, similar to an ArbitraryPeriod. The end ParticularPeriod must align with the UNTIL value in the ical:rrule.

Durations: To represent the duration of a state, IES-Core uses SetOfStatesWithParticularDuration, of which the state is a member. A shown in the example, a meeting lasting 2 hours and 30 minutes is expressed as belonging to the set of all states with that duration. The URI for a SetOfStatesWithParticularDuration shall follow this pattern:
{{ies-core-namespace}}StateWithDuration{{xsd:duration-representation}}
For querying, the attribute <i>iso8601DurationRepresentation </i>must also be provided. Its value is an xsd:duration and shall match the one used in the URI.

## <a id="79be5410-50ed-4e9c-9592-304861a72139"></a>Activity and System
![Activity and System Diagram](diagrams/UML_ID_79BE5410_50ED_4e9c_9592_304861A72139.png)

### IES elements in this diagram:

* [Activity](#443e9eac-efa7-4a34-8299-27822a193d5d)
* [CoLocation](#57160f30-618c-4b30-b817-be952b309052)
* [couple](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#85feafd9-50a0-42ea-9cc7-8dc7b055f47b) (ies-top)
* [EndToEndActivity](#a72bc26a-54e4-4531-924e-9d2508ee358b)
* [FusionOfIntegralParts](#519227c7-5c84-4ae0-8e44-b6eeb29e4f58)
* [hasTheme](#e6fd0971-b0ef-48ec-a6a0-d0edb0e0c3ab)
* [HumanMadeSystem](#f6b05d87-5fd9-437d-b2b2-366407489912)
* [Installed](#9f9982b7-12c3-432a-b5cc-0195eb5708b1)
* [isPartOf](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#b51571e4-8ac5-4387-bb47-ab110e15f586) (ies-top)
* [isTemporalPartOf](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#91245399-d5d7-4ad7-a8da-c0db2f9e4332) (ies-top)
* [LivingSystem](#35ca2c27-e7a2-465a-b529-ab9afbb1b25c)
* [Participation](#b47636e7-e6c4-456f-b755-8ad164240a33)
* [PlaceOnEarth](#55e04625-48ec-4b77-8150-4c8324594ad5)
* [RegularSpacetimeExtent](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#dcb3f671-0fa3-4de6-b037-a011c432a087) (ies-top)
* [ReplaceableLifespan](#d71ca01c-58a9-48a5-b92c-589df7519f47)
* [State](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#885fc001-7738-47ab-8870-30d004a57180) (ies-top)
* [System](#a0cf4d1d-294d-41ca-8baa-b8bc12efe9b2)
* [Thing](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#27c6bcf1-9ffe-4172-ac2c-e32653b43014) (ies-top)

Activities and systems are treated in IES-Core as fusions (or the sum of) other states (<i>FusionOfIntegralParts</i>). 
In the case of <i>Activity </i>(<i>Event</i> in IES4), these are incidents in the world that are of interest e.g. business meetings, telephone calls, acts of war. They are the sum of temporal parts participating in the <i>Activity</i>, which we call out as a special form of <i>State</i> called <i>Participation</i>.
<i>System</i> is the fusion of dependant states of a whole (a system), which the system cannot exist without e.g. a motorized road vehicle - made up of an engine, a chassis and wheels or a person and their heart. Understanding a system's parts can be straight-forward at any given time, however that is complicated by changes over time. For example, a car's components, like its gearbox or tires, can be replaced when worn. When we replace a car's gearbox, it remains the same car, just with a different gearbox. BORO(TM) and 4D thinking clarifies this: the extent of the car contains a temporal part of one gearbox followed by the temporal part of another gearbox (and possibly multiple more during the car's existence). At any one time, the car overlaps with only one gearbox; but, over time, it overlaps with two (or more) gearboxes. Each gearbox has a temporal part, which IES-Core calls <i>Installed,</i> that are parts of the car.
Sometimes it is useful to call out the enduring part of a system e.g. the gearbox of a car whichever actual gearbox is installed at a given time. This is what we call a <i>ReplaceableLifespan</i>. A <i>ReplaceableLifespan</i> can be substituted or exchanged without altering the overall identity or functionality. Moreover, the identity of a <i>ReplaceableLifespan</i> can survive periods when nothing fulfils its purpose or role, i.e. its existence is not necessarily continuous.
In IES-Core, we instantiate this enduring, replaceable lifespan as both a <i>ReplaceableLifespan</i> and the class of <i>State</i> that is intended to be installed into it. For example, the replaceable gearbox part of a car is instantiated as both a <i>ReplaceableLifespan</i> and a Gearbox. <i>ReplaceableLifespan</i> can be used for other states that are replaceable outside systems e.g. the CEO of a company or the head of state of a nation.


## <a id="ca422cac-e649-4756-b763-03a81d8217fb"></a>Extending IES
![Extending IES Diagram](diagrams/UML_ID_CA422CAC_E649_4756_B763_03A81D8217FB.png)

### IES elements in this diagram:

* [category](#fb9df2ee-cbeb-4bf5-abd4-34405dc3bc52)
* [Thing](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#27c6bcf1-9ffe-4172-ac2c-e32653b43014) (ies-top)
* [Vehicle](#2a33309a-f899-469f-8133-db01cfdb5e68)

As with the previous version of IES, IES-Core allows the model to be extended to incorporate new concepts. IES4 allowed the extension of the ontology using RDF Schema which saw users add new classes or properties using subtypes of those found in IES4. The drawback of this approach was that data consumers needed to know the specification of each custom extension or, the data producer was obliged to instantiate instances as both a class/property in IES4 and a class in their extension.
While RDF Schema extensions are still possible in IES-Core they shall only be used when the extension introduces new semantics -for example, when a new class is required to capture relationships or attributes not in IES-Core or IES-Top. 
Historically, most IES extensions have been purely <i>taxonomic</i> - adding narrower categories of existing concepts (e.g., more specific types of Vehicle) without introducing additional semantics.
To better support this common use case, IES-Core now adopts <b>SKOS</b> (Simple Knowledge Organization System) -a lightweight RDF-based standard for controlled vocabularies such as glossaries and taxonomies.
SKOS will be used for extending IES in the following way:
<ol>
	<li><ol>
	<li>Taxonomic extensions to IES are to be defined as instances of skos:Concept.</li>
	<li>The skos:broader property is to be used to make a link from a skos:Concept to its parent IES class(es) (or another skos:Concept). skos:narrower shall not be used for links to IES classes - skos:broader already implies the inverse relationship and avoids extra handling for consumers.</li>
	<li>Instances remain typed using rdf:type, whose range must always be an IES class - even when an extension concept is associated.</li>
	<li>The ies:category - a property in the IES-Core ontology, shall be then used to link an instance of an IES class to a skos:Concept. This is what further defines it (taxonomically) as a new extension.</li>
</ol>
</li>
</ol>

This regime minimizes the burden on data consumers - regardless of any custom SKOS extensions, the rdf:type of every instance always resolves to an IES class that all consumers understand.


## <a id="58decf6f-1b09-42e6-89d8-3959b521b231"></a>Signs and Representations
![Signs and Representations Diagram](diagrams/UML_ID_58DECF6F_1B09_42e6_89D8_3959B521B231.png)

### IES elements in this diagram:

* [attribute](#4ac55554-9e8c-43a4-baf8-5cc912a6be07)
* [CharacterString](#f3b474cb-755e-4062-a714-f55b01e54924)
* [couple](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#85feafd9-50a0-42ea-9cc7-8dc7b055f47b) (ies-top)
* [hasAssociatedRepresentation](#9c14da25-c1a8-456e-aea9-37ea1c6e01ac)
* [inLanguage](#9881a5a7-ec98-461f-a1a3-b7e2b2cfbd7d)
* [inRepresentation](#79f72fb1-6350-4761-96c8-f6d1358566f6)
* [isRepresentedAs](#37400026-3e6b-4960-a8e8-832c55ddb10f)
* [Language](#33330343-4547-4cf1-9277-f2eb5548724f)
* [RegularSpacetimeExtent](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#dcb3f671-0fa3-4de6-b037-a011c432a087) (ies-top)
* [Representation](#a4a8f4f5-edc5-48a9-a926-024a25801f5f)
* [RepresentationScheme](#f014d221-b422-4776-bffa-21d53afde0c6)
* [representationValue](#344e42f1-2ac3-4fe8-bf30-c78285944484)
* [SetOfCharacterStrings](#fec11cc7-b62f-42fc-806b-c45c2d026021)
* [SetOfRegularSpacetimeExtents](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#0c4a5ca9-a706-4653-ab55-69d2fcab0d23) (ies-top)
* [SetOfRepresentations](#7814f7f3-b1f9-4bee-a35d-82eff80d1f3c)
* [SetOfSetOfRegularSpacetimeExtents](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#33a6e9f9-54b5-4045-8733-ce821d972c6f) (ies-top)
* [SetOfSetOfSigns](#bb9fd5e2-98d1-4690-b8c8-08796fdae208)
* [SetOfSetOfStates](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#44a34647-ea2f-4635-8dd4-9e48008a85af) (ies-top)
* [SetOfSigns](#4e054f55-b874-4f4d-b5f3-30963d987a3e)
* [SetOfStates](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#e25c3b00-4ca3-40f4-9443-15c9dc4ee972) (ies-top)
* [Sign](#0600cef2-32e9-4cbd-899a-1319379aebab)
* [State](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#885fc001-7738-47ab-8870-30d004a57180) (ies-top)
* [Thing](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#27c6bcf1-9ffe-4172-ac2c-e32653b43014) (ies-top)

<i>Signs</i> are <i>States</i> that symbolize or refer to other <i>Things</i>. They can take many forms: a spoken or written word, a drawing, a printed symbol, or any other communicative mark. In most situations we are not concerned with individual instances of a sign. For example, no single occurrence of the word "IES" in this document, on its own represents the IES ontology. Rather, any occurrences -whether printed on paper, scribbled in a notebook, or stored digitally, conveys the reference. For this reason, the use of SetOfSigns, or more specifically Representations are more useful. An exception might be a specific, unique sign (for example, graffiti on a particular vehicle) where that single occurrence is significant. This differentiation between individual instances of a sign and the collection is useful in regards to documents (See Document for more details).
Sometimes it is important to establish arbitrary categories of Representation - such as "pictures of kittens" or "educational films". A <i>SetOfRepresentations</i> can be used to collect together all Representations of similar content.

## <a id="f9eac7d7-f1dd-422b-a80e-fb97ace0a84b"></a>Names and Identifiers
![Names and Identifiers Diagram](diagrams/UML_ID_F9EAC7D7_F1DD_422b_A80E_FB97ACE0A84B.png)

### IES elements in this diagram:

* [attribute](#4ac55554-9e8c-43a4-baf8-5cc912a6be07)
* [couple](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#85feafd9-50a0-42ea-9cc7-8dc7b055f47b) (ies-top)
* [Extent](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#7f27c6ff-b0db-4267-8513-cd77b1dfc36e) (ies-top)
* [hasName](#d6ae651c-2252-47ff-85b9-848d14a8ab26)
* [Identifier](#4357d08f-93d3-4e09-b816-df7226360339)
* [InformationProcessingSystem](#b0166f18-6edd-4ec3-bfe2-f19db449e5c1)
* [inRepresentation](#79f72fb1-6350-4761-96c8-f6d1358566f6)
* [isIdentifiedBy](#53f6c6c7-1dab-408b-98f3-162e7c72f95a)
* [isRepresentedAs](#37400026-3e6b-4960-a8e8-832c55ddb10f)
* [Name](#53e385f5-19e0-431a-970f-e49f3f6e6680)
* [NamingScheme](#a8c23395-92c8-4f26-9b16-e4103d40656c)
* [PersonOrOrganization](#cc6c3605-ccf7-4f23-af4c-0be46f1fb5f5)
* [RegularSpacetimeExtent](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#dcb3f671-0fa3-4de6-b037-a011c432a087) (ies-top)
* [Representation](#a4a8f4f5-edc5-48a9-a926-024a25801f5f)
* [RepresentationScheme](#f014d221-b422-4776-bffa-21d53afde0c6)
* [representationValue](#344e42f1-2ac3-4fe8-bf30-c78285944484)
* [schemeMasteredIn](#08f7bc6a-0df3-4bae-8cd9-5eb21e3f6ff1)
* [schemeOwner](#20d7d2a7-0b41-417a-afab-9ecb97dc710e)
* [SetOfCharacterStrings](#fec11cc7-b62f-42fc-806b-c45c2d026021)
* [SetOfNames](#49585484-74e3-4ce1-98e3-12cc89379a35)
* [SetOfRepresentations](#7814f7f3-b1f9-4bee-a35d-82eff80d1f3c)
* [SpacetimeExtent](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#77bb5948-c5bf-4cc2-b6dc-b7ffe413adf5) (ies-top)
* [State](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#885fc001-7738-47ab-8870-30d004a57180) (ies-top)
* [Thing](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#27c6bcf1-9ffe-4172-ac2c-e32653b43014) (ies-top)

One of the most common uses of <i>Representations</i> in the world are <i>Names</i> and <i>Identifiers</i>. IES allows for multiple Names and Identifiers to be assigned to any given <i>Thing</i>.
Names and Identifiers belong to <i>NamingSchemes</i> - this allows us to give context when a <i>Thing </i>has more than one <i>Name</i> or <i>Identifier</i>.


## <a id="aba20bac-eae4-4a59-8772-e34a670e6042"></a>Characteristics and Measures
![Characteristics and Measures Diagram](diagrams/UML_ID_ABA20BAC_EAE4_4a59_8772_E34A670E6042.png)

### IES elements in this diagram:

* [allHaveCharacteristic](#c17aaa45-7699-42c1-86d3-2ad01d0209ba)
* [Characteristic](#2085ee5c-09ce-4467-bc60-5bb5c7af4f02)
* [Color](#2fe15680-2107-4262-8c83-5ddd4be22312)
* [couple](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#85feafd9-50a0-42ea-9cc7-8dc7b055f47b) (ies-top)
* [Extent](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#7f27c6ff-b0db-4267-8513-cd77b1dfc36e) (ies-top)
* [hasCharacteristic](#b7999e75-fa09-441a-b62d-b9bc3a97cf85)
* [hasQuantity](#6f9353e2-2cfa-4017-a2af-3359ad131039)
* [isRepresentedAs](#37400026-3e6b-4960-a8e8-832c55ddb10f)
* [Measure](#39c677c9-089d-48ea-bc7e-dbfc894282ca)
* [RegularSpacetimeExtent](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#dcb3f671-0fa3-4de6-b037-a011c432a087) (ies-top)
* [Representation](#a4a8f4f5-edc5-48a9-a926-024a25801f5f)
* [SetOfRegularSpacetimeExtents](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#0c4a5ca9-a706-4653-ab55-69d2fcab0d23) (ies-top)
* [SpacetimeExtent](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#77bb5948-c5bf-4cc2-b6dc-b7ffe413adf5) (ies-top)
* [Thing](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#27c6bcf1-9ffe-4172-ac2c-e32653b43014) (ies-top)

Characteristics are used to articulate properties of a <i>RegularSpacetimeExtent </i>that are qualitative or quantitative, the latter being a <i>Measure</i>. IES-Core adopts the QUDT ontology to model specific measures, measure ranges and associated units. 
Because QUDT is highly flexible, IES-Core mandates a more explicit modelling pattern in which the property being measured (<i>qudt:Quantity </i>and its<i> qudt:QuantityKind</i>) is separate from its value (<i>qudt:QuantityValue</i>). This allows for the same measure to have more than one value with different units of measure (e.g. 1kg and 2.2lbs).
Characteristics and measures can be applied to a <i>RegularSpacetimeExtent</i> and, in most cases, to a <i>State</i>. They may also be attached to a <i>SetOfRegularSpacetimeExtents</i> (or <i>SetOfStates</i>) when every member shares the same property -for example, all London buses being red. 


## <a id="cbe62e9d-537c-4f33-a2db-9679c2058565"></a>Disposition
![Disposition Diagram](diagrams/UML_ID_CBE62E9D_537C_4f33_A2DB_9679C2058565.png)

### IES elements in this diagram:

* [allHaveDisposition](#b6ac8bf8-1060-4fea-b00b-8ad509df69e9)
* [Capability](#36f517d6-27ea-47f0-a8aa-4f92deffd333)
* [Disposition](#3a8d029d-e43d-4a16-a220-ee8b4b802aa4)
* [isDisposedTo](#6cedcd94-0f0c-4407-a2d0-cb7a0bc91ea2)
* [LanguageProficiency](#72dabead-12c8-459f-bfba-7dc588c8dfea)
* [SetOfPersons](#a368032e-957e-46de-adba-535d9062b8e2)
* [SetOfStates](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#e25c3b00-4ca3-40f4-9443-15c9dc4ee972) (ies-top)
* [Skill](#90de0c27-8ee7-4e15-92a5-031319613db5)
* [State](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#885fc001-7738-47ab-8870-30d004a57180) (ies-top)
* [Tendency](#6580ef28-1512-4ed7-b321-75e5ecea670a)

A disposition is about a state's capability or tendency to do something or to exhibit a property. It may be that the state has never actually done the thing it is capable of (<i>Capability</i>) - e.g. an aircraft capable of Mach 2 but that has not yet flown that fast. Similarly, a person may have a <i>Tendency</i> towards violence based just on what they say and threaten to do but may not have been violent.
Dispositions are managed in IES-Core using <i>Disposition</i> -a set that collects all states that share the same disposition (e.g. all aircraft capable of Mach 2).

## <a id="9382b5ff-d811-4425-977d-ceab0b83fb19"></a>Stuff and Count
![Stuff and Count Diagram](diagrams/UML_ID_9382B5FF_D811_4425_977D_CEAB0B83FB19.png)

### IES elements in this diagram:

* [attribute](#4ac55554-9e8c-43a4-baf8-5cc912a6be07)
* [Extent](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#7f27c6ff-b0db-4267-8513-cd77b1dfc36e) (ies-top)
* [finiteMembershipCount](#e2e5cdbf-f48f-4f53-b277-9563af930d3f)
* [FiniteSetOfExtents](#8df90785-8066-4e37-a8ff-64d4232cf266)
* [SetOfExtents](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#805df273-fd65-4ed5-becb-621f5b16042c) (ies-top)
* [Stuff](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#0f8a7a2e-896c-4b09-afde-f63807bdc767) (ies-top)
* [Vehicle](#2a33309a-f899-469f-8133-db01cfdb5e68)

There are times where we want to talk about sets of extents without having to instantiate every individual extent as an instance. Instead, we want to just provide a count of the members of the set e.g. the number of cars in the set parked at Acacia Avenue. Such sets are instances of <i>FiniteSetOfExtents</i> where the count is provided using the attribute <i>finiteMembershipCount.</i>
In the illustrated example, to get the set of vehicles parked at Acacia Avenue, we create a subClassOf of the set of Vehicle. This gives us a specific subset of vehicles parked at Acacia Avenue at a time. This subclass is also an instance of <i>FiniteSetOfExtents</i> allowing us to assign <i>57</i> as its <i>finiteMembershipCount</i>.
There are physical things in the world that are difficult to call out as separate individuals due to their high divisibility - any division of them yields the same type of thing. For example, water in a swimming pool, sand on a beach or the walls and floors of a building. <i>Stuff</i> allows us to talk about these highly divisible or generally uncountable things.


## <a id="d169e6c9-8611-4dd0-85e5-d86967c8672e"></a>Similarity and The Same
![Similarity and The Same Diagram](diagrams/UML_ID_D169E6C9_8611_4dd0_85E5_D86967C8672E.png)

### IES elements in this diagram:

* [isImproperPartOf](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#a46e9e64-6238-42d3-96ab-e0ab6c532636) (ies-top)
* [isPartOf](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#b51571e4-8ac5-4387-bb47-ab110e15f586) (ies-top)
* [SetOfStates](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#e25c3b00-4ca3-40f4-9443-15c9dc4ee972) (ies-top)
* [SetOfUniverseMates](#3f29e849-d48b-43ad-8d3c-0dfd553e7625)
* [similarState](#d145d3ef-5d69-4ecd-97ba-47dabd663bb5)
* [SimilarUniverseMates](#7a24f038-9167-45b3-91c5-7f4ac9729d53)
* [State](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#885fc001-7738-47ab-8870-30d004a57180) (ies-top)

Most of the time with non-4D approaches, things that are deemed to be the same, are often, in a 4D-sense, just two states of the same whole-life individual or just two identifiers for the same individual. 
The 4D (extensional) approach gives us a criterion for identifying if two things are genuinely the same - if they occupy precisely the same space at the same time (the same spacetime), they are the SAME THING. Ideally this is reflected in our data, if two things are the same, there should only be one instance. That said, in rare circumstances (usually when data arrives from more than one place), if two things genuinely are the same in a 4D-sense, then, if possible, these should be merged into one, and their original identifiers kept. If not, and when all other approaches are not possible, then the <i>isImproperPartOf</i> property may be used. This relationship is also used when a part is exactly the same as the whole. E.g. A <i>Meeting </i>with a single <i>Attendance </i>part - the attendee's participation is the full spatiotemporal extent of the meeting.
<i>SimilarUniverseMates</i> captures a specific similarity shared by a small number of states rather than a trait found in a larger proportion of a given population. For example, two persons who resemble each other. It is important to distinguish a <b>Similarity</b> from a <b>Characteristic</b>. If a property applies to a large population of that type e.g. vehicle color or person hairstyle then that is a Characteristic not a Similarity. States are linked to an instance of <i>SimilarUniverseMates</i> using the <i>similarState</i> property.


## <a id="deb8172a-8c96-43bc-92f8-4e1d743224fb"></a>Attributes
![Attributes Diagram](diagrams/UML_ID_DEB8172A_8C96_43bc_92F8_4E1D743224FB.png)

### IES elements in this diagram:

* [attribute](#4ac55554-9e8c-43a4-baf8-5cc912a6be07)
* [Thing](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#27c6bcf1-9ffe-4172-ac2c-e32653b43014) (ies-top)

Attributes can be applied to any <i>Thing</i>.

Attributes are RDF properties (specifically, OWL datatype properties). In almost all cases, these literals will be typed by any XML Schema simple datatype - e.g. xsd:string, xsd:double, xsd:dateTime, etc. (refer to W3C XML Schema specification for the complete list).

Attributes are used sparingly in IES-Core and generally serve as convenient shortcuts for more complex 4D constructs. Whenever an Attribute appears in the model, it reflects a pragmatic decision to simplify implementation while acknowledging that a fuller, more detailed 4D structure exists behind it.

## <a id="f210348a-622d-4fcd-93b1-4445beb53ff2"></a>Source Reference
![Source Reference Diagram](diagrams/UML_ID_F210348A_622D_4fcd_93B1_4445BEB53FF2.png)

### IES elements in this diagram:

* [couple](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#85feafd9-50a0-42ea-9cc7-8dc7b055f47b) (ies-top)
* [isRepresentedAs](#37400026-3e6b-4960-a8e8-832c55ddb10f)
* [Representation](#a4a8f4f5-edc5-48a9-a926-024a25801f5f)
* [Thing](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#27c6bcf1-9ffe-4172-ac2c-e32653b43014) (ies-top)

At times it is important to identify the source of information about a <i>Thing</i> in our data. The key relationship here is <i>isRepresentedAs</i>, from the Representation pattern, which asserts that a <i>Representation</i> (e.g., a document, video, or image) conveys something about a <i>Thing</i>.
In some cases, however, we need to be more precise - for example, to indicate that a particular <i>Representation</i> is the source of the information about a <i>Thing</i>. To support this, IES-Core adopts the use of the <i>source</i> relation from the DC Terms ontology which we have grounded within the IES-Core ontology as a sub-property of <i>isRepresentedAs.</i>
Finally,<b><i> </i></b><i>Representations</i> themselves can be organized into larger structures using the <i>inRepresentation</i> relationship.

## <a id="2d551fc7-99e0-44d4-940f-e9980de110ae"></a>Living Organism
![Living Organism Diagram](diagrams/UML_ID_2D551FC7_99E0_44d4_940F_E9980DE110AE.png)

### IES elements in this diagram:

* [BirthState](#63855454-6ab8-44fb-b61e-83d442b44fd0)
* [DeathState](#31b164c8-443c-4457-a4d3-eabed321fd93)
* [hasSex](#d2c21f1c-52d8-401f-aa8f-369231968235)
* [LivingOrganism](#a2c20353-f683-4d31-a7dd-455813527f4b)
* [SetOfLivingOrganisms](#d2e0d19c-d606-4a06-8170-c680ec9734ce)
* [Sex](#310edd2b-0086-4fc7-ba59-46ac001b0ebf)
* [State](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#885fc001-7738-47ab-8870-30d004a57180) (ies-top)

A <i>LivingOrganism</i> is a state made up of cells, which uses genes and chemistry to sustain itself, requires energy, and evolves over time. The spatiotemporal extent of an instance of a living organism is bound from its <i>BirthState</i> to its <i>DeathState</i>. These states can be used to indicate the location and time of birth and death of a <i>LivingOrganism </i>respectively.

## <a id="088dcb60-cec5-4ed8-a9c2-5b1ff7fde43c"></a>Human-made Artefact
![Human-made Artefact Diagram](diagrams/UML_ID_088DCB60_CEC5_4ed8_A9C2_5B1FF7FDE43C.png)

### IES elements in this diagram:

* [Artefact](#221ba44e-7562-4b00-bb1d-7c246d738fe1)
* [Create](#45077eab-0722-43ab-a74b-3f5266739752)
* [Created](#0ab30909-6d5a-4ff0-8456-888c7204054e)
* [Creator](#4d497045-7245-4ab9-8b9a-3c315cc98211)
* [Destroy](#848b8a17-00e1-4b76-8246-cb03ad1763bd)
* [Destroyed](#a9ee8f29-2561-4b09-aec0-142de9beb778)
* [Identifier](#4357d08f-93d3-4e09-b816-df7226360339)
* [Name](#53e385f5-19e0-431a-970f-e49f3f6e6680)
* [Organization](#e09d8f52-5b28-4ee6-af3a-935467b8dc45)
* [PartNumber](#741940e7-e8c9-4ac5-84d5-587edf94316a)
* [SerialNumber](#ae5d82ec-1024-4f49-ad0d-f7cf7486a296)
* [State](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#885fc001-7738-47ab-8870-30d004a57180) (ies-top)

An <i>Artefact</i> is a human-made state. The activities of their lifecycle from creation to destruction can be articulated using <i>LifecycleActivity</i> (see the Lifecycle pattern). This is useful to articulate the creator(s) or manufacturer(s) of an <i>Artefact</i>.


## <a id="9af0242c-d01a-44de-a965-cd93454b4e7f"></a>Location
![Location Diagram](diagrams/UML_ID_9AF0242C_D01A_44de_A965_CD93454B4E7F.png)

### IES elements in this diagram:

* [Address](#b03bbd70-d5f4-48e6-84f2-cb5bbfe1c6ed)
* [Country](#4df30ff1-e3cd-4029-82bd-7c826529bada)
* [Facility](#84c679a1-d3d3-45f3-8764-46ba14b5f242)
* [FirstLineOfAddress](#97d37b17-3e40-457b-94d8-2528697b3064)
* [GeodeticPlace](#d582e991-d08e-4a36-b98d-45a51013fb36)
* [GeographicFeature](#5794c9d0-2074-4b6c-91e8-ae1c647b866f)
* [GeoIdentity](#10996e21-6210-474c-8ad9-a2a2e2302ccc)
* [hasGeodeticCounterpart](#061672b0-2455-451f-9a39-7743b4fb48d3)
* [Identifier](#4357d08f-93d3-4e09-b816-df7226360339)
* [inCRS](#3ed47126-05ca-461e-bb4f-bd62bfe66cfe)
* [ISO3166_1Alpha_3](#64a956ae-f567-458a-b64c-9204311970ea)
* [isPartOf](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#b51571e4-8ac5-4387-bb47-ab110e15f586) (ies-top)
* [LineOfAddress](#e26d69e3-1586-4e97-8ba7-bf38db8283ce)
* [OSGridReference](#72710367-542e-48c1-bf36-e3552f80d6fe)
* [PartOfFacility](#22ff57c4-8d8e-4dd9-9a13-c1bf545a76b5)
* [PlaceOnEarth](#55e04625-48ec-4b77-8150-4c8324594ad5)
* [PostalCode](#5aa9b0b5-3219-4d62-b41a-9f3452c8b831)
* [RealEstate](#3d107859-1c19-4568-9d2f-2a4f2a9e4650)
* [RegionOfCountry](#eb604fc5-9503-4dcb-aa73-e88eab5aad0d)
* [relationshipBetweenStates](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#4f36c24c-39a3-472d-94c3-b2bbd48f951f) (ies-top)
* [relationshipBetweenUniverseMates](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#030e8b68-77eb-4013-bd03-33198a229c83) (ies-top)
* [RoomNumber](#327f0797-a422-4456-806c-5aaa1e954f29)
* [SetOfCRSPlaces](#09d717ce-d867-424f-ab02-906723e41f82)
* [SetOfGeodeticPlaces](#4af4cc56-f44f-4578-939c-0df62e3027ae)
* [SetOfStates](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#e25c3b00-4ca3-40f4-9443-15c9dc4ee972) (ies-top)
* [State](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#885fc001-7738-47ab-8870-30d004a57180) (ies-top)
* [TOID](#36d10e0e-9301-4295-ad6d-16ef5f9ea82a)

As set out in <i>Where and When</i>, if something happens within a location, it is part of that location, and if a person walks through a location, there is a temporal chunk of them that is part of that location. Likewise, if a person is traveling in a car, there is a temporal part of them that is part of the car. Being somewhere is therefore a matter of parts and wholes, asserted with <i>isPartOf</i>, and both the thing located and the place it is in are <i>States</i>.

Here we focus on the locations that are notionally considered "not moving" or, to be more precise, not moving relative to something else, e.g. countries, cities and coordinate points. To support locations that are static relative to something, we have two types of <i>place </i>in IES:

1. <b>PlaceOnEarth</b>: covering common notions of place, e.g. countries, cities, continents and buildings; and
2. <b>GeodeticPlace</b>: covering points, lines, areas and volumes that are at rest relative to a frame of reference, such as the places of a coordinate reference system.

A <i>PlaceOnEarth </i>is a physical chunk of the Earth - land, airspace, the ground beneath, or a combination of these - that provides a useful subdivision for locating other states within. It need not be in one piece: an economic area can be scattered.

A <i>GeodeticPlace </i>is what a coordinate, a line on a map or a boundary polygon picks out: a chunk of the world that stays put relative to something we have agreed to treat as fixed, such as the Earth as a whole, one of its tectonic plates, or the Moon. Because it is tied to that frame of reference rather than to whatever happens to be there, it is not the kind of thing that moves or changes.

Two relations therefore do the work of locating things, and they should not be confused. <i>isPartOf</i> says that a state is genuinely within a place: a meeting is part of the room it is held in, and a lorry crossing France is, for that stretch of its journey, part of France. <i>hasGeodeticCounterpart </i>says that a geodetic place stands in for where a state is, without claiming that the state is part of it: the counterpart may be smaller than the state, as a point is, or larger, as a bounding box is. A geodetic counterpart is always an approximation, e.g. a point for where a ship is reported to be, or the grid square an aircraft is said to be flying over. A state can have more than one if the data has them at several levels of detail. Attach the geometry to the state it approximates: a building can be given its geometry directly, while a moving aircraft gets one per position report, each report being a temporal part of the aircraft.

This is how GeoSPARQL 1.1, the Open Geospatial Consortium (OGC) standard for geospatial linked data, has been integrated with IES: a <i>geo:Geometry</i> is a <i>GeodeticPlace</i> and <i>geo:hasGeometry</i> is a <i>hasGeodeticCounterpart</i>, so GeoSPARQL data can be used directly in IES, with <i>geo:Geometry</i> instances associated with states using <i>geo:hasGeometry</i>. Note, as of RC2, we have not explicitly defined how GeoSPARQL's <i>geo:Feature</i> relates to the rest of IES: we are still working through the details and will be updating this area of the ontology for RC3. For now, the <i>rdfs:domain</i> for <i>geo:hasGeometry</i> implies that states are also features.

Every geometry must say which coordinate reference system (CRS) its coordinates are in. GeoSPARQL currently puts the CRS URI at the front of the WKT literal; IES also links the geometry to the CRS with <i>inCRS</i>, so that the CRS is a node that can be queried. This latter approach mirrors a proposed update to GeoSPARQL for linking a geometry to its coordinate reference system; when GeoSPARQL publishes it, <i>inCRS </i>will be swapped for the GeoSPARQL property.

## <a id="e92412a1-25ed-4292-b471-da70de7ed415"></a>Document
![Document Diagram](diagrams/UML_ID_E92412A1_25ED_4292_B471_DA70DE7ED415.png)

### IES elements in this diagram:

* [aCopyOf](#afb98a78-7f58-4a5a-9cc0-f140811bccd5)
* [Artefact](#221ba44e-7562-4b00-bb1d-7c246d738fe1)
* [couple](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#85feafd9-50a0-42ea-9cc7-8dc7b055f47b) (ies-top)
* [documentedBy](#df65005d-f603-4d63-ac78-b8ac8b4b6d74)
* [DocumentFormat](#000c5bd1-f02a-4350-a129-9574e3e9d8f3)
* [DocumentSection](#33903533-ff0f-4421-95cc-b57f8508c07e)
* [endBoundOfSet](#20732e8a-a42b-4cf5-be38-c005a2be6b46)
* [format](#b7bc6bf3-ac03-49a7-8f2f-65f91d969c5b)
* [formatOfIndividualDocument](#f727b70f-3339-4eaa-a048-9bf9b73434b0)
* [Identifier](#4357d08f-93d3-4e09-b816-df7226360339)
* [IndividualDocument](#54a8e3be-4b61-4362-92f2-3fb021dcd970)
* [IndividualDocumentID](#83bc3d7e-2609-473c-8ab8-194c531031ab)
* [isRepresentedAs](#37400026-3e6b-4960-a8e8-832c55ddb10f)
* [Name](#53e385f5-19e0-431a-970f-e49f3f6e6680)
* [ParticularPeriod](#244a8229-b9b1-4a12-9d19-aa0eb090397e)
* [PersonOrOrganization](#cc6c3605-ccf7-4f23-af4c-0be46f1fb5f5)
* [published](#ddef4a69-71a5-490f-98ce-6e55f8298feb)
* [Representation](#a4a8f4f5-edc5-48a9-a926-024a25801f5f)
* [SetOfIndividualDocuments](#a2c3a0dc-2f0d-46ec-9e7e-b7ad443397fc)
* [SetOfStates](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#e25c3b00-4ca3-40f4-9443-15c9dc4ee972) (ies-top)
* [SetOfTimeBoundedStates](#18182b3f-22e3-4682-a4ce-5bd09e6c3c09)
* [startBoundOfSet](#8343be41-469d-40b8-bff2-1c3b78488d6f)
* [Thing](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#27c6bcf1-9ffe-4172-ac2c-e32653b43014) (ies-top)
* [Title](#53d0d18a-d2da-41fd-bd59-9092874411bd)
* [VersionNumber](#b9acf20b-311c-4be0-bfd4-a86912c80692)
* [versionOf](#3f57b7ac-28b9-445d-bb0b-fe4405a6c933)
* [VersionOfDocument](#c49821cb-0b40-4cbd-835e-557fdd018663)
* [WorkOfDocumentation](#068fd872-409b-4565-8ea3-00d9a515ec60)

IES makes a clear distinction between a specific, individual copy of a document, or just the document in general (of which there may be many copies, written, printed, digitally stored etc.). For example, without this distinction it can be unclear whether "War and Peace" refers to the literary work itself or to a particular personal copy of the book. <i>WorkOfDocumentation </i>provides the general case set of documents of a certain form and <i>IndividualDocument</i> supports the particular instance of a document. In most cases, WorkOfDocumentation will be used. However, when the focus is on a particular instance (e.g. forensics, evidence, or historical interest), IndividualDocument should be used. The <i>IndividualDocument</i> can be linked to the <i>WorkOfDocumentation</i> it is an instance of using the <i>aCopyOf</i> property. IES-Core uses the Dublin Core Terms properties <i>creator</i> and <i>publisher</i> to specify the author and publisher of <i>WorkOfDocumentation</i>.

## <a id="47ba2ddf-565b-41e1-9387-514f930a6237"></a>Ticket
![Ticket Diagram](diagrams/UML_ID_47BA2DDF_565B_41e1_9387_514F930A6237.png)

### IES elements in this diagram:

* [aCopyOf](#afb98a78-7f58-4a5a-9cc0-f140811bccd5)
* [Artefact](#221ba44e-7562-4b00-bb1d-7c246d738fe1)
* [IndividualDocument](#54a8e3be-4b61-4362-92f2-3fb021dcd970)
* [IndividualTicket](#ae8d0d1f-ca26-427d-a09c-c76187aeb127)
* [Ticket](#068b5b19-170e-4766-959d-2e00e412b568)
* [WorkOfDocumentation](#068fd872-409b-4565-8ea3-00d9a515ec60)

A <i>Ticket </i>is an <i>WorkOfDocumentation </i>that authorises access to an <i>Activity </i>- e.g. a travel service, entertainment event etc. There are to be used with the Entitlement and Ownership pattern to articulate the Activities or Entitlements they grant access to. In the modern age, there can be multiple copies of the same ticket (<i>IndividualTickets</i>), either printed out or stored on one or many digital devices. The Entitlement pattern assumes that while there can be multiple copies of a ticket, it is normally just one or a few of those individual tickets that grant access.

## <a id="7782e49b-2f99-4ecd-9004-edee21511b5e"></a>System


### <a id="4f034e11-1204-44ad-9aec-964a5606aed9"></a>Person
![Person Diagram](diagrams/UML_ID_4F034E11_1204_44ad_9AEC_964A5606AED9.png)

#### IES elements in this diagram:

* [Accent](#f07caca3-30f9-45ac-b35a-d53854355196)
* [Actor](#91dc289a-74a8-40b9-b737-feaa7424bc6c)
* [BirthState](#63855454-6ab8-44fb-b61e-83d442b44fd0)
* [Characteristic](#2085ee5c-09ce-4467-bc60-5bb5c7af4f02)
* [DeathState](#31b164c8-443c-4457-a4d3-eabed321fd93)
* [Ethnicity](#ae3d9f2d-2616-4b33-bc0a-360a947bfefc)
* [FusionOfIntegralParts](#519227c7-5c84-4ae0-8e44-b6eeb29e4f58)
* [Gender](#dbe3554a-c118-4520-8966-7a1658f8da01)
* [GivenName](#499125cc-b0fa-4f75-983e-bfdf36942efb)
* [hasEthnicity](#4495f6db-149a-4866-b2d3-ceed4324ff1d)
* [hasIdentifiedGender](#0c0a078a-70ef-4f0d-9841-3a3a6a7171e2)
* [hasQuantity](#6f9353e2-2cfa-4017-a2af-3359ad131039)
* [hasSex](#d2c21f1c-52d8-401f-aa8f-369231968235)
* [hasSkill](#ee39e108-9618-4d52-9e32-e4b4382aef4a)
* [Language](#33330343-4547-4cf1-9277-f2eb5548724f)
* [LanguageProficiency](#72dabead-12c8-459f-bfba-7dc588c8dfea)
* [LivingOrganism](#a2c20353-f683-4d31-a7dd-455813527f4b)
* [LivingSystem](#35ca2c27-e7a2-465a-b529-ab9afbb1b25c)
* [Measure](#39c677c9-089d-48ea-bc7e-dbfc894282ca)
* [Name](#53e385f5-19e0-431a-970f-e49f3f6e6680)
* [Nation](#8adf110d-ef60-4f98-8d29-bdb92ac83537)
* [Nickname](#689655c6-d1ed-454a-ad88-cddd7e34668c)
* [Organization](#e09d8f52-5b28-4ee6-af3a-935467b8dc45)
* [Person](#673a1da9-3a5d-4310-9752-f0899f31de5d)
* [PersonName](#7f24585b-f372-4e3b-86c8-c15c702252d7)
* [PersonOrOrganization](#cc6c3605-ccf7-4f23-af4c-0be46f1fb5f5)
* [PersonTitle](#b42cfb5b-1501-4d8d-9a14-5e21286fc371)
* [RegionalConstituency](#de6b8201-3ff0-4dba-9b2a-01bb02dc6ec3)
* [SetOfLivingOrganisms](#d2e0d19c-d606-4a06-8170-c680ec9734ce)
* [SetOfPersons](#a368032e-957e-46de-adba-535d9062b8e2)
* [SetOfStates](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#e25c3b00-4ca3-40f4-9443-15c9dc4ee972) (ies-top)
* [Sex](#310edd2b-0086-4fc7-ba59-46ac001b0ebf)
* [Skill](#90de0c27-8ee7-4e15-92a5-031319613db5)
* [spokenLanguage](#4efe40ac-08c0-40b7-bc68-b11d0306ee78)
* [State](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#885fc001-7738-47ab-8870-30d004a57180) (ies-top)
* [Surname](#ee38c8df-437f-46cc-92f5-45bd93724afe)
* [System](#a0cf4d1d-294d-41ca-8baa-b8bc12efe9b2)

This diagram covers people, and people pretending to be other people (aliases). Most personal attributes belong to a temporal part of a <i>Person</i>, as they are things that can change throughout the person's life. There are properties that cannot change e.g. their <i>Ethnicity</i> and their <i>Sex</i>. 
Like all <i>LivingOrganisms, t</i>wo special states are identified - <i>BirthState</i> and <i>DeathState</i> which bound the lifespan of a person and can be used to identify the location and date of birth as well as location and date of death.
In IES-Core the associations of a <i>Person</i> to their nationality, religion or employee are done using <i>isPartOf</i> properties to a <i>Nation</i>, <i>Religion</i> or <i>Organization</i> respectively.

### <a id="ee1b43fc-5dc3-4d3e-89c5-823796afb292"></a>Organization
![Organization Diagram](diagrams/UML_ID_EE1B43FC_5DC3_4d3e_89C5_823796AFB292.png)

#### IES elements in this diagram:

* [Actor](#91dc289a-74a8-40b9-b737-feaa7424bc6c)
* [Alliance](#1804b042-b78c-48b9-8d52-c872689ffdeb)
* [Artefact](#221ba44e-7562-4b00-bb1d-7c246d738fe1)
* [CommercialOrganization](#40afb1ba-d0a5-4690-b877-809437f28819)
* [Create](#45077eab-0722-43ab-a74b-3f5266739752)
* [Created](#0ab30909-6d5a-4ff0-8456-888c7204054e)
* [CriminalOrganization](#c35e510d-2e2e-411b-93d3-82330560e729)
* [Department](#92961cef-34e6-4bcd-a024-1400a08cc003)
* [Destroy](#848b8a17-00e1-4b76-8246-cb03ad1763bd)
* [Destroyed](#a9ee8f29-2561-4b09-aec0-142de9beb778)
* [EducationalOrganization](#1d46d575-3ac3-4793-917c-b06ae53e628a)
* [GovernmentOrganization](#72015c19-d922-47a8-b0a5-d744690f338a)
* [HumanMadeSystem](#f6b05d87-5fd9-437d-b2b2-366407489912)
* [Identifier](#4357d08f-93d3-4e09-b816-df7226360339)
* [IntelligenceAgency](#dad686c5-7e5c-4458-994c-851f93b720bb)
* [InternationalCoalition](#c3881149-3b9c-4a78-85fc-17f57e070c1c)
* [LawEnforcementOrganization](#ceb757c2-dfa7-441b-8168-1414ecd7ee0d)
* [MilitaryOrganization](#f70fd007-984d-4f91-9e0e-3b5ee8279a19)
* [Name](#53e385f5-19e0-431a-970f-e49f3f6e6680)
* [Nation](#8adf110d-ef60-4f98-8d29-bdb92ac83537)
* [NotForProfitOrganization](#614ee53a-7d7e-4ec3-adfe-717993b33ff6)
* [Organization](#e09d8f52-5b28-4ee6-af3a-935467b8dc45)
* [OrganizationIdentifier](#8ac8c943-9449-4a10-839b-107b3e5d712f)
* [OrganizationName](#bcbeed33-5dd4-4af8-97d8-a5e784d3cd84)
* [PersonOrOrganization](#cc6c3605-ccf7-4f23-af4c-0be46f1fb5f5)
* [RegionalConstituency](#de6b8201-3ff0-4dba-9b2a-01bb02dc6ec3)
* [Religion](#25fc7fb1-c913-4aa5-a195-79851bd26149)
* [ReligiousOrganization](#3435e326-9a16-4cde-b691-b998f89ba6e0)
* [System](#a0cf4d1d-294d-41ca-8baa-b8bc12efe9b2)
* [Team](#1ee0fdbc-cd86-4bc7-bc55-8c7840593bff)
* [TerroristOrganization](#ea37530e-a5c7-46d4-9a47-68dfb03e843c)

In IES-Core, an <i>Organization</i> is a <i>HumanMadeSystem </i>which is a collection of person states. Because of this, an <i>Organization</i> is also an Actor.
An organization can participate in an <i>Activity,</i> but the participation rarely involves the entire organization, i.e. it is not a temporal part of the organization which participates. Instead, it is just a part of the organization which participates.

### <a id="6bac87b0-55e0-4007-8ad3-581d71535af7"></a>Vehicle
![Vehicle Diagram](diagrams/UML_ID_6BAC87B0_55E0_4007_8AD3_581D71535AF7.png)

#### IES elements in this diagram:

* [Artefact](#221ba44e-7562-4b00-bb1d-7c246d738fe1)
* [Color](#2fe15680-2107-4262-8c83-5ddd4be22312)
* [Create](#45077eab-0722-43ab-a74b-3f5266739752)
* [Created](#0ab30909-6d5a-4ff0-8456-888c7204054e)
* [Creator](#4d497045-7245-4ab9-8b9a-3c315cc98211)
* [Destroy](#848b8a17-00e1-4b76-8246-cb03ad1763bd)
* [Destroyed](#a9ee8f29-2561-4b09-aec0-142de9beb778)
* [HumanMadeSystem](#f6b05d87-5fd9-437d-b2b2-366407489912)
* [Organization](#e09d8f52-5b28-4ee6-af3a-935467b8dc45)
* [Vehicle](#2a33309a-f899-469f-8133-db01cfdb5e68)

<i>Vehicle</i> is a <i>HumanMadeSystem</i> that provides a means of transportation e.g. car, aircraft, ship.

### <a id="b94dd74f-76c9-42dd-924f-a4ea6a67721a"></a>Information Processing System
![Information Processing System Diagram](diagrams/UML_ID_B94DD74F_76C9_42dd_924F_A4EA6A67721A.png)

#### IES elements in this diagram:

* [Actor](#91dc289a-74a8-40b9-b737-feaa7424bc6c)
* [Artefact](#221ba44e-7562-4b00-bb1d-7c246d738fe1)
* [Create](#45077eab-0722-43ab-a74b-3f5266739752)
* [Created](#0ab30909-6d5a-4ff0-8456-888c7204054e)
* [Destroy](#848b8a17-00e1-4b76-8246-cb03ad1763bd)
* [Destroyed](#a9ee8f29-2561-4b09-aec0-142de9beb778)
* [HumanMadeSystem](#f6b05d87-5fd9-437d-b2b2-366407489912)
* [InformationProcessingSystem](#b0166f18-6edd-4ec3-bfe2-f19db449e5c1)
* [SetOfInformationProcessingSystems](#322b471c-b825-4862-b974-29a18c211f43)
* [SetOfStates](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#e25c3b00-4ca3-40f4-9443-15c9dc4ee972) (ies-top)

An <i>InformationProcessingSystem </i>is a <i>HumanMadeSystem and</i> an <i>Actor</i> which can transform or manipulate information.


## <a id="f3f615f8-6a4e-40c2-877f-64cb00106225"></a>Activity


### <a id="5948de5e-2ae1-40d7-8e86-1b834b13c3f2"></a>Communication and Attendance
![Communication and Attendance Diagram](diagrams/UML_ID_5948DE5E_2AE1_40d7_8E86_1B834B13C3F2.png)

#### IES elements in this diagram:

* [Account](#7d2bc61d-67e3-423f-9cc1-ab4c6fec8551)
* [AccountInCommunication](#5d631dcc-d745-4ddc-9e6b-9efa0b07da3e)
* [AccountProvider](#6ab883d4-3230-48f6-8543-b458e9ec714b)
* [ActiveParticipation](#b3358483-a264-4412-9d00-ba82e3752cd7)
* [Activity](#443e9eac-efa7-4a34-8299-27822a193d5d)
* [Actor](#91dc289a-74a8-40b9-b737-feaa7424bc6c)
* [Attendance](#ee89f97e-f3a5-4ef3-a73e-646e0db70684)
* [Communication](#7357099c-e2dc-4b87-b970-24df2fabac06)
* [EndToEndActivity](#a72bc26a-54e4-4531-924e-9d2508ee358b)
* [InformationProcessingSystem](#b0166f18-6edd-4ec3-bfe2-f19db449e5c1)
* [InformationProcessingSystemInCommunication](#90e234ad-cc9b-4591-9add-565065c2698d)
* [Meeting](#d3b045b1-2135-4cec-9a1f-2986d9038ee7)
* [Organization](#e09d8f52-5b28-4ee6-af3a-935467b8dc45)
* [Participation](#b47636e7-e6c4-456f-b755-8ad164240a33)
* [PartyInCommunication](#0b6c41d7-1cbe-4e4d-bf97-71ef8ecc088d)
* [Person](#673a1da9-3a5d-4310-9752-f0899f31de5d)
* [PersonInCommunication](#2fc68ab4-c9ca-4f8b-aecf-9c400c43ad1a)
* [PersonOrOrganization](#cc6c3605-ccf7-4f23-af4c-0be46f1fb5f5)

The <i>Communication</i> activity can be used for communication that happens in the same space i.e. a <i>Meeting</i> or across space e.g. a phone call, correspondence using email or a physical letter. The latter type sometimes requires additional structure to group together information about the roles in the communication. This is achieved with a <i>Communication</i> consisting of two or more <i>PartyInCommunication</i> activities - which each represent those roles e.g. caller, callee, sender, recipient, teleconference host etc. A <i>PartyInCommunication</i> may involve the participation of people, accounts or devices (<i>InformationProcessingSystems</i>).

### <a id="4a863e14-82df-4fa0-bc71-b827e830b362"></a>Account
![Account Diagram](diagrams/UML_ID_4A863E14_82DF_4fa0_BC71_B827E830B362.png)

#### IES elements in this diagram:

* [Account](#7d2bc61d-67e3-423f-9cc1-ab4c6fec8551)
* [AccountAdminActivity](#f0a99e8e-b116-4925-a50e-0a024d29fccc)
* [AccountClosure](#9693758b-a11c-493d-84ce-c80e47ecf18c)
* [AccountDetails](#f3b91341-7a4c-4fb0-b21a-7b3333ecbed3)
* [AccountHolder](#e682fbfe-6589-4f3e-af50-1bdc3344e4f1)
* [AccountNumber](#7d21d4f3-bd4a-4e7b-a34d-6865fa1ec024)
* [AccountOpening](#a97c14c5-3c4a-4935-9b59-ca5612001f53)
* [AccountProvider](#6ab883d4-3230-48f6-8543-b458e9ec714b)
* [AccountUpdate](#5703251e-4516-4888-8d90-3a8336c44ce0)
* [Activity](#443e9eac-efa7-4a34-8299-27822a193d5d)
* [Actor](#91dc289a-74a8-40b9-b737-feaa7424bc6c)
* [Artefact](#221ba44e-7562-4b00-bb1d-7c246d738fe1)
* [couple](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#85feafd9-50a0-42ea-9cc7-8dc7b055f47b) (ies-top)
* [EndToEndActivity](#a72bc26a-54e4-4531-924e-9d2508ee358b)
* [FusionOfIntegralParts](#519227c7-5c84-4ae0-8e44-b6eeb29e4f58)
* [Identifier](#4357d08f-93d3-4e09-b816-df7226360339)
* [isRepresentedAs](#37400026-3e6b-4960-a8e8-832c55ddb10f)
* [Name](#53e385f5-19e0-431a-970f-e49f3f6e6680)
* [Organization](#e09d8f52-5b28-4ee6-af3a-935467b8dc45)
* [Participation](#b47636e7-e6c4-456f-b755-8ad164240a33)
* [Person](#673a1da9-3a5d-4310-9752-f0899f31de5d)
* [PersonOrOrganization](#cc6c3605-ccf7-4f23-af4c-0be46f1fb5f5)
* [Provision](#d5618a34-72b6-4b6f-a139-e89520ab8d05)
* [RegularSpacetimeExtent](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#dcb3f671-0fa3-4de6-b037-a011c432a087) (ies-top)
* [Representation](#a4a8f4f5-edc5-48a9-a926-024a25801f5f)
* [State](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#885fc001-7738-47ab-8870-30d004a57180) (ies-top)
* [Thing](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#27c6bcf1-9ffe-4172-ac2c-e32653b43014) (ies-top)

Accounts are ways to collect together activities which occur in the act of providing a service. The provider of that service is captured by the participation of an <i>AccountProvider</i> and the customer by an <i>AccountHolder</i>. The Exchange pattern can be used alongside <i>Account</i> to articulate what is being exchanged as part of the service e.g. the exchange of a monthly amount of water as part of a monthly billed provision of water to a home. There are also times when an <i>Artefact</i> participates in the provision of a service e.g. a bank card in relation to banking services or a WiFi router for the provision of internet.

### <a id="20b67908-c35f-4716-8357-9c769f908710"></a>Presence
![Presence Diagram](diagrams/UML_ID_20B67908_C35F_4716_8357_9C769F908710.png)

#### IES elements in this diagram:

* [Actor](#91dc289a-74a8-40b9-b737-feaa7424bc6c)
* [CoLocation](#57160f30-618c-4b30-b817-be952b309052)
* [FusionOfIntegralParts](#519227c7-5c84-4ae0-8e44-b6eeb29e4f58)
* [PersonOrOrganization](#cc6c3605-ccf7-4f23-af4c-0be46f1fb5f5)
* [PlaceOnEarth](#55e04625-48ec-4b77-8150-4c8324594ad5)
* [State](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#885fc001-7738-47ab-8870-30d004a57180) (ies-top)

In a 4D ontology, the co-location of two or more individuals is expressed through all those individuals being a part of a location at a given time. However, there are cases where it is useful to explicitly call out co-location for the purpose of querying. This pattern offers a pragmatic solution while remaining consistent with a 4D approach.
In IES-Core, <i>CoLocation </i>is defined as a fusion of states that are deemed to be co-located. A <i>CoLocation </i>instance must contain at least two fused states - each a part of it<i>. </i>Additionally, the instance must be associated with at least one place-of-Earth. More specific locations can be added later if greater precision is needed.

### <a id="06752635-fe0c-4643-9e62-c8f9c1441d45"></a>Entitlement and Ownership
![Entitlement and Ownership Diagram](diagrams/UML_ID_06752635_FE0C_4643_9E62_C8F9C1441D45.png)

#### IES elements in this diagram:

* [Activity](#443e9eac-efa7-4a34-8299-27822a193d5d)
* [Actor](#91dc289a-74a8-40b9-b737-feaa7424bc6c)
* [Artefact](#221ba44e-7562-4b00-bb1d-7c246d738fe1)
* [Entitlement](#13ca075a-f03a-44b6-acd4-077875503204)
* [IndividualDocument](#54a8e3be-4b61-4362-92f2-3fb021dcd970)
* [IndividualTicket](#ae8d0d1f-ca26-427d-a09c-c76187aeb127)
* [LegalOwner](#844d3dfd-ded3-4e8b-918f-9807f6c2e047)
* [LegalOwnership](#eec532c6-eee0-4e16-a988-00d73ee51c3d)
* [Organization](#e09d8f52-5b28-4ee6-af3a-935467b8dc45)
* [OwnedLegally](#d4a2871b-b281-42a1-aa43-b3de9f5123c9)
* [Participation](#b47636e7-e6c4-456f-b755-8ad164240a33)
* [Person](#673a1da9-3a5d-4310-9752-f0899f31de5d)
* [PersonOrOrganization](#cc6c3605-ccf7-4f23-af4c-0be46f1fb5f5)
* [Recognizer](#886997cb-23d6-4e9b-a432-769ba6ae0a95)
* [RightGrantingArtefact](#a8b29c2f-f558-48ca-a3d4-7f05d067d384)
* [RightHolder](#71f225ee-0dae-4363-9d8e-bc5b34db62f3)
* [RightTo](#9e747a74-553d-4d62-b0f5-e66afd9679f2)
* [State](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#885fc001-7738-47ab-8870-30d004a57180) (ies-top)

Expressing the ownership of things is a common use case but it a complex topic.
Strictly speaking, the property or assets of a person or organization is a question of rights. No-one actually owns something; they have a legal right to that thing. 
IES-Core deals with ownership by first dealing with rights, which is an activity of <i>Entitlement</i>. An <i>Entitlement</i> provides a PersonOrOrganization (the RightHolder) the <i>RightTo</i> some <i>State</i>. The right to something involves some party (Organization or Person) to recognize (the Recognizer) that right - this could be the event organizer of a concert or a <i>Nation</i> in the context of a right upheld by that nation's laws.

### <a id="9b1fa0e6-bb23-41a3-b971-19f5715852eb"></a>Exchange
![Exchange Diagram](diagrams/UML_ID_9B1FA0E6_BB23_41a3_B971_19F5715852EB.png)

#### IES elements in this diagram:

* [Activity](#443e9eac-efa7-4a34-8299-27822a193d5d)
* [Actor](#91dc289a-74a8-40b9-b737-feaa7424bc6c)
* [EndToEndActivity](#a72bc26a-54e4-4531-924e-9d2508ee358b)
* [EndToEndTransaction](#e04564db-50fb-467c-8971-d9b4ecdf9586)
* [Entitlement](#13ca075a-f03a-44b6-acd4-077875503204)
* [Exchange](#73b56915-088d-4e49-a34f-503dbc510fae)
* [ExchangeMovement](#d8558615-b5b4-45e0-b8fc-5311a804f8ef)
* [FusionOfIntegralParts](#519227c7-5c84-4ae0-8e44-b6eeb29e4f58)
* [LegalOwner](#844d3dfd-ded3-4e8b-918f-9807f6c2e047)
* [LegalOwnership](#eec532c6-eee0-4e16-a988-00d73ee51c3d)
* [OwnedLegally](#d4a2871b-b281-42a1-aa43-b3de9f5123c9)
* [Participation](#b47636e7-e6c4-456f-b755-8ad164240a33)
* [PersonOrOrganization](#cc6c3605-ccf7-4f23-af4c-0be46f1fb5f5)
* [RightHolder](#71f225ee-0dae-4363-9d8e-bc5b34db62f3)
* [RightTo](#9e747a74-553d-4d62-b0f5-e66afd9679f2)
* [State](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#885fc001-7738-47ab-8870-30d004a57180) (ies-top)
* [TransactionActivity](#5bccfd0d-d48e-4765-83f6-7056d7cd89a2)
* [TransactionParticipant](#4cf340d7-474d-40d7-9416-102964083670)

When goods or assets are bought or sold - whether exchanged for modern fiat currency or, as in earlier times, for livestock or shells, the same fundamental pattern occurs: a transfer of ownership. An exchange is a change in state of the right-to or ownership-of, all assets involved. For example, purchasing a car for $20,000 ends one party's ownership of the car and begins another's, while the seller's ownership of the $20,000 ends and the buyer's begins.
In IES-Core, this process is represented by an <i>Exchange</i> activity, which consists of at least two <i>ExchangeMovement</i> activities. Each <i>ExchangeMovement</i> marks the conclusion of one entitlement and the creation of another. Because exchanges are typically preceded by related steps such as placing an order or negotiating a price, an <i>Exchange</i> is a form of <i>TransactionActivity</i>, which may be just one part of a broader <i>EndToEndTransaction</i>.

### <a id="9036fe4f-4133-4a19-a062-32650783ed2d"></a>Movement
![Movement Diagram](diagrams/UML_ID_9036FE4F_4133_4a19_A062_32650783ED2D.png)

#### IES elements in this diagram:

* [Activity](#443e9eac-efa7-4a34-8299-27822a193d5d)
* [Arrival](#93ed6955-f6b9-4d4e-b174-10550153761a)
* [Departure](#9d283645-51ed-46ad-8cc5-284c372fcf12)
* [EndToEndActivity](#a72bc26a-54e4-4531-924e-9d2508ee358b)
* [FusionOfIntegralParts](#519227c7-5c84-4ae0-8e44-b6eeb29e4f58)
* [Journey](#52e9683f-dea0-4845-b75c-d2b218f5bb49)
* [Movement](#5d61d503-bf44-4069-a8e1-0f9cea34ea91)
* [PlaceOnEarth](#55e04625-48ec-4b77-8150-4c8324594ad5)
* [State](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#885fc001-7738-47ab-8870-30d004a57180) (ies-top)

The travel or movement of a single individual (person or otherwise) from one place to another is articulated using a temporal part (a <i>State</i>) of that individual. This temporal part begins with a <i>Departure</i> state and concludes with an <i>Arrival</i> state. The time and place of where it moves from and time and place where it moves to, can then be asserted by the <i>PlaceOnEarth </i>and <i>Period</i> they are part of.
Sometimes we need to describe the coordinated movement of multiple individuals. In such cases, we combine the all the "moving" states into a collective <i>Movement</i> activity.
We can sometime refer to travel as consisting multiple "legs". For example, a trip from New York to Rome might involve an initial flight to London followed by a second flight to Rome. Similarly, a person's commute could include driving to a train station, taking the train, and then walking to the office. The <i>EndToEndActivity</i> of <i>Journey</i> is used to collect together individual <i>Movement</i> activities as parts to support said use case.

### <a id="414d32e6-6055-449d-82f6-1897789b6be8"></a>Governance
![Governance Diagram](diagrams/UML_ID_414D32E6_6055_449d_82F6_1897789B6BE8.png)

#### IES elements in this diagram:

* [Activity](#443e9eac-efa7-4a34-8299-27822a193d5d)
* [Actor](#91dc289a-74a8-40b9-b737-feaa7424bc6c)
* [GovernanceActivity](#f39d718a-7d3a-462f-b1ea-8d25ac70901c)
* [Organization](#e09d8f52-5b28-4ee6-af3a-935467b8dc45)
* [Participation](#b47636e7-e6c4-456f-b755-8ad164240a33)
* [ParticipationInGovernance](#20bba6fa-cd95-4232-837e-c49564401315)
* [Person](#673a1da9-3a5d-4310-9752-f0899f31de5d)
* [PersonOrOrganization](#cc6c3605-ccf7-4f23-af4c-0be46f1fb5f5)

<i>GovernanceActivities</i> are activities that take place in local or national government, or in intergovernmental interactions.


### <a id="87163cdc-9f54-4649-aec8-4753fd92e4d2"></a>Observation
![Observation Diagram](diagrams/UML_ID_87163CDC_9F54_4649_AEC8_4753FD92E4D2.png)

#### IES elements in this diagram:

* [ActiveParticipation](#b3358483-a264-4412-9d00-ba82e3752cd7)
* [Activity](#443e9eac-efa7-4a34-8299-27822a193d5d)
* [Actor](#91dc289a-74a8-40b9-b737-feaa7424bc6c)
* [FusionOfIntegralParts](#519227c7-5c84-4ae0-8e44-b6eeb29e4f58)
* [InformationProcessingSystem](#b0166f18-6edd-4ec3-bfe2-f19db449e5c1)
* [Observation](#0c6d0460-64c1-4f18-9e40-6acf68eff05f)
* [Observed](#6740ad35-e10e-4d52-97d0-1c13cee004d6)
* [Observer](#df9f0577-950b-4768-87a6-c9f651c0ebf7)
* [Organization](#e09d8f52-5b28-4ee6-af3a-935467b8dc45)
* [Participation](#b47636e7-e6c4-456f-b755-8ad164240a33)
* [Person](#673a1da9-3a5d-4310-9752-f0899f31de5d)
* [PersonOrOrganization](#cc6c3605-ccf7-4f23-af4c-0be46f1fb5f5)
* [State](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#885fc001-7738-47ab-8870-30d004a57180) (ies-top)

An <i>Observation</i> is an activity which involves an <i>Actor</i>(s) participating as an <i>Observer(s)</i> of any other <i>State(s) </i>(the <i>Observed), which can include other activities.</i> Note that the locations of <i>Observer</i> and <i>Observed</i>, can be different.

### <a id="9871bdeb-c2f2-4e9f-bd30-b476fca46bf0"></a>Assessment
![Assessment Diagram](diagrams/UML_ID_9871BDEB_C2F2_4e9f_BD30_B476FCA46BF0.png)

#### IES elements in this diagram:

* [ActiveParticipation](#b3358483-a264-4412-9d00-ba82e3752cd7)
* [Activity](#443e9eac-efa7-4a34-8299-27822a193d5d)
* [Actor](#91dc289a-74a8-40b9-b737-feaa7424bc6c)
* [assessed](#f20f37cf-d03d-4f41-bd19-1fecf02d153d)
* [Assessment](#6a1b89bd-af2f-4493-b15c-69fbcca5b702)
* [Assessor](#b9f63b51-abdf-4aac-998e-ecc78c8df9fa)
* [couple](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#85feafd9-50a0-42ea-9cc7-8dc7b055f47b) (ies-top)
* [FusionOfIntegralParts](#519227c7-5c84-4ae0-8e44-b6eeb29e4f58)
* [InformationProcessingSystem](#b0166f18-6edd-4ec3-bfe2-f19db449e5c1)
* [Organization](#e09d8f52-5b28-4ee6-af3a-935467b8dc45)
* [Participation](#b47636e7-e6c4-456f-b755-8ad164240a33)
* [Person](#673a1da9-3a5d-4310-9752-f0899f31de5d)
* [PersonOrOrganization](#cc6c3605-ccf7-4f23-af4c-0be46f1fb5f5)
* [RegularSpacetimeExtent](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#dcb3f671-0fa3-4de6-b037-a011c432a087) (ies-top)
* [State](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#885fc001-7738-47ab-8870-30d004a57180) (ies-top)
* [Thing](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#27c6bcf1-9ffe-4172-ac2c-e32653b43014) (ies-top)

In IES-Core, <i>Assessment</i> is an activity in which an <i>Assessor</i> makes some subjective judgement against a thing. This can be a judgement of belief in a thing's possibility, categorization or other qualitative aspect. The thing being assessed can be anything including the intangible e.g. a set or relationship. As a result, it isn't necessarily a participation and therefore it is modelled as a property of the <i>Assessment</i> called <i>assessed</i>.
This pattern shall be extended using SKOS taxonomies to satisfy requirements for the different sorts of assessments users might need.

### <a id="230d023f-7c2e-48ab-9de5-4788e484dba1"></a>Access
![Access Diagram](diagrams/UML_ID_230D023F_7C2E_48ab_9DE5_4788E484DBA1.png)

#### IES elements in this diagram:

* [Access](#9c157ce3-5a00-47e1-a35d-6784bcf9b107)
* [Accessed](#85c92cb5-05de-46e4-a29a-21f24765f447)
* [Accessor](#c258cf5f-a167-4864-aff9-cb9d680ef826)
* [Activity](#443e9eac-efa7-4a34-8299-27822a193d5d)
* [Actor](#91dc289a-74a8-40b9-b737-feaa7424bc6c)
* [ContinuousAccess](#fb6c0026-742a-461b-a00e-08ef5e662a9d)
* [IntermittentAccess](#ba6ae5da-ab80-41f2-8ca6-d39fcb0f3a86)
* [Organization](#e09d8f52-5b28-4ee6-af3a-935467b8dc45)
* [Participation](#b47636e7-e6c4-456f-b755-8ad164240a33)
* [Person](#673a1da9-3a5d-4310-9752-f0899f31de5d)
* [PersonOrOrganization](#cc6c3605-ccf7-4f23-af4c-0be46f1fb5f5)
* [Possession](#9da639df-9d82-42c6-85e6-153790f6bdb1)
* [SelfDisconnectedState](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#0c7b7816-2469-49a3-bb1b-215591f1bf60) (ies-top)
* [State](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#885fc001-7738-47ab-8870-30d004a57180) (ies-top)
* [TemporallyIntermittentState](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#54795bb4-0a44-4837-ad45-2e51ede3dd2f) (ies-top)
* [TemporallyUninterruptedState](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#01fbe830-dc8b-4c9d-8cda-d8d2bfd22dfe) (ies-top)
* [Usage](#2d2db9cc-7e06-45ca-b239-03603271cb32)

Access is an activity in IES-Core which is used for material access to something and not the right to access something - see Entitlement and Ownership pattern for that. Moreover, access is separate to ownership of a thing. The <i>Accessor</i> may well be the legal owner (again, see Entitlement and Ownership pattern) but may also be a result of borrowing, temporary custodianship or even unauthorized access or theft.
In most cases, assess can be identified as either the activity of <i>ContinuousAccess</i> (the one-off use of a computer at a library) or <i>IntermittentAccess</i> (occasional use of the neighbour's lawnmower). The superclass, <i>Access</i> shall only be used in the rare cases where the temporal nature of the access is unknown.


### <a id="bcfbc5c8-7d3d-47d8-a13a-d810975bbf3d"></a>Lifecycle
![Lifecycle Diagram](diagrams/UML_ID_BCFBC5C8_7D3D_47d8_A13A_D810975BBF3D.png)

#### IES elements in this diagram:

* [ActiveParticipation](#b3358483-a264-4412-9d00-ba82e3752cd7)
* [Activity](#443e9eac-efa7-4a34-8299-27822a193d5d)
* [Artefact](#221ba44e-7562-4b00-bb1d-7c246d738fe1)
* [Create](#45077eab-0722-43ab-a74b-3f5266739752)
* [Created](#0ab30909-6d5a-4ff0-8456-888c7204054e)
* [Creator](#4d497045-7245-4ab9-8b9a-3c315cc98211)
* [Destroy](#848b8a17-00e1-4b76-8246-cb03ad1763bd)
* [Destroyed](#a9ee8f29-2561-4b09-aec0-142de9beb778)
* [Destroyer](#c05d2239-7ffb-4d27-918d-954da01a1d78)
* [Forgery](#1c20a1d0-4aed-4a17-8f5a-b6b88acf1677)
* [FoundOrganization](#cfba30c1-9012-43c0-b2c9-4d90a4f5f359)
* [FusionOfIntegralParts](#519227c7-5c84-4ae0-8e44-b6eeb29e4f58)
* [LifecycleActivity](#f5d9e309-de5b-4a21-806c-5e1fc24e2304)
* [Modifier](#c34720c0-a432-485d-a44d-19bfae953a9a)
* [Modify](#f2955095-992d-4356-8f56-c48422011985)
* [Organization](#e09d8f52-5b28-4ee6-af3a-935467b8dc45)
* [Participation](#b47636e7-e6c4-456f-b755-8ad164240a33)
* [Person](#673a1da9-3a5d-4310-9752-f0899f31de5d)
* [State](https://github.com/IES-Org/ies-top/blob/main/docs/ies-top.md#885fc001-7738-47ab-8870-30d004a57180) (ies-top)

<i>LifecycleActivity</i> covers the creation, modification and destruction of individuals - specifically<i> Artefacts</i>. The lifespans of <i>Artefacts</i> are tied to <i>Create</i> and <i>Destroy</i> activities.


## <a id="d12ccf4d-601b-4ae3-b1bc-b44e8f47c996"></a>All Resources


### <a id="f07caca3-30f9-45ac-b35a-d53854355196"></a>Accent
A Characteristic whose members are people who all share the same national or regional accent


### <a id="9c157ce3-5a00-47e1-a35d-6784bcf9b107"></a>Access
An Activity between a PersonOrOrganization and a State they have access to - e.g. an Account, an InformationProcessingSystem, etc. This is material access, not having the right to access


### <a id="85c92cb5-05de-46e4-a29a-21f24765f447"></a>Accessed
A Participation where a State is accessed in an Access.

### <a id="c258cf5f-a167-4864-aff9-cb9d680ef826"></a>Accessor
A Participation where a PersonOrOrganization has access to a State in an Access.

### <a id="7d2bc61d-67e3-423f-9cc1-ab4c6fec8551"></a>Account
An EndToEndActivity that is the collection of all activities that are part of the act of providing a service between service provider and service consumer.

### <a id="f0a99e8e-b116-4925-a50e-0a024d29fccc"></a>AccountAdminActivity
An Activity that an Account participates in


### <a id="9693758b-a11c-493d-84ce-c80e47ecf18c"></a>AccountClosure
An AccountAdminActivity where an Account is terminated.


### <a id="f3b91341-7a4c-4fb0-b21a-7b3333ecbed3"></a>AccountDetails
A Representation that gives the details of an Account - e.g. the name of the account holder as recorded by the provider.

### <a id="e682fbfe-6589-4f3e-af50-1bdc3344e4f1"></a>AccountHolder
A Participation where a PersonOrOrganization is the customer in an Account - i.e. the one the service is provided to.

### <a id="5d631dcc-d745-4ddc-9e6b-9efa0b07da3e"></a>AccountInCommunication
A Participation where an Account is used to communicate in a PartyInCommunication - e.g. an email account.

### <a id="7d21d4f3-bd4a-4e7b-a34d-6865fa1ec024"></a>AccountNumber
The account number for the respective Account

### <a id="a97c14c5-3c4a-4935-9b59-ca5612001f53"></a>AccountOpening
An AccountAdminActivity where a new Account is opened


### <a id="6ab883d4-3230-48f6-8543-b458e9ec714b"></a>AccountProvider
A Participation where a PersonOrOrganization provides the service in an Account.

### <a id="5703251e-4516-4888-8d90-3a8336c44ce0"></a>AccountUpdate
An AccountAdminActivity where an Account is modified


### <a id="afb98a78-7f58-4a5a-9cc0-f140811bccd5"></a>aCopyOf
An rdf:type relationship that asserts an IndividualDocument is a copy of a WorkOfDocumentation

Note: IndividualDocument instances are individual physical documents whereas WorkOfDocumentation is the general case of a document - e.g. "War and Peace" vs "my copy of War and Peace"

### <a id="b3358483-a264-4412-9d00-ba82e3752cd7"></a>ActiveParticipation
A Participation where the participant is "actively" engaged in the Activity.

### <a id="443e9eac-efa7-4a34-8299-27822a193d5d"></a>Activity
A fusion of temporal parts participating in an incident of interest. e.g. business meetings, telephone calls, acts of war.

### <a id="91dc289a-74a8-40b9-b737-feaa7424bc6c"></a>Actor
An Actor is a bounded spatiotemporal extent whose properties and relations enable causal or intentional effects on other states.

### <a id="b03bbd70-d5f4-48e6-84f2-cb5bbfe1c6ed"></a>Address
RealEstate that can be specified by a postal address.


### <a id="c17aaa45-7699-42c1-86d3-2ad01d0209ba"></a>allHaveCharacteristic
An rdfs:subClassOf relationship that asserts that all instances of a SetOfRegularSpacetimeExtents share a particular Characteristic.

e.g. all London buses being red, all heavyweight boxers weighing more than 200lbs


### <a id="b6ac8bf8-1060-4fea-b00b-8ad509df69e9"></a>allHaveDisposition
An rdfs:subClassOf relationship that asserts that all instances of a SetOfStates share a particular Disposition - e.g. all aircraft of one model being capable of Mach 2.

### <a id="1804b042-b78c-48b9-8d52-c872689ffdeb"></a>Alliance
An Organization made up of allies - these could be people or organizations, and the alliance may be quite loose.


### <a id="76f0e234-ca6e-40b7-905e-8d5c30f24209"></a>ArbitraryPeriod
A Period that is not delineated by a particular clock period - e.g. not a year, not a month, not a day, not an hour, etc. Instead it is one which is most clearly specified in terms of start and end that are ParticularPeriods.


### <a id="93ed6955-f6b9-4d4e-b174-10550153761a"></a>Arrival
A State that is a finish of a moving State, marking the end of its Movement. Where and when it arrives is given by the PlaceOnEarth and period that the Arrival is part of.

### <a id="221ba44e-7562-4b00-bb1d-7c246d738fe1"></a>Artefact
A human-made state.

### <a id="f20f37cf-d03d-4f41-bd19-1fecf02d153d"></a>assessed
A couple that links an Assessment to the rdfs:Resource that is assessed to be true.


### <a id="6a1b89bd-af2f-4493-b15c-69fbcca5b702"></a>Assessment
An Activity where an actor makes a subjective judgement against a thing. This can be a judgement of belief in a thing's possibility, categorization or other qualitative aspect.

Examples include:
- Having 'HIGH' confidence that Anne committed the murder.
- Assessing a statement made in an internet article as being true or false.
- Assessing a house to having an energy performance of 'B'
- Assessing the odds of England winning the World Cup as 20-1

Assessment shall be extended using SKOS taxonomies to satisfy requirements for the different sorts of assessments users might need.

### <a id="b9f63b51-abdf-4aac-998e-ecc78c8df9fa"></a>Assessor
An ActiveParticipation where an Actor assesses something to be true.


### <a id="ee89f97e-f3a5-4ef3-a73e-646e0db70684"></a>Attendance
A Participation where a PersonOrOrganization attends a Meeting.

Note: the identity of the attendee may not be known. An Attendance can be recorded on its own and linked to the attendee later, when more is known.

### <a id="4ac55554-9e8c-43a4-baf8-5cc912a6be07"></a>attribute
Attributes are not as widely used in IES, they are only used as pragmatic shortcuts for more philosophically complex structures.


### <a id="63855454-6ab8-44fb-b61e-83d442b44fd0"></a>BirthState
A state at the beginning of a LivingOrganism's spatiotemporal extent.

### <a id="36f517d6-27ea-47f0-a8aa-4f92deffd333"></a>Capability
A Disposition where all the instances share the same capability. 

It may be that the State has never actually done the thing it is capable of - e.g. an aircraft capable of Mach 2 but that has not yet flown that fast.

Example: Vehicles capable of Mach 2


### <a id="fb9df2ee-cbeb-4bf5-abd4-34405dc3bc52"></a>category
A property linking a Thing to a skos:Concept that more narrowly defines it (taxonomically) than its IES class. The Thing is still typed with rdf:type to an IES class.

### <a id="2085ee5c-09ce-4467-bc60-5bb5c7af4f02"></a>Characteristic
A SetOfRegularSpacetimeExtents whose instances all share a common property - e.g. they are all the same color, mass, etc. 


### <a id="f3b474cb-755e-4062-a714-f55b01e54924"></a>CharacterString
A Sign made up of a sequence of characters - e.g. one occurrence of the word "London" written or printed on a page, embossed, or stored in a computer file.

### <a id="57160f30-618c-4b30-b817-be952b309052"></a>CoLocation
A <i>FusionOfIntegralParts</i> where the activity is uncertain, but it is known that some states were present

Note: whilst colocation can be easily inferred from data, sometimes it's important to call out specific instances where entities of interest were in the same place at the same time.


### <a id="2fe15680-2107-4262-8c83-5ddd4be22312"></a>Color
A Characteristic whose members all have the same color



### <a id="40afb1ba-d0a5-4690-b877-809437f28819"></a>CommercialOrganization
An Organization that is run for profit.

### <a id="7357099c-e2dc-4b87-b970-24df2fabac06"></a>Communication
An activity where two or more parties interact and exchange information


### <a id="fb6c0026-742a-461b-a00e-08ef5e662a9d"></a>ContinuousAccess
An Access with no gap in time - e.g. a single session using a computer at a library.

### <a id="e11ff809-6ab4-45f3-9c5a-4bc56b0f06f4"></a>Contract
An Artefact that records an agreement between two or more parties that can be enforced by law.

### <a id="4df30ff1-e3cd-4029-82bd-7c826529bada"></a>Country
A PlaceOnEarth whose land extent / borders are recognised as a Country by the International Organization for Standardization (ISO)

Note: this is simply the land, any buildings on it, and the airspace and ground beneath as recognised by the ISO definition. It does not include the nationals of the Country, its Government, etc. 


### <a id="45077eab-0722-43ab-a74b-3f5266739752"></a>Create
A LifecycleActivity where a state is brought into existence.


### <a id="0ab30909-6d5a-4ff0-8456-888c7204054e"></a>Created
A State that marks the beginning of a state, usually an Artefact.



### <a id="4d497045-7245-4ab9-8b9a-3c315cc98211"></a>Creator
An ActiveParticipation where an Actor participates in a Create activity as a creator


### <a id="c35e510d-2e2e-411b-93d3-82330560e729"></a>CriminalOrganization
An Organization that breaks the law in an organized way.

### <a id="31b164c8-443c-4457-a4d3-eabed321fd93"></a>DeathState
A state at the conclusion of a LivingOrganism's spatiotemporal extent.

### <a id="92961cef-34e6-4bcd-a024-1400a08cc003"></a>Department
An Organization that is part of another Organization - e.g. the finance department of a company.

### <a id="9d283645-51ed-46ad-8cc5-284c372fcf12"></a>Departure
A State that is a start of a moving State, marking the beginning of its Movement. Where and when it departs is given by the PlaceOnEarth and period that the Departure is part of.

### <a id="848b8a17-00e1-4b76-8246-cb03ad1763bd"></a>Destroy
A LifecycleActivity where a state is destroyed


### <a id="a9ee8f29-2561-4b09-aec0-142de9beb778"></a>Destroyed
A state that marks the destruction of a state, usually an Artefact.

### <a id="c05d2239-7ffb-4d27-918d-954da01a1d78"></a>Destroyer
An ActiveParticipation where an Actor participates in a Destroy activity as a destroyer


### <a id="3a8d029d-e43d-4a16-a220-ee8b4b802aa4"></a>Disposition
A SetOfStates whose instances all share the same disposition - e.g. capability or tendency

Example: Vehicles capable of Mach 2


### <a id="df65005d-f603-4d63-ac78-b8ac8b4b6d74"></a>documentedBy
An isRepresentedAs relationship that asserts a WorkOfDocumentation is about a Thing.

### <a id="000c5bd1-f02a-4350-a129-9574e3e9d8f3"></a>DocumentFormat
A SetOfIndividualDocuments whose members are all of the same document format - e.g.

PDF
MS Word


### <a id="33903533-ff0f-4421-95cc-b57f8508c07e"></a>DocumentSection
A Representation that is a section/chapter/paragraph in a WorkOfDocumentation

Note: inRepresentation should be used to associate the DocumentSection with the WorkOfDocumentation or other DocumentSection it is part of.


### <a id="482f061e-4262-40f8-87b9-b099d9ac7f7b"></a>duration
An rdf:type relationship that asserts a State is a member of a SetOfStatesWithParticularDuration - i.e. it lasts for that duration.

### <a id="1d46d575-3ac3-4793-917c-b06ae53e628a"></a>EducationalOrganization
An Organization that provides education.

### <a id="20732e8a-a42b-4cf5-be38-c005a2be6b46"></a>endBoundOfSet
A couple linking a SetOfTimeBoundedStates to the ParticularPeriod that marks the end bound date of its instances


### <a id="a72bc26a-54e4-4531-924e-9d2508ee358b"></a>EndToEndActivity
Must have other activities as parts. An Activity (usually of long duration) whose identity is made up of an integral number of other Activities.

### <a id="e04564db-50fb-467c-8971-d9b4ecdf9586"></a>EndToEndTransaction
An EndToEndActivity made up of the TransactionActivities of a single trade, from the first offer or order to the final Exchange.

### <a id="13ca075a-f03a-44b6-acd4-077875503204"></a>Entitlement
An Activity where a PersonOrOrganization (the RightHolder) has a right to a State (the RightTo), and another party (the Recognizer) recognizes that right - e.g. a ticket holder's right to a seat at a concert, or a person's legal right to a house.

Note: an Entitlement is a right to something, not material access to it - see Access.

### <a id="ae3d9f2d-2616-4b33-bc0a-360a947bfefc"></a>Ethnicity
A SetOfPersons whose members all share the same ethnicity


### <a id="73b56915-088d-4e49-a34f-503dbc510fae"></a>Exchange
A TransactionActivity where the rights to two or more States change hands - e.g. a car exchanged for money. An Exchange is made up of at least two ExchangeMovements.

### <a id="d8558615-b5b4-45e0-b8fc-5311a804f8ef"></a>ExchangeMovement
A TransactionActivity, part of an Exchange, that ends one Entitlement and starts another - e.g. the car passing from the seller to the buyer.

### <a id="84c679a1-d3d3-45f3-8764-46ba14b5f242"></a>Facility
RealEstate that is man-made. Examples include: Military camps, factories, sports facilities, airports, etc.


### <a id="e2e5cdbf-f48f-4f53-b277-9563af930d3f"></a>finiteMembershipCount
An integer count of members of a FiniteSetOfExtents. 


### <a id="8df90785-8066-4e37-a8ff-64d4232cf266"></a>FiniteSetOfExtents
A SetOfExtents whose instances are sets with finite, fixed membership of extents.


### <a id="97d37b17-3e40-457b-94d8-2528697b3064"></a>FirstLineOfAddress
The first line of the Address including the number of the dwelling and the street name.


### <a id="1c20a1d0-4aed-4a17-8f5a-b6b88acf1677"></a>Forgery
A Create activity that is the creation of fake artefacts.

### <a id="b7bc6bf3-ac03-49a7-8f2f-65f91d969c5b"></a>format
The format of the respective WorkOfDocumentation.

Examples:

PDF
MS Word



### <a id="f727b70f-3339-4eaa-a048-9bf9b73434b0"></a>formatOfIndividualDocument
The format of the respective IndividualDocument.

Examples:

PDF
Printed


### <a id="cfba30c1-9012-43c0-b2c9-4d90a4f5f359"></a>FoundOrganization
A Create activity where an Organization is founded


### <a id="519227c7-5c84-4ae0-8e44-b6eeb29e4f58"></a>FusionOfIntegralParts
A State composed of multiple integral parts forming a single, unified spatiotemporal extent representing a composite state of interest.

### <a id="dbe3554a-c118-4520-8966-7a1658f8da01"></a>Gender
A SetOfPersons whose members all share the same identified gender


### <a id="d582e991-d08e-4a36-b98d-45a51013fb36"></a>GeodeticPlace
A State that is at rest relative to a frame of reference (such as one fixed to the Earth, to one of its tectonic plates, or to the Moon). A geodetic place lasts for as long as its frame of reference does and is the same place at every moment: the same place yesterday, today and tomorrow. Like any State it is identified by the region of space and time it occupies, so one geodetic place can appear in several coordinate reference systems that share its frame of reference, with different coordinates in each.

### <a id="5794c9d0-2074-4b6c-91e8-ae1c647b866f"></a>GeographicFeature
A PlaceOnEarth that is a naturally occurring feature on the earth.


### <a id="10996e21-6210-474c-8ad9-a2a2e2302ccc"></a>GeoIdentity
A unique Identifier attributed to the respective PlaceOnEarth.


### <a id="499125cc-b0fa-4f75-983e-bfdf36942efb"></a>GivenName
A PersonName that is one of the given names of a Person

Note:
A GivenName will often be applied to a State of the Person, as names tend to change over time


### <a id="f39d718a-7d3a-462f-b1ea-8d25ac70901c"></a>GovernanceActivity
An Activity related to democratic processes or party politics


### <a id="72015c19-d922-47a8-b0a5-d744690f338a"></a>GovernmentOrganization
An Organization that is part of, or controlled by, a national or local government.

### <a id="9c14da25-c1a8-456e-aea9-37ea1c6e01ac"></a>hasAssociatedRepresentation
Use with care, this is meant to relate representations that are referred by or mentioned by a Thing but which they are not representations of that Thing.

### <a id="b7999e75-fa09-441a-b62d-b9bc3a97cf85"></a>hasCharacteristic
An rdf:type relationship that asserts a RegularSpacetimeExtent has a Characteristic or Measure


### <a id="4495f6db-149a-4866-b2d3-ceed4324ff1d"></a>hasEthnicity
The ethnic group that the respective Person belongs to.

The Metropolitan Police standard shall be used as the reference data standard.


### <a id="061672b0-2455-451f-9a39-7743b4fb48d3"></a>hasGeodeticCounterpart
A relationshipBetweenUniverseMates between a State and a GeodeticPlace that stands in as an approximation of where the state is located. A state can have more than one geodetic counterpart: it may be approximated by a point, a line, an area or a volume, at different levels of accuracy, and in different coordinate reference systems.

### <a id="f624db5f-59ec-437f-97b2-e52a0306e074"></a>hasICalRepresentation
An isRepresentedAs relationship that links a RecurringTimespan to the ICalRepresentation that describes its recurrence.

### <a id="0c0a078a-70ef-4f0d-9841-3a3a6a7171e2"></a>hasIdentifiedGender
An rdf:type relationship that asserts a Person is a member of a Gender - i.e. the gender the Person identifies as.

### <a id="d6ae651c-2252-47ff-85b9-848d14a8ab26"></a>hasName
An isRepresentedAs relationship that asserts a Name refers to a Thing.

### <a id="6f9353e2-2cfa-4017-a2af-3359ad131039"></a>hasQuantity
An isRepresentedAs relationship that points to a qudt:Quantity which represents a Measure
Note: a given Measure may have more than quantity associated to it(e.g. 1kg or 2.2lbs) in different units of measure.


### <a id="d2c21f1c-52d8-401f-aa8f-369231968235"></a>hasSex
An rdf:type relationship that asserts a LivingOrganism is a member of a Sex.

### <a id="ee39e108-9618-4d52-9e32-e4b4382aef4a"></a>hasSkill
An rdf:type relationship that asserts a Person is a member of a Skill - i.e. the Person has that skill.

### <a id="e6fd0971-b0ef-48ec-a6a0-d0edb0e0c3ab"></a>hasTheme
A couple linking an Activity to a Thing that is a theme (or topic).

Examples:
* An Activity being investigated after it occurred.
* A general investigation into a location.
* A Meeting discussing a new project
* A voice-call about a Vehicle.


### <a id="f6b05d87-5fd9-437d-b2b2-366407489912"></a>HumanMadeSystem
A system that is also an Artefact.

### <a id="fb6ffbda-2dac-4524-920f-16d6bd69e109"></a>ICalRepresentation
A Representation of a recurrence, written with the iCal RDF properties ical:rrule, ical:dtstart and ical:dtend - e.g. every Monday from 09:00 to 09:59.

### <a id="4357d08f-93d3-4e09-b816-df7226360339"></a>Identifier
A Name that is unique within the specified context.

### <a id="3ed47126-05ca-461e-bb4f-bd62bfe66cfe"></a>inCRS
An rdf:type relation that states which coordinate reference system (CRS) a GeodeticPlace belongs to. 
Note: A similar property is being considered for inclusion in GeoSPARQL. When GeoSPARQL publishes that property, this property will be swapped out for it. 


### <a id="54a8e3be-4b61-4362-92f2-3fb021dcd970"></a>IndividualDocument
An Artefact that is a written, photographed or drawn representation of thoughts. This might include, but not limited to, formal reports, books, legal instruments. Such documents might exist in a wide variety of forms, both printed and in electronic form.

Note: this is an individual document - i.e. physical or (rarely) a specific electronic copy (e.g. on a specific hard disk...told you it was rare). In most cases, we refer to the document in general - WorkOfDocumentation 


### <a id="83bc3d7e-2609-473c-8ab8-194c531031ab"></a>IndividualDocumentID
An Identifier used to uniquely identify an IndividualDocument



### <a id="ae8d0d1f-ca26-427d-a09c-c76187aeb127"></a>IndividualTicket
An IndividualDocument that is one copy of a Ticket - e.g. a printed ticket, or a ticket stored on a phone.

### <a id="b0166f18-6edd-4ec3-bfe2-f19db449e5c1"></a>InformationProcessingSystem
InformationProcessingSystem represents any technical or computational system capable of receiving, storing, manipulating, or transmitting information.

### <a id="90e234ad-cc9b-4591-9add-565065c2698d"></a>InformationProcessingSystemInCommunication
An ActiveParticipation where an InformationProcessingSystem is communicating. 


### <a id="9881a5a7-ec98-461f-a1a3-b7e2b2cfbd7d"></a>inLanguage
An rdf:type relationship that asserts a Representation is in a particular Language


### <a id="79f72fb1-6350-4761-96c8-f6d1358566f6"></a>inRepresentation
A couple that asserts a Representation is part of another Representation - e.g. a DocumentSection in a WorkOfDocumentation, or a surname within a person's full name.

### <a id="9f9982b7-12c3-432a-b5cc-0195eb5708b1"></a>Installed
A temporal part which fulfils a ReplaceableLifespan.

### <a id="dad686c5-7e5c-4458-994c-851f93b720bb"></a>IntelligenceAgency
A GovernmentOrganization that collects, analyzes or disseminates intelligence.

### <a id="ba6ae5da-ab80-41f2-8ca6-d39fcb0f3a86"></a>IntermittentAccess
An Access with one or more gaps in time - e.g. occasional use of a neighbor's lawnmower.

### <a id="c3881149-3b9c-4a78-85fc-17f57e070c1c"></a>InternationalCoalition
An Alliance of nations that have agreed to pursue a particular course of action together - e.g. fighting a war.

### <a id="6cedcd94-0f0c-4407-a2d0-cb7a0bc91ea2"></a>isDisposedTo
An rdf:type relationship that asserts a State is a member of a Disposition - i.e. it is disposed to (capable of, tends to, etc.) that disposition.

### <a id="53f6c6c7-1dab-408b-98f3-162e7c72f95a"></a>isIdentifiedBy
A hasName relationship that asserts an Identifier identifies a Thing

### <a id="64a956ae-f567-458a-b64c-9204311970ea"></a>ISO3166_1Alpha_3
ISO 3166-1 alpha 3 (3-Letter Country Code)


### <a id="098e6261-4d32-475c-8de1-33daa558d478"></a>iso8601DurationRepresentation
An ISO 8601 duration (as xsd:duration) that represents the duration of states within this set. 

This representation is also encoded in the URI of the SetOfStatesWithParticularDuration, this is an additional required attribute to enable querying by duration and SPARQL temporal operations.

### <a id="75dbf1ee-2c1f-4131-95e2-1d476a1eae31"></a>iso8601PeriodRepresentation
An ISO 8601 datetime that represents the ParticularPeriod. 

This representation is also encoded in the URI of the period, this is an additional required attribute to enable querying by dateTime and SPARQL temporal operations. The literal string shall be encoded in UTC (Coordinated Universal Time) but unlike the URI, it must be punctuated. For example: "2007-01-18T15:30:00"


### <a id="37400026-3e6b-4960-a8e8-832c55ddb10f"></a>isRepresentedAs
A couple that asserts a representation (a set of instances of the same reference), in some way, refers to a thing.


### <a id="52e9683f-dea0-4845-b75c-d2b218f5bb49"></a>Journey
An EndToEndActivity which is made up of two or more Movements


### <a id="33330343-4547-4cf1-9277-f2eb5548724f"></a>Language
A SetOfRepresentations that is a spoken or written form of human communication


### <a id="72dabead-12c8-459f-bfba-7dc588c8dfea"></a>LanguageProficiency
A Skill indicating the proficiency a person has in a particular language at that state in their life.


### <a id="ceb757c2-dfa7-441b-8168-1414ecd7ee0d"></a>LawEnforcementOrganization
A GovernmentOrganization that enforces the laws of a country or region by discovering, deterring, rehabilitating or punishing people who break those laws.

### <a id="844d3dfd-ded3-4e8b-918f-9807f6c2e047"></a>LegalOwner
A RightHolder in a LegalOwnership - i.e. the legal owner of a State.

### <a id="eec532c6-eee0-4e16-a988-00d73ee51c3d"></a>LegalOwnership
An activity between an Actor and the state they own as per some legal document


### <a id="f5d9e309-de5b-4a21-806c-5e1fc24e2304"></a>LifecycleActivity
An Activity that brings about change to a state - e.g. creation, destruction or modification.


### <a id="e26d69e3-1586-4e97-8ba7-bf38db8283ce"></a>LineOfAddress
A line in an Address. There may be any number of these.


### <a id="a2c20353-f683-4d31-a7dd-455813527f4b"></a>LivingOrganism
A State that is a self-sustaining, cellular, and genetically organized spatiotemporal extent capable of metabolism, adaptation, and reproduction. 

### <a id="35ca2c27-e7a2-465a-b529-ab9afbb1b25c"></a>LivingSystem
A System that is also a Living Organism, composed of interdependent subsystems that collectively sustain, regulate, and reproduce the organism as a unified spatiotemporal extent.

### <a id="39c677c9-089d-48ea-bc7e-dbfc894282ca"></a>Measure
A Characteristic which is measurable on a scale


### <a id="d3b045b1-2135-4cec-9a1f-2986d9038ee7"></a>Meeting
An activity where the attendees communicate with each other either in the same space or across space e.g. virtual meeting.

### <a id="f70fd007-984d-4f91-9e0e-3b5ee8279a19"></a>MilitaryOrganization
A GovernmentOrganization that conducts warfighting, peacekeeping and emergency civil support.

### <a id="c34720c0-a432-485d-a44d-19bfae953a9a"></a>Modifier
An ActiveParticipation where an Actor participates in a Modify activity as a modifier


### <a id="f2955095-992d-4356-8f56-c48422011985"></a>Modify
A LifecycleActivity where something is changed


### <a id="5d61d503-bf44-4069-a8e1-0f9cea34ea91"></a>Movement
An Activity where a State moves from one place to another.


### <a id="53e385f5-19e0-431a-970f-e49f3f6e6680"></a>Name
A Representation that is used to refer to something, usually in context of a NamingScheme.

Examples:
"Michael Caine" - stage name for Maurice Micklewhite


### <a id="a8c23395-92c8-4f26-9b16-e4103d40656c"></a>NamingScheme
A RepresentationScheme and SetOfNames whose members are all the Names that belong to a particular scheme - e.g. an organization's staff numbers, or the primary keys of a database.

### <a id="8adf110d-ef60-4f98-8d29-bdb92ac83537"></a>Nation
The people of a Country (or group of Countries recognised as a Nation).

Note: this is distinct to a Country which is the land mass under control by the Nation, though ISO Country codes are regularly used to also identify Nations. 


### <a id="689655c6-d1ed-454a-ad88-cddd7e34668c"></a>Nickname
A PersonName that is an unofficial or casual name

Note:
An nickname will often be applied to a State of the Person, as these tend to be non-permanent names


### <a id="614ee53a-7d7e-4ec3-adfe-717993b33ff6"></a>NotForProfitOrganization
An Organization that reinvests or distributes all of its income, so that it makes no profit.

### <a id="0c6d0460-64c1-4f18-9e40-6acf68eff05f"></a>Observation
An Activity where a State is observed by another State (e.g. a Person or InformationProcessingSystem).


### <a id="6740ad35-e10e-4d52-97d0-1c13cee004d6"></a>Observed
A Participation of the thing being observed


### <a id="df9f0577-950b-4768-87a6-c9f651c0ebf7"></a>Observer
An ActiveParticipation where a State observes another State in an Observation - e.g. a person watching a vehicle, or a camera recording it.

### <a id="e09d8f52-5b28-4ee6-af3a-935467b8dc45"></a>Organization
An Actor  whose coordinated human members form a unified, responsible actor within a shared spatiotemporal extent. Can be considered a fusion of states of persons which is both as a collective a responsible actor and a human-made system.




### <a id="8ac8c943-9449-4a10-839b-107b3e5d712f"></a>OrganizationIdentifier
An Identifier used to identify an Organization.

Examples: a DUNS number, a VAT number, a Companies House number, a registered charity number.

### <a id="bcbeed33-5dd4-4af8-97d8-a5e784d3cd84"></a>OrganizationName
A Name used to refer to an Organization.

### <a id="72710367-542e-48c1-bf36-e3552f80d6fe"></a>OSGridReference
A GeoIdentity that is an Ordnance Survey Grid Reference - i.e. pertaining to Great Britain.


### <a id="d4a2871b-b281-42a1-aa43-b3de9f5123c9"></a>OwnedLegally
A RightTo in a LegalOwnership - i.e. the State that is legally owned.

### <a id="b47636e7-e6c4-456f-b755-8ad164240a33"></a>Participation
A temporal part which participates in an Activity.

### <a id="20bba6fa-cd95-4232-837e-c49564401315"></a>ParticipationInGovernance
A Participation where a PersonOrOrganization takes part in a GovernanceActivity - e.g. a candidate standing in an election.

### <a id="244a8229-b9b1-4a12-9d19-aa0eb090397e"></a>ParticularPeriod
A Period that is a specific, contiguous extent of time.
IMPORTANT NOTE: The URI of a ParticularPeriod shall be encoded in UTC (Coordinated Universal Time) and as follows:
http://iso8601.iso.org/20070118T153000
Where the content after the / is encoded without punctuation and without the trailing "Z". In the example above, the punctuated equivalent would be "2007-01-18T15:30:00Z"
The reason behind using a URI is that receiving systems can resolve the periods of time and de-duplicate. 
Examples:
Tuesday 28th August 2018
2016
December 1944


### <a id="741940e7-e8c9-4ac5-84d5-587edf94316a"></a>PartNumber
A unique Identifier for a kind of HumanMadeSystem. Note: this is different from a serial number which is unique to each HumanMadeSystem.

### <a id="22ff57c4-8d8e-4dd9-9a13-c1bf545a76b5"></a>PartOfFacility
RealEstate that is contained within a Facility - e.g. a room, laboratory, floor, etc.



### <a id="0b6c41d7-1cbe-4e4d-bf97-71ef8ecc088d"></a>PartyInCommunication
An Activity that is part of (usually one end of) a Communication.

Sometimes, all we know about a PartyInCommunication is their Identifier (phone number, e-mail address, maybe even just an IP address) so the isIdentifiedBy relationship may be applied to PartyInCommunication


### <a id="673a1da9-3a5d-4310-9752-f0899f31de5d"></a>Person
A human Living Organism and Actor with a spatiotemporally bounded existence from birth to death.

### <a id="2fc68ab4-c9ca-4f8b-aecf-9c400c43ad1a"></a>PersonInCommunication
An ActiveParticipation where a Person communicates in a PartyInCommunication.

### <a id="7f24585b-f372-4e3b-86c8-c15c702252d7"></a>PersonName
A Name used to identify / refer to a Person

Note: this is the full name as known to the organization managing the NamingScheme. For first names, surnames, etc. use a subtype of PersonName

A PersonName may be composed of Surname, GivenName, etc. using the inRepresentation relationship


### <a id="cc6c3605-ccf7-4f23-af4c-0be46f1fb5f5"></a>PersonOrOrganization
An Actor that exists as a spatiotemporally bounded state exhibiting coherent agency, either as a single agent (Person) or as an organized collection of agents (Organization).

### <a id="b42cfb5b-1501-4d8d-9a14-5e21286fc371"></a>PersonTitle
The title associated with the name of the person.


### <a id="55e04625-48ec-4b77-8150-4c8324594ad5"></a>PlaceOnEarth
A State that is a physical chunk of the earth that provide useful subdivisions for locating other states within e.g. chunks of land, airspace, land and airspace, countries, continents, economic areas, buildings, settlements etc. Regions of earth can be spatially separated (e.g. economic areas).

### <a id="9da639df-9d82-42c6-85e6-153790f6bdb1"></a>Possession
An Access activity where a PersonOrOrganization has a State in their possession.

Note: this is separate to ownership - e.g. the possessor may well be the owner (use LegalOwnership) but may also be a result of borrowing, theft or temporary custodianship. 


### <a id="5aa9b0b5-3219-4d62-b41a-9f3452c8b831"></a>PostalCode
A GeoIdentity used to (partially) identify an address


### <a id="d5618a34-72b6-4b6f-a139-e89520ab8d05"></a>Provision
A Participation where an Artefact is used to provide the service in an Account - e.g. a bank card for a bank account, or a router for an internet service.

### <a id="ddef4a69-71a5-490f-98ce-6e55f8298feb"></a>published
ParticularPeriod of publication of the respective document.


### <a id="3d107859-1c19-4568-9d2f-2a4f2a9e4650"></a>RealEstate
A PlaceOnEarth that has been defined or constructed for the purpose of ownership.


### <a id="886997cb-23d6-4e9b-a432-769ba6ae0a95"></a>Recognizer
A Participation where a PersonOrOrganization recognizes the right in an Entitlement - e.g. the organizer of a concert, or a nation whose laws uphold the right.

### <a id="6b68585b-ab19-48a0-8254-1d6768f88833"></a>RecurringTimespan
An IntermittentTimespan made up of regularly recurring timespans - e.g. every Tuesday from 28 August 2018 to 2 October 2018. The recurrence is described by an ICalRepresentation, and the whole is bounded by a start and an end ParticularPeriod.

### <a id="de6b8201-3ff0-4dba-9b2a-01bb02dc6ec3"></a>RegionalConstituency
An Organization of human members associated with a specific place on Earth, forming a unified, spatiotemporally bounded collective actor. The people can be residing or entitled to reside or vote in a particular place on Earth.


### <a id="eb604fc5-9503-4dcb-aa73-e88eab5aad0d"></a>RegionOfCountry
A PlaceOnEarth that is a general subdivision of a Country e.g. cities, towns, counties, states, etc.

### <a id="25fc7fb1-c913-4aa5-a195-79851bd26149"></a>Religion
An Organization made up of all the people who share the same religious belief. A Religion may be part of another Religion - e.g. Catholicism as part of Christianity.

### <a id="3435e326-9a16-4cde-b691-b998f89ba6e0"></a>ReligiousOrganization
An Organization formed around a particular religious belief.

### <a id="d71ca01c-58a9-48a5-b92c-589df7519f47"></a>ReplaceableLifespan
A fusion of integral parts that can be installed and uninstalled with its identity persisting throughout any period of installation or uninstallation. Replaceable lifespans are not inherently integral or dependants of a whole.

### <a id="a4a8f4f5-edc5-48a9-a926-024a25801f5f"></a>Representation
A SetOfSigns that symbolize or refer to other <i>Things.</i> Examples: 
(1) an identifier used for a Person; 
(2) an photograph of a vehicle; 
(3) a document (though not an individual copy of a document) 
<i>
</i><i>Signs</i> are <i>States</i> that symbolize or refer to other <i>States</i>. They can take many forms: a spoken or written word, a drawing, a printed symbol, or any other communicative mark. In most situations we are not concerned with individual instances of a sign. For example, no single occurrence of the word "IES" in this document, on its own represents the IES ontology. Rather, any occurrences -whether printed on paper, scribbled in a notebook, or stored digitally, conveys the reference. For this reason, the use of SetOfSigns, or more specifically Representations are more useful. An exception might be a specific, unique sign (for example, graffiti on a particular vehicle) where that single occurrence is significant. This differentiation between individual instances of a sign and the collection is useful in regards to documents (see IndividualDocument for more details).
Sometimes it is important to establish arbitrary categories of Representation - such as "pictures of kittens" or "educational films". A <i>SetOfRepresentations</i> can be used to collect together all Representations of similar content.


### <a id="f014d221-b422-4776-bffa-21d53afde0c6"></a>RepresentationScheme
A SetOfRepresentations that collects the Representations belonging to one scheme - e.g. a classification or a coding system.

### <a id="344e42f1-2ac3-4fe8-bf30-c78285944484"></a>representationValue
The exemplar text, number, etc. of a Representation


### <a id="a8b29c2f-f558-48ca-a3d4-7f05d067d384"></a>RightGrantingArtefact
A Participation where an Artefact grants the right in an Entitlement - e.g. a printed ticket that gives entry to a concert.

### <a id="71f225ee-0dae-4363-9d8e-bc5b34db62f3"></a>RightHolder
A Participation where a PersonOrOrganization holds the right in an Entitlement.

### <a id="9e747a74-553d-4d62-b0f5-e66afd9679f2"></a>RightTo
A Participation where a State is what the right in an Entitlement applies to - e.g. the seat at a concert, or the house that is owned.

### <a id="327f0797-a422-4456-806c-5aaa1e954f29"></a>RoomNumber
A GeoIdentity used to identify a room within a building - e.g. "Room 101".

### <a id="08f7bc6a-0df3-4bae-8cd9-5eb21e3f6ff1"></a>schemeMasteredIn
A couple linking a NamingScheme to the InformationProcessingSystem that is the master for its Names - i.e. each Name is unique only within that system.

### <a id="20d7d2a7-0b41-417a-afab-9ecb97dc710e"></a>schemeOwner
A couple linking a NamingScheme to the PersonOrOrganization that governs and uses it.

### <a id="ae5d82ec-1024-4f49-ad0d-f7cf7486a296"></a>SerialNumber
An Identifier for HumanMadeSystem that has been assigned at manufacture. Example Value: 123ABC456DEF.



### <a id="fec11cc7-b62f-42fc-806b-c45c2d026021"></a>SetOfCharacterStrings
The powertype of CharacterString. An instance of this is a set that contains character strings.


### <a id="a2c3a0dc-2f0d-46ec-9e7e-b7ad443397fc"></a>SetOfIndividualDocuments
The powertype of IndividualDocument. An instance of this is a set that contains individual documents.


### <a id="322b471c-b825-4862-b974-29a18c211f43"></a>SetOfInformationProcessingSystems
The powertype of InformationProcessingSystem. An instance of this is a set that contains information processing systems.

### <a id="d2e0d19c-d606-4a06-8170-c680ec9734ce"></a>SetOfLivingOrganisms
The powertype of LivingOrganism. An instance of this is a set that contains living organisms.

### <a id="49585484-74e3-4ce1-98e3-12cc89379a35"></a>SetOfNames
The powertype of Name. An instance of this is a set of Names. Note that Name itself is a set of character strings.

### <a id="a368032e-957e-46de-adba-535d9062b8e2"></a>SetOfPersons
The powertype of Person. An instance of this is a set that contains persons.

### <a id="7814f7f3-b1f9-4bee-a35d-82eff80d1f3c"></a>SetOfRepresentations
The powertype of Representation. An instance of this is a set of Representations. Note that Representation itself is a set of signs.


### <a id="bb9fd5e2-98d1-4690-b8c8-08796fdae208"></a>SetOfSetOfSigns
The powertype of SetOfSigns. An instance of this is a set that contains sets of signs.

### <a id="4e054f55-b874-4f4d-b5f3-30963d987a3e"></a>SetOfSigns
The powertype of Sign. An instance of this is a set that contains signs.

### <a id="09d717ce-d867-424f-ab02-906723e41f82"></a>SetOfCRSPlaces
A SetOfGeodeticPlaces that is a coordinate reference system: the set of all geodetic places that can be expressed in that system, such as its points, lines and polygons. The URI for a SetOfCRSPlaces must correspond to one in a CRS registry. URIs from the Open Geospatial Consortium (OGC) CRS registry are recommended. For example: http://www.opengis.net/def/crs/EPSG/0/4326 for WGS 84 and http://www.opengis.net/def/crs/EPSG/0/27700 for OSGB36 / British National Grid.

### <a id="4af4cc56-f44f-4578-939c-0df62e3027ae"></a>SetOfGeodeticPlaces
The powertype of GeodeticPlace. An instance of this is a set that contains geodetic places.

### <a id="0dea64c8-e003-488f-b9e6-a8178fc65be7"></a>SetOfStatesWithParticularDuration
A SetOfStates where all members are states with the same temporal duration e.g. all states that are 2 hours and 30 minutes long in duration.

IMPORTANT NOTE: The URI for a SetOfStatesWithParticularDuration must include a valid xsd:duration string. Use the following pattern to construct the full URI:

{{ies-core-namespace}}StateWithDuration{{xsd:duration-representation}}

For example -
http://purl.org/ies/core/v1/ont/StateWithDurationPT2H30M
is the URI for states with a duration of 2 hours and 30 minutes.

The reason behind using such a URI is that receiving systems can resolve the durations and de-duplicate. 

Examples:
States with duration 45 seconds (PT45S)
States with duration 4 days, 12 hours (P4DT12H)
States with duration 1 year, 3 days, 2 hours, 5 minutes (P1Y3DT2H5M)

### <a id="18182b3f-22e3-4682-a4ce-5bd09e6c3c09"></a>SetOfTimeBoundedStates
A SetOfStates whose instances all begin and end within the bounds specified for the set. In other words, a set that is defined by the temporal extent of its members. 

Note, if either the begin or end bound are missing, it is taken to be indeterminate. For example, if the begin bound is 1st Jan 2018, the set has instances that all started after that date, and their end is irrelevant. 

Example:
Everything that began and ended in the year 1900 - this would include all activities that took place within that year (but did not extend beyond it), everything created and destroyed within that time, and everything that was born and died during the period. 


### <a id="3f29e849-d48b-43ad-8d3c-0dfd553e7625"></a>SetOfUniverseMates
A SetOfStates whose members are all part of the same universe (universe-mates).

### <a id="310edd2b-0086-4fc7-ba59-46ac001b0ebf"></a>Sex
An instance of this is a set of living organisms which share the same sex.


### <a id="0600cef2-32e9-4cbd-899a-1319379aebab"></a>Sign
An individual utterance (e.g. a spoken word, a written word, a drawn or printed symbol, etc.) that signifies a State - i.e. uttered in order to refer to something

### <a id="d145d3ef-5d69-4ecd-97ba-47dabd663bb5"></a>similarState
An rdf:type relationship that asserts a State is a member of a SimilarUniverseMates - i.e. it is similar to the other members.

### <a id="7a24f038-9167-45b3-91c5-7f4ac9729d53"></a>SimilarUniverseMates
A SetOfUniverseMates whose few members are similar to each other in a particular way - e.g. two people who look alike.

Note: if the similarity is shared by a large part of a population, such as the color of a vehicle, use a Characteristic instead.

### <a id="90de0c27-8ee7-4e15-92a5-031319613db5"></a>Skill
A Capability and SetOfPersons whose members all have the same skill - e.g. people able to drive a car.

### <a id="4efe40ac-08c0-40b7-bc68-b11d0306ee78"></a>spokenLanguage
The language in which someone is proficient


### <a id="8343be41-469d-40b8-bff2-1c3b78488d6f"></a>startBoundOfSet
A couple linking a SetOfTimeBoundedStates to the ParticularPeriod that marks the beginning bound date of its instances


### <a id="ee38c8df-437f-46cc-92f5-45bd93724afe"></a>Surname
A PersonName that is their inherited or married name

Note:
A surname will often be applied to a State of the Person, as names tend to change over time


### <a id="a0cf4d1d-294d-41ca-8baa-b8bc12efe9b2"></a>System
A Fusion of Integral Parts whose constituent states are functionally or causally interdependent, forming an organized whole whose identity depends on the continued interaction of those parts within a shared spatiotemporal extent.
For example, a motorized road vehicle - made up of an engine, a chassis and wheels.


### <a id="1ee0fdbc-cd86-4bc7-bc55-8c7840593bff"></a>Team
An Organization formed around a particular pursuit or task.

### <a id="6580ef28-1512-4ed7-b321-75e5ecea670a"></a>Tendency
A Disposition where all the instances share the same tendency
Similarly, a Person may be assessed as having a tendency towards violence based just on what they say and threaten to do, but may not have actually been violent.
Example: People who tend to violence


### <a id="ea37530e-a5c7-46d4-9a47-68dfb03e843c"></a>TerroristOrganization
An Organization that carries out acts of terror to achieve a political or ideological goal.

### <a id="068b5b19-170e-4766-959d-2e00e412b568"></a>Ticket
A WorkOfDocumentation that grants a right to take part in an Activity - e.g. to travel on a train or attend a concert. A Ticket can have many copies (IndividualTickets), printed or stored on devices.

### <a id="53d0d18a-d2da-41fd-bd59-9092874411bd"></a>Title
The title of the respective document.


### <a id="36d10e0e-9301-4295-ad6d-16ef5f9ea82a"></a>TOID
TOIDs (TOpographic IDentifiers) are unique and persistent identifiers created and managed by Ordnance Survey Great Britain to identify topographic objects in OS datasets. 

Example: the TOID for the Tower of London is osgb1000006032892.


### <a id="5bccfd0d-d48e-4765-83f6-7056d7cd89a2"></a>TransactionActivity
An Activity that is a step in buying, selling or exchanging something - e.g. placing an order, negotiating a price, or the Exchange itself. A TransactionActivity may be part of an EndToEndTransaction.

### <a id="4cf340d7-474d-40d7-9416-102964083670"></a>TransactionParticipant
The parties involved in the transaction. These are normally the same parties as the RightHolders to the items which are part of the transaction e.g. those that have the right to sell a set of goods and those that own the money to pay for them.

### <a id="2d2db9cc-7e06-45ca-b239-03603271cb32"></a>Usage
An Access activity where a PersonOrOrganization uses a State.

Note: more often than not, this will be a statement of occasional use, so the Access should also be an IntermittentAccess. On rarer occasions, it may be used to highlight a single, continuous use, but generally this would be modelled with the appropriate type of Activity and Participations


### <a id="2a33309a-f899-469f-8133-db01cfdb5e68"></a>Vehicle
A HumanMadeSystem that provides a means of transportation - e.g. a car, an aircraft or a ship.

### <a id="b9acf20b-311c-4be0-bfd4-a86912c80692"></a>VersionNumber
The number or code that identifies the version of something.


### <a id="3f57b7ac-28b9-445d-bb0b-fe4405a6c933"></a>versionOf
An rdfs:subClassOf relationship between a VersionOfDocument and the WorkOfDocumentation it is a version of.


### <a id="c49821cb-0b40-4cbd-835e-557fdd018663"></a>VersionOfDocument
A WorkOfDocumentation and a SetOfTimeBoundedStates that is a versionOf a WorkOfDocumentation


### <a id="068fd872-409b-4565-8ea3-00d9a515ec60"></a>WorkOfDocumentation
A Representation that is the general case of a document - i.e. "War and Peace" as opposed to "My copy of War and Peace".


