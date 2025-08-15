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

# 如果版本不是你想要的，想自己构建的话
1.先下载zlib源码，解压后创建build目录。

```bash
cmake .. -G"MinGW Makefiles" -DCMAKE_CXX_COMPILER=F:/MinGW/bin/g++.exe -DCMAKE_C_COMPILER=F:/MinGW/bin/gcc.exe
mingw32-make.exe -j
mingw32-make.exe install DESTDIR=install
```

这样zlib库的文件就会输出到build/install里。例如我是build\install\Program Files (x86)\zlib（奇奇怪怪的路径）

2.然后下载protobuf源码，解压后创建build目录。

这里注意最好将 protobuf-32.0-rc2\cmake\abseil-cpp.cmake 里这些注释掉，让protobuf自己下载absl

```
 # if (NOT protobuf_FORCE_FETCH_DEPENDENCIES)
    # Use "CONFIG" as there is no built-in cmake module for absl.
    #find_package(absl CONFIG)
 # endif()
```

```bash
cmake.exe .. -G"MinGW Makefiles" -DCMAKE_CXX_COMPILER=F:/MinGW/bin/g++.exe -DCMAKE_C_COMPILER=F:/MinGW/bin/gcc.exe -DZLIB_INCLUDE_DIR="D:\Code\protobuf-32.0-rc2\zlib-1.3.1\build\install\Program Files (x86)\zlib\include" -DZLIB_LIBRARY="D:\Code\protobuf-32.0-rc2\zlib-1.3.1\build\install\Program Files (x86)\zlib\lib\libzlibstatic.a" -Dprotobuf_BUILD_TESTS=OFF
mingw32-make.exe -j
mingw32-make.exe install DESTDIR=install
```

这样protobuf库的文件就会输出到build/install里。例如我是build\install\Program Files (x86)\protobuf

3.得到zlib和protobuf的库之后按照上面的方法添加到你自己的项目里就行了
