
ParaView discussion with MicroBooNE.

# What should be displayed?

(1) Want display based on waveform data and intersections between wire planes (3D).  
The noise reduction and signal shaping is important.

(2) Want geometry, but as a rendered image with lighting (looks nice).
Not sure if all the frame geometry is in Geant4.
Need to export the uBooNE G4 geometry, which requires the match.

(3) Want reconstructed products in 3D.  Reconstructed tracks in 3D.  (and hits and such)

(4) Loading of state (a pipeline) with a certain configuration is important.  
Need to have good defaults. 
Need a default pipeline.  
Perhaps shut off extra tool bars and such.

1. reconstructed product display (tracks, hits, space-points, ID, showers, flash / optical)
2. geometry dump from Geant4
3. waveform display (with noise / without noise / with signal shaping - no algorithm work)
4. 3D objects based on intersections of the three planes. 
5. professor-friendly defaults and GUI experience in Paraview. Must be fast to manipulate the objects.

Tying everything to the to the framework is very desirable.
Source of events that are approved - important to be able to extract this.
Calculating intersections in 3D space is interesting. 
Installation instruction needed.
A VTK product is needed up on scisoft.  A few other products might be good.

Deadlines - need to determine, they are okay for now with what they have.  Can set a schedule independent of bigger uBooNE goals.  Tia will talk to Sam about goals, deadlines, and schedule.
Would be good to have a simple thing going as a “professor friendly” tool.  Grab a file from SAM, load on machine and play with events (goal).   

more complete task list

by Christmas goal - have user be able to do the following activities

1. install Paraview on labtop
2. download and install a default Paraview config/startup file, along with a set of activity state file (the visualization pipelines for what we want to display)
3. go to a place where the SAM datesets and files can be accessed, find the right one.
