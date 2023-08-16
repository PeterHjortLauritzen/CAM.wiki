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