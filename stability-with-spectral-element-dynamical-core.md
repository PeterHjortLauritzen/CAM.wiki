Welcome to the CAM wiki!

# MT - scalig back del4

Model unstable with nu_div=1E15 but when adding 0.05*kvm sponge in physics them stable. Now trying to reduce nu_T=0.5E15.

# A fresh look at stability in WACCM 2 degree

## Sponge diffusion on u and v

Running rough PHIS with Beljars mod. ```se_nsplit=3``` was unstable. 

Plot below show min/max winds in level 1 as a function of time ```se_statefreq=36```:

<img width="1784" alt="Screenshot 2025-05-15 at 1 18 37 PM" src="https://github.com/user-attachments/assets/4d8234c3-3ab9-46a7-991b-59f46ebc8751" />

Analysis: In the ```se_nsplit=5``` run the winds are large and there is no evidence of them slowing down. Any run with vertical diffusion in physics slow down the winds significantly. ```0.01*kvm```` seems to not be enough diffusion but ```0.05*kvm``` seems to be enought to control winds in level 1.

Mijeongs analysis:

<img width="1126" alt="Screenshot 2025-05-15 at 1 22 06 PM" src="https://github.com/user-attachments/assets/02a9208c-c6c7-495e-af79-b28f5b51e46a" />

Seems like ```0.1*kvm``` is OK! 

**CONLCUSION: turn on vertical sponge diffusion with a factor of 0.1 or 0.05**

## Sponge diffusion on u,v and T

Same as Figure above but for T

<img width="1844" alt="Screenshot 2025-05-15 at 1 30 11 PM" src="https://github.com/user-attachments/assets/d49ef2c7-a6ef-4792-a0f8-3cf66591b9c7" />

Vertical diffusion on T (green line) seems to strongly change the temperature ... not sure this is a good idea! Also, I think there is heating from diffusion on u,v!

## Reducing div4 sponge

<img width="1824" alt="Screenshot 2025-05-15 at 2 06 29 PM" src="https://github.com/user-attachments/assets/313c1e12-b1da-4bb0-b02e-e29d37e2c2a3" />

Same as Figure above but added (yellow) divA configuration:

```
se_nsplit = 3
se_nu_div = 0.81E16

!  sponge_del4_nu_fac     =  0.50E+01
!  sponge_del4_nu_div_fac =  0.10E+02
!  sponge_del4_lev        = 20

