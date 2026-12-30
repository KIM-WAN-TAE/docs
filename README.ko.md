# ROBOTIS Docs · 두 언어로 문서 미리보기

`docs` · `main` · [영문 README](README.md) · [빠른 실행](#빠른-실행)

<a name="system-architecture"></a>

## 시스템 아키텍처

**한국어** · [English](README.md#system-architecture)

두 개발 서버는 같은 문서 폴더를 읽고 언어별 결과를 따로 생성합니다. **영어 5715번과 한국어 5716번**에서 같은 페이지를 열어 번역 누락과 메뉴 연결 오류를 구분할 수 있습니다.

[![ROBOTIS Docs · 같은 문서의 영어·한국어 번역 확인](docs/architecture/system.ko.svg)](docs/architecture/system.ko.svg)

<details>
<summary>단계별 동작 설명</summary>

1. **페이지 연결** · 영어 원문과 한국어 번역을 같은 문서에 대응시킵니다. 사이트 설정에서 언어와 경로를 정하고 `sidebars.ts`에서 문서가 나타날 메뉴를 확인합니다.
2. **미리보기 실행** · Docker Compose가 로컬 `docusaurus` 폴더를 컨테이너에 연결합니다. 준비 스크립트가 끝나면 영어와 한국어 서버가 같은 소스를 읽되 생성 파일은 분리합니다.
3. **결과 확인** · 영어는 5715번, 한국어는 5716번 포트에서 같은 페이지를 비교합니다. 주소로 열리지만 메뉴에 없으면 사이드바를, 한국어만 빠지면 번역 경로를 확인합니다. 미리보기만으로 운영 사이트가 바뀌지는 않습니다.

</details>

<details>
<summary>세부 처리 흐름 보기 · Mermaid</summary>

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
<summary>관련 소스와 인터페이스</summary>

[`docusaurus.config.ts`](docusaurus/docusaurus.config.ts) · [`sidebars.ts`](docusaurus/sidebars.ts) · [`package.json`](docusaurus/package.json) · [`docker-compose.dev.yml`](docker-compose.dev.yml)

</details>

## 빠른 실행

<details>
<summary>이 브랜치 내려받기</summary>

```bash
git clone --branch main --single-branch https://github.com/KIM-WAN-TAE/docs.git
cd docs
```

</details>

저장소 루트에서 실행합니다.

```bash
docker compose -f docker-compose.dev.yml config --services
```

Docker Compose가 설정을 읽으면 `docs-dev`가 표시됩니다. 서버를 시작하려면 영문 문서의 개발 환경 실행 순서를 따르세요.

[전체 실행 환경과 기여 내역](README.md)
