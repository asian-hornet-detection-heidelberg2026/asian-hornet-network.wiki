# Asian Hornet Detection and Heatmaps
An open, low-cost sensor network that detects the invasive Asian hornet (_Vespa velutina_) and turns detections into maps that help beekeepers find nests. Native European hornets (_Vespa crabro_) are protected, so the system must tell the two species apart.

**Guiding Question**: How can a cheap, self-sufficient sensor network continuously measure hornet activity by species and turn it into maps that lead search teams to nests?

**Out of scope**: Killing traps, nest removal, and any form of pest control. We observe and measure; we do not fight the hornet.

**Repository** : https://github.com/asian-hornet-detection-heidelberg2026/asian-hornet-network

**Product Owner** : Christoph Hahn

**Scrum Master**: Priyanka Swain

## TEAMS
| Team | Subsystems | Members | Lead |
|---|---|---|---|
| Audio | 1 Sensing (audio), 4 Edge ML | Ajay, Priyanka | Ajay |
| Data and Map | 6 Backend, 7 Maps/GIS | Ran, Liu | Liu |
| Station and Transfer | 1 Sensing (camera), 2 Power, 3 Transfer | Sahithi, JiaCheng, Prudhvi| TBD |

Architecture lead: Prudhvi

## Project organisation

- [[Team and Roles]]
- [[Workflows]]
- [[Definition of Done]]
- [[Code of Conduct]]
- [[Meetings]]
- [[Sprint Reviews and Retrospectives]]

## Technical documentation

- [[Architecture]]
- [[Glossary]]
- [[References]]
- [[AI Usage Log]]

## State of the art (one page per subsystem)

1. [[SotA 1 Sensing]]
2. [[SotA 2 Power]]
3. [[SotA 3 Transfer]]
4. [[SotA 4 Edge ML]]
5. [[SotA 5 Server ML]]
6. [[SotA 6 Backend]]
7. [[SotA 7 Maps and GIS]]
8. [[SotA 8 Field Validation]]

## Roadmap

| Sprint | Goal |
|---|---|
| 0 | Framework in place: repository, wiki, board, roles, Definition of Done, Code of Conduct, workflows |
| 1 | State of the art per team; claims to verify are checked |
| 2 | Requirements and interfaces v0 agreed |
| 3 | Architecture and design variants decided as ADRs |
| 4 | Simulated data flows end to end: test node, MQTT, SensorThings, map |
| 5 | Full concept and field test plan for spring |

Task board: Hornet Scrum Board (GitHub Project of this organisation)