se_sponge_del4_lev  = 10
se_sponge_del4_nu_fac = 1.0
se_sponge_del4_nu_div_fac = 2.5
```

Note that ```se_sponge_del4_lev  = 0``` is unstable

Here same as above but added equivalent run with 0.1*kvm:

<img width="1499" alt="Screenshot 2025-05-15 at 2 39 06 PM" src="https://github.com/user-attachments/assets/5927fbe9-a16f-4533-bdc3-1bca663f6b67" />

Not really a large difference between 0.05 and 0.1 times kvm!

Doing long run with ```0.1*kvm``` and 

```
se_sponge_del4_lev  = 10
se_sponge_del4_nu_fac = 1.0
se_sponge_del4_nu_div_fac = 2.5
```

in ```_B``` directory.

# Turning on Holtzlag-Boville where CLUBB is not active

## Effects on FLTHIST_v0c simulations

Keeping everything else the same (i.e. only add HB scheme where CLUBB is not active) using coupled_eval3 code base (tag 6_3_110) and tunings (approximately) 11-month averaged (1 month spinup) OMEGA500 field is mostly positively affected (upper is reference; lower is HB scheme turned on where CLUBB is not active)

![Screen Shot 2023-05-12 at 8 44 17 AM](https://github.com/PeterHjortLauritzen/CAM/assets/8782989/e2c10a09-4ca7-4e40-825f-34e73c41cb91)

Contour: [-0.2,0.2]

Code base: https://github.com/PeterHjortLauritzen/CAM/tree/clubb_hb with May 12 hash 28bdd26590b364dc8a29cc25bb5c616df802e6da

### Aside: can we reduce divergence damping?

HB on and:

```
se_nu_p = 1E15
se_nu = 1E15
se_nu_div = 1E15
se_sponge_del4_nu_div_fac = 4
```

Same plot as above but only 3 months average:

![Screen Shot 2023-05-12 at 9 41 51 AM](https://github.com/PeterHjortLauritzen/CAM/assets/8782989/0cbdf6de-3cb1-4672-b930-098c3ee24757)

Looks like up and down-drafts are degraded (too large!)

Abandon this option although it would have been nice to damp all modes the same ...

### Aside: can we make advection faster?

HB on and: 

2x CSLAM time-step

```
se_nsplit = 1
se_rsplit = 6
```

Only changing this is unstable in sponge.

Increase sponge layer damping?

```
se_nsplit = 1
se_rsplit = 6
se_hypervis_subcycle_sponge = 2
se_nu_top = 5E5
```

is stable but even after one month spinup OEMGA500 is noisy (plot shows 1 month average of OMEGA500 for second month of simulation)

![Screen Shot 2023-05-12 at 3 54 46 PM](https://github.com/PeterHjortLauritzen/CAM/assets/8782989/b451c929-41e2-4a19-99a6-12d0068deff0)

This result was expected since se_ftype=1 had the same noise (all the physics tendencies with nsplit=1 and se_ftypte=0 are added in one tendency - no dribbling!).

## WACCM stability

70-layers stable setting (16 day test after initial spinup):

```
se_sponge_del4_lev = 6
se_hypervis_subcycle = 2
se_nsplit = 5
```

Initial condition file  (spun up for 16 days):

/glade/p/cgd/amp/pel/inic/FW2000.ne30pg3_ne30pg3_nlev70.i.nc

These namelist settings give the following stability estimates:

```
Estimates for maximum stable and actual time-steps for different aspects of algorithm:
(assume max wind is 400.00000000m/s)
(assume max gravity wave speed is 342m/s)
 
