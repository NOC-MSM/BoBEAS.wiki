# Dev log notes

*3 May 19* 

3rd restart blow up (velocity) at nt=154937 (~17 Apr 2016)
::

  >                     ---> ./fluxes/ERA5_LSM.nc OK
  >            read LSM (rec:      1) in ./fluxes/ERA5_LSM.nc ok
  >                      iom_close ~~~ close file: ./fluxes/ERA5_LSM.nc ok
  >   ==>> time-step=       154891  abs(U) max:    2.04289001821634     
  >   ==>> time-step=       154891  SSS min:  4.359570010533097E-004
  >   ==>> time-step=       154891  ssh max:   2.03355628092236     
  >   ==>> time-step=       154901  abs(U) max:    2.10280908974102     
  >   ==>> time-step=       154901  SSS min:  1.352115488747001E-003
  >   ==>> time-step=       154901  ssh max:   2.01281702440162     
  >   ==>> time-step=       154911  abs(U) max:    2.15074944618994     
  >   ==>> time-step=       154911  SSS min:  8.610876356949937E-004
  >   ==>> time-step=       154911  ssh max:   1.98198528532877     
  >   ==>> time-step=       154921  abs(U) max:    2.18613739132088     
  >   ==>> time-step=       154921  SSS min:  2.942279269452145E-003
  >   ==>> time-step=       154921  ssh max:   1.94068638657866     
  >   ==>> time-step=       154931  abs(U) max:    2.20733721657488     
  >   ==>> time-step=       154931  SSS min:  8.609177593384051E-004
  >   ==>> time-step=       154931  ssh max:   1.88873957161458      
  >
  >  ===>>> : E R R O R
  >          ===========
  >
  >   stpctl: the zonal velocity is larger than 20 m/s
  >   ====== 
  >  kt=154937 max abs(U):   59.88    , i j k:    18    3   58
  >  
  >            output of last fields in numwso


Inspection of the solver.stat file doesn't show anything in SSS or SSH ![solver.stat quick plot. x=iteration](https://www.dropbox.com/s/dk1ezdtf2so0o2e/screenshot_solver.stat.png?dl=0)

*This is almost certainly a boundary condition choice issue* as the model is deviating from the parent.

To - do
=======
* Run to the 15th Apr and output restart.
* Check writing restarts to JASMIN
* Share bdy files
* Compare namelist files with Caribbean config. In particular horizontal diff and bdy choices ---> rim width issue
* ?Rebuild model for Apr 2019? as demo

---

it = 154080 is about the 16th April (depending on leap year or not and depending how the counting start - but it is stable then!)

submitted: 6180292.sdb

