1. Log into theia with your zooniverse credentials by clicking on "Connect to Zooniverse" and following the prompts.
2. Click on "Run a Pipeline!" This will take you to a page with a bunch of JSON on it. If you scroll down past that, you will see a form to fill in.
3. This is the form fill technique that we have confirmed works:

* adapter name: usgs for now. 
* dataset name: For usgs, we should be able to use any of the three options there, but landsat_8_c1 is the one we have tested. 
* max cloud cover: Maximum percentage of image that can have clouds over. example: 30.
* max results: number of images to return. Example, 5. 
* wrs row: the WRS row, example 23. 
* wrs path: the WRS path, example 31.

Then at the bottom, select your project and pipeline from the dropdowns.

4. Click "POST." This sends the request.

These take some time to fill due largely to waiting on data delivery from ESPA. You should see subject sets in your Panoptes project within an hour, though!