* dt_dyn        (time-stepping dycore  ; u,v,T,dM) <     304.38s      90.00s
* dt_dyn_vis    (hyperviscosity)       ; u,v,T,dM) <      45.30s      45.00s
* dt_tracer_se  (time-stepping tracers ; q       ) <      92.67s      90.00s
* dt_tracer_vis (hyperviscosity tracers; q       ) <     339.77s     90.00s
* dt_tracer_fvm (time-stepping tracers ; q       ) <     555.99s     360.00
* dt_remap (vertical remap dt)     360.00
* dt    (del2 sponge           ; u,v,T,dM) <     567.55s     90.00s
* dt    (del2 sponge           ; u,v,T,dM) <    1188.65s     90.00s
* dt    (del2 sponge           ; u,v,T,dM) <    2876.98s     90.00s
* dt    (del2 sponge           ; u,v,T,dM) <    7466.28s     90.00s
* dt    (del2 sponge           ; u,v,T,dM) <   19941.29s     90.00s
```


Spin-up setting:

```
se_sponge_del4_lev = 10
se_nu_div=3E16
se_sponge_del4_nu_fac = 5
se_sponge_del4_nu_div_fac = 8
se_hypervis_subcycle  = 4
se_nsplit = 10
```

### What works and what does not work

What does not work: 

* Rayleigh friction at model top does not seem to help at all
* dadadj_nlvdry: dry convective adjustment does not seem so do much for max winds in the sponge

What seems to work:

* Turning on HB eddy scheme (unfortunately CLUBB is on too): source mods here: src/for-hb-hack/
* Spin-up efficiently: Setting se_nsplit =10 and se_nu_div = 3E16 keeps max winds under control
(see plot below); I ran 16 day spinup - I think 1 day is enough based on Figure below.

Spin-up results:

<img width="1241" alt="spinup" src="https://github.com/PeterHjortLauritzen/CAM/assets/8782989/abb4deab-61a8-4076-bfd7-8f9352707e13">

Figure shows max wind in level 1 for different configurations. Red line is out of the box with se_nsplit=25; winds almost reach 800m/s and only slowly settle down. X-axis increments are 1.5 minutes so red line is a 1 day run. Green line is se_nsplit=10 and se_nu_div=3E16 (default is se_nu_div=2.5E15). After 1 day the winds are under 400 m/s and much more realistic.

## WACCM 110 layer model

Very hard to spinup. Start with nsplit=100 for 2 days, then 50 for 2 days, then 10 for 5 days and then 6 for 5 days until model was stable with:

```
se_sponge_del4_lev = 6
se_hypervis_subcycle  = 2
se_hypervis_subcycle_sponge  = 2
se_nu_top = 1E6
se_nsplit = 5
```

Time-series of max/min wind as a function of time-step. X-axis spans 15 days and started from a 2 days spinup using nplit=100. That last 5 days were run with the above settings.
<img width="1616" alt="maxwind" src="https://github.com/PeterHjortLauritzen/CAM/assets/8782989/3e761466-d377-42f7-ab6b-4452e500264f">

Here is spunup initial condition:

/glade/p/cgd/amp/pel/inic/nlev110_FWsc2000climo_ne30pg3_ne30pg3.i.nc

## IMPORTANT: FWsc2000 and FW2000

I am spinning up initial conditions using the FWsc2000 compset which uses specified chemistry. If using a spun-up initial condition from an FWsc2000 run in a full chemistry run (FW2000) then the model hangs at the first time-step with many error messages from chemistry in  cesm.log. My process has been to overwrite U,V,T,Q,PS in the non spun-up file with these variables from a FWsc2000 run:

ncks -m -A -C -v U,V,T,Q,PS spinup.ic.nc orig.ic.nc


## WACCM 135 layer model

Very hard to spin-up:

```
se_sponge_del4_lev = 30
se_nu_div=3E16
se_sponge_del4_nu_fac = 5
se_sponge_del4_nu_div_fac = 8
se_hypervis_subcycle  = 4
se_nsplit = 200
```

U at level 1 after 0,30,60,90 minutes (note extremrly large unphysical winds triggered by imbalances between flow and orography):

![Screen Shot 2023-09-06 at 4 59 47 PM](https://github.com/PeterHjortLauritzen/CAM/assets/8782989/0500003d-dd53-4a01-9671-e67440d26b59)
![Screen Shot 2023-09-06 at 4 59 56 PM](https://github.com/PeterHjortLauritzen/CAM/assets/8782989/238c4e4b-4244-4083-a761-9b99aec36594)
![Screen Shot 2023-09-06 at 5 00 04 PM](https://github.com/PeterHjortLauritzen/CAM/assets/8782989/9f5fd5d7-8030-45ba-a795-89de5e00549d)
![Screen Shot 2023-09-06 at 5 00 18 PM](https://github.com/PeterHjortLauritzen/CAM/assets/8782989/970d5d93-9524-4763-87c7-e1115dc2a2d8)
![Screen Shot 2023-09-06 at 5 00 31 PM](https://github.com/PeterHjortLauritzen/CAM/assets/8782989/1a2e46ff-1e59-4355-9b3d-c0069fca062d)

Winds:

![Screen Shot 2023-09-06 at 5 08 08 PM](https://github.com/PeterHjortLauritzen/CAM/assets/8782989/73be4c34-02e4-42a5-993a-1be789e123e5)

Crashes after this ... (even with se_nsplit=200).

Ran succesfully 1 day when turning on Rayleigh friction:

```
se_sponge_del4_lev = 30
se_nu_div=3E16
se_sponge_del4_nu_fac = 5
se_sponge_del4_nu_div_fac = 10
se_hypervis_subcycle  = 4
se_nsplit = 100

