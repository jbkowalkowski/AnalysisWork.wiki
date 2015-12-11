# Prototype workflow

This is existing code in this repository that demonstrates the display of raw digits. This code includes

* an art analyzer module that can pull reco tracks, hits, spacepoints, rawdigits, and a few other things out of an event and write them into CSV files
* a set of conversion utilities that can read the CSV files and convert them directly into VTK objects that can be directly read and used by ParaView.
* a few FHiCL files to run the module 
* a simple utility for building all the code

This code has been demonstrated to build and work directly out of this repository. 
I have the VTK package installed on the uboonegpvm machines in my area.  We need UPS packages for VTK and ParaView Catalyst to simplify this.

I will be adding instruction for cloning, setting up, building, and running the code in this repository.

The goal is to demonstrate the displaying of three things:

* rawdigits
* crude 3D estimate of physics signal using rawdigit information
* reconstruction objects: tracks (points on the trajectory)

# Detailed tasks

Needs to be completed.

