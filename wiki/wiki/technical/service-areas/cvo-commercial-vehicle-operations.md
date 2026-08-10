# Commercial Vehicle Operations (CVO)

Freight credentialing, electronic screening, HAZMAT tracking, oversize/overweight permits. (also: hazardous material, hazardous materials, dangerous goods, HAZMAT routing)

## Service Packages in This Architecture

### Commercial Vehicle Operations
*Credentialing, screening, HAZMAT, fleet management, freight administration, road weather, drayage optimization, HAZMAT security, driver logs, intelligent access, speed compliance, international border (also: hazardous material, hazardous materials, dangerous goods, HAZMAT routing; also: winter maintenance, anti-icing, de-icing, snow removal, weather responsive management)*

- [Service Package CVO03-02](https://www.consystec.com/nj/web/spinstance.htm?id=/CVO03-02)
- [Service Package CVO04-01](https://www.consystec.com/nj/web/spinstance.htm?id=/CVO04-01)
- [Service Package CVO04-03](https://www.consystec.com/nj/web/spinstance.htm?id=/CVO04-03)
- [Service Package CVO08-01(NJDOT)](https://www.consystec.com/nj/web/spinstance.htm?id=/CVO08-01(NJDOT))
- [Service Package CVO09-01(XCM)](https://www.consystec.com/nj/web/spinstance.htm?id=/CVO09-01(XCM))

## Key Elements (24 total)

| Element | Status | Stakeholder |
|---------|--------|-------------|
| [3rd Party Traffic Data Services](https://www.consystec.com/nj/web/element.htm?id=865) | Planned | Private ISPs |
| [511NJ System](https://www.consystec.com/nj/web/element.htm?id=583) | Planned | NJDOT - New Jersey Department of Transportation |
| [CVO Inspector](https://www.consystec.com/nj/web/element.htm?id=299) | Existing | CVO Inspector |
| [IFTA Clearinghouse](https://www.consystec.com/nj/web/element.htm?id=733) | Existing | IFTA Inc |
| [IRP Clearinghouse](https://www.consystec.com/nj/web/element.htm?id=734) | Existing | IRP Inc |
| [MTA Bridges/Tunnels OCCC](https://www.consystec.com/nj/web/element.htm?id=851) | Planned | MTA - Metropolitan Transportation Authority |
| [NJ CVIEW System](https://www.consystec.com/nj/web/element.htm?id=730) | Existing | State of New Jersey |
| [NJ CVO Electronic Permitting System](https://www.consystec.com/nj/web/element.htm?id=735) | Existing | State of New Jersey |
| [NJDOT CVO Administration](https://www.consystec.com/nj/web/element.htm?id=425) | Planned | NJDOT - New Jersey Department of Transportation |
| [NJDOT ITS Field Equipment](https://www.consystec.com/nj/web/element.htm?id=552) | Planned | NJDOT - New Jersey Department of Transportation |
| [NJDOT MOC-N](https://www.consystec.com/nj/web/element.htm?id=716) | Planned | NJDOT - New Jersey Department of Transportation |
| [NJDOT MOC-S](https://www.consystec.com/nj/web/element.htm?id=429) | Existing | NJDOT - New Jersey Department of Transportation |
| [NJMVC Interface](https://www.consystec.com/nj/web/element.htm?id=731) | Existing | State of New Jersey |
| [NJSP Commercial Carrier/Safety Inspection Unit](https://www.consystec.com/nj/web/element.htm?id=426) | Planned | NJSP - New Jersey State Police |
| [NJTA STMC Operations](https://www.consystec.com/nj/web/element.htm?id=36) | Existing | NJTA - New Jersey Turnpike Authority |
| [NYSTA TSOC](https://www.consystec.com/nj/web/element.htm?id=424) | Existing | NYSTA - New York State Thruway Authority |
| [New York City Joint TMC](https://www.consystec.com/nj/web/element.htm?id=38) | Existing | NYC Joint TMC |
| [Other States Credentials Admin and Safety Systems](https://www.consystec.com/nj/web/element.htm?id=728) | Existing | Other State Agencies |
| [PANYNJ Agency Operations Center](https://www.consystec.com/nj/web/element.htm?id=827) | Planned | PANYNJ - Port Authority of New York and New Jersey |
| [PANYNJ TBT Communications Desk](https://www.consystec.com/nj/web/element.htm?id=105) | Existing | PANYNJ - Port Authority of New York and New Jersey |
| [Private Commercial Vehicle and Fleet Dispatch](https://www.consystec.com/nj/web/element.htm?id=121) | Existing | Private Commercial Vehicle and Fleet Operators |
| [Private Commercial and Fleet Vehicles](https://www.consystec.com/nj/web/element.htm?id=122) | Existing | Private Commercial Vehicle and Fleet Operators |
| [TRANSCOM DFE](https://www.consystec.com/nj/web/element.htm?id=937) | Planned | TRANSCOM |
| [TRANSCOM T-REX](https://www.consystec.com/nj/web/element.htm?id=900) | Planned | TRANSCOM |

## Interfaces (68 data flows)

Real information flows between elements in this service area, in the form *Source Element → information flow → Destination Element*. Each links to its interface specification.

- Interface: MTA Bridges/Tunnels OCCC → route restrictions_ud → TRANSCOM DFE — [route restrictions_ud interface](https://www.consystec.com/nj/web/interface.htm?id=851-937)
- Interface: MTA Bridges/Tunnels OCCC → route restrictions_ud → TRANSCOM T-REX — [route restrictions_ud interface](https://www.consystec.com/nj/web/interface.htm?id=851-900)
- Interface: NJ CVIEW System → citation → NJSP Commercial Carrier/Safety Inspection Unit ((None-Data) - Secure Internet (ITS)) — [citation interface](https://www.consystec.com/nj/web/interface.htm?id=426-730)
- Interface: NJ CVIEW System → citation → Private Commercial Vehicle and Fleet Dispatch ((None-Data) - Secure Internet (ITS)) — [citation interface](https://www.consystec.com/nj/web/interface.htm?id=121-730)
- Interface: NJ CVIEW System → commercial vehicle violation notification → NJSP Commercial Carrier/Safety Inspection Unit ((None-Data) - Secure Internet (ITS)) — [commercial vehicle violation notification interface](https://www.consystec.com/nj/web/interface.htm?id=426-730)
- Interface: NJ CVIEW System → compliance review report → Private Commercial Vehicle and Fleet Dispatch ((None-Data) - Secure Internet (ITS)) — [compliance review report interface](https://www.consystec.com/nj/web/interface.htm?id=121-730)
- Interface: NJ CVIEW System → route restrictions → IFTA Clearinghouse ((None-Data) - Secure Internet (ITS)) — [route restrictions interface](https://www.consystec.com/nj/web/interface.htm?id=730-733)
- Interface: NJ CVIEW System → route restrictions → IRP Clearinghouse ((None-Data) - Secure Internet (ITS)) — [route restrictions interface](https://www.consystec.com/nj/web/interface.htm?id=730-734)
- Interface: NJ CVIEW System → route restrictions → NJ CVO Electronic Permitting System ((None-Data) - Secure Internet (ITS)) — [route restrictions interface](https://www.consystec.com/nj/web/interface.htm?id=730-735)
- Interface: NJ CVIEW System → route restrictions → Other States Credentials Admin and Safety Systems ((None-Data) - Secure Internet (ITS)) — [route restrictions interface](https://www.consystec.com/nj/web/interface.htm?id=728-730)
- Interface: NJDOT CVO Administration → citation → NJSP Commercial Carrier/Safety Inspection Unit ((None-Data) - Secure Internet (ITS)) — [citation interface](https://www.consystec.com/nj/web/interface.htm?id=425-426)
- Interface: NJDOT CVO Administration → citation → Private Commercial Vehicle and Fleet Dispatch ((None-Data) - Secure Internet (ITS)) — [citation interface](https://www.consystec.com/nj/web/interface.htm?id=121-425)
- Interface: NJDOT CVO Administration → commercial vehicle violation notification → NJSP Commercial Carrier/Safety Inspection Unit ((None-Data) - Secure Internet (ITS)) — [commercial vehicle violation notification interface](https://www.consystec.com/nj/web/interface.htm?id=425-426)
- Interface: NJDOT CVO Administration → compliance review report → Private Commercial Vehicle and Fleet Dispatch ((None-Data) - Secure Internet (ITS)) — [compliance review report interface](https://www.consystec.com/nj/web/interface.htm?id=121-425)
- Interface: NJDOT CVO Administration → route restrictions → IFTA Clearinghouse ((None-Data) - Secure Internet (ITS)) — [route restrictions interface](https://www.consystec.com/nj/web/interface.htm?id=425-733)
- Interface: NJDOT CVO Administration → route restrictions → IRP Clearinghouse ((None-Data) - Secure Internet (ITS)) — [route restrictions interface](https://www.consystec.com/nj/web/interface.htm?id=425-734)
- Interface: NJDOT CVO Administration → route restrictions → NJ CVO Electronic Permitting System ((None-Data) - Secure Internet (ITS)) — [route restrictions interface](https://www.consystec.com/nj/web/interface.htm?id=425-735)
- Interface: NJDOT CVO Administration → route restrictions → Other States Credentials Admin and Safety Systems ((None-Data) - Secure Internet (ITS)) — [route restrictions interface](https://www.consystec.com/nj/web/interface.htm?id=425-728)
- Interface: NJDOT ITS Field Equipment → traffic images → NJDOT MOC-N — [traffic images interface](https://www.consystec.com/nj/web/interface.htm?id=552-716)
- Interface: NJDOT ITS Field Equipment → weigh-in-motion information_ud → NJDOT MOC-N — [weigh-in-motion information_ud interface](https://www.consystec.com/nj/web/interface.htm?id=552-716)
- Interface: NJDOT MOC-N → route restrictions_ud → TRANSCOM DFE — [route restrictions_ud interface](https://www.consystec.com/nj/web/interface.htm?id=716-937)
- Interface: NJDOT MOC-N → route restrictions_ud → TRANSCOM T-REX — [route restrictions_ud interface](https://www.consystec.com/nj/web/interface.htm?id=716-900)
- Interface: NJDOT MOC-S → route restrictions_ud → TRANSCOM DFE — [route restrictions_ud interface](https://www.consystec.com/nj/web/interface.htm?id=429-937)
- Interface: NJDOT MOC-S → route restrictions_ud → TRANSCOM T-REX — [route restrictions_ud interface](https://www.consystec.com/nj/web/interface.htm?id=429-900)
- Interface: NJSP Commercial Carrier/Safety Inspection Unit → citation → NJ CVIEW System ((None-Data) - Secure Internet (ITS)) — [citation interface](https://www.consystec.com/nj/web/interface.htm?id=426-730)
- Interface: NJSP Commercial Carrier/Safety Inspection Unit → citation → NJDOT CVO Administration ((None-Data) - Secure Internet (ITS)) — [citation interface](https://www.consystec.com/nj/web/interface.htm?id=425-426)
- Interface: NJSP Commercial Carrier/Safety Inspection Unit → commercial vehicle violation notification → NJ CVIEW System ((None-Data) - Secure Internet (ITS)) — [commercial vehicle violation notification interface](https://www.consystec.com/nj/web/interface.htm?id=426-730)
- Interface: NJSP Commercial Carrier/Safety Inspection Unit → commercial vehicle violation notification → NJDOT CVO Administration ((None-Data) - Secure Internet (ITS)) — [commercial vehicle violation notification interface](https://www.consystec.com/nj/web/interface.htm?id=425-426)
- Interface: NJSP Commercial Carrier/Safety Inspection Unit → daily site activity data → NJ CVIEW System ((None-Data) - Secure Internet (ITS)) — [daily site activity data interface](https://www.consystec.com/nj/web/interface.htm?id=426-730)
- Interface: NJSP Commercial Carrier/Safety Inspection Unit → daily site activity data → NJDOT CVO Administration ((None-Data) - Secure Internet (ITS)) — [daily site activity data interface](https://www.consystec.com/nj/web/interface.htm?id=425-426)
- Interface: NJSP Commercial Carrier/Safety Inspection Unit → request tag data → Private Commercial and Fleet Vehicles ((None-Data) - WAVE WSMP) — [request tag data interface](https://www.consystec.com/nj/web/interface.htm?id=122-426)
- Interface: NJTA STMC Operations → route restrictions_ud → TRANSCOM DFE — [route restrictions_ud interface](https://www.consystec.com/nj/web/interface.htm?id=36-937)
- Interface: NJTA STMC Operations → route restrictions_ud → TRANSCOM T-REX — [route restrictions_ud interface](https://www.consystec.com/nj/web/interface.htm?id=36-900)
- Interface: NYSTA TSOC → route restrictions_ud → TRANSCOM DFE — [route restrictions_ud interface](https://www.consystec.com/nj/web/interface.htm?id=424-937)
- Interface: NYSTA TSOC → route restrictions_ud → TRANSCOM T-REX — [route restrictions_ud interface](https://www.consystec.com/nj/web/interface.htm?id=424-900)
- Interface: New York City Joint TMC → route restrictions_ud → TRANSCOM DFE — [route restrictions_ud interface](https://www.consystec.com/nj/web/interface.htm?id=38-937)
- Interface: New York City Joint TMC → route restrictions_ud → TRANSCOM T-REX — [route restrictions_ud interface](https://www.consystec.com/nj/web/interface.htm?id=38-900)
- Interface: PANYNJ Agency Operations Center → route restrictions_ud → TRANSCOM DFE — [route restrictions_ud interface](https://www.consystec.com/nj/web/interface.htm?id=827-937)
- Interface: PANYNJ Agency Operations Center → route restrictions_ud → TRANSCOM T-REX — [route restrictions_ud interface](https://www.consystec.com/nj/web/interface.htm?id=827-900)
- Interface: PANYNJ TBT Communications Desk → route restrictions_ud → TRANSCOM DFE — [route restrictions_ud interface](https://www.consystec.com/nj/web/interface.htm?id=105-937)
- Interface: PANYNJ TBT Communications Desk → route restrictions_ud → TRANSCOM T-REX — [route restrictions_ud interface](https://www.consystec.com/nj/web/interface.htm?id=105-900)
- Interface: Private Commercial Vehicle and Fleet Dispatch → audit data → NJ CVIEW System ((None-Data) - Secure Internet (ITS)) — [audit data interface](https://www.consystec.com/nj/web/interface.htm?id=121-730)
- Interface: Private Commercial Vehicle and Fleet Dispatch → audit data → NJDOT CVO Administration ((None-Data) - Secure Internet (ITS)) — [audit data interface](https://www.consystec.com/nj/web/interface.htm?id=121-425)
- Interface: Private Commercial Vehicle and Fleet Dispatch → credential application → NJ CVIEW System ((None-Data) - Secure Internet (ITS)) — [credential application interface](https://www.consystec.com/nj/web/interface.htm?id=121-730)
- Interface: Private Commercial Vehicle and Fleet Dispatch → credential application → NJDOT CVO Administration ((None-Data) - Secure Internet (ITS)) — [credential application interface](https://www.consystec.com/nj/web/interface.htm?id=121-425)
- Interface: Private Commercial Vehicle and Fleet Dispatch → request for permit → NJ CVIEW System ((None-Data) - Secure Internet (ITS)) — [request for permit interface](https://www.consystec.com/nj/web/interface.htm?id=121-730)
- Interface: Private Commercial Vehicle and Fleet Dispatch → request for permit → NJDOT CVO Administration ((None-Data) - Secure Internet (ITS)) — [request for permit interface](https://www.consystec.com/nj/web/interface.htm?id=121-425)
- Interface: Private Commercial and Fleet Vehicles → tag data → NJSP Commercial Carrier/Safety Inspection Unit ((None-Data) - Local Unicast Wireless (1609.2)) — [tag data interface](https://www.consystec.com/nj/web/interface.htm?id=122-426)
- Interface: TRANSCOM DFE → route restrictions_ud → 3rd Party Traffic Data Services — [route restrictions_ud interface](https://www.consystec.com/nj/web/interface.htm?id=865-937)
- Interface: TRANSCOM DFE → route restrictions_ud → 511NJ System — [route restrictions_ud interface](https://www.consystec.com/nj/web/interface.htm?id=583-937)
- Interface: TRANSCOM DFE → route restrictions_ud → MTA Bridges/Tunnels OCCC — [route restrictions_ud interface](https://www.consystec.com/nj/web/interface.htm?id=851-937)
- Interface: TRANSCOM DFE → route restrictions_ud → NJDOT MOC-N — [route restrictions_ud interface](https://www.consystec.com/nj/web/interface.htm?id=716-937)
- Interface: TRANSCOM DFE → route restrictions_ud → NJDOT MOC-S — [route restrictions_ud interface](https://www.consystec.com/nj/web/interface.htm?id=429-937)
- Interface: TRANSCOM DFE → route restrictions_ud → NJTA STMC Operations — [route restrictions_ud interface](https://www.consystec.com/nj/web/interface.htm?id=36-937)
- Interface: TRANSCOM DFE → route restrictions_ud → NYSTA TSOC — [route restrictions_ud interface](https://www.consystec.com/nj/web/interface.htm?id=424-937)
- Interface: TRANSCOM DFE → route restrictions_ud → New York City Joint TMC — [route restrictions_ud interface](https://www.consystec.com/nj/web/interface.htm?id=38-937)
- Interface: TRANSCOM DFE → route restrictions_ud → PANYNJ Agency Operations Center — [route restrictions_ud interface](https://www.consystec.com/nj/web/interface.htm?id=827-937)
- Interface: TRANSCOM DFE → route restrictions_ud → PANYNJ TBT Communications Desk — [route restrictions_ud interface](https://www.consystec.com/nj/web/interface.htm?id=105-937)
- Interface: TRANSCOM T-REX → route restrictions_ud → 3rd Party Traffic Data Services — [route restrictions_ud interface](https://www.consystec.com/nj/web/interface.htm?id=865-900)
- Interface: TRANSCOM T-REX → route restrictions_ud → 511NJ System — [route restrictions_ud interface](https://www.consystec.com/nj/web/interface.htm?id=583-900)
- Interface: TRANSCOM T-REX → route restrictions_ud → MTA Bridges/Tunnels OCCC — [route restrictions_ud interface](https://www.consystec.com/nj/web/interface.htm?id=851-900)
- Interface: TRANSCOM T-REX → route restrictions_ud → NJDOT MOC-N — [route restrictions_ud interface](https://www.consystec.com/nj/web/interface.htm?id=716-900)
- Interface: TRANSCOM T-REX → route restrictions_ud → NJDOT MOC-S — [route restrictions_ud interface](https://www.consystec.com/nj/web/interface.htm?id=429-900)
- Interface: TRANSCOM T-REX → route restrictions_ud → NJTA STMC Operations — [route restrictions_ud interface](https://www.consystec.com/nj/web/interface.htm?id=36-900)
- Interface: TRANSCOM T-REX → route restrictions_ud → NYSTA TSOC — [route restrictions_ud interface](https://www.consystec.com/nj/web/interface.htm?id=424-900)
- Interface: TRANSCOM T-REX → route restrictions_ud → New York City Joint TMC — [route restrictions_ud interface](https://www.consystec.com/nj/web/interface.htm?id=38-900)
- Interface: TRANSCOM T-REX → route restrictions_ud → PANYNJ Agency Operations Center — [route restrictions_ud interface](https://www.consystec.com/nj/web/interface.htm?id=827-900)
- Interface: TRANSCOM T-REX → route restrictions_ud → PANYNJ TBT Communications Desk — [route restrictions_ud interface](https://www.consystec.com/nj/web/interface.htm?id=105-900)

## Applicable Standards (3)

Communication and data standards referenced by the interfaces above.

- **(None-Data) - Local Unicast Wireless (1609.2)** — Specifies IEEE 1609.3, IEEE 1609.2 ([standard](https://www.consystec.com/nj/web/solution.htm?id=21459))
- **(None-Data) - Secure Internet (ITS)** — A bundle of standards (RFCs) that groups the common mgmt info bases (MIBs) used to manage IP networks at the transport layer and below using SNMPv3. ([standard](https://www.consystec.com/nj/web/solution.htm?id=12106))
- **(None-Data) - WAVE WSMP** — Specifies IEEE 1609.3, IEEE 1609.2 ([standard](https://www.consystec.com/nj/web/solution.htm?id=244))

## Related Functional Requirements (24 found)

- [Functional Requirements: CV On-Board Cargo Monitoring](https://www.consystec.com/nj/web/funreq.htm?id=145)
- [Functional Requirements: CVAC Information Exchange](https://www.consystec.com/nj/web/funreq.htm?id=185)
- [Functional Requirements: CVAC Safety and Security Administration](https://www.consystec.com/nj/web/funreq.htm?id=186)
- [Functional Requirements: CVCE Electronic Screening](https://www.consystec.com/nj/web/funreq.htm?id=187)
- [Functional Requirements: CV On-Board Electronic Screening Support](https://www.consystec.com/nj/web/funreq.htm?id=189)
- [Functional Requirements: Fleet Administration](https://www.consystec.com/nj/web/funreq.htm?id=194)
- [Functional Requirements: TIC Freight-Specific Travel Planning](https://www.consystec.com/nj/web/funreq.htm?id=196)
- [Functional Requirements: CV On-Board Safety and Security](https://www.consystec.com/nj/web/funreq.htm?id=197)
- [Functional Requirements: CVCE Citation and Accident Electronic Recording](https://www.consystec.com/nj/web/funreq.htm?id=199)
- [Functional Requirements: CVAC Credentials and Taxes Administration](https://www.consystec.com/nj/web/funreq.htm?id=201)
- [Functional Requirements: CCMS Authorization](https://www.consystec.com/nj/web/funreq.htm?id=279)
- [Functional Requirements: CVAC Data Collection](https://www.consystec.com/nj/web/funreq.htm?id=301)
- [Functional Requirements: Fleet Credentials and Taxes Management and Reporting](https://www.consystec.com/nj/web/funreq.htm?id=316)
- [Functional Requirements: CVCE Weigh-In-Motion](https://www.consystec.com/nj/web/funreq.htm?id=347)
- [Functional Requirements: TMC Incident Detection](https://www.consystec.com/nj/web/funreq.htm?id=378)
- [Functional Requirements: CVAC Credentials and Taxes Administration](https://www.consystec.com/nj/web/funreq.htm?id=_el105)
- [Functional Requirements: Fleet Administration](https://www.consystec.com/nj/web/funreq.htm?id=_el121)
- [Functional Requirements: CV On-Board Cargo Monitoring](https://www.consystec.com/nj/web/funreq.htm?id=_el122)
- [Functional Requirements: CVAC Credentials and Taxes Administration](https://www.consystec.com/nj/web/funreq.htm?id=_el425)
- [Functional Requirements: CVCE Citation and Accident Electronic Recording](https://www.consystec.com/nj/web/funreq.htm?id=_el426)
- [Functional Requirements: CVAC Credentials and Taxes Administration](https://www.consystec.com/nj/web/funreq.htm?id=_el730)
- [Functional Requirements: CVAC Credentials and Taxes Administration](https://www.consystec.com/nj/web/funreq.htm?id=_el731)
- [Functional Requirements: CVAC Credentials and Taxes Administration](https://www.consystec.com/nj/web/funreq.htm?id=_el735)
- [Functional Requirements: CCMS Authorization](https://www.consystec.com/nj/web/funreq.htm?id=_el847)

## Deployment Guidance

When planning a deployment in Commercial Vehicle Operations:

1. **Identify the service packages** that apply to your use case from the list above.
2. **Review the elements** — these are the systems and devices you will need. Check their Status (Existing vs Planned) to understand what is already deployed.
3. **Look up the functional requirements** — these define WHAT each element must do. They map directly to RFP/RFI specification sections.
4. **Check the interfaces** — these define HOW elements communicate. Each interface specifies data flows and applicable standards.
5. **Reference the standards** — for each interface, the architecture specifies which standards (NTCIP, TMDD, SAE, IEEE, etc.) should be used.

For a DOT preparing an RFI/RFP, the functional requirements are your specification backbone. Each requirement can be traced from service package → element → functional requirement → interface → standard.