rayk0=4
raykrange=2
raytau0=0.005
```

U at level 1 after 2h and 1 day:

![Screen Shot 2023-09-07 at 8 20 27 AM](https://github.com/PeterHjortLauritzen/CAM/assets/8782989/7c944556-0a49-4b40-ad5b-d5bcde6f85cf)
![Screen Shot 2023-09-07 at 8 20 39 AM](https://github.com/PeterHjortLauritzen/CAM/assets/8782989/93cf973e-f256-4300-a1d9-26a90852a512)

Min/max winds for level 1 after 2h and 1 day:

![Screen Shot 2023-09-07 at 8 22 59 AM](https://github.com/PeterHjortLauritzen/CAM/assets/8782989/e9f81634-074a-45b1-8e4f-b481a9e62e17)

Ran 4 days with:

```
se_sponge_del4_lev = 30
se_nu_div=3E16
se_sponge_del4_nu_fac = 5
se_sponge_del4_nu_div_fac = 10
se_hypervis_subcycle  = 4
se_nsplit = 50

rayk0=4
raykrange=2
raytau0=0.01
```

Sasha ran a couple of years with b spun-up initial condition:

<img width="1672" alt="Screen Shot 2023-09-22 at 11 29 58 AM" src="https://github.com/PeterHjortLauritzen/CAM/assets/8782989/995ae2ce-c3dd-4a73-954d-21f325600c19">

Sill getting spiles in wind close to 600m/s!

```
  sponge_del4_nu_fac     =  0.50E+01
  sponge_del4_nu_div_fac =  0.75E+01
  sponge_del4_lev        = 10
  se_hypervis_subcycle        = 2
  se_hypervis_subcycle_sponge = 1
  se_hypervis_subcycle_q      = 1
  se_nu_top                     =  0.10E+07
  se_rsplit                     = 4
```

```
* dt_dyn        (time-stepping dycore  ; u,v,T,dM) <     304.38s      90.00s
* dt_dyn_vis    (hyperviscosity)       ; u,v,T,dM) <      45.30s      45.00s
* dt_tracer_se  (time-stepping tracers ; q       ) <      92.67s      90.00s
* dt_tracer_vis (hyperviscosity tracers; q       ) <     339.77s     90.00s
* dt_tracer_fvm (time-stepping tracers ; q       ) <     555.99s     360.00
* dt_remap (vertical remap dt)     360.00
* dt    (del2 sponge           ; u,v,T,dM) <     258.42s     90.00s
* dt    (del2 sponge           ; u,v,T,dM) <    1293.75s     90.00s
 
```

# WACCM-x spin-up

Since we changes topography many of the IC files make the model unstable. Trying to copy PS from a spun-up simulation to the unstable IC file:

ncks -m -A -C -v PS ps.nc ic.nc

Run 6 hours:

```
se_statefreq       = 50
se_nsplit =  50
se_sponge_del4_lev = 120
se_nu_p = 7.5E16
inithist='6-HOURLY'
```

With new IC file run 6 hours (could also have run previous setup 12 hours):

```
se_statefreq       = 10
se_nsplit =  10
se_sponge_del4_lev = 120
se_nu_p = 7.5E16
se_hypervis_subcycle           = 14 
se_hypervis_subcycle_q         = 2
inithist='6-HOURLY'
```

Setting ```se_nu_p = 7.5E16``` seems to help at lot! That said, this created strong topo signature in OMEGA500.

Final spin-up used

```
se_sponge_del4_lev = 50
se_sponge_del4_lev = 5
se_sponge_del4_nu_div_fac = 2
se_statefreq       = 20
se_nsplit =  20
se_nu = 1E16
```

with a hybrid PGF formulation (```se_pgf_formulation=3```).

After spin-up here are is max wind at level 1 and 16 for an 8 day run:

![Screen Shot 2023-10-05 at 7 22 04 AM](https://github.com/PeterHjortLauritzen/CAM/assets/8782989/65be7688-6f28-4731-912c-41e9171652df)

One thing I did not realize was that the namelist default sets:

```
<se_nu>-1</se_nu>
<se_nu waccmx="1">5.e15</se_nu>

