# Installation

First, If not already done, Install Fiji from https://imagej.net/software/fiji/ 
update Fiji by `choosing Help` > `Update`

Wait for the updates and choose apply changes.

Click on Manage update sites and choose add update site.
Specify https://sites.imagej.net/TrackMate-ExTrack/ in the URL box of the new line.

![image](https://user-images.githubusercontent.com/87198853/174900328-a1ec56ce-3d3f-4c69-ad0d-6a5ceea052fb.png)

Close Fiji and restart it to analyze data.

# Get Started

ExTrack is available in Fiji from the plugin TrackMate. For more information on TrackMate, see https://imagej.net/plugins/trackmate/ .
In the current Fiji implementation, ExTrack is limited to perform parameter fitting and state annotation for 2-state models but also profits from TrackMate for a nice display of probabilistic state annotations of tracks on top of the corresponding movie.

Open your movie of interest with Fiji. `Choose Plugins` > `Tracking` > `Trackmate`.

You should obtain:

![image](https://user-images.githubusercontent.com/87198853/174900732-86f26c3e-4038-403f-b83f-65e5155e6946.png)

Choose Next.

Select detector (LoG detector works fine to me). Then `Next`.

Estimated object diameter should be around 0.5 um in case of single-molecule tracking (to be modified depending on the needs). 
Select the adequate Quality Threshold depending on the pixel intensities in the movie (click on preview to check for the quality of the detection).
Do not forget to use sub-pixel localization by checking the associated box as below:

![image](https://user-images.githubusercontent.com/87198853/174904644-e61e3f0e-9c02-4f02-9fef-d06b9ba62c0a.png)

Click on Next 4 times (thresholds on spots can be performed if necessary). Choose `Simple LAP Tracker` and adequate numbers:

![image](https://user-images.githubusercontent.com/87198853/174901009-08b524a2-a83b-4b06-a282-bcd5d5287f71.png)

Choose Next twice. Then thresholds can be put. Add a threshold on the minimum track length of 3 to 5 (a threshold on the maximal track length of 80 may also be required). Then Next and Next and Next.

`Select an action` > `Compute ExTrack probabilities` and `Execute`. An ExTrack window will open in addition to the TrackMate window:

![image](https://user-images.githubusercontent.com/87198853/174900101-9b74f6fc-9c66-4677-9961-9da11ec8680d.png)

In Advanced, you can select the number of sub-steps and the frame/window length of the method. A short frame length allow faster convergence at little extend of accuracy of parameters as long as diffusion is high enough. number of sub-steps should be 1 by default (no sub-steps) but can be set to 2 if transition rate per frame are more than 0.4. In a first time, we advise to keep Nb sub-steps to 1 and N frames to 6. See https://github.com/vanTeeffelenLab/ExTrack/wiki/Trade-off-for-fast-computing for more details.

In `Maximum likelihood estimate`, One can perform model parameter fits by selecting `start estimation`. If NaN appears it is most likely due to overflow (exponential of a too high number), one can try to only select short tracks to avoid this issue (e.g. tracks of 6 positions). Once the experimenters have an idea of the correct set of parameters, they can specify them in the `manual input` section and potentially restart a fit which should work better.

Parameters are:
* Localization error: The standard deviation of the Gaussian localization uncertainty function.
* Diffusion lengths for both states: The standard deviation of the Gaussian jump distances between sub-subsequent physical positions.
* Fraction in diffusive state: The initial fraction in diffusive state for first positions of each track _F1_ which also corresponds to the global fraction in diffusive state as this implementation assumes steady-state (equilibrium of fractions).
* Probability of unbinding: probability of unbinding _pu_ which can be turned to transition rate _ru_ per step by computing _ru_ = - log(1 - _pu_)
the binding rate can then be computed as such: _rb_ = _ru_ * (1 - _F1_) / _F1_

The user can then click on `compute probabilities`. State probabilities can then be displayed. In the TrackMate window, click twice on the ` <== ` box to come back to the `display options` panel. In the box `color tracks by:` select `probability diffusive`

![image](https://user-images.githubusercontent.com/87198853/174909256-17d777f5-d76f-4f51-a5f4-ed2bedd955b7.png)

`Show entire tracks` can also be replaced by `Show tracks backward in time` with `fade range` of for instance 60 to get a better sens of the temporality of tracks.


