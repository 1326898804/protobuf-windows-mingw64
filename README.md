# protobuf-windows-mingw64
protobuf-windows-mingw64的预编译库

# 使用方法
在release里下载压缩包解压至项目里，例如 "项目/ThirdPart/"下
```cmake
set(absl_DIR ${CMAKE_SOURCE_DIR}/ThirdPart/protobuf/lib/cmake/absl)
set(protobuf_DIR ${CMAKE_SOURCE_DIR}/ThirdPart/protobuf/lib/cmake/protobuf)
set(ZLIB_ROOT ${CMAKE_SOURCE_DIR}/ThirdPart/zlib)  //注意这里不能直接ThirdPart/zlib要用绝对路径${CMAKE_SOURCE_DIR}/ThirdPart/zlib
set(ZLIB_INCLUDE_DIR ${ZLIB_ROOT}/include)
set(ZLIB_LIBRARY ${ZLIB_ROOT}/lib/libzlibstatic.a)
find_package(ZLIB REQUIRED)
find_package(absl REQUIRED CONFIG)
find_package(protobuf REQUIRED CONFIG)

//你自己的add_execuble或add_library
target_link_libraries(要链接的应用 protobuf::libprotobuf absl::any)
```
