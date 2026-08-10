# Public Safety (PS)

Incident management, emergency response, HAZMAT, railroad crossings, security monitoring. (also: incident response, incident detection, traffic incident management, TIM; also: hazardous material, hazardous materials, dangerous goods, HAZMAT routing)

## Service Packages in This Architecture

### Incident & Emergency Management
*Incident detection, response coordination, HAZMAT routing, incident scene safety monitoring (also: hazardous material, hazardous materials, dangerous goods)*

- [Service Package PS01-01(NJTA)](https://www.consystec.com/nj/web/spinstance.htm?id=/PS01-01(NJTA))

### Safety & Security Monitoring
*CCTV, wrong-way detection, bridge monitoring, rail crossings, mayday notification, vehicle emergency response, stolen vehicle recovery (also: closed circuit television, traffic camera, video surveillance, traffic monitoring camera, PTZ camera)*

- [Service Package PS08-01(NJDOT)](https://www.consystec.com/nj/web/spinstance.htm?id=/PS08-01(NJDOT))
- [Service Package PS08-03(SJTA)](https://www.consystec.com/nj/web/spinstance.htm?id=/PS08-03(SJTA))
- [Service Package PS10-01(NJSP)](https://www.consystec.com/nj/web/spinstance.htm?id=/PS10-01(NJSP))
- [Service Package PS13-01(XCM)](https://www.consystec.com/nj/web/spinstance.htm?id=/PS13-01(XCM))
- [Service Package PS13-02(XCM)](https://www.consystec.com/nj/web/spinstance.htm?id=/PS13-02(XCM))
- [Service Package PS14-01(XCM)](https://www.consystec.com/nj/web/spinstance.htm?id=/PS14-01(XCM))
- [Service Package PS14-02(XCM)](https://www.consystec.com/nj/web/spinstance.htm?id=/PS14-02(XCM))

## Key Elements (30 total)

| Element | Status | Stakeholder |
|---------|--------|-------------|
| [3rd Party Traveler Information Systems](https://www.consystec.com/nj/web/element.htm?id=2) | Existing | Private ISPs |
| [511NJ System](https://www.consystec.com/nj/web/element.htm?id=583) | Planned | NJDOT - New Jersey Department of Transportation |
| [AMTRAK Operations Centers](https://www.consystec.com/nj/web/element.htm?id=599) | Existing | AMTRAK |
| [MTA Bridges/Tunnels OCCC](https://www.consystec.com/nj/web/element.htm?id=851) | Planned | MTA - Metropolitan Transportation Authority |
| [MTA Bus, Subway, and SI Railway Operations Centers](https://www.consystec.com/nj/web/element.htm?id=862) | Planned | MTA - Metropolitan Transportation Authority |
| [MTA Commuter Rail Operations Center Systems](https://www.consystec.com/nj/web/element.htm?id=858) | Planned | MTA - Metropolitan Transportation Authority |
| [NJDOT MOC-N](https://www.consystec.com/nj/web/element.htm?id=716) | Planned | NJDOT - New Jersey Department of Transportation |
| [NJDOT MOC-S](https://www.consystec.com/nj/web/element.htm?id=429) | Existing | NJDOT - New Jersey Department of Transportation |
| [NJDOT Service Patrol Vehicles](https://www.consystec.com/nj/web/element.htm?id=96) | Existing | NJDOT - New Jersey Department of Transportation |
| [NJSP Operations](https://www.consystec.com/nj/web/element.htm?id=44) | Existing | NJSP - New Jersey State Police |
| [NJSP/NJDOT Central Dispatch Unit](https://www.consystec.com/nj/web/element.htm?id=427) | Existing | NJSP/NJDOT/NJDEP Statewide Dispatch Center |
| [NJT Access Link Dispatch Center Systems](https://www.consystec.com/nj/web/element.htm?id=544) | Existing | NJ Transit |
| [NJT Bus Operations Center Systems](https://www.consystec.com/nj/web/element.htm?id=4) | Existing | NJ Transit |
| [NJT LRT Operations Centers](https://www.consystec.com/nj/web/element.htm?id=539) | Existing | NJ Transit |
| [NJT Rail Operations Center Systems](https://www.consystec.com/nj/web/element.htm?id=22) | Existing | NJ Transit |
| [NJTA STMC Operations](https://www.consystec.com/nj/web/element.htm?id=36) | Existing | NJTA - New Jersey Turnpike Authority |
| [NYSDOT Regional TMCs](https://www.consystec.com/nj/web/element.htm?id=863) | Planned | NYSDOT - New York State Department of Transportati |
| [NYSDOT STICC](https://www.consystec.com/nj/web/element.htm?id=718) | Existing | NYSDOT - New York State Department of Transportati |
| [NYSTA TSOC](https://www.consystec.com/nj/web/element.htm?id=424) | Existing | NYSTA - New York State Thruway Authority |
| [New York City Joint TMC](https://www.consystec.com/nj/web/element.htm?id=38) | Existing | NYC Joint TMC |
| [PANYNJ Agency Operations Center](https://www.consystec.com/nj/web/element.htm?id=827) | Planned | PANYNJ - Port Authority of New York and New Jersey |
| [PANYNJ PATH Operations Center](https://www.consystec.com/nj/web/element.htm?id=23) | Existing | PANYNJ - Port Authority of New York and New Jersey |
| [PANYNJ TBT Communications Desk](https://www.consystec.com/nj/web/element.htm?id=105) | Existing | PANYNJ - Port Authority of New York and New Jersey |
| [Private Tow Tire and Road Service Dispatch Center](https://www.consystec.com/nj/web/element.htm?id=893) | Existing | Private Tow Truck Operators |
| [SJTA Emergency Service Patrol Vehicles](https://www.consystec.com/nj/web/element.htm?id=812) | Existing | SJTA - South Jersey Transportation Authority |
| [SJTA TOC](https://www.consystec.com/nj/web/element.htm?id=159) | Existing | SJTA - South Jersey Transportation Authority |
| [SJTA Transportation Services Division](https://www.consystec.com/nj/web/element.htm?id=623) | Existing | SJTA - South Jersey Transportation Authority |
| [TRANSCOM DFE](https://www.consystec.com/nj/web/element.htm?id=937) | Planned | TRANSCOM |
| [TRANSCOM Data Exchange](https://www.consystec.com/nj/web/element.htm?id=876) | Planned | TRANSCOM |
| [TRANSCOM T-REX](https://www.consystec.com/nj/web/element.htm?id=900) | Planned | TRANSCOM |

## Interfaces (162 data flows)

Real information flows between elements in this service area, in the form *Source Element → information flow → Destination Element*. Each links to its interface specification.

- Interface: AMTRAK Operations Centers → alert notification coordination → NJSP Operations — [alert notification coordination interface](https://www.consystec.com/nj/web/interface.htm?id=44-599)
- Interface: AMTRAK Operations Centers → transit and fare schedules → TRANSCOM DFE (US: TCIP - Secure Internet (ITS)) — [transit and fare schedules interface](https://www.consystec.com/nj/web/interface.htm?id=599-937)
- Interface: AMTRAK Operations Centers → transit and fare schedules → TRANSCOM T-REX (US: TCIP - Secure Internet (ITS)) — [transit and fare schedules interface](https://www.consystec.com/nj/web/interface.htm?id=599-900)
- Interface: MTA Bridges/Tunnels OCCC → device status_ud → TRANSCOM DFE — [device status_ud interface](https://www.consystec.com/nj/web/interface.htm?id=851-937)
- Interface: MTA Bridges/Tunnels OCCC → device status_ud → TRANSCOM T-REX — [device status_ud interface](https://www.consystec.com/nj/web/interface.htm?id=851-900)
- Interface: MTA Bridges/Tunnels OCCC → emergency plan coordination → TRANSCOM DFE ((None-Data) - Guaranteed Secure Internet (ITS)) — [emergency plan coordination interface](https://www.consystec.com/nj/web/interface.htm?id=851-937)
- Interface: MTA Bridges/Tunnels OCCC → emergency plan coordination → TRANSCOM T-REX ((None-Data) - Guaranteed Secure Internet (ITS)) — [emergency plan coordination interface](https://www.consystec.com/nj/web/interface.htm?id=851-900)
- Interface: MTA Bridges/Tunnels OCCC → emergency routes_ud → TRANSCOM DFE — [emergency routes_ud interface](https://www.consystec.com/nj/web/interface.htm?id=851-937)
- Interface: MTA Bridges/Tunnels OCCC → emergency routes_ud → TRANSCOM T-REX — [emergency routes_ud interface](https://www.consystec.com/nj/web/interface.htm?id=851-900)
- Interface: MTA Bridges/Tunnels OCCC → emergency traffic control request → TRANSCOM DFE (US: TMDD - NTCIP Messaging) — [emergency traffic control request interface](https://www.consystec.com/nj/web/interface.htm?id=851-937)
- Interface: MTA Bridges/Tunnels OCCC → emergency traffic control request → TRANSCOM T-REX (US: TMDD - NTCIP Messaging) — [emergency traffic control request interface](https://www.consystec.com/nj/web/interface.htm?id=851-900)
- Interface: MTA Bridges/Tunnels OCCC → road network conditions → TRANSCOM DFE (US: TMDD - NTCIP Messaging) — [road network conditions interface](https://www.consystec.com/nj/web/interface.htm?id=851-937)
- Interface: MTA Bridges/Tunnels OCCC → road network conditions → TRANSCOM T-REX (US: TMDD - NTCIP Messaging) — [road network conditions interface](https://www.consystec.com/nj/web/interface.htm?id=851-900)
- Interface: MTA Bridges/Tunnels OCCC → traffic image meta data → TRANSCOM DFE (US: TMDD - NTCIP Messaging) — [traffic image meta data interface](https://www.consystec.com/nj/web/interface.htm?id=851-937)
- Interface: MTA Bridges/Tunnels OCCC → traffic image meta data → TRANSCOM T-REX (US: TMDD - NTCIP Messaging) — [traffic image meta data interface](https://www.consystec.com/nj/web/interface.htm?id=851-900)
- Interface: MTA Bridges/Tunnels OCCC → traffic images → TRANSCOM DFE — [traffic images interface](https://www.consystec.com/nj/web/interface.htm?id=851-937)
- Interface: MTA Bridges/Tunnels OCCC → traffic images → TRANSCOM T-REX — [traffic images interface](https://www.consystec.com/nj/web/interface.htm?id=851-900)
- Interface: MTA Bus, Subway, and SI Railway Operations Centers → transit and fare schedules → TRANSCOM DFE (US: TCIP - Secure Internet (ITS)) — [transit and fare schedules interface](https://www.consystec.com/nj/web/interface.htm?id=862-937)
- Interface: MTA Bus, Subway, and SI Railway Operations Centers → transit and fare schedules → TRANSCOM T-REX (US: TCIP - Secure Internet (ITS)) — [transit and fare schedules interface](https://www.consystec.com/nj/web/interface.htm?id=862-900)
- Interface: MTA Commuter Rail Operations Center Systems → transit and fare schedules → TRANSCOM DFE (US: TCIP - Secure Internet (ITS)) — [transit and fare schedules interface](https://www.consystec.com/nj/web/interface.htm?id=858-937)
- Interface: MTA Commuter Rail Operations Center Systems → transit and fare schedules → TRANSCOM T-REX (US: TCIP - Secure Internet (ITS)) — [transit and fare schedules interface](https://www.consystec.com/nj/web/interface.htm?id=858-900)
- Interface: NJDOT MOC-N → alert status → NJSP Operations ((None-Data) - Guaranteed Secure Internet (ITS)) — [alert status interface](https://www.consystec.com/nj/web/interface.htm?id=44-716)
- Interface: NJDOT MOC-N → device status_ud → TRANSCOM DFE — [device status_ud interface](https://www.consystec.com/nj/web/interface.htm?id=716-937)
- Interface: NJDOT MOC-N → device status_ud → TRANSCOM T-REX — [device status_ud interface](https://www.consystec.com/nj/web/interface.htm?id=716-900)
- Interface: NJDOT MOC-N → emergency routes_ud → TRANSCOM DFE — [emergency routes_ud interface](https://www.consystec.com/nj/web/interface.htm?id=716-937)
- Interface: NJDOT MOC-N → emergency routes_ud → TRANSCOM T-REX — [emergency routes_ud interface](https://www.consystec.com/nj/web/interface.htm?id=716-900)
- Interface: NJDOT MOC-N → road network conditions → TRANSCOM DFE (US: TMDD - NTCIP Messaging) — [road network conditions interface](https://www.consystec.com/nj/web/interface.htm?id=716-937)
- Interface: NJDOT MOC-N → road network conditions → TRANSCOM T-REX (US: TMDD - NTCIP Messaging) — [road network conditions interface](https://www.consystec.com/nj/web/interface.htm?id=716-900)
- Interface: NJDOT MOC-N → service patrol dispatch request → NJDOT Service Patrol Vehicles ((None-Data) - Secure Wireless Internet (ITS)) — [service patrol dispatch request interface](https://www.consystec.com/nj/web/interface.htm?id=96-716)
- Interface: NJDOT MOC-N → traffic image meta data → TRANSCOM DFE (US: TMDD - NTCIP Messaging) — [traffic image meta data interface](https://www.consystec.com/nj/web/interface.htm?id=716-937)
- Interface: NJDOT MOC-N → traffic image meta data → TRANSCOM T-REX (US: TMDD - NTCIP Messaging) — [traffic image meta data interface](https://www.consystec.com/nj/web/interface.htm?id=716-900)
- Interface: NJDOT MOC-N → traffic images → TRANSCOM DFE — [traffic images interface](https://www.consystec.com/nj/web/interface.htm?id=716-937)
- Interface: NJDOT MOC-N → traffic images → TRANSCOM T-REX — [traffic images interface](https://www.consystec.com/nj/web/interface.htm?id=716-900)
- Interface: NJDOT MOC-S → alert status → NJSP Operations ((None-Data) - Guaranteed Secure Internet (ITS)) — [alert status interface](https://www.consystec.com/nj/web/interface.htm?id=44-429)
- Interface: NJDOT MOC-S → road network conditions → TRANSCOM DFE (US: TMDD - NTCIP Messaging) — [road network conditions interface](https://www.consystec.com/nj/web/interface.htm?id=429-937)
- Interface: NJDOT MOC-S → road network conditions → TRANSCOM T-REX (US: TMDD - NTCIP Messaging) — [road network conditions interface](https://www.consystec.com/nj/web/interface.htm?id=429-900)
- Interface: NJDOT MOC-S → service patrol dispatch request → NJDOT Service Patrol Vehicles ((None-Data) - Secure Wireless Internet (ITS)) — [service patrol dispatch request interface](https://www.consystec.com/nj/web/interface.htm?id=96-429)
- Interface: NJDOT MOC-S → traffic image meta data → TRANSCOM DFE (US: TMDD - NTCIP Messaging) — [traffic image meta data interface](https://www.consystec.com/nj/web/interface.htm?id=429-937)
- Interface: NJDOT MOC-S → traffic image meta data → TRANSCOM T-REX (US: TMDD - NTCIP Messaging) — [traffic image meta data interface](https://www.consystec.com/nj/web/interface.htm?id=429-900)
- Interface: NJDOT MOC-S → traffic images → TRANSCOM DFE — [traffic images interface](https://www.consystec.com/nj/web/interface.htm?id=429-937)
- Interface: NJDOT MOC-S → traffic images → TRANSCOM T-REX — [traffic images interface](https://www.consystec.com/nj/web/interface.htm?id=429-900)
- Interface: NJDOT Service Patrol Vehicles → emergency vehicle tracking data → NJDOT MOC-N (US: SAE Other J2735 - Secure Wireless Internet (ITS)) — [emergency vehicle tracking data interface](https://www.consystec.com/nj/web/interface.htm?id=96-716)
- Interface: NJDOT Service Patrol Vehicles → emergency vehicle tracking data → NJDOT MOC-S (US: SAE Other J2735 - Secure Wireless Internet (ITS)) — [emergency vehicle tracking data interface](https://www.consystec.com/nj/web/interface.htm?id=96-429)
- Interface: NJDOT Service Patrol Vehicles → emergency vehicle tracking data → NJSP/NJDOT Central Dispatch Unit (US: SAE Other J2735 - Secure Wireless Internet (ITS)) — [emergency vehicle tracking data interface](https://www.consystec.com/nj/web/interface.htm?id=96-427)
- Interface: NJDOT Service Patrol Vehicles → service patrol dispatch response → NJDOT MOC-N ((None-Data) - Secure Wireless Internet (ITS)) — [service patrol dispatch response interface](https://www.consystec.com/nj/web/interface.htm?id=96-716)
- Interface: NJDOT Service Patrol Vehicles → service patrol dispatch response → NJDOT MOC-S ((None-Data) - Secure Wireless Internet (ITS)) — [service patrol dispatch response interface](https://www.consystec.com/nj/web/interface.htm?id=96-429)
- Interface: NJDOT Service Patrol Vehicles → service patrol dispatch response → NJSP/NJDOT Central Dispatch Unit ((None-Data) - Secure Wireless Internet (ITS)) — [service patrol dispatch response interface](https://www.consystec.com/nj/web/interface.htm?id=96-427)
- Interface: NJDOT Service Patrol Vehicles → service patrol incident status → NJDOT MOC-N ((None-Data) - Secure Wireless Internet (ITS)) — [service patrol incident status interface](https://www.consystec.com/nj/web/interface.htm?id=96-716)
- Interface: NJDOT Service Patrol Vehicles → service patrol incident status → NJDOT MOC-S ((None-Data) - Secure Wireless Internet (ITS)) — [service patrol incident status interface](https://www.consystec.com/nj/web/interface.htm?id=96-429)
- Interface: NJDOT Service Patrol Vehicles → service patrol incident status → NJSP/NJDOT Central Dispatch Unit ((None-Data) - Secure Wireless Internet (ITS)) — [service patrol incident status interface](https://www.consystec.com/nj/web/interface.htm?id=96-427)
- Interface: NJSP Operations → alert notification → NJDOT MOC-N ((None-Data) - Guaranteed Secure Internet (ITS)) — [alert notification interface](https://www.consystec.com/nj/web/interface.htm?id=44-716)
- Interface: NJSP Operations → alert notification → NJDOT MOC-S ((None-Data) - Guaranteed Secure Internet (ITS)) — [alert notification interface](https://www.consystec.com/nj/web/interface.htm?id=44-429)
- Interface: NJSP Operations → alert notification → NJTA STMC Operations ((None-Data) - Guaranteed Secure Internet (ITS)) — [alert notification interface](https://www.consystec.com/nj/web/interface.htm?id=36-44)
- Interface: NJSP Operations → alert notification → SJTA TOC ((None-Data) - Guaranteed Secure Internet (ITS)) — [alert notification interface](https://www.consystec.com/nj/web/interface.htm?id=44-159)
- Interface: NJSP Operations → alert notification coordination → AMTRAK Operations Centers — [alert notification coordination interface](https://www.consystec.com/nj/web/interface.htm?id=44-599)
- Interface: NJSP Operations → alert notification coordination → NJT Access Link Dispatch Center Systems — [alert notification coordination interface](https://www.consystec.com/nj/web/interface.htm?id=44-544)
- Interface: NJSP Operations → alert notification coordination → NJT Bus Operations Center Systems — [alert notification coordination interface](https://www.consystec.com/nj/web/interface.htm?id=4-44)
- Interface: NJSP Operations → alert notification coordination → NJT Rail Operations Center Systems — [alert notification coordination interface](https://www.consystec.com/nj/web/interface.htm?id=22-44)
- Interface: NJSP Operations → alert notification coordination → SJTA Transportation Services Division — [alert notification coordination interface](https://www.consystec.com/nj/web/interface.htm?id=44-623)
- Interface: NJSP Operations → alert notification coordination → TRANSCOM T-REX — [alert notification coordination interface](https://www.consystec.com/nj/web/interface.htm?id=44-900)
- Interface: NJSP Operations → emergency plan coordination → TRANSCOM DFE ((None-Data) - Guaranteed Secure Internet (ITS)) — [emergency plan coordination interface](https://www.consystec.com/nj/web/interface.htm?id=44-937)
- Interface: NJSP Operations → emergency plan coordination → TRANSCOM T-REX ((None-Data) - Guaranteed Secure Internet (ITS)) — [emergency plan coordination interface](https://www.consystec.com/nj/web/interface.htm?id=44-900)
- Interface: NJSP Operations → emergency traffic control request → TRANSCOM DFE (US: TMDD - NTCIP Messaging) — [emergency traffic control request interface](https://www.consystec.com/nj/web/interface.htm?id=44-937)
- Interface: NJSP Operations → emergency traffic control request → TRANSCOM T-REX (US: TMDD - NTCIP Messaging) — [emergency traffic control request interface](https://www.consystec.com/nj/web/interface.htm?id=44-900)
- Interface: NJSP Operations → incident report → NJTA STMC Operations — [incident report interface](https://www.consystec.com/nj/web/interface.htm?id=36-44)
- Interface: NJSP Operations → incident response coordination → NJTA STMC Operations — [incident response coordination interface](https://www.consystec.com/nj/web/interface.htm?id=36-44)
- Interface: NJSP/NJDOT Central Dispatch Unit → service patrol dispatch request → NJDOT Service Patrol Vehicles ((None-Data) - Secure Wireless Internet (ITS)) — [service patrol dispatch request interface](https://www.consystec.com/nj/web/interface.htm?id=96-427)
- Interface: NJT Access Link Dispatch Center Systems → alert notification coordination → NJSP Operations — [alert notification coordination interface](https://www.consystec.com/nj/web/interface.htm?id=44-544)
- Interface: NJT Bus Operations Center Systems → alert notification coordination → NJSP Operations — [alert notification coordination interface](https://www.consystec.com/nj/web/interface.htm?id=4-44)
- Interface: NJT Bus Operations Center Systems → traffic images metadata_ud → TRANSCOM Data Exchange — [traffic images metadata_ud interface](https://www.consystec.com/nj/web/interface.htm?id=4-876)
- Interface: NJT Bus Operations Center Systems → traffic images metadata_ud → TRANSCOM T-REX — [traffic images metadata_ud interface](https://www.consystec.com/nj/web/interface.htm?id=4-900)
- Interface: NJT Bus Operations Center Systems → traffic images_ud → TRANSCOM Data Exchange — [traffic images_ud interface](https://www.consystec.com/nj/web/interface.htm?id=4-876)
- Interface: NJT Bus Operations Center Systems → traffic images_ud → TRANSCOM T-REX — [traffic images_ud interface](https://www.consystec.com/nj/web/interface.htm?id=4-900)
- Interface: NJT Bus Operations Center Systems → transit and fare schedules → TRANSCOM DFE (US: TCIP - Secure Internet (ITS)) — [transit and fare schedules interface](https://www.consystec.com/nj/web/interface.htm?id=4-937)
- Interface: NJT Bus Operations Center Systems → transit and fare schedules → TRANSCOM T-REX (US: TCIP - Secure Internet (ITS)) — [transit and fare schedules interface](https://www.consystec.com/nj/web/interface.htm?id=4-900)
- Interface: NJT Bus Operations Center Systems → transportation operations coordination information_ud → TRANSCOM Data Exchange — [transportation operations coordination information_ud interface](https://www.consystec.com/nj/web/interface.htm?id=4-876)
- Interface: NJT Bus Operations Center Systems → transportation operations coordination information_ud → TRANSCOM T-REX — [transportation operations coordination information_ud interface](https://www.consystec.com/nj/web/interface.htm?id=4-900)
- Interface: NJT Bus Operations Center Systems → transportation system status → TRANSCOM Data Exchange ((None-Data) - Secure Internet (ITS)) — [transportation system status interface](https://www.consystec.com/nj/web/interface.htm?id=4-876)
- Interface: NJT Bus Operations Center Systems → transportation system status → TRANSCOM T-REX ((None-Data) - Secure Internet (ITS)) — [transportation system status interface](https://www.consystec.com/nj/web/interface.htm?id=4-900)
- Interface: NJT LRT Operations Centers → transit and fare schedules → TRANSCOM DFE (US: TCIP - Secure Internet (ITS)) — [transit and fare schedules interface](https://www.consystec.com/nj/web/interface.htm?id=539-937)
- Interface: NJT LRT Operations Centers → transit and fare schedules → TRANSCOM T-REX (US: TCIP - Secure Internet (ITS)) — [transit and fare schedules interface](https://www.consystec.com/nj/web/interface.htm?id=539-900)
- Interface: NJT Rail Operations Center Systems → alert notification coordination → NJSP Operations — [alert notification coordination interface](https://www.consystec.com/nj/web/interface.htm?id=22-44)
- Interface: NJT Rail Operations Center Systems → traffic images metadata_ud → TRANSCOM Data Exchange — [traffic images metadata_ud interface](https://www.consystec.com/nj/web/interface.htm?id=22-876)
- Interface: NJT Rail Operations Center Systems → traffic images metadata_ud → TRANSCOM T-REX — [traffic images metadata_ud interface](https://www.consystec.com/nj/web/interface.htm?id=22-900)
- Interface: NJT Rail Operations Center Systems → traffic images_ud → TRANSCOM Data Exchange — [traffic images_ud interface](https://www.consystec.com/nj/web/interface.htm?id=22-876)
- Interface: NJT Rail Operations Center Systems → traffic images_ud → TRANSCOM T-REX — [traffic images_ud interface](https://www.consystec.com/nj/web/interface.htm?id=22-900)
- Interface: NJT Rail Operations Center Systems → transportation operations coordination information_ud → TRANSCOM Data Exchange — [transportation operations coordination information_ud interface](https://www.consystec.com/nj/web/interface.htm?id=22-876)
- Interface: NJT Rail Operations Center Systems → transportation operations coordination information_ud → TRANSCOM T-REX — [transportation operations coordination information_ud interface](https://www.consystec.com/nj/web/interface.htm?id=22-900)
- Interface: NJT Rail Operations Center Systems → transportation system status → TRANSCOM Data Exchange ((None-Data) - Secure Internet (ITS)) — [transportation system status interface](https://www.consystec.com/nj/web/interface.htm?id=22-876)
- Interface: NJT Rail Operations Center Systems → transportation system status → TRANSCOM T-REX ((None-Data) - Secure Internet (ITS)) — [transportation system status interface](https://www.consystec.com/nj/web/interface.htm?id=22-900)
- Interface: NJTA STMC Operations → alert status → NJSP Operations ((None-Data) - Guaranteed Secure Internet (ITS)) — [alert status interface](https://www.consystec.com/nj/web/interface.htm?id=36-44)
- Interface: NJTA STMC Operations → incident report → NJSP Operations — [incident report interface](https://www.consystec.com/nj/web/interface.htm?id=36-44)
- Interface: NJTA STMC Operations → incident report → Private Tow Tire and Road Service Dispatch Center — [incident report interface](https://www.consystec.com/nj/web/interface.htm?id=36-893)
- Interface: NJTA STMC Operations → incident response coordination → NJSP Operations — [incident response coordination interface](https://www.consystec.com/nj/web/interface.htm?id=36-44)
- Interface: NJTA STMC Operations → incident response coordination → Private Tow Tire and Road Service Dispatch Center — [incident response coordination interface](https://www.consystec.com/nj/web/interface.htm?id=36-893)
- Interface: New York City Joint TMC → device status_ud → TRANSCOM DFE — [device status_ud interface](https://www.consystec.com/nj/web/interface.htm?id=38-937)
- Interface: New York City Joint TMC → device status_ud → TRANSCOM T-REX — [device status_ud interface](https://www.consystec.com/nj/web/interface.htm?id=38-900)
- Interface: New York City Joint TMC → emergency plan coordination → TRANSCOM DFE ((None-Data) - Guaranteed Secure Internet (ITS)) — [emergency plan coordination interface](https://www.consystec.com/nj/web/interface.htm?id=38-937)
- Interface: New York City Joint TMC → emergency plan coordination → TRANSCOM T-REX ((None-Data) - Guaranteed Secure Internet (ITS)) — [emergency plan coordination interface](https://www.consystec.com/nj/web/interface.htm?id=38-900)
- Interface: New York City Joint TMC → emergency routes_ud → TRANSCOM DFE — [emergency routes_ud interface](https://www.consystec.com/nj/web/interface.htm?id=38-937)
- Interface: New York City Joint TMC → emergency routes_ud → TRANSCOM T-REX — [emergency routes_ud interface](https://www.consystec.com/nj/web/interface.htm?id=38-900)
- Interface: New York City Joint TMC → emergency traffic control request → TRANSCOM DFE (US: TMDD - NTCIP Messaging) — [emergency traffic control request interface](https://www.consystec.com/nj/web/interface.htm?id=38-937)
- Interface: New York City Joint TMC → emergency traffic control request → TRANSCOM T-REX (US: TMDD - NTCIP Messaging) — [emergency traffic control request interface](https://www.consystec.com/nj/web/interface.htm?id=38-900)
- Interface: New York City Joint TMC → road network conditions → TRANSCOM DFE (US: TMDD - NTCIP Messaging) — [road network conditions interface](https://www.consystec.com/nj/web/interface.htm?id=38-937)
- Interface: New York City Joint TMC → road network conditions → TRANSCOM T-REX (US: TMDD - NTCIP Messaging) — [road network conditions interface](https://www.consystec.com/nj/web/interface.htm?id=38-900)
- Interface: New York City Joint TMC → traffic image meta data → TRANSCOM DFE (US: TMDD - NTCIP Messaging) — [traffic image meta data interface](https://www.consystec.com/nj/web/interface.htm?id=38-937)
- Interface: New York City Joint TMC → traffic image meta data → TRANSCOM T-REX (US: TMDD - NTCIP Messaging) — [traffic image meta data interface](https://www.consystec.com/nj/web/interface.htm?id=38-900)
- Interface: New York City Joint TMC → traffic images → TRANSCOM DFE — [traffic images interface](https://www.consystec.com/nj/web/interface.htm?id=38-937)
- Interface: New York City Joint TMC → traffic images → TRANSCOM T-REX — [traffic images interface](https://www.consystec.com/nj/web/interface.htm?id=38-900)
- Interface: New York City Joint TMC → traffic images metadata_ud → TRANSCOM Data Exchange — [traffic images metadata_ud interface](https://www.consystec.com/nj/web/interface.htm?id=38-876)
- Interface: New York City Joint TMC → traffic images metadata_ud → TRANSCOM T-REX — [traffic images metadata_ud interface](https://www.consystec.com/nj/web/interface.htm?id=38-900)
- Interface: New York City Joint TMC → traffic images_ud → TRANSCOM Data Exchange — [traffic images_ud interface](https://www.consystec.com/nj/web/interface.htm?id=38-876)
- Interface: New York City Joint TMC → traffic images_ud → TRANSCOM T-REX — [traffic images_ud interface](https://www.consystec.com/nj/web/interface.htm?id=38-900)
- Interface: New York City Joint TMC → transportation operations coordination information_ud → TRANSCOM Data Exchange — [transportation operations coordination information_ud interface](https://www.consystec.com/nj/web/interface.htm?id=38-876)
- Interface: New York City Joint TMC → transportation operations coordination information_ud → TRANSCOM T-REX — [transportation operations coordination information_ud interface](https://www.consystec.com/nj/web/interface.htm?id=38-900)
- Interface: New York City Joint TMC → transportation system status → TRANSCOM Data Exchange ((None-Data) - Secure Internet (ITS)) — [transportation system status interface](https://www.consystec.com/nj/web/interface.htm?id=38-876)
- Interface: New York City Joint TMC → transportation system status → TRANSCOM T-REX ((None-Data) - Secure Internet (ITS)) — [transportation system status interface](https://www.consystec.com/nj/web/interface.htm?id=38-900)
- Interface: PANYNJ Agency Operations Center → emergency plan coordination → TRANSCOM DFE ((None-Data) - Guaranteed Secure Internet (ITS)) — [emergency plan coordination interface](https://www.consystec.com/nj/web/interface.htm?id=827-937)
- Interface: PANYNJ Agency Operations Center → emergency plan coordination → TRANSCOM T-REX ((None-Data) - Guaranteed Secure Internet (ITS)) — [emergency plan coordination interface](https://www.consystec.com/nj/web/interface.htm?id=827-900)
- Interface: PANYNJ Agency Operations Center → emergency traffic control request → TRANSCOM DFE (US: TMDD - NTCIP Messaging) — [emergency traffic control request interface](https://www.consystec.com/nj/web/interface.htm?id=827-937)
- Interface: PANYNJ Agency Operations Center → emergency traffic control request → TRANSCOM T-REX (US: TMDD - NTCIP Messaging) — [emergency traffic control request interface](https://www.consystec.com/nj/web/interface.htm?id=827-900)
- Interface: PANYNJ PATH Operations Center → traffic images metadata_ud → TRANSCOM Data Exchange — [traffic images metadata_ud interface](https://www.consystec.com/nj/web/interface.htm?id=23-876)
- Interface: PANYNJ PATH Operations Center → traffic images metadata_ud → TRANSCOM T-REX — [traffic images metadata_ud interface](https://www.consystec.com/nj/web/interface.htm?id=23-900)
- Interface: PANYNJ PATH Operations Center → traffic images_ud → TRANSCOM Data Exchange — [traffic images_ud interface](https://www.consystec.com/nj/web/interface.htm?id=23-876)
- Interface: PANYNJ PATH Operations Center → traffic images_ud → TRANSCOM T-REX — [traffic images_ud interface](https://www.consystec.com/nj/web/interface.htm?id=23-900)
- Interface: PANYNJ PATH Operations Center → transportation operations coordination information_ud → TRANSCOM Data Exchange — [transportation operations coordination information_ud interface](https://www.consystec.com/nj/web/interface.htm?id=23-876)
- Interface: PANYNJ PATH Operations Center → transportation operations coordination information_ud → TRANSCOM T-REX — [transportation operations coordination information_ud interface](https://www.consystec.com/nj/web/interface.htm?id=23-900)
- Interface: PANYNJ PATH Operations Center → transportation system status → TRANSCOM Data Exchange ((None-Data) - Secure Internet (ITS)) — [transportation system status interface](https://www.consystec.com/nj/web/interface.htm?id=23-876)
- Interface: PANYNJ PATH Operations Center → transportation system status → TRANSCOM T-REX ((None-Data) - Secure Internet (ITS)) — [transportation system status interface](https://www.consystec.com/nj/web/interface.htm?id=23-900)
- Interface: Private Tow Tire and Road Service Dispatch Center → incident response coordination → NJTA STMC Operations — [incident response coordination interface](https://www.consystec.com/nj/web/interface.htm?id=36-893)
- Interface: SJTA Emergency Service Patrol Vehicles → emergency dispatch response → SJTA TOC — [emergency dispatch response interface](https://www.consystec.com/nj/web/interface.htm?id=159-812)
- Interface: SJTA Emergency Service Patrol Vehicles → emergency vehicle tracking data → SJTA TOC (US: SAE Other J2735 - Secure Wireless Internet (ITS)) — [emergency vehicle tracking data interface](https://www.consystec.com/nj/web/interface.htm?id=159-812)
- Interface: SJTA Emergency Service Patrol Vehicles → incident scene status → SJTA TOC — [incident scene status interface](https://www.consystec.com/nj/web/interface.htm?id=159-812)
- Interface: SJTA TOC → alert status → NJSP Operations ((None-Data) - Guaranteed Secure Internet (ITS)) — [alert status interface](https://www.consystec.com/nj/web/interface.htm?id=44-159)
- Interface: SJTA TOC → emergency dispatch requests → SJTA Emergency Service Patrol Vehicles — [emergency dispatch requests interface](https://www.consystec.com/nj/web/interface.htm?id=159-812)
- Interface: SJTA TOC → suggested route → SJTA Emergency Service Patrol Vehicles — [suggested route interface](https://www.consystec.com/nj/web/interface.htm?id=159-812)
- Interface: SJTA Transportation Services Division → alert notification coordination → NJSP Operations — [alert notification coordination interface](https://www.consystec.com/nj/web/interface.htm?id=44-623)
- Interface: TRANSCOM DFE → emergency plan coordination → MTA Bridges/Tunnels OCCC ((None-Data) - Guaranteed Secure Internet (ITS)) — [emergency plan coordination interface](https://www.consystec.com/nj/web/interface.htm?id=851-937)
- Interface: TRANSCOM DFE → emergency plan coordination → NJSP Operations ((None-Data) - Guaranteed Secure Internet (ITS)) — [emergency plan coordination interface](https://www.consystec.com/nj/web/interface.htm?id=44-937)
- Interface: TRANSCOM DFE → emergency plan coordination → New York City Joint TMC ((None-Data) - Guaranteed Secure Internet (ITS)) — [emergency plan coordination interface](https://www.consystec.com/nj/web/interface.htm?id=38-937)
- Interface: TRANSCOM DFE → emergency plan coordination → PANYNJ Agency Operations Center ((None-Data) - Guaranteed Secure Internet (ITS)) — [emergency plan coordination interface](https://www.consystec.com/nj/web/interface.htm?id=827-937)
- Interface: TRANSCOM DFE → road network conditions → MTA Bridges/Tunnels OCCC (US: TMDD - NTCIP Messaging) — [road network conditions interface](https://www.consystec.com/nj/web/interface.htm?id=851-937)
- Interface: TRANSCOM DFE → road network conditions → NJSP Operations (US: TMDD - NTCIP Messaging) — [road network conditions interface](https://www.consystec.com/nj/web/interface.htm?id=44-937)
- Interface: TRANSCOM DFE → road network conditions → New York City Joint TMC (US: TMDD - NTCIP Messaging) — [road network conditions interface](https://www.consystec.com/nj/web/interface.htm?id=38-937)
- Interface: TRANSCOM DFE → road network conditions → PANYNJ Agency Operations Center (US: TMDD - NTCIP Messaging) — [road network conditions interface](https://www.consystec.com/nj/web/interface.htm?id=827-937)
- Interface: TRANSCOM Data Exchange → transportation operations coordination information_ud → NJT Bus Operations Center Systems — [transportation operations coordination information_ud interface](https://www.consystec.com/nj/web/interface.htm?id=4-876)
- Interface: TRANSCOM Data Exchange → transportation operations coordination information_ud → NJT Rail Operations Center Systems — [transportation operations coordination information_ud interface](https://www.consystec.com/nj/web/interface.htm?id=22-876)
- Interface: TRANSCOM Data Exchange → transportation operations coordination information_ud → New York City Joint TMC — [transportation operations coordination information_ud interface](https://www.consystec.com/nj/web/interface.htm?id=38-876)
- Interface: TRANSCOM Data Exchange → transportation operations coordination information_ud → PANYNJ PATH Operations Center — [transportation operations coordination information_ud interface](https://www.consystec.com/nj/web/interface.htm?id=23-876)
- Interface: TRANSCOM T-REX → alert notification coordination → NJSP Operations — [alert notification coordination interface](https://www.consystec.com/nj/web/interface.htm?id=44-900)
- Interface: TRANSCOM T-REX → emergency plan coordination → MTA Bridges/Tunnels OCCC ((None-Data) - Guaranteed Secure Internet (ITS)) — [emergency plan coordination interface](https://www.consystec.com/nj/web/interface.htm?id=851-900)
- Interface: TRANSCOM T-REX → emergency plan coordination → NJSP Operations ((None-Data) - Guaranteed Secure Internet (ITS)) — [emergency plan coordination interface](https://www.consystec.com/nj/web/interface.htm?id=44-900)
- Interface: TRANSCOM T-REX → emergency plan coordination → New York City Joint TMC ((None-Data) - Guaranteed Secure Internet (ITS)) — [emergency plan coordination interface](https://www.consystec.com/nj/web/interface.htm?id=38-900)
- Interface: TRANSCOM T-REX → emergency plan coordination → PANYNJ Agency Operations Center ((None-Data) - Guaranteed Secure Internet (ITS)) — [emergency plan coordination interface](https://www.consystec.com/nj/web/interface.htm?id=827-900)
- Interface: TRANSCOM T-REX → road network conditions → MTA Bridges/Tunnels OCCC (US: TMDD - NTCIP Messaging) — [road network conditions interface](https://www.consystec.com/nj/web/interface.htm?id=851-900)
- Interface: TRANSCOM T-REX → road network conditions → NJSP Operations (US: TMDD - NTCIP Messaging) — [road network conditions interface](https://www.consystec.com/nj/web/interface.htm?id=44-900)
- Interface: TRANSCOM T-REX → road network conditions → New York City Joint TMC (US: TMDD - NTCIP Messaging) — [road network conditions interface](https://www.consystec.com/nj/web/interface.htm?id=38-900)
- Interface: TRANSCOM T-REX → road network conditions → PANYNJ Agency Operations Center (US: TMDD - NTCIP Messaging) — [road network conditions interface](https://www.consystec.com/nj/web/interface.htm?id=827-900)
- Interface: TRANSCOM T-REX → transportation operations coordination information_ud → NJT Bus Operations Center Systems — [transportation operations coordination information_ud interface](https://www.consystec.com/nj/web/interface.htm?id=4-900)
- Interface: TRANSCOM T-REX → transportation operations coordination information_ud → NJT Rail Operations Center Systems — [transportation operations coordination information_ud interface](https://www.consystec.com/nj/web/interface.htm?id=22-900)
- Interface: TRANSCOM T-REX → transportation operations coordination information_ud → New York City Joint TMC — [transportation operations coordination information_ud interface](https://www.consystec.com/nj/web/interface.htm?id=38-900)
- Interface: TRANSCOM T-REX → transportation operations coordination information_ud → PANYNJ PATH Operations Center — [transportation operations coordination information_ud interface](https://www.consystec.com/nj/web/interface.htm?id=23-900)

## Applicable Standards (6)

Communication and data standards referenced by the interfaces above.

- **(None-Data) - Guaranteed Secure Internet (ITS)** — Specifies RFC 9293 ([standard](https://www.consystec.com/nj/web/solution.htm?id=2925))
- **(None-Data) - Secure Internet (ITS)** — A bundle of standards (RFCs) that groups the common mgmt info bases (MIBs) used to manage IP networks at the transport layer and below using SNMPv3. ([standard](https://www.consystec.com/nj/web/solution.htm?id=12106))
- **(None-Data) - Secure Wireless Internet (ITS)** — A bundle of standards (RFCs) that groups the common mgmt info bases (MIBs) used to manage IP networks at the transport layer and below using SNMPv3. ([standard](https://www.consystec.com/nj/web/solution.htm?id=55280))
- **US: SAE Other J2735 - Secure Wireless Internet (ITS)** — Specifies SAE J2735, SAE J2945 ([standard](https://www.consystec.com/nj/web/solution.htm?id=55284))
- **US: TCIP - Secure Internet (ITS)** — This std def the data concepts used by the TCIP standard. ([standard](https://www.consystec.com/nj/web/solution.htm?id=58659))
- **US: TMDD - NTCIP Messaging** — Specifies RFC 9293 ([standard](https://www.consystec.com/nj/web/solution.htm?id=142))

## Related Functional Requirements (64 found)

- [Functional Requirements: Emergency Routing](https://www.consystec.com/nj/web/funreq.htm?id=121)
- [Functional Requirements: TMC Traffic Information Dissemination](https://www.consystec.com/nj/web/funreq.htm?id=13)
- [Functional Requirements: Emergency Call-Taking](https://www.consystec.com/nj/web/funreq.htm?id=138)
- [Functional Requirements: TMC Basic Surveillance](https://www.consystec.com/nj/web/funreq.htm?id=14)
- [Functional Requirements: Emergency Response Management](https://www.consystec.com/nj/web/funreq.htm?id=141)
- [Functional Requirements: TIC Emergency Traveler Information](https://www.consystec.com/nj/web/funreq.htm?id=142)
- [Functional Requirements: Transit Evacuation Support](https://www.consystec.com/nj/web/funreq.htm?id=143)
- [Functional Requirements: TMC Evacuation Support](https://www.consystec.com/nj/web/funreq.htm?id=144)
- [Functional Requirements: CV On-Board Cargo Monitoring](https://www.consystec.com/nj/web/funreq.htm?id=145)
- [Functional Requirements: Emergency Dispatch](https://www.consystec.com/nj/web/funreq.htm?id=150)
- [Functional Requirements: Transit Vehicle On-Board Information Services](https://www.consystec.com/nj/web/funreq.htm?id=160)
- [Functional Requirements: TMC Incident Dispatch Coordination](https://www.consystec.com/nj/web/funreq.htm?id=173)
- [Functional Requirements: CVAC Safety and Security Administration](https://www.consystec.com/nj/web/funreq.htm?id=186)
- [Functional Requirements: Roadway Basic Surveillance](https://www.consystec.com/nj/web/funreq.htm?id=19)
- [Functional Requirements: CV On-Board Safety and Security](https://www.consystec.com/nj/web/funreq.htm?id=197)
- [Functional Requirements: Emergency Environmental Monitoring](https://www.consystec.com/nj/web/funreq.htm?id=225)
- [Functional Requirements: MCM Incident Management](https://www.consystec.com/nj/web/funreq.htm?id=233)
- [Functional Requirements: TMC Barrier System Management](https://www.consystec.com/nj/web/funreq.htm?id=296)
- [Functional Requirements: Emergency Secure Area Alarm Support](https://www.consystec.com/nj/web/funreq.htm?id=297)
- [Functional Requirements: Emergency Secure Area Sensor Management](https://www.consystec.com/nj/web/funreq.htm?id=298)
- [Functional Requirements: Emergency Secure Area Surveillance](https://www.consystec.com/nj/web/funreq.htm?id=299)
- [Functional Requirements: Emergency Data Collection](https://www.consystec.com/nj/web/funreq.htm?id=304)
- [Functional Requirements: Transit Vehicle Security](https://www.consystec.com/nj/web/funreq.htm?id=336)
- [Functional Requirements: Traveler Security](https://www.consystec.com/nj/web/funreq.htm?id=345)
- [Functional Requirements: TMC Service Patrol Management](https://www.consystec.com/nj/web/funreq.htm?id=373)
- [Functional Requirements: TMC Incident Detection](https://www.consystec.com/nj/web/funreq.htm?id=378)
- [Functional Requirements: TMC Traffic Management Decision Support](https://www.consystec.com/nj/web/funreq.htm?id=383)
- [Functional Requirements: TMC Traffic Network Performance Evaluation](https://www.consystec.com/nj/web/funreq.htm?id=384)
- [Functional Requirements: Transit Center Security](https://www.consystec.com/nj/web/funreq.htm?id=391)
- [Functional Requirements: EV Service Patrol Vehicle Operations](https://www.consystec.com/nj/web/funreq.htm?id=435)
- [Functional Requirements: ITS Security Support](https://www.consystec.com/nj/web/funreq.htm?id=480)
- [Functional Requirements: Roadway Work Zone Traffic Control](https://www.consystec.com/nj/web/funreq.htm?id=52)
- [Functional Requirements: TIC Traveler Information Broadcast](https://www.consystec.com/nj/web/funreq.htm?id=55)
- [Functional Requirements: TIC Connected Vehicle Traveler Info Distribution](https://www.consystec.com/nj/web/funreq.htm?id=83)
- [Functional Requirements: TMC Basic Surveillance](https://www.consystec.com/nj/web/funreq.htm?id=_el120)
- [Functional Requirements: CV On-Board Cargo Monitoring](https://www.consystec.com/nj/web/funreq.htm?id=_el122)
- [Functional Requirements: Roadway Basic Surveillance](https://www.consystec.com/nj/web/funreq.htm?id=_el133)
- [Functional Requirements: Roadway Basic Surveillance](https://www.consystec.com/nj/web/funreq.htm?id=_el145)
- [Functional Requirements: Emergency Data Collection](https://www.consystec.com/nj/web/funreq.htm?id=_el159)
- [Functional Requirements: Transit Center Security](https://www.consystec.com/nj/web/funreq.htm?id=_el214)
- [Functional Requirements: Emergency Response Management](https://www.consystec.com/nj/web/funreq.htm?id=_el22)
- [Functional Requirements: Roadway Basic Surveillance](https://www.consystec.com/nj/web/funreq.htm?id=_el235)
- [Functional Requirements: Emergency Response Management](https://www.consystec.com/nj/web/funreq.htm?id=_el319)
- [Functional Requirements: Emergency Response Management](https://www.consystec.com/nj/web/funreq.htm?id=_el4)
- [Functional Requirements: Emergency Response Management](https://www.consystec.com/nj/web/funreq.htm?id=_el427)
- [Functional Requirements: Roadway Basic Surveillance](https://www.consystec.com/nj/web/funreq.htm?id=_el433)
- [Functional Requirements: Emergency Call-Taking](https://www.consystec.com/nj/web/funreq.htm?id=_el485)
- [Functional Requirements: Emergency Response Management](https://www.consystec.com/nj/web/funreq.htm?id=_el539)
- [Functional Requirements: Emergency Response Management](https://www.consystec.com/nj/web/funreq.htm?id=_el546)
- [Functional Requirements: Roadway Basic Surveillance](https://www.consystec.com/nj/web/funreq.htm?id=_el552)
- [Functional Requirements: Emergency Response Management](https://www.consystec.com/nj/web/funreq.htm?id=_el811)
- [Functional Requirements: EV Service Patrol Vehicle Operations](https://www.consystec.com/nj/web/funreq.htm?id=_el812)
- [Functional Requirements: TMC Basic Surveillance](https://www.consystec.com/nj/web/funreq.htm?id=_el837)
- [Functional Requirements: Emergency Response Management](https://www.consystec.com/nj/web/funreq.htm?id=_el86)
- [Functional Requirements: TIC Connected Vehicle Traveler Info Distribution](https://www.consystec.com/nj/web/funreq.htm?id=_el876)
- [Functional Requirements: TMC Basic Surveillance](https://www.consystec.com/nj/web/funreq.htm?id=_el888)
- [Functional Requirements: Emergency Call-Taking](https://www.consystec.com/nj/web/funreq.htm?id=_el893)
- [Functional Requirements: Roadway Basic Surveillance](https://www.consystec.com/nj/web/funreq.htm?id=_el899)
- [Functional Requirements: Roadway Basic Surveillance](https://www.consystec.com/nj/web/funreq.htm?id=_el915)
- [Functional Requirements: Roadway Basic Surveillance](https://www.consystec.com/nj/web/funreq.htm?id=_el918)
- [Functional Requirements: Roadway Basic Surveillance](https://www.consystec.com/nj/web/funreq.htm?id=_el919)
- [Functional Requirements: Roadway Basic Surveillance](https://www.consystec.com/nj/web/funreq.htm?id=_el920)
- [Functional Requirements: TIC Connected Vehicle Traveler Info Distribution](https://www.consystec.com/nj/web/funreq.htm?id=_el921)
- [Functional Requirements: EV Service Patrol Vehicle Operations](https://www.consystec.com/nj/web/funreq.htm?id=_el96)

## Deployment Guidance

When planning a deployment in Public Safety:

1. **Identify the service packages** that apply to your use case from the list above.
2. **Review the elements** — these are the systems and devices you will need. Check their Status (Existing vs Planned) to understand what is already deployed.
3. **Look up the functional requirements** — these define WHAT each element must do. They map directly to RFP/RFI specification sections.
4. **Check the interfaces** — these define HOW elements communicate. Each interface specifies data flows and applicable standards.
5. **Reference the standards** — for each interface, the architecture specifies which standards (NTCIP, TMDD, SAE, IEEE, etc.) should be used.

For a DOT preparing an RFI/RFP, the functional requirements are your specification backbone. Each requirement can be traced from service package → element → functional requirement → interface → standard.
