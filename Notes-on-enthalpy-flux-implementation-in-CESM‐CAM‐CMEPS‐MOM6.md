The overall goal is to move from CAM's current energy formula to a more rigorous energy formula using variable latent heats. The rigourous total energy formula is shown on this slide:

![Screenshot 2024-07-31 at 3 36 58 PM](https://github.com/user-attachments/assets/080c780b-84e7-4b88-a459-2520525ba78b)

And the one used in CAM (constant latent heats and other assumptions) is:

![Screenshot 2024-07-31 at 3 37 58 PM](https://github.com/user-attachments/assets/9f6c4934-916f-4998-bd9b-906871c4f337)

# Some observations on magnitude of latent heat terms

Plots below are from a 10 year FLT run (1995-2005)

![Screenshot 2024-07-31 at 4 56 29 PM](https://github.com/user-attachments/assets/0bd318df-e69d-4e79-9062-6f6a17d2d907)


The constant latent heat terms are much larger than the "ignored" T-dependent latent heat terms (lower left and right plots).

## Rigorous implementation

After much back and forth this is the simplest implementation I could come up with (both in terms of coding and science). Any form of rigorous implementation will need the following information from each parameterization that performs phase changes and in any other way changes water in the column (even mixing water between levels):

- water changes due to phase changes that do not leave the grid-box
- water changes that leave the grid box due to falling precipitation and evaporation
- temperature at which phase changes occur + temperature of falling precipitation
- schemes that mix water species need to use variable latent heat formulas for energy conservation
- all the things I have not thought off …

Also, schemes that use energy fixer need to use new energy formula (e.g. clubb_intr.F90, gravity waves?, …)

## As simple as possible implementation

The adjustments are done after CAM physics and using the full (dycore) total energy formula. Infrastructure has been put in to compute water fluxes and associated enthalpy fluxes after ```tphys_bc``` (in ```src/control/camsrfexch.F90```) and after ```tphys_ac``` using physics buffers.

Algorithm:

* After CAM physics scale temperature tendencies for consistency with the dycore:

![Screenshot 2024-07-31 at 5 12 23 PM](https://github.com/user-attachments/assets/d32e600b-89aa-4cb6-b97a-0271ca54c868)

* Compute total energy after physics using dycore energy formula:

![Screenshot 2024-07-31 at 5 16 16 PM](https://github.com/user-attachments/assets/be14f9de-f3c3-4722-a12e-7859ce638ee3)

at this point the total energy budget is closed (assuming that pressure is constant) as shown in the Figure below:

![Screenshot 2024-08-07 at 1 57 28 PM](https://github.com/user-attachments/assets/dd6fff5e-0e51-4f14-9746-971ff42ba1bc)



* Do dry-mass adjustment

![Screenshot 2024-07-31 at 5 16 50 PM](https://github.com/user-attachments/assets/4ef04674-f3a9-405d-82f3-dc69902a184e)

Associated total energy tendency in each column (10 year average)

![Screenshot 2024-08-07 at 1 58 43 PM](https://github.com/user-attachments/assets/f6428ada-ef4f-408c-937b-fadab6f08d62)


* Update cp

![Screenshot 2024-07-31 at 5 17 25 PM](https://github.com/user-attachments/assets/fb4b5d76-b12d-49e1-b77d-a3ba22cc6f24)

Associated total energy tendency in each column (10 year average)

![Screenshot 2024-08-07 at 1 59 40 PM](https://github.com/user-attachments/assets/0dc7273a-d6ea-4674-8639-49739530fdb8)

Enthalpy flux is:



If CAM physics had internally been using variable latent heats then the total energy budget would have been closed in each physics column. However, the budget is not closed:


![Screenshot 2024-07-31 at 5 20 05 PM](https://github.com/user-attachments/assets/0d1f23ed-64e6-4ceb-a1ad-9ead8719e166)




# Implementation log - outdated (but maybe useful)

* Jim merged Thomas Toniazzo's CMEPS code into his branch: https://github.com/jedwards4b/CMEPS/pull/2/files
* Note: This file ```SourceMods/src.drv/esmFldsExchange_cesm_mod.F90``` is still missing - Jim reviewing with Mariana
* Peter merged Thomas Toniazzo's code for adding ```hrain, hsnow, hevap``` to the coupler fields in CAM; note that fluxes are computed in ```control/camsrfexch.F90```
* added diagnostics: HRAIN, HSNOW, HEVAP to cam_diagnositcs
* added debugging diagnostics: 
  * HTOT_ATM_OCN: enthalpy flux + latent heat terms using ice reference state and only over ocean 
  * HTOT_OCN_OCN: enthalpy flux + latent heat terms using liquid reference state and only over ocean

Code is in this branch (based on cam6_3_132 - the tag we are currently using for coupled runs):

```
git clone https://github.com/PeterHjortLauritzen/CAM cam-h
cd cam-h
git checkout cam-h
./manage_externals/checkout_externals
```

and remember to check out Jim's CMEPS branch:

```
cd components/cmeps
git remote add jimdev https://github.com/jedwards4b/CMEPS.git
git fetch jimdev
git checkout enthalpy_corrections
```

To turn on CMEPS enthalpy code:

```
compute_enthalpy=.true. in user_nl_drv
```

Fixer code here:

```
components/cmeps/mediator/med_enthalpy_mod.F90
```


The atmosphere uses an ice reference state:

![Screen Shot 2023-09-15 at 2 50 38 PM](https://github.com/PeterHjortLauritzen/CAM/assets/8782989/3c290b26-ae8c-4c74-bea6-30f87694c49f)

where the reference temperature is 0K (and h_00^{(ice)} is zero).

The ocean uses a liquid reference state:

![Screen Shot 2023-09-15 at 2 50 46 PM](https://github.com/PeterHjortLauritzen/CAM/assets/8782989/9ad83a7e-cf28-4e48-bee8-0bcb7654c6eb)

where the reference temperature is 273.15K (and h_00^{(liq)} is zero [note typo in equation above h_00^{(wv)}].

Equation (C13) can also be written as

![Screen Shot 2023-09-19 at 4 28 59 PM](https://github.com/PeterHjortLauritzen/CAM/assets/8782989/46117984-0ad6-4870-b228-6adb4bdf4eaf)

Note that if we assume constant latent heats (L(T)=L_00) then this equation reduces to what MOM is currently using (cp(liq) for all the entalphy flux terms).


Note that if we compare the right-hand side terms (excluding the radiation and sensible heat flux terms) for the ice (below left - color scale from -100 to 800 W/m2) and liquid reference state (below right - color scale from -100 to 800 W/m2), 

![Screen Shot 2023-09-15 at 3 02 08 PM](https://github.com/PeterHjortLauritzen/CAM/assets/8782989/24a7293c-64d8-4ccd-ab71-6f1d6d55f738)

they should differ by the reference temperature term on the right-hand side of (C13) (color bar -20ish to 140ish W/m2):

![Screen Shot 2023-09-15 at 3 03 44 PM](https://github.com/PeterHjortLauritzen/CAM/assets/8782989/971f2a3b-8bc5-4f31-a78b-48f07a30e4ca)

(this is not entirely the case ... why?)

Plots above are instantaneous output at time-step 3 of an F-case (compute_enthalpy=.false.).

I still have some conceptual questions:

1* where should we account for the difference between cpsw and cpliq?
2* we still need to varify with MOM developers that it is consistent with MOM to use cpliq, cpice, cpwv for rain, snow and evaporation! The ocean obviously does not have phase changes so everything on the left-hand side of C13 is only sea water (liquid)! So are we assuming that there is a thin layer where everything is converted to sea water? (perhaps see https://journals.ametsoc.org/view/journals/clim/30/22/jcli-d-17-0137.1.xml)
3* note that since CAM computes hevap then the ocean receives hevap from the previous ocean time-step (instead of the current one)
4* The time-loop in CAM needs consideration: we call dme_adjust at the end of physics (after tphysac) and not at the end of tphysbc. hrain and hliq contains precipitation from tphysac from previous CAM time-step and tphysbc in the current time-step. So dme_adjust and coupler enthalpy flux are not in sync!

My (Thomas Toniazzo's; TT's) thoughts on these points:
1. we need to make sure the "translation" between atmosphere and ocean enthalpy reference states is correct: this depends on the ocean TD formulation. If the latter conforms to TEOS-10, where all TD coefficients are referred to a standard T,S,p for ocean water (which might be the reason why cpsw is used in MOM), and its potential temperature theta is computed accordingly, then I think this may also imply differences in the computation of latent heats as well as what we call material enthalpy. It seems to me we need more info on the ocean TD to work this out. 
2. mostly cf 1, but on the last bit, the physical assumption in the current (and classic) air-sea flux computation is that there exists a thin layer of saturated air at the temperature of the ocean "surface" (whatever is choosen as TS; it may be a skin temperature as in shr_flux_atmocn_diurnal)
3.& 4. a time-step delay is inevitable, but note that hevap, hrain, hsnow are all at the same time-level at the end of tphysac, where (currently) dme_adjust is called. So are the (non-material) sensible heat fluxes, and the latent heat fluxes. So this way there's consistency between all air-sea fluxes in the atmospheric component. The ocean however will receive hevap, hrain, and hsnow from the previous time-step, plus non-penetrative and penetrative heat fluxes from atmocn at the current time-step. As long as the ocean time-step is a multiple of the atmo time-step, by virtue of averaginh (or accumulating) this causes a minor error compared to doing the converse. 

## Possible next steps

* Gustavo to check G-case
* Coupled: Current implementation adds ```hrain_a, hsnow_a, hevap_a, hrofl_a and hrofi_a``` to ```hcorr```. Sanity check this setup!
* Coupled: If we want to remove ```hrain_a, hsnow_a, hevap_a``` from ```hcorr``` then we need to remove the entalphy flux over ocean in the atmosphere so that the atmosphere energy fixer does not fix that part! How do we do that? See comment on CAM time-loop above!

TT: I have devised a way to match hrain etc as computed or passed in camsrfexch to the ocean with the fluxes computed in the atmospheric column by physics_dme_bflux. Will test it soon. 

## updates (10/8/2023)

* In the testing of the new code we found that computing hevap_a, sending it to the coupler where it is mapped conervatively using the PCoM, and then subtracting the reference term ```(F^{(evap)*Tref*cpliq})``` leads to noisy enthalpy fluxes because ```F^{(evap)}``` in the coupler is from the current time-step whereas ```F^{(evap)}``` in CAM is from the previous time-step.

Below is instantanous output (from G-case) of ```(F^{(evap)*SST*cpliq})``` computed by atmosphere minus ``(F^{(evap)*Tref*cpliq})``` computed in coupler on ocean grid:

<img width="525" alt="Screen Shot 2023-10-10 at 3 07 39 PM" src="https://github.com/PeterHjortLauritzen/CAM/assets/8782989/a55c65d4-0e19-4764-a19f-f1611e79619c">
<img width="1066" alt="Screen Shot 2023-10-10 at 3 03 55 PM" src="https://github.com/PeterHjortLauritzen/CAM/assets/8782989/99cf40b3-be97-4165-90f7-774b26958969">

When computing ```(F^{(evap)*SST*cpliq}-F^{(evap)*Tref*cpliq})``` in the atmosphere and sending it to the coupler the noise goes away

<img width="525" alt="Screen Shot 2023-10-10 at 3 07 39 PM" src="https://github.com/PeterHjortLauritzen/CAM/assets/8782989/a55c65d4-0e19-4764-a19f-f1611e79619c">
<img width="1063" alt="Screen Shot 2023-10-10 at 3 06 04 PM" src="https://github.com/PeterHjortLauritzen/CAM/assets/8782989/368410a1-0d50-49fc-b852-36aea02fccef">

```hevap``` still looks a little "blocky" because the atmosphere resolution is slightly less than MOM resolution. This could be an issue for configurations where the ocean resolution is much higher than the atmosphere resolution!

Next steps: ```hcorr``` in the coupler can no longer fix atmosphere enthalpy (since we only have enthalpy fluxes with ocean reference state in the coupler); in any case it does not seem to be an ideal solution to fix enthalpy fluxes with a sensible heat-flux from the ocean anyway!


 => need to go to next step where the energy fixer does not fix enthalpy flux over ocean (hence no need for ```hcorr```). This can either be done by subtracting atmosphere enthalpy flux from ```state%te_cur(:,dyn_te_idx)``` before the call


```
    call pbuf_set_field(pbuf, teout_idx, state%te_cur(:,dyn_te_idx), (/1,itim_old/),(/pcols,1/))
```

or by using Thomas's ```dme_adjust```.

# Some newer implementation notes

## test 1: change physics to using SE dycore energy formula (scaling in tphysac for SE/FV3 can go away, MPAS scaling changes and now FV will need scaling)

## test 2: turn on enthalpy flux calculation:

* Do reference run so we have baseline numbers for dme_adjust and dynamical core dissipation errors (use se_ftype=1 so no physics-dynamics coupling errors)

* Accumulate enthalpy flux in current physics time-step and use that for adjustment at end of physics; T fixer for energy conservation encorporating dme_adjust; check how much the T fixer fixes column by column and global average!

Diagnostics needed:

1. enthalpy flux only
2. dme_adjust only
3. 1.+2.
4. temperature fixer (how does it compare to current global fixer?)

## Changing physics_update to using variable cp

IMPORTANT: if we use generalized cp in physics_update then we can only pass energy check if we include enthalpy flux terms (even then the budget won't be entirely closed). The temperature dependence in L(T) makes the surface term temperature dependent! Similarly parameterizations like ZM need to be reformulated for variable cp. I started doing this work (for example one will need to update cp once q has been updated and then back out %s). This is not trivial. Equattions in ZM need to be re-derived with this assumption. Similarly the energy fix in CLUBB interface layer would need to be recoded. This is too complicated to tackle right now hence we keep treating CAM physics as a unit and scale for "effectively" latent heats at the end of physics.

## test 3: move surface coupling to beginning or end of physics?

## Some implementation notes

Comparing increment of total water change (instantaneous) with water actually leaving the column (computed from precipitation variables)

```
    fsnow(:) = 1000.0_r8*(precsc(:ncol)+precsl(:ncol))                           !snow flux
    frain(:) = 1000.0_r8*(precc (:ncol)-precsc(:ncol)+precl(:ncol)-precsl(:ncol))!rain flux
```

