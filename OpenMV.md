"The OpenMV project is about creating low-cost, extensible, Python powered, machine vision modules and aims at becoming the "Arduino of Machine Vision" " -- [OpenMV Homepage](https://openmv.io/)



## Federated Learning Applications

We are interested in this device because it is a System-on-Chip all-in-one device capable of quickly servicing a variety of CV applications.

It runs on an ARM Cortex M7, and is capable of handling image capture and processing on-device. It is extremely low power, and yet still powerful enough to run useful machine learning models, making it an ideal edge device candidate.

For Federated Learning, this means that the device can perform inference without having to ever share captured data samples, or even needing to reveal the ML model details. This allows for elevated data privacy, and means that other devices need not understand ML details, and can simply use the shared results.

Here is an example of the Camera performing Eye Tracking:

![eyetracking](https://github.com/lucastliu/fedml/blob/main/media/eye_tracking.gif)

## Cam H7 Plus

![camh7plus](https://cdn.shopify.com/s/files/1/0803/9211/products/new-cam-v5-angle-web_grande.jpg?v=1575152802)

The [Cam H7 Plus](https://openmv.io/collections/cams/products/openmv-cam-h7-plus) is their latest platform. Notably, it is pre-configured to be compatible with a subset of tflite models. See [tf reference](https://docs.openmv.io/library/omv.tf.html). It does **not support on-device training**.

![pinout](https://cdn.shopify.com/s/files/1/0803/9211/files/cam-v5-pinout_296b9ad8-e9c7-435d-aa61-674be04c8294.png?v=1591573990)

The camera comes with a variety of pins, though it is perhaps easiest to get started by simply using the USB interface for both power and data.

Please see their [product page](https://openmv.io/collections/cams/products/openmv-cam-h7-plus) for full details and specs

## OpenMV IDE

The OpenMV IDE is perhaps the easiest way to get started. It comes with a lot of support and information for starting with their products, including example scripts, a serial monitor, and an integrated camera preview.

![openmvide](https://cdn.shopify.com/s/files/1/0803/9211/files/openmv-ide.gif?v=1480470511)

First, [Download the IDE](https://openmv.io/pages/download) onto your host device.

Second, simply connect your Cam H7 via USB to your host device, launch the IDE, and get started!

## Test Results

A set of tests was run on various MNIST inference models at varying resolutions. The FPS (including inference time) was noted. These test results can be found [here](https://github.com/lucastliu/fedml/blob/main/h7_cam_results.xlsx)

High-Level Conclusions:

* The Cam H7 Plus is much more capable than the older Cam H7
* Running in production is much faster than running through the IDE (which introduces significant slowdown)
* To a certain point, reducing the resolution will improve framerate
* Of course, heavier models will take longer to compute inference for, thus lowering FPS
