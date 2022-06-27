# Funtion extrack.tracking.param_fitting

arguments:

    all_tracks: dictionary describing the tracks with track length as keys (number of time positions, e.g. '23') of 3D arrays: dim 0 = track, dim 1 = time position, dim 2 = x, y position. This means 15 tracks of 7 time points in 2D will correspond to an array of shape [15,7,2].
    dt: time in between frames.
    params: Parameters previously instanciated.
    nb_states: number of states. estimated_vals, min_values, max_values should be changed accordingly to describe all states and transitions.
    nb_substeps: number of considered transition steps in between consecutive 2 positions.
    frame_len: number of frames for which the probability is perfectly computed. See method of the paper for more details.
    verbose: if 1, print the intermediate values for each iteration of the fit.
    steady_state: True if tracks are considered at steady state (fractions independent of time), this is most likely not true as tracks join and leave the FOV.
    workers: number of workers used for the fitting, allows to speed up computation. Do not work from windows at the moment.
    cell_dims: dimension limits (um) (default [1], can also be [1,2] for instance).

outputs:

    model_fit: lmfit model


` "model_fit = extrack.tracking.param_fitting(all_tracks = all_tracks,\n",
    "                                          dt = dt,\n",
    "                                          params = params,\n",
    "                                          nb_states = 2,\n",
    "                                          nb_substeps = 1,\n",
    "                                          cell_dims = [1],\n",
    "                                          frame_len = 4,\n",
    "                                          verbose = 0,\n",
    "                                          workers = 1, # increase the number of CPU workers for faster computing, do not work on windows or mac (keep to 1)\n",
    "                                          input_LocErr = None,\n",
    "                                          steady_state = False,\n",
    "                                          )\n",`

