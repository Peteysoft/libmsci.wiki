## Basic algorithm

The only thing that CTRAJ does is integrate 
the following pair of ordinary differential equations:

![trajectory equation](https://github.com/peteysoft/libmsci/raw/master/images/trajectory.gif)

where **_x_**=(x, y) is position, 
_t_ is time
and **_v_** = (u, v) is a known velocity field.
We term this the ``trajectory equation.''
All other codes are built up from this base.
The codes take a set of initial points (which we will call the initial "field")
and integrates them forward in time.
The velocity field is gridded in a Cartesian space and linearly interpoled.
The trajectory equation is integrated
using a Runge Kutta fourth order method with constant step size.

## Transformed coordinates

The codes are general enough that any velocity field can
be integrated, so long as it is gridded in a Cartesian space.
Since the velocities are encapsulated in container classes,
adaptation to a non-gridded format or analytical computation
of velocities will be quite straightforward.
However the main purpose of these codes is to advect velocities
over the surface of the Earth (e.g. output from GCMS, assimilation data,
etc.) thus they must be transformed to a suitable projection.
We use an azimuthal equidistant projection limited to one hemisphere.
This has the dual advantage of eliminating the singularity at the
pole and having relatively little variation in the area of each grid cell.

The transformations from standard longitude-latitude 
(constant diameter spherical polar) coodinates are as follows:

![azimuthal equidistant coordinate transformation](https://github.com/peteysoft/libmsci/raw/master/images/azimuthal_equidistant.gif)

where _r_ is defined as follows:

![radius in azimuthal equidistant coords](https://github.com/peteysoft/libmsci/raw/master/images/radius.gif)

where ![trajectory equation](https://github.com/peteysoft/libmsci/raw/master/images/theta.gif) is longitude in radians,
![trajectory equation](https://github.com/peteysoft/libmsci/raw/master/images/phi.gif) is latitude in radians,
_R_ is the radius of the Earth
and _h_ is the pole upon which the transformation is centred:

![hemisphere](https://github.com/peteysoft/libmsci/raw/master/images/hemisphere.gif)

The resulting space has the following metric:

![metric](https://github.com/peteysoft/libmsci/raw/master/images/metric.gif)

while the reverse transformations are given as:

![inverse transformation](https://github.com/peteysoft/libmsci/raw/master/images/inverse_transform.gif)

![grid example](https://github.com/peteysoft/libmsci/raw/master/images/grid_example.png)

The velocity field transforms as follows:

![velocity transformation](https://github.com/peteysoft/libmsci/raw/master/images/velocity_transform.gif)

where _u_ is the zonal wind and _v_ is the meridional wind.
To run the simulation over the entire surface of the Earth
we use two fields, one for the Northern hemisphere and one for the Southern.
These fit together like two halves of an eggshell.
Since equatorial crossings are relatively rare, 
we only check for them at intervals (typical when the field is output).
For this reason, the velocity fields overlap slightly, as seen in the figure.
The following transformations convert a coordinate to its equivalent
representation in the opposite hemisphere:

![switch hemispheres](https://github.com/peteysoft/libmsci/raw/master/images/switch_hemi.gif)

Where the subscript _h_ labels the hemisphere.

![global gridding](https://github.com/peteysoft/libmsci/raw/master/images/tracer_coord.png)

## Contour advection

Consider a blob of dye stirred by a moving fluid.
To first order it can modelled by tracing its outlines
and allowing these to move with the fluid.
Contour advection is an adaptive method of modelling the
contours or isolines of a passive tracer.
It works by following the trajectories from points at intervals along
the contour.  
To maintain the integrity of the curve,
new points are added or removed as needed.

We want the points to lie at roughly constant intervals
along the curve even as it is stretched in many directions
at once.
Rather than use intervals of constant distance, we use fraction of arc:

![constant fraction of arc](https://github.com/peteysoft/libmsci/raw/master/images/constant_curvature.gif)

where _c_ is the radius of curvature and for a Cartesian
space is calculated as follows:

![curvature](https://github.com/peteysoft/libmsci/raw/master/images/curvature.gif)

The path along the curve, _s_, is first approximated as a set of piece-wise
continous line segments.
The resulting parametric representation of the contour
is interpolated using a cubic spline. This returns a set of second-order
derivatives with which we can calculate the curvature.
New points are added between pairs of points that trace
out either too large an arc or too great a distance.
Likewise, points are removed if they are too close to their neighbour.

## Semi-Lagrangian advection

A passive tracer simulation aims to solve the following
differential equation, termed the advection equation:

![advection equation, Lagrangian coords](https://github.com/peteysoft/libmsci/raw/master/images/Lagrangian_advection.gif)

where _q_ is the tracer field in Lagrangian space, _**x**0_
and _S_ is the source term.
While _S_ can accomodate other sources,
such as chemical rates, here we concern ourselves with
the diffusion term:

![diffusion term](https://github.com/peteysoft/libmsci/raw/master/images/diffusion.gif)

where _D_ is the diffusivity tensor.
In an Eulerian framework, this becomes:

![advection equation, Eulerian coords](https://github.com/peteysoft/libmsci/raw/master/images/Eulerian_advection.gif)

Since, in the absence of diffusion, tracer values are constant
along the trajectories, we can build a tracer simulation
using only the trajectory integrator.
The idea is to define an Eulerian grid and 
run back-trajectories from each grid point.
Values of the tracer for the current field are
interpolated from the previous field.

![semi-Lagrangian scheme](https://github.com/peteysoft/libmsci/raw/master/ctraj/doc/semi_Lagrangian.gif)

Because it doesn't matter in what order the trajectories 
are run (they are independent of the tracer field)
and because the interpolation defines a series of coefficients
mapping a tracer field from one time step to the next,
we write these coefficients into a sparse matrix.
The sparse matrix will have sides the size of
the number of tracer grid points.
A mapping from a two-dimensional tracer field
to a one-dimensional vector must be defined.

Expressing this mathematically:

![tracer map](https://github.com/peteysoft/libmsci/raw/master/images/tracer_map.gif)

where **_q_**(_t_[_i_]) is the tracer field at the _i_ th
timestep and _A_ [_i_] is a matrix.

A semi-Lagrangian simulation is not subject to the CFL criterion
and is unconditionally stable.
 The interpolation step provides a small amount of diffusion,
thus to essentially eliminate it, we make the Eulerian time step
(that controls the interpolation between fields) the same
size as the total integration time.

## Efficiency

The advection codes spend the majority of their time
interpolating the velocity field.
We have mitigated this in the case of the tracer simulation
by writing coefficients to an array of sparse matrices
thus the tracer simulation needs only be run once over a given
period of time.

## References

D. G. Dritschel (1988). "Contour surgery: A topological reconnection scheme
for extended integrations using contour dynamics." _Journal of Computational Physics_ **77**: 240-266.

P. Mills (2009). "Isoline retrieval: an optimal sounding method for validation of advected contours." _Computers & Geosciences_ **35**(10): 2020-2031.

W. H. Press, S. A. Teukolsky, W. T. Vetterling, B. P. Flannery, B. P. (1992).
_Numerical Recipes in C, 2nd Edition_. Cambridge University Press, Cambridge, UK.
