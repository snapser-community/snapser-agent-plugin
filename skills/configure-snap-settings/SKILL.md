---
name: configure-snap-settings
description: Configure snap settings on a live Snapend programmatically using the bundled Snapser Admin SDK
---

# Skill: Configure Snap Settings (Admin SDK)

> **Before you start:** read `${CLAUDE_PLUGIN_ROOT}/skills/core-rules.md` if you have
> not read it in this session. It holds the prerequisite check and the rules that
> apply to every Snapser workflow.
>
> All `skills/` and `data/` paths in this file start at the plugin root,
> `${CLAUDE_PLUGIN_ROOT}`. If that value is not an absolute path, the plugin root is
> the folder two levels above this file.

The Admin SDK is the primary way to read and change snap settings — auth connectors,
leaderboards, storage keys, profiles, statistics, trackables, inventory, and more — on a
**live Snapend**. It replaces hand-editing manifest JSON: every operation is a typed,
runtime-validated method call, so there is no settings-block surgery and no
version-matching foot-guns.

The Python Admin SDK is **bundled with this plugin** at `data/admin-sdk/sdk-python`
(relative to the plugin root — two levels up from this skill file). No download is
needed. It is generated against the snap versions recorded in `data/admin-sdk/VERSION.md`.

## Trigger Phrases
- "enable anonymous login" / "add Google login" / "configure auth"
- "create a leaderboard" / "add a storage key" / "define profile attributes"
- "change snap settings" / "configure the <snap> snap"
- Any workflow step that says "delegate to configure-snap-settings"

## MANDATORY FIRST STEP — read the cheat sheet

Before writing ANY settings script, read
`skills/configure-snap-settings/config-cheatsheet.md`. It contains hard-won,
integration-tested gotchas — correct base URL, method naming, enum values,
PUT-vs-PATCH semantics, int64-as-string wire format, eventual-consistency polling,
and per-snap landmines. Skipping it is the main cause of first-attempt failures.

## The model

1. Settings changes are applied to the **live Snapend** via the bundled Python SDK.
   Do not download other SDK formats; Python is guaranteed present (snapctl requires it)
   and the SDK is pydantic v2 — every method is `@validate_call`-decorated, so wrong
   field names, types, or values fail locally before any HTTP request is sent.
2. **Optimistic-first:** do not pre-check snap versions or `has_admin` flags. Attempt
   the call with the bundled SDK; handle version mismatches only if the server rejects
   the call (see Error handling).
3. After **every** settings mutation, download the Snapend manifest to the **project
   root**. The manifest is the canonical, version-controllable record of the backend.
4. Setting values still need to make sense — the meaning of a setting is documented per
   snap in `data/docs/infra/snaps/<snap-name>/`, and the cheat sheet covers the
   practical constraints.

## Full Workflow

### Phase 1 — One-time environment setup (per project)

Create a venv **in the user's project** (never inside the plugin directory — it may be
a read-only cache) and install the bundled SDK from the plugin path:

```bash
python3 -m venv ./.snapser/venv
./.snapser/venv/bin/pip install --quiet <plugin-root>/data/admin-sdk/sdk-python
```

`<plugin-root>` is this plugin's directory on disk (the folder containing this
skill's `skills/` and `data/` directories). Recommend adding `.snapser/` to the
project's `.gitignore`.

### Phase 2 — Find the method and model

Read `snapser/api/<snap>_service_api.py` in the bundled SDK to find the method you
need. Methods are named `<snap>_<action>` — e.g. `auth_enable_anon_login`,
`leaderboards_create_leaderboard`, `storage_add_keys`. (There is NO `admin` infix in
method names.) Each call has the shape `<snap>_<action>(api_key, cluster_id, body=...)`:

- `api_key` — sent as an `Api-Key` header
- `cluster_id` — the **Snapend id** (the SDK is not tied to a Snapend; you pass it per call)
- `body` — a pydantic request model from `snapser/models/` where applicable; the
  environment scope (`dev`, `stage`, or `prod`) is usually a field on the body model

**Base URL resolution — always ask snapctl:**

Run `snapctl -q whoami` (add `--profile <name>` if snapctl uses a profile). It prints
one line of JSON on stdout. `data.base_url` is the portal endpoint that snapctl itself
uses for this API key. The host for the SDK is `{base_url}/v1/snapser-api/clusters`.

- snapctl picks `base_url` from the `PORTAL_ENDPOINT` of the profile (enterprise and
  private deployments), or else from the environment of the API key. The URL already
  ends with the portal segment (for example `/snapser`), which the server needs.
- Do not hardcode a gateway, and do not rely on the SDK's baked-in default. The default
  is correct for production keys only. A key for another environment then reaches the
  wrong gateway, and every call fails.
- `whoami` masks the key in its output, so the call is safe to run.

The example script below implements this resolution.

### Phase 3 — Write and run the script

Read the API key at runtime **exactly the way snapctl does**, so the script uses the same
key snapctl just used:

1. the `SNAPSER_API_KEY` environment variable, if set;
2. otherwise the config file — `SNAPSER_CONFIG_PATH` if set, else `~/.snapser/config`
   (`%USERPROFILE%\.snapser\config` on Windows) — **from the `[default]` section**, or from
   `[profile <name>]` only if snapctl was run with `--profile <name>`.

