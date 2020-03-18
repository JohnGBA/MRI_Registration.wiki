# MRI_Registration

## Automatic Registration Methods for MRI images of small animals


## Context
In order to propose an accurate diagnosis during the longitudinal monitoring of the same region in magnetic resonance imaging, it is important that the same acquisition volumes over time are the same to allow a follow-up study.
To carry out an MRI acquisition of the brain, the operator must first define the region of interest to be visualized as well as the orientation of the cutting planes. To do this, it first performs low-resolution acquisitions through fast MRI sessions. This step is done manually. However, because of inter- and intra-operator variability, differences in positioning and orientation occur from one week to the next, making the diagnosis delicate or false.
Based on the low-resolution localizer images, the operator schedules a complete and detailed scan of the brain. This complete acquisition takes much longer. Therefore, it is essential that the positioning made with the location images is correct in order to obtain comparable acquisitions for longitudinal monitoring, and not having to relaunch an exam again.

## Objectives
The goal of the project is to establish a proof of feasibility regarding determining the acquisition plans in MRI images of a rat's brain, using Python language. 
By the time this project was done, there was no method to determine the acquisition plans for small animals, only for humans. The reason is that small animals have less water in their brains, making the acquisition image less informative and more noisy. 
First, a simpler 2D approach with only affine transformations was studied. If it performs well with small space in disk required, a 3D volume image would be used.

In this code, Random forest is used, but other ML methods can be used such as KNN.

## Illustration of the problem

The small animal is placed in the MRI machine at week 0.
![image](https://user-images.githubusercontent.com/44913276/76925826-82bec400-68b9-11ea-8ebe-8dd26862684a.png)<!-- .element height="50%" width="50%" -->


He is put back on the machine at week X to do another follow-up exam.
![image](https://user-images.githubusercontent.com/44913276/76925847-92d6a380-68b9-11ea-8240-81a9703b8020.png)<!-- .element height="50%" width="50%" -->


The acquisition volume would be wrong. To have have a compatible volume, the rotation and translation of the small animal inside the machine with relation to the former exam has to be fed to the machine so it can correct itself. 
![image](https://user-images.githubusercontent.com/44913276/76925869-9d913880-68b9-11ea-8e53-5a9255078c48.png)<!-- .element height="50%" width="50%" -->

