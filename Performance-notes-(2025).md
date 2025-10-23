# Testing on 5400 cores (exactly 1 element per core)

See results with 1920 cores (15 nodes) used default CESM3 coupled simulations!

## Code specifiers:

- **baseline**: cam_development out-of-the-box
- **OptDennis**: John Dennis's optimizations in fvm_reconstruction_mod.F90
- **OptDennisOptSF**: OptDennis plus loop reordering in subroutine swept_flux in  '''fvm_consistent_se_cslam.F90''':

  Change:

```fortran
  do itr=1,ntrac
     do iw=1,irecons_tracer_actual
       flux_tracer(itr) = flux_tracer(itr)+weights(iw,iarea)*ctracer(iw,ii,jj,itr)
  end do
  ...
```

  to 

```fortran
  do iw=1,irecons_tracer_actual
     w = weights(iw,iarea)
     do itr=1,ntrac
       flux_tracer(itr) = flux_tracer(itr)+w*ctracer(iw,ii,jj,itr)
     end do
  ...
```

- **OptDennisOptSFOptReconLau**: OptDennisOptSF plus subroutine slope_limiter rewrites
- **OptDennisOptSFOptReconLau_hyper1**: OptDennisOptSFOptReconLau plus reduced divergence damping and therefore less subcycling of hyperviscosity (se_hypervis_subcycle reduced to 1 from 3)
 
## Compsets used:

- MTso: 93 levels, 41 tracers (specified oxidants)
- MTt4s: 93 levels, 139 tracers (full chemistry)

## Optimizations with MTt4s compset; PEs=5400

Performance against baseline with different levels of optimization code:

<img width="1587" height="508" alt="Screenshot 2025-10-23 at 10 54 59 AM" src="https://github.com/user-attachments/assets/a89e67bb-f498-44d6-ab90-cb78770fa3a0" />

Observations:

- ***dyn_run*** Significant ~18% speed-up of entire dycore
- ***prim_advance_mod, advance_hypervis, compute_and_apply_rhs*** No code changes but significant speed-up regardless
- ***fvm_reconstruction_mod*** OptDennis does not significant speed up this code but dycore runs faster!
- ***fvm_reconstruction_mod*** OptDennisOptSFOptReconLau (the optimzations in slope_limiter) speeds-up fvm_reconstruction_mod by ~12%
- Note that the load-imbalances are reduced with the optimizations!

## Optimizations with MTso compset; PEs=5400

<img width="1843" height="582" alt="Screenshot 2025-10-23 at 11 23 02 AM" src="https://github.com/user-attachments/assets/6fa1ad91-caa2-42b1-a48e-3f59e26d035a" />

Observations:

- ***OptDennis*** is a clear win with ~3% speed-up of the dycore and no improvement or slight degradation with the other optimizations.


## Science acceleration

With the introduction of reference profiles in hyperviscosity operation and in PGF, we no longer need increased divergence damping (at least not from a numerical noise perspective). Namelist changes for this "optimization" are:

```fortran
se_sponge_del4_lev             =  1
se_sponge_del4_nu_div_fac      =  1
se_sponge_del4_nu_fac          =  1
se_hypervis_subcycle           =  1
se_nu_div                      =  1E15
```

Here are performance results:

<img width="1526" height="693" alt="Screenshot 2025-10-23 at 1 08 47 PM" src="https://github.com/user-attachments/assets/2a8a1b24-4c6c-4b85-bfcb-a51d25158e8d" />

Observations:

- ***MTt4s*** another 2+% performance improvement for dycore timing
- ***MTso*** 10% improvement


## Profile barrier effects on optimized code performance comparison

Below we compare OptDennis code with the baseline with and without profile barrier:

<img width="1553" height="682" alt="Screenshot 2025-10-22 at 1 20 57 PM" src="https://github.com/user-attachments/assets/654cc8e1-aee6-433b-a73b-f4b9e44b261a" />

The only change in OptDennis is optimizations in "FVM:tracers_reconstruct", however, execution without profile barrier leads to speed-ups in other parts of the code. Somewhat so with provide barrier on. Not sure what to make of this?

Same plot but for MTt4s:

[waiting in queue]

## Profile barrier effects on comparing MTso and MTt4s

<img width="1554" height="685" alt="Screenshot 2025-10-22 at 2 54 54 PM" src="https://github.com/user-attachments/assets/6188d062-0e80-42b7-94ae-d84a2f2af3e6" />

With approximately 3x more tracers the timing seems reasonabel (fvm_reconstruction_mod timing goes from ~2s to about ~8s).

# Testing on 1920 cores / 15 node s (some cores with 2 elements and some with 3)

<img width="1537" height="693" alt="Screenshot 2025-10-23 at 4 16 02 PM" src="https://github.com/user-attachments/assets/ba1e337b-8e65-4eff-8146-170e31b8e4dd" />

Observations:

- Improvement less impressive but still significant

# Physics versus dynamics

<img width="1617" height="693" alt="Screenshot 2025-10-23 at 4 37 52 PM" src="https://github.com/user-attachments/assets/915612ad-c842-478e-89b2-63a97d50a47d" />

Observations:

- In MTso condiguration dynamics versus physics is 50-50 split
- Interestingly MTt4s has the same split (so tracer advection got much mor expensive but so did physics)

# MTt4s versus MTso physics ac timings

<img width="942" height="696" alt="Screenshot 2025-10-23 at 5 13 12 PM" src="https://github.com/user-attachments/assets/b981e033-9a97-4259-900e-7e4dc567043f" />



