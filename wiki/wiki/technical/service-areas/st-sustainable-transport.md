# Sustainable Transport (ST)

Congestion pricing, transit incentives, emissions management. (also: road pricing, cordon pricing, value pricing, dynamic pricing, tolling for congestion)

## Service Packages in This Architecture

### Sustainable Transport
*Congestion pricing, transit incentives, alternative fuel support, eco-traffic metering, roadside lighting, eco-lanes, eco-approach at signals, low emissions zone management (also: road pricing, cordon pricing, value pricing, dynamic pricing, tolling for congestion)*

- [Service Package ST02-01(Newark-NJIT)](https://www.consystec.com/nj/web/spinstance.htm?id=/ST02-01(Newark-NJIT))
- [Service Package ST05-01(NJT)](https://www.consystec.com/nj/web/spinstance.htm?id=/ST05-01(NJT))
- [Service Package ST05-02(NJLocal)](https://www.consystec.com/nj/web/spinstance.htm?id=/ST05-02(NJLocal))
- [Service Package ST05-03(NJDOT)](https://www.consystec.com/nj/web/spinstance.htm?id=/ST05-03(NJDOT))
- [Service Package ST06-01(NJTA)](https://www.consystec.com/nj/web/spinstance.htm?id=/ST06-01(NJTA))
- [Service Package ST06-02(PA)](https://www.consystec.com/nj/web/spinstance.htm?id=/ST06-02(PA))
- [Service Package ST09-01(Newark-NJIT)](https://www.consystec.com/nj/web/spinstance.htm?id=/ST09-01(Newark-NJIT))

## Key Elements (18 total)

| Element | Status | Stakeholder |
|---------|--------|-------------|
| [Agency Run Traveler Information Systems](https://www.consystec.com/nj/web/element.htm?id=845) | Planned | Agency Run Traveler Information Systems |
| [NJ County/Municipal Electric Charging Stations](https://www.consystec.com/nj/web/element.htm?id=930) | Planned | NJ County/Municipal Traffic Agencies |
| [NJDOT Electric Charging Stations](https://www.consystec.com/nj/web/element.htm?id=931) | Planned | NJDOT - New Jersey Department of Transportation |
| [NJDOT Light-Duty Passenger Vehicles](https://www.consystec.com/nj/web/element.htm?id=932) | Planned | NJDOT - New Jersey Department of Transportation |
| [NJSP Operations](https://www.consystec.com/nj/web/element.htm?id=44) | Existing | NJSP - New Jersey State Police |
| [NJT Access Link Dispatch Center Systems](https://www.consystec.com/nj/web/element.htm?id=544) | Existing | NJ Transit |
| [NJT Transit Vehicle Charging Stations](https://www.consystec.com/nj/web/element.htm?id=911) | Planned | NJ Transit |
| [NJTA ITS Field Equipment](https://www.consystec.com/nj/web/element.htm?id=433) | Existing | NJTA - New Jersey Turnpike Authority |
| [NJTA STMC Operations](https://www.consystec.com/nj/web/element.htm?id=36) | Existing | NJTA - New Jersey Turnpike Authority |
| [Newark/NJIT Air Quality Sensors](https://www.consystec.com/nj/web/element.htm?id=920) | Existing | Newark/NJIT |
| [Newark/NJIT Central Server](https://www.consystec.com/nj/web/element.htm?id=921) | Existing | Newark/NJIT |
| [Newark/NJIT ITSAS Vehicle](https://www.consystec.com/nj/web/element.htm?id=922) | Existing | Newark/NJIT |
| [Newark/NJIT RSUs](https://www.consystec.com/nj/web/element.htm?id=919) | Existing | Newark/NJIT |
| [PANYNJ Agency Operations Center](https://www.consystec.com/nj/web/element.htm?id=827) | Planned | PANYNJ - Port Authority of New York and New Jersey |
| [PANYNJ ITS Field Equipment](https://www.consystec.com/nj/web/element.htm?id=235) | Existing | PANYNJ - Port Authority of New York and New Jersey |
| [PANYNJ TBT Communications Desk](https://www.consystec.com/nj/web/element.htm?id=105) | Existing | PANYNJ - Port Authority of New York and New Jersey |
| [Private Commercial and Fleet Vehicles](https://www.consystec.com/nj/web/element.htm?id=122) | Existing | Private Commercial Vehicle and Fleet Operators |
| [Private Travelers Vehicles](https://www.consystec.com/nj/web/element.htm?id=198) | Existing | Private Travelers |

## Interfaces (35 data flows)

Real information flows between elements in this service area, in the form *Source Element → information flow → Destination Element*. Each links to its interface specification.

- Interface: Agency Run Traveler Information Systems → electric charging services inventory → NJ County/Municipal Electric Charging Stations — [electric charging services inventory interface](https://www.consystec.com/nj/web/interface.htm?id=845-930)
- Interface: Agency Run Traveler Information Systems → electric charging services inventory → NJDOT Electric Charging Stations — [electric charging services inventory interface](https://www.consystec.com/nj/web/interface.htm?id=845-931)
- Interface: NJ County/Municipal Electric Charging Stations → current charging status → Private Travelers Vehicles — [current charging status interface](https://www.consystec.com/nj/web/interface.htm?id=198-930)
- Interface: NJDOT Electric Charging Stations → current charging status → NJDOT Light-Duty Passenger Vehicles — [current charging status interface](https://www.consystec.com/nj/web/interface.htm?id=931-932)
- Interface: NJDOT Light-Duty Passenger Vehicles → actuate secure payment → NJDOT Electric Charging Stations (Proprietary Data - Proprietary Comm) — [actuate secure payment interface](https://www.consystec.com/nj/web/interface.htm?id=931-932)
- Interface: NJDOT Light-Duty Passenger Vehicles → vehicle charging profile → NJDOT Electric Charging Stations — [vehicle charging profile interface](https://www.consystec.com/nj/web/interface.htm?id=931-932)
- Interface: NJT Transit Vehicle Charging Stations → current charging status → Private Travelers Vehicles — [current charging status interface](https://www.consystec.com/nj/web/interface.htm?id=198-911)
- Interface: NJTA ITS Field Equipment → traffic detector data → NJTA STMC Operations (US: NTCIP Transportation Sensors - SNMPv1) — [traffic detector data interface](https://www.consystec.com/nj/web/interface.htm?id=36-433)
- Interface: NJTA STMC Operations → lane violation notification → NJSP Operations ((None-Data) - Secure Internet (ITS)) — [lane violation notification interface](https://www.consystec.com/nj/web/interface.htm?id=36-44)
- Interface: NJTA STMC Operations → traffic detector control → NJTA ITS Field Equipment (US: NTCIP Transportation Sensors - SNMPv1) — [traffic detector control interface](https://www.consystec.com/nj/web/interface.htm?id=36-433)
- Interface: Newark/NJIT Air Quality Sensors → environmental sensor data → Newark/NJIT Central Server (US: NTCIP Environmental Sensors - SNMPv1) — [environmental sensor data interface](https://www.consystec.com/nj/web/interface.htm?id=920-921)
- Interface: Newark/NJIT Air Quality Sensors → right-of-way request notification → Newark/NJIT Central Server (US: NTCIP Signal Priority - SNMPv1) — [right-of-way request notification interface](https://www.consystec.com/nj/web/interface.htm?id=920-921)
- Interface: Newark/NJIT Air Quality Sensors → signal control status → Newark/NJIT Central Server (US: NTCIP Traffic Signal - SNMPv1) — [signal control status interface](https://www.consystec.com/nj/web/interface.htm?id=920-921)
- Interface: Newark/NJIT Air Quality Sensors → signal fault data → Newark/NJIT Central Server (US: NTCIP Signal System Masters - SNMPv1) — [signal fault data interface](https://www.consystec.com/nj/web/interface.htm?id=920-921)
- Interface: Newark/NJIT Air Quality Sensors → traffic detector data → Newark/NJIT Central Server (US: NTCIP Transportation Sensors - SNMPv1) — [traffic detector data interface](https://www.consystec.com/nj/web/interface.htm?id=920-921)
- Interface: Newark/NJIT Central Server → environmental sensor control → Newark/NJIT Air Quality Sensors (US: NTCIP Environmental Sensors - SNMPv1) — [environmental sensor control interface](https://www.consystec.com/nj/web/interface.htm?id=920-921)
- Interface: Newark/NJIT Central Server → signal control commands → Newark/NJIT Air Quality Sensors (US: NTCIP Signal System Masters - SNMPv1) — [signal control commands interface](https://www.consystec.com/nj/web/interface.htm?id=920-921)
- Interface: Newark/NJIT Central Server → signal control device configuration → Newark/NJIT Air Quality Sensors (US: NTCIP Signal System Masters - SNMPv1) — [signal control device configuration interface](https://www.consystec.com/nj/web/interface.htm?id=920-921)
- Interface: Newark/NJIT Central Server → signal control plans → Newark/NJIT Air Quality Sensors (US: NTCIP Signal System Masters - SNMPv1) — [signal control plans interface](https://www.consystec.com/nj/web/interface.htm?id=920-921)
- Interface: Newark/NJIT Central Server → signal system configuration → Newark/NJIT Air Quality Sensors (US: NTCIP Signal System Masters - SNMPv1) — [signal system configuration interface](https://www.consystec.com/nj/web/interface.htm?id=920-921)
- Interface: Newark/NJIT Central Server → traffic detector control → Newark/NJIT Air Quality Sensors (US: NTCIP Transportation Sensors - SNMPv1) — [traffic detector control interface](https://www.consystec.com/nj/web/interface.htm?id=920-921)
- Interface: Newark/NJIT ITSAS Vehicle → vehicle environmental data → Newark/NJIT RSUs (US: SAE Weather Info - WAVE WSMP) — [vehicle environmental data interface](https://www.consystec.com/nj/web/interface.htm?id=919-922)
- Interface: Newark/NJIT ITSAS Vehicle → vehicle location and motion for surveillance → Newark/NJIT RSUs (US: SAE Basic Safety Messages - WAVE WSMP) — [vehicle location and motion for surveillance interface](https://www.consystec.com/nj/web/interface.htm?id=919-922)
- Interface: Newark/NJIT ITSAS Vehicle → vehicle reported emissions → Newark/NJIT RSUs (US: SAE J3067 (J2735 SE) - WAVE WSMP) — [vehicle reported emissions interface](https://www.consystec.com/nj/web/interface.htm?id=919-922)
- Interface: Newark/NJIT RSUs → environmental situation data → Newark/NJIT Central Server ((None-Data) - Secure Internet (ITS)) — [environmental situation data interface](https://www.consystec.com/nj/web/interface.htm?id=919-921)
- Interface: Newark/NJIT RSUs → traffic situation data → Newark/NJIT Central Server (US: NTCIP Transportation Sensors - SNMPv3/TLS) — [traffic situation data interface](https://www.consystec.com/nj/web/interface.htm?id=919-921)
- Interface: PANYNJ Agency Operations Center → traffic detector control → PANYNJ ITS Field Equipment (US: NTCIP Transportation Sensors - SNMPv1) — [traffic detector control interface](https://www.consystec.com/nj/web/interface.htm?id=235-827)
- Interface: PANYNJ ITS Field Equipment → traffic detector data → PANYNJ Agency Operations Center (US: NTCIP Transportation Sensors - SNMPv1) — [traffic detector data interface](https://www.consystec.com/nj/web/interface.htm?id=235-827)
- Interface: PANYNJ ITS Field Equipment → traffic detector data → PANYNJ TBT Communications Desk (US: NTCIP Transportation Sensors - SNMPv1) — [traffic detector data interface](https://www.consystec.com/nj/web/interface.htm?id=105-235)
- Interface: PANYNJ TBT Communications Desk → traffic detector control → PANYNJ ITS Field Equipment (US: NTCIP Transportation Sensors - SNMPv1) — [traffic detector control interface](https://www.consystec.com/nj/web/interface.htm?id=105-235)
- Interface: Private Commercial and Fleet Vehicles → vehicle location and motion for surveillance → Newark/NJIT RSUs (US: SAE Basic Safety Messages - WAVE WSMP) — [vehicle location and motion for surveillance interface](https://www.consystec.com/nj/web/interface.htm?id=122-919)
- Interface: Private Travelers Vehicles → actuate secure payment → NJ County/Municipal Electric Charging Stations (Proprietary Data - Proprietary Comm) — [actuate secure payment interface](https://www.consystec.com/nj/web/interface.htm?id=198-930)
- Interface: Private Travelers Vehicles → vehicle charging profile → NJ County/Municipal Electric Charging Stations — [vehicle charging profile interface](https://www.consystec.com/nj/web/interface.htm?id=198-930)
- Interface: Private Travelers Vehicles → vehicle charging profile → NJT Transit Vehicle Charging Stations — [vehicle charging profile interface](https://www.consystec.com/nj/web/interface.htm?id=198-911)
- Interface: Private Travelers Vehicles → vehicle location and motion for surveillance → Newark/NJIT RSUs (US: SAE Basic Safety Messages - WAVE WSMP) — [vehicle location and motion for surveillance interface](https://www.consystec.com/nj/web/interface.htm?id=198-919)

## Applicable Standards (11)

Communication and data standards referenced by the interfaces above.

- **(None-Data) - Secure Internet (ITS)** — A bundle of standards (RFCs) that groups the common mgmt info bases (MIBs) used to manage IP networks at the transport layer and below using SNMPv3. ([standard](https://www.consystec.com/nj/web/solution.htm?id=12106))
- **Proprietary Data - Proprietary Comm** — A proprietary mechanism to provide services for this layer. ([standard](https://www.consystec.com/nj/web/solution.htm?id=69232))
- **US: NTCIP Environmental Sensors - SNMPv1** — Specifies NTCIP 1201, NTCIP 1204, NTCIP 2301 ([standard](https://www.consystec.com/nj/web/solution.htm?id=62))
- **US: NTCIP Signal Priority - SNMPv1** — Specifies NTCIP 1201, NTCIP 1202, NTCIP 1211, NTCIP 2301 ([standard](https://www.consystec.com/nj/web/solution.htm?id=55))
- **US: NTCIP Signal System Masters - SNMPv1** — Specifies NTCIP 1201, NTCIP 1202, NTCIP 1210, NTCIP 2301 ([standard](https://www.consystec.com/nj/web/solution.htm?id=121))
- **US: NTCIP Traffic Signal - SNMPv1** — Specifies NTCIP 1201, NTCIP 1202, NTCIP 2301 ([standard](https://www.consystec.com/nj/web/solution.htm?id=40))
- **US: NTCIP Transportation Sensors - SNMPv1** — Specifies NTCIP 1201, NTCIP 1209, NTCIP 2301 ([standard](https://www.consystec.com/nj/web/solution.htm?id=71))
- **US: NTCIP Transportation Sensors - SNMPv3/TLS** — Specifies NTCIP 1201, NTCIP 1209, ISO 15784-2, RFC 6353 ([standard](https://www.consystec.com/nj/web/solution.htm?id=86))
- **US: SAE Basic Safety Messages - WAVE WSMP** — Specifies SAE J2735, SAE J2945, IEEE 1609.3, IEEE 1609.2 ([standard](https://www.consystec.com/nj/web/solution.htm?id=15))
- **US: SAE J3067 (J2735 SE) - WAVE WSMP** — Specifies SAE J2945, SAE J3067, SAE J2735, IEEE 1609.3, IEEE 1609.2 ([standard](https://www.consystec.com/nj/web/solution.htm?id=407))
- **US: SAE Weather Info - WAVE WSMP** — Specifies SAE J2735, SAE J2945, IEEE 1609.3, IEEE 1609.2 ([standard](https://www.consystec.com/nj/web/solution.htm?id=51865))

## Related Functional Requirements (9 found)

- [Functional Requirements: RSE Situation Monitoring](https://www.consystec.com/nj/web/funreq.htm?id=180)
- [Functional Requirements: Roadway Emissions Monitoring](https://www.consystec.com/nj/web/funreq.htm?id=21)
- [Functional Requirements: Emissions Data Collection](https://www.consystec.com/nj/web/funreq.htm?id=307)
- [Functional Requirements: TMC Traffic Network Performance Evaluation](https://www.consystec.com/nj/web/funreq.htm?id=384)
- [Functional Requirements: RSE Emissions Monitoring](https://www.consystec.com/nj/web/funreq.htm?id=440)
- [Functional Requirements: Vehicle Emissions Monitoring](https://www.consystec.com/nj/web/funreq.htm?id=78)
- [Functional Requirements: Emissions Zone Management](https://www.consystec.com/nj/web/funreq.htm?id=82)
- [Functional Requirements: Vehicle Eco-Driving Assist](https://www.consystec.com/nj/web/funreq.htm?id=87)
- [Functional Requirements: Emissions Data Collection](https://www.consystec.com/nj/web/funreq.htm?id=_el38)

## Deployment Guidance

When planning a deployment in Sustainable Transport:

1. **Identify the service packages** that apply to your use case from the list above.
2. **Review the elements** — these are the systems and devices you will need. Check their Status (Existing vs Planned) to understand what is already deployed.
3. **Look up the functional requirements** — these define WHAT each element must do. They map directly to RFP/RFI specification sections.
4. **Check the interfaces** — these define HOW elements communicate. Each interface specifies data flows and applicable standards.
5. **Reference the standards** — for each interface, the architecture specifies which standards (NTCIP, TMDD, SAE, IEEE, etc.) should be used.

For a DOT preparing an RFI/RFP, the functional requirements are your specification backbone. Each requirement can be traced from service package → element → functional requirement → interface → standard.
