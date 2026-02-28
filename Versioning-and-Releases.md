## Versioning and Releases

### Semantic versioning

The project uses **semantic versioning** with tags of the form:

- `vMAJOR.MINOR.PATCH` (for example, `v1.0.0`, `v3.0.1`)

Guidelines:

- **MAJOR** – Backward-incompatible changes (database schema changes, large refactors, breaking API changes).
- **MINOR** – Backward-compatible feature additions (new modules, dashboards, reports, or discount strategies).
- **PATCH** – Backward-compatible bug fixes and small improvements (validation tweaks, UI fixes, documentation, tests).

### Current versions

- `v1.0.0` – Initial stable release of core reservation, room, guest, billing, and discount features.
- `v2.0.0` – Major update introducing Strategy/Observer patterns, dashboards, and UI theme updates.
- `v3.0.0` – Major update with dashboard KPIs, validation and error handling hardening.
- `v3.0.4` – Patch release adding README, MIT license, and documentation improvements.

See `Docs/RELEASE_NOTES.md` for more detailed notes on each release.

### Workflow for new releases

1. Implement features or fixes on the appropriate branch.
2. Ensure **all tests pass** and coverage thresholds are met:

   ```bash
   mvn clean test
   ```

3. Determine the next semantic version based on the scope of change.
4. Create a git tag:

   ```bash
   git tag vX.Y.Z
   git push origin vX.Y.Z
   ```

5. Optionally create a **GitHub Release** using the tag and summarize changes using `Docs/RELEASE_NOTES.md`.

