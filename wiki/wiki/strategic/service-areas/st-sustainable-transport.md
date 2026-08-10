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
