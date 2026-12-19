# Checks

## Containment authority not named

Key `decision_authority_named`, severity critical, weight 20. Waiting for approval lets ransomware spread. Fix: Name who can order isolation, day and night.

## Isolation options not mapped

Key `isolation_options_mapped`, severity critical, weight 18. Unknown network paths make containment guesswork. Fix: Map host, account and segment isolation options.

## Evidence not preserved before containment

Key `evidence_preserved_first`, severity high, weight 14. Powering off destroys memory evidence. Fix: Capture volatile evidence before shutdown where safe.

## Business impact not weighed

Key `business_impact_weighed`, severity high, weight 12. Blind shutdown can cost more than the incident. Fix: Pre-agree impact thresholds per critical service.

## Identity containment not ready

Key `identity_containment_ready`, severity high, weight 12. Hosts isolated but tokens still work. Fix: Prepare token revocation and account disable runbooks.

## Rollback not planned

Key `rollback_planned`, severity medium, weight 10. Containment without rollback becomes an outage. Fix: Plan staged rollback and validation checks.

## Containment comms not linked

Key `communications_linked`, severity medium, weight 8. Teams learn of isolation from user complaints. Fix: Link containment steps to comms templates.

## Containment decisions never drilled

Key `decisions_drilled`, severity low, weight 6. Tabletop gaps surface during real incidents. Fix: Drill containment decisions with tabletop cases.
