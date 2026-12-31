
option(RTOS_TYPE "RTOS_TYPE" "")

add_library(port_rtos 
  STATIC 
  ${CMAKE_CURRENT_SOURCE_DIR}/port_log.c
  
)

if(RTOS_TYPE STREQUAL "FREERTOS")
  target_sources(
    port_rtos
    PRIVATE 
    ${CMAKE_CURRENT_SOURCE_DIR}/rtos_primitives/FreeRTOS_port.c
  )

  target_link_libraries(ptypes PRIVATE freertos)
else()
  target_sources(
    port_rtos
    PRIVATE
    ${CMAKE_CURRENT_SOURCE_DIR}/rtos_primitives/port_rtos.c
  )
endif()

target_include_directories(
  port_rtos 
  PRIVATE 
  ${CMAKE_CURRENT_SOURCE_DIR}/include
)

target_link_libraries(
  port_rtos 
  INTERFACE 
  port_types port_log 
)
