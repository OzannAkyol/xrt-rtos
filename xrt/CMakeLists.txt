cmake_minimum_required(VERSION 3.20)
project(xrt LANGUAGES C)

set(CMAKE_C_STANDARD 11)
set(CMAKE_C_STANDARD_REQUIRED ON)

add_library(xrt STATIC
        src/xrt_list.c
)

target_include_directories(xrt
    PRIVATE src
    PUBLIC  inc
)

target_compile_options(xrt PRIVATE -Wall -Wextra)