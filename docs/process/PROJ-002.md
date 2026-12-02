# PROJ-002: hardware purchasing (fork)

Requirement: hardware purchases have a lead time under 7 days and two-day or faster shipping.

How this fork does it: no hardware is purchased by the fork. The only hardware-dependent work is measuring power and heat on a physical iPhone (ELEC-001, ELEC-002, ELEC-006); whoever owns a target device runs Xcode Instruments Energy Log and exports the app's `EnergyLog` CSV (app repo `Services/EnergyLog.swift`). If a purchase is needed, the order is placed only with a seller offering two-day shipping and in stock, and the lead time is written on the issue.
