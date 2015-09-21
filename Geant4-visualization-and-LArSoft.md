# Introduction

**Goal.** The goal of this very small project is to demonstrate Paraview 3D visualization of LAr TPC data. Such a demonstration will begin to answer a few basic questions concerning Paraview:

**Why Paraview?** This section needs to be filled in later.

* How easy is it to use this visualization tool for a LAr TPC, showing both detector geometry and 3D data?
* Can the tool be used to create visually interesting displays of 3D data collected from a TPC?
* Is the ability to create movies containing reconstructed tracks useful in any way for explaining the experiment and technology?

**Background.** Adam Lyon has been acquiring knowledge of Paraview data display controls and data import features in the context of g-2.  He is able to visualize the detector geometry (available from the Geant4 simulation and from CAD drawings) as well as the Geant4 track information and magnetic field information.  LArSoft provides the common framework for representing LAr TPC geometry and data.  Adam's procedure for geometry uses the "HepRepXML" visiualization driver from Geant4.

**Plan.** Since LArIAT is a TPC that is currently acquiring data that uses the LArSoft toolkit, they seem like an ideal candidate for this demonstration.  They have 3D reconstruction data products available.  There are two parts to this problem: geometry and data extraction.  The TPC geometry can be extracted using the Geant4 "HepRepXML" driver. The data can be extracted from art / LArSoft into CSV tuple files that can be used directly by Paraview.  This includes SpacePoints (only 3D position information), Tracks (include 3D points on the track and energies), Hits (include timing and channel information), and raw::Digit (waveforms). 

# Data extraction

# Geometry extraction

