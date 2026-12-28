cmake_minimum_required(VERSION 3.14)

project(tlsf
  VERSION 0.1.0
  LANGUAGES C
)

if(CMAKE_SOURCE_DIR STREQUAL CMAKE_CURRENT_SOURCE_DIR)
  set(TLSF_IS_TOP_LEVEL TRUE)
else()
  set(TLSF_IS_TOP_LEVEL FALSE)
endif()

option(TLSF_BUILD_TESTS "Build the tlsf test suite" ${TLSF_IS_TOP_LEVEL})
option(TLSF_INSTALL "Generate install targets for tlsf" ${TLSF_IS_TOP_LEVEL})

configure_file(
  "${CMAKE_CURRENT_SOURCE_DIR}/src/tlsf.h"
  "${CMAKE_CURRENT_BINARY_DIR}/include/tlsf.h"
  COPYONLY
)

add_library(tlsf
  src/tlsf.c
  src/tlsf.h
  src/queue.h
  src/utils.h
)
add_library(tlsf::tlsf ALIAS tlsf)

include(GNUInstallDirs)

target_include_directories(tlsf
  PUBLIC
    $<BUILD_INTERFACE:${CMAKE_CURRENT_BINARY_DIR}/include>
    $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}>
  PRIVATE
    $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/src>
)

target_compile_features(tlsf PRIVATE c_std_99)

target_compile_definitions(tlsf
  PRIVATE
    _POSIX_C_SOURCE=200809L
    _GNU_SOURCE
    _DEFAULT_SOURCE
    $<$<CONFIG:Debug>:DEBUG>
    $<$<NOT:$<CONFIG:Debug>>:NDEBUG>
)

if(CMAKE_C_COMPILER_ID MATCHES "GNU|Clang|AppleClang")
  target_compile_options(tlsf PRIVATE -Wall -Wextra)
endif()

if(TLSF_BUILD_TESTS)
  enable_testing()

  add_executable(t_tlsf src/t_tlsf.c)
  target_link_libraries(t_tlsf PRIVATE tlsf)
  target_include_directories(t_tlsf PRIVATE "${CMAKE_CURRENT_SOURCE_DIR}/src")
  target_compile_features(t_tlsf PRIVATE c_std_99)
  target_compile_definitions(t_tlsf
    PRIVATE
      _POSIX_C_SOURCE=200809L
      _GNU_SOURCE
      _DEFAULT_SOURCE
      DEBUG
  )
  if(CMAKE_C_COMPILER_ID MATCHES "GNU|Clang|AppleClang")
    target_compile_options(t_tlsf PRIVATE -UNDEBUG -Wall -Wextra)
  endif()

  add_test(NAME tlsf_test COMMAND t_tlsf)
endif()

if(TLSF_INSTALL)
  include(CMakePackageConfigHelpers)

  set_target_properties(tlsf PROPERTIES
    VERSION ${PROJECT_VERSION}
    SOVERSION 1
  )

  install(TARGETS tlsf
    EXPORT tlsfTargets
    ARCHIVE DESTINATION "${CMAKE_INSTALL_LIBDIR}"
    LIBRARY DESTINATION "${CMAKE_INSTALL_LIBDIR}"
    RUNTIME DESTINATION "${CMAKE_INSTALL_BINDIR}"
  )
  install(FILES "${CMAKE_CURRENT_SOURCE_DIR}/src/tlsf.h"
    DESTINATION "${CMAKE_INSTALL_INCLUDEDIR}"
  )

  install(EXPORT tlsfTargets
    FILE tlsfTargets.cmake
    NAMESPACE tlsf::
    DESTINATION "${CMAKE_INSTALL_LIBDIR}/cmake/tlsf"
  )

  configure_package_config_file(
    "${CMAKE_CURRENT_SOURCE_DIR}/cmake/tlsfConfig.cmake.in"
    "${CMAKE_CURRENT_BINARY_DIR}/tlsfConfig.cmake"
    INSTALL_DESTINATION "${CMAKE_INSTALL_LIBDIR}/cmake/tlsf"
  )
  write_basic_package_version_file(
    "${CMAKE_CURRENT_BINARY_DIR}/tlsfConfigVersion.cmake"
    VERSION ${PROJECT_VERSION}
    COMPATIBILITY SameMajorVersion
  )

  install(FILES
    "${CMAKE_CURRENT_BINARY_DIR}/tlsfConfig.cmake"
    "${CMAKE_CURRENT_BINARY_DIR}/tlsfConfigVersion.cmake"
    DESTINATION "${CMAKE_INSTALL_LIBDIR}/cmake/tlsf"
  )
endif()
