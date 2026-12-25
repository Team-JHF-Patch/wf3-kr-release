<div align="center">
  <h1>Wind Fantasy 3 한국어 패치</h1>
  <p>Wind Fantasy 3 비공식 한국어 패치를 배포하는 저장소입니다.</p>
</div>

<div align="center">

[![릴리스][release-shield]][release-url]
[![플랫폼][platform-shield]][repo-url]
[![변경사항][notes-shield]][notes-url]
[![문의][issues-shield]][issues-url]

</div>

<div align="center">
  <a href="#패치-주요-내용">패치 내용</a> &middot;
  <a href="#다운로드">다운로드</a> &middot;
  <a href="#사용-방법">사용 방법</a> &middot;
  <a href="#런처-주요-기능">런처 주요 기능</a> &middot;
  <a href="#사용-전-주의사항">주의사항</a> &middot;
  <a href="#포함하지-않는-것">포함하지 않는 것</a> &middot;
  <a href="#라이선스와-권리-고지">라이선스</a> &middot;
  <a href="#contact">Contact</a>
</div>

---

> [!IMPORTANT]
> 이 저장소는 게임 본편이나 원본 게임 리소스를 포함하지 않습니다. 사용자가 보유한 Steam 버전 게임에 적용해야 합니다.

## 패치 주요 내용

| 영역 | 적용 내용 |
| --- | --- |
| 스토리 및 시스템 번역 | 본편 서장~7장·배드엔딩·외전·NPC·전투 튜토리얼 대사와 스킬·무기·방어구·도구·보석·UI 텍스트를 한국어로 번역하고 인물명·지명·용어 표기와 줄바꿈을 정비했습니다. |
| 그래픽 한글화 | 전 직업 스킬트리 18종, 전투 메뉴 탭 3종, 챕터·확장팩 장 시작 제목 이미지를 한국어로 교체했습니다. |
| 전용 한글 폰트 및 화면 보정 | 18px 전용 한글 폰트를 적용하고, 4K 고DPI와 창모드·전체 창모드에서 글자 경계 깨짐과 화면 흐림을 개선했습니다. |
| 실행·조작 편의 기능 | 전체 창모드(fit·integer)·정수배 창모드·독점 전체화면 설정, 텐키리스 키보드 카메라 조작, `/` 키 1회 자동 행동, 경량 `WindConfig.exe`를 제공합니다. |
| 세이브 호환 및 안전 복원 | 차이 패치만 적용하며, 구버전 세이브 자동 검사·복구와 런처의 `원본 복원`으로 패치 전 상태로 되돌릴 수 있습니다. |

## 다운로드

