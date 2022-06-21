When considering the Window length $m$, the number of states $N$ and the number of sub-steps $u$, The speed of the Fitting module of ExTrack scales with (u N)^m. This necessarly constrains ExTrack to use the possibili 


A trade-off between number of states $N$, window length _m_, and the number of sub-steps _u_ has to be found for reasonable computational time. When running the ExTrack fitting module with two-states on a computer with Intel® Core™ i7-9700 processor (10 000 tracks of 10 positions) with 200 iterations can be as fast as 20 seconds for a window length of _m_ = 2 and no substep (_u_=1). 
$m = 2$

![image](https://user-images.githubusercontent.com/87198853/174852667-36a98301-71c0-4325-8b54-eecd84a023bb.png)

To save computational time, we recommend to initially run ExTrack with low values of _u_ and _m_ and then to increase _u_ if model predictions suggest high transition rates or $m$ for low predicted diffusion lengths. Specifically, we suggest to make the following adjustments: 
If localization error is negligible, for instance if there is no immobile state and all diffusion lengths _d_ > 2 or 3 _σ_ (localization error), window length _m_ can be set to its minimal value of 1. Note that here the diffusion length d equals sqrt(2*_D_*_Δt_) with _D_ the diffusion coefficient and Δ_t_ the time step. Similarly, a _m_ = 1 should perform alright when there is one immobile state and all diffusive states have large _d_ (> 5 _σ_). In such cases, multiple sub-steps can be used at little computational cost.
More generally, if predicted transition rates are larger than 0.4 / Δ_t_ but localization error not negligible, we suggest increasing _u_ to 2 for most accurate estimates.
In the hardest cases of small _d_ < 2 _σ_$ and high transition rates ($> 0.4$), we recommend using _u_ = 2 and _m_ > 8. 