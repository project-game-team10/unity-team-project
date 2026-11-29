# Unity 팀 프로젝트 협업 계획

## 목표와 기본 환경

Unity 경험이 다른 팀원이 같은 씬을 열고 Windows 제출 빌드를 재현할 수 있게 한다. Unity **6000.6.8f1**과 저장소 루트의 ProjectSettings 및 Package 잠금 파일을 기준으로 삼는다. Windows와 macOS에서 개발하고 제출 빌드의 기준 플랫폼은 Windows x86-64 Mono로 둔다. Unity Hub에서 지정 패치를 설치하고, Mac에서 Windows 빌드를 만드는 담당자는 Windows Build Support (Mono)도 설치한다.

팀 시작점은 추가 에셋이 없는 기본 3D 씬으로 둔다. Built-in Render Pipeline은 초기값이며 장르, 게임 이름, 입력 방식, 실제 게임 씬 구성은 팀 합의 후 결정한다. 기존 개인 과제에서 익힌 입력, 물리, Prefab 분리, UI 및 Windows 배포 절차를 참고한다. 개인 과제 코드와 수업 제공 에셋의 팀 저장소 도입은 필요한 범위와 공유 조건이 확인된 뒤 진행한다.

## 저장소와 작업 범위

- [GitHub Free 조직](https://github.com/project-game-team10)의 [비공개 저장소](https://github.com/project-game-team10/unity-team-project)를 사용한다. 팀원 계정을 확인한 뒤 작업에 필요한 멤버 권한을 부여한다. 소유자와 관리자는 필요한 인원만 둔다.
- Git에 `Assets/`와 Unity의 `.meta`, `Packages/manifest.json`, `Packages/packages-lock.json`, `ProjectSettings/`를 포함한다.
- 생성 캐시, 개인 설정, 빌드, 관리자 키와 인증 정보는 Git에서 제외한다. 중간 결과는 `Builds/` 아래에 두고, 교수 제출용 Windows 빌드는 실행 파일과 데이터 폴더를 함께 묶는다.
- Unity 프로젝트와 코드 사용법은 한국어 README에 둔다. 개발 및 AI 도구 규칙은 `AGENTS.md`가 관리하고 `CLAUDE.md`에서 이 파일을 불러온다.
- 이번 프로젝트는 GitHub와 Git LFS로 시작한다. CI/CD, 원격 Addressables, 별도 에셋 서버와 오브젝트 스토리지는 실제 필요가 생기면 검토한다.

## 에셋과 비용

- `Assets/` 아래 PSD, PSB, FBX, BLEND, TGA, EXR, WAV, MP4, MOV는 `.gitattributes`로 LFS를 적용한다. 소형 이미지와 압축 음원은 일반 Git에 둔다.
- 한 파일이 20 MiB 이상이면 크기와 필요성을 확인한다. 예외가 필요하면 커밋 전에 정확한 경로의 LFS 규칙을 추가한다. `.unity`, `.prefab`, `.meta`, `.cs`, `.mat`, `.anim`처럼 diff가 중요한 파일은 일반 Git으로 관리한다.
- GitHub Free 조직의 LFS 기본 제공량은 저장 10 GiB, 다운로드 대역폭 10 GiB다. 저장소 소유 조직의 Billing에서 사용량을 확인하고 유료 전환과 예산 변경은 별도 승인 후 진행한다. 초기 원본 에셋은 500 MiB 이하를 운영 목표로 잡는다. 같은 파일의 새 버전도 저장량을 사용하고 팀원의 다운로드와 반복 clone도 대역폭을 사용한다.
- 외부 에셋을 추가하는 PR에 배포처와 라이선스를 기록한다. 구매한 에셋과 수업 리소스는 비공개 저장소에 올리는 행위까지 허용되는지 확인한다.

[GitHub LFS 사용량 안내](https://docs.github.com/en/billing/concepts/product-billing/git-lfs)

## 팀 작업과 충돌 예방

1. 최신 `main`에서 `feat/player-movement`, `fix/gate-trigger`, `docs/setup`, `chore/import-assets`처럼 작업 단위 브랜치를 만든다. 커밋 제목은 `[type] message` 한 줄로 작성한다.
2. 모델·텍스처·애니메이션·음원 등 에셋 중심 작업은 `art/<topic>`에서 진행한다. 커밋은 추가 `[feat]`, 외관 보정 `[style]`, 오류 수정 `[fix]`, 파일 정리 `[chore]`처럼 변경 목적에 맞춰 작성한다. 기능과 함께 검증할 에셋은 해당 `feat/` 브랜치에 둔다.
3. 착수할 때 작업 범위와 씬·Prefab 담당자를 공유한다. `Main.unity`는 합의한 한 사람이 통합하고, 나머지는 기능 단위 Prefab 또는 별도 작업 씬으로 개발한다.
4. 에셋과 `.meta`를 함께 커밋하고 이동한다. Visible Meta Files와 Force Text를 유지한다. 파일명 표기와 참조의 대소문자를 일치시키고 플랫폼 전용 경로를 스크립트에 넣지 않는다.
5. Unity에서 시작 씬과 수정한 동작을 확인하고 `main`으로 PR을 올린다. diff와 검증 결과를 확인한 뒤 GitHub의 **Create merge commit**으로 병합한다. 로컬에서 병합할 때는 `git merge --no-ff`를 쓴다.
6. 발표 전에 지정 Windows PC에서 최종 폴더를 압축 해제해 실행과 입력, 시연 흐름을 확인한다. 테스트한 OS와 빌드 범위는 PR 또는 제출 체크에 기록한다.

## 완료 확인

- 새 clone에서 정확한 Editor 버전, package lock, 시작 씬, `.meta`와 GUID 확인.
- `git check-ignore`와 `git check-attr`로 캐시 제외 및 LFS 대상 확인. 실제 LFS 파일을 처음 추가할 때 팀원이 새 clone에서 본문까지 내려받는지 검증.
- 에디터 Import와 Play Mode, Windows 빌드 생성, 실제 Windows 실행을 각각 확인.
- 저장소와 첫 프로젝트 파일의 원격 Push, 팀원 초대, 사용량 예산 설정은 승인 범위에 맞춰 별도로 시작.

[Unity 6000.6.8f1](https://unity.com/releases/editor/whats-new/6000.6.8f1)
