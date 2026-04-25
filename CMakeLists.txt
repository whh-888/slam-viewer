cmake_minimum_required(VERSION 3.12)

project(viewer)

set(CMAKE_CXX_STANDARD 17)

set(glfw3_DIR "D:/3rd/glfw-3.3.10/install/lib/cmake/glfw3")
find_package(glfw3 REQUIRED)

set(GLAD_ROOT "D:/3rd/glad-4.6")
include_directories(${GLAD_ROOT}/include)
set(GLAD_SOURCES ${GLAD_ROOT}/src/glad.c)


add_executable(${PROJECT_NAME} main.cpp ${GLAD_SOURCES})
target_link_libraries(${PROJECT_NAME} PRIVATE glfw)
