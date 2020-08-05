Eventually, the idea is for theia to allow researchers to build Landsat (and maybe other satellites, too) data modification pipelines through a UI, which upload to a Zooniverse project.

This is a long-term goal, and in the meantime, theia can take care of image ordering from ESPA and uploading to The Zooniverse, with a custom Python processing script in the middle. 

In order for that to work, the research team needs to have the following:

## The Script
1. The script should be in Python.
1. The script should take in an _already untarred_ version of a Landsat scene. That is, it should take in a scene in the format of a directory named the scene name, containing XML files inside for each of the bands of the scene. Like so:

LC08_L1TP_023047_20130324_20170505_01_T1
   |__ LC08_L1TP_023047_20130324_20170505_01_T1_green.xml
   |__ LC08_L1TP_023047_20130324_20170505_01_T1_blue.xml

1. The script should output a directory that has all of the 


