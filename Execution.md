### How to use the landslide_detector

##### With Public Earth Observation Data:

- Create a GEE account. For more information go to [Google Earth Engine](https://earthengine.google.com/)
- Create a file with the coordinates of the areas of interest. Check the [instructions](https://github.com/mhscience/landslides_detection/blob/master/pre_processingGEE/pre_processing_thesis_mh.js) to use the pre-processing script file
- Run the GEE pre-processing script
- Save all your optical satellite images (.tiff files) in the folders *image_difference* and *post_event_image* (see the [config.yml](https://github.com/mhscience/landslides_detection/blob/master/config.yaml)).
- Run the [main.py](https://github.com/mhscience/landslides_detection/blob/master/main.py) file using your [configured Python Anaconda environment](https://github.com/mhscience/landslides_detection/wiki/Configuration)
- Read the output; see the printed in the console the list of coordinates and look at the *predictions* and *region* files (check the model in the [config.yml](https://github.com/mhscience/landslides_detection/blob/master/config.yaml)).
- You can use [Tuiview](http://tuiview.org/) to visualize and check the segments labeled as landslides. See [Tuiview installation](https://github.com/mhscience/landslides_detection/wiki/Installation)