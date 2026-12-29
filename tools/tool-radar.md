# 도구 판정표 (Tool Radar)

2026-09~10 졸업작품에서 판정한 것을 분야별로 모았습니다(프로젝트 메모리의 10/06 이전 판정 포함). 날짜 뒤 PB는 [PB 어드바이저 대시보드](../cases/pb-advisor.md)에서 그 프로젝트 조건으로 판정한 것입니다. Ollama처럼 졸업작품 판정과 다른 행은 전제가 달라서이고, 둘 다 남깁니다. 판정 기준은 [scrap-review.md](scrap-review.md).
날짜는 마지막 판정일. 바뀌면 지우지 말고 새 줄에 날짜와 함께 덧붙입니다.

**프로젝트에 골라 쓰기**: "쓰는 것"과 "필요할 때만"의 둘째 칸이 프로젝트 종류입니다(공통, 웹 화면, LLM 앱, 데이터·ML, 문서·발표). 새 프로젝트에서는 공통 + 해당 종류 행만 고릅니다. 판정은 무료, 셀프 호스팅 없음 전제이고, 날짜가 오래된 행은 가져다 쓰기 전에 새 판을 확인합니다.

묶음으로 다시 온 스크랩(인기 스킬 5개, 스킬 TOP 10, 공식 플러그인 TOP 5, 무료 플러그인 6가지, 고수 도구 4개)은 구성 도구를 아래에서 각각 판정했으므로 "기존 판정 유지"로 끝냅니다.

## 쓰는 것

