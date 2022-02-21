The tool corrects a constant drift in a time-series. When the objects in the images move, drift-correction can be difficult. Here a second channel is provided, in which there are no moving objects, however in order to be able to acquire images fast enough, for the second channel only the images of the first and the last frame are taken. The tool calculates the overall shift with the help of these two images and applies the mean shift to each frame of the input image. 

![driftAndCorrected](https://dev.mri.cnrs.fr/attachments/download/2550/CombinedStacks.gif)
![witness](https://dev.mri.cnrs.fr/attachments/download/2547/drift_witness.png)

The image to the left has a slow drift, which is corrected in the image in the middle. The image to the right, shows a different channel of the same image with the first frame in red and the last frame in green.

You can download a dataset here: [drift_dataset.tif](https://dev.mri.cnrs.fr/attachments/download/2551/drift_dataset.tif).

# Getting started

You need to have the [TurboReg-plugin](http://bigwww.epfl.ch/thevenaz/turboreg/) and the [MultiStackRegistration-plugin](https://github.com/miura/MultiStackRegistration) installed. To install [TurboReg](http://bigwww.epfl.ch/thevenaz/turboreg/), activate the BIG-EPFL update-site and restart FIJI. Download [MultiStackRegistration_-1.46.2.jar](https://github.com/miura/MultiStackRegistration/releases/download/v1.46.2/MultiStackRegistration_-1.46.2.jar) and restart FIJI. Download the macro-toolset and save it into the folder ``macros/toolsets``.

Select the "witness based drift correction" toolset from the >> button of the ImageJ launcher.