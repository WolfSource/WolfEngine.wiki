Before start building Wolf.Engine, you need following prerequisites.

* A computer with at least one graphics card which supports shader model 5.0 
  * Following graphics API(s) are supported
    * Vulkan 1.0
    * DirectX 11.x\12
    * Metal
  * Following operating systems are supported
    * Microsoft Windows 8.1\10
    * Ubuntu 14.04\16.04 LTS
    * Apple OS X EL Capitan or later version

* IDE
  * On Windows, You need to use Microsoft Visual Studio 2015 or later version, [get it from here](https://www.visualstudio.com/downloads/), please note that Wolf build with vc14 (visual c++ 2015), so if you download Visual Studio 2017, make sure include "visual c++ 2015 update 3 package" on Visual Studio setup. For Universal Windows build, you need to include latest Windows SDK and C++ for Universal Windows on Visual Studio setup. If you want to build Wolf for android, you need to download Nvidia Tegra Nsight for Visual Studio, [get it from here](https://developer.nvidia.com/nvidia-nsight-tegra).

  * On Linux, A best choice is NetBeans, [get it from here](https://netbeans.org/downloads/), select that one which includes C/C++, however you can build Wolf with your preferred IDE.  

  * On Mac, You need to use XCode, [get it from here](https://developer.apple.com/xcode/), then you can build Wolf for OSX and iOS platforms.
 