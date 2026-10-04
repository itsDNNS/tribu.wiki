# Contributing to Tribu

The canonical contributor guide lives in the repository as [CONTRIBUTING.md](https://github.com/itsDNNS/tribu/blob/main/CONTRIBUTING.md).

Use that file for:

- local development setup
- testing expectations
- architecture-first file placement
- project boundaries
- PR expectations

## Use this wiki page for deeper references

If you are already contributing and want more context, these pages are useful:

- [Architecture](Architecture)
- [Design and Frontend Guidelines](Design-and-Frontend-Guidelines)
- [Plugin Manifest](Plugin-Manifest)
- [Roadmap](Roadmap)
- [Home](Home)
- [Single Sign-On (OIDC)](Single-Sign-On-%28OIDC%29)
- [Backup & Restore](Backup-&-Restore)

## Docs contributions

Docs improvements are useful even without code changes. Good contributions include:

- fixing unclear setup steps
- adding screenshots that explain a real flow, taken from the current app with synthetic family data
- improving troubleshooting notes
- adding safe, redacted examples
- linking related pages
- documenting common self-hosting setups

This Wiki is the single home for Tribu's user, operator, and developer documentation. The repository keeps only the README, CONTRIBUTING.md, SECURITY.md, the license, and the GitHub issue and pull request templates, so new guides and reference material belong here.

Before changing a topic page, compare it with the current source: UI labels in `frontend/i18n/en.json`, navigation in `frontend/lib/navigation.js`, configuration in `docker/`, and behavior in the backend routers and tests. Where the page and the code disagree, the code wins. Use placeholders for hosts, tokens, and secrets, and follow the public copy rules in [CONTRIBUTING.md](https://github.com/itsDNNS/tribu/blob/main/CONTRIBUTING.md#public-copy).

If you are unsure where a docs change belongs, open a [Discussions Ideas](https://github.com/itsDNNS/tribu/discussions/categories/ideas) thread first.

## Recommended path

1. Start with [CONTRIBUTING.md](https://github.com/itsDNNS/tribu/blob/main/CONTRIBUTING.md).
2. Read [Architecture](Architecture) before larger code changes.
3. Use [Plugin Manifest](Plugin-Manifest) when deciding whether work belongs in extension surfaces.
4. Check [Roadmap](Roadmap) if your work touches product direction or planned areas.
5. Use [Discussions Q&A](https://github.com/itsDNNS/tribu/discussions/categories/q-a) for setup questions and [Issues](https://github.com/itsDNNS/tribu/issues) for scoped bugs or feature requests.

Thanks for helping make Tribu stronger.
