cmake_minimum_required(VERSION 3.25)
set(CMAKE_CXX_STANDARD 23)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_VISIBILITY_PRESET hidden)

project(gdrl VERSION 1.0.0)

# Add all source files inside src (recursively)
file(GLOB_RECURSE SOURCES CONFIGURE_DEPENDS src/*.cpp)

# Set up the mod binary
add_library(${PROJECT_NAME} SHARED ${SOURCES})

if (NOT DEFINED ENV{GEODE_SDK} OR "$ENV{GEODE_SDK}" STREQUAL "")
    message(FATAL_ERROR "Unable to find Geode SDK! Please define GEODE_SDK environment variable to point to Geode")
endif()

set(GEODE_SDK_PATH "$ENV{GEODE_SDK}")
if (NOT EXISTS "${GEODE_SDK_PATH}/CMakeLists.txt" OR NOT EXISTS "${GEODE_SDK_PATH}/VERSION")
    message(FATAL_ERROR "GEODE_SDK must point to a Geode SDK source directory containing CMakeLists.txt and VERSION")
endif()

file(READ "${CMAKE_CURRENT_SOURCE_DIR}/mod.json" MOD_CONFIG)
string(JSON GEODE_REQUIRED_SDK_VERSION GET "${MOD_CONFIG}" geode)
file(STRINGS "${GEODE_SDK_PATH}/VERSION" GEODE_SDK_VERSION LIMIT_COUNT 1)
if (NOT GEODE_SDK_VERSION STREQUAL GEODE_REQUIRED_SDK_VERSION)
    message(FATAL_ERROR "Geode SDK version ${GEODE_SDK_VERSION} does not match mod.json requirement ${GEODE_REQUIRED_SDK_VERSION}")
endif()

message(STATUS "Found Geode SDK ${GEODE_SDK_VERSION}: ${GEODE_SDK_PATH}")
# Pin fmt before SDK dependencies request older versions.
include("${GEODE_SDK_PATH}/cmake/CPM.cmake")
CPMAddPackage("gh:fmtlib/fmt#12.2.1")

add_subdirectory("${GEODE_SDK_PATH}" ${CMAKE_CURRENT_BINARY_DIR}/geode)

# Set up dependencies, resources, and link Geode.
setup_geode_mod(${PROJECT_NAME})
