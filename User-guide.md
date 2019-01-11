# myTurbulenceModels wiki

## Compilation

## Models

### EARSM
The explicit algebraic Reynolds stress model is developed by Hellsten, see
* Hellsten, A., "New Advanced k-omega Turbulence Model for High-Lift Aerodynamics," AIAA Journal, Vol. 43, No. 9, 2005, pp. 1857-1869. 

The model uses an optional curvature correction which is activated in *constant/turbulenceProperties* in the following way:
 
    RAS
    {
        RASModel        EARSM;
        turbulence      on;
        printCoeffs     on;
        
        EARSMCoeffs
        {
            curvatureCorrection on;
        }
    }

