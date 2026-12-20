# Constellation

논문 초록과 인용 관계로 연구 분야의 구조와 변화를 탐색하는 데스크톱 앱.

## 제품 기반

Tauri 2(Rust) 데스크톱 앱이 DuckDB 파일을 프로세스 안에서 직접 읽는다. 화면은 React·Vite·shadcn/ui, TanStack Router·Query·Table, deck.gl이고, 질의 계층은 Rust 크레이트 `constellation-core`다. Python은 수집·임베딩·클러스터링 파이프라인(CLI)만 맡는다.

- **연구 지도**: 논문을 별로 배치하고 확대 수준에 따라 상위 분야·하위 분야·논문 제목을 표시한다. 영역 범위는 은은한 색 면, 분야 라벨은 중심의 흰색 글자다. 점에 0.5초 머물면 run 안 인용 관계(참조 파랑·피인용 빨강)와 이웃의 제목이 나타나고, 점을 클릭하면 선택 모드 — 노드 둘레의 버튼으로 상세, AI 질문, 로컬 그래프(이웃끼리의 인용까지)를 연다.
- **논문 목록**: 지도를 유지한 채 오버레이로 열고 검색·연도 필터·정렬·페이지 이동·논문 선택을 제공한다.
- **계층 트리 / 갈래 흐름 / 인용 계보 / 3D**: 기존 분석 산출물에 연결된다. 모델마다 없는 산출물은 안내한다.
- **에이전트 채팅**: 우측 패널에서 자연어로 코퍼스를 묻고 지도를 움직인다. 논문·주제 검색과 상세, 필터, 카메라 이동·확대, 라벨·지시선, 논문·주제 선택까지 도구로 실행하며 대화는 run별로 저장돼 새로고침 뒤에도 이어진다.
- **탐색 복원**: 검색·연도·선택·화면·목록 상태는 URL, 좌우 패널의 열림 상태는 로컬 저장소에 보관한다. 지도 위치는 현재 세션에서 run별로 유지한다.

## 데스크톱 앱

Rust 1.97 이상과 Node.js가 필요하다. 첫 빌드는 DuckDB를 소스에서 컴파일하므로 몇 분 걸리고, 이후는 캐시된다.

```sh
npm --prefix frontend ci
npx --prefix frontend tauri dev                    # 개발: Vite + Rust 앱 창
npx --prefix frontend tauri build --bundles app    # 배포: target/release/bundle/macos/Constellation.app
```

앱은 `~/Library/Application Support/io.github.nedian0brien.constellation/constellation.duckdb`를 찾고, 없으면 화면의 **데이터베이스 열기**로 파이프라인이 만든 `.duckdb` 파일을 고른다. 고른 경로는 같은 폴더의 `settings.json`에 남는다. 빌드한 `.app`은 ad-hoc 서명이라 이 Mac에서 바로 실행되고, 다른 Mac에 배포하려면 서명·공증이 필요하다.

`tauri` 명령은 저장소 루트에서 `npx --prefix frontend tauri …`로 부른다. `src-tauri/`가 루트에 있고 Tauri CLI는 현재 폴더 아래에서 그것을 찾는다.

## 브라우저에서 확인

Playwright E2E와 브라우저 확인은 개발용 HTTP 서버가 같은 질의 계층을 `/api/*`로 노출한다.

```sh
cargo run -p constellation-serve -- --db data/constellation.duckdb   # 127.0.0.1:8000
npm --prefix frontend run dev                                        # http://localhost:5173, /api를 8000으로 프록시
```

## 에이전트 채팅

우측 패널의 채팅은 [agent-chat-framework](../framework/agent-chat-framework) 위에 있다. 화면은 그 레지스트리(`@acf/thread-aui` 계열)로 그리고, 백엔드는 `agent/`의 Node 서버가 Claude Agent SDK로 `claude` CLI를 띄운다. 기계에 Claude 로그인(`claude login`) 또는 `ANTHROPIC_API_KEY`가 있어야 한다.

```sh
npm --prefix agent ci
npm --prefix agent start        # 127.0.0.1:8787. Vite가 /api/agent 를 여기로 프록시한다
```

