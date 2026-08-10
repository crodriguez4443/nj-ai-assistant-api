# Vehicle Safety (VS)

V2V safety, automated driving, platooning, collision avoidance. (also: vehicle to vehicle, V2X)

## Service Packages in This Architecture

### Vehicle Safety & Automation
*V2V, automated vehicles, platooning, collision avoidance, autonomous vehicle safety, basic safety, situational awareness, special vehicle alert, stop sign gap assist, road weather alert, restricted lane warnings, cooperative adaptive cruise control, METR, VRU clustering (also: vehicle to vehicle, V2X; also: self-driving, automated driving, ADS, ADAS, advanced driver assistance; also: winter maintenance, anti-icing, de-icing, snow removal, weather responsive management)*

- [Service Package VS05-01(NJDOT)](https://www.consystec.com/nj/web/spinstance.htm?id=/VS05-01(NJDOT))
- [Service Package VS08-01(NJDOT)](https://www.consystec.com/nj/web/spinstance.htm?id=/VS08-01(NJDOT))
- [Service Package VS08-02(NJTA)](https://www.consystec.com/nj/web/spinstance.htm?id=/VS08-02(NJTA))
- [Service Package VS08-03(PA)](https://www.consystec.com/nj/web/spinstance.htm?id=/VS08-03(PA))
- [Service Package VS09-01(NJDOT)](https://www.consystec.com/nj/web/spinstance.htm?id=/VS09-01(NJDOT))
- [Service Package VS09-02(NJTA)](https://www.consystec.com/nj/web/spinstance.htm?id=/VS09-02(NJTA))
- [Service Package VS09-03(PA)](https://www.consystec.com/nj/web/spinstance.htm?id=/VS09-03(PA))
- [Service Package VS11-02(NJDOT)](https://www.consystec.com/nj/web/spinstance.htm?id=/VS11-02(NJDOT))
- [Service Package VS11-03(PA)](https://www.consystec.com/nj/web/spinstance.htm?id=/VS11-03(PA))
- [Service Package VS12-01(NJDOT)](https://www.consystec.com/nj/web/spinstance.htm?id=/VS12-01(NJDOT))
- [Service Package VS12-02(NJLocal)](https://www.consystec.com/nj/web/spinstance.htm?id=/VS12-02(NJLocal))
- [Service Package VS13-01(NJDOT)](https://www.consystec.com/nj/web/spinstance.htm?id=/VS13-01(NJDOT))
- [Service Package VS13-02(Newark-NJIT)](https://www.consystec.com/nj/web/spinstance.htm?id=/VS13-02(Newark-NJIT))

## Key Elements (24 total)

| Element | Status | Stakeholder |
|---------|--------|-------------|
| [NJ County/Municipal ITS Field Equipment](https://www.consystec.com/nj/web/element.htm?id=145) | Existing | NJ County/Municipal Traffic Agencies |
| [NJ County/Municipal Roadside Units](https://www.consystec.com/nj/web/element.htm?id=918) | Planned | NJ County/Municipal Traffic Agencies |
| [NJ County/Municipal TMC](https://www.consystec.com/nj/web/element.htm?id=917) | Planned | NJ County/Municipal Traffic Agencies |
| [NJDOT Arterial Management Center](https://www.consystec.com/nj/web/element.htm?id=888) | Planned | NJDOT - New Jersey Department of Transportation |
| [NJDOT ITS Field Equipment](https://www.consystec.com/nj/web/element.htm?id=552) | Planned | NJDOT - New Jersey Department of Transportation |
| [NJDOT MOC-N](https://www.consystec.com/nj/web/element.htm?id=716) | Planned | NJDOT - New Jersey Department of Transportation |
| [NJDOT MOC-S](https://www.consystec.com/nj/web/element.htm?id=429) | Existing | NJDOT - New Jersey Department of Transportation |
| [NJDOT Roadside Units](https://www.consystec.com/nj/web/element.htm?id=834) | Planned | NJDOT - New Jersey Department of Transportation |
| [NJTA ITS Field Equipment](https://www.consystec.com/nj/web/element.htm?id=433) | Existing | NJTA - New Jersey Turnpike Authority |
| [NJTA Other ITS Field Equipment](https://www.consystec.com/nj/web/element.htm?id=899) | Planned | NJTA - New Jersey Turnpike Authority |
| [NJTA Roadside Unit](https://www.consystec.com/nj/web/element.htm?id=898) | Planned | NJTA - New Jersey Turnpike Authority |
| [NJTA STMC Operations](https://www.consystec.com/nj/web/element.htm?id=36) | Existing | NJTA - New Jersey Turnpike Authority |
| [Newark/NJIT Central Server](https://www.consystec.com/nj/web/element.htm?id=921) | Existing | Newark/NJIT |
| [Newark/NJIT ITSAS Vehicle](https://www.consystec.com/nj/web/element.htm?id=922) | Existing | Newark/NJIT |
| [Newark/NJIT RSUs](https://www.consystec.com/nj/web/element.htm?id=919) | Existing | Newark/NJIT |
| [PANYNJ Agency Operations Center](https://www.consystec.com/nj/web/element.htm?id=827) | Planned | PANYNJ - Port Authority of New York and New Jersey |
| [PANYNJ ITS Field Equipment](https://www.consystec.com/nj/web/element.htm?id=235) | Existing | PANYNJ - Port Authority of New York and New Jersey |
| [PANYNJ Other ITS Field Equipment](https://www.consystec.com/nj/web/element.htm?id=133) | Existing | PANYNJ - Port Authority of New York and New Jersey |
| [PANYNJ PAPD Communications Center Dispatch](https://www.consystec.com/nj/web/element.htm?id=319) | Existing | PANYNJ - Port Authority of New York and New Jersey |
| [PANYNJ TBT AV/CV Roadside Unit](https://www.consystec.com/nj/web/element.htm?id=842) | Planned | PANYNJ - Port Authority of New York and New Jersey |
| [PANYNJ TBT Communications Desk](https://www.consystec.com/nj/web/element.htm?id=105) | Existing | PANYNJ - Port Authority of New York and New Jersey |
| [Private Commercial and Fleet Vehicles](https://www.consystec.com/nj/web/element.htm?id=122) | Existing | Private Commercial Vehicle and Fleet Operators |
| [Private Travelers Personal Computing Devices](https://www.consystec.com/nj/web/element.htm?id=200) | Existing | Private Travelers |
| [Private Travelers Vehicles](https://www.consystec.com/nj/web/element.htm?id=198) | Existing | Private Travelers |

## Interfaces (115 data flows)

Real information flows between elements in this service area, in the form *Source Element → information flow → Destination Element*. Each links to its interface specification.

- Interface: NJ County/Municipal ITS Field Equipment → intersection control status → NJ County/Municipal Roadside Units (US: NTCIP Traffic Signal - SNMPv3/TLS) — [intersection control status interface](https://www.consystec.com/nj/web/interface.htm?id=145-918)
- Interface: NJ County/Municipal ITS Field Equipment → mixed use crossing status → NJ County/Municipal Roadside Units (US: NTCIP Traffic Signal - SNMPv3/TLS) — [mixed use crossing status interface](https://www.consystec.com/nj/web/interface.htm?id=145-918)
- Interface: NJ County/Municipal ITS Field Equipment → mixed use safety warning status → NJ County/Municipal TMC (US: NTCIP Traffic Signal - SNMPv1) — [mixed use safety warning status interface](https://www.consystec.com/nj/web/interface.htm?id=145-917)
- Interface: NJ County/Municipal Roadside Units → intersection geometry → Private Travelers Personal Computing Devices (US: SAE Signal Control Messages - WAVE WSMP) — [intersection geometry interface](https://www.consystec.com/nj/web/interface.htm?id=200-918)
- Interface: NJ County/Municipal Roadside Units → intersection safety application status → NJ County/Municipal TMC ((None-Data) - Secure Internet (ITS)) — [intersection safety application status interface](https://www.consystec.com/nj/web/interface.htm?id=917-918)
- Interface: NJ County/Municipal Roadside Units → intersection status → Private Travelers Personal Computing Devices (US: SAE Signal Control Messages - WAVE WSMP) — [intersection status interface](https://www.consystec.com/nj/web/interface.htm?id=200-918)
- Interface: NJ County/Municipal Roadside Units → signal service request → NJ County/Municipal ITS Field Equipment (US: NTCIP Signal Priority - SNMPv3/TLS) — [signal service request interface](https://www.consystec.com/nj/web/interface.htm?id=145-918)
- Interface: NJ County/Municipal TMC → intersection safety application info → NJ County/Municipal Roadside Units ((None-Data) - Secure Internet (ITS)) — [intersection safety application info interface](https://www.consystec.com/nj/web/interface.htm?id=917-918)
- Interface: NJ County/Municipal TMC → mixed use safety warning control → NJ County/Municipal ITS Field Equipment (US: NTCIP Traffic Signal - SNMPv1) — [mixed use safety warning control interface](https://www.consystec.com/nj/web/interface.htm?id=145-917)
- Interface: NJDOT Arterial Management Center → intersection safety application info → NJDOT Roadside Units ((None-Data) - Secure Internet (ITS)) — [intersection safety application info interface](https://www.consystec.com/nj/web/interface.htm?id=834-888)
- Interface: NJDOT Arterial Management Center → mixed use safety warning control → NJDOT ITS Field Equipment (US: NTCIP Traffic Signal - SNMPv1) — [mixed use safety warning control interface](https://www.consystec.com/nj/web/interface.htm?id=552-888)
- Interface: NJDOT ITS Field Equipment → conflict monitor status → NJDOT Roadside Units (US: NTCIP Traffic Signal - SNMPv3/TLS) — [conflict monitor status interface](https://www.consystec.com/nj/web/interface.htm?id=552-834)
- Interface: NJDOT ITS Field Equipment → dynamic sign coordination → NJTA Other ITS Field Equipment (US: NTCIP Message Sign - SNMPv1) — [dynamic sign coordination interface](https://www.consystec.com/nj/web/interface.htm?id=552-899)
- Interface: NJDOT ITS Field Equipment → environmental sensor data → NJDOT MOC-N (US: NTCIP Environmental Sensors - SNMPv1) — [environmental sensor data interface](https://www.consystec.com/nj/web/interface.htm?id=552-716)
- Interface: NJDOT ITS Field Equipment → environmental sensor data → NJDOT MOC-S (US: NTCIP Environmental Sensors - SNMPv1) — [environmental sensor data interface](https://www.consystec.com/nj/web/interface.htm?id=429-552)
- Interface: NJDOT ITS Field Equipment → environmental sensor data → NJDOT Roadside Units (US: NTCIP Environmental Sensors - SNMPv3/TLS) — [environmental sensor data interface](https://www.consystec.com/nj/web/interface.htm?id=552-834)
- Interface: NJDOT ITS Field Equipment → infrastructure restriction warning status → NJDOT MOC-N ((None-Data) - Secure Internet (ITS)) — [infrastructure restriction warning status interface](https://www.consystec.com/nj/web/interface.htm?id=552-716)
- Interface: NJDOT ITS Field Equipment → infrastructure restriction warning status → NJDOT MOC-S ((None-Data) - Secure Internet (ITS)) — [infrastructure restriction warning status interface](https://www.consystec.com/nj/web/interface.htm?id=429-552)
- Interface: NJDOT ITS Field Equipment → intersection control status → NJDOT Roadside Units (US: NTCIP Traffic Signal - SNMPv3/TLS) — [intersection control status interface](https://www.consystec.com/nj/web/interface.htm?id=552-834)
- Interface: NJDOT ITS Field Equipment → mixed use crossing status → NJDOT Roadside Units (US: NTCIP Traffic Signal - SNMPv3/TLS) — [mixed use crossing status interface](https://www.consystec.com/nj/web/interface.htm?id=552-834)
- Interface: NJDOT ITS Field Equipment → mixed use safety warning status → NJDOT Arterial Management Center (US: NTCIP Traffic Signal - SNMPv1) — [mixed use safety warning status interface](https://www.consystec.com/nj/web/interface.htm?id=552-888)
- Interface: NJDOT ITS Field Equipment → reduced speed warning info → NJDOT Roadside Units ((None-Data) - Secure Internet (ITS)) — [reduced speed warning info interface](https://www.consystec.com/nj/web/interface.htm?id=552-834)
- Interface: NJDOT ITS Field Equipment → roadway warning system status → NJDOT MOC-N (US: NTCIP Warning Device - SNMPv1) — [roadway warning system status interface](https://www.consystec.com/nj/web/interface.htm?id=552-716)
- Interface: NJDOT ITS Field Equipment → roadway warning system status → NJDOT MOC-S (US: NTCIP Warning Device - SNMPv1) — [roadway warning system status interface](https://www.consystec.com/nj/web/interface.htm?id=429-552)
- Interface: NJDOT MOC-N → environmental sensor control → NJDOT ITS Field Equipment (US: NTCIP Environmental Sensors - SNMPv1) — [environmental sensor control interface](https://www.consystec.com/nj/web/interface.htm?id=552-716)
- Interface: NJDOT MOC-N → infrastructure restriction warning control → NJDOT ITS Field Equipment ((None-Data) - Secure Internet (ITS)) — [infrastructure restriction warning control interface](https://www.consystec.com/nj/web/interface.htm?id=552-716)
- Interface: NJDOT MOC-N → intersection safety application info → NJDOT Roadside Units ((None-Data) - Secure Internet (ITS)) — [intersection safety application info interface](https://www.consystec.com/nj/web/interface.htm?id=716-834)
- Interface: NJDOT MOC-N → roadway warning system control → NJDOT ITS Field Equipment (US: NTCIP Warning Device - SNMPv1) — [roadway warning system control interface](https://www.consystec.com/nj/web/interface.htm?id=552-716)
- Interface: NJDOT MOC-N → speed monitoring control → NJDOT ITS Field Equipment (US: NTCIP Warning Device - SNMPv1) — [speed monitoring control interface](https://www.consystec.com/nj/web/interface.htm?id=552-716)
- Interface: NJDOT MOC-N → speed warning application info → NJDOT Roadside Units ((None-Data) - Secure Internet (ITS)) — [speed warning application info interface](https://www.consystec.com/nj/web/interface.htm?id=716-834)
- Interface: NJDOT MOC-S → environmental sensor control → NJDOT ITS Field Equipment (US: NTCIP Environmental Sensors - SNMPv1) — [environmental sensor control interface](https://www.consystec.com/nj/web/interface.htm?id=429-552)
- Interface: NJDOT MOC-S → infrastructure restriction warning control → NJDOT ITS Field Equipment ((None-Data) - Secure Internet (ITS)) — [infrastructure restriction warning control interface](https://www.consystec.com/nj/web/interface.htm?id=429-552)
- Interface: NJDOT MOC-S → intersection safety application info → NJDOT Roadside Units ((None-Data) - Secure Internet (ITS)) — [intersection safety application info interface](https://www.consystec.com/nj/web/interface.htm?id=429-834)
- Interface: NJDOT MOC-S → roadway warning system control → NJDOT ITS Field Equipment (US: NTCIP Warning Device - SNMPv1) — [roadway warning system control interface](https://www.consystec.com/nj/web/interface.htm?id=429-552)
- Interface: NJDOT MOC-S → speed monitoring control → NJDOT ITS Field Equipment (US: NTCIP Warning Device - SNMPv1) — [speed monitoring control interface](https://www.consystec.com/nj/web/interface.htm?id=429-552)
- Interface: NJDOT MOC-S → speed warning application info → NJDOT Roadside Units ((None-Data) - Secure Internet (ITS)) — [speed warning application info interface](https://www.consystec.com/nj/web/interface.htm?id=429-834)
- Interface: NJDOT Roadside Units → environmental situation data → NJDOT ITS Field Equipment ((None-Data) - Secure Internet (ITS)) — [environmental situation data interface](https://www.consystec.com/nj/web/interface.htm?id=552-834)
- Interface: NJDOT Roadside Units → intersection geometry → Private Commercial and Fleet Vehicles (US: SAE Signal Control Messages - WAVE WSMP) — [intersection geometry interface](https://www.consystec.com/nj/web/interface.htm?id=122-834)
- Interface: NJDOT Roadside Units → intersection geometry → Private Travelers Personal Computing Devices (US: SAE Signal Control Messages - WAVE WSMP) — [intersection geometry interface](https://www.consystec.com/nj/web/interface.htm?id=200-834)
- Interface: NJDOT Roadside Units → intersection geometry → Private Travelers Vehicles (US: SAE Signal Control Messages - WAVE WSMP) — [intersection geometry interface](https://www.consystec.com/nj/web/interface.htm?id=198-834)
- Interface: NJDOT Roadside Units → intersection safety application status → NJDOT Arterial Management Center ((None-Data) - Secure Internet (ITS)) — [intersection safety application status interface](https://www.consystec.com/nj/web/interface.htm?id=834-888)
- Interface: NJDOT Roadside Units → intersection safety application status → NJDOT MOC-N ((None-Data) - Secure Internet (ITS)) — [intersection safety application status interface](https://www.consystec.com/nj/web/interface.htm?id=716-834)
- Interface: NJDOT Roadside Units → intersection safety application status → NJDOT MOC-S ((None-Data) - Secure Internet (ITS)) — [intersection safety application status interface](https://www.consystec.com/nj/web/interface.htm?id=429-834)
- Interface: NJDOT Roadside Units → intersection status → Private Commercial and Fleet Vehicles (US: SAE Signal Control Messages - WAVE WSMP) — [intersection status interface](https://www.consystec.com/nj/web/interface.htm?id=122-834)
- Interface: NJDOT Roadside Units → intersection status → Private Travelers Personal Computing Devices (US: SAE Signal Control Messages - WAVE WSMP) — [intersection status interface](https://www.consystec.com/nj/web/interface.htm?id=200-834)
- Interface: NJDOT Roadside Units → intersection status → Private Travelers Vehicles (US: SAE Signal Control Messages - WAVE WSMP) — [intersection status interface](https://www.consystec.com/nj/web/interface.htm?id=198-834)
- Interface: NJDOT Roadside Units → loading zone use request_ud → NJDOT ITS Field Equipment — [loading zone use request_ud interface](https://www.consystec.com/nj/web/interface.htm?id=552-834)
- Interface: NJDOT Roadside Units → queue warning application status → NJDOT MOC-N ((None-Data) - Secure Internet (ITS)) — [queue warning application status interface](https://www.consystec.com/nj/web/interface.htm?id=716-834)
- Interface: NJDOT Roadside Units → queue warning application status → NJDOT MOC-S ((None-Data) - Secure Internet (ITS)) — [queue warning application status interface](https://www.consystec.com/nj/web/interface.htm?id=429-834)
- Interface: NJDOT Roadside Units → reduced speed notification → Private Commercial and Fleet Vehicles (US: SAE Traveler Info - WAVE WSMP) — [reduced speed notification interface](https://www.consystec.com/nj/web/interface.htm?id=122-834)
- Interface: NJDOT Roadside Units → reduced speed notification → Private Travelers Vehicles (US: SAE Traveler Info - WAVE WSMP) — [reduced speed notification interface](https://www.consystec.com/nj/web/interface.htm?id=198-834)
- Interface: NJDOT Roadside Units → signal service request → NJDOT ITS Field Equipment (US: NTCIP Signal Priority - SNMPv3/TLS) — [signal service request interface](https://www.consystec.com/nj/web/interface.htm?id=552-834)
- Interface: NJDOT Roadside Units → speed warning application status → NJDOT MOC-N ((None-Data) - Secure Internet (ITS)) — [speed warning application status interface](https://www.consystec.com/nj/web/interface.htm?id=716-834)
- Interface: NJDOT Roadside Units → speed warning application status → NJDOT MOC-S ((None-Data) - Secure Internet (ITS)) — [speed warning application status interface](https://www.consystec.com/nj/web/interface.htm?id=429-834)
- Interface: NJTA ITS Field Equipment → dynamic sign coordination → NJTA Other ITS Field Equipment (US: NTCIP Message Sign - SNMPv1) — [dynamic sign coordination interface](https://www.consystec.com/nj/web/interface.htm?id=433-899)
- Interface: NJTA ITS Field Equipment → reduced speed notification → Private Commercial and Fleet Vehicles (US: SAE Traveler Info - WAVE WSMP) — [reduced speed notification interface](https://www.consystec.com/nj/web/interface.htm?id=122-433)
- Interface: NJTA ITS Field Equipment → reduced speed notification → Private Travelers Vehicles (US: SAE Traveler Info - WAVE WSMP) — [reduced speed notification interface](https://www.consystec.com/nj/web/interface.htm?id=198-433)
- Interface: NJTA ITS Field Equipment → roadway warning system status → NJTA STMC Operations (US: NTCIP Warning Device - SNMPv1) — [roadway warning system status interface](https://www.consystec.com/nj/web/interface.htm?id=36-433)
- Interface: NJTA ITS Field Equipment → speed warning application status → NJTA STMC Operations ((None-Data) - Secure Internet (ITS)) — [speed warning application status interface](https://www.consystec.com/nj/web/interface.htm?id=36-433)
- Interface: NJTA Other ITS Field Equipment → dynamic sign coordination → NJDOT ITS Field Equipment (US: NTCIP Message Sign - SNMPv1) — [dynamic sign coordination interface](https://www.consystec.com/nj/web/interface.htm?id=552-899)
- Interface: NJTA Other ITS Field Equipment → dynamic sign coordination → NJTA ITS Field Equipment (US: NTCIP Message Sign - SNMPv1) — [dynamic sign coordination interface](https://www.consystec.com/nj/web/interface.htm?id=433-899)
- Interface: NJTA Roadside Unit → queue warning application status → NJTA STMC Operations ((None-Data) - Secure Internet (ITS)) — [queue warning application status interface](https://www.consystec.com/nj/web/interface.htm?id=36-898)
- Interface: NJTA Roadside Unit → reduced speed notification → Private Commercial and Fleet Vehicles (US: SAE Traveler Info - WAVE WSMP) — [reduced speed notification interface](https://www.consystec.com/nj/web/interface.htm?id=122-898)
- Interface: NJTA Roadside Unit → reduced speed notification → Private Travelers Vehicles (US: SAE Traveler Info - WAVE WSMP) — [reduced speed notification interface](https://www.consystec.com/nj/web/interface.htm?id=198-898)
- Interface: NJTA Roadside Unit → speed warning application status → NJTA STMC Operations ((None-Data) - Secure Internet (ITS)) — [speed warning application status interface](https://www.consystec.com/nj/web/interface.htm?id=36-898)
- Interface: NJTA STMC Operations → roadway warning system control → NJTA ITS Field Equipment (US: NTCIP Warning Device - SNMPv1) — [roadway warning system control interface](https://www.consystec.com/nj/web/interface.htm?id=36-433)
- Interface: NJTA STMC Operations → speed warning application info → NJTA ITS Field Equipment ((None-Data) - Secure Internet (ITS)) — [speed warning application info interface](https://www.consystec.com/nj/web/interface.htm?id=36-433)
- Interface: NJTA STMC Operations → speed warning application info → NJTA Roadside Unit ((None-Data) - Secure Internet (ITS)) — [speed warning application info interface](https://www.consystec.com/nj/web/interface.htm?id=36-898)
- Interface: Newark/NJIT Central Server → intersection safety application info → Newark/NJIT RSUs ((None-Data) - Secure Internet (ITS)) — [intersection safety application info interface](https://www.consystec.com/nj/web/interface.htm?id=919-921)
- Interface: Newark/NJIT ITSAS Vehicle → intersection infringement info → Newark/NJIT RSUs (US: SAE Basic Safety Messages - WAVE WSMP) — [intersection infringement info interface](https://www.consystec.com/nj/web/interface.htm?id=919-922)
- Interface: Newark/NJIT ITSAS Vehicle → vehicle location and motion → Newark/NJIT RSUs (US: SAE Basic Safety Messages - WAVE WSMP) — [vehicle location and motion interface](https://www.consystec.com/nj/web/interface.htm?id=919-922)
- Interface: Newark/NJIT RSUs → intersection geometry → Newark/NJIT ITSAS Vehicle (US: SAE Signal Control Messages - WAVE WSMP) — [intersection geometry interface](https://www.consystec.com/nj/web/interface.htm?id=919-922)
- Interface: Newark/NJIT RSUs → intersection geometry → Private Commercial and Fleet Vehicles (US: SAE Signal Control Messages - WAVE WSMP) — [intersection geometry interface](https://www.consystec.com/nj/web/interface.htm?id=122-919)
- Interface: Newark/NJIT RSUs → intersection geometry → Private Travelers Vehicles (US: SAE Signal Control Messages - WAVE WSMP) — [intersection geometry interface](https://www.consystec.com/nj/web/interface.htm?id=198-919)
- Interface: Newark/NJIT RSUs → intersection safety application status → Newark/NJIT Central Server ((None-Data) - Secure Internet (ITS)) — [intersection safety application status interface](https://www.consystec.com/nj/web/interface.htm?id=919-921)
- Interface: Newark/NJIT RSUs → intersection status → Newark/NJIT ITSAS Vehicle (US: SAE Signal Control Messages - WAVE WSMP) — [intersection status interface](https://www.consystec.com/nj/web/interface.htm?id=919-922)
- Interface: Newark/NJIT RSUs → intersection status → Private Commercial and Fleet Vehicles (US: SAE Signal Control Messages - WAVE WSMP) — [intersection status interface](https://www.consystec.com/nj/web/interface.htm?id=122-919)
- Interface: Newark/NJIT RSUs → intersection status → Private Travelers Vehicles (US: SAE Signal Control Messages - WAVE WSMP) — [intersection status interface](https://www.consystec.com/nj/web/interface.htm?id=198-919)
- Interface: PANYNJ Agency Operations Center → roadway warning system control → PANYNJ ITS Field Equipment (US: NTCIP Warning Device - SNMPv1) — [roadway warning system control interface](https://www.consystec.com/nj/web/interface.htm?id=235-827)
- Interface: PANYNJ ITS Field Equipment → dynamic sign coordination → PANYNJ Other ITS Field Equipment (US: NTCIP Message Sign - SNMPv1) — [dynamic sign coordination interface](https://www.consystec.com/nj/web/interface.htm?id=133-235)
- Interface: PANYNJ ITS Field Equipment → infrastructure restriction warning status → PANYNJ TBT Communications Desk ((None-Data) - Secure Internet (ITS)) — [infrastructure restriction warning status interface](https://www.consystec.com/nj/web/interface.htm?id=105-235)
- Interface: PANYNJ ITS Field Equipment → infrastructure restrictions warning_ud → PANYNJ PAPD Communications Center Dispatch — [infrastructure restrictions warning_ud interface](https://www.consystec.com/nj/web/interface.htm?id=235-319)
- Interface: PANYNJ ITS Field Equipment → roadway warning system status → PANYNJ Agency Operations Center (US: NTCIP Warning Device - SNMPv1) — [roadway warning system status interface](https://www.consystec.com/nj/web/interface.htm?id=235-827)
- Interface: PANYNJ Other ITS Field Equipment → dynamic sign coordination → PANYNJ ITS Field Equipment (US: NTCIP Message Sign - SNMPv1) — [dynamic sign coordination interface](https://www.consystec.com/nj/web/interface.htm?id=133-235)
- Interface: PANYNJ TBT AV/CV Roadside Unit → intersection geometry → Private Commercial and Fleet Vehicles (US: SAE Signal Control Messages - WAVE WSMP) — [intersection geometry interface](https://www.consystec.com/nj/web/interface.htm?id=122-842)
- Interface: PANYNJ TBT AV/CV Roadside Unit → intersection status → Private Commercial and Fleet Vehicles (US: SAE Signal Control Messages - WAVE WSMP) — [intersection status interface](https://www.consystec.com/nj/web/interface.htm?id=122-842)
- Interface: PANYNJ TBT AV/CV Roadside Unit → queue warning application status → PANYNJ Agency Operations Center ((None-Data) - Secure Internet (ITS)) — [queue warning application status interface](https://www.consystec.com/nj/web/interface.htm?id=827-842)
- Interface: PANYNJ TBT AV/CV Roadside Unit → reduced speed notification → Private Commercial and Fleet Vehicles (US: SAE Traveler Info - WAVE WSMP) — [reduced speed notification interface](https://www.consystec.com/nj/web/interface.htm?id=122-842)
- Interface: PANYNJ TBT AV/CV Roadside Unit → reduced speed notification → Private Travelers Vehicles (US: SAE Traveler Info - WAVE WSMP) — [reduced speed notification interface](https://www.consystec.com/nj/web/interface.htm?id=198-842)
- Interface: PANYNJ TBT AV/CV Roadside Unit → speed warning application status → PANYNJ TBT Communications Desk ((None-Data) - Secure Internet (ITS)) — [speed warning application status interface](https://www.consystec.com/nj/web/interface.htm?id=105-842)
- Interface: PANYNJ TBT Communications Desk → infrastructure restriction warning control → PANYNJ ITS Field Equipment ((None-Data) - Secure Internet (ITS)) — [infrastructure restriction warning control interface](https://www.consystec.com/nj/web/interface.htm?id=105-235)
- Interface: PANYNJ TBT Communications Desk → speed warning application info → PANYNJ TBT AV/CV Roadside Unit ((None-Data) - Secure Internet (ITS)) — [speed warning application info interface](https://www.consystec.com/nj/web/interface.htm?id=105-842)
- Interface: Private Commercial and Fleet Vehicles → intersection infringement info → NJDOT Roadside Units (US: SAE Basic Safety Messages - WAVE WSMP) — [intersection infringement info interface](https://www.consystec.com/nj/web/interface.htm?id=122-834)
- Interface: Private Commercial and Fleet Vehicles → intersection infringement info → Newark/NJIT RSUs (US: SAE Basic Safety Messages - WAVE WSMP) — [intersection infringement info interface](https://www.consystec.com/nj/web/interface.htm?id=122-919)
- Interface: Private Commercial and Fleet Vehicles → vehicle location and motion → NJDOT Roadside Units (US: SAE Basic Safety Messages - WAVE WSMP) — [vehicle location and motion interface](https://www.consystec.com/nj/web/interface.htm?id=122-834)
- Interface: Private Commercial and Fleet Vehicles → vehicle location and motion → Newark/NJIT RSUs (US: SAE Basic Safety Messages - WAVE WSMP) — [vehicle location and motion interface](https://www.consystec.com/nj/web/interface.htm?id=122-919)
- Interface: Private Commercial and Fleet Vehicles → vehicle location and motion → PANYNJ TBT AV/CV Roadside Unit (US: SAE Basic Safety Messages - WAVE WSMP) — [vehicle location and motion interface](https://www.consystec.com/nj/web/interface.htm?id=122-842)
- Interface: Private Commercial and Fleet Vehicles → vehicle location and motion for surveillance → NJDOT Roadside Units (US: SAE Basic Safety Messages - WAVE WSMP) — [vehicle location and motion for surveillance interface](https://www.consystec.com/nj/web/interface.htm?id=122-834)
- Interface: Private Commercial and Fleet Vehicles → vehicle location and motion for surveillance → NJTA ITS Field Equipment (US: SAE Basic Safety Messages - WAVE WSMP) — [vehicle location and motion for surveillance interface](https://www.consystec.com/nj/web/interface.htm?id=122-433)
- Interface: Private Commercial and Fleet Vehicles → vehicle location and motion for surveillance → NJTA Roadside Unit (US: SAE Basic Safety Messages - WAVE WSMP) — [vehicle location and motion for surveillance interface](https://www.consystec.com/nj/web/interface.htm?id=122-898)
- Interface: Private Commercial and Fleet Vehicles → vehicle location and motion for surveillance → PANYNJ TBT AV/CV Roadside Unit (US: SAE Basic Safety Messages - WAVE WSMP) — [vehicle location and motion for surveillance interface](https://www.consystec.com/nj/web/interface.htm?id=122-842)
- Interface: Private Commercial and Fleet Vehicles → vehicle profile → NJDOT Roadside Units (US: SAE J3067 (J2735 SE) - WAVE WSMP) — [vehicle profile interface](https://www.consystec.com/nj/web/interface.htm?id=122-834)
- Interface: Private Travelers Personal Computing Devices → personal location → NJ County/Municipal Roadside Units (US: SAE VRU Messages - WAVE WSMP) — [personal location interface](https://www.consystec.com/nj/web/interface.htm?id=200-918)
- Interface: Private Travelers Personal Computing Devices → personal location → NJDOT Roadside Units (US: SAE VRU Messages - WAVE WSMP) — [personal location interface](https://www.consystec.com/nj/web/interface.htm?id=200-834)
- Interface: Private Travelers Personal Computing Devices → personal signal service request → NJ County/Municipal Roadside Units (US: SAE Other J2735 - Local Unicast Wireless (1609.2)) — [personal signal service request interface](https://www.consystec.com/nj/web/interface.htm?id=200-918)
- Interface: Private Travelers Personal Computing Devices → personal signal service request → NJDOT Roadside Units (US: SAE Other J2735 - Local Unicast Wireless (1609.2)) — [personal signal service request interface](https://www.consystec.com/nj/web/interface.htm?id=200-834)
- Interface: Private Travelers Vehicles → intersection infringement info → NJDOT Roadside Units (US: SAE Basic Safety Messages - WAVE WSMP) — [intersection infringement info interface](https://www.consystec.com/nj/web/interface.htm?id=198-834)
- Interface: Private Travelers Vehicles → intersection infringement info → Newark/NJIT RSUs (US: SAE Basic Safety Messages - WAVE WSMP) — [intersection infringement info interface](https://www.consystec.com/nj/web/interface.htm?id=198-919)
- Interface: Private Travelers Vehicles → vehicle location and motion → NJDOT Roadside Units (US: SAE Basic Safety Messages - WAVE WSMP) — [vehicle location and motion interface](https://www.consystec.com/nj/web/interface.htm?id=198-834)
- Interface: Private Travelers Vehicles → vehicle location and motion → Newark/NJIT RSUs (US: SAE Basic Safety Messages - WAVE WSMP) — [vehicle location and motion interface](https://www.consystec.com/nj/web/interface.htm?id=198-919)
- Interface: Private Travelers Vehicles → vehicle location and motion for surveillance → NJDOT Roadside Units (US: SAE Basic Safety Messages - WAVE WSMP) — [vehicle location and motion for surveillance interface](https://www.consystec.com/nj/web/interface.htm?id=198-834)
- Interface: Private Travelers Vehicles → vehicle location and motion for surveillance → NJTA ITS Field Equipment (US: SAE Basic Safety Messages - WAVE WSMP) — [vehicle location and motion for surveillance interface](https://www.consystec.com/nj/web/interface.htm?id=198-433)
- Interface: Private Travelers Vehicles → vehicle location and motion for surveillance → NJTA Roadside Unit (US: SAE Basic Safety Messages - WAVE WSMP) — [vehicle location and motion for surveillance interface](https://www.consystec.com/nj/web/interface.htm?id=198-898)
- Interface: Private Travelers Vehicles → vehicle location and motion for surveillance → PANYNJ TBT AV/CV Roadside Unit (US: SAE Basic Safety Messages - WAVE WSMP) — [vehicle location and motion for surveillance interface](https://www.consystec.com/nj/web/interface.htm?id=198-842)
- Interface: Private Travelers Vehicles → vehicle profile → NJDOT Roadside Units (US: SAE J3067 (J2735 SE) - WAVE WSMP) — [vehicle profile interface](https://www.consystec.com/nj/web/interface.htm?id=198-834)

## Applicable Standards (14)

Communication and data standards referenced by the interfaces above.

- **(None-Data) - Secure Internet (ITS)** — A bundle of standards (RFCs) that groups the common mgmt info bases (MIBs) used to manage IP networks at the transport layer and below using SNMPv3. ([standard](https://www.consystec.com/nj/web/solution.htm?id=12106))
- **US: NTCIP Environmental Sensors - SNMPv1** — Specifies NTCIP 1201, NTCIP 1204, NTCIP 2301 ([standard](https://www.consystec.com/nj/web/solution.htm?id=62))
- **US: NTCIP Environmental Sensors - SNMPv3/TLS** — Specifies NTCIP 1201, NTCIP 1204, ISO 15784-2, RFC 6353 ([standard](https://www.consystec.com/nj/web/solution.htm?id=63))
- **US: NTCIP Message Sign - SNMPv1** — Specifies NTCIP 1201, NTCIP 1203, NTCIP 2301 ([standard](https://www.consystec.com/nj/web/solution.htm?id=54))
- **US: NTCIP Signal Priority - SNMPv3/TLS** — Specifies NTCIP 1201, NTCIP 1202, NTCIP 1211, ISO 15784-2, RFC 6353 ([standard](https://www.consystec.com/nj/web/solution.htm?id=57))
- **US: NTCIP Traffic Signal - SNMPv1** — Specifies NTCIP 1201, NTCIP 1202, NTCIP 2301 ([standard](https://www.consystec.com/nj/web/solution.htm?id=40))
- **US: NTCIP Traffic Signal - SNMPv3/TLS** — Specifies NTCIP 1201, NTCIP 1202, ISO 15784-2, RFC 6353 ([standard](https://www.consystec.com/nj/web/solution.htm?id=41))
- **US: NTCIP Warning Device - SNMPv1** — Specifies NTCIP 1201, NTCIP 1203, NTCIP 1205, NTCIP 1209, NTCIP 2301 ([standard](https://www.consystec.com/nj/web/solution.htm?id=102))
- **US: SAE Basic Safety Messages - WAVE WSMP** — Specifies SAE J2735, SAE J2945, IEEE 1609.3, IEEE 1609.2 ([standard](https://www.consystec.com/nj/web/solution.htm?id=15))
- **US: SAE J3067 (J2735 SE) - WAVE WSMP** — Specifies SAE J2945, SAE J3067, SAE J2735, IEEE 1609.3, IEEE 1609.2 ([standard](https://www.consystec.com/nj/web/solution.htm?id=407))
- **US: SAE Other J2735 - Local Unicast Wireless (1609.2)** — Specifies SAE J2735, SAE J2945, IEEE 1609.3, IEEE 1609.2 ([standard](https://www.consystec.com/nj/web/solution.htm?id=21460))
- **US: SAE Signal Control Messages - WAVE WSMP** — Specifies SAE J2735, SAE J2945, ISO 19091, IEEE 1609.3, IEEE 1609.2 ([standard](https://www.consystec.com/nj/web/solution.htm?id=16))
- **US: SAE Traveler Info - WAVE WSMP** — Specifies SAE J2735, SAE J2945, IEEE 1609.3, IEEE 1609.2 ([standard](https://www.consystec.com/nj/web/solution.htm?id=51863))
- **US: SAE VRU Messages - WAVE WSMP** — Specifies SAE J2735, SAE J2945, IEEE 1609.3, IEEE 1609.2 ([standard](https://www.consystec.com/nj/web/solution.htm?id=17))

## Related Functional Requirements (11 found)

- [Functional Requirements: Vehicle Intersection Warning](https://www.consystec.com/nj/web/funreq.htm?id=1)
- [Functional Requirements: RSE Queue Warning](https://www.consystec.com/nj/web/funreq.htm?id=106)
- [Functional Requirements: Vehicle Queue Warning](https://www.consystec.com/nj/web/funreq.htm?id=107)
- [Functional Requirements: Transit Center Paratransit Operations](https://www.consystec.com/nj/web/funreq.htm?id=165)
- [Functional Requirements: Vehicle Basic Safety Communication](https://www.consystec.com/nj/web/funreq.htm?id=39)
- [Functional Requirements: Transit Center Fixed-Route Operations](https://www.consystec.com/nj/web/funreq.htm?id=390)
- [Functional Requirements: RSE Wrong Way Vehicle Warning](https://www.consystec.com/nj/web/funreq.htm?id=495)
- [Functional Requirements: Personal Pedestrian Safety](https://www.consystec.com/nj/web/funreq.htm?id=66)
- [Functional Requirements: Transit Center Fixed-Route Operations](https://www.consystec.com/nj/web/funreq.htm?id=_el817)
- [Functional Requirements: Transit Center Fixed-Route Operations](https://www.consystec.com/nj/web/funreq.htm?id=_el895)
- [Functional Requirements: Vehicle Basic Safety Communication](https://www.consystec.com/nj/web/funreq.htm?id=_el922)

## Deployment Guidance

When planning a deployment in Vehicle Safety:

1. **Identify the service packages** that apply to your use case from the list above.
2. **Review the elements** — these are the systems and devices you will need. Check their Status (Existing vs Planned) to understand what is already deployed.
3. **Look up the functional requirements** — these define WHAT each element must do. They map directly to RFP/RFI specification sections.
4. **Check the interfaces** — these define HOW elements communicate. Each interface specifies data flows and applicable standards.
5. **Reference the standards** — for each interface, the architecture specifies which standards (NTCIP, TMDD, SAE, IEEE, etc.) should be used.

For a DOT preparing an RFI/RFP, the functional requirements are your specification backbone. Each requirement can be traced from service package → element → functional requirement → interface → standard.
