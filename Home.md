Welcome to the TensorRT_TX2_20FPS wiki!

# NVIDIA JETSON TX2 Specs
CPU: 4-core ARM Cortex-A57 + 2-core Denver 2    
GPU: 256-core NVIDIA Pascal    
Memory Bandwidth: 59.7 GB/s  
GPU Throughput: >1 TFLOP/sec for single-precition(FP16)  
Power rating: 7.5w(typical)/15w(maximum)  

# Result
FasterRCNN has been tested on TX2, using video file as input; the result is around 10 fps, which is below the expectation of 20 fps. (by Dec 23, 2017)

# Overall description of the approach
## Handling video file input
* In Jetson TX2 onboard sample code, sampleFasterRCNN, the example code uses some local ppm file as input, and do inference via FasterRCNN algo in batch mode; 

* while we intend to feed video file as input, therefore some pre-processing has to be done for this purpose; NVDIDIA recommends gstreamer 1.0 for all the pre- and post- image processing as pipeline.

## Gstreamer V.S. OpenCV
* gstreamer has been tried, modified upon the "gstcamera" code, but it turns out the gstreamer callback functions does not working properly; therefore OpenCV is seek as alternative.

* for OpenCV deployment on TX2, we need uninstall the closed-sourced cv-for-tegra version which NVIDIA has provided, and self install the open-sourced opencv 3.x version;  

# Some tricks/issues met during the development
## Color format
* in sampleFasterRCNN code, ppm file format is like below as storage,
RGB RGB RGB
RGB RGB RGB
the above is a 2x3 RGB format ppm file; 
while the input data that FasterRCNN engine requires is a 1-D array in such format,
BBBBBBGGGGGGRRRRRR

* Since we use OpenCV for frame capture, the image cpatured via OpenCV will has this format,
BGR BGR BGR
BGR BGR BGR
and we then need convert it to the same 1-D array in BGR format, which is 
BBBBBBGGGGGGRRRRRR

## Data for pixel value extraction
* When doing the above OpenCV BGR Mat -> 1-D BGR array conversion, 
Vec3f does not work but Vec3b works proerly when used in iterator to cast pixel value from Mat structure.
The reason for this is still unknown.

