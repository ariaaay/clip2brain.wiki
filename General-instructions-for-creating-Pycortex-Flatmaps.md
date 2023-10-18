## Cut the cortical surface to make the flat map
1. Set environement Variables of `$SUBJECTS_DIR`. e.g. `.../NSD/derivatives/freesurfer_pycortex`
2. In terminal, for specific subject, e.g., subject `subj01`, run 
```bash
tksurfer subj01 lh inflated
``` 
Follow instruction on this [page](https://surfer.nmr.mgh.harvard.edu/fswiki/FreeSurferOccipitalFlattenedPatch). Try to mimic your cut to this [brain viewer](https://gallantlab.org/huth2016/) to maximize visual cortex visibility. 
After the cuts, a patch should be save to the `$SUBJECTS_DIR/{SUBJECTS}/surf` directory. 

3. Go to that direcotry and run (e.g. for the left hemi)
```bash
mris_flatten -w 10 lh.full.patch.3d lh.full.flat.patch.3d
```
4. After the `lh.full.flat.patch.3d` is generated, we can use pycortex to import them and make ROIs.
For example,
```python
cortex.freesurfer.import_flat('subj01', 'full')
```

## Drawing ROIs
1. Put functional localizer data into a local folder. (e.g. `./roi_data/subj01/floc-bodies.nii.gz`)
1. `cd src`, then run `make_ROI.sh` to reslice ROIs in functional space and also project to surface.
2. Run 
```bash
python make_ROI.py --roi-format 'surf'
``` 
to call pycortex, which opens Inkscape so that you can draw the ROIs.
After the python file is run, Inkscape will automatically open with activation related to one ROI showing on the flatmap (as shown in the screenshot below). The buttons in red square are what you need to click to get into drawing mode and selection mode. The red boundary on the flatmap shows how an ROI can be drawn. After the boundary is drawn, it should be in the layer in `rois > shapes`. The boundary should appear/disappear while you click the eye symbol. After each ROI is drawn, click `save` on the right side bar, close the application window, and a new ROI related activation will show up. Repeat the process until all ROIs are drawn.

![inkscape](https://github.com/ariaaay/clip2brain/blob/main/inkscape.png)

## Generating cortical mask and extract cortical voxels
Run `extract_cortical_voxels.py` that loads the preprocess data, and masks them. Data will be output in the format of (# of image) X (# of cortical voxels)

## Visualize results on Pycortex
Run `visualize_in_pycortex.py` to make volumes out of data and visualize them in the interactive WebGL Viewer.