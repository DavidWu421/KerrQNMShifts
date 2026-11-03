# Kerr as a Perturbation to Schwarzschild
This folder contains the operators for the shifts to the Schwarzschild QNMs
treating Kerr as a small spin perturbation. This is an excellent test of the 
full pipeline. The form of the inner products follows Eq. 52 of https://arxiv.org/abs/2512.14679.
The $\mathcal{H}$ operators are split into 9 files. The inner-products
can be computed for each file then summed (same as computing the inner product of the sum).
This seperation was just convenient for the construction of these operators. The $\mathcal{I}$
operators follow the same structure. Then the $\delta \mathcal{O}$ operator is given in the dwOOps
folder. 