# Better Items development archive — 2026-12-20

Keep the original item ID/file mapping and visual identity while improving edges, shading and readability. Existing main README records 2,366 icon files, 1,140 unique images and two versions; treat those as published documentation, not a new verification claim.

## Retained research and assets

- Existing default-versus-Better-Items comparison GIF, branding and previews.
- Private Better-Items-Wordmarks.zip, Better-Items-Amulet-Coin.png and Better-Items-Preview.png.
- Use a fresh client item manifest for comparison; preserve originals and source attribution. Do not commit raw client dumps.

## Future test checklist

Compare filenames, count, dimensions and alpha; check duplicate IDs and version separation. Inspect bag, GTL, held item, hotbar, battle bag, gift shop and mobile scaling. Compare original palette and silhouette before/after; verify archive metadata and import. Record the actual candidate and hashes before release. No new icon build or in-game verification performed in this archive pass.

## Branch workflow

- `main`: approved, published code, documentation and releases.
- `develop`: ongoing development, research, testing, and candidate preparation. Publicly visible; not a private branch.
- Use additional branches only for isolated work that requires them. Preserve existing historical branches.
- Never treat a development commit as a release. Record the exact candidate and verification evidence; obtain owner approval before merging or publishing.
- Preserve stable README, release versions and downloads on main. Use project-specific instructions when stricter.
- Keep raw client dumps, ROMs, personal recordings, credentials and unpublished binary candidates out of public commits. The owner retains private build archives. Record filenames, checksums and test status here.

## Test record format

| Field | Record |
|---|---|
| Candidate | Exact version / commit |
| Platform | OS, client revision, UI scale |
| Package | Filename, SHA-256 |
| Changes | Scope and relevant files |
| Static validation | Checks performed, result, limitations |
| Runtime validation | Steps, screenshots or approved evidence, pass/fail |
| Regression | Expected vs actual and affected scope |
| Publication | Pending owner approval / approved exact candidate |

Do not label unrun tests as passed.