# Plugin Manifest Specification v1

Tribu uses manifest files to describe modules, themes, and language packs. Today these manifests are mainly metadata and contributor guidance. They are not yet a full dynamic plugin marketplace.

## Current state

Currently implemented:

- theme manifests in `frontend/themes/*.plugin.manifest.json`
- selected backend module manifests in `backend/app/modules/*.plugin.manifest.json`
- language and module metadata patterns used by the frontend and docs

Not implemented as a stable public extension runtime yet:

- installing arbitrary third-party plugins at runtime
- a public plugin registry
- automatic marketplace distribution
- hot-loading backend routers from external packages

Use this page to understand the metadata shape and future extension direction.

## File convention

A plugin directory can contain `plugin.manifest.json` or a co-located `<name>.plugin.manifest.json` file.

Examples in the current repo include:

- `frontend/themes/light.plugin.manifest.json`
- `frontend/themes/dark.plugin.manifest.json`
- `frontend/themes/midnight-glass.plugin.manifest.json`
- `backend/app/modules/calendar.plugin.manifest.json`
- `backend/app/modules/contacts.plugin.manifest.json`
- `backend/app/modules/dashboard.plugin.manifest.json`
- `backend/app/modules/tasks.plugin.manifest.json`

## Plugin types

| Type | Current use | Future direction |
|------|-------------|------------------|
| `feature` | Describes built-in modules such as Calendar or Tasks | Could support richer module registration |
| `theme` | Describes theme token files | Could support user-installed theme packs |
| `language-pack` | Describes translation files | Could support additional community-maintained locales |

## Feature plugin example

This is `backend/app/modules/calendar.plugin.manifest.json` as it is in the repository:

```json
{
  "id": "tribu.calendar",
  "type": "feature",
  "name": "Kalender",
  "version": "1.0.0",
  "compatibility": { "tribu": ">=0.3.0" },
  "entrypoints": {
    "backend_router": "backend/app/modules/calendar_router.py",
    "i18n": [
      "frontend/i18n/de.json",
      "frontend/i18n/en.json"
    ]
  },
  "menu": { "label_key": "module.calendar.name", "icon": "CalendarDays", "order": 20 }
}
```

The `menu` order is metadata only. The web app's navigation areas are defined in `frontend/lib/navigation.js`.

## Fields

| Field | Required | Description |
|-------|----------|-------------|
| `id` | yes | Unique identifier, usually reverse-domain style |
| `type` | yes | `feature`, `theme`, or `language-pack` |
| `name` | yes | Human-readable name |
| `version` | yes | Semver-style version string |
| `compatibility.tribu` | no | Minimum compatible Tribu version |
| `entrypoints` | yes | Paths to module, theme, or translation files |
| `permissions` | no | Permission hints for feature plugins |
| `menu` | no | Sidebar or navigation metadata |

## Theme plugin example

```json
{
  "id": "tribu.theme.midnight-glass",
  "type": "theme",
  "name": "Midnight Glass",
  "version": "1.0.0",
  "compatibility": {
    "tribu": ">=0.3.0"
  },
  "entrypoints": {
    "theme_tokens": "frontend/themes/midnight-glass.json"
  }
}
```

Theme token files define design variables consumed by the frontend theme engine.

## Contributor guidance

If you want to add a new feature, theme, or language pack:

1. Read [Architecture](Architecture) first.
2. Keep the runtime implementation in the relevant backend/frontend areas.
3. Add or update manifest metadata only when it reflects the real files.
4. Do not imply external marketplace support unless that runtime exists.
5. Add tests and docs for the user-facing behavior.

## Related pages

- [Architecture](Architecture)
- [Contributing](Contributing)
- [Roadmap](Roadmap)
