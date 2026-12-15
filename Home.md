# Psephos Documentation

**Psephos** (Greek for *pebble* — the Ancient Greeks cast pebbles to vote) is an
open-source backend for surveys and polling in academic research. It stores and
manages the data and logic and exposes a RESTful API (HTTP or WebSockets) that is
simple, extensible, and maintainable.

> **Wiki home — the thin front door.** The expanded project docs (architecture,
> infrastructure, roadmap, ADRs) live in the repository `docs/`, rendered by
> [Zensical](https://zensical.org).

## Quick links

*   **Docs site:** [https://csed-ucm.github.io/psephos/](https://csed-ucm.github.io/psephos/)
*   **Repository:** [github.com/csed-ucm/psephos](https://github.com/csed-ucm/psephos)
*   **Live API:** [api.unipoll.cc](https://api.unipoll.cc/) (Swagger `/docs`, ReDoc `/redoc`)
*   **Discussions (ADRs proposed/accepted here):** [Discussions](https://github.com/csed-ucm/psephos/discussions)
*   **Changelog:** [CHANGELOG](Changelog) (also [`CHANGELOG.md`](https://github.com/csed-ucm/psephos/blob/main/CHANGELOG.md))

## Quick Navigation

### Usage Documentation
- **[API Overview](API-Overview)** - Learn about the main components and architecture
- **[Quick Start Guide](Quick-Start-Guide)** - Get up and running quickly
- **[Authentication](Authentication)** - Learn how to authenticate with the API
- **[Permission System](Permission-System)** - Understand how permissions work
- **[Configuration](Configuration)** - Configure the API for your environment
- **[Deployment](Deployment)** - Deploy the API to production
- **[API Reference](API-Reference)** - Complete API endpoint documentation
- **[OpenAPI](OpenAPI-Documentation)** - Interactive API documentation

### Development Documentation
- **[Development Quick Start](Development-Quick-Start)** - Get started with development
- **[Project Structure](Project-Structure)** - Understand the codebase organization
- **[Libraries and Dependencies](Libraries-and-Dependencies)** - Learn about the tech stack
- **[Testing](Testing)** - Run and write tests
- **[Release Process](Release-Process)** - How to create releases

## Notes for Copilot / agents

*   Read `docs/adr/` **before** proposing architecture changes (MADR format, status in frontmatter).
*   The README is intentionally thin — do **not** duplicate wiki/docs content there.
*   Wiki updates happen through the wiki repo (`psephos.wiki.git`); sync via `scripts/wiki-sync.sh`.

