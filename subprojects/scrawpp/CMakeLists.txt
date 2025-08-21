# Copyright (c) 2016, Dennis Hamester <dennis.hamester@startmail.com>
#
# Permission to use, copy, modify, and/or distribute this software for any
# purpose with or without fee is hereby granted, provided that the above
# copyright notice and this permission notice appear in all copies.
#
# THE SOFTWARE IS PROVIDED "AS IS" AND THE AUTHOR DISCLAIMS ALL WARRANTIES WITH
# REGARD TO THIS SOFTWARE INCLUDING ALL IMPLIED WARRANTIES OF MERCHANTABILITY AND
# FITNESS. IN NO EVENT SHALL THE AUTHOR BE LIABLE FOR ANY SPECIAL, DIRECT,
# INDIRECT, OR CONSEQUENTIAL DAMAGES OR ANY DAMAGES WHATSOEVER RESULTING FROM
# LOSS OF USE, DATA OR PROFITS, WHETHER IN AN ACTION OF CONTRACT, NEGLIGENCE OR
# OTHER TORTIOUS ACTION, ARISING OUT OF OR IN CONNECTION WITH THE USE OR
# PERFORMANCE OF THIS SOFTWARE.

cmake_minimum_required(VERSION 3.1)
cmake_policy(VERSION 3.1)

project(scrawpp)

set(SCRAWPP_VERSION_MAJOR 0)
set(SCRAWPP_VERSION_MINOR 2)
set(SCRAWPP_VERSION_PATCH 1)
set(SCRAWPP_VERSION ${SCRAWPP_VERSION_MAJOR}.${SCRAWPP_VERSION_MINOR}.${SCRAWPP_VERSION_PATCH})

if(NOT CMAKE_BUILD_TYPE)
    set(CMAKE_BUILD_TYPE "Release")
endif()

option(BUILD_SHARED_LIBS "Build a shared library" ON)

set(INSTALL_INCLUDE_PATH include
  CACHE STRING "Installation path for the include files")
set(INSTALL_CMAKE_PATH lib/cmake/scrawpp-${SCRAWPP_VERSION_MAJOR}.${SCRAWPP_VERSION_MINOR}
  CACHE STRING "Installation path for CMake config files")
set(INSTALL_PKG_CONFIG_PATH lib/pkgconfig
  CACHE STRING "Installation path for pkg-config config files")


###############################################################################
#### scrawpp
###############################################################################

set(REQUIRED_SCRAW_VERSION 0.2.1)
find_package(scraw ${REQUIRED_SCRAW_VERSION} REQUIRED)

configure_file(scrawpp/version.hpp.in scrawpp/version.hpp)

add_library(scrawpp INTERFACE)
target_include_directories(scrawpp INTERFACE
  $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}>
  $<BUILD_INTERFACE:${CMAKE_CURRENT_BINARY_DIR}>
  $<INSTALL_INTERFACE:include>
  )
target_link_libraries(scrawpp INTERFACE
  scraw::scraw
  )

install(FILES
  scrawpp/context.hpp
  scrawpp/controller.hpp
  scrawpp/errors.hpp
  ${CMAKE_CURRENT_BINARY_DIR}/scrawpp/version.hpp
  COMPONENT development
  DESTINATION ${INSTALL_INCLUDE_PATH}/scrawpp
  )

install(TARGETS scrawpp EXPORT scrawpp-targets)

install(EXPORT scrawpp-targets
  COMPONENT development
  DESTINATION ${INSTALL_CMAKE_PATH}
  NAMESPACE scrawpp::
  )

include(CMakePackageConfigHelpers)

write_basic_package_version_file(cmake/scrawpp-config-version.cmake
  VERSION ${SCRAWPP_VERSION}
  COMPATIBILITY ExactVersion
  )

configure_package_config_file(cmake/scrawpp-config.cmake.in cmake/scrawpp-config.cmake
  INSTALL_DESTINATION ${INSTALL_CMAKE_PATH}
  )

install(FILES
  ${CMAKE_CURRENT_BINARY_DIR}/cmake/scrawpp-config-version.cmake
  ${CMAKE_CURRENT_BINARY_DIR}/cmake/scrawpp-config.cmake
  COMPONENT development
  DESTINATION ${INSTALL_CMAKE_PATH}
  )

configure_file(pkg-config/scrawpp.pc.in pkg-config/scrawpp.pc @ONLY)

install(FILES
  ${CMAKE_CURRENT_BINARY_DIR}/pkg-config/scrawpp.pc
  COMPONENT development
  DESTINATION ${INSTALL_PKG_CONFIG_PATH}
  )
