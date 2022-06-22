Types of localization errors which can be specified throught the LocErr_type argument:
- LocErr_type = 1: For a single localization error parameter, all spatial dimensions will use the same localization error.
- LocErr_type = 2: For a localization error parameter for each dimension. Localization error parameter for dim i will be 'LocErr'+str(i).
- LocErr_type = 3: For a shared localization error for x and y dims (the 2 first dimensions) and another for z dimension. The z dimension has to be the 3rd in the input tracks.
- LocErr_type = 4: Can be used when the user has a measurement of the peak quality which is not exactly the localization error. It will draw an affine relationship between localization error according to ExTrack and the peak-wise input specified with input_LocErr (an estimate of localization error/quality of peak/signal to noise ratio, etc).
- LocErr_type = None: For no localization error fits, localization error is then directly assumed from a prior peak-wise estimate of localization error specified in input_LocErr.
