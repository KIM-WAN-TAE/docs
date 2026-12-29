# ROBOTIS Docs

## From a source page to the published guide

Use this checkout to preview an English or Korean ROBOTIS guide before publication. A page, its sidebar entry and its translation can each change independently.

> **Example** · If a new guide opens by URL but is missing from the menu, start with the sidebar. If only its Korean text is missing, check the localized copy.

## How it works

| Source by feature | What the code does |
| --- | --- |
| [Configure the site](docusaurus/docusaurus.config.ts) | Check the configured documentation routes and locales to see where a page should load. |
| [Place a guide](docusaurus/sidebars.ts) | Find the relevant sidebar category and check the document ID or generated section. |
| [Compare previews](docker-compose.dev.yml) | Mount the same checkout into the development container and compare English on port 5715 with Korean on 5716. |

**Fork and contribution** · I wrote the [AI Worker GR00T and RL Token technical story](https://github.com/ROBOTIS-GIT/docs/pull/136), merged upstream. This fork’s default branch predates the article. To review the actual changes, open the merged diff or switch to `docs/ai-worker-gr00t-rl-training`.

[Architecture](#system-architecture) · [Quick start](#quick-start)

## System architecture

The development service mounts the local source and starts two locale-specific servers. A missing navigation item calls for a sidebar check. A missing translation calls for a locale check.

```mermaid
flowchart TD
    A["English pages"] --> C["Docusaurus build"]
    B["Korean translations"] --> C
    D["Site config and sidebars"] --> C
    C --> E["English preview · 5715"]
    C --> F["Korean preview · 5716"]
```

<details>
<summary>Source files</summary>

[`docusaurus.config.ts`](docusaurus/docusaurus.config.ts) · [`sidebars.ts`](docusaurus/sidebars.ts) · [`package.json`](docusaurus/package.json) · [`docker-compose.dev.yml`](docker-compose.dev.yml)

</details>

## Quick start

<details>
<summary>Get this branch</summary>

```bash
git clone --branch main --single-branch https://github.com/KIM-WAN-TAE/docs.git
cd docs
```

</details>

Run from the repository root.

```bash
docker compose -f docker-compose.dev.yml config --services
```

With Docker Compose installed, expect `docs-dev`. This parses the service definition without building an image.

### Run the system

Use the development commands below to start the two servers. Check navigation, relative images and the language switch on the same page before submitting a documentation change.

---

[Published ROBOTIS documentation](https://docs.robotis.com)

## Development with Docker Compose

With Docker and Docker Compose installed and Docker running, start the development
server from the repository root:

```sh
docker compose -f docker-compose.dev.yml up --build -d
```

Open http://localhost:5715 for English or http://localhost:5716/ko/ for Korean.
Use the language menu to switch between the two development servers. Both
automatically reload when source files change.

View the logs:

```sh
docker compose -f docker-compose.dev.yml logs -f
```

Stop and remove the development container:

```sh
docker compose -f docker-compose.dev.yml down
```
