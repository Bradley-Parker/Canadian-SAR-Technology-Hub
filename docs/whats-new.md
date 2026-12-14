---
title: "What's New"
description: "A chronological log of major updates, new operational resources, and field-tested guides across the Canadian SAR Technology Hub."
---

# What's New & Updates

This log tracks new field-tested guides, workflow revisions, and significant updates across the Canadian SAR Technology Hub.

For minor typo corrections or administrative site fixes, see the [Git Commit History](https://github.com/Bradley-Parker/Canadian-SAR-Technology-Hub/commits/main).

---

### December 2026

???+ note "December 15, 2026 — SAR Hall Security Cameras: Local-First NVR Guide"
    **What Changed:** Added a practical guide under **Team Administration** for SAR halls and volunteer non-profits looking to protect their buildings and gear without paying ongoing cloud camera subscriptions. Covers wired PoE systems, battery backup (UPS), comparing UniFi Protect, Synology Surveillance Station, and Reolink (and why to skip Blue Iris/Frigate for volunteer halls), 30-day continuous recording, off-site event archiving, solid copper Cat5e cabling tips, a ~$1,500–$2,000 CAD sample bill of materials, and curated walkthrough videos from Lawrence Systems and The Hook Up.

    - **Scope:** New operational guide under Team Administration.
    - **Resource:** [:material-arrow-right-circle: SAR Hall Security Cameras: Local-First NVR Guide](resources/team-administration/hall-security-local-nvr.md)
    - **Technical Diff:** [:octicons-git-commit-16: View Commit History](https://github.com/Bradley-Parker/Canadian-SAR-Technology-Hub/commits/main){ .md-button }

???+ note "December 13, 2026 — Offline Desktop Office Suites & Nonprofit Cloud Grants"
    **What Changed:** Added two companion guides under **Team Administration** to help Canadian SAR teams navigate software budgets and offline command post readiness:
    1. **Offline Desktop Office Suites (OnlyOffice & LibreOffice)**: Compares free, local desktop alternatives (OnlyOffice Desktop Editors, LibreOffice, and why to skip Apache OpenOffice) for editing `.docx`, `.xlsx`, and `.pptx` files in command posts with slow or no internet, plus one-time perpetual Microsoft Office licensing via TechSoup Canada.
    2. **Microsoft 365 & Google Workspace Grants for SAR Nonprofits**: Explains Canadian eligibility (CRA-registered charities vs. incorporated non-profit societies), Microsoft's recent grant changes ending free desktop apps, and practical ways to cover offline command laptops.

    - **Scope:** 2 new operational guides under Team Administration.
    - **Resources:**
        - [:material-arrow-right-circle: Offline Desktop Office Suites: OnlyOffice & LibreOffice](resources/team-administration/offline-desktop-office-suites.md)
        - [:material-arrow-right-circle: Microsoft 365 & Google Workspace Grants for SAR Nonprofits](resources/team-administration/nonprofit-cloud-suites.md)
    - **Technical Diff:** [:octicons-git-commit-16: View Commit History](https://github.com/Bradley-Parker/Canadian-SAR-Technology-Hub/commits/main){ .md-button }

### November 2026

???+ note "November 15, 2026 — CalTopo & Garmin Handheld GPS Integration Guide"
    **What Changed:** Added a practical, field-tested integration guide and downloadable operational assets for using CalTopo with Garmin handheld GPS units (GPSMAP 64/65/66 series). Includes a two-page command post management checklist (`.docx` & `.pdf`) for loading search assignments via USB and pulling debrief tracks/waypoints back into CalTopo, alongside a visual field searcher slide guide (`.pptx` & `.pdf`) covering button navigation, boundary display ("navigating in a box"), and contrast colour selection.

    - **Scope:** New operational guide under Mapping & GIS, with 4 downloadable files (`.docx`, `.pptx`, and 2 `.pdf` editions).
    - **Resource:** [:material-arrow-right-circle: CalTopo & Garmin GPS Integration](resources/mapping-gis/caltopo-garmin-gps.md)
    - **Technical Diff:** [:octicons-git-commit-16: View Commit History](https://github.com/Bradley-Parker/Canadian-SAR-Technology-Hub/commits/main){ .md-button }

### October 2026

???+ note "October 24, 2026 — SAR Command Assist (SCA) Privacy & Data Security Best Practices"
    **What Changed:** Added a dedicated operational best practice guide for data security, cloud synchronization, and subject privacy in **SAR Command Assist (SCA)**, combined SOPs from Canadian ground SAR jurisdictions. Emphasizes that SCA Internet Sync is strictly for active task collaboration rather than permanent storage, establishes local IMT hard drive storage protocols, details transmitting master PDF packages to the Police of Jurisdiction (POJ/IC), and walks through using the built-in 'Finish Incident' tool in SCA to permanently scrub subject PII before archiving.

    - **Scope:** New operational guide under Search Management.
    - **Resource:** [:material-arrow-right-circle: SAR Command Assist (SCA) Privacy & Data Security](resources/search-management/sar-command-assist-privacy-best-practices.md)
    - **Technical Diff:** [:octicons-git-commit-16: View Commit History](https://github.com/Bradley-Parker/Canadian-SAR-Technology-Hub/commits/main){ .md-button }

???+ note "October 24, 2026 — CalTopo (SARTopo) Overview"
    **What Changed:** Added a foundational primer on **CalTopo (SARTopo)** for Canadian Ground SAR teams and Search Managers. Clarifies that CalTopo and SARTopo are identical unified systems, highlights key Canadian mapping layers and SAR tools, details offline mobile and local stand-alone server deployment for zero-cell areas, and outlines preferred pricing for all-volunteer SAR societies.

    - **Scope:** New operational overview under Mapping & GIS.
    - **Resource:** [:material-arrow-right-circle: CalTopo (SARTopo) Overview](resources/mapping-gis/caltopo.md)
    - **Technical Diff:** [:octicons-git-commit-16: View Commit History](https://github.com/Bradley-Parker/Canadian-SAR-Technology-Hub/commits/main){ .md-button }

???+ note "October 24, 2026 — CalTopo Privacy & Information Management Best Practices"
    **What Changed:** Added a practical, field-tested best practice guide for managing personal privacy, clue identifiers, and map security settings in CalTopo (SARTopo). Synthesizes operational procedures from Canadian SAR teams and Police of Jurisdiction (POJ) partners, covering cross-border cloud hosting, alphanumeric clue naming, secret vs. private map sharing, and SAR Command Assist (SCA) synchronization considerations.

    - **Scope:** New operational guide under Mapping & GIS.
    - **Resource:** [:material-arrow-right-circle: CalTopo Privacy and Information Management](resources/mapping-gis/caltopo-privacy-best-practices.md)
    - **Technical Diff:** [:octicons-git-commit-16: View Commit History](https://github.com/Bradley-Parker/Canadian-SAR-Technology-Hub/commits/main){ .md-button }

???+ note "October 20, 2026 — Command Post Networking & GL.iNet Router Guides"
    **What Changed:** Added a comprehensive field networking suite under **Communications**, consisting of:
    1. **Command Post Networking & Internet Guide**: Core architecture for $0/month offline LANs, shared printing, outside uplinks (firehall Wi-Fi, cell tethering, Starlink satellite), field data budgeting (10 GB/day benchmarks, Windows Metered Connection), and Canadian cost-recovery rules.
    2. **GL.iNet Travel Routers for Command Posts**: Hardware guide for low-cost portable routers, setting up permanent CP-WiFi, firehall repeater mode, and USB phone tethering.

    - **Scope:** 2 new operational resource guides under Communications.
    - **Resources:**
        - [:material-arrow-right-circle: Command Post Networking & Internet Guide](resources/communications/icp-networking-guide.md)
        - [:material-arrow-right-circle: GL.iNet Travel Routers for Command Posts](resources/communications/gl-inet-travel-routers.md)
    - **Technical Diff:** [:octicons-git-commit-16: View Commit History](https://github.com/Bradley-Parker/Canadian-SAR-Technology-Hub/commits/main){ .md-button }
???+ note "October 24, 2026 — Avenza Maps Overview"
    **What Changed:** Added a new resource page for Avenza Maps, an offline mapping app familiar to many agencies, providing downloadable maps and custom imports.
    
    - **Scope:** New operational overview under Mapping & GIS.
    - **Resource:** [:material-arrow-right-circle: Avenza Maps Overview](resources/mapping-gis/avenza.md)
    - **Technical Diff:** [:octicons-git-commit-16: View Commit History](https://github.com/Bradley-Parker/Canadian-SAR-Technology-Hub/commits/main){ .md-button }

???+ note "October 20, 2026 — SAR Command Assist"
    **What Changed:** Added a new resource guide for **SAR Command Assist (SAR Assist)** — a free Windows application that automates the full ICS paperwork stack during a live SAR task. Covers ICS forms, reflex tasking, IAP generation, remote Internet Sync collaboration, D4H member import, communications logging, and the My SAR Assist mobile barcode sign-in companion app.

    - **Scope:** New resource page under Search Management.
    - **Resource:** [:material-arrow-right-circle: SAR Command Assist — ICS Paperwork Made Faster](resources/search-management/sar-command-assist.md)
    - **Technical Diff:** [:octicons-git-commit-16: View Commit History](https://github.com/Bradley-Parker/Canadian-SAR-Technology-Hub/commits/main){ .md-button }

???+ note "October 19, 2026 — SAR Duty: D4H Administration Tool"
    **What Changed:** Added a new **Team Administration** resource category and a guide to SAR Duty — a free, open-source tool built by a BC SAR volunteer that automates tax credit letters (SRVTC), digital member ID cards, door attendance, and mileage tracking for teams using D4H.

    - **Scope:** New category (`Team Administration`) and new resource page for SAR Duty.
    - **Resource:** [:material-arrow-right-circle: SAR Duty — D4H Administration Tool](resources/team-administration/sar-duty.md)
    - **Technical Diff:** [:octicons-git-commit-16: View Commit History](https://github.com/Bradley-Parker/Canadian-SAR-Technology-Hub/commits/main){ .md-button }

???+ note "October 19, 2026 — CalTopo SAR Incident Map Template & Folder Standard"
    **What Changed:** Added standardized CalTopo (SARTopo) incident map template and folder hierarchy guidelines, downloadable Clean and Guided GeoJSON template assets, and deployment SOPs aligned with SAR Command Assist and BCSARA best practices.

    - **Scope:** New operational guide under Mapping & GIS, along with two independent downloadable GeoJSON assets (`caltopo-sar-template-clean.geojson` and `caltopo-sar-template-guided.geojson`).
    - **Resource:** [:material-arrow-right-circle: CalTopo Incident Map Template](resources/mapping-gis/caltopo-sar-incident-template.md)
    - **Technical Diff:** [:octicons-git-commit-16: View Commit History](https://github.com/Bradley-Parker/Canadian-SAR-Technology-Hub/commits/main){ .md-button }

???+ note "October 18, 2026 — Hub Launch & Foundational Guidelines"
    **What Changed:** Initial release of the Canadian SAR Technology Hub structure, editorial standards, taxonomy standards, and operational category directories.

    - **Scope:** Complete directory framework (Mapping & GIS, Communications, Search Management, Field Hardware, Training & Standards, Medical & Evacuation).
    - **Resource:** [:material-arrow-right-circle: Community Contribution Guide](contributing/index.md)
    - **Technical Diff:** [:octicons-git-commit-16: Initial Commit](https://github.com/Bradley-Parker/Canadian-SAR-Technology-Hub/commits/main){ .md-button }

---

!!! tip "Contributing an Update"
    Are you submitting a new resource or a major revision? Remember to add a 1-2 line summary here in `docs/whats-new.md` as part of your Pull Request. See the [Contribution Guide](contributing/index.md) for details.
