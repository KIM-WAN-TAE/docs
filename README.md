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

[한국어 구조 설명](README.ko.md#시스템-아키텍처) · [Architecture](#system-architecture) · [Quick start](#quick-start)

## System architecture

[한국어](README.ko.md#시스템-아키텍처) · **English**

Two development servers read the same source tree and generate separate outputs. Compare the same page on **port 5715 for English and 5716 for Korean** to distinguish a missing translation from a sidebar error.

[![ROBOTIS Docs · Previewing English and Korean documentation](docs/architecture/system.svg)](docs/architecture/system.svg)

<details>
<summary>How each step works</summary>

1. **Connect the page** · Pair the English source with its Korean translation. Site configuration defines locales and routes, while `sidebars.ts` controls where readers find the page.
2. **Start previews** · Docker Compose mounts the local `docusaurus` directory. After the preparation script runs, the English and Korean servers read the same checkout with separate generated files.
3. **Compare the results** · Inspect the same page on port 5715 for English and 5716 for Korean. A reachable page missing from navigation points to the sidebar. Missing Korean text points to the locale path. Previewing does not publish the site.

</details>

<details>
<summary>View detailed flow · Mermaid</summary>

```mermaid
flowchart TD
    A["English pages"] --> C["Docusaurus build"]
    B["Korean translations"] --> C
    D["Site config and sidebars"] --> C
    C --> E["English preview · 5715"]
    C --> F["Korean preview · 5716"]
    classDef source fill:#f3f7fb,stroke:#96b9de,color:#18324e,stroke-width:2px
    class A,B,D source
    classDef operation fill:#e0eaf5,stroke:#709fd2,color:#18324e,stroke-width:2px
    class C operation
    classDef result fill:#22466d,stroke:#22466d,color:#ffffff,stroke-width:2px
    class E,F result
```

</details>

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
