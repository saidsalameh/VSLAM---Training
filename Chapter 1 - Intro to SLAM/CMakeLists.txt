cmake_minimum_required(VERSION 3.5)

# Set build type to Debug
set(CMAKE_BUILD_TYPE "Debug")

# Define the project
project(HelloSLAM)

# Create the shared library from source file
add_library(hello_shared SHARED libHelloSLAM.cpp)

# Add the executable target
add_executable(helloSLAM helloSLAM.cpp)

# Link the executable with the shared library
target_link_libraries(helloSLAM hello_shared)
