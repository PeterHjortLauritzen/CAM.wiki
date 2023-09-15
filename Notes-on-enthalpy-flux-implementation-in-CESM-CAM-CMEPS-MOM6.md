# Implementation log

* merged Thomas Toniazzo's code for adding ```hrain, hsnow, hevap``` to the coupler; note that fluxes are computed in ```control/camsrfexch.F90```
* added diagnostics: HRAIN, HSNOW, HEVAP to cam_diagnositcs
* added debugging diagnostics: 
  * HTOT_ATM_OCN: enthalpy flux + latent heat terms using ice reference state and only over ocean 
  * HTOT_OCN_OCN: enthalpy flux + latent heat terms using liquid reference state and only over ocean

Code is in this branch (based on cam6_3_119 - the tag we are currently using for coupled runs):

https://github.com/PeterHjortLauritzen/CAM/tree/cam-h

The atmosphere uses an ice reference state:

![Screen Shot 2023-09-15 at 2 50 38 PM](https://github.com/PeterHjortLauritzen/CAM/assets/8782989/3c290b26-ae8c-4c74-bea6-30f87694c49f)


where the reference temperature is 0K (and h_00^{(ice)} is zero).

The ocean uses a liquid reference state:

![Screen Shot 2023-09-15 at 2 50 46 PM](https://github.com/PeterHjortLauritzen/CAM/assets/8782989/9ad83a7e-cf28-4e48-bee8-0bcb7654c6eb)

where the reference temperature is 273.15K (and h_00^{(liq)} is zero [note typo in equation above h_00^{(wv)}]

Note that if we compare the right-hand side terms (excluding the radiation and sensible heat flux terms) for the ice (below left - color scale from -100 to 800 W/m2) and liquid reference state (below right - color scale from -100 to 800 W/m2), 

![Screen Shot 2023-09-15 at 3 02 08 PM](https://github.com/PeterHjortLauritzen/CAM/assets/8782989/24a7293c-64d8-4ccd-ab71-6f1d6d55f738)

they should differ by the reference temperature term on the right-hand side of (C13):

![Screen Shot 2023-09-15 at 3 03 44 PM](https://github.com/PeterHjortLauritzen/CAM/assets/8782989/971f2a3b-8bc5-4f31-a78b-48f07a30e4ca)

(this is not entirely the case ... why?)

I still have some conceptual questions:

* where should we account for the difference between cpsw and cpliq?
* we still need to varify with MOM developers that it is consistent with MOM to use cpliq, cpice, cpwv for rain, snow and evaporation! The ocean obviously does not have phase changes so everything on the left-hand side of C13 is only sea water (liquid)! So are we assuming that there is a thin layer where everything is converted to sea water?
* note that since CAM computes hevap then the ocean receives hevap from the previous ocean time-step (instead of the current one)
* The time-loop in CAM needs consideration: we call dme_adjust at the end of physics (after tphysac) and not at the end of tphysbc. hrain and hliq contains precipitation from tphysac from previous CAM time-step and tphysbc in the current time-step. So dme_adjust and coupler enthalpy flux are not in sync!

# Experimental code in CAM

Using ```cam-enthalpy``` branch.

* Change %s to energy conserved by physics:
  * introduce function to compute energy (get_conserved_energy) and inverse function to extract T (get_inverse_conserved_energy) to use in physics_update





Clean-up:

* change get_hydrostatic_energy to use get_conserved_energy
* clean-up get_conserved_energy (unused variables, comments to define variables, ...)
* clean-up get_inverse_conserved_energy (unused variables, comments to define variables, ...)
* remove uncommnted endrun from dynamics/mpas/dycore_budget.F90
* we are breaking sub-columns

Regression testing (QPC6: SE, SE-CSLAM, FV, MPAS):

* 