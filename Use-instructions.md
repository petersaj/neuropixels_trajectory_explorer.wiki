A video demo of usage (from the [UCL Neuropixels 2021 course](https://www.ucl.ac.uk/neuropixels/training/2021-neuropixels-course) on a slightly older version) is here: https://www.youtube.com/watch?v=ZtiX0iunUTM

### Overview of interface
![image](https://github.com/petersaj/neuropixels_trajectory_explorer/blob/main/wiki/overview.PNG)

#### Controls
Moving the probe: arrow keys
Insert/retract the probe: alt + arrow keys
Move probe tip independent from top (changes probe angle): shift + arrow keys
Select probe (if more than one): click on probe, selected is blue

Menu descriptions:
- **Probe controls**
  - Display controls: pop up box with probe controls
  - Set entry: move probe to specific entry coordinates
  - Set endpoint: move probe to specific endpoint coordinates (NOTE: this uses the roughly approximated bregma DV position)
  - Add probe: add a new probe
  - Remove probe: remove selected probe (unless only 1 probe)
- **Probe controls**
  - Set bregma-lambda distance: set to rescale brain (relative to standard average 4.1 mm)
- **3D areas**
  - List areas: choose from list all areas in the CCF
  - Search areas: search CCF areas (e.g. search for "CA1" to find what the CCF calls "Field CA1")
  - Hierarchy areas: pick CCF area by regional hierarchy
  - Remove areas: select previously drawn 3D areas to remove 
- **Display**
  - Region names: display full or abbreviated region names under "probe areas" plot
  - Slice: brain slice between anatomy (greyscale), CCF regions (with CCF-assigned colors), or off
  - Brain outline: brain outline visibility
  - Probe: probe visibility
  - 3D areas: 3D areas visibility
  - Dark mode: white or black background
- **Manipulator**
  - New Scale MPM: sync with New Scale MPM manipulator
  - Scientifica Patchstar: sync with Scientifica Patchstar manipulator

#### Atlas
The atlas can be rotated by clicking and dragging (the slice updates when the mouse is released). The probe can be moved with the arrow keys (+SHIFT: rotation, +ALT: depth).

#### Probe areas
These are the regions that the probe (blue line) is passing through

### Practical use of Neuropixels coordinates for experiments
The coordinates of the probe are displayed above the atlas relative to **bregma (anterior/posterior and medial/lateral)** and the **brain surface (depth, axis along the probe)**

![image](https://github.com/petersaj/neuropixels_trajectory_explorer/blob/main/wiki/positions.png)

The angles of the manipulator are displayed as the **azimuth (polar) relative to the line from tail to nose, where 0 degrees means the probe is coming straight from behind the mouse**, and to the **elevation (pitch) relative to the horizontal, where 90 degrees means the probe is going straight downward**.

![image](https://github.com/petersaj/neuropixels_trajectory_explorer/blob/main/wiki/angles.png)

During the experiment:
- Position the manipulator angles in azimuth/polar and elevation/pitch
- Position the probe tip over bregma and zero the AP/ML coordinates
- Move the probe tip until it's lightly touching the brain at the desired AP/ML coordinates
- Zero the depth coordinate (along the probe-axis), then descend until the desired depth is reached

## Manipulator interfacing
### New Scale Manipulators
Interfacing with New Scale MPM requires the "Pathfinder" software running the HTTP server (see documentation from New Scale). This is functional both in simulation mode and with physical manipulators.

To connect with Pathfinder, click Manipulator > New Scale MPM. This requires the New Scale client access DLL (NstMpmClientAccess.dll), and the user will have to give the location of that file the first time this connection is made.

In the dialog box that appears, enter the IP address and port for the Pathfinder HTTP server. If the same computer, IP is localhost, and the default port is 8080 (find this on Pathfinder by: Coordinate Sys > ... > Http server > Port)

Once connected, the probe positions in the trajectory explorer will synchronize with Pathfinder, and the text will turn from red to black when completed.

A new "Probe at brain surface" button will appear at the bottom of the "Probe areas" plot, used to set a DV offset to the probe:
![image](https://github.com/petersaj/neuropixels_trajectory_explorer/blob/main/wiki/newscale_buttons.png)

How to use this button: when the probe is touching the brain, press this button to zero the DV coordinate at the brain surface. This calibrates the Pathfinder coordinate relative to skull thickness, since otherwise the uncalibrated coordinates may have the probe over or under the brain when it is actually on the surface.

**Note on scaling:** based on the bregma-lambda distance in Pathfinder, the atlas automatically scales to the size of the individual mouse assuming an template average distance of 4.1mm 

Typical workflow: 
- Open Pathfinder (ensuring HTTP server is runnning) and Neuropixels Trajectory Explorer
- Connect Neuropixels Trajectory Explorer to Pathfinder (Manipulator > New Scale MPM)
- In Pathfinder: calibrate bregma then lambda with probe A, calibrate bregma on all other probes
- For each probe
  - Move to desired AP/ML position, adjust if necessary based on displayed trajectory to target region
  - Lower in DV until just touching brain 
  - Press "Probe at brain surface" button to set DV offset
  - Move probe into brain along the Z (direction of probe) axis, then insert to desired depth