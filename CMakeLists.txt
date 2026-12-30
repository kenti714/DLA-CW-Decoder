cmake_minimum_required(VERSION 3.13)

# Original Raspberry Pi Pico (RP2040), not Pico W.
set(PICO_BOARD pico CACHE STRING "Pico board")
if(NOT PICO_BOARD STREQUAL "pico")
    message(FATAL_ERROR "Firmware v1.0.0 targets Raspberry Pi Pico (pico), not Pico W.")
endif()

# Use the installed Pico SDK, e.g. -DPICO_SDK_PATH=C:/path/to/pico-sdk.
if(NOT PICO_SDK_PATH AND DEFINED ENV{PICO_SDK_PATH})
    set(PICO_SDK_PATH "$ENV{PICO_SDK_PATH}")
endif()
if(NOT PICO_SDK_PATH)
    message(FATAL_ERROR "Set PICO_SDK_PATH to the installed Raspberry Pi Pico SDK.")
endif()
include("${PICO_SDK_PATH}/external/pico_sdk_import.cmake")

project(DLA-CW-Decoder VERSION 1.0.0 LANGUAGES C CXX ASM)
set(CMAKE_C_STANDARD 11)
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)
pico_sdk_init()

add_executable(DLA-CW-Decoder src/DLA-CW-Decoder-v1.0.0.c)
option(DLA_CW_RX_DIAG "Enable periodic USB performance statistics" OFF)
option(DLA_CW_USB_STATUS "Enable USB startup and status messages" OFF)
target_compile_definitions(DLA-CW-Decoder PRIVATE
    RX_DIAG=$<BOOL:${DLA_CW_RX_DIAG}>
    USB_STATUS=$<BOOL:${DLA_CW_USB_STATUS}>
)
pico_set_program_name(DLA-CW-Decoder "DLA-CW-Decoder")
pico_set_program_version(DLA-CW-Decoder "1.0.0")
target_link_libraries(DLA-CW-Decoder
    pico_stdlib
    pico_stdio_usb
    hardware_adc
    hardware_dma
    hardware_clocks
    hardware_spi
    hardware_flash
    hardware_sync
    m
)
pico_enable_stdio_usb(DLA-CW-Decoder 1)
pico_enable_stdio_uart(DLA-CW-Decoder 0)
pico_add_extra_outputs(DLA-CW-Decoder)
