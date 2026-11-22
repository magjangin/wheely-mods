# Wheely mods — 인수인계 문서 (AGENTS.md)

> 작성일 2026-11-15. 폴더의 코드·프로젝트 파일·기존 문서와 실제 게임 설치 폴더(Steam `.acf`, `UnityPlayer.dll`, `MelonLoader.dll`)를 읽어 정리했다.
> 이 문서 작성 시점에 인게임 재검증은 하지 않았다. **"실측"** 표시는 디스크에서 직접 읽은 값, **"미확인"**은 다음 세션에서 확인할 항목이다.

## 0. 프로젝트 개요

- **무엇인가:** Wheely QoL 모드 & 세이브 툴킷(Python). 게임 파일을 직접 패치(`patch_wheely.py`)·복원(`restore_wheely.py`)하고 모든 세이브를 생성(`generate_all_saves.py`). MelonLoader 모드가 아님.
- **종류:** 게임 모드
- **최근 수정일(파일 기준):** 2026-11-05
- **git 원격:** `H:\local-repos\Wheely`
- **최근 커밋:**
  - `d04fc7e Add GitHub Sponsors funding configuration`
  - `f2924ea chore: ignore release zip files`
  - `ceac1e4 feat: Wheely QoL mods and save toolkit`
- **먼저 읽을 기존 문서:**
  - [README.md](README.md)

## 1. 게임 버전 및 고정 여부

| 게임 | 설치 경로 | AppID | Steam Build ID (실측) | AutoUpdateBehavior | .acf 읽기 전용 |
| --- | --- | --- | --- | --- | --- |
| Wheely | `H:\steam\steamapps\common\Wheely` | 548330 | **1533968** | 0 | 아니오 |

- **고정 여부:** 고정 안 됨 — `AutoUpdateBehavior`가 `0`(항상 자동 업데이트)이고 `.acf`가 읽기 전용이 아니면 스팀이 게임을 업데이트할 수 있다. 업데이트되면 위 Build ID와 달라지므로 먼저 Build ID를 비교할 것.
- **DepotDownloader 다운그레이드:** 이 폴더에서 다운그레이드 기록은 찾지 못했다(**미확인**). 버전을 고정하려면 DepotDownloader로 위 Build ID의 매니페스트를 받아 두고, `.acf`를 읽기 전용으로 바꿔 업데이트를 막는다.

## 2. 런타임 백엔드 및 디컴파일 경로

- **Wheely:** 미확인 / **미확인** / Unity `미확인` / 아키텍처 미확인 (실측)
- 디컴파일본은 이 폴더에 없다. Mono는 `ilspycmd`로 `<Game>_Data/Managed/Assembly-CSharp.dll`을, Il2Cpp는 `MelonLoader/Il2CppAssemblies/`를 SignatureDumper로 덤프해서 본다.

## 3. 설계 의도와 우회 사유 (Rationale)

코드 주석과 기존 문서에서 작성자가 남긴 의도·주의 문장을 그대로 옮겼다(파일:줄).

- `README.md:25` — [주의 사항 (Notes)](#-주의-사항-notes)
- `README.md:119` — ⚠️ 주의 사항 (Notes)
- `README.md:120` — 패치 스크립트 실행 전 게임을 반드시 종료해 주세요.

## 4. 핵심 훅 시그니처와 주입 파이프라인

- Harmony 특성/`AccessTools` 호출이 자동 수집에 잡히지 않았다. `OnInitializeMelon`/`OnSceneWasLoaded` 등에서 직접 처리하는지 소스를 확인할 것.
- **주요 소스 파일(큰 순):**
  - `patch_wheely.py`
  - `test_patches.py`
  - `generate_all_saves.py`
  - `restore_wheely.py`

## 5. 시도했다가 실패한 것들 (Dead Ends)

- 남아 있는 실패 기록이 없다(**미확인**). 막힌 방법이 생기면 원인(크래시, 스트리핑된 BCL, 타입 불일치 등)과 함께 여기에 적을 것.

## 6. 빌드 명령 및 배포 경로

- Python 스크립트(빌드 없음, 직접 실행): `python patch_wheely.py`, `python test_patches.py`, `python generate_all_saves.py`, `python restore_wheely.py`

## 7. 다음 작업자에게

- 작업 전 1절의 Build ID와 현재 설치본 `.acf`의 `buildid`를 비교한다. 다르면 훅 대상 시그니처부터 다시 확인한다.
- 인게임 동작을 확인하면 3·5절의 **미확인** 항목을 실제 내용으로 바꾼다.
