cmake_minimum_required(VERSION 3.28 FATAL_ERROR)

add_library(refract_module STATIC)
target_link_libraries(refract_module PUBLIC refract)
target_sources(refract_module
    PUBLIC
        FILE_SET CXX_MODULES
        FILES
        ${CMAKE_CURRENT_SOURCE_DIR}/refract.cppm
)
