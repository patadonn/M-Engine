cmake_minimum_required(VERSION 4.4.4 FATAL_ERROR)

project(M_Engine)

set(GLFW_BUILD_DOCS OFF CACHE BOOL "" FORCE)
set(GLFW_BUILD_TESTS OFF CACHE BOOL "" FORCE)
set(GLFW_BUILD_EXAMPLES OFF CACHE BOOL "" FORCE)

add_subdirectory(external/glfw)
find_package(OpenGL REQUIRED)

add_executable(M_Engine src/main.cpp)

target_link_libraries(M_Engine glfw)
target_link_libraries(M_Engine OpenGL::GL)