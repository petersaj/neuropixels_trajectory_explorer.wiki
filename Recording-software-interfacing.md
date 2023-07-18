### Sending brain area labels to recording software
Areas along the probes in the trajectory explorer can be sent for display to Open Ephys and SpikeGLX.

To connect with either of these programs, select Connect > Recording > OpenEphys/SpikeGLX

![image](https://github.com/petersaj/neuropixels_trajectory_explorer/blob/main/wiki/recording/recording_menu_location.png)

NOTE: SpikeGLX must have the command server enabled, which is turned on in the SpikeGLX console through Options > Command Server Settings

![image](https://github.com/petersaj/neuropixels_trajectory_explorer/blob/main/wiki/recording/spikeglx_server.png)

The recording software will then display the areas from the trajectory explorer whenever they are updated. 

![image](https://github.com/petersaj/neuropixels_trajectory_explorer/blob/main/wiki/recording/recording_area_example.png)

In Open Ephys, this is through the Probe Viewer (yellow box/arrow): 

![image](https://github.com/petersaj/neuropixels_trajectory_explorer/blob/main/wiki/recording/open_ephys.png)

In SpikeGLX, this is through the Shank Viewer (yellow arrow, red arrow/box), and the raw data traces are colored by area (blue arrows): 

![image](https://github.com/petersaj/neuropixels_trajectory_explorer/blob/main/wiki/recording/spikeglx.png)
