cmake_minimum_required(VERSION 3.10)
project(learn-opengl)

# Explicitly set the compiler
set(CMAKE_C_COMPILER "clang")
set(CMAKE_CXX_COMPILER "clang++")

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

find_package(OpenGL REQUIRED)

# Add glad library
add_library(glad STATIC
    glad/src/glad.c
)

target_include_directories(glad PUBLIC
    glad/include
)

# Add executable
add_executable(learn-opengl learn-opengl.cpp)

# Link libraries
target_link_libraries(learn-opengl
    PRIVATE
    glad
    glfw
    OpenGL::GL
)

target_include_directories(learn-opengl
    PRIVATE
    glad/include
)
