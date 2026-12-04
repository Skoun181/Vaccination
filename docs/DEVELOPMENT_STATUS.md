# Development status

This branch imports PetDiary v0.0.7 and introduces a human profile type using the existing SQLite profile/record relationships (internal legacy table names remain for compatibility). No live data or secrets were copied. The existing animal workflow should be regression-tested.

Before a stable release:
- Run full automated tests, Docker build, UI and backup/restore checks.
- Verify authentik with a real test provider and HA with a test token.
- Define jurisdiction and licence for a complete human medicines/vaccine catalogue; import official data, preserve source/date and provide periodic updates. Do not claim global or 100% completeness.
- Review human health-data access, backups, audit/retention, profile permissions and HA data exposure.
- Protect stable with pull-request-only rules and require the owner's approval before promotion.
- Configure dedicated Vaccination image publishing only after approval.

No production release or registry publishing is enabled.
