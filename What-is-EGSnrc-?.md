EGSnrc is a software toolkit to perform Monte Carlo simulation of
ionizing radiation transport through matter. It models the propagation
of photons, electrons and positrons with kinetic energies between
1&nbsp;keV and 10&nbsp;GeV, in homogeneous materials. EGSnrc was originally
released in 2000, as a complete overhaul of the Electron Gamma Shower (EGS)
software package originally developed at the Stanford Linear Accelerator
Center (SLAC) in the 1970s. Most notably, EGSnrc incorporates crucial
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
* Dose and kerma calculations
## CAVRZnrc
* Calculates ionization chamber correction factors and relevant quantities
## FLURZnrc
* Particle fluence calculations
## SPRRZnrc
* Calculates Spencer-Attix spectrum averaged stopping-power ratios for arbitrary media

# The SPH applications (spherical symmetry)
_These applications are based on spherically symmetric geometries and are written in MORTRAN3_

## CAVSPHnrc
* Identical to CAVRZnrc but for spherical geometries
## EDKnrc
* Calculates energy deposition kernels for photons or electrons forced to interact
at the centre of a spherical phantom
* Also calculates dose distributions in the entire phantom or the dose to specific regions defined as the cavity of a spherical ion chamber

# g
* Calculates the energy fraction lost to radiation when electrons slow down (if the incident beam is photons), or the radiative yield (if the incident beam is electrons)
* Calculates quantities such as mu_tr, mu_en and g-bar (the average fraction of energy lost to radiation needed for the calculation of mu_en)
* Written in MORTRAN3

# egs_chamber
* Calculates dose and energy deposited in regions/media
* Optimized for ionization chamber calculations
* Many relevant variance reduction techniques
* Written in c++ (egs++ application)

# egs_cbct
* Main goal is the fast estimation of the scatter contribution to an ideal detector in a cone-beam CT (CBCT) setup by means of sophisticated variance reduction techniques and a smoothing algorithm
* Can also be used for estimating the total signal to the detector and its individual components: transmitted and scattered * Initially designed for the purpose of simulating a CBCT setup, but can be equally used for modelling conventional CT scanner setups
* Written in c++ (egs++ application)

# egs_fac
* Designed for the purpose of calculating free air chamber (FAC) correction factors
* Written in c++ (egs++ application)

# cavity
* Calculates dose in ionization chamber and correction factors
* The predecessor of egs_chamber and egs_fac
* Written in c++ (egs++ application)

# Tutorials (the tutor codes)
* Many tutorial applications are distributed, written both in MORTRAN3 and c++
* The codes are heavily documented and intended to teach the user how to write EGSnrc applications



