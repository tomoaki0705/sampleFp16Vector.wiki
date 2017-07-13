# abstract
How do you build OpenCV project ? using makefile or Visual Studio ?  To use OpenCV, you need to setup some configurations. now how do you do them ?

The following document explains how to set up OpenCV on Visual Studio using cmake.  It's supposed to work universal among any version of OpenCV.

# Linking with libraries
## Get rid of hard coding.
- You may see some hard coded path in the source code, some time

```c
#if _DEBUG
#pragma comment(lib, "opencv_calib3d320d.lib")
#pragma comment(lib, "opencv_core320d.lib")
#pragma comment(lib, "opencv_highgui320d.lib")
#pragma comment(lib, "opencv_imgproc320d.lib")
// snip
#else
#pragma comment(lib, "opencv_calib3d320.lib")
#pragma comment(lib, "opencv_core320.lib")
#pragma comment(lib, "opencv_highgui320.lib")
#pragma comment(lib, "opencv_imgproc320.lib")
// snip
#endif
```
- Never write the full path of OpenCV in your project.
- **NEVER WRITE THE FULL PATH OF OPENCV IN YOUR PROJECT**.  It's bold sentence, and it's bold for good reason.
- If you can guarantee ALL of the following points, you have a chance that you have a right to write a full path in your project
   - **ONLY** your self will read or build the project
   - Your code will never be built on other OS (Windows/Linux/Mac and so on)
   - You will **NEVER** change the version of OpenCV
   - You will **NEVER** build the source code on other machine/hard drive.  Hence, your computer/hard drive has to live **FOR EVER**.
- Now I'm quite sure that the no one fulfills the last requirement.
- let cmake handle the paths for you

## Don't use the property sheet.
- I believe this approach is common among various Visual Studio.
- This property sheet IS a smart approach since it divides the code and the configuration in a different space.
- Now you have a freedom to install your OpenCV in an arbitrary location, and point that path using property sheet. Cool!
- Still, my point is that "pointing the OpenCV is still head aching"
- If you write the path of OpenCV in property sheet, it means you are hard coding the path of OpenCV, well, not in the source code, but still the meaning is same.
- The approach of the property sheet doesn't solve any of the previous situation
   - For example, if you wish to use another version of OpenCV, you have to change all the path in the property sheet.
   - If your hard drive crashes, you need to install OpenCV again, but it has to be at the same location.  Isn't it pain to install OpenCV to same location every time ?

# Header files
- As well as the library files, you need to specify the header files of OpenCV
- Based on exactly the same reason, you shouldn't use property sheet nor write the full path in your source code.
- Let cmake handle the path, and you concentrate on your algorithm.
- To make the header file more universal against OpenCV, you should only include
```
#include <opencv2/opencv.hpp>
```
- This header file is a special file.  It includes all the available modules in OpenCV.
   - If you build against OpenCV 3 series, you'll automatically include ```imgcodecs``` module
   - If you build OpenCV with CUDA, you'll automatically include cuda related modules, respectively
- For exmpale, in OpenCV 3 series, the imwrite/imread has moved to "imgcodecs" module, when the same functions still remain in "highgui" module in OpenCV 2.4 series.
- To handle the difference, you need to write something like this.
  #include <core.hpp>
  #include <highgui.hpp>
  #if CV_VERSION_MAJOR == 3
  #include <imgcodecs.hpp>
  #endif
- Now this #if approach is UGLY.  It just a waist of lines.
- Just write one line instead of it
  #include <opencv2/opencv.hpp>
- Now as a con for this, it may take a longer time for compilation, since this opencv.hpp includes all available header in OpenCV. Correct, it will probably take longer time for the compilation, but how long ?
- I havn't major it, and neither do I imagine to measure the difference. I'm very confident that taking care of the compilation time is very small problem compared to taking care of multiple version of OpenCV
- Just write one line.  IT"S WORTH DOING IT.


3. CMake
- So, using cmake will make your life much more easier
- Especially if you have to read/write a code from your colleague which uses a different version of OpenCV, you might want to have a war with your colleague at the end.
- Don't worry just follow the following procedure to avoid the war.

  - (optional) build OpenCV using cmake and install it to any location
  - set environment variable "OPENCV_DIR" and point your INSTALL_DIR
  - use CMake to build your OpenCV project
  - use "Find_Package(OpenCV REQUIRED)" in your cmake file

Let's dig in to each procedure

3.1. Build OpenCV using cmake and install it to any location
- This step is optional, but it comes at the beginning
- It might work by getting the pre-build OpenCV from the official site, but I really recommend you to build OpenCV from the source code.
- Just remember where you installed it.

3.2. Set environment variable "OPENCV_DIR" and point your INSTALL_DIR
- This is the key point.
- If you set OPENCV_DIR variable on your system, cmake will refer it.
- For instance, my computer holds such a path in OPENCV_DIR
  C:\opencv\build\install
- This trick will work for known Linux distributions and probably for Mac(probably)

3.3 Use CMake to build your OpenCV project and use Find_package(OpenCV)
- At last, the cmake comes
- For a simple program, your CMakeLists.txt should look something like following

cmake_minimum_required(VERSION 2.8)

project(universalOpenCV)

add_executable(program main.cpp)

find_package(OpenCV REQUIRED)

include_directories(${OpenCV_INCLUDE_DIRS})

target_link_libraries(program ${OpenCV_LIBS})


- Very nice and clean, isn't it ?
- The include path and the library path will be handled nice and clean by cmake
- If you re-install/re-setup your new machine, all you need to do is build OpenCV and specify the location by OPENCV_DIR
- If you with to change the version of OpenCV, all you need to do is build OpenCV and specify the location by OPENCV_DIR
- just build the OpenCV and specify the location by OPENCV_DIR !


Have a nice and "universal" OpenCV life !




1. Get rid of hard coding
