cmake_minimum_required(VERSION 3.23)  # FILE_SET HEADERS 사용

project(nref
    VERSION 0.1.0
    DESCRIPTION "nrx::ref — nullable reference (nref)"
    LANGUAGES CXX
)

# ─────────────────────────────────────────────────────────────────────────────
# 옵션
#   직접 빌드할 때(top-level)만 테스트/예제/설치를 기본으로 켭니다.
#   add_subdirectory / FetchContent로 가져다 쓰는 쪽에서는 라이브러리만 들어갑니다.
# ─────────────────────────────────────────────────────────────────────────────
option(NREF_BUILD_TESTS    "nref 테스트 빌드"                     ${PROJECT_IS_TOP_LEVEL})
option(NREF_BUILD_EXAMPLES "nref 예제 빌드"                       ${PROJECT_IS_TOP_LEVEL})
option(NREF_INSTALL        "install / find_package 지원 파일 생성" ${PROJECT_IS_TOP_LEVEL})
option(NREF_MSVC_UTF8      "MSVC 사용자에게 /utf-8 전파 (헤더의 한글 주석 보호)" ON)
set(NREF_SANITIZE "" CACHE STRING "테스트에 적용할 sanitizer 목록 (예: address;undefined, thread)")

# ─────────────────────────────────────────────────────────────────────────────
# 라이브러리: nrx::ref (헤더 전용)
# ─────────────────────────────────────────────────────────────────────────────
add_library(nref INTERFACE)
add_library(nrx::ref ALIAS nref)
set_target_properties(nref PROPERTIES EXPORT_NAME ref)  # 설치 후에도 nrx::ref

target_compile_features(nref INTERFACE cxx_std_20)

target_sources(nref INTERFACE
    FILE_SET HEADERS
    BASE_DIRS ${CMAKE_CURRENT_SOURCE_DIR}/include
    FILES
        include/nrx/ref/nref.hpp
        include/nrx/ref/nref_dsl.hpp
)

# 헤더에 UTF-8 한글 주석이 있어, 한국어 Windows(CP949)의 MSVC에서는
# C4819 경고나 주석 끝 줄바꿈이 먹히는 문제가 생길 수 있습니다.
if(NREF_MSVC_UTF8)
    target_compile_options(nref INTERFACE $<$<CXX_COMPILER_ID:MSVC>:/utf-8>)
endif()

# ─────────────────────────────────────────────────────────────────────────────
# 테스트 / 예제
# ─────────────────────────────────────────────────────────────────────────────
if(NREF_BUILD_TESTS OR NREF_BUILD_EXAMPLES)
    # 경고는 nref 자체 코드에만 적용 (사용자 프로젝트로 전파하지 않음)
    add_library(nref_dev_options INTERFACE)
    target_compile_options(nref_dev_options INTERFACE
        $<$<CXX_COMPILER_ID:GNU,Clang,AppleClang>:-Wall -Wextra -Wpedantic>
        $<$<CXX_COMPILER_ID:MSVC>:/W4 /permissive->
    )
    if(NREF_SANITIZE)
        list(JOIN NREF_SANITIZE "," _nref_san)
        target_compile_options(nref_dev_options INTERFACE
            -fsanitize=${_nref_san} -fno-omit-frame-pointer)
        target_link_options(nref_dev_options INTERFACE -fsanitize=${_nref_san})
    endif()
endif()

if(NREF_BUILD_TESTS)
    enable_testing()
    add_subdirectory(tests)
endif()

if(NREF_BUILD_EXAMPLES)
    add_subdirectory(examples)
endif()

# ─────────────────────────────────────────────────────────────────────────────
# 설치: find_package(nref) → nrx::ref
# ─────────────────────────────────────────────────────────────────────────────
if(NREF_INSTALL)
    include(GNUInstallDirs)
    include(CMakePackageConfigHelpers)

    install(TARGETS nref
        EXPORT nrefTargets
        FILE_SET HEADERS
    )

    set(NREF_CMAKE_DIR ${CMAKE_INSTALL_DATADIR}/cmake/nref)

    install(EXPORT nrefTargets
        NAMESPACE nrx::
        DESTINATION ${NREF_CMAKE_DIR}
    )

    configure_package_config_file(
        cmake/nrefConfig.cmake.in
        ${CMAKE_CURRENT_BINARY_DIR}/nrefConfig.cmake
        INSTALL_DESTINATION ${NREF_CMAKE_DIR}
    )
    write_basic_package_version_file(
        ${CMAKE_CURRENT_BINARY_DIR}/nrefConfigVersion.cmake
        COMPATIBILITY SameMinorVersion  # 0.x 동안은 minor가 바뀌면 호환 깨짐으로 취급
        ARCH_INDEPENDENT
    )
    install(FILES
        ${CMAKE_CURRENT_BINARY_DIR}/nrefConfig.cmake
        ${CMAKE_CURRENT_BINARY_DIR}/nrefConfigVersion.cmake
        DESTINATION ${NREF_CMAKE_DIR}
    )
endif()
