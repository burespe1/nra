<!-- Generated from "08 NRA Views content guideline - v0.1 draft.docx" by tools/docx2md.sh – do not edit, edit the .docx -->

**Purpose:** This guideline defines what the elements of the Motivation Layer, the Organisational View, the Functional View, the Physical View and the Information Objects contain, how they are connected and in which order they are worked on. It completes Guidelines 01–05 (Specifications, KPIs, Requirements, Interfaces, optional functionality) and Guideline 07 (names, Keywords, connector conventions).

**Audience:** NRA maintenance team.

**Status:** draft 0.1 of 3 December 2026

| **Version** | **Author**                    | **Note**                                                                                                                                                                                                                       |
| ----------- | ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 0.1         | Claude (draft for Petr Bureš) | First proposal after the review of the guidelines (decision of 3 December 2026): content of the views, connectors between them aligned with the FRAME Meta Model 5.3, Information Objects contained in the physical data flow. |

# 1 Scope

This guideline covers the elements of:

  - Motivation Layer: Vision, Mission Statement, ITS Domain, ITS Service, Stakeholder, Business Expectation, ITS Service Added Value, User Need Topic, User Need;

  - Organisational View: Actor, Role, Agreement;

  - Functional View: High Level Function, Low Level Function, Functional Data Flow, Data Store, Terminator;

  - Physical View: Subsystem, Module, Physical Data Flow;

  - Information Objects (Supplements\\Information Object).

Excludes: Interfaces (Guideline 04), Specifications, KPIs and Requirements (Guidelines 01–03), optional functionality (Guideline 05), versioning and the review in Word (Guideline 06), names, Keywords and connector conventions (Guideline 07). The element types follow the FRAME architecture (stereotypes FRAME\_…); where this guideline is silent, the FRAME methodology applies.

# 2 Overview

