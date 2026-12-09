cmake_minimum_required(VERSION 3.13)

if (NOT DEFINED PICO_SDK_PATH)
    set(PICO_SDK_PATH "$ENV{PICO_SDK_PATH}")
endif()

if (NOT EXISTS "${PICO_SDK_PATH}/external/pico_sdk_import.cmake")
    message(FATAL_ERROR "Set PICO_SDK_PATH to the Pico SDK directory. The Dev Container sets this automatically.")
endif()

include("${PICO_SDK_PATH}/external/pico_sdk_import.cmake")

project(hello_uart LANGUAGES C CXX ASM)
pico_sdk_init()

add_executable(hello_uart examples/hello_uart/main.c)
target_link_libraries(hello_uart PRIVATE pico_stdlib)
pico_enable_stdio_uart(hello_uart 1)
pico_enable_stdio_usb(hello_uart 0)
pico_add_extra_outputs(hello_uart)
