cmake_minimum_required(VERSION 3.24)

project(MyProject)

set(CMAKE_CXX_STANDARD 17)

find_package(SDL2 CONFIG REQUIRED)

add_executable(MyProject src/main.cpp)

target_link_libraries(MyProject PRIVATE SDL2::SDL2 SDL2::SDL2main)