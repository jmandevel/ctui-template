cmake_minimum_required(VERSION 4.2.1)

project(ctui_template)

Include(FetchContent)
FetchContent_Declare(
    ctui
    GIT_REPOSITORY https://github.com/jmandevel/ctui
    GIT_TAG        prototype1
)
FetchContent_MakeAvailable(ctui)

add_executable(my_app)
target_link_libraries(
    my_app
        PRIVATE
           ctui
)
add_subdirectory(src)
add_subdirectory(content)

