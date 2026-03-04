# OpenRPG 프로젝트 - 빌드 및 기능 분석

## 1. 빌드 시스템 분석

### 1.1 빌드 도구
- **IDE**: Visual Studio 2017 (v15.0)
- **플랫폼 툴셋**: v141 (MSVC 2017)
- **솔루션 파일**: `OpenRPG.sln`
- **프로젝트 파일**: `OpenRPG/OpenRPG.vcxproj`
- **커스텀 속성**: `OpenRPG/OpenRPGProp.props` (현재 비어있음)

### 1.2 빌드 구성
| 구성 | 플랫폼 | 설명 |
|------|---------|------|
| Debug\|Win32 | x86 | 디버그 빌드 (최적화 비활성) |
| Release\|Win32 | x86 | 릴리스 빌드 (MaxSpeed 최적화) |
| Debug\|x64 | x64 | 64비트 디버그 빌드 |
| Release\|x64 | x64 | 64비트 릴리스 빌드 |

### 1.3 빌드 설정 상세
- **문자 집합**: Unicode
- **서브시스템**: Console
- **적합성 모드**: true (ConformanceMode)
- **미리 컴파일된 헤더(PCH)**: `stdafx.h` 사용 (Win32에서는 Use, x64에서는 Create)
- **XML 문서**: Debug|Win32에서 생성 활성화
- **대상 플랫폼**: Windows 10 SDK (10.0.17763.0)

### 1.4 릴리스 빌드 최적화
- **전체 프로그램 최적화** (WholeProgramOptimization)
- **함수 레벨 링킹** (FunctionLevelLinking)
- **내장 함수** (IntrinsicFunctions)
- **COMDAT 폴딩** (EnableCOMDATFolding)
- **참조 최적화** (OptimizeReferences)

### 1.5 외부 의존성

#### SFML 2.x (Simple and Fast Multimedia Library)
- 헤더 경로: `$(SolutionDir)\External\SFML\include`
- 라이브러리 경로: `$(SolutionDir)\External\SFML\lib`

**링크 라이브러리 (Debug)**:
- `sfml-graphics-d.lib`
- `sfml-system-d.lib`
- `sfml-audio-d.lib`
- `sfml-window-d.lib`
- `sfml-network-d.lib`

**링크 라이브러리 (Release)**:
- `sfml-graphics.lib`
- `sfml-system.lib`
- `sfml-audio.lib`
- `sfml-window.lib`
- `sfml-network.lib`

**런타임 DLL (11개)**:
- `sfml-audio-2.dll` / `sfml-audio-d-2.dll`
- `sfml-graphics-2.dll` / `sfml-graphics-d-2.dll`
- `sfml-network-2.dll` / `sfml-network-d-2.dll`
- `sfml-system-2.dll` / `sfml-system-d-2.dll`
- `sfml-window-2.dll` / `sfml-window-d-2.dll`
- `openal32.dll` (오디오 백엔드)

### 1.6 미리 컴파일된 헤더 (stdafx.h)
**C++ 표준 라이브러리**: algorithm, deque, iostream, map, memory, set, thread, utility, vector, list, stack, string, sstream, fstream, cmath

**SFML 모듈**: System, Window, Graphics, Audio, Network

---

## 2. 프로젝트 구조

```
OpenRPG/
├── OpenRPG.sln                    # Visual Studio 솔루션
├── External/SFML/                 # SFML 라이브러리 (include, lib)
└── OpenRPG/                       # 메인 프로젝트
    ├── main.cpp                   # 진입점
    ├── stdafx.h/cpp               # 미리 컴파일된 헤더
    ├── OpenRPG.vcxproj            # 프로젝트 파일
    ├── Components/                # 엔티티 컴포넌트
    │   ├── AnimationComponent     # 스프라이트 애니메이션
    │   ├── MovementComponent      # 이동 물리
    │   ├── HitboxComponent        # 충돌 감지
    │   └── SoundComponent         # 사운드 재생
    ├── Config/                    # 설정 파일 (INI)
    │   ├── window.ini             # 윈도우 설정
    │   ├── supported_keys.ini     # 키 매핑
    │   ├── gamestate_keybinds.ini # 게임 키바인드
    │   ├── editor_keybinds.ini    # 에디터 키바인드
    │   └── mainmenustate_keybinds.ini
    ├── Entities/                   # 게임 엔티티
    │   ├── Entity                 # 기본 엔티티
    │   └── Player                 # 플레이어
    ├── Game/                      # 코어 게임 루프
    │   └── Game                   # 싱글톤 게임 클래스
    ├── GUI/                       # UI 요소
    │   ├── Gui (Button, DropDownList)
    │   └── PauseMenu
    ├── Managers/                   # 시스템 매니저
    │   ├── StateManager           # 상태 관리
    │   └── SoundManager           # 사운드 관리
    ├── States/                    # 게임 상태
    │   ├── State                  # 기본 상태 클래스
    │   ├── MainMenu/              # 메인 메뉴
    │   ├── Game/                  # 게임플레이
    │   ├── Editor/                # 맵 에디터
    │   └── Settings/              # 설정
    ├── Tiles/                     # 타일 시스템 (스텁)
    ├── Fonts/                     # 폰트 리소스
    └── Resources/                 # 이미지, 사운드 에셋
```