<se_nu_div> -1 </se_nu_div>
<se_nu_div waccmx="1"> 10.e15 </se_nu_div>

<se_nu_p>-1 </se_nu_p>

<se_nu_top                                   > 1.25e5 </se_nu_top>
<se_nu_top waccmx="1"                        > 1.0e6 </se_nu_top>
<se_nu_top model_top="mt"                    > 1.0e6 </se_nu_top>

```

## 2 degree WACCM with 135 levels

```
se_nsplit=5
se_rsplit=3
se_qsplit=1
se_hypervis_subcycle   =  3
se_hypervis_subcycle_q =  1
se_sponge_del4_lev = 6
se_nu_top=1e6
se_large_courant_incr = .false.
se_statefreq       = 144
```

is unstable in long run.

Suggested setting (stable for 1 year):

```
se_sponge_del4_lev = 6
se_sponge_del4_nu_div_fac = 6
se_hypervis_subcycle = 2
se_hypervis_subcycle_q = 1
se_rsplit = 3
se_nsplit = 4
se_large_courant_incr          = .false.
se_statefreq       = 144
se_nu_top = 5E6
```

```
* dt_dyn        (time-stepping dycore  ; u,v,T,dM) <     570.71s     150.00s
* dt_dyn_vis    (hyperviscosity)       ; u,v,T,dM) <      86.73s      75.00s
* dt_tracer_se  (time-stepping tracers ; q       ) <     173.75s     150.00s
* dt_tracer_vis (hyperviscosity tracers; q       ) <     520.36s    150.00s
* dt_tracer_fvm (time-stepping tracers ; q       ) <     521.24s     450.00
* dt_remap (vertical remap dt)     450.00
* dt    (del2 sponge           ; u,v,T,dM) <     181.70s    150.00s
* dt    (del2 sponge           ; u,v,T,dM) <     909.67s    150.00s
```

Max/min winds in level 1 (top layer) as a function of time (1 year total):

<img width="1643" alt="Screen Shot 2023-05-30 at 4 59 59 PM" src="https://github.com/PeterHjortLauritzen/CAM/assets/8782989/2201b7bd-904c-40f6-9d77-eef7a1d46bc2">

# Changing global attributes

To add file to our input-file server there are mandatory metadata that must be added to the file:

The mandatory metadata is:https://www2.cesm.ucar.edu/working_groups/Atmosphere/amwg_datasets.html

Also, please rename the file to contain _c230622 (or whatever date you update the file) and make any name adjustments (if needed).

Here is a script to change the global attributes (meta data):

```
#-data_title: Short title of the data
#-data_summary: Short paragraph about the data.
#-data_creator: your name and email
#-cesm_contact: Contact liaison or co-chair of AMWG
#-creation_date: Full date of dataset creation
ncatted -O -h -a data_title,global,c,c,"IC file for ne30L70 FW compset" 2.nc
ncatted -O -h -a data_summary,global,c,c,"This is an initial condition file spun-up for dynamic stability" 2.nc
ncatted -O -h -a data_creator,global,c,c,"Peter Hjort Lauritzen, pel@ucar.edu" 2.nc
ncatted -O -h -a cesm_contact,global,c,c,"Peter Hjort Lauritzen" 2.nc
ncatted -O -h -a creation_date,global,c,c,"09/06/2023" 2.nc
ncatted -O -h -a update_date,global,c,c,"06/06/2023" 2.nc
ncatted -O -h -a history,global,c,c,"None" 2.nc
ncatted -O -h -a data_script,global,c,c,"Unbalanced IC file spun-up using increased filtering and shorter dynamics time-steps; see guidance here: https://github.com/PeterHjortLauritzen/CAM/wiki/stability-with-spectral-element-dynamical-core" 2.nc
```