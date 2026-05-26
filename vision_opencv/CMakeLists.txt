cmake_minimum_required(VERSION 3.5)

project(vision_opencv)

if(NOT Python3_EXECUTABLE STREQUAL "/usr/bin/python3")
  set(Python3_EXECUTABLE "/usr/bin/python3" CACHE FILEPATH "System Python" FORCE)
endif()

find_package(Python3 REQUIRED COMPONENTS Interpreter)
find_package(ament_cmake REQUIRED)

ament_package()
