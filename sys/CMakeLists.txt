# Require CMake 3.20+ for standard C++23 support 
cmake_minimum_required(VERSION 3.20)

# CMake sets the project name and version, gets C++ ready, finds the compiler, and sets up project settings.
project(AI-powerd-Unix-shell VERSION 0.1 LANGUAGES CXX)

# This tells CMake to use C++23 when compiling your C++ code.
set(CMAKE_CXX_STANDARD 23)

# This makes sure the compiler uses C++23 and doesn't switch to an older version.
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# This tells CMake to use standard C++23 without extra compiler-specific features.
set(CMAKE_CXX_EXTENSIONS OFF)

# This tells CMake to create a file containing the compiler commands used to build your project.
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

# This tells CMake to find Qt6 and make sure its Widgets library is available for the project.
find_package(Qt6 REQUIRED COMPONENTS Widgets)

# This sets up the project with Qt's recommended default settings.
qt_standard_project_setup()

# This creates an executable called AI-powerd-Unix-shell using the gui.cpp.cpp file.
qt_add_executable(AI-powerd-Unix-shell
    GUI.cpp
)

# This links the Qt6 Widgets library to your executable so you can use Qt's GUI features.
target_link_libraries(AI-powerd-Unix-shell PRIVATE Qt6::Widgets)