# 내용이 있는 예제만 등록합니다.
# basic / bound_view / mode_transition / stored_pointer.cpp는 아직 비어 있어 빠져 있습니다.
set(NREF_EXAMPLES
    quick_start
)

foreach(name IN LISTS NREF_EXAMPLES)
    add_executable(example_${name} ${name}.cpp)
    target_link_libraries(example_${name} PRIVATE nrx::ref nref_dev_options)
endforeach()
