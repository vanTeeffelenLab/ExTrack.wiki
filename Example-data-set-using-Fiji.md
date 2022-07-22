Once you have installed Fiji and the TrackMate-Extrack plugin (see https://github.com/vanTeeffelenLab/ExTrack/wiki/Install-ExTrack-with-Fiji to proceed to the installation), downdload the TrackMate xml file `simulated_tracks.xml` (https://github.com/vanTeeffelenLab/ExTrack/blob/main/simulated_tracks.xml).

Open Fiji, in `Plugins` scroll to select `Tracking`, then `Load a TracMate file`:

![image](https://user-images.githubusercontent.com/87198853/180448945-c7334b64-f0c8-4acb-b1f6-5e19a42c9881.png)

Open the file `simulated_tracks.xml`. Raw tracks colored according to track ID will then appear.
Display mode can be tuned changing `Show tracks local in time` to `Show tracks backward in time` with `fade range` of 30 time points, for instance, to see the 30 last displacements of tracks.

![image](https://user-images.githubusercontent.com/87198853/180449578-5d0758ef-b441-4143-9739-60765f1528e0.png)

Click on `Next` and `Next` again, Chose the **action** `Compute ExTrack probabilities` and click on `Execute`. An additional window for ExTrack opens:

![image](https://user-images.githubusercontent.com/87198853/180450888-b40ff1f2-5e2a-420d-b7b4-ff662f2ca9b6.png)

In `Advanced`, set `N. sub steps` to 1 as more is not necessary. In `Maxumum-likelihood estimation`, click on `Start estimation`
Parameters shoud converge as followed:
![image](https://user-images.githubusercontent.com/87198853/180453720-5b4fc42b-9f07-4c63-be88-5b522f02bb0b.png)

Note that contrary to the Python version, the TrackMate version of ExTrack can revert bound and diffusive states. If NaN values appear, close and Reopen the window using `Execute`.

Manual estimates of parameters can be specified in `Manual input` to facilitate fitting. Note that float number use comma and not dots (e.g. 0,2). 

Once the fit is performed, click on `Compute probabilities`. On the TrackMate window, click on the button ` <== ` (left from `Next`) twice to come back to the display options.

In `color tracks by`, scroll to the top of the list and scroll down to find the spot feature `Probability stuck` and set its maximum value `max` to 1. Tracks are then displayed with respect to their state probability: 

![image](https://user-images.githubusercontent.com/87198853/180457396-870281be-3851-42ea-a455-de996fc11a4c.png)

The resulting overlay can be saved by using the TrackMate window: From the `Display options`, click on `Next` twice to show the action panel, select the action `capture overlay` and `Execute`.
