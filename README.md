# OpenCreator plugin catalog

The catalog `oc-plugin` uses to list and install plugins. It replaces the old
`catalog.json` in `opencreator-fs`; that file is kept there as the bundled
offline fallback.

Each plugin has its own folder, named after its plugin id, with an
`opencreator-plugin.json` manifest inside. Official and unofficial plugins are
kept in separate folders:

```text
official/
  hello/
    opencreator-plugin.json
unofficial/
  script-runner/
    opencreator-plugin.json
```

- `official/`: made or checked by the OpenCreator team.
- `unofficial/`: listed so they are easy to find. Nobody from OpenCreator has
  reviewed them.

The folder name must match the manifest's `id`. The folder decides whether a
plugin is official, so manifests do not set `official`.

## Manifest

The catalog manifest has these keys:

| Key | Required | What it is |
| --- | --- | --- |
| `id` | yes | Plugin id, matching the folder name and the plugin's own manifest |
| `name` | yes | Name shown by `oc-plugin search` and the marketplace |
| `author` | no | Who made the plugin |
| `description` | no | One line on what it does |
| `url` | yes | Git URL `oc-plugin install` clones |
| `requires` | no | `models`, `modes` and/or `memory_mb`, as in the plugin manifest |
| `install_on` | no | `"printer"` for a plugin that runs on the printer's own board, also when it's tunneled. `oc-plugin` on the SBC then refuses it and says where to install it |
| `note` | no | Anything to know before or after installing |
| `ref` | no | Branch, tag or commit to install by default |

This manifest is the catalog entry. The plugin repository has its own
`opencreator-plugin.json` with the same name, which lists the plugin's files
and version. Both are needed.

## Adding a plugin

Open a pull request adding `official/<id>/opencreator-plugin.json` or
`unofficial/<id>/opencreator-plugin.json`. `oc-plugin` reads the folders
directly, so no other file needs updating.
