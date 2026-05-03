cmake_minimum_required(VERSION 3.22)

enable_language(C ASM)

set(MX_Defines_Syms 
	AT32F403AVGT7
)

set(MX_Include_Dirs
    ${CMAKE_CURRENT_SOURCE_DIR}/../../core/inc
    ${CMAKE_CURRENT_SOURCE_DIR}/../../libraries/at32f403a/inc
    ${CMAKE_CURRENT_SOURCE_DIR}/../../libraries/cmsis/at32f403a/inc
)

set(MX_Application_Src
    ${CMAKE_CURRENT_SOURCE_DIR}/../../core/src/main.c
    ${CMAKE_CURRENT_SOURCE_DIR}/../../core/src/syscalls.c
    ${CMAKE_CURRENT_SOURCE_DIR}/../../core/src/sysmem.c
    ${CMAKE_CURRENT_SOURCE_DIR}/../../core/src/at32f403a_it.c
    ${CMAKE_CURRENT_SOURCE_DIR}/../../startup_at32f403a_407.s
)

set(AT32_Drivers_Src
    ${CMAKE_CURRENT_SOURCE_DIR}/../../libraries/cmsis/at32f403a/src/system_at32f403a_407.c
    ${CMAKE_CURRENT_SOURCE_DIR}/../../libraries/at32f403a/src/at32f403a_407_acc.c
    ${CMAKE_CURRENT_SOURCE_DIR}/../../libraries/at32f403a/src/at32f403a_407_adc.c
    ${CMAKE_CURRENT_SOURCE_DIR}/../../libraries/at32f403a/src/at32f403a_407_bpr.c
    ${CMAKE_CURRENT_SOURCE_DIR}/../../libraries/at32f403a/src/at32f403a_407_can.c
    ${CMAKE_CURRENT_SOURCE_DIR}/../../libraries/at32f403a/src/at32f403a_407_crc.c
    ${CMAKE_CURRENT_SOURCE_DIR}/../../libraries/at32f403a/src/at32f403a_407_crm.c
    ${CMAKE_CURRENT_SOURCE_DIR}/../../libraries/at32f403a/src/at32f403a_407_dac.c
    ${CMAKE_CURRENT_SOURCE_DIR}/../../libraries/at32f403a/src/at32f403a_407_debug.c
    ${CMAKE_CURRENT_SOURCE_DIR}/../../libraries/at32f403a/src/at32f403a_407_dma.c
    ${CMAKE_CURRENT_SOURCE_DIR}/../../libraries/at32f403a/src/at32f403a_407_emac.c
    ${CMAKE_CURRENT_SOURCE_DIR}/../../libraries/at32f403a/src/at32f403a_407_exint.c
    ${CMAKE_CURRENT_SOURCE_DIR}/../../libraries/at32f403a/src/at32f403a_407_flash.c
    ${CMAKE_CURRENT_SOURCE_DIR}/../../libraries/at32f403a/src/at32f403a_407_gpio.c
    ${CMAKE_CURRENT_SOURCE_DIR}/../../libraries/at32f403a/src/at32f403a_407_i2c.c
    ${CMAKE_CURRENT_SOURCE_DIR}/../../libraries/at32f403a/src/at32f403a_407_misc.c
    ${CMAKE_CURRENT_SOURCE_DIR}/../../libraries/at32f403a/src/at32f403a_407_pwc.c
    ${CMAKE_CURRENT_SOURCE_DIR}/../../libraries/at32f403a/src/at32f403a_407_rtc.c
    ${CMAKE_CURRENT_SOURCE_DIR}/../../libraries/at32f403a/src/at32f403a_407_sdio.c
    ${CMAKE_CURRENT_SOURCE_DIR}/../../libraries/at32f403a/src/at32f403a_407_spi.c
    ${CMAKE_CURRENT_SOURCE_DIR}/../../libraries/at32f403a/src/at32f403a_407_tmr.c
    ${CMAKE_CURRENT_SOURCE_DIR}/../../libraries/at32f403a/src/at32f403a_407_usart.c
    ${CMAKE_CURRENT_SOURCE_DIR}/../../libraries/at32f403a/src/at32f403a_407_usb.c
    ${CMAKE_CURRENT_SOURCE_DIR}/../../libraries/at32f403a/src/at32f403a_407_wdt.c
    ${CMAKE_CURRENT_SOURCE_DIR}/../../libraries/at32f403a/src/at32f403a_407_wwdt.c
    ${CMAKE_CURRENT_SOURCE_DIR}/../../libraries/at32f403a/src/at32f403a_407_xmc.c
)

set(MX_LINK_DIRS

)

set(MX_LINK_LIBS 
    at32_drivers
    ${TOOLCHAIN_LINK_LIBRARIES}
)

add_library(at32cubemx INTERFACE)
target_include_directories(at32cubemx INTERFACE ${MX_Include_Dirs})
target_compile_definitions(at32cubemx INTERFACE ${MX_Defines_Syms})

add_library(at32_drivers OBJECT)
target_sources(at32_drivers PRIVATE ${AT32_Drivers_Src})
target_link_libraries(at32_drivers PUBLIC at32cubemx)

target_sources(${CMAKE_PROJECT_NAME} PRIVATE ${MX_Application_Src})

target_link_directories(${CMAKE_PROJECT_NAME} PRIVATE ${MX_LINK_DIRS})

target_link_libraries(${CMAKE_PROJECT_NAME} ${MX_LINK_LIBS})

set_target_properties(${CMAKE_PROJECT_NAME} PROPERTIES ADDITIONAL_CLEAN_FILES ${CMAKE_PROJECT_NAME}.map)

if((CMAKE_C_STANDARD EQUAL 90) OR (CMAKE_C_STANDARD EQUAL 99))
    message(ERROR "Generated code requires C11 or higher")
endif()
