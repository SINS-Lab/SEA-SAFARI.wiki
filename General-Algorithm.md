## General Integration Method

SAFARI uses a [Predictor Corrector Method](https://en.wikipedia.org/wiki/Predictor%E2%80%93corrector_method) of numerical integration to compute the trajectories of the ions.

At each time step, the particle computes the forces at the current location, and uses those to predict the next location. It then computes the forces at the next location, and corrects the predicted location, assuming the average forces between the two locations. If the error in the corrected location is too large, it reduces the time step and tries again, If the error is sufficiently small, it increases the time step.

## Force Calculations

The derivatives of momentum and position are calculated using Hamilton's equations, where the forces on the ion are computed from the gradient of the sums of potentials resulting from nearby lattice sites, as well as some additional forces resulting from image charge effects and friction.

### Ion-Atom potentials

The Ion-Atom potentials are calculated by curve fitting to the results of making a simple di-atomic molecule in Gaussian, and having it output the values of the potential energy for various distances. The attractive component of the potential is not included, as it is assumed to be part of the image potential.

### Image potential

The image potential is a simple image charge approximation, it is assumed to be constant (-V_min) once the particle gets below the specified -z_min, V_min and z_min are specified in the input file.

### Frictional Losses

Ion-Electron friction is approximated as a function of the velocity of the ion, it is anti-parallel to the velocity vector of the particle, and has a magnitude approximated as av + bv^2, where the values of a and b can be specified in the input file.