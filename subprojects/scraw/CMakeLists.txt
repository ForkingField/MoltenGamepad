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
set(CMAKE_MODULE_PATH ${CMAKE_MODULE_PATH} ${CMAKE_SOURCE_DIR}/cmake)

project(scraw)

set(SCRAW_VERSION_MAJOR 0)
set(SCRAW_VERSION_MINOR 2)
set(SCRAW_VERSION_PATCH 1)
set(SCRAW_VERSION ${SCRAW_VERSION_MAJOR}.${SCRAW_VERSION_MINOR}.${SCRAW_VERSION_PATCH})

if(NOT CMAKE_BUILD_TYPE)
    set(CMAKE_BUILD_TYPE "Release")
endif()

option(BUILD_SHARED_LIBS "Build a shared library" ON)
option(BUILD_DOCS "Build and install documentation; requires Doxygen" ON)
option(BUILD_SCRAW_INFO "Build and install scraw_info tool" OFF)

set(INSTALL_BIN_PATH bin
  CACHE STRING "Installation path for the scraw_info tool")
set(INSTALL_LIB_PATH lib
  CACHE STRING "Installation path for the library")
set(INSTALL_INCLUDE_PATH include
  CACHE STRING "Installation path for the include files")
set(INSTALL_CMAKE_PATH lib/cmake/scraw-${SCRAW_VERSION_MAJOR}.${SCRAW_VERSION_MINOR}
  CACHE STRING "Installation path for CMake config files")
set(INSTALL_PKG_CONFIG_PATH lib/pkgconfig
  CACHE STRING "Installation path for pkg-config config files")
set(INSTALL_DOC_PATH share/doc/scraw
  CACHE STRING "Installation path for the documentation")


###############################################################################
#### scraw
###############################################################################

set(LIBUSB_REQUIRED_VERSION 1.0.16)
find_package(libusb-1.0 ${LIBUSB_REQUIRED_VERSION} REQUIRED)

set(CMAKE_THREAD_PREFER_PTHREAD ON)
set(THREADS_PREFER_PTHREAD_FLAG ON)
find_package(Threads REQUIRED)

configure_file(scraw/version.h.in scraw/version.h)

add_library(scraw
  scraw/context.c
  scraw/device.c
  scraw/controller.c
  scraw/version.c
  )
target_include_directories(scraw PUBLIC
  $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}>
  $<BUILD_INTERFACE:${CMAKE_CURRENT_BINARY_DIR}>
  $<INSTALL_INTERFACE:include>
  )
set_target_properties(scraw PROPERTIES
  C_STANDARD 11
  C_STANDARD_REQUIRED ON
  C_VISIBILITY_PRESET hidden
  VERSION ${SCRAW_VERSION}
  SOVERSION ${SCRAW_VERSION_MAJOR}
  )
target_link_libraries(scraw PRIVATE
  libusb-1.0::libusb-1.0
  Threads::Threads
  )

install(FILES scraw/scraw.h ${CMAKE_CURRENT_BINARY_DIR}/scraw/version.h
  COMPONENT development
  DESTINATION ${INSTALL_INCLUDE_PATH}/scraw
  )

install(TARGETS scraw EXPORT scraw-targets
  LIBRARY DESTINATION ${INSTALL_LIB_PATH} COMPONENT runtime
  ARCHIVE DESTINATION ${INSTALL_LIB_PATH} COMPONENT development
  )

install(EXPORT scraw-targets
  COMPONENT development
  DESTINATION ${INSTALL_CMAKE_PATH}
  NAMESPACE scraw::
  )

include(CMakePackageConfigHelpers)

write_basic_package_version_file(cmake/scraw-config-version.cmake
  VERSION ${SCRAW_VERSION}
  COMPATIBILITY ExactVersion
  )

configure_package_config_file(cmake/scraw-config.cmake.in cmake/scraw-config.cmake
  INSTALL_DESTINATION ${INSTALL_CMAKE_PATH}
  )

install(FILES
  ${CMAKE_CURRENT_BINARY_DIR}/cmake/scraw-config-version.cmake
  ${CMAKE_CURRENT_BINARY_DIR}/cmake/scraw-config.cmake
  COMPONENT development
  DESTINATION ${INSTALL_CMAKE_PATH}
  )

configure_file(pkg-config/scraw.pc.in pkg-config/scraw.pc @ONLY)

install(FILES
  ${CMAKE_CURRENT_BINARY_DIR}/pkg-config/scraw.pc
  COMPONENT development
  DESTINATION ${INSTALL_PKG_CONFIG_PATH}
  )


###############################################################################
#### documentation
###############################################################################

if(BUILD_DOCS)
  find_package(Doxygen)
  if(NOT DOXYGEN_FOUND)
    message(WARNING "Doxygen not found. Documentation will not be built.")
    set(BUILD_DOCS OFF)
  endif()
endif()

if(BUILD_DOCS)
  configure_file(doc/Doxyfile.in doc/Doxyfile)

  add_custom_command(
    OUTPUT ${PROJECT_BINARY_DIR}/doc/html/index.html
    DEPENDS doc/Doxyfile
    DEPENDS doc/mainpage.dox
    DEPENDS doc/ctx.dox
    DEPENDS doc/ctrl.dox
    DEPENDS doc/misc.dox
    DEPENDS ${PROJECT_SOURCE_DIR}/scraw/scraw.h
    DEPENDS ${PROJECT_BINARY_DIR}/scraw/version.h
    COMMAND ${CMAKE_COMMAND} -E make_directory ${PROJECT_BINARY_DIR}/doc/scraw
    COMMAND ${CMAKE_COMMAND} -E copy ${PROJECT_SOURCE_DIR}/scraw/scraw.h ${CMAKE_CURRENT_BINARY_DIR}/doc/scraw
    COMMAND ${CMAKE_COMMAND} -E copy ${PROJECT_BINARY_DIR}/scraw/version.h ${CMAKE_CURRENT_BINARY_DIR}/doc/scraw
    COMMAND ${DOXYGEN_EXECUTABLE} ${CMAKE_CURRENT_BINARY_DIR}/doc/Doxyfile
    )

  add_custom_target(doc ALL
    DEPENDS ${CMAKE_CURRENT_BINARY_DIR}/doc/html/index.html
    SOURCES doc/Doxyfile
    )

  install(DIRECTORY ${CMAKE_CURRENT_BINARY_DIR}/doc/html
    DESTINATION ${INSTALL_DOC_PATH}
    COMPONENT documentation
    )
endif()


###############################################################################
#### scraw_info
###############################################################################

if(BUILD_SCRAW_INFO)
  add_executable(scraw_info scraw_info/main.c)
  set_target_properties(scraw_info PROPERTIES
    C_STANDARD 11
    C_STANDARD_REQUIRED ON
    )
  target_link_libraries(scraw_info scraw)

  install(TARGETS scraw_info
    RUNTIME DESTINATION ${INSTALL_BIN_PATH} COMPONENT runtime
    )
endif()
