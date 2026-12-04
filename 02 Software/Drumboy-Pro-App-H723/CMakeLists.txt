# Command-line build of official V1.10. Matches the CubeIDE Debug configuration
# in .cproject: -Ofast -g3 -ffast-math, DEBUG defined. Data cache stays on:
# main.cpp enables it after MPU_Config, which is how V1.10 ships.
#
#   cmake -G Ninja -S . -B build -DCMAKE_TOOLCHAIN_FILE=cmake/arm-none-eabi.cmake
#   ninja -C build
#
# build/ is gitignored. The raw image is for 0x08020000. Wrap it with
# Firmware/make_sd_package.py from the v1.19 tree; the factory bootloader
# accepts the same 36-byte header. Name the package Drumboy_Pro_Fw_01_10b.bin.
cmake_minimum_required(VERSION 3.22)
if(NOT CMAKE_TOOLCHAIN_FILE)
    set(CMAKE_TOOLCHAIN_FILE "${CMAKE_CURRENT_SOURCE_DIR}/cmake/arm-none-eabi.cmake")
endif()
project(Drumboy-Pro-App-H723 C CXX ASM)

set(CMAKE_C_STANDARD 11)
set(CMAKE_C_EXTENSIONS ON)
set(CMAKE_CXX_STANDARD 14)
set(CMAKE_CXX_EXTENSIONS ON)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

set(MCU_FLAGS -mcpu=cortex-m7 -mfpu=fpv5-d16 -mfloat-abi=hard -mthumb)

file(GLOB_RECURSE SOURCES CONFIGURE_DEPENDS
    Core/*.c Core/*.cpp Core/*.s
    common/*.c common/*.cpp
    FATFS/*.c Middlewares/*.c Drivers/*.c)

add_executable(${PROJECT_NAME} ${SOURCES})
set_target_properties(${PROJECT_NAME} PROPERTIES SUFFIX ".elf")

target_include_directories(${PROJECT_NAME} PRIVATE
    Core/Inc FATFS/Target FATFS/App
    Drivers/STM32H7xx_HAL_Driver/Inc Drivers/STM32H7xx_HAL_Driver/Inc/Legacy
    Middlewares/Third_Party/FatFs/src
    Drivers/CMSIS/Device/ST/STM32H7xx/Include Drivers/CMSIS/Include
    common
    Core/Library/Global Core/Library/Dac Core/Library/Controller Core/Library/Panel)

target_compile_definitions(${PROJECT_NAME} PRIVATE DEBUG USE_PWR_LDO_SUPPLY USE_HAL_DRIVER STM32H723xx)

target_compile_options(${PROJECT_NAME} PRIVATE
    ${MCU_FLAGS}
    -Ofast -g3 -ffast-math
    -ffunction-sections -fdata-sections -Wall -fstack-usage --specs=nano.specs
    $<$<COMPILE_LANGUAGE:CXX>:-fno-exceptions -fno-rtti -fno-use-cxa-atexit>
    $<$<COMPILE_LANGUAGE:ASM>:-x assembler-with-cpp>)

target_link_options(${PROJECT_NAME} PRIVATE
    ${MCU_FLAGS}
    -T${CMAKE_CURRENT_SOURCE_DIR}/STM32H723ZGTX_FLASH.ld
    --specs=nosys.specs --specs=nano.specs
    -Wl,-Map=${PROJECT_NAME}.map -Wl,--gc-sections -Wl,--print-memory-usage -static)
target_link_libraries(${PROJECT_NAME} PRIVATE -Wl,--start-group c m stdc++ supc++ -Wl,--end-group)

find_package(Python3 COMPONENTS Interpreter)
add_custom_command(TARGET ${PROJECT_NAME} POST_BUILD
    COMMAND ${CMAKE_OBJCOPY} -O binary $<TARGET_FILE:${PROJECT_NAME}> ${PROJECT_NAME}.bin
    COMMAND ${CMAKE_SIZE} $<TARGET_FILE:${PROJECT_NAME}>)
