cmake_minimum_required(VERSION 3.10)

project(wfc_jsonrpc VERSION "0.9.11")

include(cmake/ci.cmake)

wci_submodule(NAME wfc SUPERMODULE DIRECT)
enable_stat()

add_subdirectory(utilites)

add_subdirectory(package)

if ( BUILD_TESTING )
  enable_testing()
  add_subdirectory(tests)
endif()

include(cmake/install.cmake)
