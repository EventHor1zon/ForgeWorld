# Build the port_log library 

add_library(
  port_log 
  STATIC
  ${CMAKE_CURRENT_SOURCE_DIR}/port_log.c 
)

target_include_directories(
  port_log 
  PUBLIC 
  ${CMAKE_CURRENT_SOURCE_DIR}/include 
  PRIVATE 
  ${CMAKE_CURRENT_SOURCE_DIR}/
)

