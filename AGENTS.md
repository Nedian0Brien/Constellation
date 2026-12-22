# Constellation

- DuckDB 질의는 `crates/constellation-core/src/queries/`에 둔다. API를 바꾸면 `frontend/src/api.ts`의 call 양쪽 경로를 확인한다. 데스크톱은 `src-tauri/src/commands.rs`의 invoke 명령, 브라우저는 `crates/constellation-serve/src/main.rs`의 HTTP 경로를 쓴다.
- 수집·임베딩·클러스터링은 Python 파이프라인이다. 데이터 변경 검증은 임시 DB로 한다.
- 화면은 `npm --prefix frontend run test -- --run`, 파이프라인은 `.venv/bin/python -m unittest discover -s backend/tests`로 확인한다. 앱과 브라우저의 실행 절차는 README에 있다.