**Never take the first key in the file.** The file can hold several profiles (other
accounts, other environments); a key from the wrong one is rejected and nothing changes.
Read it with `configparser`, by section — never with a regex over the whole file.
Pass the same profile to `snapctl -q whoami`, so the key and the host agree.

**Never hardcode the key in the script, and never echo or print it.**

Example — enable anonymous login on a dev Snapend:

```python
# ./.snapser/configure.py
import configparser
import json
import os
import subprocess
import sys
from pathlib import Path

from snapser import ApiClient, Configuration
from snapser.api.auth_service_api import AuthServiceApi
from snapser.models.auth_enable_anon_login_request import AuthEnableAnonLoginRequest

# Key, resolved the way snapctl resolves it:
# SNAPSER_API_KEY env var, else the [default] section of the config file
# (SNAPSER_CONFIG_PATH, else ~/.snapser/config). Set PROFILE only if snapctl used --profile.
PROFILE = None
section = "default" if PROFILE in (None, "", "default") else f"profile {PROFILE}"
config_path = Path(os.environ.get("SNAPSER_CONFIG_PATH") or Path.home() / ".snapser" / "config")
cfg = configparser.ConfigParser()
cfg.read(config_path, encoding="utf-8-sig")
api_key = os.environ.get("SNAPSER_API_KEY") or cfg.get(section, "SNAPSER_API_KEY", fallback=None, raw=True)
if not api_key:
    sys.exit(f"No SNAPSER_API_KEY in [{section}] of {config_path} — run `snapctl login`.")

# Base URL: ask snapctl, so the script uses the same portal endpoint as snapctl
whoami_cmd = ["snapctl", "-q", "whoami"] + (["--profile", PROFILE] if section != "default" else [])
whoami = subprocess.run(whoami_cmd, capture_output=True, text=True, check=True)
base_url = json.loads(whoami.stdout)["data"]["base_url"]
config = Configuration(host=f"{base_url.rstrip('/')}/v1/snapser-api/clusters")

snapend_id = sys.argv[1]  # pass the Snapend id on the CLI

auth = AuthServiceApi(ApiClient(config))
auth.auth_enable_anon_login(
    api_key=api_key,
    cluster_id=snapend_id,
    body=AuthEnableAnonLoginRequest(environment="dev"),
)
print("anonymous login enabled")
```

Run it:

```bash
./.snapser/venv/bin/python ./.snapser/configure.py $snapendId
```

Prefer `get`/`list` methods first (e.g. `auth_get_settings`) to read current state
before mutating, and re-read after mutating to confirm the change landed — remembering
the cheat sheet's note that deletes can be eventually consistent (poll briefly before
asserting). If a call raises a pydantic `ValidationError`, the request never left the
machine — fix the field/type named in the error and re-run.

### Phase 4 — MANDATORY: download the manifest to the project root

After every settings mutation (one download after a batch of related changes is fine):

```bash
snapctl snapend download --snapend-id $snapendId --category snapend-manifest --format json --out-path .
```

The manifest at the project root is the canonical record of the backend. Skipping this
step leaves the local manifest stale — and applying a stale manifest later will fail.

## Error handling

Work through these in order:

1. **pydantic ValidationError** — local input mistake; the request was never sent. Fix
   the field or type named in the error. Check the cheat sheet for the field's
   constraints (enums, required-on-PUT, `*_64` variants).
2. **404 "no Route matched"** — almost always a host that does not come from
   `snapctl -q whoami`, or that has lost the portal segment (for example `/snapser`).
   Get the host from `whoami` again (Phase 2), then retry.
3. **Other 404s / 400s with unknown-field or unknown-route flavor** — likely a snap
   version mismatch. The bundled SDK targets the snap versions in
   `data/admin-sdk/VERSION.md`. Check what's deployed:
   `snapctl snaps enumerate` + the Snapend's manifest `service_definitions[]`.
   - If deployed snaps are **older** than the SDK's target version → tell the user
     their snaps predate the current settings API and offer to upgrade:
     `skills/update-backend/SKILL.md` (`snapctl snapend-manifest upgrade` +
     `snapctl snapend apply --blocking`). Then retry the settings call.
   - If the user cannot or will not upgrade (deliberately pinned versions) → last
     resort: download an SDK matched to their deployed versions with
     `snapctl admin-sdk download --format python --snaps <name:vX.Y.Z,...> --out-path ./.snapser/`
     (only versions with `has_admin=true` are accepted; `v` prefix required), install
     it into the venv in place of the bundled SDK, and retry.
   - If the snap version has no admin support at all → direct the user to that snap's
     Config tool in the web portal (`data/docs/infra/snaps/<snap-name>/config-tools/`).
4. **HTTP 401/403** — the API key is invalid or lacks scope. Run `snapctl login`
   (it self-heals expired keys), then retry.
5. **HTTP 409** — duplicate resource name ("already exists"); read-modify or rename.
6. **502 / 5xx** — server-side; retry once, then report to the user. Do NOT retry
   repeatedly with payload variations (see the cheat sheet's import_catalog warning).

## Notes
- Batch related changes in one script run, then download the manifest once.
- The environment values inside settings calls are `dev`, `stage`, `prod` — lowercase,
  distinct from the Snapend environment names (DEVELOPMENT/STAGING/PRODUCTION).
- In Guide Mode, show the user the script and commands instead of running them.