The views are worked on from the motivation to the technology: Motivation Layer → Organisational View → Functional View → Physical View → Communication View (Guideline 04). Every element carries its Keywords (Guideline 07) and the tagged values revised and, for elements created from 2.2.0, since (Guideline 06). Notes are written in English; abbreviations are introduced as in Guideline 07. The connectors follow the FRAME Meta Model 5.3 (FRAME pull request \#95); only the labels of data flows differ: a producer is linked to its data flow with «OUT» and the data flow to its consumer with «IN» (Guideline 07). The figure shows the connections between the views; the connectors inside a view are listed in the chapters below.

![](media/08%20NRA%20Views%20content%20guideline%20-%20v0.1%20draft/image3.png)

*Figure: Connections between the views.*

# 3 Motivation Layer

The Motivation Layer records why the NAP exists and what its stakeholders expect from it.

  - **Vision** – one statement of the desired future state at EU level; one per model. Stakeholder → Vision: «defines»; Vision → Mission Statement: «associate».

  - **Mission Statement** – what the NAP achieves for its users in one or two sentences. Mission Statement → ITS Service: Association «defines».

  - **ITS Domain and ITS Service** – the ITS Service names the service the NAP provides (“Fulfilling National Access Point obligations according to ITS directive”); the tagged value Field of Application gives its area. ITS Service → ITS Domain: «has»; ITS Service → ITS Service Added Value: «delivers». Requirements that apply to the whole service are fulfilled by the ITS Service (Guideline 03).

  - **Stakeholder** – a group with an interest in the NAP. The note states who belongs to the group, its interest and its relation to the NAP. Stakeholder → Business Expectation: «has»; Stakeholder → Vision: «defines».

  - **Business Expectation** (Keywords: Expectation) – one expectation per element, written as “\<Stakeholder\> expects …”. Business Expectation → ITS Service: «defines».

  - **ITS Service Added Value** (Keywords: Benefit) – one benefit of the ITS Service for one or more stakeholders, written as “By \<action\>, \<stakeholder\> \<benefit\>”; the tagged value ITS Added Value Type classifies it. ITS Service → Benefit: «delivers»; Benefit → Stakeholder: «delivers value to».

  - **User Need Topic and User Need** – taken over from the FRAME user needs with their number (e.g. 6.5.1.1) and text (“The system shall …”); the tagged value origin\_guid keeps the FRAME source. User Need → User Need Topic: «belongs to»; User Need → Low Level Function: «served by». Every User Need is served by at least one Low Level Function.

# 4 Organisational View

  - **Actor** – a public or private entity that interacts with the NAP: a definition (“Public or private entity that …”) followed by a NOTE with synonyms used in the legal acts (e.g. Data User for Content Consumer). Actor → Stakeholder: Abstraction «is Type of»; Actor → Role: «performs».

  - **Role** – what an Actor does in relation to the NAP. The note has two sections, each starting with its label: “Key issue:” and “Tasks and responsibilities:”. The tagged values Key Issue, Role Part Of Value Chain, Role Value and Role View are filled when known. Actor → Role: «performs»; every Role is performed by at least one Actor.

  - **Agreement** – an arrangement between two Roles. Name: “\<type of agreement\> (\<abbreviation\> to \<abbreviation\>)”, e.g. “Collaboration Agreement (CA/NB to NO)”. The note has the sections “Parties:”, “Objective:”, “Form:”, “Obligations:” (one sub-list per direction, “\> A to B:”) and “Reference to the EU law:” (or NONE). Role → Agreement: «adheres to» and Agreement → Role: «accepted by», for each of the two parties; Specification → Agreement: «defines» and Agreement → Specification: «use» where a legal act sets the agreement. Requirements that state who is obliged are fulfilled by the Agreement (Guideline 03).

# 5 Functional View

  - **High Level Function** – groups the Low Level Functions of the NAP (F3.6 Operate National Access Point). Low Level Function → High Level Function: Aggregation «component of».

  - **Low Level Function** – name “F\<number\> \<verb phrase\>”. The note lists the facilities as numbered items “(1) The ability to …” under the introductory sentences of Guideline 05; the tagged value RequirementLevel is mandatory. Each function has at least one incoming and one outgoing Functional Data Flow, a parent High Level Function and the Module that contains it (Module → Low Level Function: «contains»).

  - **Functional Data Flow** – name by its ends: fnap.\<mnemonic\>-\<content\> for a flow from a Terminator into the NAP, tnap.\<mnemonic\>-\<content\> for a flow from the NAP to a Terminator (mnemonic of the Terminator, e.g. cc, cp, drs), mt\_\<content\> for a flow between two functions, mt\_load\_\<store\> and mt\_read\_\<store\> for writing to and reading from a Data Store; words joined by underscores. The note starts “It consists of …” (from a Terminator) or “It contains …” and names the data objects. producer (function, terminator, data store) → flow: «OUT»; flow → consumer: «IN» (Guideline 07); Low Level Data Flow → High Level Data Flow: Aggregation «component of»; Functional Data Flow → Physical Data Flow: Association «served by».

  - **Data Store** – name “D\<number\> NAP \<content\>”. The note starts “This Data Store shall be used within the National Access Point. It shall contain information objects that …” and lists the data objects. The tagged values for capacity, security level, backup and archive are filled when known. Data flows connect to the store with «OUT» (store as producer) and «IN» (store as consumer); Module → Data Store: «contains»; Information Object → Data Store: «stored in».

  - **Terminator** – a generic party outside the NAP that exchanges data with it (e.g. NAP Content Provider, Data Requesting System). The note gives a description followed by the sections “Key issue:”, “Area of responsibility:”, “Tasks:” and “Mnemonic:” (e.g. nap.dps), the mnemonic used in the names of its Functional Data Flows. Terminator → Physical Data Flow: «use»; sub-terminator → terminator: Abstraction «is Type of».

# 6 Physical View

  - **Subsystem** – one per NAP type (Metadata Directory NAP, Data Platform NAP). The note starts “The \<type\> sub system represents the hardware/software implementation of the ITS Service. It consists of modules …”. Subsystem → Physical Data Flow: «use».

  - **Module** – a part of a Subsystem that implements Low Level Functions. The note starts “This Module handles …” and names the Data Stores it uses. Module → Subsystem: «hosted by» (to every Subsystem that contains it); Module → Low Level Function, Data Store and Physical Data Flow: «contains».

  - **Physical Data Flow** – the physical exchange between two Modules or between a Module and a Terminator; the name describes the content and the direction, e.g. “Data to Content Consumer”, “Metadata from Content Provider”. The note starts “This Physical Data Flow facilitates information exchange between \<A\> and \<B\>. This exchange concerns …”. Module → Physical Data Flow: «contains»; Subsystem or Terminator → Physical Data Flow: «use»; Functional Data Flow → Physical Data Flow: «served by»; Physical Data Flow → Interface: «use» (Guideline 04); Physical Data Flow → Information Object: «contains».

# 7 Information Objects

An Information Object is an information content defined by a Specification, typically the data categories of a Delegated Regulation (e.g. Multimodal information services). It describes what is exchanged, not how.

  - Location and Keywords: Supplements\\Information Object; Keywords “Information Object”.

  - Content: the note states the subject matter and scope and lists the data categories; the tagged values Type, Subtype, Structure, Source, Size and Validity period describe it; the other tagged values of the profile are not used.

  - Links: Physical Data Flow → Information Object: «contains», from every Physical Data Flow that transports the content; Interface → Information Object: «use»; Information Object → Data Store: «stored in»; Information Object → Specification: «adheres to» (its source, Guideline 01; the FRAME Meta Model 5.3 lists this link for Data Objects, the NRA keeps it for Information Objects).

  - Information Objects are not linked to Functions; a Function reaches them through its Data Flows and Data Stores.

# 8 Checks

tools/check.py already warns about incomplete Functions, Roles without an Actor and Agreements without two parties (Guideline 07). Proposed further warnings, not yet implemented:

  - User Need without «served by»; Module without «hosted by»; Low Level Function without a Module;

  - Physical Data Flow without a source or a target, without a Functional Data Flow or without an Interface;

  - Information Object without «contains».
