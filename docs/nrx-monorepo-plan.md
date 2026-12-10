# nrx 모노레포 통합 계획

목표: 흩어진 레포들을 `pjuny0301/nrx` 하나로 모아 `nrx::` 네임스페이스 아래 모듈로 관리한다.
사용하는 쪽은 `target_link_libraries(app PRIVATE nrx::ref)`처럼 필요한 모듈만 연결한다.

## 1. 현재 상태 (2026-12-10 기준)

| 레포 | 내용 | 상태 | nrx에서 |
|---|---|---|---|
| `nrx` (private) | README("utilities")만 있음 | 빈 레포 | **통합 레포(집)** |
| `nref` | `nrx::ref` 헤더 전용, 테스트 3개 통과, CMake·CI 정비됨 | 바로 옮길 수 있음 | `nrx::ref` |
| `event` | `event.hpp` 하나, 네임스페이스 `event` | 파일 끝에 `wire.hpp`가 붙여넣어져 있음(두 번째 `#pragma once`, 접두사 없는 `WIRE`/`WIRE_FN` 매크로) | `nrx::event` |
| `nfile` | `atfile → searfile → change_file` 상속 구조, `.hpp/.cpp` (컴파일 필요), 전역 네임스페이스 | **빌드 깨짐**: `changefile.cpp`가 없는 파일 `"change_file.hpp"`를 include함 (실제 파일은 `changefile.hpp`) | `nrx::file` 구현부 |
| `nrx-fie` | `file.hpp`에 더 다듬어진 `file` API **선언만** 있음 (구현 없음) | 설계안 | `nrx::file` 공개 API |
| `nrx-text` | `decode.cpp` 하나(`main` 포함), char/wchar_t → UTF-8 디코더 | `<text_encoding>`(C++26)과 iconv(POSIX)에 의존, 대부분 전역 네임스페이스 | `nrx::text` |
| `nrxtext` | README만 있음 | `nrx-text`와 중복 | **아카이브** |

참고:
- `nfile`과 `nrx-fie`는 둘 다 `fcommand::create/remove/rename/move/copy/exists`를 선언합니다. 둘을 같이 쓰면 이름이 충돌하므로, 하나의 `nrx::file`로 합쳐야 합니다.
- `nrx-text`는 GCC 13에서 컴파일되지 않습니다(`<text_encoding>` 없음, libstdc++ 14부터 제공). Windows에는 iconv가 기본으로 없습니다.
- 이번에 보지 않은 레포 `simple_timer`, `unicode`, `winWrap`, `Utility`도 nrx 모듈 후보입니다(`nrx::timer`, `nrx::win` 등).

## 2. 목표 구조

```
nrx/
├─ CMakeLists.txt              # NRX_WITH_<모듈> 옵션, nrx::nrx 묶음 타깃
├─ CMakePresets.json
├─ cmake/nrxConfig.cmake.in    # find_package(nrx COMPONENTS ref event ...)
├─ libs/
│  ├─ core/                    # nrx::core — 공용 매크로/버전 (헤더 전용)
│  │  └─ include/nrx/core/config.hpp
│  ├─ ref/                     # nrx::ref   (← nref, 레포 구조 그대로)
│  ├─ event/                   # nrx::event (← event)
│  ├─ file/                    # nrx::file  (← nrx-fie API + nfile 구현)
│  └─ text/                    # nrx::text  (← nrx-text)
├─ .github/workflows/ci.yml
└─ README.md
```

**모듈별 폴더(`libs/<모듈>/`)를 추천하는 이유:**
- 지금 nref 레포 구조(`include/`, `tests/`, `examples/`, `CMakeLists.txt`)를 그대로 `libs/ref/` 아래에 넣을 수 있습니다. `git subtree`로 히스토리째 가져오기도 쉽습니다.
- nref의 `CMakeLists.txt`는 이번에 `add_subdirectory`로 쓰여도 동작하게 고쳤으므로 거의 그대로 재사용됩니다. top-level이 아니면 테스트는 꺼지고, nrx 쪽에서 `NREF_BUILD_TESTS=ON`으로 켜면 됩니다.
- 헤더 전용(ref, event)과 컴파일이 필요한 모듈(file, text)을 모듈마다 `INTERFACE` / `STATIC` 라이브러리로 따로 정의할 수 있습니다.

`include` 경로는 모듈마다 달라도 사용하는 쪽에서는 항상 `#include <nrx/ref/nref.hpp>`, `#include <nrx/event/event.hpp>` 형태로 같습니다.

### 루트 CMakeLists.txt 뼈대

```cmake
cmake_minimum_required(VERSION 3.23)
project(nrx VERSION 0.1.0 LANGUAGES CXX)

option(NRX_BUILD_TESTS "nrx 전체 테스트" ${PROJECT_IS_TOP_LEVEL})
option(NRX_WITH_REF    "nrx::ref"   ON)
option(NRX_WITH_EVENT  "nrx::event" ON)
option(NRX_WITH_FILE   "nrx::file"  ON)
option(NRX_WITH_TEXT   "nrx::text"  OFF)  # C++26 <text_encoding> 필요 → 지원 컴파일러 늘면 ON

add_subdirectory(libs/core)  # nrx::core

add_library(nrx INTERFACE)
add_library(nrx::nrx ALIAS nrx)

if(NRX_WITH_REF)
    set(NREF_BUILD_TESTS ${NRX_BUILD_TESTS} CACHE BOOL "" FORCE)
    set(NREF_INSTALL OFF CACHE BOOL "" FORCE)       # 설치는 nrx가 한 번에
    add_subdirectory(libs/ref)
    target_link_libraries(nrx INTERFACE nrx::ref)
endif()
# event / file / text 도 같은 패턴
```

