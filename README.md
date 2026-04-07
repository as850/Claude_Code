# Validyn — EPR Packaging Compliance Reporter

Validyn automates Extended Producer Responsibility (EPR) packaging compliance reporting for manufacturers across six US states (California, Colorado, Oregon, Maine, Minnesota, Maryland). The tool takes two CSV uploads (sales + packaging data), calculates material weights by state, and generates PDF reports mirroring each state's CAA Producer Portal data structure.

## Prototype

Open `validyn-mvp-prototype.html` in any browser. No build step or server required.

The prototype includes two demo roles:
- **Consultant (Elliot)** — full workflow: upload CSVs, map columns, review SKU matching, review calculations, view analysis, download reports
- **Client (Dana)** — read-only: review calculations, view analysis, download reports

## Documentation

- [Product Requirements Document](docs/Validyn-MVP-PRD.md)
- [Sprint 1 Plan](docs/Validyn-MVP-Sprint1-Plan.md)
