# PROJ-001: tracking (fork)

Requirement: track feature development with GitHub Issues and Linear.

How this fork does it: work items are GitHub Issues in the fork repositories (`barkleesanders/Astroship-Apple-Apps` and `barkleesanders/Astroship-Product-Requirements-Document`), one issue per requirement ID or per decision (title starts with the ID, for example "SOFT-013 footprints"). Linear is the upstream owner's tool; this fork does not have access to it and mirrors nothing there. A pull request names the IDs it closes, and `docs/PRD-GAP-MAP.md` in the app repo is the status view.