`frontend/components.json`의 `@acf` 레지스트리는 `http://127.0.0.1:3100`을 가리킨다. 설치본을 갱신하려면 프레임워크의 `public/`을 그 포트로 띄우고(`python3 -m http.server 3100`) `npx shadcn@latest add @acf/thread-aui`를 돌린다. 평소 실행에는 필요 없다.

에이전트의 도구는 전부 웹뷰 안에서 실행된다. 서버는 도구 이름과 스키마만 알고 호출을 웹뷰에 중계한 뒤 결과를 모델에 돌려준다. 그래서 브라우저(`/api`)와 데스크톱(`invoke`) 어느 쪽에서도 같은 코드가 돈다. 브라우저는 Vite 프록시로, 데스크톱 앱(설치본과 `tauri dev`)은 웹뷰가 `http://127.0.0.1:8787`을 직접 불러 서버에 닿는다. 어느 쪽이든 서버를 띄워 두면 된다. `.app`에 서버를 사이드카로 묶는 일은 아직 하지 않았다.

에이전트가 할 수 있는 일:

- 코퍼스 읽기 — 주제 목록·상세, 논문 검색·상세, 한 논문의 참고문헌·피인용(`get_citations`), 분석의 메인패스와 씨앗 논문 주변 계보(`get_lineage`), 논문 2–6편 비교표(`compare_papers`: 상호 인용·같은 주제·지도 거리).
- 지도 조작 — 필터, 카메라 이동·확대, 라벨·지시선, 논문·주제 상세 열기, 화면·색 기준 전환.
- 웹 — Agent SDK 내장 `WebSearch`·`WebFetch`. 코퍼스 밖 후속 연구·저자·최신 피인용을 찾을 때 쓰고, 답에 출처 URL을 적는다. 파일·셸 도구는 열지 않는다.

여러 워크트리가 각자 Rust 서버를 띄울 때는 `CONSTELLATION_API=http://127.0.0.1:8002 npm --prefix frontend run dev` 처럼 Vite 프록시 대상을 바꾼다.

## 파이프라인 (Python)

수집·임베딩·클러스터링은 Python CLI다. 기존 `data/constellation.duckdb`가 있으면 다시 돌릴 필요가 없다.

```sh
uv venv --python 3.12 .venv
uv pip install --python .venv/bin/python -e '.[embed]'
.venv/bin/constellation --help
```

Windows에서는 Python 경로를 `.venv/Scripts/python.exe`, CLI 경로를 `.venv/Scripts/constellation.exe`로 바꾼다.

다른 데이터 폴더를 사용하려면 환경변수 또는 저장소 루트 `.env`에 `CONSTELLATION_DATA_DIR`을 설정한다. 상대 경로는 저장소 루트를 기준으로 해석한다. 데이터는 Git에 포함되지 않는다.

영역 이름은 `constellation name`이 붙인다. 로컬 모델 대신 기계에 로그인된 `codex`(기본, `gpt-6-luna`) 또는 `claude`(`--backend claude`, `opus`) CLI를 부르므로 API 키가 필요 없다. 잎 45개와 내부 노드 44개를 각각 한 호출로 짓고, 서로 다른 분야가 지도에서 이웃이라는 이유로 한 노드에 묶인 경우는 `A · B` 이름을 주고 지도 레벨에서 자식 둘로 갈라 보인다(`tree_levels`). 원래 절단으로 되돌리려면 `constellation hierarchy`를 다시 돌린다. 프롬프트와 출력은 `naming_audit` 테이블에 남는다.

## 지도 조작

- 점 클릭: 논문 상세. 목록에서 같은 논문을 선택할 수도 있다.
- 휠·트랙패드 또는 +/−: 확대·축소. 드래그: 이동.
- 지도에 키보드 초점을 두면 방향키로 이동하고 +/−로 확대·축소한다.
- 분야 이름 클릭: 해당 분야 선택과 확대. ‘필터 초기화’ 또는 ‘지도 전체 보기’로 해제한다.
- 탐색 패널: 상단 버튼, 패널 가장자리 레일, `⌘B`(Windows `Ctrl+B`)로 접고 편다. 접으면 아이콘 레일이 남는다.
- 논문·주제 상세: 지도 점·목록 행·분야 이름·트리 노드를 고르면 창이 열린다. ✕·Escape·바깥 클릭으로 닫으면 선택이 지워진다.
- 에이전트 패널: 헤더의 로봇 아이콘으로 여닫는다. "새 대화"는 현재 run의 대화를 비운다.
- 목록에서 Escape: 지도 상태를 유지하며 목록을 닫는다.

