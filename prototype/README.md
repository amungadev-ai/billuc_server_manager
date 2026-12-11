# BSM M0 Browser Prototype

A functional, dependency-free HTML/CSS/JavaScript prototype for Billuc Server Manager.

## Run locally

Open `index.html` in a browser, or serve the repository root with any static HTTP server and visit `/prototype/`. The prototype loads the authoritative design system from `../design-system/tokens.css` and `../design-system/bsm.css`.

## Included

- Responsive app shell and navigation
- Overview dashboard with sample server/resource/activity data
- Server list and add-server wizard (validation + simulated enrollment)
- Application list and add-application wizard (Git repository, branch, server, domain)
- Domains and databases screens
- Light/Dark theme toggle
- Drawer dialogs, toasts, empty states and responsive navigation

## Prototype boundary

All records and actions are simulated in browser memory. No server is contacted, no credentials are stored, and no real deployment, DNS, database provisioning, or agent enrollment occurs. This is a UX/workflow prototype, not production infrastructure software.

## M0 design defaults

Bold appearance, Compact density (80), Light theme by default; Dark theme is available from the top bar.
