<!-- Generated from "05 NRA Optional functionality guideline - v1.1 draft.docx" by tools/docx2md.sh – do not edit, edit the .docx -->

**Purpose:** This guideline defines how optional functionality is documented and represented within the NAP Reference Architecture (NRA). It covers both the **functionality list** and the **Enterprise Architect (EA) model**, ensuring clear differentiation between mandatory and optional elements.

**Audience:** NRA maintenance team.

**Status**: draft 1.1 of 3 December 2026; version 1.0 approved on 20 October 2026

| Version | Author                        | Note                                                                                                                                                                                                                                        |
| ------- | ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 0.9     | Petr Bureš                    | First proposal                                                                                                                                                                                                                              |
| 1.0     | Petr Bureš, Claude            | Title corrected; RequirementLevel mandatory with derivation rule; colour via diagram legend; template and check. Approved on 20 October 2026.                                                                                               |
| 1.1     | Claude (draft for Petr Bureš) | Standard introductory sentences for mandatory and optional facilities instead of the keyword OPTIONAL; check rule adjusted. Level of a function also from the Requirements of its Module; list structure of the EA Model section corrected. |

# Scope

To support transparency and consistency, optional functionality of the NAP must be explicitly recorded. This requires a visual and structural distinction between mandatory and optional elements in two phases:

  - **Collection phase**: compiling functionality in a list or table.

  - **Modelling phase**: representing functionality in the EA model.

# Introduction

Optional functionality is identified during the initial and review phases. It may range from:

  - Simple actions or tasks that extend required functionality.

  - Complex new features that go beyond the original purpose of the NAP.

This work supports the rethinking of NAP types, distinguishing between **core** and **optional** functionality.

# Documentation Phases

Optional functionality is recorded and differentiated in two products:

## Functionality List

1.  A Word file containing a classified list of functionalities.

2.  Each functionality is broken down into concise processes, each performing a single task.

3.  Mandatory vs. optional is indicated in one of two ways:
    
    1.  **Tabular representation**: a column “Optional” marked with an “X”.
    
    2.  **Linear representation**: the mandatory items are introduced by the sentence “This Function shall be capable of providing the following mandatory facilities:” and the optional items by the sentence “This Function could be capable of providing the following optional facilities:” Optional items are not placed among the mandatory ones.
    
    <!-- end list -->
    
    1.  ## EA Model

<!-- end list -->

1.  Functions are represented as objects in the EA functional view of the NAP.

2.  Each Low Level Function has the tagged value RequirementLevel; the tag is mandatory, and MANDATORY is the default while the level is not decided. The values are:
    
    1.  **MANDATORY** – element contains only mandatory functionality.
    
    2.  **OPTIONAL** – element contains only optional functionality.
    
    3.  **MANDATORY\_PLUS** – element is a mix of mandatory and optional functionality

3.  The level follows the Requirements linked to the function and to the Module that implements it (see Guideline 03): only MANDATORY requirements → MANDATORY; only OPTIONAL → OPTIONAL; both → MANDATORY\_PLUS. A function reached by no Requirement keeps MANDATORY until the team decides otherwise.

4.  Visual differentiation:
    
    1.  Elements with RequirementLevel = OPTIONAL are displayed in a distinct colour. The colour is applied with a diagram legend bound to the tagged value RequirementLevel, so that it follows the tag automatically and is explained on every functional diagram.

5.  The description of a function lists its facilities under standard introductory sentences: mandatory facilities under “This Function shall be capable of providing the following mandatory facilities:”, optional facilities under “This Function could be capable of providing the following optional facilities:” A MANDATORY function has only the first sentence, an OPTIONAL function only the second, a MANDATORY\_PLUS function both, in this order. The sentences replace the keyword **OPTIONAL** used up to version 1.0.

6.  The documentation template for functions (NC\_NNN\_Functions) prints RequirementLevel next to the function name.

7.  Optional functions may have their own dataflows. These can connect either to the functions they extend (via IN/OUT flows) or to other functions.
    
    1.  ## EA Rules for Creating Optional Functional objects in Model

New optional functionality should be created when:

  - There is a clear delineation between mandatory and optional functionality.

  - Graphical representation is needed to express functionality as optional.

  - Optional functionality introduces new IN and OUT dataflows.

  - New optional functions and new OPTIONAL parts get the tagged value since with the NRA version that introduced them (see Guideline 06).

  - tools/check.py checks that the introductory sentences match the RequirementLevel (MANDATORY: the mandatory sentence only; OPTIONAL: the optional sentence only; MANDATORY\_PLUS: both) and warns about functions without RequirementLevel.
