cmake_minimum_required(VERSION 3.20 FATAL_ERROR)
message(STATUS "CMake version ${CMAKE_VERSION}")

set(REFRACT_CXX_STANDARD 26 CACHE INTERNAL "refract C++ standard (visible across directory scopes for FetchContent consumers)")
set(CMAKE_CXX_STANDARD ${REFRACT_CXX_STANDARD})
set(CMAKE_CXX_EXTENSIONS OFF)

option(REFRACT_USE_IMPORT_STD "Use 'import std;' instead of standard library #includes" OFF)

set(REFRACT_IMPORT_STD_AVAILABLE FALSE)

if(REFRACT_USE_IMPORT_STD)
    if(REFRACT_CXX_STANDARD LESS 23)
        message(WARNING
            "REFRACT_USE_IMPORT_STD requires C++23 or newer; current standard is "
            "C++${REFRACT_CXX_STANDARD}. Falling back to standard library #includes.")
    elseif(CMAKE_VERSION VERSION_GREATER_EQUAL "4.5.0")
        if(CMAKE_CXX_STDLIB_MODULES_JSON)
            set(CMAKE_CXX_SCAN_FOR_MODULES ON)
            set(REFRACT_IMPORT_STD_AVAILABLE TRUE)
        else()
            message(WARNING
                "REFRACT_USE_IMPORT_STD is ON but CMAKE_CXX_STDLIB_MODULES_JSON is not "
                "set, so this toolchain cannot provide 'import std;'. Falling back to "
                "standard library #includes.")
        endif()
    else()
        if(CMAKE_VERSION VERSION_LESS_EQUAL "3.31.7")
            set(CMAKE_EXPERIMENTAL_CXX_IMPORT_STD "0e5b6991-d74f-4b3d-a41c-cf096e0b2508")
        elseif(CMAKE_VERSION VERSION_LESS_EQUAL "4.2.3")
            set(CMAKE_EXPERIMENTAL_CXX_IMPORT_STD "d0edc3af-4c50-42ea-a356-e2862fe7a444")
        elseif(CMAKE_VERSION VERSION_LESS_EQUAL "4.3.4")
            set(CMAKE_EXPERIMENTAL_CXX_IMPORT_STD "451f2fe2-a8a2-47c3-bc32-94786d8fc91b")
        elseif(CMAKE_VERSION VERSION_LESS_EQUAL "4.4.5")
            set(CMAKE_EXPERIMENTAL_CXX_IMPORT_STD "f35a9ac6-8463-4d38-8eec-5d6008153e7d")
        endif()

        if(DEFINED CMAKE_EXPERIMENTAL_CXX_IMPORT_STD)
            set(CMAKE_CXX_MODULE_STD ON)
            set(CMAKE_CXX_SCAN_FOR_MODULES ON)
            set(REFRACT_IMPORT_STD_AVAILABLE TRUE)
        else()
            message(WARNING
                "REFRACT_USE_IMPORT_STD is ON but no experimental 'import std;' UUID is "
                "known for CMake ${CMAKE_VERSION}. Falling back to standard library "
                "#includes.")
        endif()
    endif()
endif()

option(BUILD_STATIC_LIBS "Build static libraries instead of shared" OFF)

option(REFRACT_ENABLE_SANITIZERS "Enable sanitizers in debug builds" OFF)
option(REFRACT_USE_SANITIZER_ADDRESS "Enable address sanitizer" OFF)
option(REFRACT_USE_SANITIZER_KERNEL "Enable kernel address sanitizer" OFF)
option(REFRACT_USE_SANITIZER_HW "Enable hardware address sanitizer" OFF)
option(REFRACT_USE_SANITIZER_UNDEFINED "Enable undefined behavior sanitizer" OFF)
option(REFRACT_USE_SANITIZER_THREAD "Enable thread sanitizer" OFF)
option(REFRACT_USE_SANITIZER_MEMORY "Enable memory sanitizer" OFF)
option(REFRACT_USE_SANITIZER_LEAK "Enable leak sanitizer" OFF)
option(REFRACT_BUILD_TESTS "Build tests" OFF)
option(REFRACT_BUILD_MODULE "Build the C++ module" OFF)

function(add_sanitizers target)
    if(NOT REFRACT_ENABLE_SANITIZERS)
        return()
    endif()

    if(COMPILER_GCC OR COMPILER_CLANG OR COMPILER_APPLE_CLANG)
        set(SANITIZER_FLAGS "")
        
        if(REFRACT_USE_SANITIZER_ADDRESS)
            list(APPEND SANITIZER_FLAGS "-fsanitize=address")
        endif()

        if(REFRACT_USE_SANITIZER_KERNEL)
            list(APPEND SANITIZER_FLAGS "-fsanitize=kernel-address")
        endif()

        if(REFRACT_USE_SANITIZER_HW)
            list(APPEND SANITIZER_FLAGS "-fsanitize=hwaddress")
        endif()

        if(REFRACT_USE_SANITIZER_UNDEFINED)
            list(APPEND SANITIZER_FLAGS "-fsanitize=undefined")
        endif()

        if(REFRACT_USE_SANITIZER_THREAD)
            list(APPEND SANITIZER_FLAGS "-fsanitize=thread")
        endif()

        if(REFRACT_USE_SANITIZER_MEMORY)
            list(APPEND SANITIZER_FLAGS "-fsanitize=memory")
        endif()
        
        if(REFRACT_USE_SANITIZER_LEAK)
            list(APPEND SANITIZER_FLAGS "-fsanitize=leak")
        endif()
        
        if(SANITIZER_FLAGS)
            target_compile_options(${target} PRIVATE ${SANITIZER_FLAGS})
            target_link_options(${target} PRIVATE ${SANITIZER_FLAGS})
        endif()
    endif()
endfunction()

if(CMAKE_BUILD_TYPE STREQUAL "Release")
    add_compile_definitions(NDEBUG)
    
    if(COMPILER_GCC OR COMPILER_CLANG OR COMPILER_APPLE_CLANG)
        add_compile_options(-O3)
    elseif(COMPILER_MSVC)
        add_compile_options(/O2)
    endif()
    
    set(ENABLE_SANITIZERS OFF)
endif()

add_library(refract INTERFACE)

target_include_directories(refract INTERFACE
    $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
    $<INSTALL_INTERFACE:include>
)

target_compile_features(refract INTERFACE cxx_std_26)

include(CheckCXXCompilerFlag)
set(CMAKE_REQUIRED_FLAGS "-std=c++26")
check_cxx_compiler_flag("-freflection" REFRACT_HAS_FREFLECTION)
unset(CMAKE_REQUIRED_FLAGS)
if(REFRACT_HAS_FREFLECTION)
    target_compile_options(refract INTERFACE $<$<COMPILE_LANGUAGE:CXX>:-freflection>)
endif()

if(REFRACT_IMPORT_STD_AVAILABLE)
    target_compile_definitions(refract INTERFACE REFRACT_USE_IMPORT_STD)
    message(STATUS "refract: 'import std;' enabled (REFRACT_USE_IMPORT_STD defined)")
else()
    message(STATUS "refract: using standard library #includes")
endif()

if(REFRACT_BUILD_MODULE)
    add_subdirectory(src)
endif()

if(REFRACT_BUILD_TESTS)
    enable_testing()
    add_subdirectory(tests)
endif()

add_sanitizers(refract)
