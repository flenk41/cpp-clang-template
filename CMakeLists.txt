cmake_minimum_required(VERSION 3.10)

# Автоматически берет имя текущей папки как название проекта
get_filename_component(ProjectId ${CMAKE_CURRENT_SOURCE_DIR} NAME)
project(${ProjectId} CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

# Собирает все .cpp файлы в папке в один проект
file(GLOB SOURCES "*.cpp")
add_executable(${ProjectId} ${SOURCES})