검색은 제목과 초록의 부분 문자열을 대상으로 한다. 두 글자 이상 입력하며 연도 미상 논문은 연도 필터에 포함한다. 지도와 목록은 같은 검색 조건을 사용한다. 클러스터·트리 선택은 지도 강조에 사용한다.

## 수집과 분석

분석 DB(`data/constellation.duckdb`) 하나에 코퍼스를 여러 개 둔다. 논문·인용·임베딩 캐시는 코퍼스끼리 공유하고, 어느 논문이 어느 코퍼스에 속하는지는 `corpus_works`가 정한다. 지도는 코퍼스 하나를 임베딩 모델 하나로 투영한 결과이고, 앱 헤더의 지도 선택기로 오간다.

새 코퍼스는 OpenAlex API 키를 `.env.example`을 참고해 설정한 뒤 수집한다. `collect`는 쿼리 세트 이름과 같은 id의 코퍼스를 만든다(`--corpus`로 바꿀 수 있다). 코퍼스가 둘 이상이면 이후 명령은 `--corpus`로 대상을 받는다. 임베딩 단계는 별도의 모델 의존성과 실행 장치가 필요하다.

```sh
.venv/bin/constellation sets
.venv/bin/constellation collect --set rag-ir
.venv/bin/constellation corpus list
.venv/bin/constellation stats --corpus rag-ir
.venv/bin/constellation backfill --corpus rag-ir
uv pip install --python .venv/bin/python -e '.[embed]'
.venv/bin/constellation embed --model scincl --batch 128        # works 전체. 캐시에 있는 논문은 건너뛴다
.venv/bin/constellation project --corpus rag-ir --model scincl
.venv/bin/constellation cluster --corpus rag-ir
.venv/bin/constellation hierarchy --corpus rag-ir
.venv/bin/constellation name --corpus rag-ir
.venv/bin/constellation flow --corpus rag-ir
.venv/bin/constellation lineage --corpus rag-ir
```

`cluster`부터 `lineage`까지는 그 코퍼스·모델의 최신 지도에 작업한다. 특정 지도를 고르려면 `--map <run_id>`를 쓴다. 투영 모델은 `data/models/<코퍼스>/<모델>/`에 저장한다.

API 조회에는 GPU가 필요 없다. 재수집·임베딩·분석은 명시적으로 실행하며 기존 데이터를 자동 변경하지 않는다. Scopus 어댑터는 후속 작업이다.

임베딩은 CUDA, Apple GPU(MPS), CPU 순으로 장치를 고른다. MPS가 지원하지 않는 연산이 있으면 `PYTORCH_ENABLE_MPS_FALLBACK=1`로 CPU에 넘긴다.

피지컬 AI 코퍼스([결과](docs/PHYSICAL-AI-RESULTS.md))는 쿼리 세트 두 개를 한 코퍼스로 모았다.

```sh
.venv/bin/constellation collect --set physical-ai                                 # 로봇·체화 AI, 연 800편
.venv/bin/constellation collect --set physical-ai-driving --corpus physical-ai    # 자율주행, 연 400편
.venv/bin/constellation backfill --corpus physical-ai --max 1500
.venv/bin/constellation enrich --corpus physical-ai
```

### 정의 하나로 새 지도 만들기

`build`는 지도 정의(JSON) 하나로 collect → backfill → enrich → embed → project → cluster → hierarchy → name → flow → lineage를 차례로 실행한다. 앱의 새 지도 만들기도 같은 명령을 부른다. 정의는 코퍼스의 `definition_json`에 남는다.

