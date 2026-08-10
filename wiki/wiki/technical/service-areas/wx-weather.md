# Weather (WX)

Road weather information systems, mobile weather observations. (also: winter maintenance, anti-icing, de-icing, snow removal, weather responsive management)

## Service Packages in This Architecture

### Weather Services
*RWIS, mobile observations, weather alerts, spot weather impact warning, roadway micro-prediction (also: road weather information system, ESS, environmental sensor station, weather station, road weather station)*

- [Service Package WX01-02(XCM)](https://www.consystec.com/nj/web/spinstance.htm?id=/WX01-02(XCM))
- [Service Package WX01-03(NJTA)](https://www.consystec.com/nj/web/spinstance.htm?id=/WX01-03(NJTA))
- [Service Package WX01-04(NJDOT)](https://www.consystec.com/nj/web/spinstance.htm?id=/WX01-04(NJDOT))
- [Service Package WX01-05(NJDOT)](https://www.consystec.com/nj/web/spinstance.htm?id=/WX01-05(NJDOT))
- [Service Package WX02-01(XCM)](https://www.consystec.com/nj/web/spinstance.htm?id=/WX02-01(XCM))

## Key Elements (25 total)

| Element | Status | Stakeholder |
|---------|--------|-------------|
| [MTA Bridges/Tunnels OCCC](https://www.consystec.com/nj/web/element.htm?id=851) | Planned | MTA - Metropolitan Transportation Authority |
| [MTA Bus, Subway, and SI Railway Operations Centers](https://www.consystec.com/nj/web/element.htm?id=862) | Planned | MTA - Metropolitan Transportation Authority |
| [NJDOT Emergency Operations Center](https://www.consystec.com/nj/web/element.htm?id=546) | Existing | NJDOT - New Jersey Department of Transportation |
| [NJDOT ITS Field Equipment](https://www.consystec.com/nj/web/element.htm?id=552) | Planned | NJDOT - New Jersey Department of Transportation |
| [NJDOT MOC-N](https://www.consystec.com/nj/web/element.htm?id=716) | Planned | NJDOT - New Jersey Department of Transportation |
| [NJDOT MOC-S](https://www.consystec.com/nj/web/element.htm?id=429) | Existing | NJDOT - New Jersey Department of Transportation |
| [NJDOT Maintenance Vehicles](https://www.consystec.com/nj/web/element.htm?id=374) | Existing | NJDOT - New Jersey Department of Transportation |
| [NJDOT Maintenance and Construction Systems](https://www.consystec.com/nj/web/element.htm?id=171) | Existing | NJDOT - New Jersey Department of Transportation |
| [NJDOT Weather Sentry](https://www.consystec.com/nj/web/element.htm?id=887) | Existing | NJDOT - New Jersey Department of Transportation |
| [NJSP Operations](https://www.consystec.com/nj/web/element.htm?id=44) | Existing | NJSP - New Jersey State Police |
| [NJT Bus Operations Center Systems](https://www.consystec.com/nj/web/element.htm?id=4) | Existing | NJ Transit |
| [NJT LRT Operations Centers](https://www.consystec.com/nj/web/element.htm?id=539) | Existing | NJ Transit |
| [NJT Rail Operations Center Systems](https://www.consystec.com/nj/web/element.htm?id=22) | Existing | NJ Transit |
| [NJTA ITS Field Equipment](https://www.consystec.com/nj/web/element.htm?id=433) | Existing | NJTA - New Jersey Turnpike Authority |
| [NJTA Maintenance Systems](https://www.consystec.com/nj/web/element.htm?id=437) | Existing | NJTA - New Jersey Turnpike Authority |
| [NJTA STMC Operations](https://www.consystec.com/nj/web/element.htm?id=36) | Existing | NJTA - New Jersey Turnpike Authority |
| [NYSDOT Regional TMCs](https://www.consystec.com/nj/web/element.htm?id=863) | Planned | NYSDOT - New York State Department of Transportati |
| [NYSDOT STICC](https://www.consystec.com/nj/web/element.htm?id=718) | Existing | NYSDOT - New York State Department of Transportati |
| [NYSTA TSOC](https://www.consystec.com/nj/web/element.htm?id=424) | Existing | NYSTA - New York State Thruway Authority |
| [New York City Joint TMC](https://www.consystec.com/nj/web/element.htm?id=38) | Existing | NYC Joint TMC |
| [PANYNJ Agency Operations Center](https://www.consystec.com/nj/web/element.htm?id=827) | Planned | PANYNJ - Port Authority of New York and New Jersey |
| [PANYNJ TBT Communications Desk](https://www.consystec.com/nj/web/element.htm?id=105) | Existing | PANYNJ - Port Authority of New York and New Jersey |
| [TRANSCOM DFE](https://www.consystec.com/nj/web/element.htm?id=937) | Planned | TRANSCOM |
| [TRANSCOM T-REX](https://www.consystec.com/nj/web/element.htm?id=900) | Planned | TRANSCOM |
| [Weather Service Provider Systems](https://www.consystec.com/nj/web/element.htm?id=154) | Existing | Weather Service Provider |

## Interfaces (149 data flows)

Real information flows between elements in this service area, in the form *Source Element → information flow → Destination Element*. Each links to its interface specification.

- Interface: MTA Bridges/Tunnels OCCC → device inventory_ud → TRANSCOM DFE — [device inventory_ud interface](https://www.consystec.com/nj/web/interface.htm?id=851-937)
- Interface: MTA Bridges/Tunnels OCCC → device inventory_ud → TRANSCOM T-REX — [device inventory_ud interface](https://www.consystec.com/nj/web/interface.htm?id=851-900)
- Interface: MTA Bridges/Tunnels OCCC → device status_ud → TRANSCOM DFE — [device status_ud interface](https://www.consystec.com/nj/web/interface.htm?id=851-937)
- Interface: MTA Bridges/Tunnels OCCC → device status_ud → TRANSCOM T-REX — [device status_ud interface](https://www.consystec.com/nj/web/interface.htm?id=851-900)
- Interface: MTA Bridges/Tunnels OCCC → road network conditions_ud → TRANSCOM DFE — [road network conditions_ud interface](https://www.consystec.com/nj/web/interface.htm?id=851-937)
- Interface: MTA Bridges/Tunnels OCCC → road network conditions_ud → TRANSCOM T-REX — [road network conditions_ud interface](https://www.consystec.com/nj/web/interface.htm?id=851-900)
- Interface: MTA Bridges/Tunnels OCCC → road weather information_ud → TRANSCOM DFE — [road weather information_ud interface](https://www.consystec.com/nj/web/interface.htm?id=851-937)
- Interface: MTA Bridges/Tunnels OCCC → road weather information_ud → TRANSCOM T-REX — [road weather information_ud interface](https://www.consystec.com/nj/web/interface.htm?id=851-900)
- Interface: NJDOT Emergency Operations Center → environmental conditions data → NJDOT Weather Sentry (US: TMDD - NTCIP Messaging) — [environmental conditions data interface](https://www.consystec.com/nj/web/interface.htm?id=546-887)
- Interface: NJDOT ITS Field Equipment → environmental sensor data → NJDOT Weather Sentry (US: NTCIP Environmental Sensors - SNMPv1) — [environmental sensor data interface](https://www.consystec.com/nj/web/interface.htm?id=552-887)
- Interface: NJDOT MOC-N → device inventory_ud → TRANSCOM DFE — [device inventory_ud interface](https://www.consystec.com/nj/web/interface.htm?id=716-937)
- Interface: NJDOT MOC-N → device inventory_ud → TRANSCOM T-REX — [device inventory_ud interface](https://www.consystec.com/nj/web/interface.htm?id=716-900)
- Interface: NJDOT MOC-N → device status_ud → TRANSCOM DFE — [device status_ud interface](https://www.consystec.com/nj/web/interface.htm?id=716-937)
- Interface: NJDOT MOC-N → device status_ud → TRANSCOM T-REX — [device status_ud interface](https://www.consystec.com/nj/web/interface.htm?id=716-900)
- Interface: NJDOT MOC-N → environmental conditions data → NJDOT Weather Sentry (US: TMDD - NTCIP Messaging) — [environmental conditions data interface](https://www.consystec.com/nj/web/interface.htm?id=716-887)
- Interface: NJDOT MOC-N → road network conditions_ud → TRANSCOM DFE — [road network conditions_ud interface](https://www.consystec.com/nj/web/interface.htm?id=716-937)
- Interface: NJDOT MOC-N → road network conditions_ud → TRANSCOM T-REX — [road network conditions_ud interface](https://www.consystec.com/nj/web/interface.htm?id=716-900)
- Interface: NJDOT MOC-N → road weather information_ud → TRANSCOM DFE — [road weather information_ud interface](https://www.consystec.com/nj/web/interface.htm?id=716-937)
- Interface: NJDOT MOC-N → road weather information_ud → TRANSCOM T-REX — [road weather information_ud interface](https://www.consystec.com/nj/web/interface.htm?id=716-900)
- Interface: NJDOT MOC-S → device inventory_ud → TRANSCOM DFE — [device inventory_ud interface](https://www.consystec.com/nj/web/interface.htm?id=429-937)
- Interface: NJDOT MOC-S → device inventory_ud → TRANSCOM T-REX — [device inventory_ud interface](https://www.consystec.com/nj/web/interface.htm?id=429-900)
- Interface: NJDOT MOC-S → device status_ud → TRANSCOM DFE — [device status_ud interface](https://www.consystec.com/nj/web/interface.htm?id=429-937)
- Interface: NJDOT MOC-S → device status_ud → TRANSCOM T-REX — [device status_ud interface](https://www.consystec.com/nj/web/interface.htm?id=429-900)
- Interface: NJDOT MOC-S → environmental conditions data → NJDOT Weather Sentry (US: TMDD - NTCIP Messaging) — [environmental conditions data interface](https://www.consystec.com/nj/web/interface.htm?id=429-887)
- Interface: NJDOT MOC-S → road network conditions_ud → TRANSCOM DFE — [road network conditions_ud interface](https://www.consystec.com/nj/web/interface.htm?id=429-937)
- Interface: NJDOT MOC-S → road network conditions_ud → TRANSCOM T-REX — [road network conditions_ud interface](https://www.consystec.com/nj/web/interface.htm?id=429-900)
- Interface: NJDOT MOC-S → road weather information_ud → TRANSCOM DFE — [road weather information_ud interface](https://www.consystec.com/nj/web/interface.htm?id=429-937)
- Interface: NJDOT MOC-S → road weather information_ud → TRANSCOM T-REX — [road weather information_ud interface](https://www.consystec.com/nj/web/interface.htm?id=429-900)
- Interface: NJDOT Maintenance Vehicles → environmental sensor data → NJDOT Maintenance and Construction Systems (US: NTCIP Environmental Sensors - Wireless SNMPv3/TLS) — [environmental sensor data interface](https://www.consystec.com/nj/web/interface.htm?id=171-374)
- Interface: NJDOT Maintenance and Construction Systems → environmental conditions data → NJDOT Weather Sentry — [environmental conditions data interface](https://www.consystec.com/nj/web/interface.htm?id=171-887)
- Interface: NJDOT Maintenance and Construction Systems → environmental conditions data → Weather Service Provider Systems — [environmental conditions data interface](https://www.consystec.com/nj/web/interface.htm?id=154-171)
- Interface: NJDOT Maintenance and Construction Systems → environmental sensor control → NJDOT Maintenance Vehicles (US: NTCIP Environmental Sensors - Wireless SNMPv3/TLS) — [environmental sensor control interface](https://www.consystec.com/nj/web/interface.htm?id=171-374)
- Interface: NJDOT Weather Sentry → environmental conditions data status → NJDOT Emergency Operations Center — [environmental conditions data status interface](https://www.consystec.com/nj/web/interface.htm?id=546-887)
- Interface: NJDOT Weather Sentry → environmental conditions data status → NJDOT MOC-N — [environmental conditions data status interface](https://www.consystec.com/nj/web/interface.htm?id=716-887)
- Interface: NJDOT Weather Sentry → environmental conditions data status → NJDOT MOC-S — [environmental conditions data status interface](https://www.consystec.com/nj/web/interface.htm?id=429-887)
- Interface: NJDOT Weather Sentry → environmental conditions data status → NJDOT Maintenance and Construction Systems — [environmental conditions data status interface](https://www.consystec.com/nj/web/interface.htm?id=171-887)
- Interface: NJDOT Weather Sentry → qualified environmental conditions data → NJDOT Emergency Operations Center — [qualified environmental conditions data interface](https://www.consystec.com/nj/web/interface.htm?id=546-887)
- Interface: NJDOT Weather Sentry → qualified environmental conditions data → NJDOT MOC-N — [qualified environmental conditions data interface](https://www.consystec.com/nj/web/interface.htm?id=716-887)
- Interface: NJDOT Weather Sentry → qualified environmental conditions data → NJDOT MOC-S — [qualified environmental conditions data interface](https://www.consystec.com/nj/web/interface.htm?id=429-887)
- Interface: NJDOT Weather Sentry → qualified environmental conditions data → NJDOT Maintenance and Construction Systems — [qualified environmental conditions data interface](https://www.consystec.com/nj/web/interface.htm?id=171-887)
- Interface: NJTA ITS Field Equipment → environmental sensor data → Weather Service Provider Systems — [environmental sensor data interface](https://www.consystec.com/nj/web/interface.htm?id=154-433)
- Interface: NJTA STMC Operations → device inventory_ud → TRANSCOM DFE — [device inventory_ud interface](https://www.consystec.com/nj/web/interface.htm?id=36-937)
- Interface: NJTA STMC Operations → device inventory_ud → TRANSCOM T-REX — [device inventory_ud interface](https://www.consystec.com/nj/web/interface.htm?id=36-900)
- Interface: NJTA STMC Operations → device status_ud → TRANSCOM DFE — [device status_ud interface](https://www.consystec.com/nj/web/interface.htm?id=36-937)
- Interface: NJTA STMC Operations → device status_ud → TRANSCOM T-REX — [device status_ud interface](https://www.consystec.com/nj/web/interface.htm?id=36-900)
- Interface: NJTA STMC Operations → environmental conditions data → Weather Service Provider Systems — [environmental conditions data interface](https://www.consystec.com/nj/web/interface.htm?id=36-154)
- Interface: NJTA STMC Operations → road network conditions_ud → TRANSCOM DFE — [road network conditions_ud interface](https://www.consystec.com/nj/web/interface.htm?id=36-937)
- Interface: NJTA STMC Operations → road network conditions_ud → TRANSCOM T-REX — [road network conditions_ud interface](https://www.consystec.com/nj/web/interface.htm?id=36-900)
- Interface: NJTA STMC Operations → road weather information_ud → TRANSCOM DFE — [road weather information_ud interface](https://www.consystec.com/nj/web/interface.htm?id=36-937)
- Interface: NJTA STMC Operations → road weather information_ud → TRANSCOM T-REX — [road weather information_ud interface](https://www.consystec.com/nj/web/interface.htm?id=36-900)
- Interface: NYSDOT Regional TMCs → device inventory_ud → TRANSCOM DFE — [device inventory_ud interface](https://www.consystec.com/nj/web/interface.htm?id=863-937)
- Interface: NYSDOT Regional TMCs → device inventory_ud → TRANSCOM T-REX — [device inventory_ud interface](https://www.consystec.com/nj/web/interface.htm?id=863-900)
- Interface: NYSDOT Regional TMCs → device status_ud → TRANSCOM DFE — [device status_ud interface](https://www.consystec.com/nj/web/interface.htm?id=863-937)
- Interface: NYSDOT Regional TMCs → device status_ud → TRANSCOM T-REX — [device status_ud interface](https://www.consystec.com/nj/web/interface.htm?id=863-900)
- Interface: NYSDOT Regional TMCs → road network conditions_ud → TRANSCOM DFE — [road network conditions_ud interface](https://www.consystec.com/nj/web/interface.htm?id=863-937)
- Interface: NYSDOT Regional TMCs → road network conditions_ud → TRANSCOM T-REX — [road network conditions_ud interface](https://www.consystec.com/nj/web/interface.htm?id=863-900)
- Interface: NYSDOT Regional TMCs → road weather information_ud → TRANSCOM DFE — [road weather information_ud interface](https://www.consystec.com/nj/web/interface.htm?id=863-937)
- Interface: NYSDOT Regional TMCs → road weather information_ud → TRANSCOM T-REX — [road weather information_ud interface](https://www.consystec.com/nj/web/interface.htm?id=863-900)
- Interface: NYSDOT STICC → device inventory_ud → TRANSCOM DFE — [device inventory_ud interface](https://www.consystec.com/nj/web/interface.htm?id=718-937)
- Interface: NYSDOT STICC → device inventory_ud → TRANSCOM T-REX — [device inventory_ud interface](https://www.consystec.com/nj/web/interface.htm?id=718-900)
- Interface: NYSDOT STICC → device status_ud → TRANSCOM DFE — [device status_ud interface](https://www.consystec.com/nj/web/interface.htm?id=718-937)
- Interface: NYSDOT STICC → device status_ud → TRANSCOM T-REX — [device status_ud interface](https://www.consystec.com/nj/web/interface.htm?id=718-900)
- Interface: NYSDOT STICC → road network conditions_ud → TRANSCOM DFE — [road network conditions_ud interface](https://www.consystec.com/nj/web/interface.htm?id=718-937)
- Interface: NYSDOT STICC → road network conditions_ud → TRANSCOM T-REX — [road network conditions_ud interface](https://www.consystec.com/nj/web/interface.htm?id=718-900)
- Interface: NYSDOT STICC → road weather information_ud → TRANSCOM DFE — [road weather information_ud interface](https://www.consystec.com/nj/web/interface.htm?id=718-937)
- Interface: NYSDOT STICC → road weather information_ud → TRANSCOM T-REX — [road weather information_ud interface](https://www.consystec.com/nj/web/interface.htm?id=718-900)
- Interface: NYSTA TSOC → device inventory_ud → TRANSCOM DFE — [device inventory_ud interface](https://www.consystec.com/nj/web/interface.htm?id=424-937)
- Interface: NYSTA TSOC → device inventory_ud → TRANSCOM T-REX — [device inventory_ud interface](https://www.consystec.com/nj/web/interface.htm?id=424-900)
- Interface: NYSTA TSOC → device status_ud → TRANSCOM DFE — [device status_ud interface](https://www.consystec.com/nj/web/interface.htm?id=424-937)
- Interface: NYSTA TSOC → device status_ud → TRANSCOM T-REX — [device status_ud interface](https://www.consystec.com/nj/web/interface.htm?id=424-900)
- Interface: NYSTA TSOC → road network conditions_ud → TRANSCOM DFE — [road network conditions_ud interface](https://www.consystec.com/nj/web/interface.htm?id=424-937)
- Interface: NYSTA TSOC → road network conditions_ud → TRANSCOM T-REX — [road network conditions_ud interface](https://www.consystec.com/nj/web/interface.htm?id=424-900)
- Interface: NYSTA TSOC → road weather information_ud → TRANSCOM DFE — [road weather information_ud interface](https://www.consystec.com/nj/web/interface.htm?id=424-937)
- Interface: NYSTA TSOC → road weather information_ud → TRANSCOM T-REX — [road weather information_ud interface](https://www.consystec.com/nj/web/interface.htm?id=424-900)
- Interface: New York City Joint TMC → device inventory_ud → TRANSCOM DFE — [device inventory_ud interface](https://www.consystec.com/nj/web/interface.htm?id=38-937)
- Interface: New York City Joint TMC → device inventory_ud → TRANSCOM T-REX — [device inventory_ud interface](https://www.consystec.com/nj/web/interface.htm?id=38-900)
- Interface: New York City Joint TMC → device status_ud → TRANSCOM DFE — [device status_ud interface](https://www.consystec.com/nj/web/interface.htm?id=38-937)
- Interface: New York City Joint TMC → device status_ud → TRANSCOM T-REX — [device status_ud interface](https://www.consystec.com/nj/web/interface.htm?id=38-900)
- Interface: New York City Joint TMC → road network conditions_ud → TRANSCOM DFE — [road network conditions_ud interface](https://www.consystec.com/nj/web/interface.htm?id=38-937)
- Interface: New York City Joint TMC → road network conditions_ud → TRANSCOM T-REX — [road network conditions_ud interface](https://www.consystec.com/nj/web/interface.htm?id=38-900)
- Interface: New York City Joint TMC → road weather information_ud → TRANSCOM DFE — [road weather information_ud interface](https://www.consystec.com/nj/web/interface.htm?id=38-937)
- Interface: New York City Joint TMC → road weather information_ud → TRANSCOM T-REX — [road weather information_ud interface](https://www.consystec.com/nj/web/interface.htm?id=38-900)
- Interface: PANYNJ Agency Operations Center → device inventory_ud → TRANSCOM DFE — [device inventory_ud interface](https://www.consystec.com/nj/web/interface.htm?id=827-937)
- Interface: PANYNJ Agency Operations Center → device inventory_ud → TRANSCOM T-REX — [device inventory_ud interface](https://www.consystec.com/nj/web/interface.htm?id=827-900)
- Interface: PANYNJ Agency Operations Center → device status_ud → TRANSCOM DFE — [device status_ud interface](https://www.consystec.com/nj/web/interface.htm?id=827-937)
- Interface: PANYNJ Agency Operations Center → device status_ud → TRANSCOM T-REX — [device status_ud interface](https://www.consystec.com/nj/web/interface.htm?id=827-900)
- Interface: PANYNJ Agency Operations Center → road network conditions_ud → TRANSCOM DFE — [road network conditions_ud interface](https://www.consystec.com/nj/web/interface.htm?id=827-937)
- Interface: PANYNJ Agency Operations Center → road network conditions_ud → TRANSCOM T-REX — [road network conditions_ud interface](https://www.consystec.com/nj/web/interface.htm?id=827-900)
- Interface: PANYNJ Agency Operations Center → road weather information_ud → TRANSCOM DFE — [road weather information_ud interface](https://www.consystec.com/nj/web/interface.htm?id=827-937)
- Interface: PANYNJ Agency Operations Center → road weather information_ud → TRANSCOM T-REX — [road weather information_ud interface](https://www.consystec.com/nj/web/interface.htm?id=827-900)
- Interface: PANYNJ TBT Communications Desk → device inventory_ud → TRANSCOM DFE — [device inventory_ud interface](https://www.consystec.com/nj/web/interface.htm?id=105-937)
- Interface: PANYNJ TBT Communications Desk → device inventory_ud → TRANSCOM T-REX — [device inventory_ud interface](https://www.consystec.com/nj/web/interface.htm?id=105-900)
- Interface: PANYNJ TBT Communications Desk → device status_ud → TRANSCOM DFE — [device status_ud interface](https://www.consystec.com/nj/web/interface.htm?id=105-937)
- Interface: PANYNJ TBT Communications Desk → device status_ud → TRANSCOM T-REX — [device status_ud interface](https://www.consystec.com/nj/web/interface.htm?id=105-900)
- Interface: PANYNJ TBT Communications Desk → road network conditions_ud → TRANSCOM DFE — [road network conditions_ud interface](https://www.consystec.com/nj/web/interface.htm?id=105-937)
- Interface: PANYNJ TBT Communications Desk → road network conditions_ud → TRANSCOM T-REX — [road network conditions_ud interface](https://www.consystec.com/nj/web/interface.htm?id=105-900)
- Interface: PANYNJ TBT Communications Desk → road weather information_ud → TRANSCOM DFE — [road weather information_ud interface](https://www.consystec.com/nj/web/interface.htm?id=105-937)
- Interface: PANYNJ TBT Communications Desk → road weather information_ud → TRANSCOM T-REX — [road weather information_ud interface](https://www.consystec.com/nj/web/interface.htm?id=105-900)
- Interface: TRANSCOM DFE → device inventory_ud → MTA Bridges/Tunnels OCCC — [device inventory_ud interface](https://www.consystec.com/nj/web/interface.htm?id=851-937)
- Interface: TRANSCOM DFE → device inventory_ud → NJDOT MOC-N — [device inventory_ud interface](https://www.consystec.com/nj/web/interface.htm?id=716-937)
- Interface: TRANSCOM DFE → device inventory_ud → NJDOT MOC-S — [device inventory_ud interface](https://www.consystec.com/nj/web/interface.htm?id=429-937)
- Interface: TRANSCOM DFE → device inventory_ud → NJTA STMC Operations — [device inventory_ud interface](https://www.consystec.com/nj/web/interface.htm?id=36-937)
- Interface: TRANSCOM DFE → device inventory_ud → NYSDOT Regional TMCs — [device inventory_ud interface](https://www.consystec.com/nj/web/interface.htm?id=863-937)
- Interface: TRANSCOM DFE → device inventory_ud → NYSDOT STICC — [device inventory_ud interface](https://www.consystec.com/nj/web/interface.htm?id=718-937)
- Interface: TRANSCOM DFE → device inventory_ud → NYSTA TSOC — [device inventory_ud interface](https://www.consystec.com/nj/web/interface.htm?id=424-937)
- Interface: TRANSCOM DFE → device inventory_ud → New York City Joint TMC — [device inventory_ud interface](https://www.consystec.com/nj/web/interface.htm?id=38-937)
- Interface: TRANSCOM DFE → device inventory_ud → PANYNJ Agency Operations Center — [device inventory_ud interface](https://www.consystec.com/nj/web/interface.htm?id=827-937)
- Interface: TRANSCOM DFE → device inventory_ud → PANYNJ TBT Communications Desk — [device inventory_ud interface](https://www.consystec.com/nj/web/interface.htm?id=105-937)
- Interface: TRANSCOM DFE → device status_ud → MTA Bridges/Tunnels OCCC — [device status_ud interface](https://www.consystec.com/nj/web/interface.htm?id=851-937)
- Interface: TRANSCOM DFE → device status_ud → NJDOT MOC-N — [device status_ud interface](https://www.consystec.com/nj/web/interface.htm?id=716-937)
- Interface: TRANSCOM DFE → device status_ud → NJDOT MOC-S — [device status_ud interface](https://www.consystec.com/nj/web/interface.htm?id=429-937)
- Interface: TRANSCOM DFE → device status_ud → NJTA STMC Operations — [device status_ud interface](https://www.consystec.com/nj/web/interface.htm?id=36-937)
- Interface: TRANSCOM DFE → device status_ud → NYSDOT Regional TMCs — [device status_ud interface](https://www.consystec.com/nj/web/interface.htm?id=863-937)
- Interface: TRANSCOM DFE → device status_ud → NYSDOT STICC — [device status_ud interface](https://www.consystec.com/nj/web/interface.htm?id=718-937)
- Interface: TRANSCOM DFE → device status_ud → NYSTA TSOC — [device status_ud interface](https://www.consystec.com/nj/web/interface.htm?id=424-937)
- Interface: TRANSCOM DFE → device status_ud → New York City Joint TMC — [device status_ud interface](https://www.consystec.com/nj/web/interface.htm?id=38-937)
- Interface: TRANSCOM DFE → device status_ud → PANYNJ Agency Operations Center — [device status_ud interface](https://www.consystec.com/nj/web/interface.htm?id=827-937)
- Interface: TRANSCOM DFE → device status_ud → PANYNJ TBT Communications Desk — [device status_ud interface](https://www.consystec.com/nj/web/interface.htm?id=105-937)
- Interface: TRANSCOM DFE → road network conditions_ud → MTA Bridges/Tunnels OCCC — [road network conditions_ud interface](https://www.consystec.com/nj/web/interface.htm?id=851-937)
- Interface: TRANSCOM DFE → road network conditions_ud → MTA Bus, Subway, and SI Railway Operations Centers — [road network conditions_ud interface](https://www.consystec.com/nj/web/interface.htm?id=862-937)
- Interface: TRANSCOM DFE → road network conditions_ud → NJDOT MOC-N — [road network conditions_ud interface](https://www.consystec.com/nj/web/interface.htm?id=716-937)
- Interface: TRANSCOM DFE → road network conditions_ud → NJDOT MOC-S — [road network conditions_ud interface](https://www.consystec.com/nj/web/interface.htm?id=429-937)
- Interface: TRANSCOM DFE → road network conditions_ud → NJT Bus Operations Center Systems — [road network conditions_ud interface](https://www.consystec.com/nj/web/interface.htm?id=4-937)
- Interface: TRANSCOM DFE → road network conditions_ud → NJT LRT Operations Centers — [road network conditions_ud interface](https://www.consystec.com/nj/web/interface.htm?id=539-937)
- Interface: TRANSCOM DFE → road network conditions_ud → NJT Rail Operations Center Systems — [road network conditions_ud interface](https://www.consystec.com/nj/web/interface.htm?id=22-937)
- Interface: TRANSCOM DFE → road network conditions_ud → NJTA STMC Operations — [road network conditions_ud interface](https://www.consystec.com/nj/web/interface.htm?id=36-937)
- Interface: TRANSCOM DFE → road network conditions_ud → NYSDOT Regional TMCs — [road network conditions_ud interface](https://www.consystec.com/nj/web/interface.htm?id=863-937)
- Interface: TRANSCOM DFE → road network conditions_ud → NYSDOT STICC — [road network conditions_ud interface](https://www.consystec.com/nj/web/interface.htm?id=718-937)
- Interface: TRANSCOM DFE → road network conditions_ud → NYSTA TSOC — [road network conditions_ud interface](https://www.consystec.com/nj/web/interface.htm?id=424-937)
- Interface: TRANSCOM DFE → road network conditions_ud → New York City Joint TMC — [road network conditions_ud interface](https://www.consystec.com/nj/web/interface.htm?id=38-937)
- Interface: TRANSCOM DFE → road network conditions_ud → PANYNJ Agency Operations Center — [road network conditions_ud interface](https://www.consystec.com/nj/web/interface.htm?id=827-937)
- Interface: TRANSCOM DFE → road network conditions_ud → PANYNJ TBT Communications Desk — [road network conditions_ud interface](https://www.consystec.com/nj/web/interface.htm?id=105-937)
- Interface: TRANSCOM DFE → road weather information_ud → MTA Bridges/Tunnels OCCC — [road weather information_ud interface](https://www.consystec.com/nj/web/interface.htm?id=851-937)
- Interface: TRANSCOM DFE → road weather information_ud → MTA Bus, Subway, and SI Railway Operations Centers — [road weather information_ud interface](https://www.consystec.com/nj/web/interface.htm?id=862-937)
- Interface: TRANSCOM DFE → road weather information_ud → NJDOT MOC-N — [road weather information_ud interface](https://www.consystec.com/nj/web/interface.htm?id=716-937)
- Interface: TRANSCOM DFE → road weather information_ud → NJDOT MOC-S — [road weather information_ud interface](https://www.consystec.com/nj/web/interface.htm?id=429-937)
- Interface: TRANSCOM DFE → road weather information_ud → NJT Bus Operations Center Systems — [road weather information_ud interface](https://www.consystec.com/nj/web/interface.htm?id=4-937)
- Interface: TRANSCOM DFE → road weather information_ud → NJT LRT Operations Centers — [road weather information_ud interface](https://www.consystec.com/nj/web/interface.htm?id=539-937)
- Interface: TRANSCOM DFE → road weather information_ud → NJT Rail Operations Center Systems — [road weather information_ud interface](https://www.consystec.com/nj/web/interface.htm?id=22-937)
- Interface: TRANSCOM DFE → road weather information_ud → NJTA STMC Operations — [road weather information_ud interface](https://www.consystec.com/nj/web/interface.htm?id=36-937)
- Interface: TRANSCOM DFE → road weather information_ud → NYSDOT Regional TMCs — [road weather information_ud interface](https://www.consystec.com/nj/web/interface.htm?id=863-937)
- Interface: TRANSCOM DFE → road weather information_ud → NYSDOT STICC — [road weather information_ud interface](https://www.consystec.com/nj/web/interface.htm?id=718-937)
- Interface: TRANSCOM DFE → road weather information_ud → NYSTA TSOC — [road weather information_ud interface](https://www.consystec.com/nj/web/interface.htm?id=424-937)
- Interface: TRANSCOM DFE → road weather information_ud → New York City Joint TMC — [road weather information_ud interface](https://www.consystec.com/nj/web/interface.htm?id=38-937)
- Interface: TRANSCOM DFE → road weather information_ud → PANYNJ Agency Operations Center — [road weather information_ud interface](https://www.consystec.com/nj/web/interface.htm?id=827-937)
- Interface: TRANSCOM DFE → road weather information_ud → PANYNJ TBT Communications Desk — [road weather information_ud interface](https://www.consystec.com/nj/web/interface.htm?id=105-937)
- Interface: Weather Service Provider Systems → environmental conditions data status → NJDOT Maintenance and Construction Systems — [environmental conditions data status interface](https://www.consystec.com/nj/web/interface.htm?id=154-171)
- Interface: Weather Service Provider Systems → environmental conditions data status → NJTA STMC Operations — [environmental conditions data status interface](https://www.consystec.com/nj/web/interface.htm?id=36-154)
- Interface: Weather Service Provider Systems → qualified environmental conditions data → NJTA STMC Operations — [qualified environmental conditions data interface](https://www.consystec.com/nj/web/interface.htm?id=36-154)

## Applicable Standards (3)

Communication and data standards referenced by the interfaces above.

- **US: NTCIP Environmental Sensors - SNMPv1** — Specifies NTCIP 1201, NTCIP 1204, NTCIP 2301 ([standard](https://www.consystec.com/nj/web/solution.htm?id=62))
- **US: NTCIP Environmental Sensors - Wireless SNMPv3/TLS** — Specifies NTCIP 1201, NTCIP 1204, ISO 15784-2, RFC 6353 ([standard](https://www.consystec.com/nj/web/solution.htm?id=438))
- **US: TMDD - NTCIP Messaging** — Specifies RFC 9293 ([standard](https://www.consystec.com/nj/web/solution.htm?id=142))

## Related Functional Requirements (21 found)

- [Functional Requirements: Roadway Warning](https://www.consystec.com/nj/web/funreq.htm?id=105)
- [Functional Requirements: TMC Roadway Warning](https://www.consystec.com/nj/web/funreq.htm?id=108)
- [Functional Requirements: Transit Vehicle On-Board Information Services](https://www.consystec.com/nj/web/funreq.htm?id=160)
- [Functional Requirements: TIC Interactive Traveler Information](https://www.consystec.com/nj/web/funreq.htm?id=177)
- [Functional Requirements: MCM Winter Maintenance Management](https://www.consystec.com/nj/web/funreq.htm?id=214)
- [Functional Requirements: Emergency Environmental Monitoring](https://www.consystec.com/nj/web/funreq.htm?id=225)
- [Functional Requirements: Vehicle Traveler Information Reception](https://www.consystec.com/nj/web/funreq.htm?id=23)
- [Functional Requirements: Roadway Environmental Monitoring](https://www.consystec.com/nj/web/funreq.htm?id=33)
- [Functional Requirements: MCV Environmental Monitoring](https://www.consystec.com/nj/web/funreq.htm?id=34)
- [Functional Requirements: MCM Environmental Information Collection](https://www.consystec.com/nj/web/funreq.htm?id=35)
- [Functional Requirements: TMC Environmental Monitoring](https://www.consystec.com/nj/web/funreq.htm?id=36)
- [Functional Requirements: MCM Environmental Information Processing](https://www.consystec.com/nj/web/funreq.htm?id=38)
- [Functional Requirements: Transit Center Environmental Monitoring](https://www.consystec.com/nj/web/funreq.htm?id=431)
- [Functional Requirements: TIC Traveler Information Broadcast](https://www.consystec.com/nj/web/funreq.htm?id=55)
- [Functional Requirements: TIC Connected Vehicle Traveler Info Distribution](https://www.consystec.com/nj/web/funreq.htm?id=83)
- [Functional Requirements: MCV Environmental Monitoring](https://www.consystec.com/nj/web/funreq.htm?id=_el374)
- [Functional Requirements: MCM Environmental Information Collection](https://www.consystec.com/nj/web/funreq.htm?id=_el437)
- [Functional Requirements: MCV Environmental Monitoring](https://www.consystec.com/nj/web/funreq.htm?id=_el510)
- [Functional Requirements: TIC Connected Vehicle Traveler Info Distribution](https://www.consystec.com/nj/web/funreq.htm?id=_el876)
- [Functional Requirements: MCM Environmental Information Collection](https://www.consystec.com/nj/web/funreq.htm?id=_el887)
- [Functional Requirements: TIC Connected Vehicle Traveler Info Distribution](https://www.consystec.com/nj/web/funreq.htm?id=_el921)

## Deployment Guidance

When planning a deployment in Weather:

1. **Identify the service packages** that apply to your use case from the list above.
2. **Review the elements** — these are the systems and devices you will need. Check their Status (Existing vs Planned) to understand what is already deployed.
3. **Look up the functional requirements** — these define WHAT each element must do. They map directly to RFP/RFI specification sections.
4. **Check the interfaces** — these define HOW elements communicate. Each interface specifies data flows and applicable standards.
5. **Reference the standards** — for each interface, the architecture specifies which standards (NTCIP, TMDD, SAE, IEEE, etc.) should be used.

For a DOT preparing an RFI/RFP, the functional requirements are your specification backbone. Each requirement can be traced from service package → element → functional requirement → interface → standard.
