When considering the Window length $m$, the number of states $N$ and the number of sub-steps $u$, The speed of the Fitting module of ExTrack scales with (u N)^m. This necessarly constrains ExTrack to use the possibili 


A trade-off between number of states $N$, window length _m_, and the number of sub-steps _u_ has to be found for reasonable computational time. When running the ExTrack fitting module with two-states on a computer with Intel® Core™ i7-9700 processor (10 000 tracks of 10 positions) with 200 iterations can be as fast as 20 seconds for a window length of _m_ = 2 and no substep (_u_=1). 
$m = 2$

![image](https://user-images.githubusercontent.com/87198853/174852667-36a98301-71c0-4325-8b54-eecd84a023bb.png)

To save computational time, we recommend to initially run ExTrack with low values of $u$ and $m$ and then to increase $u$ if model predictions suggest high transition rates or $m$ for low predicted diffusion lengths. Specifically, we suggest to make the following adjustments: 
If localization error is negligible, for instance if there is no immobile state and all $d_i >$ 2 or 3 $\sigma$, window length $m$ can be set to its minimal value of 1. Similarly, a $m = 1$ should perform alright when there is one immobile state and all diffusive states have large $d_i$ ($>5$). In such cases, multiple sub-steps can be used at little computational cost.
More generally, if predicted transition rates are larger than $0.4~\Delta t^{-1}$ but localization error not negligible, we suggest increasing $u$ to 2 for most accurate estimates (Fig.~S\ref{supfig:1substep} vs Fig.~\ref{fig:1}f).
In the hardest cases of small $d^*\lesssim2$ and high transition rates ($\gtrsim 0.4$), we recommend using $u=2$ and $m\geq8$. 