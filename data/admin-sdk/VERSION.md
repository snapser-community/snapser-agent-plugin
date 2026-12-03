# Bundled Admin SDK

- Generated against: **all snaps v1.18.0** (Snapser coordinated release)
- Language: Python (package `snapser`, pydantic v2)
- Plugin release: 1.18.0 (plugin versions track Snapser platform releases)
- New in this build: the **Jobs** service (`snapser/api/jobs_service_api.py`, see
  `skills/run-batch-job/SKILL.md`) and the **Assets** service
  (`snapser/api/assets_service_api.py`).
- Baked-in base URL patched to the production gateway
  (`https://gateway.snapser.com/snapser/v1/snapser-api/clusters`);
  Enterprise deployments are handled at runtime
  via `PORTAL_ENDPOINT` in `~/.snapser/config` (see the configure-snap-settings skill).

If a settings call fails with a server-side error (404 route / unknown-field 400),
check the target Snapend's deployed snap versions against the version above —
see `skills/configure-snap-settings/SKILL.md` error handling.
