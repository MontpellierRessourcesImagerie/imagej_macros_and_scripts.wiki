![image](https://github.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/assets/57807075/530b6958-8b2b-42f5-aed8-2e3e19f2306e)

## User manual

[Download the script as a `.py` file](https://raw.githubusercontent.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/master/clement/macros/mitotic-spindle-segmentation/script-fuseaux-evo.py)

Open an image where a unique spindle is visible on each frame. Multiple spindles can be bundled in an image if they are assembled as a time sequence.

Open it in ImageJ and adjust the settings in the code:
- `_stained_channel`: (default: 2) The channel in which your microtubules are stained. (start=1)
- `_rolling_ball_radius`: (default: 50) Same setting as in the [Subtract background](https://imagej.net/ij/docs/guide/146-29.html#sub:Subtract-Background...)
- `_min_size`: (default: 90) Minimal area (in number of pixels) covered by an instance of spindle.

You can now run the script, it should provide you with a results table.

When you run the script, a prompt will show up asking you to chose a folder. You should either create a new folder or give the path of an empty one. An ROI will be exported for each frame showing what was segmented. You can edit each individual ROI and press [M] again to add the fixed measurement. You can use the "T" column of the results table, matching the frame index of each spindle to determine which one you can delete.

![image](https://github.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/assets/57807075/d5f5e877-7e35-43d3-affe-869e34bec320)


