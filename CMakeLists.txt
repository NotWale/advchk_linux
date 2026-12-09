cmake_minimum_required(VERSION 3.16)
project(RetroPort CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

find_package(SDL2 REQUIRED)
find_package(SDL2_mixer REQUIRED)

add_executable(game
    src/main.cpp
    src/engine.cpp
    src/game_assets.cpp
    src/alien.cpp
    src/level.cpp
    src/gameplay.cpp
    src/gameplay_render.cpp
    src/bible_verses.cpp
    src/states.cpp
)

# On Windows SDL2main supplies WinMain and calls our regular main().
if(WIN32 AND TARGET SDL2::SDL2main)
    target_link_libraries(game PRIVATE SDL2::SDL2main)
endif()
target_link_libraries(game PRIVATE SDL2::SDL2 SDL2_mixer::SDL2_mixer)

# ---- Warnings and platform definitions ---------------------------------------
if(MSVC)
    target_compile_options(game PRIVATE /W4 /permissive- /utf-8)
    target_compile_definitions(game PRIVATE _CRT_SECURE_NO_WARNINGS)   # strncpy / sscanf
elseif(CMAKE_CXX_COMPILER_ID MATCHES "GNU|Clang")
    target_compile_options(game PRIVATE -Wall -Wextra)
endif()

if(WIN32)
    # Keep <windows.h> (if anything ever includes it) from defining min/max macros.
    target_compile_definitions(game PRIVATE NOMINMAX WIN32_LEAN_AND_MEAN)

    option(RETROPORT_HIDE_CONSOLE "Build as a GUI program without a console window" OFF)
    if(RETROPORT_HIDE_CONSOLE)
        set_target_properties(game PROPERTIES WIN32_EXECUTABLE ON)
    endif()

    # Make the build folder runnable: SDL DLLs and the assets folder next to game.exe.
    if(CMAKE_VERSION VERSION_GREATER_EQUAL 3.21)
        # With statically linked SDL the DLL list is empty; "echo" keeps the command valid then.
        add_custom_command(TARGET game POST_BUILD
            COMMAND ${CMAKE_COMMAND} -E
                    $<IF:$<BOOL:$<TARGET_RUNTIME_DLLS:game>>,copy_if_different,echo>
                    $<TARGET_RUNTIME_DLLS:game> $<TARGET_FILE_DIR:game>
            COMMAND_EXPAND_LISTS)
    endif()
    if(EXISTS "${CMAKE_SOURCE_DIR}/assets")
        add_custom_command(TARGET game POST_BUILD
            COMMAND ${CMAKE_COMMAND} -E copy_directory
                    "${CMAKE_SOURCE_DIR}/assets" "$<TARGET_FILE_DIR:game>/assets")
    endif()
endif()
