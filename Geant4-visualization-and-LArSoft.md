# Introduction

**Goal.** The goal of this very small project is to demonstrate Paraview 3D visualization of LAr TPC data. Such a demonstration will begin to answer a few basic questions concerning Paraview:

**Why Paraview?** This section needs to be filled in later.

* How easy is it to use this visualization tool for a LAr TPC, showing both detector geometry and 3D data?
* Can the tool be used to create visually interesting displays of 3D data collected from a TPC?
* Is the ability to create movies containing reconstructed tracks useful in any way for explaining the experiment and technology?

**Background.** Adam Lyon has been acquiring knowledge of Paraview data display controls and data import features in the context of g-2.  He is able to visualize the detector geometry (available from the Geant4 simulation and from CAD drawings) as well as the Geant4 track information and magnetic field information.  LArSoft provides the common framework for representing LAr TPC geometry and data.  Adam's procedure for geometry uses the "HepRepXML" visiualization driver from Geant4.

**Plan.** Since LArIAT is a TPC that is currently acquiring data that uses the LArSoft toolkit, they seem like an ideal candidate for this demonstration.  They have 3D reconstruction data products available.  There are two parts to this problem: geometry and data extraction.  The TPC geometry can be extracted using the Geant4 "HepRepXML" driver. The data can be extracted from art / LArSoft into CSV tuple files that can be used directly by Paraview.  This includes SpacePoints (only 3D position information), Tracks (include 3D points on the track and energies), Hits (include timing and channel information), and raw::Digit (waveforms). 

Setting up the LArIAT software environment was fairly straightforward following the instructions available on their web site.

# Data extraction

It was easy to obtain a reconstructed data file and run the art "product dumper" on it.  Each file currently contains one event, or spill.  I was interested in data products from three different algorithms, labeled as _pmtrack_, _cctrack_, and _costrack_.  I added a new analyzer into my LArIAT development sandbox capable of doing the data extraction.  The Track collections and Spacepoint collections are available as first-class products in the event.  The Hits can be located using the Track collections and the available _art_ Assns objects (association objects).  The code for the analyzer is available in this repository as `ParaviewExtract_module.cc`.  The module produces one CSV data file per data product (Tracks, Spacepoints, Points-on-track, Hits, and Digits).

# Geometry extraction

Here are the product versions I was using

* nutools           v1_14_02        -f Linux64bit+2.6-2.12  -q e7:prof
* larsoft           v04_23_00       -f Linux64bit+2.6-2.12  -q e7:prof
* larsim            v04_10_00       -f Linux64bit+2.6-2.12  -q e7:prof
* lariatsoft v01_09_00 -q e7:prof

## Geant4 visualization and macro file updates

I attempted to activate the HepRepXML visualization driver and write out the volume descriptions.  The larsim G4 macros file is located at `larsim/v04_09_03/G4/LArG4.mac`.  It is straightforward to override the default macro file using the FCL file using `physics.producers.largeant.GeantCommandFile: "jbkLArG4.mac"`. The commands that are needed to write out the geometry description are listed below.  Keep in mind that LArSoft / LArIAT uses parallel worlds in Geant4.

    /vis/open HepRepXML
    /vis/heprep/appendGeometry false
    /vis/drawVolume worlds
    /vis/viewer/flush

Adding Geant4 visualization commands to the macro file in LArSoft has no effect.  The comments in the macro file indicate that this might be the case, but point toward a solution that does not exist (checking LArG4.XML configuration).  Larsim does not initialize the Geant4 visualization system.  After some investigation, I found that Geant4 initialization is driven by `LArG4_module.cc` (an _art_ module).  This module uses functions within _nutools_ `G4Helper.cxx` to aid in Geant4 initialization and event loop management.  This aid included the calls to process the G4 macro files.

I naively tried to activate the visualization within the LArG4 module using `G4VisExecutive` after the sequence of calls to G4Helper.  No positioning of the `G4VisExecutive` within `LArG4` would permit the correct initialization of the visualization systems. Placing it late in the sequence of calls to `G4Helper` yields "No such visualization system" messages because the `G4VisExecutive` is not configured before the macro file is processed.  Calls late in the sequence yield "illegal state" messages because not enough of the geometry and G4 initialization is in place for visualization drivers to work when the macro file is processed.

The temporary solution was achieved by modifying _nutools_ to change the initialization order of G4.  Understand that I was not able to build _nutools_ under MRB.  I was able to build it with no problem in a stand-alone sandbox using the instructions available on the _nutools_ redmine project wiki.  This was inconvenient given that I had to do a local product install and have that local install picked up by the LArSim and LARiAT development area builds. The process of building multiple products like this did work.  The trick I did to make this work was to move the macro file processing and `G4VisExecutive` late in in the initilization sequence.

    void G4Helper::SetUserAction() {
    ... [lots of code] ...
    // [original code at the end of the function]
    /// Tell Geant4 to initialize the run manager.  We're ready to
    /// simulate events in the detector.
    fRunManager->Initialize();

    // [my newly added / moved code]
    // vm_ is a static variable at the top of the file !!
    if(!vm_) vm_ = new G4VisExecutive();
    vm_->Initialize();

    // [this code was from early in the initialization sequence to here]
    // Tell the manager to execute the contents of the Geant4 macro file.
    if ( ! fG4MacroPath.empty() ) {
      G4String command = "/control/execute " + G4String(fG4MacroPath);
      fUIManager->ApplyCommand(command);
    }

    // [back to original code]
    return;
    }