**소스 파일 수**: C++ 파일 37개 (헤더 18개, 소스 19개)

---

## 3. 기능 분석

### 3.1 코어 엔진
| 기능 | 설명 | 상태 |
|------|------|------|
| 게임 루프 | 싱글톤 패턴의 메인 루프, 120 FPS 기본 | 완료 |
| 상태 관리 | 스택 기반 상태 머신 (Push/Pop) | 완료 |
| INI 설정 | 파일 기반 설정 시스템 | 완료 |
| 입력 시스템 | 설정 가능한 키바인드, 마우스 추적 | 완료 |

### 3.2 엔티티 컴포넌트 시스템
| 컴포넌트 | 기능 | 상태 |
|-----------|------|------|
| AnimationComponent | 스프라이트 시트 기반 프레임 애니메이션, 복수 애니메이션 관리, 우선순위 시스템 | 완료 |
| MovementComponent | 속도/가감속 기반 2D 이동, 방향 상태 추적, 델타타임 독립 | 완료 |
| HitboxComponent | 사각형 충돌 감지, 오프셋 히트박스, 디버그 렌더링 | 완료 |
| SoundComponent | 오디오 재생/일시정지/정지, 볼륨/루프 제어 | 완료 |

### 3.3 게임 상태
| 상태 | 기능 | 상태 |
|------|------|------|
| MainMenuState | 배경, 버튼 네비게이션, 상태 전환 | 완료 |
| GameState | 플레이어 조작, 일시정지 메뉴 통합 | 완료 |
| EditorState | 맵/레벨 편집 인터페이스 | 개발 중 |
| SettingsState | 드롭다운 기반 옵션 설정 | 완료 |

### 3.4 플레이어 기능
- 4방향 이동 (W/A/S/D)
- 공격 시스템 (좌클릭)
- 스프라이트 방향 전환
- 애니메이션: IDLE, WALK, ATTACK

### 3.5 GUI 시스템
- **Button**: 3상태 (IDLE/HOVER/ACTIVE), 텍스처 및 텍스트 커스터마이징
- **DropDownList**: 토글 드롭다운 메뉴, 키타임 쓰로틀링
- **PauseMenu**: 오버레이 일시정지 메뉴

### 3.6 오디오 시스템
- BGM: 배경 음악 관리 (루프 지원)
- SE: 효과음 병렬 재생
- 독립적 볼륨 조절 (0-100)

### 3.7 타일 시스템
- `Tile` 클래스 존재하지만 스텁 상태
- 맵/월드 시스템 미구현

---

## 4. 디자인 패턴

| 패턴 | 적용 위치 |
|------|-----------|
| Singleton | Game, StateManager, SoundManager |
| Component | AnimationComponent, MovementComponent, HitboxComponent, SoundComponent |
| State | State 기본 클래스 + 4개 상태 구현체 |
| Stack-based FSM | StateManager의 Push/Pop 상태 전환 |

---

## 5. 빌드 이슈 및 참고사항

### 현재 제한 사항
1. **Windows 전용**: Win32/x64만 지원, 크로스 플랫폼 빌드 시스템 없음
2. **CMake 미지원**: Visual Studio 프로젝트 파일에 의존
3. **CI/CD 없음**: 자동 빌드/테스트 파이프라인 부재
4. **패키지 관리자 미사용**: SFML을 `External/` 디렉토리에 직접 포함
5. **x64 빌드 불완전**: x64 설정에 SFML include/lib 경로 미설정, SFML 링크 라이브러리 미지정
6. **PCH 불일치**: Win32는 `Use`, x64는 `Create`로 설정 — x64 빌드가 올바르게 동작하지 않을 수 있음
7. **테스트 프레임워크 없음**: 단위 테스트 부재

### CI/CD
- **파일**: `.github/workflows/ccpp.yml`
- **플랫폼**: GitHub Actions, Ubuntu Latest
- **트리거**: push 이벤트
- **빌드 단계**: `./configure` → `make` → `make check` → `make distcheck`
- **문제점**: Autotools 설정 파일(configure.ac, Makefile.in)이 존재하지 않아 CI가 실패할 가능성이 높음. 프로젝트는 Visual Studio 기반이므로 CI 파이프라인과 불일치

### SFML 서브 의존성
- **FreeType** (freetype.lib) — 폰트 렌더링
- **FLAC** (flac.lib) — 오디오 압축
- **OGG** (ogg.lib) — 오디오 컨테이너
- **OpenAL** (openal32.dll) — 오디오 엔진 백엔드

### 미완성 기능
- 타일/맵 시스템
- 에디터 상태 (기본 프레임만 존재)
- 네트워크 기능 (SFML Network 링크되어 있지만 미사용)
