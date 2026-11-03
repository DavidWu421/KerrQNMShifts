# Deprecated

This folder contains the operators for the gravitational modes of weakly charged Kerr-Newman
black holes and the scalar modes of JP black holes linearized in spin. Previous versions of the code
allowed for up to sixth order derivatives in $r$ and $\theta$ within the operators. This was because 
order reduction with the Teukolsky equation wasn't used. While these operators will not work in the 
current version, they are kept in case someone wants to order reduce them.

## Kerr Newman
The KerrNewman folder contains the non-order-reduced operators for weakly charged KN black holes. We
have the operators for both the $s=+2$ and $s=-2$ modes, which should give the same result. The computation
of these modes follows Eq. 5 of https://arxiv.org/abs/1409.5800. The numerator is the ChargeDeriv files and
the denominator is the FreqDeriv files.

## Scalar Linearized JP
The ScalarLinearizedJP folder  contains operators for the scalar modes of a JP black hole linearized in spin.
the dw file goes in the denominator and $\delta$ file goes in the numerator.