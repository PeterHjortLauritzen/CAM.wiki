```
/glade/campaign/cgd/amp/pel/src/2degree-defaults/cime/scripts/create_newcase --compset FHISTC_MTso --res ne16pg3_ne16pg3_mg17 --case "${CASEDIR}" --pecount 432 --run-unsupported --project P93300042
cd "${CASEDIR}"
./case.setup
./xmlchange RUN_REFDATE=1980-01-01
./xmlchange RUN_STARTDATE=1980-01-01
./xmlchange STOP_OPTION=nmonths
./xmlchange STOP_N=1
./xmlchange DOUT_S=FALSE
./xmlchange JOB_WALLCLOCK_TIME=00:30:00 --subgroup case.run
./case.build
./xmlchange --append CAM_CONFIG_OPTS=-analytic_ic

```
ncdata         = '/glade/derecho/scratch/hannay/archive/b.e30_alpha08a.B1850C_MTso.ne30_t232_wgx3.280/rest/0021-01-01-00000/b.e30_alpha08a.B1850C_MTso.ne30_t232_wgx3.280.cam.i.0021-01-01-00000.nc'
bnd_topo = '/glade/campaign/cesm/cesmdata/inputdata/atm/cam/topo/se/ne16pg3_gmted2010_modis_bedmachine_nc3000_Laplace0200_noleak_greenlndantarcsgh30fac2.50_20250825.nc'
analytic_ic_type = 'us_standard_atmosphere'
use_topo_file = .true.
inithist = 'DAILY'

In dyn_comp out-comment all calls (2) to

call check_file_layout(fh_ini, elem, dyn_cols, 'ncdata', .true.)

# ncdata

Pointed to the default files for 1 degree configuration to make sure the vertical levels are the same

# 