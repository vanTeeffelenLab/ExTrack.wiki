Types of localization errors which can be specified throught the LocErr_type argument:
- LocErr_type = 1: For a single localization error parameter, all dimensions will use the same localization error.
- LocErr_type = 2: for a localization error parameter for each dimension,
- LocErr_type = 3: for a shared localization error for x and y dims (the 2 first dimensions) and another for z dim.
- LocErr_type = 4: for an affine relationship between localization error an peak-wise input specified with input_LocErr (like an estimate of localization error/quality of peak/signal to noise ratio, etc).
- LocErr_type = None: for no localization error fits, localization error is then directly assumed from a prior peak-wise estimate of localization error specified in input_LocErr.
