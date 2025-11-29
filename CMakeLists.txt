cmake_minimum_required(VERSION 3.10)

project(calculator_cpp LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

add_executable(calculator
    src/calculator.cpp
)

target_compile_options(calculator PRIVATE -g -Wall -Wextra -O2)
