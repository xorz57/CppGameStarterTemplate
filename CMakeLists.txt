cmake_minimum_required(VERSION 3.28)

project(
  CppGameStarterTemplate
  VERSION 0.1.0
  DESCRIPTION "C++ Game Starter Template"
  LANGUAGES C CXX)

set(CMAKE_CXX_STANDARD 23)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

add_subdirectory(third_party SYSTEM)

add_executable(${PROJECT_NAME})
target_include_directories(${PROJECT_NAME} PUBLIC src)
target_sources(${PROJECT_NAME} PRIVATE src/main.cpp)
target_link_libraries(${PROJECT_NAME} PRIVATE glad::glad)
target_link_libraries(${PROJECT_NAME} PRIVATE SDL3::SDL3)
