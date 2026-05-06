# 1.1.0 Release Plan

> Released 2025-10-27

- [Release Notes](https://github.com/openmobilityfoundation/curb-data-specification/releases/tag/1.1.0)
- [Release Draft](https://github.com/openmobilityfoundation/curb-data-specification/pull/200) - [all changes](https://github.com/openmobilityfoundation/curb-data-specification/pull/200/files) - [browsable dev branch](https://github.com/openmobilityfoundation/curb-data-specification/tree/dev) - [leave comments](https://github.com/openmobilityfoundation/curb-data-specification/pull/200#previewable-comment-form-component-63646227-99b5-4a97-bade-c12e7a9649bb-title)
- 1.1.0 Milestone: [Issues and Pull Requests](https://github.com/openmobilityfoundation/curb-data-specification/milestone/4)
- [Working Group Meetings](https://github.com/openmobilityfoundation/curb-data-specification/wiki#meeting-agendas)
- [Web page](https://www.openmobilityfoundation.org/announcing-cds-1-1-a-smarter-more-connected-future-for-the-curb/)

## Version

According to our semantic versioning, this is a [minor release](https://github.com/openmobilityfoundation/governance/blob/main/technical/ReleaseGuidelines.md#versioning).

## Features

The 1.1.0 minor release includes the following features.

**Summary**

* Curb Objects: Define the physical and digital assets that make up the curb — from signs and meters to EV chargers and bike corrals — for a clearer, more consistent picture of curb infrastructure and usage.
* Enforcement: Capture when and where violations or citations occur, including double parking, to help cities measure compliance and target problem areas.
* Payment Methods: Track multiple payment types, methods, and transaction IDs to support flexible, transparent pricing and easy integration across vendors.
* Real-Time Events: Share activity data with agencies as it happens, enabling more responsive, data-driven management of dynamic curb zones.
* External References: Connect CDS data fields with any related standard such as WZDx, CWZ, GBFS, GTFS, and MDS, expanding interoperability across the mobility ecosystem.
* Computer Vision & Vehicle Properties: Reflect advances in camera-based sensing and automated detection by expanding recordable vehicle attributes — from identifiers and propulsion types to size and permit details — for richer operational insight, including confidence levels for edge detection.
* Additional Features: Includes upgrades like custom attributes, policy and curb color, event tracking metrics, and more details in curb, policies, rules and events.

**General**

- Linking to External Overlapping Data Sources (WZDz, CWZ, etc) #[96](https://github.com/openmobilityfoundation/curb-data-specification/pull/96)
- New data providers #[167](https://github.com/openmobilityfoundation/curb-data-specification/pull/167)

**New Features**

- Curb Objects #[126](https://github.com/openmobilityfoundation/curb-data-specification/pull/126)

**Curbs API**

- Name and description in Policy and Rule #[175](https://github.com/openmobilityfoundation/curb-data-specification/pull/175)
- Add a currency field for Rates #[120](https://github.com/openmobilityfoundation/curb-data-specification/issues/120)
- Add more Curb Zone Availability info #[97](https://github.com/openmobilityfoundation/curb-data-specification/issues/97)
- Add linestring geometry to curb zone #[171](https://github.com/openmobilityfoundation/curb-data-specification/issues/171)
- Define unique constraint on Policy [#178](https://github.com/openmobilityfoundation/curb-data-specification/pull/178)
- Add color options to Policy in the Curbs API #[195](https://github.com/openmobilityfoundation/curb-data-specification/pull/195)

**Events API**

- Add Payment Channel and Method #[158](https://github.com/openmobilityfoundation/curb-data-specification/pull/158)
- Provide double parking event locations #[149](https://github.com/openmobilityfoundation/curb-data-specification/issues/149)
- Define geometry for event_location Point #[129](https://github.com/openmobilityfoundation/curb-data-specification/issues/129)
- Publishing events via Push mechanism #[99](https://github.com/openmobilityfoundation/curb-data-specification/issues/99), #[180](https://github.com/openmobilityfoundation/curb-data-specification/pull/180)
- Add start and end time as query parameters #[107](https://github.com/openmobilityfoundation/curb-data-specification/issues/107)
- Vehicle properties and computer vision fields #[196](https://github.com/openmobilityfoundation/curb-data-specification/pull/196)
- Adding Enforcement Attributes to Demand Data #[179](https://github.com/openmobilityfoundation/curb-data-specification/pull/179)

**Metrics API**

- New Metric Type to Handle Additional Demand Sources #[174](https://github.com/openmobilityfoundation/curb-data-specification/issues/174)

## Timeline

### Approval

| | Date | Name |
|---|---|---|
| 🟡 | Jan-Mar 2026 | Start next release work |
| ✅ | Oct 27 2025 | Release launched |
| ✅ | Oct 14 2025 | Official Release Approved |
| ✅ | Oct 1 2025 | Board Review |
| ✅ | Sep 25 2025 | Technology Council Recommend to Board |
| ✅ | Sep 17 2025 | Technology Council Review |
| ✅ | Sep 15 2025 | Steering Committee Approval |

### Development

| | Date | Name |
|---|---|---|
| ✅ | Sep | Release Candidate ready |
| ✅ | Aug 26 | WGSC Checkpoint: Review |
| ✅ | Aug | RC Finalization |
| ✅ | May 31 | Pull Request Submission Deadline |
| ✅ | May 9 2025 | Issue Submission Deadline |
| ✅ | Mar 2024 - Jul 2025 | Decisions and Consensus |
| ✅ | Oct 2024 - Jun 2025 | Implementation and Coding |

### Planning

| | Date | Name |
|---|---|---|
| ✅ | 2024 | Feature Proposals | 
| ✅ | 2024 | Set Goals |
| ✅ | 2023 | Release preparation |

_Status Key:_ 

- ✅ Complete
- 🟡  In Progress
- 🟥 Not Started