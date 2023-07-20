Current default namelist setting for ~80km top model (FMT):

```
 se_hypervis_subcycle         = 4 
 se_hypervis_subcycle_q       = 1                 
 se_hypervis_subcycle_sponge  = 1  
 se_nsplit                    = 2 
 se_nu                        = 1E15
 se_nu_div                    = 2.5E15 
 se_nu_p                      = 1E15
 se_nu_top                    = 1.25e5 
 se_qsplit                    = 1  
 se_rsplit                    = 3 
 se_sponge_del4_lev           = 3 
 se_sponge_del4_nu_div_fac    = 5 
 se_sponge_del4_nu_fac        = 7.5 
```

These settings are scaled for max wind of 400m/s (also used for WACCM)

With HB diffusion (when CLUBB is not active) the max winds are 200m/s and there is no need for increased del4 viscosity in sponge. Hence we can optimize time-stepping signficantly:

```
se_nsplit = 2
se_rsplit = 5
se_qsplit = 1
se_hypervis_subcycle = 1
se_nu_div = 1E15
se_nu = 1E15
se_sponge_del4_nu_div_fac  = 1
se_sponge_del4_nu_fac  = 1
se_sponge_del4_lev = 1
```