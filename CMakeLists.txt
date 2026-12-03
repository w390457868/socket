cmake_minimum_required(VERSION 4.4)
project(socket)

set(CMAKE_CXX_STANDARD 14)

include_directories(.)

add_executable(socket
        client.cpp
        client.h
        sever.cpp
        sever.h)
