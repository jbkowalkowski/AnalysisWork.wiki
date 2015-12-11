# overall visualization goals

The [notes](uBooNE-visualization-goal-notes) from our early meeting with MicroBooNE.
The overall goal is to demonstrate the displaying of three things:

* rawdigits as they are with noise and everything
* rawdigits with signal reshaping (processing the bipolar signal), pedestal subtraction, and dead/live channel tagging or removal
* crude 3D estimate of physics signal using rawdigit information.  This requires the previous rawdigit processing step because the noise needs to be removed.
* reconstruction objects: tracks (points on the trajectory)

# Current prototype visualization workflow

This is existing code in this repository that demonstrates the display of raw digits. This code includes

* an art analyzer module that can pull reco tracks, hits, spacepoints, rawdigits, and a few other things out of an event and write them into CSV files
* a set of conversion utilities that can read the CSV files and convert them directly into VTK objects that can be directly read and used by ParaView.
* a few FHiCL files to run the module 
* a simple utility for building all the code

The workflow is currently this:

* find an art/larsoft output file (must be output of swizzler or reco workflow)
* run 'lar' with the FHiCL configuration to run the extractor module.  This will produce one CSV file per larsoft data product that is extracted from the event.
* run the ConvertWaveform2 utility on the "raw digi" CSV file to convert it to VTK point cloud objects.  This will produce three files, one per U, V, and Y planes.
* transfer the VTK "vtp" files to your laptop where ParaView is installed.  ParaView can directly open these vtp files and manipulate them.

This code has been demonstrated to build and work directly out of this repository. 
I have the VTK package installed on the uboonegpvm machines in my area.  We need UPS packages for VTK and ParaView Catalyst to simplify this.

I will be adding instructions for cloning, setting up, building, and running the code in this repository.

# Detailed tasks

## initial

Exercise and understand the current workflow by building the code, running the utilities, and visualizing an event with ParaView. 

* Understand what the extractor module does (it is fairly simple) and how to configure it. 
* Understand the process of converting the physics information to VTK objects to visualize and the choices made here.
* Understand how to install and open the vtp files in ParaView and do simple manipulations.

## next steps

1. Replace the crude median calculation in the module with service calls. 
2. Merge the VTK conversion utility code for raw digits into the module and get rid of the intermediate CSV files. 
3. Utilize Catalyst to transfer VTK object directly to Paraview

Completion of steps 1-2 represent a milestone.  The VTK object files can be placed in mass storage to be generally accessible by many people (on an experiment). 

### merge details

The merge step can happen in several steps.  The VTK package should be made available in scisoft and UPS before this is completed to simplify integration and operations.  For any of these activities, the only points that should be output are ones that have non-zero cell values (cell being the sample on the wire)

* do the raw digit objects as they are now, using point clouds.
* add attributes for corrected signals with noise removed.  This will likely be a different dataset because the number of points will be greatly reduced.
* add 3D track, hit, and points on trajectories objects. (this will be more precisely specified when we hit this item)

### Catalyst details

The Catalyst package will need to be made available on scisoft and UPS before these tasks begin.
This area needs to be filled out.

## Usability tasks

These tasks can be done in parallel with other groups. 

* Making a default installation that sets of minimal menus and workflow tools.
* Provide example state files from ParaView and a way to work with them.

## Geometry tasks

These tasks can be done in parallel with other groups. Geant4 visualization needs to be activated in LArSoft to make the progress of transferring geometry information from an experiment into ParaView straightforward.  Adam Lyon has a procedure defined for doing this and a set of utilities.  The work that needs to be done is specified in other [pages](Geant4-visualization-and-LArSoft) within this wiki (see the sections on troubles that were encountered).
