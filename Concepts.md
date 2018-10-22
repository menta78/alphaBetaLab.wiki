Unresolved bathymetric and coastal features, such as cliffs, shoals and small islands,
are a major source of local error in spectral wave models.
Their dissipating effects can be accumulated over long distances, and
neglecting them can compromise the simulation skill on large portions of the domain.

UOST comes as an approach to subscale-model the effects of such features.
In addition to supporting virtually any type of mesh,
UOST takes into account the directional/spatial layout
of the unresolved features, which can improve the model skill
with respect to the established propagation scheme-based approach.

UOST relies on the hypothesis that any mesh can be considered as a set of polygons,
called cells, and that the model estimates the average value of the unknowns
in each cell.
Given a cell (let us call it A, Figure 1ab) UOST estimates, for each spectral component,
the effect of a) the unresolved features located in A (Local Dissipation, LD);
b) the unresolved features located upstream of A, and projecting their shadow on A
(Shadow Effect, SE). For the estimation of SE,
an upstream polygon A' is defined for each
cell/spectral component, as the intersection between the joint cells neighboring A
(cells B, C and D in figure \ref{fig:UOST}ab), and the flux upstream of A.
For each cell or upstream polygon, and for each spectral component,
two different transparency coefficients are estimated.
1) The overall transparency coefficient $$\alpha$$; and
2) a layout-dependent transparency $\beta$, defined as the average transparency
of cell sections starting from the cell upstream side.

![alphaBetaLocShadowComputation.png](https://raw.githubusercontent.com/wiki/menta78/alphaBetaLab/fig/alphaBetaLocShadowComputation.png)

The source term can be expressed as:
