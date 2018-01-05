Before start building Wolf.Engine, you need following prerequisites.

* ### A computer with at least one graphics card which supports shader model 5.0 
  * Following graphics API(s) are supported
    * Vulkan 1.0
    * DirectX 11.x\12
    * Metal
  * Following operating systems are supported
    * Microsoft Windows 8.1\10
    * Ubuntu 14.04\16.04 LTS
    * Apple OS X EL Capitan or later version

* ### IDE
  * On **Windows**, You need to use [**Microsoft Visual Studio 2015 or later version**](https://www.visualstudio.com/downloads/).
    * The following image shows Visual Studio Setup, first select **Desktop development with C++**, please note that Wolf build with vc14 (visual c++ 2015), so make sure include **Visual C++ 2015 update 3 package** from right menu. If you want to build Wolf for Universal Windows Platform, include **Universal Windows Platform development**.
      * ![Visual Studio Setup](https://www.visualstudio.com/wp-content/uploads/2017/02/Swimlane-4-Willow-Installer-Default-Size.png)
    * If you want to build Wolf for android, you need to download [**Nvidia Tegra Nsight for Visual Studio**](https://developer.nvidia.com/nvidia-nsight-tegra).

  * On **Linux**, my best choice for debugging is [**NetBeans**](https://netbeans.org/downloads/), make sure select C/C++ Netbeans tool, however you can build Wolf with make file or your preferred IDE.  
    * After you download netbeans-X.Y-cpp-linux-x64.sh (X and Y are major and minor version of netbeans, e.g. at the time of writing this Wiki, I used netbeans-8.2-cpp-linux-x64.sh and x64 means my ubuntu OS type is 64-bit), then do the following steps:

      * `cd "~/path-to-the-directory-of-downloaded-file"`
      * `sudo chmod +x ./netbeans-8.2-cpp-linux-x64.sh`
      * You might need to enter your password 
      * run install with following command `./netbeans-8.2-cpp-linux-x64.sh`
      * After installing completed, Open the netbeans.conf file located in the `netbeans/etc` directory in a text editor and make sure the value of `netbeans_jdkhome` is as following `netbeans_jdkhome="/{path-to-the-netbeans}/netbeans-8.2/bin/jre"`

  * On **Mac**, You need to use [**XCode**](https://developer.apple.com/xcode/), then you can build Wolf for OSX and iOS platforms using Wolf's project files.  

* ### 7zip
  * Because all dependencies of Wolf compressed with 7z format, you have to setup 7zip.
    * For Windows, you can download 7-Zip from [Official site](http://www.7-zip.org/download.html)
    * For XCode, I recommended [Keka, the macOS file archiver](http://www.kekaosx.com/en/)
    * For Linux, execute following commands:
      * `sudo apt-get update`
      * `sudo apt-get install p7zip-full`
 