find_package(Threads REQUIRED)  # test_peer_lifetime이 std::thread 사용

# 내용이 있는 테스트만 등록합니다.
# test_dsl.cpp, test_modes.cpp는 아직 비어 있어서(main 없음) 빠져 있습니다.
# 내용을 채우면 아래 목록에 이름을 추가하세요.
set(NREF_TESTS
    test_basic
    test_main
    test_peer_lifetime
)

foreach(name IN LISTS NREF_TESTS)
    add_executable(${name} ${name}.cpp)
    target_link_libraries(${name} PRIVATE nrx::ref nref_dev_options Threads::Threads)
    add_test(NAME nref.${name} COMMAND ${name})
endforeach()
