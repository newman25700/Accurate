cmake_minimum_required(VERSION 3.21)
project(Lessons VERSION 0.1.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

if(NOT CMAKE_BUILD_TYPE)
    set(CMAKE_BUILD_TYPE Release CACHE STRING "" FORCE)
endif()

if(MSVC)
    add_compile_options(/W4)
else()
    add_compile_options(-Wall -Wextra -Wpedantic)
endif()

# ----------------------------------------------------
list(APPEND CMAKE_PREFIX_PATH
     "${CMAKE_SOURCE_DIR}/external/mac/sdl3_i"
     "${CMAKE_SOURCE_DIR}/external/mac/spdlog_i")

find_package(SDL3 REQUIRED CONFIG)

find_package(spdlog REQUIRED CONFIG)


# Add the lessons_src subdirectory to the build
add_subdirectory(lessons_src)