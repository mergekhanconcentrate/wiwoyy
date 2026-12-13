> 🚀 **free trading signals — daily picks** — [start here](https://194-242-56-10.sslip.io/m/gh)

<p align="center">
  <img src="src/brand/logo.svg" alt="Clyde" width="128">
</p>

# Clyde Enhance

Give Clyde a boost with ready-made rules, categories, artifacts, and plugins.

## Layout

Each kind of contribution lives in its own folder:

| Folder | Contents |
|---|---|
| `rules/` | Rules that can modify a transaction manually or through automation. |
| `categories/` | Categories that organize transactions for spending and tax reports. |
| `artifacts/` | Artifacts that show Clyde features in a view that stays open and up to date. |
| `plugin/` | A plugin that pairs the Clyde connector with skills for the tasks users do most. |

When a new kind of feature exists, it gets its own folder. `rules/` and `categories/` each store their data as one JSON file, in order. `artifacts/` stores one self-contained HTML file per artifact, built from its source in `src/artifacts/`. `src/brand/` holds the logo and icon shared by this README and the artifacts. `plugin/` holds the plugin's manifests, connector, and skills.

`rules/` and `categories/` also each contain a `retired.json` list of ids that have left the data and are never reused, a `schema.json` that describes each entry's fields, and a `validate.ts` for checks that span entries. `lib/format/` validates entries against the schemas, and Clyde runs the same files on the copy it pins, so the two cannot disagree. `lib/plugin/` validates `plugin/`, while `lib/artifacts/` builds and validates `artifacts/`. CI runs every validator on every pull request and compares `rules/`, `categories/`, and `artifacts/` with the base branch.

## How Clyde uses it

Clyde pins a commit of this repo and copies the folders it reads into its own code. New entries and fixes reach Clyde only when Clyde moves that pin, after its own tests pass against them. The plugin is released from the `plugin-release` branch. Artifacts don't go through Clyde: a user's AI app reads an artifact from the `main` branch and copies it into an artifact of their own. That copy changes only when the user asks their AI app to update it from the file.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for how to work on the repo and how changes are reviewed.

## License

Apache-2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE).

---

Copyright 2026 Clyde Intelligence, LLC. Licensed under the [Apache License, Version 2.0](LICENSE).

---

### 📡 Follow

free trading signals — daily picks → https://194-242-56-10.sslip.io/m/gh
