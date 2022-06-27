

Function extrack.visualization.visualize_states_durations

arguments:

- all_tracks: dictionary describing the tracks with track length as keys (number of time positions, e.g. '23') of 3D arrays: dim 0 = track, dim 1 = time position, dim 2 = x, y position. This means 15 tracks of 7 time points in 2D will correspond to an array of shape [15,7,2].
- params: lmfit parameters used for the model. can be extracted from the model using model_fit.params.
- dt: time in between frames.
- cell_dims: dimension limits (um).
- max_nb_states: maximum number of sequences kept (most likely sequences).
- nb_steps_lim: upper limit of the plot in the x axis (number of steps)
- long_tracks: if True only selects tracks longer than nb_steps_lim
- steps: x axis in seconds if False or in number of steps if False.

outputs:

- 2D array of state probabilistic occurence. (dim 0: state duration from 1 to `max_nb_states`, dim 1: state) 
- plot of all tracks (preferencially input a single movie)
