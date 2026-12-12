cmake_minimum_required(VERSION 3.10)
project(sogo CXX)

file(GLOB SOURCES ${CMAKE_CURRENT_SOURCE_DIR}/src/*.cpp)

add_executable(sogo ${SOURCES})

target_include_directories(sogo PRIVATE ${CMAKE_CURRENT_SOURCE_DIR}/src)

target_compile_options(sogo PRIVATE
    -Wall
    -Wfloat-equal
    -Weffc++
    -Wold-style-cast
    -Woverloaded-virtual
    -Wshadow
    -Wpointer-arith
    -Wcast-align
    -Wsign-compare
    -Winline
    -pedantic
    -pipe
)

# Mirrors the old "release"/"schrotti" make targets:
#   cmake -B build -DSCHROTTI=ON
option(SCHROTTI "Enable SCHROTTI release flags (-O3 -march=native -DSCHROTTI)" OFF)
if(SCHROTTI)
    target_compile_options(sogo PRIVATE -O3 -march=native -DSCHROTTI)
endif()

# The old makefile linked -lXmu, but no source uses XMu; it was a leftover.

foreach(lib glut GLU GL Xext X11 m)
    string(TOUPPER ${lib} LIB_UPPER)
    find_library(${LIB_UPPER}_LIBRARY NAMES ${lib} REQUIRED)
    target_link_libraries(sogo PRIVATE ${${LIB_UPPER}_LIBRARY})
endforeach()

find_package(Threads REQUIRED)
target_link_libraries(sogo PRIVATE Threads::Threads)

# Runtime asset: copy next to the executable.
add_custom_command(TARGET sogo POST_BUILD
    COMMAND ${CMAKE_COMMAND} -E copy_if_different
        ${CMAKE_CURRENT_SOURCE_DIR}/src/bodenplatte.bmp
        $<TARGET_FILE_DIR:sogo>/bodenplatte.bmp
)