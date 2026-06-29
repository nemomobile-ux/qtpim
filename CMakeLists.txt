cmake_minimum_required(VERSION 3.10)
project(Qt6Pim VERSION 6.0.0 LANGUAGES CXX)

set(CMAKE_AUTOMOC ON)
set(CMAKE_AUTORCC ON)
set(CMAKE_INCLUDE_CURRENT_DIR ON)

include(FeatureSummary)
include(GNUInstallDirs)
include(CMakePackageConfigHelpers)

set(CMAKE_INSTALL_PREFIX /usr)

set(QT_MIN_VERSION "6.8.0")
find_package(Qt6 REQUIRED COMPONENTS Core Gui Sql Qml CorePrivate)

add_subdirectory(src)
#add_subdirectory(tests)