```sh
.venv/bin/constellation build -d gnn.json            # 실행
.venv/bin/constellation build -d gnn.json --check    # 검증만, 정규화한 정의를 출력
.venv/bin/constellation estimate -d gnn.json         # 예상 편수(OpenAlex count)
.venv/bin/constellation topics "robot learning"      # 토픽·서브필드·필드 id 찾기
.venv/bin/constellation corpus drop --id gnn --only-building   # 만들다 만 코퍼스 지우기
```

정의는 세 종류다. 공통 필드는 `name`(코퍼스 이름)과 `model`(기본 `scincl`)이다.

- `{"kind": "terms", "terms": [...], "year_from", "year_to", "per_year"}`: 제목·초록 구절 검색(OR), 연도마다 피인용 상위 `per_year`편.
- `{"kind": "topics", "topics": ["T10181" | "subfields/1702" | "fields/17", ...], "year_from", "year_to", "per_year"}`: OpenAlex 대표 토픽 기준. 한 수준만 고른다.
- `{"kind": "seeds", "dois": [...], "limit": 3000}`: 시드의 참고문헌과 시드를 인용한 논문 가운데 피인용 상위 `limit`편(100–10000).

새 코퍼스는 `building` 상태로 만들어지고 모든 단계가 끝나야 `ready`가 된다. 앱의 지도 목록은 `building` 코퍼스를 보이지 않는다. 이름 짓기(`codex` CLI)가 실패하면 c-TF-IDF 라벨을 그대로 두고 끝까지 간다.

앱(데스크톱·브라우저 모드)에서는 작업 실행기가 이 명령을 띄운다.
- 작업 하나만 실행할 수 있다.
- 실행하는 동안 지도·논문 조회는 503("새 지도를 만드는 중")을 돌려준다.
- 상태와 로그는 분석 DB 옆 `jobs/`에 남는다. 최근 20개를 보관한다.
- 실패하거나 취소한 작업의 코퍼스는 지운다. 앱을 끄면 실행 중인 작업을 취소하고, 다음 실행 때 남은 작업을 정리한다.
- 데스크톱 앱은 빌드한 저장소의 `.venv/bin/constellation`을 부른다. 다른 경로는 `settings.json`의 `pipeline_path`로 지정한다.
- `constellation-serve`는 `--pipeline`(기본 `.venv/bin/constellation`)으로 지정한다.

```sh
curl -X POST localhost:8000/api/maps/estimate -H 'content-type: application/json' -d @gnn.json
curl -X POST localhost:8000/api/jobs -H 'content-type: application/json' -d @gnn.json   # 202, 작업
curl localhost:8000/api/jobs/<id>          # status·stage·progress·error·map_id
curl localhost:8000/api/jobs/<id>/log      # 마지막 500줄
curl -X POST localhost:8000/api/jobs/<id>/cancel
```

### 외부 논문 검색과 지도에 논문 추가

이미 만든 지도에 논문을 더한다. 기존 논문의 좌표·클러스터·영역 이름은 바뀌지 않는다.

```sh
.venv/bin/constellation papers search "retrieval augmented generation"   # OpenAlex 전문 검색, 25편씩
.venv/bin/constellation papers search 2005.11401                         # DOI·arXiv ID·OpenAlex ID는 그 논문 하나
.venv/bin/constellation papers search "self-rag" --source s2             # Semantic Scholar에서 검색
.venv/bin/constellation papers add --map <run_id> -i ids.json            # {"ids": ["openalex:W…", "10.…", "arXiv:…"]}
.venv/bin/constellation papers remove --map <run_id> -i ids.json         # 추가한 논문만 뺄 수 있다
```

