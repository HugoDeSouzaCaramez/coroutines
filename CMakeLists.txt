cmake_minimum_required(VERSION 4.0)
project(coroutines)

set(CMAKE_CXX_STANDARD 23)

add_executable(simple_coroutine
        8x01-simple_coroutine.cpp)

add_executable(yield_coroutine
        8x02-yield_coroutine.cpp)

add_executable(waiting_coroutine
        8x03-waiting_coroutine.cpp)

add_executable(fibonacci_generator
        8x04-fibonacci_generator.cpp)

add_executable(generator_cpp23
        8x05-generator_cpp23.cpp)

add_executable(integer_parser
        8x06-integer_parser.cpp)
