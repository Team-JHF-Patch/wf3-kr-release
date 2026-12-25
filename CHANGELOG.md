# 변경 이력

Wind Fantasy 3 비공식 한국어 패치의 공개 릴리즈별 실제 변경 내역을 최신순으로 정리한 문서입니다.

- 패치의 현재 전체 기능과 사용 방법은 [`README.md`](README.md)에서 확인할 수 있습니다.
- 최신 릴리즈의 다운로드 정보, 체크섬, 상세 변경 표는 [`RELEASE_NOTES.md`](RELEASE_NOTES.md)에서 확인할 수 있습니다.

## [20261225-v5-release](https://github.com/Team-JHF-Patch/wf3-kr-release/releases/tag/20261225-v5-release) — 2026-12-25

- 게임 실행 직후 기존 첫 번째 로고와 두 번째 로고(風色幻想III) 사이에 Team-JHF 스플래시 화면을 추가했습니다.
- 원본 게임 리소스를 수정하지 않으며, 동일한 페이드 연출로 약 2.7초간 표시되고 패치 적용·원본 복원 시 함께 설치·제거됩니다.

## [20261225-v4-release](https://github.com/Team-JHF-Patch/wf3-kr-release/releases/tag/20261225-v4-release) — 2026-12-25

- 배포 저장소를 `Team-JHF-Patch/wf3-kr-release`로 이전했습니다.
- 자동 업데이터와 런처 버전 정보의 저장소 표기를 새 저장소로 전환했습니다.

## [20261225-v3-release](https://github.com/Team-JHF-Patch/wf3-kr-release/releases/tag/20261225-v3-release) — 2026-12-25

- 전체 75개 대사 파일(서장~7장, 배드엔딩, 외전, NPC, 전투 튜토리얼)에서 3,332행을 정비했습니다. 인물명 전환(아이작→엘자크, 쉬라→셰라), 말투·호칭 교정, 말줄임표 규칙 통일, 18px 폰트 폭 기준 줄바꿈 정비를 포함합니다.
- 주요 인물명·지명·스킬·장비·도구 용어를 통일하고, 구버전 세이브 복구 사전의 30종 표기를 최신 본편 번역에 맞췄습니다.
- 전 직업 스킬트리 18종과 전투 메뉴 탭 3종 그래픽을 한글화했습니다.
- 18px 한글 폰트를 재제작해 세로획 굵기와 창모드 글자 경계선 문제를 개선하고, 누락 문자 3자(갱, 쿡, 퉁)를 추가했습니다.
- 4K 고DPI 환경의 화면 흐림을 개선하고, 창모드 기본 해상도가 정수배를 우선 선택하도록 변경했습니다.

## [20260831-v1-release](https://github.com/Team-JHF-Patch/wf3-kr-release/releases/tag/20260831-v1-release) — 2026-08-31

- 창모드·고해상도 환경에서 세이브 불러오기나 장면 전환 뒤 한글 글자 경계의 세로 심이 다시 나타나던 문제를 수정했습니다.
- 누락됐던 대사 52건을 추가로 한글화하고, 세이브 화면의 타이틀·항목 한글화를 확장했습니다.

## [20260817-v1-release](https://github.com/Team-JHF-Patch/wf3-kr-release/releases/tag/20260817-v1-release) — 2026-08-18

- 확장팩 장 시작 카드의 제목을 한글화했습니다.
- 저장 데이터가 없는 초기 상태에서도 패치를 적용할 수 있도록 점검 경계를 보완했습니다.

## [20260812-v5-release](https://github.com/Team-JHF-Patch/wf3-kr-release/releases/tag/20260812-v5-release) — 2026-08-12

- 세이브 검사·복구에서 일부 전투 제목을 미매핑으로 오판하던 문제를 수정하고, 패치 상태·패키지 검증·세이브 상태를 분리했습니다.
- 진단 기록과 오류 보고 ZIP 처리를 보강하고, 버전 정보 버튼이 상세 정보를 팝업으로 표시하도록 개선했습니다.
- 배포 폴더의 설정 파일 때문에 패키지 검증과 업데이트 조회가 중단되던 문제를 수정하고, `WIND3.EXE`가 없는 폴더에서는 `WindConfig.exe`가 설정 파일을 만들지 않도록 막았습니다.

## [20260810-v10-release](https://github.com/Team-JHF-Patch/wf3-kr-release/releases/tag/20260810-v10-release) — 2026-08-10

- 자동 업데이터의 경로 인자 처리, 배포 채널 검증, 교체 전 프로세스 종료 대기 안정성을 개선했습니다.
- 고DPI 환경에서도 Full·Lite 런처 우상단에 전체 버전 문자열이 표시되도록 조정했습니다.

## [20260810-v3-release](https://github.com/Team-JHF-Patch/wf3-kr-release/releases/tag/20260810-v3-release) — 2026-08-10

- `20260810-v2-release`에 포함된 업데이터가 후속 안정판으로 정상 전환되는지 검증한 릴리즈입니다.

## [20260810-v2-release](https://github.com/Team-JHF-Patch/wf3-kr-release/releases/tag/20260810-v2-release) — 2026-08-10

- 자동 업데이터의 패키지 검증 오류를 복구하고, 교체 전에 기존 런처가 종료됐는지 확인하도록 보강했습니다.

## [20260809-v8-release](https://github.com/Team-JHF-Patch/wf3-kr-release/releases/tag/20260809-v8-release) — 2026-08-09

- 본편 대사와 전투·상태 스크립트, 스킬, 아이템, 장비, 보석, 시스템 UI를 전면 재검수하고 낫표 통일 및 5줄 초과 다페이지 대화 처리를 보강했습니다.
- 화자 정보·세이브 표시·강복 마수·월드맵 표기를 정리하고, 한글 폰트 및 비표준 해상도 경계 보정을 개선했습니다.
- Full·Lite 런처와 경량 `WindConfig.exe`를 개편하고 Steam 라이브러리·Proton 경로 감지를 보강했습니다.
- 기본 꺼짐 상태의 `전투 즉시 승리 (F3)` 디버그 옵션을 추가하고, 차이 패치 적용과 안전한 원본 복원 절차를 분리했습니다.

## [20260702-v1-release](https://github.com/Team-JHF-Patch/wf3-kr-release/releases/tag/20260702-v1-release) — 2026-07-02

- 고유명사 구분자를 가운뎃점(·)으로 통일하고, 스킬 설명 349건과 일부 도구 표기를 정비했습니다.
- 창모드·전체 창모드에서 전투 시작 시 커서가 우하단으로 쏠려 카메라가 밀리던 문제를 수정했습니다.
- 총사 계열 원거리 자동 행동(`/` 키)이 발동하지 않거나 교착되던 문제를 수정했습니다.

## [20260615-v1-release](https://github.com/Team-JHF-Patch/wf3-kr-release/releases/tag/20260615-v1-release) — 2026-06-15

- 배포 런처의 버튼 간격과 여백을 정리했습니다.
- 월드맵 지명과 세이브 제목의 내부 처리 구조를 정비했습니다.

## [beta-20260609-v2](https://github.com/Team-JHF-Patch/wf3-kr-release/releases/tag/beta-20260609-v2) — 2026-06-09

- 정식(`release`)과 사전 배포(`pre-release`) 버전 구분 정책을 도입했습니다.
- 자동 업데이터(`Wind3 Korean Patch Updater.exe`), 세이브 검사·복구 UI, 통합 `오류 보고 ZIP`, 실험용 `/` 자동 행동 기능을 추가했습니다.

## [beta-20260604-v2](https://github.com/Team-JHF-Patch/wf3-kr-release/releases/tag/beta-20260604-v2) — 2026-06-04

- 네이티브 실행 파일 런처와 저해상도용 `Lite Launcher`, 텐키리스 키보드 카메라 키 설정을 도입했습니다.
- 월드맵 지명·저장 제목·장비·스킬 텍스트를 갱신하고, 창모드 멀티태스킹·해상도 설정·진단 로그 명령줄 마스킹을 반영했습니다.

## [beta-20260520-v1](https://github.com/Team-JHF-Patch/wf3-kr-release/releases/tag/beta-20260520-v1) — 2026-05-20

- 런처 해상도 설정(전체 창모드 fit·integer, 창모드, 독점 전체화면)을 추가했습니다.
- Alt+Tab 이후 창이 작업표시줄 뒤로 밀리던 멀티태스킹 문제를 개선했습니다.

## [beta-20260519-v11](https://github.com/Team-JHF-Patch/wf3-kr-release/releases/tag/beta-20260519-v11) — 2026-05-19

- 게임 로드 직전에 오래 멈추던 현상을 완화했습니다.
- 캐릭터 정보창·스킬 화면 UI 한글화를 보강하고 진단 정보 저장 기능을 추가했습니다.

## [beta-20260519-v1](https://github.com/Team-JHF-Patch/wf3-kr-release/releases/tag/beta-20260519-v1) — 2026-05-19

- 첫 공개 베타를 배포했습니다. 스토리 1차 번역, 챕터 제목 이미지 및 일부 UI 한글화, Steam 게임 폴더 자동 감지를 포함합니다.