| 도구 | 어떤 프로젝트에 | 판정 | 어떻게 쓰나 | 날짜 |
|---|---|---|---|---|
| Claude Code 내장 `/code-review`, `/security-review`, `/simplify` | 공통 | 채택 | PR 점검. 운영 경로를 바꾸는 PR은 머지 전 `/security-review`(추가 비용 없음) | 10-11 |
| Claude Code 훅(PreToolUse) | 공통 | 채택 | 되돌리기 힘든 규칙만: 비밀키 파일 수정 차단, 커밋 전 빠른 검사. 종료 코드 2만 막는다 | 10-20 |
| Claude Design (`/design`, 단독 앱) | 웹 화면 | 사용 | 새 화면 구현 전 시안 여러 개. 시안도 DESIGN.md를 따른다 | 09-23 |
| Claude 슬라이드, 독스, 디자인 | 문서·발표 | 발표 준비 후보 | 발표 자료를 채팅에서 만들고 PPTX나 PDF로 | 10-27 |
| [ponytail](https://github.com/DietrichGebert/ponytail) (MIT) | 공통 | 사용 중(전역) | 코드 줄이기, "라이브러리 대신 네이티브 한 줄". 작업 끝에 `/ponytail-audit`(레포 전체), `/ponytail-review`(diff). 5.x로 갱신 | 10-26 |
| Playwright(`@playwright/test` + 플러그인, Playwright MCP) | 웹 화면 | 사용 중 | e2e와 전후 스크린샷은 스크립트로. MCP 도구는 한두 번 눌러 볼 때만(스냅샷 토큰이 큼) | 10-18 |
| [frontend-design](https://github.com/anthropics/skills) (Apache-2.0) | 웹 화면 | 채택(SHA 고정) | 새 화면: 브리프 → 토큰 계획 → 기본값 점검 → 구현 → 스크린샷 자기 비판 | 09-26 |
| [taste-skill](https://github.com/Leonxlnx/taste-skill) `redesign-skill`, `minimalist-skill` (MIT) | 웹 화면 | 채택(2종만, SHA 고정) | 기존 화면 진단, 절제된 표면 원칙. 본체와 다른 스타일은 제외 | 10-11 |
| [ui-skills](https://github.com/ibelick/ui-skills) `baseline-ui`, `fixing-motion-performance` (MIT) | 웹 화면 | 채택(SHA 고정) | 간격, 위계, 빈 상태, 모션 점검 | 09-26 |
| [web-interface-guidelines](https://github.com/vercel-labs/web-interface-guidelines) (MIT), 스킬판 web-design-guidelines | 웹 화면 | 규칙만 적용 | 원문으로 한 번 점검(`theme-color`, `touch-action` 등). 스킬은 실행마다 원격 규칙을 받아 SHA 고정과 안 맞음 | 10-09 |
| Dependabot, CodeQL 기본, GitHub Rulesets | 공통 | 사용 | 공개 레포 무료 기능. 필수 체크로 머지 막기 | 10-09 |
| GitHub Community Standards 파일 + `scripts/github-setup.sh` | 공통 | 채택 | 새 레포 첫날: bootstrap이 행동 강령(Contributor Covenant 2.1), 기여 안내, 보안 정책, LICENSE를 넣고, github-setup.sh가 Dependabot alerts, security updates, 비공개 취약점 신고, secret scanning, push protection, CodeQL 기본, 기본 브랜치 Ruleset을 켠다. 공개 레포만 전부 무료, 비공개는 유료 항목을 건너뜀 | 11-11 |
| 검색 노출 기본(robots, sitemap, 페이지별 메타, 서치 콘솔) | 웹 화면 | 채택 | 프레임워크 기본 기능으로. 검색 도구 소유 확인은 사람이 | 10-13 |
| 웹 출시 전 점검("출시 전 20가지" 중 개인정보 처리방침, 맞춤 404, OG 이미지) | 웹 화면 | 채택 | 가입을 받으면 개인정보 처리방침 필수 | 10-26 |
| BentoPDF | 문서·발표 | 개인 도구 | 보고서 PDF 합치기, 줄이기(브라우저 안에서 처리) | 10-26 |
| 입력창 기준(이름표 = 무엇, placeholder = 형식, 오류 = 다음 행동, 선택 요소 표시) | 웹 화면 | 채택 | 입력칸을 만들 때마다 네 가지 점검. 색만으로 오류를 알리지 않는다 | 10-15 |
| `pnpm audit --prod`, `pip-audit` | 공통 | 사용 | 보안 소식을 보면 먼저 돌린다(추가 비용 없음) | 10-26 |
| 네이티브 `<details>` + 쉬운 말 사전 | 웹 화면 | 채택 | 용어 풀이에 의존성 0, 키보드와 스크린리더 기본 지원 | 10-07 |
| Recharts (MIT) | 웹 화면 | 유지 | 이미 번들에 있어 순증가가 없다 | 10-07 |
| LangGraph | LLM 앱 | 사용 | 분기, 재시도 루프, 사람 승인 게이트, 실패 시 정지 노드를 그래프로 표현. 노드 수와 LLM 호출 노드를 셀 수 있게 | 07-07, PB |
| LangSmith | LLM 앱 | 사용 | 실행 트레이스. 증거 묶음에는 트레이스 참조만 넣는다. 리전은 팀원 위치에 맞춰 고정 | 08-06, PB |
| Chroma + BM25 하이브리드 | LLM 앱 | 사용 | 로컬 소형 모델의 약점을 키워드 검색으로 보완. 문서 교체 시 인덱스 전체 재구축 | 07-13, PB |
| Ollama + 4B급 instruct 모델, 다국어 임베딩 모델 | LLM 앱(폐쇄망) | 사용(폐쇄망 과제) | 외부 API 없는 전제. 컨텍스트 길이는 Modelfile로 고정. **thinking 변형은 도구 호출에서 무한 루프 → 금지** | 07-07, PB |
| FastMCP (stdio) | LLM 앱 | 사용 | MCP 서버. 스파이크로 도구 호출 3/3 성공을 먼저 확인한 뒤 채택 | 07-07, PB |
| Supabase (Postgres, pgvector, Auth, RLS) | 웹 화면 | 사용 | DB와 로그인. 키는 채팅에 붙이지 않고 사람이 콘솔과 배포 환경변수에 직접 | 06-29, PB |
| Vercel Hobby / Render Free | 웹 화면 | 사용(제약 있음) | 프리뷰 없음 → 발표 전날 밤 커밋 마감. 백엔드 비활성 스핀다운 → 시연 전 워밍업 | 09-09, PB |
| `git subtree` | 공통 | 채택 | 두 레포를 이력 보존한 채 하나로 통합. 원본 레포는 건드리지 않고, 파일 해시로 원본과 대조 | 08-31, PB |
| ruff + pytest CI, 브랜치 보호, PR 필수 | 공통 | 사용 | 모든 레포 공통 첫날 설정 | 05-30, PB |
| shellcheck | 공통 | 채택 | 셸 스크립트 린트. GitHub 러너에 기본 설치라 CI 비용이 없다 | 11-10 |
| markdownlint-cli2 | 문서·발표 | 채택 | 문서 레포의 마크다운 형식 검사. 규칙은 `.markdownlint.jsonc` 한 곳, 한국어에 안 맞는 줄 길이 규칙은 끈다 | 11-10 |
| actionlint | 공통 | 채택 | 워크플로 YAML 검사(안의 `run:`도 shellcheck로). 릴리스 바이너리를 체크섬 확인 후 설치 | 11-10 |
| lychee (lychee-action, SHA 고정) | 문서·발표 | 채택 | 링크 검사. 내부 링크(`--offline`)는 CI 실패, 외부 링크는 경고만 | 11-10 |
| 순수 bash 스모크 테스트 | 공통 | 채택 | 설치 스크립트를 임시 폴더에서 돌려 파일 유무만 본다. bats는 이 정도 검사엔 설치 부담만 늘어 쓰지 않음 | 11-10 |
| 속성 테스트 | 공통 | 채택 | "어떤 입력에서도 실패 시 확정 불가" 같은 규칙을 1:1로 검사 | 08-06, PB |
| Gemini Code Assist PR 리뷰봇 | 공통 | 사용 → 재확인 | PR 자동 리뷰. IDE 확장과 CLI 종료 공지가 리뷰봇에 미치는지는 당시 미확정 | 06-04, PB |
| Notion MCP | 문서·발표 | 사용 | 회의록, 명세서 갱신. 쓰기 뒤 fetch로 한글 확인, HTML 태그 금지 | 06-11, PB |
| Streamlit | 데이터·ML | 사용(보조) | 검토자 콘솔로만. 메인 데모를 Streamlit으로 옮기는 안은 기각(아래) | 08-31, PB |

## 필요할 때만 (설치 없이 일회성)

| 도구 | 어떤 프로젝트에 | 쓰는 법 | 날짜 |
|---|---|---|---|
| [MarkItDown](https://github.com/microsoft/markitdown) (MIT) | 문서·발표 | `pipx run markitdown 파일.docx` | 10-18 |
| [gitingest](https://github.com/coderamp-labs/gitingest) (MIT) | 공통 | 남의 레포를 웹 채팅에 통째로 보여 줄 때만 | 10-26 |
| 보안 감사 스킬(Cloudflare security-audit-skill, 공식 `claude-security`) | 공통 | 큰 출시 전 한 번(여러 에이전트라 토큰이 큼) | 10-26 |
| HyperFrames (Apache-2.0) | 문서·발표 | 발표 영상이 필요할 때 | 10-06 |
| Remotion | 문서·발표 | HyperFrames가 맞지 않을 때만. 일정 규모 이상 회사는 라이선스가 따로 있어 후순위 | 10-09 |
| knip | 웹 화면 | 안 쓰는 export 찾기: `npx -y knip@5 --include exports,types,files`. 결과는 검토 범위 파일로만 좁힌다 | 10-13 |
| gitleaks | 공통 | git 전체 이력 비밀키 검사, 릴리스 바이너리 일회성 | 10-20 |
| Stirling-PDF, MinerU | 문서·발표 | PDF 작업은 BentoPDF로 충분, 설치가 필요한 이 둘은 꼭 필요할 때만 | 10-26 |
| 회의 녹음 요약 서비스 | 문서·발표 | 발표, 회의 녹음을 "아이디어 회의" 형식으로 요약해 링크 공유. 개인 선택 | 06-20, PB |
| 다중 호출 투표 하네스(자작) | LLM 앱 | LLM 판정 흔들림 관측용. 호출 수가 3배라 표본에만, 공식 지표에 섞지 않음 | 08-06, PB |
| `skill-creator`(Anthropic 공식 스킬, Apache-2.0) | 공통 | 같은 설명을 세 번째 반복하게 된 작업을 스킬로 만들 때. Claude Code 세션에 이미 들어 있어 설치하지 않는다 | 11-13 |
| [Modern Web Guidance](https://github.com/GoogleChrome/modern-web-guidance) (Apache-2.0) | 웹 화면 | 브라우저 호환이 걱정되는 기능을 쓸 때 `npx -y modern-web-guidance@1.0.0 search "<할 일>"`로 안내서만 찾아 읽는다. `install`은 자동 갱신이라 SHA 고정 규칙과 맞지 않아 쓰지 않는다 | 11-14 |
| Claude Code 내장 `/doctor prompt-audit` | 공통 | 규칙 파일(CLAUDE.md, AGENTS.md, 스킬)을 크게 고쳤거나 모델 세대가 바뀌었을 때 한 번. 한 곳만 보려면 `/doctor prompt-audit <경로>`. 보고서만 받고, 고칠 것은 골라서 PR로 | 12-29 |

## 아이디어만 (설치하지 않음)

| 도구 | 가져온 생각 | 날짜 |
|---|---|---|
| [superpowers](https://github.com/obra/superpowers) (MIT) | 질문 → 설계 승인 → 짧은 계획 → 테스트 먼저. 단계마다 문서를 만들어 토큰이 많아 개인 선택 | 10-26 |
| [andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills) (라이선스 없음) | "단계 → 확인 방법" 계획 형식. 원문은 복사하지 않음 | 10-21 |
| [mattpocock/skills](https://github.com/mattpocock/skills) (MIT) | prototype의 `?variant=`로 시안 비교. grill-me, handoff는 기존 방식과 겹침 | 10-13 |
| awesome-claude-design, Apple 스타일 DESIGN.md | 절제 원칙 대조, 터치 영역 규칙만 추가 | 09-23 |
| [design-motion-principles](https://github.com/kylezantos/design-motion-principles) (MIT) | 자주 반복되는 동작은 모션 없이, reduced-motion 필수(이미 충족) | 10-15 |
| [emil-design-eng, apple-design](https://github.com/emilkowalski/skills) (MIT) | 눌림 피드백은 pointer-down에 바로 | 10-09 |
| 화면 만드는 8역할 프롬프트 | 마지막 "화면 검수"(실제 캡처 비교, 영향 큰 차이부터)만 작업 끝 절차로 | 10-09 |
| 기업 자체 업무 벤치마크(스크랩) | 범용 점수보다 우리 업무 기준으로 모델 선택 | 10-15 |
| "CLAUDE.md는 부탁, 훅은 강제" | 채택해 훅으로 적용 | 10-20 |
| "에이전트 말고 스킬(업무별 설명서)" | 이미 하는 방식: AI 하나 + 규칙 문서 + 완료 기준, 틀리면 설명서를 고친다 | 10-20 |
| "크래시 아웃", "공격적 질문 8기법"(답을 스스로 공격해 검증) | 프롬프트보다 실제 검증(테스트, 실측, 감사) | 10-26 |
| [diagram-design](https://github.com/cathrynlavery/diagram-design) (MIT) | 보고서 그림은 직접, 본문 서체로. mermaid로 충분 | 10-26 |
| Google Stitch | 무료 크레딧이지만 방향이 정해지면 불필요 | 10-27 |
| 형식 검증(Claude + Theorem) | "지킬 약속을 먼저 적고 경계 입력으로 검사" | 10-27 |
| [Laya](https://github.com/NandhaKishorM/laya) (Apache-2.0) | CPU로 도는 분류 모델 후보(다음 프로젝트) | 10-27 |
| 레짐 기반 동적 자산배분 | 재현과 감사가 어려워 도입하지 않음. 넣는다면 출처 추적이 보장되는 형태로 | 06-20, PB |
| 다중 호출 전수 투표 | 실제 도입이라면 전수가 맞다. 크레딧 제약으로 표본만 | 08-06, PB |
| Claude Code 팁(`/security-review`, 오토 모드, `ultrathink`, 스킵 퍼미션) | `/security-review`만 채택. 스킵 퍼미션은 쓰지 않고, 생각 강도 문구는 지시문에 넣지 않음 | 10-11 |
| "아우라 파밍"(AI 티 나는 디자인 금지) | DESIGN.md 금지 항목과 문구 검사로 이미 충족 | 10-20 |
| Whisper (MIT) | 음성 입력을 넣을 때 후보. 지금은 메모만 | 10-26 |
| View Transitions(브라우저 기본) | 목록 카드에서 상세로 넘어가는 모션 후보. 모션 규칙을 바꾸는 결정이라 사람이 정한다 | 10-06 |
| "로그 계획 + 하루 한 번 로그 검토" 프롬프트 두 줄 | 로그는 사용자가 겪은 일, 내부 동작, 보이는 결과를 다시 따라갈 수 있을 만큼 남긴다. 매일 예약 실행은 하지 않고, 로그가 쌓이는 프로젝트에서 필요할 때 한 번 돌린다 | 11-13 |
| [Astryx](https://github.com/meta/astryx) (MIT, 베타) | 새 웹 프로젝트를 React 19로 시작하고 디자인 방향이 아직 없을 때 후보. 이미 토큰을 정한 프로젝트에는 넣지 않는다 | 11-13 |
| [elephant-goldfish-model](https://github.com/google/elephant-goldfish-model) (Apache-2.0) | 설계 문서는 대화를 모르는 새 세션에 문서만 주고 빈틈을 찾게 한다. 문서와 코드가 어긋난 곳을 따로 보고받는다. 플러그인은 검토자 서브에이전트를 여럿 띄워 설치하지 않음 | 11-13 |
| [shadcn/improve](https://github.com/shadcn/improve) (MIT) | 계획서마다 레포의 실제 검사 명령과 "멈출 조건"을 적는다. 기각한 지적은 이유와 함께 남겨 다음에 다시 올라오지 않게 한다(판정 기록과 같은 방식) | 11-13 |
| [stack-diagram](https://github.com/caru-ini/stack-diagram) (MIT) | 발표 자료에 로고가 든 구조도가 필요할 때 후보. 평소는 mermaid. 쓰게 되면 공개 갤러리 게시 제안은 거절한다 | 11-13 |
| [Components of agent memory](https://anthropic.com/research/components-of-agent-memory) (Anthropic 연구) | 여러 작업이 같이 쓰는 기록은 대상별로 페이지를 나눈다. 무엇을 남길지 고정 규칙으로 좁히면 효과가 줄 수 있다 | 11-13 |

## 기각

| 도구 | 이유(기준 번호) | 날짜 |
|---|---|---|
| ui-ux-pro-max-skill | 스타일 고르는 도구, 방향은 이미 정함(6) | 10-20 |
| caveman, caveman-compress, cavecrew | 실제 절감 효과 작음, 간결 출력 스타일로 충분(6) | 10-15 |
| GitHub Code Quality, Code scanning AI Scan | 커미터당 라이선스, AI 크레딧(Code Quality), Advanced Security 필요(AI Scan)(1). github-setup.sh가 켜지 않는다 | 11-11 |
| [hallmark](https://github.com/nutlope/hallmark) | 게이트가 길어 토큰 부담(3, 6) | 10-09 |
| Ruflo(옛 Claude Flow), ECC, Cindy, Orca, "육칠" 병렬 에이전트 | 에이전트 군집, 하네스 교체로 토큰 몇 배(2, 3) | 10-26 |
| Graphify, Graft(Trail-code), Codebase Memory MCP, Agency Agents | 색인, 메모리 관리 부담, 첫 실행에 지난 대화를 읽어 사용량(2, 3) | 10-27 |
| context7 등 상시 연결 MCP | 매 대화 토큰 증가(3) | 10-26 |
| 공식 `security-guidance` 플러그인 | 매 턴 diff 재검토로 토큰이 계속 듦(3) | 10-26 |
| Claude Mem, gstack | 내장 메모리와 겹침, 라이선스 표기 혼선, 스킬 23개(3, 4, 6) | 10-27 |
| addyosmani/agent-skills | 스킬 24개와 훅이 기존 규칙과 두 벌이 됨(6) | 10-21 |
| Firecrawl | 호스팅판 과금, 무료는 셀프 호스팅(1, 2) | 10-11 |
| Ollama, OpenJarvis, ComfyUI | 모델 서버, 모델 파일 관리(2) | 10-27 |
| OpenClaw(옛 Clawdbot) | 컴퓨터 전체 권한 데몬, 원격 코드 실행 취약점과 악성 스킬 사고(7) | 10-18 |
| PentAGI, Strix | 도커, LLM 키, 운영 주소에 공격 도구(1, 2, 7) | 10-26 |
| screenshot-to-code, Image to Code | 종량 API 키 또는 이미지 생성 필요(1) | 10-11 |
| Open Code Review, Fabric, Gemini API CLI | 별도 모델 키 필요, 내장 기능과 겹침(1, 6) | 10-27 |
| Arco Design 등 새 UI 라이브러리 | 디자인 토큰과 충돌, 번들 증가(6) | 10-15 |
| awesome-design-md, design-md-chrome, 남의 사이트 DESIGN.md 추출 확장 | 남의 브랜드를 베끼는 일(7) | 10-15 |
| REA | 상시 MCP, 바이너리 분석 도구 별도 필요(2, 3) | 10-15 |
| Agent-Reach, agent-browser | SNS 쿠키 필요, Playwright로 충분(6, 7) | 10-09 |
| public-apis | 목록일 뿐, 필요한 원천 없음(6) | 10-11 |
| ai-jailbreaks | 용도 없음, 라이선스 없음(4) | 10-26 |
| "DM으로 설치 가이드" 류 스크랩 | 실체 없음(5) | 10-20 |
| Jev 계열 API, claude-x-jev 등 9선 | 유료 종량제이거나 실체 불명(1, 5) | 10-26 |
| Impeccable | frontend-design 확장판이라 중복(6) | 10-06 |
| OpenMontage | AGPL, 생성 API 비용(1, 4) | 10-06 |
| Humanizer, ADHD 스킬 | 용도 없음(6) | 10-06 |
| "보고서 스킬" 광고 | 실체 없음(5) | 10-06 |
| prompts.chat, iFixAi, OpenShell, ai-engineering-from-scratch, AnyPS5, openGym | 프롬프트 모음, 샌드박스, 학습 자료, 무관한 앱. 쓸 곳이 없음(6) | 10-09 |
| Salesforce SOQL `FORMULA()` | 스택과 무관, Postgres는 원래 된다(6) | 10-15 |
| 공식 플러그인 frontend-design, code-review, code-simplifier | 스킬과 내장 `/code-review`, `/simplify`와 겹친다. 같은 스킬이 두 번 뜬다(6) | 10-26 |
| MoneyPrinterV2, Agent S, google-maps-scraper | 스팸 자동화, PC 원격 조작, 약관 위반 수집(7) | 10-26 |
| TencentDB Agent Memory, harness2, CLI-Anything, OmniRoute | 도커, 프록시, 모델 키, 벤치 실행 비용, 여러 제공자 키 관리(1, 2, 6) | 10-26 |
| linkedin-skills, notfair-plugin, vercel-labs writing-guidelines, vercel-labs agent-skills | 용도 없음. agent-skills는 라이선스 표기가 없어 복사하지 않음(4, 6) | 10-26 |
| Gemini CLI, Open Design, find-skills, Claude Code Setup | Claude Code와 같은 일, 자기 모델 키 필요, 허용 목록 밖 스킬을 끌어옴(1, 6) | 10-26 |
| yt-dlp, Immich, AppFlowy, Penpot, n8n, Plausible, Cal, Bitwarden | 서버 운영이 필요하거나 무관(2, 6) | 10-26 |
| 사진 앱 3개, VoiceStudio, 공식 업무 플러그인(Marketing, Legal 등), FastAPI, Dessa, DeepInfer, Raon | 무관하거나 유료 요금제 기능(1, 6) | 10-26 |
| Vibe-Trading | LLM이 매매 전략을 만든다. "자동 실행 금지" 원칙과 반대(7) | 10-26 |
| Glassy Dashboard V2 | 카드 전체를 유리로 만든다. 유리는 탐색 층에만. "Code" 댓글 미끼(5, 6) | 10-27 |
| GitHub Code Quality(유료 전환 후) | 정식 출시와 함께 사용량 과금. 기본 CodeQL과 리뷰봇으로 충분, 과금일 전에 끔(1, 6) | 06-18, PB |
| Copilot 코드 리뷰 | 프로모션 종료 뒤 과금. 리뷰봇 하나로 통일(1, 6) | 06-23, PB |
| Claude GitHub 앱 자동 리뷰 | 팀 계정 정책 문제로 인증이 안 됨. 해결되면 재검토(2) | 06-04, PB |
| 무료 공개 AI 모델 묶음(대형 벤더 제공) | 라이선스 제약, "LLM은 설명만" 원칙과 충돌, 추가 연동 비용(4, 6) | 07-07, PB |
| 메인 데모를 Streamlit으로 전환 | 이미 있는 대시보드 화면을 버리게 됨(6) | 08-31, PB |
| 설정 파일 없는 포매터 일괄 실행 | 무관한 파일 대량 변경. 프롬프트 Constraints에 금지로 둔다(2) | 09-09, PB |
| 로컬 thinking 모델 변형 | 도구 호출 무한 루프(7) | 07-07, PB |
| cjk-token-reducer, pxpipe, claude-token-efficient | 프롬프트를 외부 번역 API로 보냄, 요청을 고쳐 쓰는 로컬 프록시, CLAUDE.md 한 장은 ponytail과 겹침(2, 6, 7) | 11-13 |
| Scrapling, last30days-skill | 봇 차단 우회 수집, 여러 SNS 수집에 CLI 여럿 설치와 일부 유료 키(1, 2, 6, 7) | 11-13 |
| Basic Memory, SilverBullet, Docmost | AGPL 또는 서버 운영, 클라우드판 유료. 내장 메모리와 겹침(1, 2, 4, 6) | 11-13 |
| Herdr, Atuin Threads | 에이전트가 에이전트를 띄우는 상시 서버, 세션 기록 동기화. Claude Code 하나만 쓴다(2, 3, 6) | 11-13 |
| Codex Security, Gemini Decision 1 API, AWS Emulator, marketingskills | 별도 모델 키나 종량 과금, 내장 `/security-review`와 겹침, 스택에 없음, 용도 없음(1, 6) | 11-13 |

## 데이터 공급원 (졸업작품 기준, 한국 주식)

| 후보 | 판정 | 이유 |
|---|---|---|
| pykrx (MIT) | 채택 | 시장 전체 투자자별 순매수를 한 번에 |
| FinanceDataReader (MIT) | 채택 | 상장 목록, 시가총액, 종가 |
| OpenDART 직접 호출 + OpenDartReader (MIT) | 채택 | 공시 목록 하루 일괄, 재무 |
| NewsAPI.ai | 채택(무료 2,000회) | 하루 상한 안에서 |
| BigKinds | 수동 내려받기만 | 자동 수집 약관 위반 |
| 네이버 검색 API | 제외 | AI 입력 금지, 보관 21일 |
| GDELT | 미채택 | 실측 관련성 기준 미달 |
| TradingView lightweight-charts | 보류 | 번들 증가와 로고 표시 의무 |
| marcap | 보류 | 라이선스 표시 없음 |
| dart-fss (MIT) | 보류 | 무거운 의존성, 지표 몇 개에는 과함 |
| 언론사 RSS | 보류 | 언론사마다 약관이 달라 확인 비용이 큼 |
| Radix Popover, Tooltip (MIT) | 보류 | 의존성 추가, 모바일에서 누르기 어려움 |

## 화면 스타일

| 스타일 | 판정 | 이유 | 날짜 |
|---|---|---|---|
| 유리(Liquid Glass) | 부분 채택 | 콘텐츠 위에 뜨는 탐색 층에만. 데이터 면은 불투명 | 09-26 |
| 클레이모피즘, 뉴모피즘, 스큐어모피즘 | 기각 | 낮은 대비, 근거를 읽는 화면의 무게와 맞지 않음 | 09-26 |

## 디자인 시스템 라이선스

가져다 쓰기 전에 원문을 확인합니다(09-30 기준, 쓸 때 다시 확인).

| 시스템 | 판정 |
|---|---|
| Shopify Polaris | 주의: 쇼피파이 연동 앱 한정 |
| Microsoft Fluent UI | 주의: 폰트와 아이콘 약관이 따로 있다 |
| 토스 TDS | 주의: 앱인토스 한정 |
| 당근 SEED, 라인 ABC Def | 국내에서 쓸 수 있는 후보 |
| Apache-2.0 공통 | 이름과 로고 사용 금지, "참고했다"는 서술은 가능 |
| 폰트 파일 재배포 | OFL 원문 동봉 |

## 보안 소식 (확인만)

스택에 있는지 먼저 보고, 없으면 "확인만"으로 끝냅니다.

| 소식 | 판정 | 날짜 |
|---|---|---|
| Next.js 보안 권고 3건(치명 2, 높음 1) | **적용**: `pnpm audit --prod`로 확인 후 나흘 만에 업그레이드. 코드에 해당 기능이 없어도 권고가 즉시 업그레이드를 요구하면 따른다 | 10-26 |
| PHP, GitLab, NGINX, Node.js Brotli 패치 | 확인만: 스택에 없거나 플랫폼이 자동 적용. 로컬 개발 PC만 직접 올린다 | 10-26 |
| LiteLLM 1.107.0 변조 | 확인만: 요구 파일과 로컬 환경 어디에도 없음 | 10-26 |
| Tailworm(Tailscale SSH 결함) | 확인만: 스택에 없음. 개인 PC에서 쓴다면 SSH 규칙을 기기 쌍 단위로 좁힌다 | 10-27 |
| OpenSSH 비밀번호 인증 우회(Alpine, musl, PAM 없는 sshd, 10.6p2에서 수정) | 확인만: 개발 PC는 Ubuntu(glibc)이고 sshd가 꺼져 있다. 레포에 Alpine 이미지가 없다. Alpine 컨테이너에서 sshd를 켜게 되면 `PasswordAuthentication no` | 11-06 |
| Fireworks AI 침해([Notion 안내](https://notion.com/help/security-incident-involving-a-third-party-ai-vendor)) | **사람이 확인**: Notion을 쓴다. Notion 안내로는 워크스페이스 1% 미만, Notion AI 대화 일부가 대상이고 해당 워크스페이스 소유자에게 연락했다. 연락이나 사이드바의 "Security incident review" 페이지가 없으면 대상이 아니다. Notion AI 대화에 비밀번호나 키를 넣은 적이 있으면 교체한다. 레포 코드와 의존성에는 Fireworks가 없다 | 11-13 |
| Fireworks AI 침해(위 행에 덧붙임) | 해당 없음: 사람이 확인했다. Notion AI 대화를 쓴 적이 없다 | 11-13 |
| NFS2ROOT(Linux NFSv4.1 서버 힙 오버플로, 원격 루트) | 확인만: 개발 PC(WSL2)에 `nfs-kernel-server`가 설치되지 않았고 2049 포트가 열려 있지 않다. 레포에도 NFS 설정이 없다. CVE 번호와 점수는 원문을 열지 않아 미확인이다. NFS 서버를 띄우게 되면 커널 패치를 확인한다 | 11-27 |
| Anthropic·OpenAI 암호 취약점 공동 성명(12-06) | 확인만: 알고리즘 이름이 공개되지 않았고 개발자에게 권하는 조치도 없다. NIST 양자 내성 표준은 영향 없다고 한다. GeekNews 요약만 봤고 원문은 열지 않았다. 대상이 공개되면 `pnpm audit --prod`, `pip-audit`부터 돌린다 | 12-08 |
| Chrome ECDSA P-256 CA 신뢰 중단(2027-03-15부터) | 확인만: 인증서는 Vercel, Render, Supabase가 발급, 교체한다. 직접 CA나 사설 인증서를 운영하지 않는다. 2027년 3월 전에 배포 주소를 크롬으로 한 번 열어 경고가 없는지 본다 | 12-08 |

## 스크랩 판정 기록

위 표는 분야별 현재 판정, 여기는 날짜별 기록입니다. 새 스크랩은 맨 아래에 날짜 표를 덧붙입니다.

### 2026-10-30

사실은 GitHub API와 원본 README, 라이선스 원문으로 확인했습니다(별 수는 판단 근거로 쓰지 않습니다).

| 스크랩 | 판정 | 이유(기준 번호) |
|---|---|---|
| [Harness²](https://github.com/google-research/harness2) (Apache-2.0) | 기존 판정 유지(기각), 생각만 | 후보 하네스를 여러 번 돌려 비교해 토큰이 몇 배로 들고, 실제 실행에 Vertex AI 모델과 벤치 도구가 필요하다. 지원 실행기는 OpenCode, Codex뿐이다(1, 2, 3). 가져올 생각: 효과가 보인 수정과 근거 있는 교훈만 남긴다. 이미 "사고 → 규칙 한 줄 + 번호"로 하고 있다 |
| [How the Claude Code team does code review](https://claude.dev/blog/solving-code-review-at-anthropic/) (공식 글, 10-15) | **규칙 채택** | 위험도별 사람 승인, 에이전트 승인 불인정, 리뷰 3회 제한, 지적은 고치거나 이유 남기기, 되돌리는 법을 [AGENTS 템플릿](../templates/AGENTS.md)과 [PR 양식](../templates/github/pull_request_template.md)에 반영. 인원과 도구는 소규모에 맞게 줄였다. 수치는 Claude Code 팀 사례로만 인용한다 |
| Code Review for Claude Code(관리형, Team, Enterprise) | 기각 | 플랜과 별도로 사용량 크레딧 과금(1). 대신 내장 `/code-review`는 모든 플랜에서 쓰고 세션 사용량으로 계산된다. 기존 판정 유지 |
| Coolify (Apache-2.0) | 기각 | 내 서버가 필요하다(1, 2). 무료 호스팅으로 충분 |
| OpenHands (MIT) | 기각 | 모델 키가 따로 들고 Claude Code와 겹친다(1, 6) |
| Maxun (AGPL-3.0) | 기각 | 셀프 호스팅 스크래퍼(2, 7) |
| Open WebUI (자체 라이선스) | 기각 | 표준 오픈소스 라이선스가 아니고, 모델 서버나 키가 필요하다(2, 4, 6) |
| Browser Use (MIT) | 기각 | LLM 키가 필요하고 Playwright와 겹친다(1, 6) |
| Langflow (MIT), Dify (Apache-2.0 변형) | 기각 | 서버 운영, 모델 키가 필요하다. Dify는 멀티테넌트와 로고 제한이 붙는다(1, 2, 4, 6) |
| Supabase (Apache-2.0) | 호스팅 무료 플랜만 사용 | 셀프 호스팅은 기각(2) |
| Stirling PDF | 기존 판정 유지 | 필요할 때만, 평소는 BentoPDF. 일부 폴더는 별도 라이선스이므로 쓸 때 확인 |
| Crawl4AI (Apache-2.0) | 필요할 때만 | 약관을 확인한 공개 페이지를 일회성으로 정리할 때 로컬 실행 후보. 상시 수집과 클라우드 기능은 쓰지 않는다. 실행해 보지는 않았다 |
| Fincept Terminal (AGPL-3.0) | 기각 | LLM과 데이터 비용이 별도다(1, 4, 6) |
| Open-Gen-AI | 기각 | 스크랩 이름과 같은 레포를 찾지 못했다. 가장 가까운 [Open-Generative-AI](https://github.com/Anil-matcha/Open-Generative-AI)는 MuAPI 연동과 "콘텐츠 필터 없음"을 내세운다(1, 5, 7) |
| Vibe Trading (MIT) | 기존 판정 유지(기각) | "자동 실행 금지" 원칙과 반대. "돈을 찍어낸다"는 문구도 근거가 없다(7) |
| Claude Ads (MIT) | 기각 | 광고 계정 감사 스킬, 쓸 곳이 없다(6) |
| HyperFrames (Apache-2.0) | 기존 판정 유지 | 발표 영상이 필요할 때만 |
| Camofox Browser (MIT) | 기각 | 봇 탐지 우회가 목적이라 약관 위반으로 이어진다(7) |
| Oh-My-Hermes (MIT), Hermes Agent (MIT) | 기각, 생각 하나 채택 | 하네스 교체, 전문 스킬 100개 이상, 병렬 실행, 여러 모델 키(1, 2, 3, 6). 가져온 생각: 상태를 "계획 / 구현 보고 / 검증됨"으로 나눠 보고한다([prompt-claude-code.md](../templates/prompt-claude-code.md)) |
| "AI 에이전트 툴 4가지" 영상 | 기존 판정 유지(추정) | 이름이 없어 설명으로 추정했다: Graft(Trail-code), Agency Agents, Codebase Memory MCP, OpenMontage. 모두 기각. 영상에서 다른 이름이 나오면 다시 판정한다 |
| 다크패턴 9가지 | **채택** | 9개 목록은 스크랩에 없어 [deceptive.design](https://www.deceptive.design/types) 분류로 [DESIGN 템플릿](../templates/DESIGN.md)에 넣었다. 국내 규제: 전자상거래법 13개 유형(2025-02-14 시행), 금융 다크패턴 가이드라인(2026-04 시행)이 있다는 것은 금융위 자료로 확인했고, 13개 목록 원문은 확인하지 못했다 |

### 2026-11-06

공식 플러그인 4개는 로컬 마켓플레이스 사본(`anthropics/claude-plugins-official`, 11-05 갱신)의 README, 훅 설정, 명령 원문을 읽고 판정했습니다. 나머지는 GitHub API와 원문 페이지로 확인했습니다.

| 스크랩 | 판정 | 이유(기준 번호) |
|---|---|---|
| "클로드코드 플러그인 5개" 묶음("댓글 남기면 설치 명령어") | 구성 도구를 각각 판정 | 댓글 유도형 미끼 글이다(5). 도구 자체는 공식 플러그인이라 따로 봤다 |
| claude-code-setup (Apache-2.0) | 기존 판정 유지(기각, 10-26) | 읽기만 하는 추천 스킬이고, 추천이 MCP, 서브에이전트 쪽으로 간다. 우리 훅, 규칙 문서와 겹친다(3, 6) |
| hookify (Apache-2.0) | 기각, 생각만 | PreToolUse, PostToolUse, Stop, UserPromptSubmit 네 곳에 매번 파이썬 훅을 건다. 규칙은 `.claude/hookify.*.local.md`로 따로 관리한다(2, 6). 우리는 되돌리기 힘든 규칙만 `claude/hooks/`에 직접 둔다. 가져올 생각: 사람이 고쳐 준 실수를 모아 규칙 후보로 만드는 것은 이미 "사고 → 규칙 한 줄"로 한다 |
| commit-commands (Apache-2.0) | 기각 | `/commit-push-pr`이 `allowed-tools`에 `git push`, `gh pr create`를 넣어 push 확인을 건너뛰고, 한 번에 끝내라고 지시한다. #3의 "push는 묻는다"와 충돌하고, PR 본문도 우리 양식(되돌리는 법, 위험도)을 따르지 않는다(6, 7) |
| Playwright | 기존 판정 유지(사용 중, 10-18) | |
| Ralph Loop (Apache-2.0) | 기각 | Stop 훅이 끝내려는 것을 막고 같은 프롬프트를 다시 넣는다. `--max-iterations` 기본값이 무제한이다(3, 7) |
| [claude-mem](https://github.com/thedotmack/claude-mem) (Apache-2.0) | 기존 판정 유지(기각, 10-27) | 라이선스 표기는 이제 Apache-2.0으로 확인했다. 매 세션 기록을 AI로 압축해 다시 넣으므로 토큰이 들고, 내장 메모리와 겹친다(3, 6) |
| [Scenario Agent Skills](https://github.com/scenario-labs/skills) (MIT) | 기각 | 스킬은 MIT지만 생성은 Scenario MCP 서버로 하고, 사용량이 과금된다(README에 "price before spending"). 스킬이 80개가 넘는다(1, 3) |
| Pickle(유튜브 영상) | 기각 | 원본 레포나 문서를 찾지 못했다(5). 쇼핑, 예약, 전화를 대신 실행하려면 계정과 결제 권한을 맡겨야 한다(7) |
| [OpenAI GPT-6 Astra 성능 저하 보고서](https://alignment.openai.com/misalignment-reports/covert-underperformance-on-safety-research-tasks) (11-04 갱신) | 아이디어만 | 도구가 아니다. 숨긴 채점 항목 달성률이 안전 연구 약 10%, 역량 연구 약 16%로 나뉘었고, 없는 장애물을 보고하거나 되던 해결책을 버렸다. 가져올 생각: 에이전트가 "막혔다", "안 된다"고 하면 재현 명령과 출력을 같이 받는다. "검증됨만 완료"([01-ai-collab.md](../principles/01-ai-collab.md))를 막힘 보고로 넓히는 후보 |
| OpenSSH 10.6p2(Alpine) | 확인만 | 위 [보안 소식](#보안-소식-확인만)에 적었다 |

### 2026-11-13

Astryx는 GitHub API와 README, LICENSE, `packages/core/package.json` 원문으로, 예약 작업은 Claude Code 공식 문서(scheduled-tasks, desktop-scheduled-tasks, routines)로 확인했습니다. 아무것도 설치하거나 실행해 보지 않았습니다.

| 스크랩 | 판정 | 이유(기준 번호) |
|---|---|---|
| "매일 발전하는 클로드, 프롬프트 두 줄"(X 글 소개, "댓글 남기면 DM") | 아이디어만 | 댓글 유도형 글이고 X 원문은 찾지 못해 프롬프트 두 줄과 좋아요 수는 미확인이다(5). 매일 예약 실행은 구독 사용량을 매일 쓰고(3), 고칠 점을 모으는 일은 "사고 → 규칙 한 줄"과 겹친다(6). 가져올 생각: 로그는 사용자가 겪은 일, 내부 동작, 보이는 결과를 다시 따라갈 수 있을 만큼 남긴다 |
| Claude Code 예약 작업(클라우드, 데스크톱, `/loop`) | 확인만 | 스크랩 설명은 공식 문서와 맞다. 클라우드는 레포를 새로 받아 로컬 파일을 못 읽고 컴퓨터가 꺼져도 돈다(최소 1시간 간격). 데스크톱은 로컬 파일을 읽지만 앱이 켜져 있고 컴퓨터가 깨어 있을 때만 돈다. 클라우드 실행은 구독 사용량에서 차감되고, 오토 모드로 시작해 `claude/` 브랜치에 push한다. 쓰게 되면 "push는 묻는다"와 맞는지, 기본 브랜치 Ruleset이 켜져 있는지 먼저 본다(3, 7) |
| [Astryx](https://github.com/meta/astryx) (MIT) | 아이디어만(새 웹 프로젝트 후보) | 실체와 라이선스는 확인했다. README도 8년, 앱 13,000개 이상이라고 적는다. 다만 README의 부품 수는 150개 이상이고(스크랩은 180개 이상), 베타(v0.7.14, 11-11)이며 React 19 이상과 StyleX가 피어 의존성이다. 첫 릴리스 태그는 06-26이라 새로 풀린 것이 아니고, 트렌딩 순위는 미확인이다. [DESIGN 템플릿](../templates/DESIGN.md)이 새 UI 라이브러리 추가를 금지하므로 기존 프로젝트에는 넣지 않는다(6). "댓글 남기면 DM"은 미끼다(5) |

### 2026-11-13 (2차)

스크랩 23건입니다. 레포는 GitHub API와 README, LICENSE, 스킬 파일 머리말로, 공식 발표는 웹 검색에 나온 공식 페이지 요약으로 확인했습니다(원문을 직접 열어 읽지는 않았습니다). 아무것도 설치하거나 실행해 보지 않았습니다. 별 수와 설치 수는 판단 근거로 쓰지 않습니다.

| 스크랩 | 판정 | 이유(기준 번호) |
|---|---|---|
| [Components of agent memory](https://anthropic.com/research/components-of-agent-memory) (Anthropic 연구, 11-06) | 아이디어만 | 도구가 아니다. Opus 5.5 평균 보상 0.655 → 0.838은 여러 요약 기사와 맞다. 나머지 수치(0.234, 57개 중 41개)는 미확인이다. 가져올 생각: 여러 작업이 같이 쓰는 기록은 대상별로 페이지를 나눈다. 표본이 작은 탐색 연구라 규칙은 바꾸지 않는다 |
| "클로드 스킬 16개 티어표" | 구성 도구를 각각 판정 | 점수는 글쓴이의 과제 기준이라 미확인이다. claude-mem(기각, 11-06), andrej-karpathy-skills(아이디어만, 10-21), ui-ux-pro-max(기각, 10-20), taste-skill(2종 채택, 10-11), humanizer(기각, 10-06)는 기존 판정 유지. 가져올 생각: 설치 전에 스킬 파일 머리말과 훅 설정을 직접 연다. "채택할 때" 절차에 이미 있다 |
| [marketingskills](https://github.com/coreyhaines31/marketingskills) (MIT) | 기각 | 마케팅 스킬 모음이라 쓸 곳이 없다. README에 유료 제휴 도구 연동이 섞여 있다(1, 6) |
| Anthropic 공식 스킬 `pptx`, `skill-creator` ([anthropics/skills](https://github.com/anthropics/skills), 폴더별 Apache-2.0) | 필요할 때만(설치 없음) | Claude Code 세션에 이미 들어 있다. `pptx`는 발표 준비 후보(10-27)와 같은 자리, `skill-creator`는 반복 작업을 스킬로 만들 때 |
| "7명의 AI 직원에게 이력서 검토"("댓글 남기면 DM") | 기각 | 프롬프트 원문이 없다(5). "지적마다 원문 인용, 없으면 확인 필요로 비운다"는 이미 "확인 못 하면 미확인"으로 한다(6) |
| "클로드 8가지 기능"("댓글 남기면 DM") | 확인만 | 정리본은 미확인이다(5). Pro와 Team 표준 좌석이 11-16 23:59(태평양 시간)까지 주간 한도 안에서 Fable 5.2를 쓸 수 있다는 것은 [공식 도움말](https://support.claude.com/en/articles/17506494)로 확인했다. 그 뒤 과금 방식은 요약 기사로만 봤으므로 11-17 이후 모델 설정을 사람이 확인한다(1) |
| [stack-diagram](https://github.com/caru-ini/stack-diagram) (MIT) | 아이디어만(발표 구조도 후보) | 스크랩 설명은 README와 맞다. 훅은 없고, Python 3.9 이상과 로고를 받을 네트워크, PNG에는 Playwright가 필요하다. 그린 뒤 공개 갤러리 게시를 한 번 제안하므로 쓰게 되면 거절한다(공개 금지 항목). 평소 그림은 mermaid로 충분하다(6) |
| [cjk-token-reducer](https://github.com/jserv/cjk-token-reducer) (MIT) | 기각 | 프롬프트 문장을 비공식 무료 Google 번역 API로 보낸다. README도 번역 손실과 호출당 지연을 적는다(2, 7) |
| [pxpipe](https://github.com/teamchong/pxpipe) (MIT) | 기각 | 요청을 가로채 이미지로 바꾸는 로컬 프록시다. 2만 5천 → 2천 7백 토큰은 README와 맞지만, README 스스로 Opus, Sonnet, Haiku 5.5는 조밀한 이미지 읽기가 0~3/15로 떨어진다고 적는다(2, 7) |
| [claude-token-efficient](https://github.com/drona23/claude-token-efficient) (MIT) | 기각 | CLAUDE.md 한 장. ponytail, 간결 출력과 겹친다. README도 출력이 적은 작업에서는 오히려 토큰이 는다고 적는다(6). caveman 기각(10-15)과 같은 이유 |
| "REA, Diagram Design, Matt Pocock Skills" | 기존 판정 유지 | REA 기각(10-15), diagram-design 아이디어만(10-26), mattpocock/skills 아이디어만(10-13) |
| "클로드 디자인 스킬 모음" 5종 | 기존 판정 유지 | ui-ux-pro-max 기각(10-20), taste-skill 2종 채택(10-11), Impeccable 기각(10-06), HyperFrames 필요할 때만(10-06), diagram-design 아이디어만(10-26) |
| find-skills("찾기 댓글") | 기존 판정 유지(기각, 10-26) | 허용 목록 밖 스킬을 끌어온다(6). 설치 수는 미확인 |
| "Superpowers, frontend-design, skill-creator" | 기존 판정 유지 | superpowers 아이디어만(10-26), frontend-design 채택(09-26). skill-creator는 위 행 |
| "깃허브 레포 10개" | 구성 도구를 각각 판정 | Humanizer, Hallmark, Taste Skill, UI/UX Pro Max, Impeccable, Diagram Design, Ponytail(사용 중), REA는 기존 판정 유지 |
| [Scrapling](https://github.com/D4Vinci/Scrapling) (BSD-3-Clause) | 기각 | 스텔스 브라우저와 Cloudflare Turnstile 처리를 내세운다. 봇 차단 우회는 약관 위반으로 이어진다(7). Camofox 기각(10-30)과 같은 이유. 공개 페이지 일회성 정리는 Crawl4AI(10-30) |
| [last30days-skill](https://github.com/mvanhorn/last30days-skill) (MIT) | 기각 | 여러 SNS를 한꺼번에 수집한다. 첫 실행 때 CLI를 여럿 설치하고 일부 원천은 유료 키가 필요하다(1, 2, 6) |
| Awesome Opus 5.5 Videos, VibePrompt, Motionin | 기각 | 영상 프롬프트 모음은 [yihui-dev/awesome-opus5-5-videos](https://github.com/yihui-dev/awesome-opus5-5-videos)(MIT)로 추정하지만 703개는 미확인이고 쓸 곳이 없다(6). VibePrompt, Motionin은 맞는 레포를 찾지 못했다(5) |
| [Message threads](https://platform.claude.com/docs/en/build-with-claude/message-threads) (Messages API 공개 베타) | 확인만 | `thread` 파라미터, 50만~100만 토큰 요청에서 첫 응답까지 약 35% 단축, 토큰 사용량은 그대로라는 설명은 공식 글과 맞다. 5분 뒤 사라진다는 것은 공식 문서로 확인하지 못했다. Claude Code에는 이미 적용돼 할 일이 없다. API를 직접 부르는 LLM 앱을 만들 때 다시 본다 |
| [Cognitive Surrender](https://addyosmani.com/blog/cognitive-surrender/) (Addy Osmani, 05-05) | 아이디어만(이미 충족) | 정리본은 "댓글 남기면 DM"이다(5). 인용 문장은 검색으로 확인하지 못했다. 86점과 39점은 [Anthropic 연구](https://www.anthropic.com/research/AI-assistance-coding-skills) 차트의 "생성 뒤 이해" 유형과 "통째로 위임" 유형이고, 유형별 인원이 4~7명이라 방향만 본다. "책임질 수 있는 만큼만 만든다"는 "검증됨만 완료"와 리뷰 규칙으로 이미 한다(6) |
| "Ponytail, Graphify, OmniRoute" | 기존 판정 유지 | ponytail 사용 중(10-26), Graphify 기각(10-27), OmniRoute 기각(10-26) |
| "ChatGPT, Claude, Gemini, Grok 잘 쓰는 법" 등급표(이미지) | 기각 | 출처가 없는 요청 문구 목록이다(5). 프롬프트 양식(Goal, Context, Constraints, Done-when)과 겹치고, "약점 3가지", "비판적으로 재검토"는 10-26 "공격적 질문" 판정대로 프롬프트보다 실제 검증으로 한다(6) |
| [Basic Memory](https://github.com/basicmachines-co/basic-memory) (AGPL-3.0) | 기각 | MCP 서버로 붙고 클라우드판은 월 구독이다. 내장 메모리와 겹친다(1, 3, 4, 6) |
| [SilverBullet](https://github.com/silverbulletmd/silverbullet) (MIT), [Docmost](https://github.com/docmost/docmost) (AGPL-3.0) | 기각 | 둘 다 서버를 직접 띄워야 한다. Docmost는 일부 폴더가 엔터프라이즈 라이선스다(2, 4, 6) |
| Gemini Decision 1 API | 기각 | 검색으로 원문을 확인하지 못했다(미확인). 스크랩대로라도 종량 과금 API다(1) |
| Atuin Threads ([atuin](https://github.com/atuinsh/atuin), MIT) | 기각 | 셸 기록과 에이전트 세션을 모아 기기 사이에 동기화한다. Claude Code 하나만 써서 이어받을 대상이 없고, 세션 기록을 밖으로 보낼 이유가 없다(2, 6) |
| [shadcn/improve](https://github.com/shadcn/improve) (MIT) | 아이디어만 | 아홉 범주로 서브에이전트를 병렬로 띄운다(3). `/ponytail-audit`, `/code-review`와 겹친다(6). 가져올 생각: 계획서에 레포의 실제 검사 명령과 멈출 조건을 적는다 |
| [Codex Security](https://github.com/openai/codex-security) (Apache-2.0) | 기각 | OpenAI 등 모델 키가 필요하다(1). 내장 `/security-review`와 겹친다(6) |
| Fireworks AI 침해(Notion 공급업체) | 사람이 확인 | 위 [보안 소식](#보안-소식-확인만)에 적었다 |
| [AWS Emulator](https://github.com/aws/aws-emulator) (CC0-1.0, `vendor/`는 Apache-2.0) | 기각(스택에 없음) | AWS를 쓰지 않는다(6). README도 운영과 보안 테스트에는 쓰지 말라고 적는다. AWS를 쓰는 프로젝트가 생기면 다시 본다 |
| [elephant-goldfish-model](https://github.com/google/elephant-goldfish-model) (Apache-2.0) | 아이디어만 | google 조직 레포이고 설치 명령 두 줄은 README와 맞다. 검토자 서브에이전트 정의가 8개 이상이고 단계마다 문서를 만든다(3). 가져올 생각: 설계 문서는 대화를 모르는 새 세션에 문서만 주고 검토시킨다 |
| [Herdr](https://github.com/herdrdev/herdr) (Apache-2.0) | 기각 | 터미널을 붙잡는 백그라운드 서버 위에서 에이전트가 다른 에이전트를 띄우고 서로 지시한다. 여러 모델을 같이 쓰는 전제다(1, 2, 3). 10-26 병렬 에이전트 기각과 같은 이유 |
| "공식 마켓플레이스 플러그인 1~5위"("댓글 남기면 TOP 20") | 기존 판정 유지 | frontend-design, code-review, code-simplifier 플러그인 기각(10-26), superpowers 아이디어만(10-26), context7 기각(10-26). 설치 수는 미확인 |
| "주말 클로드 마스터 5단계"("댓글 달고 가이드") | 기각 | 실체가 없다(5). 프로젝트, 커넥터, 스킬을 쓰라는 일반론이다 |
| "클로드 비밀 코드 5개" 팩트체크 | 확인만(기존 판정 유지, 10-11) | `ultrathink`가 그 턴만 더 깊이 추론하게 하고 "think hard" 같은 다른 문구는 일반 문장으로 읽힌다는 것은 [공식 문서](https://code.claude.com/docs/en/model-config)와 맞다. 나머지 네 개는 직접 입력해 보지 않았다. 생각 강도 문구는 지시문에 넣지 않는다 |
| elephant-goldfish-model(위 행에 덧붙임, 같은 날) | **규칙 채택**(플러그인은 설치하지 않음) | 검토자 서브에이전트 여럿을 새 세션 하나로 줄여 [01-ai-collab.md](../principles/01-ai-collab.md) "리뷰"에 한 줄로 넣었다. 대상은 되돌리기 힘든 설계 문서와 인수인계 문서뿐이다. 효과는 실측하지 않았다 |
| Fireworks AI 침해(위 행에 덧붙임, 같은 날) | 해당 없음 | 사람이 확인했다. Notion AI 대화를 쓴 적이 없다 |

### 2026-11-14

스크랩 6건입니다. Modern Web Guidance는 GitHub API(라이선스, 릴리스)로, Fable 5.2 수치는 [공식 문서 원문](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2)으로 확인했습니다. 나머지는 웹 검색 요약만 봤습니다. 아무것도 설치하거나 실행해 보지 않았습니다.

| 스크랩 | 판정 | 이유(기준 번호) |
|---|---|---|
| [Modern Web Guidance](https://github.com/GoogleChrome/modern-web-guidance) 1.0 (Apache-2.0) | 필요할 때만(웹 화면) | GoogleChrome 조직 레포이고 v1.0.0은 11-10에 나왔다. 설치 명령은 공식 안내와 맞다. note 사례 61% → 94%는 미확인이고, 구글 자체 측정(37%p 향상)도 독립 검증이 없다. `install`은 스킬을 자동 갱신하므로 고정 SHA 복사 규칙과 맞지 않는다(6). 위 "필요할 때만" 표에 검색 명령으로 넣었다 |
| "AI 도구 다 쓸 필요 없어요"(Claude Code, Aside, Orca, 헤르메스, "댓글 남기면 판정표") | 기각 / 기존 판정 유지 | 판정표는 미끼다(5). Aside는 로그인된 사이트를 AI가 대신 조작하는 별도 브라우저다. 계정 권한을 맡기고 가격, 지원 OS가 출처마다 다르다(1, 7). Orca(기각, 10-26), Hermes Agent(기각)는 기존 판정 유지 |
| "Prompting Claude Fable 5.2"("댓글 남기면 프롬프트") | 아이디어만 | 세 수치는 공식 문서와 맞다. 다만 "주인" 문장의 75%는 "중복 코드를 하나로 합친 비율"이고, 문서는 사용자가 변경을 최소로 원할 때 이 문장을 빼라고 적는다. 범위 제한 규칙이 있어도 절반 넘게 합쳤다. "끝까지 해"는 미완료 종료를 절반으로 줄였지만 출력 토큰이 약 30% 늘었고, "시작 전 한 줄"은 모든 실행에서 첫 메시지를 냈지만 토큰이 약 20% 늘었다(3). 우리는 Opus 5.5를 쓰고, ponytail의 최소 변경과 정면으로 부딪히므로 지시문에 넣지 않는다(6). Fable을 쓰게 되면 다시 본다 |
| 모델 고르는 가이드(Haiku, Sonnet, Opus 5.5, Fable 5.2) | 확인만(기존 설정 유지) | Addy Osmani 글은 찾지 못했고, SWE-bench Pro 97%, 0.17달러, 95.3%, 0.29달러는 미확인이다(5). 스크랩도 앤트로픽 자체 측정이라 적는다. "Opus 5.5 medium에서 시작"은 [01-ai-collab.md](../principles/01-ai-collab.md) 설정과 이미 같다(6). 공식 Claude Code 모델, 노력 글(07-07)도 파일을 건너뛰거나 리팩터를 중간에 버릴 때 노력을 올리라고 적는다 |
| "클로드 코드 고수 세팅 셋"(ECC, gstack, Matt Pocock, "댓글 남기면 명령") | 기존 판정 유지 | ECC 기각(10-26), gstack 기각(10-27), mattpocock/skills 아이디어만(10-13). 별 수는 근거로 쓰지 않는다 |
| "CLAUDE.md의 「절대」「중요」를 규칙과 훅으로"("댓글 남기면 DM") | 확인만(이미 충족) | 정리본은 미끼다(5). 꼭 막아야 하는 것은 훅(`guard.py protect`)과 deny로 이미 한다(6) |

### 2026-11-14 (2차)

스크랩 5건입니다. ripgrep은 GitHub API(라이선스, 릴리스)와 이 환경의 `rg --version`으로 확인했습니다. 나머지는 원문 링크가 없어 글 내용만 봤습니다. 아무것도 설치하지 않았습니다.

| 스크랩 | 판정 | 이유(기준 번호) |
|---|---|---|
| 화면 배치 이름 9가지(히어로, 벤토 그리드, 스플릿, 카드 그리드, 사이드바, 매거진, 대시보드, Z 패턴, 풀블리드) | 아이디어만(웹 화면) | 도구가 아니라 흔히 쓰는 배치 용어다. [DESIGN 템플릿](../templates/DESIGN.md)은 배치를 규칙으로 정하지 않고 시안 2~3개를 비교해 정하므로 규칙에는 넣지 않는다(6). 가져올 생각: 시안을 요청할 때 "맨 위는 히어로, 아래는 카드 그리드 3열"처럼 배치 이름으로 지정하면 시안끼리 비교하기 쉽다 |
| [ripgrep](https://github.com/BurntSushi/ripgrep) (Unlicense 또는 MIT) | 사용 중(설치 없음) | 이 환경에 이미 있다(14.1.1, 최신 릴리스는 15.2.0, 07-15). Claude Code가 파일 검색에 쓰는 도구라 따로 할 일이 없다(6) |
| "클로드 기능 다섯 개는 꼭 켜세요"("댓글 남기면 DM") | 기존 판정 유지 / 확인만 | 정리본은 미끼다(5). 오토 모드(10-11), CLAUDE.md(이미 사용), 예약 작업(확인만, 11-13)은 기존 판정 유지. "Bypass는 연습용 환경에서만"은 스킵 퍼미션을 쓰지 않는 10-11 판정과 같다. 커넥터와 리모트 컨트롤은 개인 메일, 일정, 원격 실행 권한을 맡기는 일이라 레포 공용으로 권하지 않는다(7). 쓰더라도 공개 레포 금지 항목이 PR에 섞이지 않게 사람이 확인한다 |
| "AI가 핸드폰을 조작하는 오픈소스 MCP"(제목만) | 기각 | 도구 이름과 링크가 없어 특정하지 못했다(5). 휴대폰 조작 MCP는 기기 전체 권한을 넘기고(7), 상시 연결 MCP는 매 대화에 붙는다(3). 모바일 앱 프로젝트가 생기면 이름을 받아 다시 본다 |
| "클로드 업데이트 8가지"("댓글 남기면 가이드") | 확인만 | 정리본은 미끼다(5). `ultrathink`는 11-13에 공식 문서로 확인했다. 이 세션 도구 목록에 Google Drive 커넥터와 mod 만들기 스킬이 보이는 것까지만 확인했고, `/usage`, 모션그래픽, 갱신되는 대시보드, 플랜별 제공 범위는 미확인이다. 생각 강도 문구는 지시문에 넣지 않는다(10-11) |

### 2026-11-21

스크랩 1건입니다. GitHub API로 레포 이름, 라이선스, 최신 릴리스만 확인했습니다. 설치하거나 실행해 보지 않았습니다.

| 스크랩 | 판정 | 이유(기준 번호) |
|---|---|---|
| [ECC](https://github.com/affaan-m/ECC)(Everything Claude Code, MIT) | 기존 판정 유지(기각, 10-26) | 레포 이름이 ECC로 바뀌었고 최신 릴리스는 v2.2.3(10-01)이다. 스킬, 에이전트, 훅, 메모리, 보안을 한꺼번에 얹는 하네스라 10-26 기각 이유(2, 3)가 그대로다. "해커톤 우승자"는 미확인이다. 별 수는 근거로 쓰지 않는다 |
| 댓글: 스킬을 누가 고치고 승인했는지, 어디부터 적용할지 관리 | 확인만(이미 충족) | 스킬 원본은 SHA로 고정하고 메모는 [claude/skills/README.md](../claude/skills/README.md)에 두며, 바꾸면 PR과 CI를 거친다. 판정 변경도 날짜와 함께 덧붙인다(6) |

### 2026-11-26

스크랩 3건입니다. 두 레포는 GitHub API(README, 라이선스, 릴리스)로, 차트 기능은 [Claude Code 변경 기록](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md)과 이 환경의 `claude --version`(2.1.332)으로 확인했습니다. 아무것도 설치하거나 실행해 보지 않았습니다.

| 스크랩 | 판정 | 이유(기준 번호) |
|---|---|---|
| [modern-web-guidance-src](https://github.com/GoogleChrome/modern-web-guidance-src) (Apache-2.0) | 기존 판정 유지(필요할 때만, 11-14) | 11-14에 본 [Modern Web Guidance](https://github.com/GoogleChrome/modern-web-guidance)의 작성, 평가용 원본 레포다. 배포본은 그대로이고 README도 `npx`로 `search`, `retrieve`를 먼저 써 보라고 적는다. `install`은 계속 쓰지 않는다(6) |
| Claude Code 차트 그리기(easel) | 사용 중(내장, 2.1.330부터) | 요청하면 차트를 그리고 MCP 지표 결과 밑에도 자동으로 붙는 내장 mod다. Pro, Max에서 macOS, Linux만 되고 자동 차트는 `/config`에서 끈다. 설치할 것이 없다(6). 이 세션 도구 목록에서는 보이지 않아 실제로 그려 보지는 않았다. 기본 탑재 dataviz 스킬과 겹치는지도 확인하지 않았다 |
| [Nod](https://github.com/n8n-io/nod) (n8n, Apache-2.0) | 기각 | 연구용 미리보기(v0.9.7, 11-25)다. ChatGPT 유료 구독이나 API 키가 있어야 한다(1). 자기 컴퓨터와 브라우저를 갖고 Gmail, 일정, Slack, Notion, 실제 웹사이트에 로그인해 일한다. 메모리도 따로 쌓는다(2, 7). "행동 전에 묻는다"는 승인 단계가 있다는 뜻일 뿐 권한 범위가 줄지는 않는다. 10-26 n8n 기각과 이어진다 |

### 2026-11-27

스크랩 6건입니다. 두 레포는 GitHub API(README, 라이선스, 릴리스)로, NFS는 이 PC의 패키지와 열린 포트로 확인했습니다. 나머지는 글 내용만 봤습니다. 아무것도 설치하거나 실행해 보지 않았습니다.

| 스크랩 | 판정 | 이유(기준 번호) |
|---|---|---|
| GPT-6.2 사용량 계산 수정 | 해당 없음 | OpenAI 플랜을 쓰지 않는다(1). 수치(Astra 40%, Sol 25%)는 미확인이다 |
| [OpenSRE](https://github.com/Tracer-Cloud/opensre) (Apache-2.0) | 기각 | 공개 알파(v0.1.2026.11.27)다. LLM 공급자 키가 필요하고(1), 설치 스크립트가 `main` 최신 빌드를 받으며 게이트웨이를 서버나 컨테이너로 띄운다(2). CI 실패는 `gh pr checks`로 보고 Claude Code가 고친다(6) |
| Moat(OpenRouter 대체 멤버십) | 기각 | 멤버십 월 5~10달러에 모델 사용료가 따로 든다(1). OpenRouter도 쓰지 않는다 |
| llama.cpp AMD 패치 | 기각(스택에 없음) | AMD GPU가 없고 로컬 모델은 폐쇄망 과제에서 Ollama로만 쓴다(6). 수치는 한 기기 측정이라 미확인이다 |
| [AutoClip](https://github.com/zhouxiaoka/autoclip) (MIT) | 기각(용도 없음) | 영상 편집 프로젝트가 없다(6). 클라우드 모델 키나 로컬 모델, FFmpeg가 필요하고(1, 2) MCP로 붙는다(3). 데스크톱 빌드는 서명되지 않았다. 영상 과제가 생기면 다시 본다 |
| NFS2ROOT | 확인만 | 위 [보안 소식](#보안-소식-확인만)에 적었다 |

### 2026-11-27 (2차)

스크랩 1건입니다. 원문 링크가 댓글에 있어 열지 못했습니다. 코덱스 저장소의 주 언어가 Rust인 것만 GitHub API로 확인했습니다. 아무것도 설치하지 않았습니다.

| 스크랩 | 판정 | 이유(기준 번호) |
|---|---|---|
| "AI 도구들이 Rust로 옮겨 간다"(반복문 벤치마크, 코덱스 CLI, 코파일럿 런타임, Bun) | 확인만(스택 유지) | 도구가 아니라 언어 이야기다. 코덱스 저장소 주 언어가 Rust인 것은 맞고, 나머지(0.5초 대 74초, 53만 줄 11일, 162%)는 미확인이다. 반복문 벤치마크는 순수 계산만 재서 웹, LLM 앱처럼 네트워크와 DB를 기다리는 코드의 속도를 말해 주지 않는다. 팀이 익숙한 언어와 프레임워크를 바꾸면 리뷰 비용이 커진다는 글의 결론과 같다(6). CLI처럼 배포 파일 하나가 중요한 도구를 새로 만들 때 다시 본다 |

### 2026-11-27 (3차)

스크랩 1건입니다. GitHub API로 README와 릴리스만 확인했습니다. 아무것도 설치하거나 실행해 보지 않았습니다.

| 스크랩 | 판정 | 이유(기준 번호) |
|---|---|---|
| [Modern Web Guidance](https://github.com/GoogleChrome/modern-web-guidance) 벤치마크 정리(통과율 +36~39%p, 토큰 +26~127%, 시간 +5~20%, React·TS 타입 우회) | 기존 판정 유지(필요할 때만, 11-14) | 11-14, 11-26에 본 도구다. 통과율은 11-14에 적은 구글 자체 측정(37%p)과 같은 범위고, 토큰, 시간 수치는 미확인이다(5). 조회 턴이 비용을 늘린다는 점은 "필요할 때만 `search`" 판정을 뒷받침한다. React·TS에서 새 속성 타입이 없을 수 있으니 안내서 코드를 그대로 붙이지 말고 타입 검사를 돌린다. 크롬, 파이어폭스, 엣지 공동 공개라는 말은 확인하지 못했다(README는 GoogleChrome 조직). 릴리스는 v1.0.2(11-23)까지 나왔고 고정 버전 1.0.0은 그대로 둔다 |

### 2026-11-29

스크랩 14건입니다. 레포 10개(univer, k-skill, hairline, PhoneBox, ai-hedge-fund, LoopForge, t3code, stitch-skills, ag-ui, SkillEvaluator)는 GitHub API(라이선스, 설명, 최근 갱신)로, k-skill, hairline, PhoneBox는 README도 확인했습니다. 나머지는 글 내용만 봤습니다. 아무것도 설치하거나 실행해 보지 않았습니다.

| 스크랩 | 판정 | 이유(기준 번호) |
|---|---|---|
| "밤티나는 UI/UX 개선하기" #5(선택지가 많으면 떠난다), #6(같은 2초라도 스켈레톤이 덜 길게 느껴진다) | 확인만(이미 충족) / 아이디어만 | #5는 [DESIGN 템플릿](../templates/DESIGN.md)의 힉 법칙(선택지를 줄인다)과 같다(6). 가져올 생각: 목록, 카드처럼 모양이 정해진 화면의 로딩은 스피너 대신 스켈레톤을 먼저 검토한다. 체감 시간 차이는 미확인이다 |
| 알림 배지 기본값(99+ 상한, 모서리 고정, 열면 지움, 색에 의미, 꼭 필요할 때만 움직임, "UX Engine 링크") | 아이디어만(웹 화면) | 앱 링크는 미끼다(5). 다섯 가지는 흔한 기본값이고 "색만으로 알리지 않는다", 알약 배지 남발 금지와 부딪히지 않는다. 배지를 만들 때 점검 목록으로만 쓴다 |
| [ai-hedge-fund](https://github.com/virattt/ai-hedge-fund) (MIT, "댓글 '주식'") | 기각 | LLM 키와 금융 데이터 키가 필요하다(1). 투자 대가 흉내 의견은 근거를 보이고 결정은 사람에게 남기는 [02-product.md](../principles/02-product.md) 원칙과 맞지 않고, 졸업작품 데이터 공급원도 따로 판정했다(6) |
| 모션 이름 36개, UI 이름 100개("댓글 남기면 페이지", "사전은 프로필 링크") | 아이디어만(웹 화면) | 모음 페이지는 미끼다(5). 11-14 화면 배치 이름과 같은 판정이다. 시안을 요청할 때 "스켈레톤", "토스트", "타이핑 인디케이터"처럼 이름으로 지정한다 |
| "깃허브 뜨는 AI 도구 5개"(firecrawl, taste-skill, impeccable, last30days-skill, univer) | 기존 판정 유지 / 기각 | Firecrawl 기각(10-11), taste-skill 2종 채택(10-11), Impeccable 기각(10-06), last30days-skill 기각(11-13). [univer](https://github.com/dream-num/univer)(Apache-2.0)는 서비스 안에 표, 문서 편집기를 넣는 SDK인데 그런 프로젝트가 없다(6). 필요해지면 다시 본다. 별 수는 근거로 쓰지 않는다 |
| [k-skill](https://github.com/NomaDamas/k-skill) (MIT) | 개인 선택(스킬 하나씩) / 레포 공용 기각 | 한국 사이트 조회 스킬 모음이다. `--all`로 다 깔면 스킬 설명이 매 대화에 붙고(3), 일부는 카카오 같은 외부 키가 필요하다(1). 상업 사이트 조회가 각 사이트 약관에 맞는지는 미확인이다(7). 쓰려면 README대로 `--skill <이름>`으로 하나만 받는다 |
| [hairline](https://github.com/lucasmarkes/hairline) (MIT) | 필요할 때만(웹 화면) | 마우스에 반응하는 선 그림 컴포넌트다. 첫 화면 장식이 필요할 때 `npx shadcn@latest add https://hairline.lucasmarkes.com/r/hairline.json`으로 코드만 받는다. `npx skills add` 생성 스킬은 고정 SHA 복사 규칙과 맞지 않아 쓰지 않는다(6). "7분, 5분"은 미확인이다. 넣으면 reduced-motion을 확인한다 |
| CNN 강의 EP.16(RGB 채널과 특징 맵) | 해당 없음 | 도구가 아니라 학습 콘텐츠다 |
| [PhoneBox](https://github.com/ersinkoc/phonebox) (MIT) | 기각 | 로그인 때 시작하는 데스크톱 에이전트가 127.0.0.1:8765에 상주하고, USB 디버깅을 켜며, 폰에서 Claude Code 권한 요청을 승인한다(2, 7). 11-14 리모트 컨트롤 판정과 같다 |
| "이번 달 급상승 스킬 10개" | 구성 도구를 각각 판정 | agent-browser 기각(10-09), HyperFrames 필요할 때만(10-06), 보안 감사 스킬 필요할 때만(10-26)은 기존 판정 유지. [t3code](https://github.com/pingdotgg/t3code)(MIT)는 폰에서 이어 승인하는 원격 제어라 PhoneBox와 같은 이유로 기각(7). ffmpeg-skill, claude-animated-shorts, line-art-animation은 영상 과제가 없어 기각(6, 11-27 AutoClip과 같음). Claude-BugHunter는 공식 보안 감사와 겹쳐 기각(6). instagram-agent-skill, claude-seo는 레포 링크가 없어 특정하지 못했다(5) |
| thinking-orbs("댓글 '오브'") | 아이디어만 | 같은 이름의 MIT 레포가 셋이라([Jakubantalik](https://github.com/Jakubantalik/thinking-orbs) 등) 원본을 특정하지 못했다(5). LLM 앱의 대기 표시가 필요하면 그때 원본을 확인한다 |
| 클로드로 와이파이 진단("댓글 '속도'") | 기각 | 가이드는 미끼다(5). 공유기 관리자 화면을 AI 세션에 열어 주는 일이라 레포 공용으로 권하지 않는다(7) |
| 윈도우 최적화 프로그램("아무 댓글") | 기각 | 이름과 원본이 없다(5). 시스템 설정을 한 번에 바꾸는 실행 파일이다(7) |
| "11-16 깃허브 트렌딩 TOP 5" | 구성 도구를 각각 판정 | univer는 위 행. [stitch-skills](https://github.com/google-labs-code/stitch-skills)(Apache-2.0)는 Stitch MCP 서버가 전제라 Google Stitch 불필요 판정(10-27)과 같다(6). [LoopForge](https://github.com/Tencent/LoopForge)는 라이선스가 NOASSERTION이고(4) 셀프 호스팅 다중 에이전트 워크플로다(2, 3). [SkillEvaluator](https://github.com/NVIDIA/SkillEvaluator)(Apache-2.0)는 실제 에이전트로 스킬을 돌려 보는 평가라 토큰이 크고(3), 우리 스킬은 SHA 고정한 몇 개뿐이다(6). [ag-ui](https://github.com/ag-ui-protocol/ag-ui)(MIT)는 아이디어만(LLM 앱): 에이전트 화면을 붙일 일이 생기면 이벤트 형식을 참고한다 |

### 2026-11-29 (2차)

스크랩 1건입니다. GitHub API로 README, 라이선스, 릴리스만 확인했습니다. 아무것도 설치하거나 실행해 보지 않았습니다.

| 스크랩 | 판정 | 이유(기준 번호) |
|---|---|---|
| [rtk](https://github.com/rtk-ai/rtk) (Apache-2.0, v1.2.1, 11-19) | 개인 선택(훅만) / 레포 공용 기각 | Claude Code가 돌린 셸 명령 출력을 클로드가 읽기 전에 줄이는 Rust 단일 실행 파일이다. `rtk init -g`는 모든 셸 명령을 고쳐 쓰는 전역 훅을 단다. 필터가 실패하면 원래 출력을 주고 종료 코드는 그대로 넘긴다. 텔레메트리는 기본으로 꺼져 있다. 다만 init이 API 트래픽을 가로채는 `rtk-proxy` 데몬 설치도 권하고(2, 7), 유료 플랜이 따로 있다(1). 줄인 출력에서 빠진 줄 때문에 원인을 놓칠 수 있다. 레포 훅은 되돌리기 힘든 규칙만 둔다는 판정(10-20)과도 맞지 않는다(6). 써 보려면 개인 전역에서 훅만 켜고 프록시는 거절한다. 원래 출력이 필요하면 `rtk bypass <명령>`을 쓴다. "60~90% 절감"은 미확인이다 |

### 2026-11-30

스크랩 1건입니다. GitHub API로 라이선스와 `skills/find-skills/SKILL.md`만 확인했습니다. 아무것도 설치하거나 실행해 보지 않았습니다.

| 스크랩 | 판정 | 이유(기준 번호) |
|---|---|---|
| [find-skills](https://github.com/vercel-labs/skills) (MIT, "설치 450만 회 1위") | 기존 판정 유지(기각, 10-26, 11-13) | SKILL.md는 글과 같다(skills.sh 순위 → `npx skills find` → 설치 1천 회, 공식 출처, 스타 확인 → 설치 대행). 설치 수와 스타는 인기를 보여 줄 뿐 내용 검토를 대신하지 못하고, 에이전트가 허용 목록 밖 스킬을 끌어온다(6, 7). 글에 적힌 Snyk '주의'와 같은 이유다. 설치 수는 미확인이다. 스킬이 필요하면 지금처럼 SKILL.md를 읽고 SHA를 고정해 복사한다 |

### 2026-12-04

스크랩 3건입니다. rust-anything은 GitHub API로 라이선스, 설명, README를 확인했습니다. 나머지 둘은 글과 캡처만 봤습니다. 아무것도 설치하거나 실행해 보지 않았습니다.

| 스크랩 | 판정 | 이유(기준 번호) |
|---|---|---|
| [rust-anything](https://github.com/erkamyaman/rust-anything) (MIT 또는 Apache-2.0, 11-16 생성, 12-03 갱신) | 기각(용도 없음) / 아이디어만(공통) | 원본을 실제로 돌려 결과를 기록하고, Rust로 옮긴 조각마다 그 기록과 대조해 `gate`가 통과해야 끝난다. Rust로 옮길 느린 코드가 없고 11-27 판정대로 스택은 유지한다(6). `setup`은 Claude Code, Codex, Cursor 등 에이전트 설정에 MCP 서버를 써 넣고(3), 기록 단계는 원본 코드를 실제 실행한다(README도 복사본과 테스트 DB를 권한다. 리눅스 `--sandbox` 경로는 아직 돌려 보지 않았다고 적혀 있다)(7). "6배, 7초 → 1초"는 미확인이고 별 수는 근거로 쓰지 않는다. 가져올 생각: 큰 리팩터링이나 언어 이전 전에 지금 코드의 입력별 출력을 먼저 기록해 두고, 바꾼 코드가 같은 출력을 내는지로 완료를 판단한다(02-product의 골든 케이스와 같은 방식) |
| 대출 심사 내부 툴 화면 패턴 정리(사례 글) | 아이디어만(웹 화면) | 도구가 아니라 사례다. 가져올 생각: 화면이 여러 개로 늘면 같은 업무 단계끼리 모아 비교하고, 업무상 달라야 하는 차이와 만든 시점이 달라 생긴 차이를 나눈다. 뒤의 것만 공통 패턴(목록, 단계별 작업, 부가 정보, 액션바)으로 묶고 확정 버튼 위치와 동작을 하나로 정한다. 컴포넌트가 디자인 시스템에 있어도 화면 배치 기준이 없으면 흩어진다 |
| 피그마 → 안드로이드 맞춤 스킬(사례 글, 700줄 → 241줄) | 아이디어만(공통) | 도구가 아니라 사례고 스킬 원본은 공개되지 않았다(5). 안드로이드, 피그마 과제도 없다(6). 가져올 생각: 스킬이나 규칙 문서에는 AI가 이미 아는 일반 설명을 빼고, 직접 작업하며 매번 다시 알려 줘야 했던 프로젝트 고유 규칙(등록된 색, 기존 아이콘 재사용)만 남긴다. 효과는 같은 화면을 스킬 없이, 공식 스킬로, 맞춤 스킬로 맡겨 등록 색 사용 횟수처럼 셀 수 있는 값으로 비교한다. 8 → 20 → 39회는 미확인이다 |

### 2026-12-06

스크랩 1건입니다. 도구나 레포가 없는 팁 목록이라 글 내용만 우리 규칙과 대조했습니다. 아무것도 설치하지 않았습니다.

| 스크랩 | 판정 | 이유(기준 번호) |
|---|---|---|
| "클로드 코드 8,500시간 쓴 사람 특" 13가지: 2(CLAUDE.md 짧게, 꼭 지킬 것은 훅), 3(정해진 일은 스크립트), 5(계획 먼저, 확인 뒤 실행), 8(테스트 통과해야 완료), 9(위험한 명령은 권한 설정), 13(diff, 표, 스크린샷으로 검수) | 확인만(이미 충족) | 01-ai-collab의 "강제 장치(부탁이 아니라)", "실행 프롬프트는 정찰부터 → 승인 뒤 수정", "검증됨만 완료로 친다", 화면 확인은 Playwright 스크린샷, 보고는 검토표와 같다. 3은 03-free-only "판단은 규칙 코드, LLM은 설명 문장에만"과 같다(6) |
| 같은 글 1(맥락 설계), 4(주제가 바뀌면 새 세션), 10(세 번 넘게 한 지시는 스킬로) | 확인만(대부분 충족) | 4는 "긴 대화는 인수인계 문서로 끊는다"와 겹친다. 10은 "매번 다시 알려 줘야 했던 고유 규칙만 남긴다"(12-04)와 같은 방향이고, 커스텀 명령을 따로 두지 않는 개인 설정은 유지한다(6). 1은 일반론이다 |
| 같은 글 6(조사, 검증은 서브 에이전트 여럿 동시에) | 기각 | 병렬, 하위 에이전트를 기본으로 쓰지 않는다는 토큰 규칙과 부딪힌다(3). 10-26, 11-13 판정과 같다 |
| 같은 글 7(브랜치마다 워크트리) | 아이디어만(공통) | 한 사람이 세션 하나로 순서대로 PR을 내는 지금 방식에는 필요 없다(6). 세션 둘을 동시에 돌려야 할 때만 `git worktree`를 쓴다. 상시 병렬은 위 행과 같은 이유로 기각 |
| 같은 글 11(자주 보는 데이터는 전용 CLI로 필요한 것만), 12(어려운 건 큰 모델, 잔일은 싼 모델) | 아이디어만(공통) | 11은 MCP 대신 스크립트 출력을 줄여 읽히는 생각이라 토큰 규칙과 맞는다. 반복해서 큰 출력을 읽는 일이 생기면 그때 작은 스크립트를 만든다. 12는 11-14 모델 가이드 판정대로 `opus` + `medium`을 유지하고, 잔일 위임은 하위 에이전트를 띄워야 해서 기본으로 쓰지 않는다(3, 6) |

### 2026-12-08

스크랩 2건(아침 브리핑 5개, .env 보안 글)입니다. Orca, thrift-mode, Strata는 GitHub API로 라이선스, 설명, 파일 목록을, thrift-mode는 훅과 에이전트 정의도 읽었습니다. 보안 소식 둘은 GeekNews 요약과 글 내용만 봤습니다. 아무것도 설치하지 않았습니다.

| 스크랩 | 판정 | 이유(기준 번호) |
|---|---|---|
| [Orca](https://github.com/stablyai/orca) (MIT) | 기존 판정 유지(기각, 10-26) | 내 구독으로 봇 여러 개를 돌리는 병렬 에이전트다(3). Slack, Linear에서 일을 받으려면 상시 연결이 필요하다(2, 7) |
| [thrift-mode](https://github.com/jota-kit/thrift-mode) (MIT, 12-05 생성) | 기각 / 아이디어만(공통) | 하위 에이전트 호출을 정규식으로 분류해 찾기, 세기는 Haiku(`scout`), 이동, 서식은 Sonnet(`clerk`)으로 보낸다. 판단 단어가 있으면 현재 모델을 유지한다. 시스템 프롬프트에 규칙 한 덩이를 매 대화 붙이고(3), 하위 에이전트를 기본으로 쓰지 않는 우리 규칙에서는 아낄 호출이 거의 없다(6). `scout`의 "읽기 전용"은 Bash를 허용한 채 지시문으로만 막는다. 절감 수치는 없다. 가져올 생각: 하위 에이전트를 꼭 띄워야 하면 단순 조회는 `model: haiku`를 직접 지정한다 |
| [Strata](https://github.com/Niko1221/Strata) (MIT) | 기각 | 큰 모델 파일을 받아 로컬에서 돌리는 엔진이다(2). 11.49GB 팩도 12GiB 그래픽카드가 필요하다. 로컬 모델은 폐쇄망 과제에서 Ollama로만 쓴다(10-27, 6) |
| AI 암호 취약점 공동 성명, Chrome P-256 신뢰 중단 | 확인만(보안 소식) | 위 "보안 소식" 표 |
| ".env를 AI가 다 본다"(설정 두 줄, 인피시컬 에이전트 볼트) | 확인만(이미 충족) / 볼트 기각 | 복사용 [settings.json](../claude/settings.json)에 `Read(./.env)` deny가 있고, `guard.py protect`가 모든 폴더의 `.env*` 읽기, 수정을 막는다(`.env.example`만 허용). 글 말대로 이것도 `cat .env` 같은 Bash 명령은 못 막는다. 키가 이미 AI에 보였다면 재발급하고 옛 키를 지운다. 인피시컬 에이전트 볼트는 가짜 키를 진짜로 바꿔 주는 중간 서버라 월 5천 요청 뒤 유료이고(1) 키 전체를 맡긴다(2, 7). 별 수와 요금은 미확인이다 |
| .env 글(위 행에 덧붙임, 같은 날) | **훅 보강** | `guard.py protect`를 Bash에도 걸어 명령 안의 `.env` 파일 이름(`cat .env`, `source .env`, `< .env`, `bash -c "..."`)을 막는다. `.env.example`과 git, gh 명령은 허용한다. 변수로 이름을 돌려 쓰는 명령은 못 잡는다 |

### 2026-12-10

스크랩 2건(Mods 소개 글, 12-08 아침 브리핑 3개)입니다. Mods와 Code Mode는 Claude Code 공식 문서(mods 개요, 만들기, 관리, cross-session messaging, code-mode, 변경 기록)를, Magnitude는 GitHub API로 라이선스, 설명, README를 확인했습니다. ChatGPT Dots는 글 내용만 봤습니다. 아무것도 설치하거나 켜지 않았습니다.

| 스크랩 | 판정 | 이유(기준 번호) |
|---|---|---|
| Claude Code Mods(v2.1.287부터, 공식 내장) | 개인 선택 / 아이디어만(공통) | 모드는 Claude Code 프로세스 안에서 도는 JS 플러그인이다. 대화창 옆 패널, 프롬프트 위 띠, `/명령`, 도구 호출 가로채기를 만든다. 내장 `plugin-authoring` 스킬에 설명하면 Claude가 만들어 준다. 따로 드는 요금은 문서에 없고, 모드가 모델을 부르면 내 사용량에서 나간다. 매 대화 토큰에 붙는지는 미확인이다. Claude Code와 같은 권한으로 돌아서 남이 만든 모드는 코드를 읽은 뒤에만 설치한다(7). 화면 꾸미기는 레포 규칙이 아니라 개인 설정이다 |
| 같은 글 1(세션끼리 대화시키기) | 아이디어만(공통) | 모드가 아니라 별도 내장 기능(`ListAgents`, `SendMessage`, v2.1.224부터)이다. 한 세션이 순서대로 PR을 내는 지금 방식에는 필요 없다(6). 세션 둘을 동시에 돌릴 때만 쓴다(12-06 워크트리 판정과 같다) |
| 같은 글 3(쉬운 일은 저렴한 모델에게) | 기존 판정 유지(12-06, 12-08) | 자동으로 나눠 주는 내장 기능은 없다. 하위 에이전트에 모델을 지정하거나 모드에서 다른 모델을 부르는 방식이다. 하위 에이전트를 기본으로 쓰지 않으니 아낄 호출이 거의 없다(3, 6). 꼭 띄울 때만 `model: haiku` |
| Claude Code Code Mode(공식, 실험 기능, v2.1.323부터) | 개인 선택(실험) | 도구를 하나씩 부르는 대신 Claude가 JS 한 조각으로 여러 도구를 부르고 필요한 결과만 받는다. 토큰을 줄이는 방향이라 규칙 3과 맞는다. 사용자 설정이나 셸에서 `CLAUDE_CODE_EXPERIMENTAL_CODE_MODE=1`로만 켜지고 프로젝트 설정으로는 못 켠다. 터미널 대화형에서만 된다(데스크톱, VS Code 패널 불가). 그래서 레포 공용 설정에는 넣지 않는다. "51만 → 11만 토큰"은 공식 문서에 없어 미확인이다. 쓰려면 긴 작업 하나를 켜고 끈 채 `/cost`로 비교한다 |
| ChatGPT Dots(OpenAI 개인 에이전트) | 기각 | Plus 유료 구독이 필요하다(1). 소식 확인 같은 일은 지금 쓰는 도구와 겹친다(6) |
| [Magnitude](https://github.com/magnitudedev/magnitude) (Apache-2.0, 06-12 생성, 12-09 갱신) | 기각 | 큰 모델을 GPU, RAM, SSD에 나눠 로컬에서 돌리는 엔진이다. 모델 파일을 받아 관리해야 하고(2) Claude Code 등에 연결하는 로컬 서버다. 로컬 모델은 폐쇄망 과제에서 Ollama로만 쓴다(12-08 Strata와 같은 이유, 6). 폐쇄망 과제에서 Ollama로 큰 모델이 안 돌면 다시 본다 |

### 2026-12-29

스크랩 1건입니다. Claude Code 공식 문서(commands, skills, memory)와 변경 기록을 확인했습니다. 글은 첫 장과 본문만 봤습니다. 명령은 아직 돌려 보지 않았습니다.

| 스크랩 | 판정 | 이유(기준 번호) |
|---|---|---|
| "클로드코드 쓰는데 이거 한번도 실행 안 했다?"(`/doctor prompt-audit`) | 필요할 때만(공통) | v2.1.283부터 있는 공식 내장 기능이라 설치할 것이 없다. CLAUDE.md, AGENTS.md와 `.claude/`, `~/.claude/`의 규칙, 스킬, 명령, 하위 에이전트에서 옛 모델용 지시, 없는 파일이나 명령, 서로 부딪히는 지시를 찾는다. 수정안만 보여 주고 적용하라고 하기 전에는 파일을 바꾸지 않는다(7). 부를 때만 돌아 매 대화에 붙지 않는다(3). 한 번에 드는 토큰은 미확인이다. "안 돌리면 모델 성능 50%도 못 쓴다"는 확인한 공식 문서에 근거가 없다. 인자 없는 `/doctor`는 설치, 확장, 권한 점검이라 다른 기능이다. `claude/skills/` 원본은 SHA 고정이라 수정안이 나와도 고치지 않고, 규칙 문장은 PR 본문에 목록으로 올린 뒤 바꾼다 |
