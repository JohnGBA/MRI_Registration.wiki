# MRI_Registration

## Automatic Registration Methods for MRI images of small animals


## Context
In order to propose an accurate diagnosis during the longitudinal monitoring of the same region in magnetic resonance imaging, it is important that the same acquisition volumes over time are the same to allow a follow-up study.\
To carry out an MRI acquisition of the brain, the operator must first define the region of interest to be visualized as well as the orientation of the cutting planes. To do this, it first performs low-resolution acquisitions through fast MRI sessions. This step is done manually. However, because of inter- and intra-operator variability, differences in positioning and orientation occur from one week to the next, making the diagnosis delicate or false.\
Based on the low-resolution localizer images, the operator schedules a complete and detailed scan of the brain. This complete acquisition takes much longer. Therefore, it is essential that the positioning made with the location images is correct in order to obtain comparable acquisitions for longitudinal monitoring, and not having to relaunch an exam again.

## Objectives
The goal of the project is to establish a proof of feasibility of an automatic determination of the acquisition plans in cerebral MRI of the small animal under Python\
By the time this project was done, there was no method to determine the acquisition plans for small animals, only for humans. The reason is that small animals have less water in their brains, making the acquisition image less informative and more noisy. 


## Illustration of the problem

The small animal is placed in the MRI machine at week 0.



<p align="center">
<img src="https://user-images.githubusercontent.com/44913276/76929683-90794700-68c3-11ea-9f9b-ea3b4eeab463.png" width="33%" height="33%">
</p>

<p align="center">
<img src="https://user-images.githubusercontent.com/44913276/76925826-82bec400-68b9-11ea-8ebe-8dd26862684a.png" width="33%" height="33%">
</p>

He is put back on the machine at week X to do another follow-up exam.
<p align="center">
<img src="https://user-images.githubusercontent.com/44913276/76925847-92d6a380-68b9-11ea-8240-81a9703b8020.png" width="33%" height="33%">
</p>

The acquisition volume would be wrong. To have have a compatible volume, the rotation and translation of the small animal inside the machine with relation to the former exam has to be fed to the machine so it can correct itself.
<p align="center">
<img src="https://user-images.githubusercontent.com/44913276/76925869-9d913880-68b9-11ea-8e53-5a9255078c48.png" width="33%" height="33%">
</p> 

To obtain an MRI image at week x of the same volume as at week x-1, we
first launch the rapid acquisition of a low resolution image composed of each
of the three plans of the volume. This image will be called the ‘localizer’. We will readjust this last
with the 3D volume (in blue on the right on the diagram) previously acquired, which will
give the translation and rotation factors (according to x, y and theta) to enter into the software
MRI positioning. So, by launching the acquisition of the full volume at high resolution,
which will take some time, we are sure to obtain the correct positioning of the volume
wish.
<p align="center">
<img src="https://user-images.githubusercontent.com/44913276/76927445-b69be880-68bd-11ea-991d-7a6ed0332111.png" width="100%" height="100%">
</p>

This matching between the MRI images requires a dataset.\
There are two ways this dataset is created. One is generate it using the previously volume acquired (method called intra-patient).This is method is not ideal as it requires a dataset generation and training of a model for each studied animal. 
The other is using an atlas image. It is an image created from the average of many other images of a brain.
The dataset and model using the atlas is created only once, and all registrations will comply to the positioning relative to the atlas.\


The dataset creation is as follows: from each slice in the volume, the intensity values of the mid row and mid column are extracted and stored in a matrix. This matrix is later on fed to a regression model.

<p align="center">
<img src="https://user-images.githubusercontent.com/44913276/76929134-2a3ff480-68c2-11ea-9b2e-ddfb97315c3f.png" width="100%" height="100%">
</p>