| 항목 | 내용 |
| --- | --- |
| 버전 (안정화 release) | `20261225-v5-release` ([ZIP 다운로드](https://github.com/Team-JHF-Patch/wf3-kr-release/releases/download/20261225-v5-release/wind3-korean-patch-20261225-v5-release.zip)) |
| 배포 파일 | `wind3-korean-patch-20261225-v5-release.zip` |
| 파일 크기 | `61,211,875` bytes |
| SHA-256 | `3E5057F26EEE77286FBE7FD8EF94E21F2FE7F8594E6A0A405DDBC93C4EA54783` |
| 체크섬 파일 | [`SHA256SUMS.txt`](SHA256SUMS.txt) |
| 최신 변경사항 | [`RELEASE_NOTES.md`](RELEASE_NOTES.md) |
| 누적 변경 이력 | [`CHANGELOG.md`](CHANGELOG.md) |

> 변경 비교 기준은 게시 시점의 직전 latest 안정판 `20261225-v4-release`입니다.

## 사용 방법

1. `wind3-korean-patch-20261225-v5-release.zip`을 다운로드합니다.
2. 원하는 위치에 압축을 풉니다.
3. `Wind3 Korean Patch Launcher.exe`를 실행합니다.
4. `WIND3.EXE`가 있는 게임 폴더를 선택하고 `패치 적용`을 실행합니다.
5. 문제가 생기면 같은 런처의 `원본 복원`으로 되돌립니다.

> [!TIP]
> 저해상도 환경에서는 `Wind3 Korean Patch Lite Launcher.exe`로 패치를 적용할 수 있습니다.

## 런처 주요 기능

### 런처 메인

<p align="center">
  <img width="1004" height="719" alt="런처 메인 화면" src="https://github.com/user-attachments/assets/72ee919f-ccaa-45e5-aa2d-9d3a7ebbd36c" />
</p>

| 기능 | 설명 |
| --- | --- |
| 화면 설정 | 해상도와 화면 모드를 설정하는 창을 엽니다. |
| 입력/오토 | 추가 편의 키 설정을 바꾸거나 켜고 끄는 창을 엽니다. |
| 상태 확인 | 패치의 현재 적용 상태를 확인합니다. |
| 패치 적용 | 현재 버전의 패치를 선택한 게임 폴더에 설치합니다. |
| 원본 복원 | 패치를 적용하기 전 백업 상태로 되돌립니다. |
| 세이브 검사 | 현재 세이브 상태를 검사합니다. |
| 세이브 복구 | 세이브 데이터를 패치 환경에 맞게 복구합니다. |
| 세이브 복원 | 세이브를 패치 적용 전 상태로 되돌립니다. |
| 진단 기록 | 로그와 진단 정보를 저장합니다. |
| 오류 보고 ZIP | 버그 제보에 필요한 로그 파일을 ZIP 파일로 묶습니다. |
| 버전 정보 | 현재 런처의 버전 정보를 확인합니다. |
| 업데이트 | 런처를 최신 버전으로 업데이트합니다. |

### 해상도 설정

<p align="center">
  <img width="548" height="299" alt="해상도 설정 화면" src="https://github.com/user-attachments/assets/3f5c770e-8f5e-4884-b3ff-6e8b743d9238" />
</p>

| 옵션 | 설명 |
| --- | --- |
| 표시 방식 | 전체 창모드, 독점 전체화면, 창모드를 선택합니다. |
| 전체 창모드 | Alt+Tab으로 전환해도 창이 내려가거나 화면이 깜빡이지 않습니다. 800x600 화면을 단순 확대하므로 화면이 흐리게 보일 수 있습니다. |
| 창모드 | 창모드로 실행하며, 창/독점 해상도 설정에 맞춰 창 크기가 바뀝니다. |
| 독점 전체화면 | 일반적인 전체화면 모드입니다. 모니터 해상도를 직접 변경해 게임 화면만 표시하며, Alt+Tab으로 전환할 때 창이 내려가고 해상도가 바뀌면서 화면이 깜빡일 수 있습니다. |
| 전체화면 배율 (fit) | 전체 창모드에서 화면을 가득 채워 표시합니다. |
| 전체화면 배율 (integer) | 800x600의 정수 배율까지만 확대하고 나머지 영역은 검은색으로 채웁니다. fit 방식보다 다소 선명하지만 게임 화면 영역이 작아집니다. |
| 자동화 테스트용 마우스 모드 | 개발용 기능입니다. 안정성을 위해 켜지 않는 것을 권장합니다. |

### 입력/오토 설정

<p align="center">
  <img width="548" height="559" alt="입력/오토 설정 화면" src="https://github.com/user-attachments/assets/9d3cb7d4-9c89-4dbc-93ee-df1ae65a5de0" />
</p>

| 옵션 | 설명 |
| --- | --- |
| 키보드 카메라 조작 사용 | 켜면 숫자 키패드 대신 지정한 키로 게임 내 카메라를 조작할 수 있습니다. |
| 자동 기능 사용 | 켜면 `/` 키로 선택한 캐릭터가 1회 자동 행동하도록 할 수 있습니다. |
| 전투 즉시 승리 | 켜면 `F3` 키로 현재 전투를 즉시 승리 처리합니다. 개발용 기능입니다. |

### WindConfig.exe

<p align="center">
  <img width="548" height="299" alt="WindConfig.exe 화면" src="https://github.com/user-attachments/assets/35fbbf1c-ca12-4dbe-97c5-c2e0a436bf71" />
</p>

- 패치를 적용하면 게임의 기본 `WindConfig.exe`를 대체하는 설정 런처가 설치됩니다.
- 메인 런처와 같은 해상도 설정 및 입력/오토 설정을 지원합니다.

## 사용 전 주의사항

- 패치를 적용하기 전에는 게임을 완전히 종료해 주세요.
- 중요한 저장 데이터는 미리 백업해 두는 것을 권장합니다.
- 이 패치는 비공식 한국어 패치이며 모든 PC 환경에서 동일한 동작을 보장하지 않습니다. 패치 사용으로 발생하는 문제의 책임은 사용자에게 있습니다.

## 포함하지 않는 것

- Wind Fantasy 3 게임 실행 파일
- 원본 게임 리소스 전체
- 사용자의 저장 데이터
- 로컬 테스트 로그와 개발 중간 산출물

## 라이선스와 권리 고지

- Wind Fantasy 3 게임 본편, 실행 파일, 원본 리소스와 상표의 권리는 각 원저작권자에게 있습니다. 이 패치는 원저작권자와 제휴하거나 승인을 받은 공식 배포물이 아니며, 원저작권자의 요청이 있으면 예고 없이 공개를 중단할 수 있습니다.
- 배포 패키지에 포함된 서드파티 구성요소(오픈소스 라이브러리 및 실행 런타임)의 고지와 라이선스 전문은 [`THIRD_PARTY_NOTICES.txt`](THIRD_PARTY_NOTICES.txt)와 [`licenses/`](licenses/)에서, 전체 배포 정책은 [`LICENSES.md`](LICENSES.md)에서 확인할 수 있습니다.
- 서드파티 라이선스는 해당 구성요소에만 적용되며, 이 패치의 번역문과 배포 파일에 대한 별도 재배포·수정 권한을 부여하지 않습니다.

## Contact

- 버그 제보, 개선 의견, 저작권 관련 사항은 GitHub Issue를 통해 문의 주시면 대응하겠습니다. 그 외 공식 채널은 준비 중입니다.

[release-shield]: https://img.shields.io/badge/release-20261225--v5--release-5B5BD6?style=flat-square
[release-url]: https://github.com/Team-JHF-Patch/wf3-kr-release/releases
[platform-shield]: https://img.shields.io/badge/Windows_%C2%B7_Steam-WF3-1F2937?style=flat-square
[repo-url]: https://github.com/Team-JHF-Patch/wf3-kr-release
[notes-shield]: https://img.shields.io/badge/Release_Notes-RELEASE__NOTES.md-2563EB?style=flat-square
[notes-url]: RELEASE_NOTES.md
[issues-shield]: https://img.shields.io/badge/Issues-GitHub_Issues-0F766E?style=flat-square
[issues-url]: https://github.com/Team-JHF-Patch/wf3-kr-release/issues
