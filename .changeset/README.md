This folder contains Changesets configuration for automated changelogs and releases.

Common commands:

- Create a changeset (interactive):
  - `bun run changeset` (answers prompt and adds a changeset file under `.changeset/`)

- Version packages locally (apply the changeset bump to package.json and changelog):
  - `bun run version:changeset`

- Publish via changesets (CI):
  - `bun run publish:changeset`

Notes:
- Make sure to commit the generated changeset files and version changes before creating a release.
- The `Release` workflow (`.github/workflows/release.yml`) runs `version:changeset` to open the version PR and `publish:changeset` to publish to npm once it is merged.
