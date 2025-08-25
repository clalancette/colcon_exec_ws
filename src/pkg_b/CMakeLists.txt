cmake_minimum_required(VERSION 3.20)

project(pkg_b)

install(DIRECTORY resource DESTINATION share/${PROJECT_NAME})
