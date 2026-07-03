set(SHADER_SOURCES
	shader_s.cpp
)

add_library(shaders STATIC ${SHADER_SOURCES})
target_include_directories(shaders PUBLIC ${CMAKE_CURRENT_SOURCE_DIR})
target_include_directories(shaders PRIVATE ${PROJECT_SOURCE_DIR}/include)
