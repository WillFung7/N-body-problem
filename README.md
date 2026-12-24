# N-Body-Problem

Implementation of the N-Body Problem using a mass-density mesh grid to simplify
the masses within the volume, a Fast Fourier transform to calculate the potential 
to turn the problem from O(N^2) to O(Nlog(N)), and a verlet method to keep the
evolution of the system energy conserving. Made for the final project in the class 
"Computational Physics" (33-241) at CMU.
