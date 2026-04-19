# KelpStake
> Seaweed is a billion dollar industry and it is still running on spreadsheets

KelpStake is the operational backbone for commercial seaweed and kelp farming — handling permits, biomass yield tracking, and harvest scheduling in one place. It pulls in tidal data, water temperature logs, and regulatory deadlines so operators stop drowning in paperwork and start running actual businesses. This is the software the aquaculture industry has needed for twenty years and nobody bothered to build.

## Features
- Permit lifecycle management with automated regulatory submission tracking across federal and state jurisdictions
- Biomass yield forecasting engine calibrated against 14 distinct kelp and macroalgae species profiles
- Real-time tidal and water temperature integration that surfaces harvest windows before they close
- Harvest scheduling with conflict detection across lease zones, crew availability, and equipment capacity
- Audit-ready compliance exports that don't require a lawyer to read

## Supported Integrations
NOAA Tides & Currents API, Salesforce, MyShipTracking, Stripe, FarmForce, AquaBase Pro, DocuSign, TidalSync, HarvestOps Cloud, QuickBooks Online, CDFW eLicense Portal, WaterLedger

## Architecture
KelpStake is built on a microservices architecture where each domain — permitting, yield, scheduling, telemetry — owns its own service boundary and deploys independently. The core operational data lives in MongoDB, which handles the nested regulatory document structures and variable biomass schema without fighting me on every migration. Session state and real-time tidal cache layers run on Redis, which has proven reliable enough that I stopped worrying about it entirely. The whole thing runs containerized on a single beefy VPS and has not gone down once in eleven months of production use.

## Status
> 🟢 Production. Actively maintained.

## License
Proprietary. All rights reserved.