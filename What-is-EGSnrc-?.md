EGSnrc is a software toolkit to perform Monte Carlo simulation of
ionizing radiation transport through matter. It models the propagation
of photons, electrons and positrons with kinetic energies between
1&nbsp;keV and 10&nbsp;GeV, in homogeneous materials. EGSnrc is an
extended and improved version of the Electron Gamma Shower (EGS)
software package originally developed at the Stanford Linear Accelerator
Center (SLAC) in the 1970s. Most notably, it incorporates significant
refinements in charged particle transport, better low energy cross
sections, and the egs++ class library to model elaborate geometries and
particle sources.

EGSnrc contains a wide range of applications that utilize the radiation transport physics. These codes have been developed by numerous authors over the lifetime of EGSnrc to support the large user community. These are listed below, with short descriptions.

# BEAMnrc
* Ideal for linear accelerator modelling and x-ray systems
* Includes geometries that can easily represent flattening filters, collimators, MLCs, etc.
* Accelerators can be compiled as shared libraries to be used as a particle source for other applications
* Includes time-synchronized capabilities (e.g. dynamic jaws and MLCs)
* Written in MORTRAN3

# DOSXYZnrc
* Performs dose calculations in voxelized phantoms
* Includes a variety of source models (e.g. a BEAMnrc shared library)
* Includes time-synchronized capabilities
* Written in MORTRAN3

# The RZ applications (cylindrical symmetry)
_These applications are based on cylindrically symmetric geometries and are written in MORTRAN3_

## DOSRZnrc
* Dose calculations
## CAVRZnrc
* Calculates ionization chamber correction factors
## FLURZnrc
* Fluence calculations
## SPRRZnrc
* Calculates stopping power ratios

