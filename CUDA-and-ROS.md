# CUDA and ROS

Using CUDA and ROS together is actually pretty easy. This guide assumes that you are using catkin as your build system. You will also need to be using [catkin simple](https://github.com/catkin/catkin_simple) to create your CMake file, though I would strongly recommend doing this anyways, since it will make your life so much easier.

The following setup is illustrated through a simple Hello World example. In your project folder, the files ``CMakeLists.txt`` and ``package.xml``. Then create a folder called ``src`` and inside there a file called ``hello.cu``. If you are unfamiliar with catkin-simple, the ``package.xml`` defines the ROS dependencies you have and will automatically go through and find them for you. Nice huh?

## CMakeLists.txt
This is a bare-bones CMakeLists example of how CUDA and ROS can be cross-compiled.
```
cmake_minimum_required(VERSION 2.8.3)
project(cuda_test)
set(CMAKE_CUDA_COMPILER  /usr/local/cuda-9.1/bin/nvcc)

find_package(catkin_simple REQUIRED)
find_package(CUDA REQUIRED)

catkin_simple()

#Here you can set any ncvv compiler flags, if you so wish
#SET(CUDA_NVCC_FLAGS "${CUDA_NVCC_FLAGS} -DMY_DEF=1")

#Here you can set any gcc/cmake compiler flags, if you so wish
SET(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -std=c++11 -O3")

#Add all of your sources here
cuda_add_executable(
  cuda_test_cu
  src/hello.cu
)

#Link the executable to the necessary libs
target_link_libraries(
   cuda_test_cu
   ${catkin_LIBRARIES}
   ${CUDA_LIBRARIES}
)

# CMake Indexing
FILE(GLOB_RECURSE LibFiles "include/*")
add_custom_target(headers SOURCES ${LibFiles})

cs_install()
```

## package.xml
Since we have basically no dependencies here, our package.xml is very empty. Have a look at the [catkin-simple](https://github.com/ACRVMonash/LabWiki/wiki/Catkin-Simple) wiki page for more help with this.
```
<?xml version="1.0"?>
<package format="2">
  <name>cuda_test</name>
  <version>0.0.0</version>
  <description>Hello World via CUDA, ROS and STL</description>
  <maintainer email="timo.stoffregen@monash.edu">Timo S</maintainer>
  <license>GNU GPL</license>

  <buildtool_depend>catkin</buildtool_depend>
  <buildtool_depend>catkin_simple</buildtool_depend>

  <depend>roscpp</depend>

</package>
```