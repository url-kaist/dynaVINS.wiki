# About the parameters

## 1. Regularization and Momentum factors
> This experiments are done in <b><tt>parking_lot high</tt></b> sequence of <b>VIODE</b> dataset.

Using  viode_stereo.launch, you can get the following result depending on the parameters (ATE in [m]):
<p align="center"><img src="resources/parameterATE.png" width="80%"/></p>

## 2. Convergence rate threshold
> alternating_converge parameter.

<p align="center"><img src="resources/errorcompare_convrate.png" width="100%"/></p>

The number in parentheses indicates the degree of change. In actual use, the alternation_converge parameter value is as follows:
30% -> 0.7, 20% -> 0.8, 10% -> 0.9