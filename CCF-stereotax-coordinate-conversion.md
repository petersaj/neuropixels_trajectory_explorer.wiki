### Mouse CCF scaling, rotation, and bregma

The CCF requires adjustments to match an average brain and align with skull landmarks. 

The Neuropixels Trajectory Explorer applies the following to produce coordinates intended to match an **average-sized mouse** (bregma-lambda distance 4.1mm, which can be adjusted to individual mouse size in the GUI) with a **level bregma and lambda**:

**SCALING**

The original CCF scaling is based on a single mouse, rather than an average. To approximate average scaling, the "Toronto MRI" transform is used: 

**`1.031*AP, 0.952*ML, 0.885*DV`**

(based on [this data](https://www.nature.com/articles/s41467-018-04921-2), MRI-CCF fits by Steven J West from the IBL, configured as CCF transform by Dan Birman for [Pinpoint](https://github.com/VirtualBrainLab/Pinpoint))

**ROTATION**

The CCF was created just using brains without reference to the skull, so the tilt of the CCF atlas relative to the skull when bregma and lambda are level is arbitrary. To approximate the position of the brain when bregma and lambda are leveled, the CCF atlas has been tilted **5 degrees nose down**.

(based on empirical estimations from the IBL in [this paper](https://www.biorxiv.org/content/10.1101/2022.05.09.491042v4)).

**BREGMA LOCATION**

* AP coordinate: bregma has been approximated in AP coordinate by visually matching the Paxinos atlas slice at AP = 0, and was then refined based on empirical offsets between planned and actual trajectories

* ML coordinate: the bregma ML coordinate is the midline (no estimate needed)

* DV coordinate: the bregma DV coordinate (i.e. distance from brain surface to skull surface) is a very rough approximation from matching an MRI image. NOTE: the DV coordinate should ideally not be used for targeting - depth will be more accurate measured from brain surface rather than skull surface.