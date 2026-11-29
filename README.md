# 게임프로그래밍 팀 10

서울과학기술대학교 게임프로그래밍 팀 프로젝트. Unity Editor **6000.6.8f1**을 사용합니다.

## 처음 시작하기

1. [Unity Hub](https://unity.com/download)를 설치하고 로그인합니다. [6000.6.8f1 릴리스 페이지](https://unity.com/releases/editor/whats-new/6000.6.8f1)에서 정확한 패치를 Hub로 설치합니다. Mac에서 Windows 제출 빌드를 만들 담당자는 **Windows Build Support (Mono)**도 설치합니다.
2. [GitHub Desktop](https://desktop.github.com/) 또는 Git을 준비합니다. CLI로 작업하면 [Git LFS](https://git-lfs.com/)도 설치하고 `git lfs install`을 한 번 실행합니다.
3. 저장소 접근 권한을 받은 후 GitHub Desktop의 **File → Clone repository**를 고르거나 아래 명령을 실행합니다.

   ```sh
   git clone https://github.com/project-game-team10/unity-team-project.git
   cd unity-team-project
   git lfs pull
   ```

4. Unity Hub에서 **Add → Add project from disk**로 `Assets`, `Packages`, `ProjectSettings`가 있는 저장소 루트를 선택합니다. Editor 버전이 6000.6.8f1인지 확인합니다.
5. `Assets/Scenes/Main.unity`를 열고 Play를 눌러 초기 씬을 확인합니다. 처음 열 때 패키지 다운로드와 에셋 Import 시간이 필요할 수 있습니다.

## 팀원이 작업을 올리는 순서

1. `main`에서 최신 내용을 받은 뒤 `feat/player-movement`, `fix/gate-trigger`, `docs/setup`, `chore/import-assets`처럼 작업 이름으로 브랜치를 만듭니다. GitHub Desktop에서는 **Fetch/Pull → Current Branch → New Branch** 순서입니다.
2. 담당 씬이나 Prefab을 팀에 알린 뒤 작업합니다. C#과 씬을 함께 수정했다면 Unity에서 에러와 변경된 동작을 확인합니다.
3. GitHub Desktop의 **Changes**에서 변경 파일과 `.meta`의 짝을 확인합니다. `[feat] Add player movement` 같은 제목으로 커밋한 뒤 새 브랜치라면 **Publish branch**, 이미 올린 브랜치라면 **Push origin**을 누릅니다.
4. `main`으로 Pull Request를 열고 수정 내용, Unity에서 확인한 동작, 공유 씬 변경 여부를 적습니다. 변경 내용과 검증 결과를 확인한 뒤 GitHub의 **Create merge commit**으로 병합합니다.

## 작업별 브랜치와 커밋 예시

| 작업 | 브랜치 | 커밋 제목 |
| --- | --- | --- |
| 이동 기능 추가 | `feat/player-movement` | `[feat] Add player movement` |
| 링 중복 판정 수정 | `fix/gate-trigger` | `[fix] Prevent duplicate gate scoring` |
| 드론 모델 추가 | `art/drone-model` | `[feat] Add drone model` |
| UI 아이콘 색 보정 | `art/hud-icons` | `[style] Adjust HUD icon colors` |
| 누락된 텍스처 연결 복구 | `art/drone-textures` | `[fix] Restore drone texture references` |

`art/`는 모델, 텍스처, 애니메이션, 음원, 배경 배치처럼 에셋 변경이 주된 작업에 씁니다. 기능에 필요한 에셋은 그 기능의 `feat/` 브랜치에 함께 넣습니다.

## 에셋 추가와 LFS

- 같은 씬, Prefab, 바이너리 에셋을 수정할 때는 담당자를 먼저 맞춥니다. `Main.unity`는 통합 담당자가 수정합니다.
- 에셋을 새로 추가할 때는 자동으로 생긴 `.meta`도 같은 커밋에 넣습니다.
- Unity Project 창에서 파일을 옮기거나 이름을 바꾸면 Unity가 같은 GUID를 유지합니다. Finder나 탐색기에서 직접 옮길 때는 `.meta`도 함께 옮깁니다.
- `Assets/` 안의 PSD·PSB·FBX·BLEND·TGA·EXR·WAV·MP4·MOV는 LFS에 저장합니다. 소형 PNG·JPG·SVG·MP3는 일반 Git으로 관리합니다.
- 파일 하나가 20 MiB 이상이면 커밋 전에 줄일 수 있는지 확인합니다. 필요한 파일은 팀과 합의해 LFS 경로 규칙을 먼저 추가합니다. `git check-attr filter -- "Assets/파일경로"`와 `git lfs ls-files`로 확인합니다.
- 파일 내용이 `version https://git-lfs.github.com/spec/v1`로 시작하거나 Unity에서 이미지가 열리지 않으면 저장소에서 `git lfs pull`을 실행합니다. GitHub Desktop에서는 LFS 초기화 안내가 나오면 선택합니다.
- 배포·재공유가 허용된 수업 및 외부 에셋만 추가하고, 출처와 라이선스 조건을 `docs/`에 기록합니다.

## Windows 빌드와 오류 확인

**File → Build Profiles**에서 Windows x86-64, Mono를 사용합니다. `Assets/Scenes/Main.unity`와 팀 게임 시작 씬이 Scene List에 올바른 순서로 들어 있는지 확인한 뒤 `Builds/Windows/`에 빌드합니다. 대상 Windows PC에서 폴더 전체를 압축 해제하고 EXE를 실행해 실제 조작을 확인합니다.

- Editor 버전 안내가 뜨면 Hub에서 6000.6.8f1을 선택한 뒤 다시 엽니다.
- Missing Script나 깨진 참조가 있으면 Console, 해당 C#과 `.meta`의 존재, 파일명 대소문자, LFS 다운로드 상태 순서로 확인합니다.
- Unity 창에 변경이 반영되지 않으면 저장소 루트와 선택한 씬을 확인하고, 에셋에 연결된 스크립트와 패키지 오류를 살펴봅니다.

[협업 계획](./docs/team-setup.md) · [개발 및 AI 도구 규칙](./AGENTS.md)
