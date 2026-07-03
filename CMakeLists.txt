cmake_minimum_required(VERSION 3.10)
project(Renderer)

set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# Build GLFW from source
add_subdirectory(glfw-3.4)

# Build glad as a static library
add_library(glad STATIC src/glad.c)
target_include_directories(glad PUBLIC include)

add_subdirectory(src/shaders)

# Create main executable
add_executable(Renderer ./src/main.cpp)
target_compile_definitions(Renderer PRIVATE SHADER_DIR="${CMAKE_SOURCE_DIR}/src/shaders")
target_compile_definitions(Renderer PRIVATE TEXTURE_DIR="${CMAKE_SOURCE_DIR}/textures")

# Expose header search paths so sources can use non-relative includes
target_include_directories(Renderer PRIVATE include glfw-3.4/include)

# Link libraries (glad exposes include/, glfw exposes its own headers)
target_link_libraries(Renderer PRIVATE glad glfw shaders)
