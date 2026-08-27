cmake_minimum_required(VERSION 3.21)
project(Qtricolor VERSION 1.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

set(CMAKE_AUTOMOC ON)
set(CMAKE_AUTORCC ON)
set(CMAKE_AUTOUIC ON)

find_package(Qt5 COMPONENTS
        Core
        Gui
        Widgets
        REQUIRED)

set(PROJECT_SOURCES
    src/main.cpp
    src/colorfulCircle.cpp
    include/colorfulCircle.h
    resources.qrc
)

add_executable(${PROJECT_NAME} ${PROJECT_SOURCES})

# Проверяем, какой компилятор используется
if(CMAKE_CXX_COMPILER_ID STREQUAL "GNU" OR CMAKE_CXX_COMPILER_ID STREQUAL "Clang")
    # Для MinGW / GCC / Clang:
    # -Os: оптимизация под размер
    # -s или -Wl,-s: полное удаление таблицы символов и отладочной информации из .exe
    target_compile_options(${PROJECT_NAME} PRIVATE -Os)
    target_link_options(${PROJECT_NAME} PRIVATE -Wl,-s)

elseif(CMAKE_CXX_COMPILER_ID STREQUAL "MSVC")
    # Для MSVC (Visual Studio):
    # /O1: оптимизация под минимальный размер
    # /Gw: оптимизация данных на уровне линкера
    target_compile_options(${PROJECT_NAME} PRIVATE /O1)
    target_link_options(${PROJECT_NAME} PRIVATE /OPT:REF /OPT:ICF) # Удаление дубликатов и мертвого кода
endif()

target_link_libraries(${PROJECT_NAME}
        Qt5::Core
        Qt5::Gui
        Qt5::Widgets
)

target_include_directories(${PROJECT_NAME} PRIVATE
    ${CMAKE_CURRENT_SOURCE_DIR}
)