- **좌표**: 지도를 만들 때 저장한 PCA·UMAP(`models/<코퍼스>/<모델>/`)으로 `transform`한다.
- **주제**: 임베딩이 가장 가까운 지도 안 논문 15편의 클러스터 다수결로 정한다. 이웃 과반이 미분류면 미분류다. 클러스터링 모델은 저장돼 있지 않아 HDBSCAN 예측을 쓰지 않는다.
- **소속**: 논문은 코퍼스에 `via='manual'`로 소속되고, 지금 지도에만 배치된다.
- **표시**: `/api/map`의 `added`, `/api/works?added=true`, 상세의 `added_at`으로 구분한다.
- **갱신하지 않는 것**: 계층 트리·갈래 흐름·인용 계보는 바뀌지 않는다. 추가한 논문이 수집 논문의 10%를 넘으면 결과에 `recompute_suggested`가 붙는다. 그때는 `build`로 지도를 다시 만든다.
- **arXiv ID**: Semantic Scholar에서 제목을 받아, 제목이 같은 OpenAlex 기록을 쓴다. OpenAlex의 arXiv DOI 기록이 다른 논문으로 덮인 경우가 있기 때문이다.
- **OpenAlex에 없는 논문**(예: arXiv에만 있는 Self-RAG): DOI·arXiv ID·S2 id(`s2:<paperId>`)가 OpenAlex에 없으면 Semantic Scholar 기록을 쓴다.
  - 저장: `works.source = semanticscholar`, id는 `s2:<paperId>`. 초록이 없으면 arXiv API에서 받는다.
  - 인용 연결: 참고문헌과 피인용(최대 1만 건)을 S2 목록에서 받아, DOI → MAG(제목 일치) → 제목+연도로 지도 안 논문과 맞춘다.
  - 중복 판정: 같은 논문이 다른 출처 id로 이미 지도에 있으면(DOI·제목+연도) 건너뛴다.
  - S2 공용 한도는 429가 잦다. 무료 키를 받아 `.env`의 `SEMANTIC_SCHOLAR_API_KEY`에 넣으면 초당 1회로 요청한다. 키 없이 재시도 끝까지 429면 그 논문은 `not_found`가 된다. 참고문헌·피인용만 못 받으면 논문은 추가하고 `warnings`에 남긴다.
- **비용**: OpenAlex 검색은 1,000회에 $1(무료 예산 하루 $1)이고, DOI·ID 단건 조회는 무료다.

앱에서는 작업 실행기가 추가·빼기를 실행한다(`POST /api/maps/{run}/papers`, `/papers/remove`, Tauri `add_papers`·`remove_papers`). 검색은 `GET /api/papers/search?q=&page=&run=&source=`(Tauri `search_papers`)이다. `source`는 `openalex`(기본)나 `s2`이고, `run`을 주면 결과마다 `in_map`·`added`가 붙는다(다른 출처 id라도 DOI·제목+연도가 같으면 지도에 있다).

### 코퍼스 도입 전 DB 옮기기

코퍼스 구조 이전의 DB는 코퍼스 정보가 없다. 앱은 그런 DB도 열지만 지도 이름에 "코퍼스 미지정"이 붙는다. 기존 DB를 코퍼스로 배정하고, 따로 만든 DB를 합친다. 두 명령 모두 다시 실행해도 결과가 같고, 분석 결과(좌표·클러스터·이름)는 다시 계산하지 않고 그대로 옮긴다.

DuckDB는 쓰는 연결이 있으면 다른 연결을 받지 않는다. 먼저 데스크톱 앱과 이 DB를 연 `constellation-serve`를 모두 종료한다. `adopt`를 `import`보다 먼저 실행한다.

```sh
cp data/constellation.duckdb data/constellation.duckdb.bak-$(date +%Y%m%d)
.venv/bin/constellation corpus adopt --id rag-ir --name "RAG/IR"
.venv/bin/constellation corpus import data/physical-ai/constellation.duckdb --id physical-ai --name "Physical AI"
```

`import`는 옆의 `embeddings/`·`models/`도 함께 옮긴다. 같은 논문이 두 DB에 있으면 초록이 있는 쪽, 둘 다 같으면 나중에 수집한 쪽을 남긴다.

## 검증

```sh
npm --prefix agent test
.venv/bin/python -m unittest discover -s backend/tests -v
npm --prefix frontend run test -- --run
npm --prefix frontend run build
npm --prefix frontend run lint
npm --prefix frontend exec -- playwright install chromium
npm --prefix frontend run test:e2e
```

브라우저 검사는 기존 SciNCL 데이터와 다른 모델의 투영 결과를 사용한다. API 테스트는 임시 DB에서 실행한다. 상세 결과는 [검증 기록](docs/PRODUCT-FOUNDATION-QA.md)에 남긴다.

