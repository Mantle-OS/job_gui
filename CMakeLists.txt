cmake_minimum_required(VERSION 3.25)

project(JobGui
    VERSION 0.0.1
    LANGUAGES CXX
)

option(BUILD_SHARED_LIBS "Build shared libraries" ON)

include(CheckCXXCompilerFlag)
include(CheckSourceCompiles)
include(GenerateExportHeader)
include(GNUInstallDirs)
include(CheckIPOSupported)
include(CMakePackageConfigHelpers)

set(CMAKE_CXX_STANDARD 26)
set(CMAKE_CXX_EXTENSIONS OFF)
set(CMAKE_INCLUDE_CURRENT_DIR ON)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

check_ipo_supported(RESULT has_ipo OUTPUT output)
if(has_ipo)
    message(STATUS "IPO/LTO is supported: enabling")
    set(CMAKE_INTERPROCEDURAL_OPTIMIZATION ON)
else()
    message(WARNING "IPO/LTO is not supported: ${output}")
endif()

# [required dependencies]
find_package(Threads REQUIRED)
find_package(PkgConfig REQUIRED)

if(NOT TARGET Job::Core)
    find_package(JobCore CONFIG REQUIRED)
endif()

if(NOT TARGET Job::Threads)
    find_package(JobThreads CONFIG REQUIRED)
endif()

if(NOT TARGET Job::IO)
    find_package(JobIO CONFIG REQUIRED)
endif()

if(NOT TARGET Job::Render)
    find_package(JobRender CONFIG REQUIRED)
endif()

pkg_check_modules(Harfbuzz REQUIRED IMPORTED_TARGET harfbuzz)

add_subdirectory(libs)