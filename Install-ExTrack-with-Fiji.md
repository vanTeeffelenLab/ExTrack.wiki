# Disclaimer
The Fiji version of ExTrack only works for 2-state models and tend to not work due to overflow reasons when long tracks are analyzed. As a result, fitting tracks more than 50 time points might result in the apparition of NaNs (Not a Number) values. We recommend to use the python version rather than the Fiji version.

# Installation

First, If not already done, Install Fiji from https://imagej.net/software/fiji/,
update Fiji by `choosing Help` > `Update`.

Wait for the updates and choose apply changes.

Click on Manage update sites and choose add update site.
Specify https://sites.imagej.net/TrackMate-ExTrack/ in the URL box of the new line.

![image](https://user-images.githubusercontent.com/87198853/174900328-a1ec56ce-3d3f-4c69-ad0d-6a5ceea052fb.png)

Close Fiji and restart it to analyze data.
