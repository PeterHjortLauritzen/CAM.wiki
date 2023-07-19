# FLT configuration

## Performance of out-of-the-box

Here is a break down of the dynamical core timings (normalized by total dynamical core timing):

![Screen Shot 2023-07-18 at 2 55 18 PM](https://github.com/PeterHjortLauritzen/CAM/assets/8782989/90d812ab-cb4a-49d4-94a2-5dc3dea1de9c)

Same but not normalized:

![Screen Shot 2023-07-18 at 3 08 52 PM](https://github.com/PeterHjortLauritzen/CAM/assets/8782989/58f5a27f-ba24-41de-b6da-5712c05c80ee)

Almost the same time is spent in advancing dynamical core (prim_advance_exp) as in tracer advection (number of advected species is 41). 

prim_advance_exp is 50-50ish split between inviscid solver and hyperdifussion:

               prim_advance_exp                                             900    900    36       0.9670      0.5139      300     1.4304      136    
                  compute_and_apply_rhs                                      900    900    180      0.5040      0.2284      754     0.9490      63     
                  advance_hypervis                                           900    900    36       0.4550      0.2523      272     0.6860      148    
                    sponge_diff                                              900    900    36       0.0283      0.0051      743     0.0926      726    

Default dynamics namelist settings are:
```
 se_hypervis_subcycle           =  4 
 se_hypervis_subcycle_q         =  1                 
 se_hypervis_subcycle_sponge    =  1  
 se_large_courant_incr          =  .true.  
 se_limiter_option              =  8
 se_nsplit                      =  2
 se_rsplit                      =  3 
 se_nu_top                      =  1.25e5 
```


->

```
dt_remap = 1800/se_nsplit = 900
dt_fvm   = 1800/se_nsplit = 900
dt_dyn   = dt_remap/se_rsplit = 300
dt_hypervis = dt_dyn/se_hypervis_subcycle = 75
```

## Possible optimization

There is increased del4 divergence damping in the sponge:
```
  sponge_del4_nu_fac     =  0.10E+01q
  sponge_del4_nu_div_fac =  0.45E+01
  sponge_del4_lev        = 3
```
which may not be necessary. By setting
```
  sponge_del4_nu_div_fac =  0.10E+01
```
we can reduce se_hypervis_subcycle from 4 to 3. If we decrease se_nu_div from 2.5E15 to 2.0E15 we can reduce se_hypervis_subcycle to 2.

![Screen Shot 2023-07-18 at 4 40 42 PM](https://github.com/PeterHjortLauritzen/CAM/assets/8782989/1a7bef17-3ad2-425c-a010-f56a4983821d)

This leads to slight speed-up (5% speed-up of dycore; cam_run3).

With HB diff it is now possible to run with se_nsplit=1. Changing to nsplit=1 in the optimized se_hypervis_subcycle setup (described above) we get a ~35% speed-up of the dynamical core:

<img width="1385" alt="Screen Shot 2023-07-19 at 11 22 24 AM" src="https://github.com/PeterHjortLauritzen/CAM/assets/8782989/6b5ef830-b3d0-4f07-983a-c3b0972f82ed">

with the following stability estimates:

```
Estimates for maximum stable and actual time-steps for different aspects of algorithm:
(assume max wind is 120.00000000m/s)
(assume max gravity wave speed is 342m/s)
 
* dt_dyn        (time-stepping dycore  ; u,v,T,dM) <     356.00s     300.00s
* dt_dyn_vis    (hyperviscosity)       ; u,v,T,dM) <     169.89s     150.00s
* dt_tracer_se  (time-stepping tracers ; q       ) <     308.89s     300.00s
* dt_tracer_vis (hyperviscosity tracers; q       ) <     339.77s    300.00s
* dt_tracer_fvm (time-stepping tracers ; q       ) <    1853.31s    1800.00
* dt_remap (vertical remap dt)    1800.00
* dt    (del2 sponge           ; u,v,T,dM) <     650.54s    300.00s
* dt    (del2 sponge           ; u,v,T,dM) <    1653.12s    300.00s
* dt    (del2 sponge           ; u,v,T,dM) <    4236.65s    300.00s
* dt    (del2 sponge           ; u,v,T,dM) <   10114.09s    300.00s
* dt    (del2 sponge           ; u,v,T,dM) <   21734.16s    300.00s
```

It does mean that if v>60m/s then CSLAM will use a PCoM for the increment for winds above 60m/s which is less accurate.