The initialization sequence that allows visualization to work was derived from artG4 (Hans Wenzel's code).  The general flow of initialization should be:

* construct detector
* initialize physics
* run manager initialization
* initialize visualization
* apply macro file commands

Here is part of the original sequence from `G4Helper`.  Note that the macro file commands are applied before initialization of the run manager.

    // Tell the manager to execute the contents of the Geant4 macro file.
    if ( ! fG4MacroPath.empty() ) {
      G4String command = "/control/execute " + G4String(fG4MacroPath);
      fUIManager->ApplyCommand(command);
    }
 
    /// Tell Geant4 to initialize the run manager.  We're ready to
    /// simulate events in the detector.
    fRunManager->Initialize();
    return;

Part of the problem is that there is no valid place that visualization can be initialized in the larsoft larsim `LArG4` module.  This module uses `G4Helper` member functions. The application of the macro file and run manager initialization is implicit the these calls.  It happens within `SetUserAction`.  The initialization sequence and between _LArSoft_ and _nutools_ ought to be reviewed.

## Volume drawing trouble

With the revised _nutools_ initialization sequence, the visualization commands started functioning. The `drawVolume worlds` command that is required for drawing parallel world volumes failed.  It crashed the program.  After much investigation, I found that the parallel readout geometry worked just fine, but the main detector geometry did not.  After additional work, I was able to find several volumes that caused crashes with the program. Here are the commands that actually worked.

    /vis/drawVolume LArVoxelReadoutGeometry # one of the three parallel worlds (full)
    /vis/drawVolume volTPC_PV # a piece of the detector parallel world

Here are a list of volumes that directly cause the visualization drivers to crash the program.

* volOuterSteelTube_PV - "volOuterSteelTube_PV":0 / "volOuterSteelTube" / "OuterSteelTube"(G4UnionSolid)
* volInnerSteelTube_PV - "volInnerSteelTube_PV":0 / "volInnerSteelTube" / "InnerSteelTube"(G4UnionSolid)
* volArgonTubeMinusTPC_PV - "volArgonTubeMinusTPC_PV":0 / "volArgonTubeMinusTPC" / "ArgonTubeMinusTPC"(G4SubtractionSolid)

The read-out geometry creates a grid of 3um volumes (Voxels in LArSoft terms).  With this spacing the LArIAT TPC volume, the drawVolume command was taking greater than 2 hours to generate the HepRepXML detector description file (it mainly crashed after this duration of time).  I was able to module the spacing to be 10cm to bring the geometry dump time down to a few seconds.  Here is the FCL fragment that does this modification.

    services.user.LArVoxelCalculator.VoxelSizeX:       10   #    0.03
    services.user.LArVoxelCalculator.VoxelSizeY:       10   #    0.03
    services.user.LArVoxelCalculator.VoxelSizeZ:       10   #    0.03

I talked with the SCD simulation group about this grid spacing since there is, at the time of this write-up, an ongoing profiling task of looking at the LArSoft G4 configuration.

# Conclusion

After the above corrections were applied, we were able to successfully render the TPC detector geometry and the read-out geometry using Paraview.  We were able to overlay all the tracks on top of that geometry.

Development on the GPVMs is slow (the number of cores and organization of the disk space contributes to this).  Combining new version of _nutools_ into the product is not as smooth as it could be.  

There are volumes in the LArIAT detector geometry that cause G4 visualization drivers to crash.  These volumes are unions and subtractions of other volumes.  This might mean that the volumes are overlapped or have other issues.  The simulation group recommended turning on the volume overlap tools to check them.

The read-out geometry "voxel" sizes are small compared to the wire spaces and the G4 stepping parameter look like they are not tuned.  The simulation group is looking into the read-out volume sizes and stepping parameters to see if improvements can be suggested.  This effort has provided good feedback to the current LArSoft / LARiAT / G4 simulation profiling effort.

The interplay between _nutools_ and _larsoft_ needs to be reviewed, along with the entire initialization sequence.  The visualization drivers ought to be initialized within one of these packages.  The best situation would be to merge the G4 event loop management work of artG4 and g-2 into larsoft and nutools to have one coherent structure for managing G4 in the context of a framework.

At the time of this writing, we already demonstrated the 3D geometry and track display to Brian Rebel from LArIAT, along with Rob Kutschke from mu2e. Both were encouraged by the results.  Rob asked for a demonstration at the next mu2e meeting.  
