# Build the port_types interface library 
option(RTOS_TYPE "RTOS_TYPE" "")

add_library(port_types INTERFACE)

target_include_directories(
  port_types 
    INTERFACE 
  ${CMAKE_CURRENT_SOURCE_DIR}/
)

