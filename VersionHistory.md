### VersionHistory

## Log of Wolf Engine's changes

The following mark used for showing status of each change in version of Wolf Engine.
* New feature will be shown with **`NF`** mark
* Bug Fixed will be shown with **`BF`** mark
* Performance Improved will be shown with **`PI`** mark

## **v.0.2.0.0**
* **`NF`** lightweight GUI framework added for DirectX 11.X.(includes label, button (with icon), radio_button, check_box, scroll_bar, combo_box, slider, list_box(with icon) and image
* **`NF`** Integrated with Intel TBB build tbb44_20160526oss
* **`NF`** Blend states have been added
* **`NF`** function `w_time_span::from_string` has been added
* **`NF`** Integrated with ffmpeg-build git-78baa45 (2016-04-28)
* **`NF`** Integrated with Python 3.5.1. Now you can execute python files directly using `wolf::system::w_python` class. Please note that Python 3.5.1 x64 must be installed on your target machine
* **`NF`** Load basic geometries from collada files
* **`NF`** Async/Sync send and received for TCP client implemented
* **`NF`** Graphics diagnostic debugging implemented. Also Wolf prevents from debugging the release application.
* **`PI`** Used `localtime_s` instead of deprectaed `localtime` in w_io.h.
* **`PI`** Updated to Blackmagic DeckLink SDK 10.6.4
* **`PI`** Improved performance of buffers & textures by using C++AMP

## **v.0.1.0.0**
* **`NF`** Added game class for wolf
* **`NF`** Wolf.ffmpeg added, you can handle video and audio with this library
* **`NF`** Shapes (ellipse, line, simple rounded rectangle and geometry) have been added to `Wolf::Graphics::Direct2D::Shapes` namespace
* **`NF`** DirectX 11.X renderer framework implemented under wolf::graphics namespace