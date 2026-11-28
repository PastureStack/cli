# CLI 0.6.21

This security maintenance release preserves CLI commands, configuration aliases,
API-key permissions, schema handling and Compose delegation.

- The CLI uses Go 1.27.4. The official Docker CLI builder input is 29.10.1,
  retaining its verified upstream compiler identity.
- Installed Ubuntu packages receive signed same-series official fixes, including
  the package manager, Linux user-space headers, Expat and Kerberos. Frozen
  bootstrap inputs and unrelated packages remain unchanged.
- Race tests, reproducible archives, source and shipped-binary SBOMs, raw scans,
  reviewed builder/runtime applicability and exact vendor no-fix records remain
  required. Available fixes, secrets and unregistered findings block release.
  Tracking an officially unfixed Low/Medium issue is not a not-affected claim.

Publication verifies the successful protected main producer, archive checksums,
immutable release assets and anonymous byte readback. Server-compatible numeric
archive names and upstream licenses are preserved. Publication does not establish
Server deployment or whole-matrix acceptance; previous assets are not overwritten.
