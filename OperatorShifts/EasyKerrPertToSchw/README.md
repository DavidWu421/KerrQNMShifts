# Easy Kerr Perturbation To Schwarzschild

These operators can be used to test the infrastructure of the julia codes integration and inner products.
If we treat Kerr as a perturbation to Schwarzschild where the spin \chi is now the small parameters, we can compute the
Kerr-like shifts to the Schwarzschild QNM spectrum.
$$\omega^{(1)}=-\frac{\langle \delta \mathcal{O}\rangle}{\langle \partial_\omega \mathcal{O}\rangle},$$
where $\mathcal{O}$ is the Teukolsky operators with the spin $a=0$. $\partial_\omega \mathcal{O}$ is the derivative
of this operator with respect to $\omega$, and $\delta \mathcal{O}$ is $\partial_a \mathcal{T}|_{a=0}$ where $\mathcal{T}$
is the full Teukolsky operator (a \eq 0). These operators are straightforward to compute and thus provide a good test of the
infrastructure. This can be done for both gravitational $s=-2$ modes and for scalar $s=0$ modes, with both sets
of operators provided. We also have the conjugate of the gravitational $s=-2$ operators as an additional test.