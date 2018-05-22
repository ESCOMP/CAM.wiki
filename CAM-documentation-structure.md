# Proposed CAM6 Documentation Structure
## What do we keep?
* Keep separate copy of CAM5 documentation (Mariana did the work)
* Use smaller files
* Great to us github issues and wiki . 

* Dynamics (SE and FV)
* CAM3/4 physics keep in CAM5 documentation
* SPCAM?
* Make WACCM and chemistry more visible
* Simple models (dy-core, SCAM, Slab)
* Surface fluxes
* Get rid of sea ice


## Remove 'chapter' file names
### Proposed File Name List (separating out physics schemes and dy-cores into different files)
acknowledge.rst \
introduction.rst \
coupling_p2d.rst \
dynamics.rst 

* dyn_fv.rst 
* dyn_se.rst 

physics.rst 
* moist_turbulence.rst 
* deep_convection.rst 
* microphysics.rst
* radiation.rst 
* aerosols.rst

cam_extensions.rst
* chemistry.rst
* waccm.rst

simple_models.rst
* dy_core.rst
* scam.rst
* slab_ocean.rst

cam_datasets.rst
* initial_data.rst
* boundary_data.rst



