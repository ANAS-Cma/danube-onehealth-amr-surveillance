# Danube Basin One Health AMR Surveillance Prototype
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24629615.svg)](https://doi.org/10.5281/zenodo.24629615)
A multi-species computational prototype modeling cross-border Antimicrobial Resistance (AMR) surveillance, federated data privacy, One Health governance routing, and automated regulatory interventions across the Danube River Basin.

## Project Context & Data Note
* **Scope:** Built to translate a transnational One Health AMR surveillance and action framework into an executable Python pipeline.
* **Data Note:** This notebook runs on a **structured conceptual simulation dataset** representing priority One Health pathogens (*E. coli*, *K. pneumoniae*, *P. aeruginosa*, *Salmonella*) and resistance genes (*blaCTX-M*, *blaNDM*, *blaKPC*, *mcr-1*, *sul1*) across Clinical, Livestock, and River sectors.

## All 5 Tasks Implemented in Python
1. **Cross-Sector & Cross-Border Gene Tracking (Task 1):** Maps mobile resistance determinants (*sul1*, *blaCTX-M*, *blaNDM*, *mcr-1*) linking human clinical, agricultural/livestock, and riverine compartments.
2. **Basin-Wide Hotspot Detection (Task 2):** Automatically flags downstream sampling sites exceeding `>2x` the clean upper-river baseline load (e.g., below Vienna, Bratislava, Budapest, and Belgrade).
3. **Federated Data Privacy Engine (Task 3):** Strips patient and farm identifiers prior to basin-hub aggregation and redacts sub-basin counts `< 5` to protect privacy and national interests.
4. **One Health Governance & Stakeholder Routing (Task 4):** Routes sector-specific alerts to Human Health (ECDC/Hospitals), Veterinary (FAO/WOAH), and Environmental (Water Utilities) authorities under a central **ICPDR-hosted Steering Committee**.
5. **Automated Regulatory Action Alerts (Task 5):** Flags high-load hotspots for priority intervention aligned with **EU Urban Wastewater Treatment Directive (EU) 2024/3019** (`>=100,000 p.e.` AMR monitoring and quaternary treatment).
