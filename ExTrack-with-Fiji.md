# Installation

First, If not already done, Install Fiji from https://imagej.net/software/fiji/ 
update Fiji by choosing Help > Update

![image](https://user-images.githubusercontent.com/87198853/174695103-951b62d4-f6b5-4de5-af21-c7e693a27f8a.png)

Wait for the updates and choose apply changes.

Click on Manage update sites and choose add update site.
Specify https://sites.imagej.net/TrackMate-ExTrack/ in the URL box of the new line.

![image](https://user-images.githubusercontent.com/87198853/174695653-1b2b33dc-5f03-4853-96eb-2aed6beff551.png)

Close Fiji and restart it to analyze data.

# Get Started

Open your movie of interest with Fiji. Choose Plugins > Tracking > Trackmate.

![image](https://user-images.githubusercontent.com/87198853/174696129-88e3f495-5b16-4d1b-b44b-c6b6a138a7f9.png)

You should obtain:

![image](https://user-images.githubusercontent.com/87198853/174696320-37fef727-06a9-4efa-9478-7cf401cf0193.png)

Choose Next.

Select detector (LoG detector works fine to me). Then Next.

Estimated object diameter should be around 0.5 um in case of single-molecule tracking (to be modified depending on the needs). 
Select the adequate Quality Threshold depending on the pixel intensities in the movie (click on preview to check for the quality of the detection).

![image](https://user-images.githubusercontent.com/87198853/174696999-dcc43817-01e5-48d4-8ef3-35abba5db45d.png)

Click on Next 4 times (thresholds on spots can be performed if necessary). Choose Simple LAP Tracker and adequate numbers:

![image](https://user-images.githubusercontent.com/87198853/174697472-fe172020-0741-4e09-a9e0-668dae62464e.png)

Choose Next twice. Then thresholds can be put. Add a threshold on the minimum track length of 3 to 5 (a threshold on the maximal track length of 80 may also be required). Then Next and Next and Next.

Select an action > Compute ExTrack probabilities and Execute:

![image](https://user-images.githubusercontent.com/87198853/174900101-9b74f6fc-9c66-4677-9961-9da11ec8680d.png)

In Advanced, Set Nb sub-steps to 1 and N frames to 6. In Maximum likelihood estimate, select start estimation.




