### General Integration Method

SAFARI uses a [Predictor Corrector Method](https://en.wikipedia.org/wiki/Predictor%E2%80%93corrector_method) of numerical integration to compute the trajectories of the ions.

At each time step, the particle computes the forces at the current location, and uses those to predict the next location. It then computes the forces at the next location, and corrects the predicted location, assuming the average forces between the two locations. If the error in the corrected location is too large, it reduces the time step and tries again, If the error is sufficiently small, it increases the time step.

### Force Calculations

The derivatives of momentum and position are calculated using Hamilton's equations, where the forces on the ion are computed from the gradient of the sums of potentials resulting from nearby lattice sites, as well as some additional forces resulting from image charge effects and friction.