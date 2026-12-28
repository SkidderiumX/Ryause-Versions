# Ryause Versions

Payload manifests and release jars for the [Ryause Launcher](https://github.com/SkidderiumX/Ryause-Launcher).

The Java launcher reads one manifest per channel from the raw URLs below. Each manifest points at a
GitHub Release asset holding the client (Forge mod) jar for Minecraft 1.8.9.

The Rust GPUI launcher does not read these manifests: it lists this repo's GitHub releases via the
API (`release-<id>` / `beta-<id>` tags, first `.jar` asset + its `sha256:` digest). Keep both in
sync — every published build needs its release/tag **and** a manifest entry with the same id and
SHA-256 (steps below).

- Release: `https://raw.githubusercontent.com/SkidderiumX/Ryause-Versions/main/release.json`
- Beta: `https://raw.githubusercontent.com/SkidderiumX/Ryause-Versions/main/beta.json`

## Manifest format

```json
{
  "schema": 1,
  "channel": "release | beta",
  "updated": "YYYY-MM-DD",
  "latest": { "id": "...", "name": "...", "jar": "https://...", "sha256": "...", "mc": "1.8.9", "forge": "1.8.9-11.15.1.2318", "notes": "..." },
  "versions": [ { "...same entry shape..." } ]
}
```

| Field | Meaning |
| --- | --- |
| `id` | Build id (the `MMddyy+N` from the client build). Becomes the local folder name under `versions/<channel>/<id>/`. |
| `jar` | Direct download URL of the Forge mod jar. |
| `sha256` | Lowercase SHA-256 of the jar; the launcher verifies after download. Empty string skips the check. |
| `mc` / `forge` | Target Minecraft and Forge versions. |

## Publishing a new build

1. Build the client (`Build.bat` for release, `buildBeta` for beta) in the OpenB4 checkout.
2. Create a GitHub release in this repo and upload the jar:
   `gh release create release-<id> <jar> --title "..." --notes "..."`
   (beta: tag `beta-<id>`).
3. Update the manifest: set `latest` (and prepend to `versions`) with the release asset URL
   (`https://github.com/SkidderiumX/Ryause-Versions/releases/download/<tag>/<asset>`, URL-encode `+` as `%2B`)
   and the jar's SHA-256 (`Get-FileHash <jar> -Algorithm SHA256`).
4. Bump `updated`, commit, push. The launcher picks it up within its manifest cache TTL (5 minutes).
