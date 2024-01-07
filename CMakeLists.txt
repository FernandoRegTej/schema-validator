cmake_minimum_required(VERSION 3.16)
project(schema-validator LANGUAGES CXX)
add_executable(schema-validator src/main.cpp)
set_target_properties(${PROJECT_NAME} PROPERTIES CXX_STANDARD 17)