## 홍보 영상

`video/`는 Remotion 프로젝트다. 연구 지도와 분석 뷰를 앱과 같은 배치 코드(`frontend/src/views/map/`, `views/{tree,flow,lineage}/layout.ts`)로 프레임마다 그려 MP4로 낸다. 1280×720 컴포지션을 기기 픽셀 비율 1.5로 렌더해 1920×1080이 나온다. 30초 티저(`Teaser`)는 피지컬 AI 코퍼스를 쓴다.

```sh
npm --prefix frontend ci && npm --prefix video ci
cargo run -p constellation-serve -- --db data/physical-ai/constellation.duckdb --port 8003
CONSTELLATION_API=http://127.0.0.1:8003 CONSTELLATION_RUN=project-scincl-20260923T165703Z npm --prefix video run snapshot
npm --prefix video run studio          # 미리보기
npm --prefix video run render:teaser   # 합성 사운드 + video/out/teaser.mp4
```

스냅샷(`video/public/data/`)과 사운드(`video/public/audio/`)는 git 밖이다. 사운드 스크립트는 `src/timeline.ts`를 직접 import하므로 Node 23.6 이상(TS 타입 제거 기본 지원)이 필요하다. 채팅 장면은 실제 에이전트 대화 기록(`video/src/recording/agent-thread.json`)을 재생한다. `npm --prefix video run typecheck`는 frontend 파일의 타입을 `frontend/node_modules`에서 읽는다. 장면 구성과 앱과 다르게 그린 부분은 [스토리보드](video/STORYBOARD.md)에 있다. 개인·3인 이하 조직은 Remotion을 무료로 쓰고, 그보다 큰 회사는 [회사 라이선스](https://github.com/remotion-dev/remotion/blob/main/LICENSE.md)가 필요하다.

`video/motion/`은 같은 데이터로 만든 30초 앱 쇼케이스다. 실행 중인 앱 창을 찍은 화면(`assets/`) 위에 앱 지도 모듈을 묶은 `app-map.js`로 지도를 프레임마다 그리고, 그 창을 WebGL 원근으로 무대에 띄운다. `video.html`을 브라우저로 열면 재생된다(`app-map.js`, `data.js`, `assets/`를 옆에 둔다). 추출은 js-motion-video 스킬의 `render.mjs`(헤드리스 Chrome → ffmpeg)로 한다. 캡처는 피지컬 AI API(8003)와 프런트엔드(5181)를 띄운 상태에서 돌린다.

```sh
node video/motion/capture/capture.mjs     # 실행 중인 앱 → video/motion/assets/ (창 화면, 입력 과정, 대화)
node video/motion/build-data.mjs          # 스냅샷·대화 기록·캡처 위치 → video/motion/data.js
node video/motion/src/build-app-map.mjs   # frontend/src/views/map → video/motion/app-map.js (video 패키지의 esbuild)
python3 video/motion/src/assemble.py      # src/video.js → video/motion/video.html
node ~/.claude/skills/js-motion-video/tool/render.mjs video/motion/video.html video   # video/motion/video.mp4
```

## 문서

- [디자인 시스템](docs/design-system/index.html) · [CSS 토큰](docs/design-system/constellation-tokens.css)
- [제품 Spec](.intent/spec_product-foundation.md) · [구현 Plan](.intent/plan_product-foundation.md)
- [기획서](docs/PLAN.md) · [아키텍처](docs/ARCHITECTURE.md)
- [M0 수집 결과](docs/M0-RESULTS.md) · [M1 모델 비교](docs/M1-MODEL-COMPARISON.md) · [M2 군집 결과](docs/M2-RESULTS.md)
- [데이터 소스](docs/DATA-SOURCES.md)

기존 RAG/IR 코퍼스는 10,604편이다. 수집어 충돌에 따른 다른 분야 논문이 포함되어 있으며, 과거 실험 수치와 한계는 각 결과 문서에서 확인한다.

## 라이선스

[MITNC-1.0](LICENSE) (MIT, Anthropic 제외). 소스 공개 라이선스이며 OSI 승인 오픈소스가 아니다.
