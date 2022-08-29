# Details on the ML model:

## Basic idea:

Input is images, output is a range of grain size classes (D2 to D98, in mm)

## Model Architecture:

Currently MobileNet V2 using Imagenet Weights with a new classifier head (Dense layers with dropouts)

## Data used to build the model:

- ~600 samples from the USACE FRF in Duck NC that were previously analyzed with a Camsizer. Images were taken in a lab setting by pouring sampels out onto a flat surface.

- ~120 samples from various beaches around NC, USA. pictures are in situ sediment and grain size analysis was done via sieving. 

Here are some basic ridge plots showing data distribution:

