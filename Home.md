# Overview 

The Wolf Engine is a comprehensive set of C++ open source libraries, these are the same libraries that the [WolfSource](http://WolfSource.io) is using to develop products. With the Wolf.Engine, anyone can create application that achieve the very best performance of GPU(s) and change Wolf’s current features or add entirely new features. 

### Include Files 
The project provides the header files which interface with Wolf.Engine. These header files are located in the "**engine/src/ directory**" of branch, also you can find them in [releases](https://github.com/PooyaEimandar/Wolf.Engine/releases). Wolf header files normally start with the **w_** prefix. These headers will be described in more details in "**Namespaces List section**". 

### Libraries 
The Wolf is packaged as a set of libraries that correspond to the different functional areas of Wolf. These libraries are the following: 
* wolf.system: contains fundamental classes.
* wolf.render: contains classes for performing rendering functions and drawing GUI controls. These classes operate based on target OS, for example DirectX API used on Microsoft's platforms, Khronos Vulkan used on Linux/Android and Apple Metal used on Apple's platforms. 
* wolf.ffmpeg: contains classes for record, convert and stream audio and video.
* wolf.content_pipeline: contains classes for building Wolf's assets from 3D standard formats such as Khronos Collada
* wolf.plugins: contains Wolf plugins for other 3D software such as Autodesk® Maya®.
* blackmagic.decklink: contains classes which are interface of [BlackMagic Decklink cards](https://www.blackmagicdesign.com/products/decklink) which is used for capture, playback and broadcasts.

# Table Of Contents
 You can find topics in the sidebar on the right which will familiarize you with the basic workflow for creating your own projects with Wolf.