## 3. 진행 순서

### 단계 0 — nref 정비 (완료)
- `nrx::ref` 별칭 타깃, install/`find_package(nref)`, Presets, CI(gcc/clang/MSVC, ASan/UBSan/TSan)
- `NRX_ASSERT`/`NRX_FORCE_INLINE` 중복 정의 가드
- 버그 수정: 값 대입 연산자의 잘못된 `noexcept`(던지면 `std::terminate`로 프로그램이 죽던 문제), DSL `operator|`가 clang에서 무한 재귀로 컴파일되지 않던 문제

### 단계 1 — nrx 뼈대
1. `nrx` 레포에 위 루트 `CMakeLists.txt`, `CMakePresets.json`, CI를 만든다. nref 것을 복사해서 이름만 바꾸면 된다.
2. `libs/core/include/nrx/core/config.hpp`를 만들고 `NRX_ASSERT`, `NRX_FORCE_INLINE`, `NRX_VERSION_*`를 옮긴다. `nref.hpp`의 매크로 블록은 이 헤더를 include하는 것으로 바꾼다.

### 단계 2 — 레포 가져오기
히스토리가 짧아서(각 2~8 커밋) 복사해도 되지만, 남기고 싶으면 subtree를 쓴다:

```bash
git clone https://github.com/pjuny0301/nrx && cd nrx
git subtree add --prefix=libs/ref   https://github.com/pjuny0301/nref     main
git subtree add --prefix=libs/event https://github.com/pjuny0301/event    main
git subtree add --prefix=libs/file  https://github.com/pjuny0301/nfile    main
git subtree add --prefix=libs/text  https://github.com/pjuny0301/nrx-text main
# nrx-fie는 file.hpp 한 파일이라 libs/file/ 로 직접 복사
```

### 단계 3 — 모듈별 정리

**event → `nrx::event`** (작음, 먼저)
- `namespace event` → `namespace nrx::event`
- 파일 끝의 `wire.hpp` 부분을 `include/nrx/event/wire.hpp`로 분리
- 매크로 이름 `WIRE` → `NRX_WIRE`, `WIRE_FN` → `NRX_WIRE_FN` (짧은 매크로 이름은 다른 라이브러리와 충돌하기 쉬움)
- `include/nrx/event/event.hpp` 배치, `INTERFACE` 타깃, 테스트 추가

**file → `nrx::file`**
- 공개 API는 `nrx-fie/file.hpp` 설계를 따르고, 내부 구현은 `nfile`의 `atfile`/`searfile`/`change_file` 코드를 재사용한다.
- `changefile.cpp`의 include 오타 수정 (`"change_file.hpp"` → 실제 헤더 경로)
- 전역 클래스와 `fcommand`, `fsize_literals`를 `nrx::file` 안으로 옮긴다(예: `nrx::file::cmd`, `nrx::file::literals`).
- `STATIC` 라이브러리 타깃. `nfile/example.cpp`는 예제로 옮긴다.

**text → `nrx::text`** (의존성 때문에 마지막)
- `decode.cpp`를 `include/nrx/text/decode.hpp`와 `src/decode.cpp`로 나누고, `main`은 예제로 옮긴다.
- 전역 함수(`make_ret`, `append_utf8`, `decode` …)를 `nrx::text`로, 내부 함수는 `nrx::text::detail`로 옮긴다.
- `<text_encoding>`은 `__cpp_lib_text_encoding`로 감지하고, 없으면 대체 경로를 쓴다(Linux `nl_langinfo(CODESET)`, Windows `GetACP()`).
- 백엔드: Linux/macOS는 iconv(CMake `find_package(Iconv)`), Windows는 `MultiByteToWideChar`.

### 단계 4 — 정리
- 옛 레포(`nref`, `event`, `nfile`, `nrx-fie`, `nrx-text`, `nrxtext`)의 README에 "nrx로 이동함" 링크를 남기고, GitHub에서 Archive 처리한다. 삭제하지 말고 Archive로 둔다.
- `nrx`를 공개 라이브러리로 쓸 거라면 private → public으로 바꾼다.
- `v0.1.0` 태그를 만들고 README에 사용법을 적는다:

```cmake
include(FetchContent)
FetchContent_Declare(nrx GIT_REPOSITORY https://github.com/pjuny0301/nrx GIT_TAG v0.1.0)
FetchContent_MakeAvailable(nrx)
target_link_libraries(app PRIVATE nrx::ref nrx::event)
```

## 4. 정해야 할 것

- [ ] 레이아웃: `libs/<모듈>/` (추천) vs 루트 `include/nrx/*` 하나로 합치기
- [ ] 히스토리 보존 여부 (subtree vs 단순 복사)
- [ ] `nrx` 레포 공개 여부
- [ ] 버전 정책: nrx 전체가 하나의 버전을 쓰는 것을 추천. 0.x 동안은 minor 버전이 바뀌면 호환이 깨질 수 있음
- [ ] `simple_timer`, `unicode`, `winWrap`, `Utility`도 포함할지
