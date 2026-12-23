
cmake_minimum_required(VERSION 3.20)
project(ToasterSandbox LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

add_executable(sandbox main.cpp)

target_compile_options(sandbox PRIVATE -Wall -Wextra)

if(EMSCRIPTEN)
    # Web: use Emscripten's SDL3 port.
    target_compile_options(sandbox PRIVATE --use-port=sdl3)
    target_link_options(sandbox PRIVATE --use-port=sdl3)
	target_link_options(sandbox PRIVATE
		--shell-file "${CMAKE_CURRENT_SOURCE_DIR}/shell.html"
	)

	set_property(TARGET sandbox APPEND PROPERTY
		LINK_DEPENDS "${CMAKE_CURRENT_SOURCE_DIR}/shell.html"
	)
    # Generate an HTML page alongside JavaScript and WebAssembly.
    set_target_properties(sandbox PROPERTIES SUFFIX ".html")
else()
    # Native: use our installed SDL3 library.
    find_package(SDL3 REQUIRED)
    target_link_libraries(sandbox PRIVATE SDL3::SDL3)
endif()
