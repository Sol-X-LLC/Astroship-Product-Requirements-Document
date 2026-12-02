# Decisions, revision G (2026-12-01)

Barklee authorized completing every ambiguous or undefined item with a conservative, standards-idiomatic, reversible decision.
Each decision is also written into the requirement text in README.md (look for "Resolved (fork, 2026-12-01)"). The app repo's
`docs/DECISIONS.md` has the implementation detail (D-numbers match).

| # | Requirement | Decision | Alternative rejected | How to reverse |
|---|---|---|---|---|
| D-01 | SOFT-013 | Footprints I, T, X, Y as defined in SOFT-013; length 2-3 straight, 4 I or T, 5 I, X, T or Y; any rotation or reflection; manual placement allowed | adding bent L / V shapes (not named in the PRD) | edit the SOFT-013 note |
| D-02 | SOFT-003, INTE-012 | Hash commitment of the fleet before the first shot; only the grid owner answers; reveal and verify at the end; smaller Game Center id fires first | trusting the peer; a server referee (SOFT-017 forbids it in v2026.x) | replace the protocol and bump its version |
| D-03 | SOFT-009 | Level 0 DumbScan; 1-10 CrissCross with 4% x (10 - level) random mistakes | restricting modes by level | edit the SOFT-009 note |
| D-04 | INTE-004 | Spoken and announced coordinates count from 1; storage stays 0-based | 0-based speech | edit the INTE-004 note |
| D-05 | SOFT-019 | Unlock at the first solo victory, permanent | per win, or after N wins | edit the SOFT-019 note |
| D-06 | ELEC-004, INTE-008 | No fold API exists: adaptive layout keyed to window geometry and size class | private hinge APIs | edit INTE-008 |
| D-07 | SOFT-014, CERT-001, SYSA-001 | SOFT-014 and CERT-001 intentionally vacant (reasons stated in README); SYSA-001's three requirements are the ones it lists, with criteria in the app repo | inventing a certification | write a real requirement under the same number |
| D-18 | dates, prices, platforms, marketing | One canonical list in README section 2 and MECH-001; Kickstarter promises moved to MARKETING-CLAIMS.md | keeping conflicting values | edit section 2 |

## Changelog: superseded values

| Superseded | Where it appeared | Now |
|---|---|---|
| App Store April 2027 | ATP ad read | Mar 5, 2027 |
| App Store May 2027 | Kickstarter script | Mar 5, 2027 |
| "TestFlight ends in February" / "ends the same time as Kickstarter" | ad read / script | TestFlight v2026.0 Dec 12, 2026; public release Mar 5, 2027 |
| "no subscriptions" | blog Day24 | $8 per year from Jan 2028 (README) |
| "$0 from the App Store" | ad read | $0 with a $4.69 Pro upgrade (README) |
| iPhone 17 / Apple TV as a stretch goal; platform lists in REGU-001 and the architecture document | script, REGU-001 | MECH-001 |
