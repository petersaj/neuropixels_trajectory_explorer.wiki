## New Scale MPM manipulators

### Installation and setup for Neuropixels Trajectory Explorer-MPM connection
* Download and set up the Neuropixels Trajectory Explorer from the [installation guide](https://github.com/petersaj/neuropixels_trajectory_explorer/wiki/Installation)
* Download New Scale's [Pathfinder software](https://newscaletech.com/download-mpm-cad-files-software-user-guides/#pathway) as zipped folder(requires creating login)
* Extract Pathfinder zipped folder
* Install Pathfinder (in zipped folder\NStInstaller.exe)
* Install .NET 6 (in zipped folder\Examples\NstMpmClientDemo\windowsdesktop-runtime-6.0.8-win-x64.exe)
* Open Matlab, run `dotnetenv('core')` and restart Matlab (this updates .NET environment installed above in Matlab)
* Open Pathfinder by right clicking icon and selecting `run as administrator`
* Connect to manipulator with the "connect" button (can be simulation or real)
* Turn on Pathfinder HTTP client: In `Coordinate Sys.` box click `...` button > select `Http Server tab` > check `Enable Http Server` at bottom

### Connecting Neuropixels Trajectory Explorer-MPM
* Open Pathfinder, connect a manipulator (real or simulated), 
* Open Neuropixels Trajectory Explorer, select `Manipulator` > `New Scale MPM`
* In popup box, choose IP address of computer with Pathfinder and port (usually just hit `OK` to defaults: IP address is `localhost` if running Pathfinder and NTE on the same computer, the Port is `8080` by default and set in the Http server section of Pathfinder)
* The NTE probes and position should now mirror Pathfinder and real-world manipulator

### Using the Neuropixels Trajectory Explorer-MPM connection
* Ensure angles in Pathfinder match those on real-world setup (elevation, polar, rotation if using multi-shank probe)
* Hover probe tip over bregma and press `Set bregma` in Pathfinder
* Optional: similarly set lambda in Pathfinder (this re-scales the atlas or otherwise assumes average bregma-lambda = 4.1mm)
* Move probe until it is along desired trajectory
* Lower probe along probe-axis until it is just touching the brain surface at the desired insertion point
* Click `Probe at brain surface` button in the Neuropixels Trajectory Explorer (corrects DV offset e.g. for variable skull thickness) illustrated here:
<img src="https://github.com/petersaj/neuropixels_trajectory_explorer/blob/main/wiki/newscale_buttons.png" width="30%">

* Insert probe
* Optional: after probe is inserted, save estimated trajectory in the Neuropixels Trajectory Explorer with `Save/Load` > `Save probe positions`

