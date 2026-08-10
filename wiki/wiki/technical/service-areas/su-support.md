# Support (SU)

Device management, mapping, location services, communications infrastructure.

## Service Packages in This Architecture

### Support Services
*Map management, device management, cybersecurity, communications, object registration, device certification, center/field/vehicle/personnel maintenance, remote access, VRU device transition*

- [Service Package SU03-01(NJDOT)](https://www.consystec.com/nj/web/spinstance.htm?id=/SU03-01(NJDOT))
- [Service Package SU08-01(NJDOT)](https://www.consystec.com/nj/web/spinstance.htm?id=/SU08-01(NJDOT))

## Key Elements (9 total)

| Element | Status | Stakeholder |
|---------|--------|-------------|
| [NJDOT Data Management System](https://www.consystec.com/nj/web/element.htm?id=846) | Planned | NJDOT - New Jersey Department of Transportation |
| [NJDOT Data Management System - Communications](https://www.consystec.com/nj/web/element.htm?id=848) | Planned | NJDOT - New Jersey Department of Transportation |
| [NJDOT MOC-N](https://www.consystec.com/nj/web/element.htm?id=716) | Planned | NJDOT - New Jersey Department of Transportation |
| [NJDOT MOC-S](https://www.consystec.com/nj/web/element.htm?id=429) | Existing | NJDOT - New Jersey Department of Transportation |
| [NJDOT Roadside Units](https://www.consystec.com/nj/web/element.htm?id=834) | Planned | NJDOT - New Jersey Department of Transportation |
| [Private Commercial and Fleet Vehicles](https://www.consystec.com/nj/web/element.htm?id=122) | Existing | Private Commercial Vehicle and Fleet Operators |
| [Private Travelers Personal Computing Devices](https://www.consystec.com/nj/web/element.htm?id=200) | Existing | Private Travelers |
| [Private Travelers Vehicles](https://www.consystec.com/nj/web/element.htm?id=198) | Existing | Private Travelers |
| [Security Credentials Management System](https://www.consystec.com/nj/web/element.htm?id=847) | Planned | SCMS - Security Credentials Management System |

## Interfaces (45 data flows)

Real information flows between elements in this service area, in the form *Source Element → information flow → Destination Element*. Each links to its interface specification.

- Interface: NJDOT Data Management System → data provision → NJDOT Data Management System - Communications — [data provision interface](https://www.consystec.com/nj/web/interface.htm?id=846-848)
- Interface: NJDOT Data Management System → data query → NJDOT Data Management System - Communications — [data query interface](https://www.consystec.com/nj/web/interface.htm?id=846-848)
- Interface: NJDOT Data Management System → data subscription → NJDOT Data Management System - Communications — [data subscription interface](https://www.consystec.com/nj/web/interface.htm?id=846-848)
- Interface: NJDOT Data Management System - Communications → data publication → NJDOT Data Management System — [data publication interface](https://www.consystec.com/nj/web/interface.htm?id=846-848)
- Interface: NJDOT Data Management System - Communications → data publication → NJDOT MOC-N — [data publication interface](https://www.consystec.com/nj/web/interface.htm?id=716-848)
- Interface: NJDOT Data Management System - Communications → data publication → NJDOT MOC-S — [data publication interface](https://www.consystec.com/nj/web/interface.htm?id=429-848)
- Interface: NJDOT Data Management System - Communications → data publication → NJDOT Roadside Units — [data publication interface](https://www.consystec.com/nj/web/interface.htm?id=834-848)
- Interface: NJDOT Data Management System - Communications → data publication → Private Commercial and Fleet Vehicles — [data publication interface](https://www.consystec.com/nj/web/interface.htm?id=122-848)
- Interface: NJDOT Data Management System - Communications → data publication → Private Travelers Personal Computing Devices — [data publication interface](https://www.consystec.com/nj/web/interface.htm?id=200-848)
- Interface: NJDOT Data Management System - Communications → data publication → Private Travelers Vehicles — [data publication interface](https://www.consystec.com/nj/web/interface.htm?id=198-848)
- Interface: NJDOT Data Management System - Communications → data query publication → NJDOT Data Management System — [data query publication interface](https://www.consystec.com/nj/web/interface.htm?id=846-848)
- Interface: NJDOT Data Management System - Communications → data query publication → NJDOT MOC-N — [data query publication interface](https://www.consystec.com/nj/web/interface.htm?id=716-848)
- Interface: NJDOT Data Management System - Communications → data query publication → NJDOT MOC-S — [data query publication interface](https://www.consystec.com/nj/web/interface.htm?id=429-848)
- Interface: NJDOT Data Management System - Communications → data query publication → NJDOT Roadside Units — [data query publication interface](https://www.consystec.com/nj/web/interface.htm?id=834-848)
- Interface: NJDOT Data Management System - Communications → data query publication → Private Commercial and Fleet Vehicles — [data query publication interface](https://www.consystec.com/nj/web/interface.htm?id=122-848)
- Interface: NJDOT Data Management System - Communications → data query publication → Private Travelers Personal Computing Devices — [data query publication interface](https://www.consystec.com/nj/web/interface.htm?id=200-848)
- Interface: NJDOT Data Management System - Communications → data query publication → Private Travelers Vehicles — [data query publication interface](https://www.consystec.com/nj/web/interface.htm?id=198-848)
- Interface: NJDOT MOC-N → data provision → NJDOT Data Management System - Communications — [data provision interface](https://www.consystec.com/nj/web/interface.htm?id=716-848)
- Interface: NJDOT MOC-N → data query → NJDOT Data Management System - Communications — [data query interface](https://www.consystec.com/nj/web/interface.htm?id=716-848)
- Interface: NJDOT MOC-N → data subscription → NJDOT Data Management System - Communications — [data subscription interface](https://www.consystec.com/nj/web/interface.htm?id=716-848)
- Interface: NJDOT MOC-N → misbehavior report → Security Credentials Management System (US: Misbehavior reporting - Secure Internet (ITS)) — [misbehavior report interface](https://www.consystec.com/nj/web/interface.htm?id=716-847)
- Interface: NJDOT MOC-S → data provision → NJDOT Data Management System - Communications — [data provision interface](https://www.consystec.com/nj/web/interface.htm?id=429-848)
- Interface: NJDOT MOC-S → data query → NJDOT Data Management System - Communications — [data query interface](https://www.consystec.com/nj/web/interface.htm?id=429-848)
- Interface: NJDOT MOC-S → data subscription → NJDOT Data Management System - Communications — [data subscription interface](https://www.consystec.com/nj/web/interface.htm?id=429-848)
- Interface: NJDOT MOC-S → misbehavior report → Security Credentials Management System (US: Misbehavior reporting - Secure Internet (ITS)) — [misbehavior report interface](https://www.consystec.com/nj/web/interface.htm?id=429-847)
- Interface: NJDOT Roadside Units → data provision → NJDOT Data Management System - Communications — [data provision interface](https://www.consystec.com/nj/web/interface.htm?id=834-848)
- Interface: NJDOT Roadside Units → data query → NJDOT Data Management System - Communications — [data query interface](https://www.consystec.com/nj/web/interface.htm?id=834-848)
- Interface: NJDOT Roadside Units → data subscription → NJDOT Data Management System - Communications — [data subscription interface](https://www.consystec.com/nj/web/interface.htm?id=834-848)
- Interface: Private Commercial and Fleet Vehicles → data provision → NJDOT Data Management System - Communications — [data provision interface](https://www.consystec.com/nj/web/interface.htm?id=122-848)
- Interface: Private Commercial and Fleet Vehicles → data query → NJDOT Data Management System - Communications — [data query interface](https://www.consystec.com/nj/web/interface.htm?id=122-848)
- Interface: Private Commercial and Fleet Vehicles → data subscription → NJDOT Data Management System - Communications — [data subscription interface](https://www.consystec.com/nj/web/interface.htm?id=122-848)
- Interface: Private Travelers Personal Computing Devices → data provision → NJDOT Data Management System - Communications — [data provision interface](https://www.consystec.com/nj/web/interface.htm?id=200-848)
- Interface: Private Travelers Personal Computing Devices → data query → NJDOT Data Management System - Communications — [data query interface](https://www.consystec.com/nj/web/interface.htm?id=200-848)
- Interface: Private Travelers Personal Computing Devices → data subscription → NJDOT Data Management System - Communications — [data subscription interface](https://www.consystec.com/nj/web/interface.htm?id=200-848)
- Interface: Private Travelers Vehicles → data provision → NJDOT Data Management System - Communications — [data provision interface](https://www.consystec.com/nj/web/interface.htm?id=198-848)
- Interface: Private Travelers Vehicles → data query → NJDOT Data Management System - Communications — [data query interface](https://www.consystec.com/nj/web/interface.htm?id=198-848)
- Interface: Private Travelers Vehicles → data subscription → NJDOT Data Management System - Communications — [data subscription interface](https://www.consystec.com/nj/web/interface.htm?id=198-848)
- Interface: Security Credentials Management System → security credential revocations → NJDOT MOC-N (US: Security Credentials - Secure Internet (ITS)) — [security credential revocations interface](https://www.consystec.com/nj/web/interface.htm?id=716-847)
- Interface: Security Credentials Management System → security credential revocations → NJDOT MOC-S (US: Security Credentials - Secure Internet (ITS)) — [security credential revocations interface](https://www.consystec.com/nj/web/interface.htm?id=429-847)
- Interface: Security Credentials Management System → security credentials → NJDOT MOC-N (US: Security Credentials - Secure Internet (ITS)) — [security credentials interface](https://www.consystec.com/nj/web/interface.htm?id=716-847)
- Interface: Security Credentials Management System → security credentials → NJDOT MOC-S (US: Security Credentials - Secure Internet (ITS)) — [security credentials interface](https://www.consystec.com/nj/web/interface.htm?id=429-847)
- Interface: Security Credentials Management System → security credentials → NJDOT Roadside Units (US: Security Credentials - Secure Internet (ITS)) — [security credentials interface](https://www.consystec.com/nj/web/interface.htm?id=834-847)
- Interface: Security Credentials Management System → security credentials → Private Commercial and Fleet Vehicles (US: Security Credentials - Secure Internet (ITS)) — [security credentials interface](https://www.consystec.com/nj/web/interface.htm?id=122-847)
- Interface: Security Credentials Management System → security credentials → Private Travelers Personal Computing Devices (US: Security Credentials - Secure Internet (ITS)) — [security credentials interface](https://www.consystec.com/nj/web/interface.htm?id=200-847)
- Interface: Security Credentials Management System → security credentials → Private Travelers Vehicles (US: Security Credentials - Secure Internet (ITS)) — [security credentials interface](https://www.consystec.com/nj/web/interface.htm?id=198-847)

## Applicable Standards (2)

Communication and data standards referenced by the interfaces above.

- **US: Misbehavior reporting - Secure Internet (ITS)** — A bundle of standards (RFCs) that groups the common mgmt info bases (MIBs) used to manage IP networks at the transport layer and below using SNMPv3. ([standard](https://www.consystec.com/nj/web/solution.htm?id=90435))
- **US: Security Credentials - Secure Internet (ITS)** — Specifies IEEE 1609.2.1 ([standard](https://www.consystec.com/nj/web/solution.htm?id=58821))

## Related Functional Requirements (73 found)

- [Functional Requirements: Vehicle Intersection Warning](https://www.consystec.com/nj/web/funreq.htm?id=1)
- [Functional Requirements: RSE Queue Warning](https://www.consystec.com/nj/web/funreq.htm?id=106)
- [Functional Requirements: Vehicle Queue Warning](https://www.consystec.com/nj/web/funreq.htm?id=107)
- [Functional Requirements: Transit Center Priority Management](https://www.consystec.com/nj/web/funreq.htm?id=112)
- [Functional Requirements: Emergency Routing](https://www.consystec.com/nj/web/funreq.htm?id=121)
- [Functional Requirements: Transit Vehicle Passenger Counting](https://www.consystec.com/nj/web/funreq.htm?id=127)
- [Functional Requirements: Transit Center Passenger Counting](https://www.consystec.com/nj/web/funreq.htm?id=129)
- [Functional Requirements: CV On-Board Cargo Monitoring](https://www.consystec.com/nj/web/funreq.htm?id=145)
- [Functional Requirements: Emergency Dispatch](https://www.consystec.com/nj/web/funreq.htm?id=150)
- [Functional Requirements: RSE Parking Management](https://www.consystec.com/nj/web/funreq.htm?id=161)
- [Functional Requirements: Parking Area Management](https://www.consystec.com/nj/web/funreq.htm?id=162)
- [Functional Requirements: Transit Vehicle On-Board Trip Monitoring](https://www.consystec.com/nj/web/funreq.htm?id=164)
- [Functional Requirements: Vehicle Situation Data Monitoring](https://www.consystec.com/nj/web/funreq.htm?id=179)
- [Functional Requirements: Fleet Administration](https://www.consystec.com/nj/web/funreq.htm?id=194)
- [Functional Requirements: CV On-Board Safety and Security](https://www.consystec.com/nj/web/funreq.htm?id=197)
- [Functional Requirements: ITS Data Subscription Management](https://www.consystec.com/nj/web/funreq.htm?id=204)
- [Functional Requirements: MCV Winter Maintenance](https://www.consystec.com/nj/web/funreq.htm?id=215)
- [Functional Requirements: RSE Traveler Information Communications](https://www.consystec.com/nj/web/funreq.htm?id=22)
- [Functional Requirements: DDS Data Collection and Aggregation](https://www.consystec.com/nj/web/funreq.htm?id=234)
- [Functional Requirements: TMC Restricted Lanes CV Application](https://www.consystec.com/nj/web/funreq.htm?id=26)
- [Functional Requirements: RSE Restricted Lanes Application](https://www.consystec.com/nj/web/funreq.htm?id=27)
- [Functional Requirements: RSE Environmental Monitoring](https://www.consystec.com/nj/web/funreq.htm?id=31)
- [Functional Requirements: Roadway Field Management Station Operation](https://www.consystec.com/nj/web/funreq.htm?id=310)
- [Functional Requirements: MCM Vehicle Tracking](https://www.consystec.com/nj/web/funreq.htm?id=326)
- [Functional Requirements: MCV Vehicle Location Tracking](https://www.consystec.com/nj/web/funreq.htm?id=328)
- [Functional Requirements: Roadway Environmental Monitoring](https://www.consystec.com/nj/web/funreq.htm?id=33)
- [Functional Requirements: Roadway Data Collection](https://www.consystec.com/nj/web/funreq.htm?id=350)
- [Functional Requirements: TMC Service Patrol Management](https://www.consystec.com/nj/web/funreq.htm?id=373)
- [Functional Requirements: TMC Situation Data Management](https://www.consystec.com/nj/web/funreq.htm?id=380)
- [Functional Requirements: Vehicle Basic Safety Communication](https://www.consystec.com/nj/web/funreq.htm?id=39)
- [Functional Requirements: Transit Center Vehicle Tracking](https://www.consystec.com/nj/web/funreq.htm?id=392)
- [Functional Requirements: TMC Speed Warning](https://www.consystec.com/nj/web/funreq.htm?id=40)
- [Functional Requirements: EV Service Patrol Vehicle Operations](https://www.consystec.com/nj/web/funreq.htm?id=435)
- [Functional Requirements: RSE Emissions Monitoring](https://www.consystec.com/nj/web/funreq.htm?id=440)
- [Functional Requirements: RSE Infrastructure Restriction Warning](https://www.consystec.com/nj/web/funreq.htm?id=46)
- [Functional Requirements: ITS Management Support](https://www.consystec.com/nj/web/funreq.htm?id=479)
- [Functional Requirements: ITS Security Support](https://www.consystec.com/nj/web/funreq.htm?id=480)
- [Functional Requirements: RSE Wrong Way Vehicle Warning](https://www.consystec.com/nj/web/funreq.htm?id=495)
- [Functional Requirements: RSE Work Zone Safety](https://www.consystec.com/nj/web/funreq.htm?id=50)
- [Functional Requirements: MCV Work Zone Support](https://www.consystec.com/nj/web/funreq.htm?id=51)
- [Functional Requirements: RSE Intersection Safety](https://www.consystec.com/nj/web/funreq.htm?id=57)
- [Functional Requirements: Roadway Signal Control](https://www.consystec.com/nj/web/funreq.htm?id=60)
- [Functional Requirements: Personal Pedestrian Safety](https://www.consystec.com/nj/web/funreq.htm?id=66)
- [Functional Requirements: TMC In-Vehicle Signing Management](https://www.consystec.com/nj/web/funreq.htm?id=76)
- [Functional Requirements: TIC Connected Vehicle Traveler Info Distribution](https://www.consystec.com/nj/web/funreq.htm?id=83)
- [Functional Requirements: Light Vehicle Payment Service](https://www.consystec.com/nj/web/funreq.htm?id=84)
- [Functional Requirements: RSE Intersection Management](https://www.consystec.com/nj/web/funreq.htm?id=90)
- [Functional Requirements: Light Vehicle Electric Charging Assist](https://www.consystec.com/nj/web/funreq.htm?id=98)
- [Functional Requirements: Fleet Administration](https://www.consystec.com/nj/web/funreq.htm?id=_el121)
- [Functional Requirements: CV On-Board Cargo Monitoring](https://www.consystec.com/nj/web/funreq.htm?id=_el122)
- [Functional Requirements: ITS Management Support](https://www.consystec.com/nj/web/funreq.htm?id=_el198)
- [Functional Requirements: ITS Data Subscription Management](https://www.consystec.com/nj/web/funreq.htm?id=_el200)
- [Functional Requirements: TMC Situation Data Management](https://www.consystec.com/nj/web/funreq.htm?id=_el219)
- [Functional Requirements: Parking Area Management](https://www.consystec.com/nj/web/funreq.htm?id=_el32)
- [Functional Requirements: Parking Area Management](https://www.consystec.com/nj/web/funreq.htm?id=_el382)
- [Functional Requirements: RSE Parking Management](https://www.consystec.com/nj/web/funreq.htm?id=_el414)
- [Functional Requirements: MCV Vehicle Location Tracking](https://www.consystec.com/nj/web/funreq.htm?id=_el512)
- [Functional Requirements: Transit Vehicle On-Board Trip Monitoring](https://www.consystec.com/nj/web/funreq.htm?id=_el625)
- [Functional Requirements: Parking Area Management](https://www.consystec.com/nj/web/funreq.htm?id=_el720)
- [Functional Requirements: EV Service Patrol Vehicle Operations](https://www.consystec.com/nj/web/funreq.htm?id=_el812)
- [Functional Requirements: ITS Management Support](https://www.consystec.com/nj/web/funreq.htm?id=_el834)
- [Functional Requirements: RSE Environmental Monitoring](https://www.consystec.com/nj/web/funreq.htm?id=_el842)
- [Functional Requirements: ITS Data Subscription Management](https://www.consystec.com/nj/web/funreq.htm?id=_el846)
- [Functional Requirements: TMC Situation Data Management](https://www.consystec.com/nj/web/funreq.htm?id=_el864)
- [Functional Requirements: TIC Connected Vehicle Traveler Info Distribution](https://www.consystec.com/nj/web/funreq.htm?id=_el876)
- [Functional Requirements: Parking Area Management](https://www.consystec.com/nj/web/funreq.htm?id=_el889)
- [Functional Requirements: RSE Environmental Monitoring](https://www.consystec.com/nj/web/funreq.htm?id=_el898)
- [Functional Requirements: Transit Center Vehicle Tracking](https://www.consystec.com/nj/web/funreq.htm?id=_el904)
- [Functional Requirements: TIC Connected Vehicle Traveler Info Distribution](https://www.consystec.com/nj/web/funreq.htm?id=_el921)
- [Functional Requirements: Vehicle Basic Safety Communication](https://www.consystec.com/nj/web/funreq.htm?id=_el922)
- [Functional Requirements: Light Vehicle Electric Charging Assist](https://www.consystec.com/nj/web/funreq.htm?id=_el932)
- [Functional Requirements: Transit Vehicle On-Board Trip Monitoring](https://www.consystec.com/nj/web/funreq.htm?id=_el934)
- [Functional Requirements: EV Service Patrol Vehicle Operations](https://www.consystec.com/nj/web/funreq.htm?id=_el96)

## Deployment Guidance

When planning a deployment in Support:

1. **Identify the service packages** that apply to your use case from the list above.
2. **Review the elements** — these are the systems and devices you will need. Check their Status (Existing vs Planned) to understand what is already deployed.
3. **Look up the functional requirements** — these define WHAT each element must do. They map directly to RFP/RFI specification sections.
4. **Check the interfaces** — these define HOW elements communicate. Each interface specifies data flows and applicable standards.
5. **Reference the standards** — for each interface, the architecture specifies which standards (NTCIP, TMDD, SAE, IEEE, etc.) should be used.

For a DOT preparing an RFI/RFP, the functional requirements are your specification backbone. Each requirement can be traced from service package → element → functional requirement → interface → standard.
