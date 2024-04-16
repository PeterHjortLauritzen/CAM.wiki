# Microphysics

CAM7 calls microphysics with:

```
call microp_driver_tend(state, ptend, cld_macmic_ztodt, pbuf)
```

(note that there is also option to call CARMA)

```
          call check_energy_chng(state, tend, "microp_tend", nstep, ztodt, &
               zero, prec_str(:ncol)/cld_macmic_num_steps, &
               snow_str(:ncol)/cld_macmic_num_steps, zero)
```

```snow_str``` is fetched from physics buffer in microphysics and altered:

```
   snow_str = snow_pcw + snow_sed
```

where 

```
prec_pcw = prect
snow_pcw = preci
```

and ```prect``` (surface precip rate (m/s)) and ```preci``` (=cloud ice/snow precip rate (m/s)) are computed in call to PUMAS:

```
physics/pumas/micro_mg1_0.F90
```

What we need to do? Compute 3D source/sink of liquid and ice and check that if summed up equals ```preci``` and ```prect```.
