###surfaces

I discovered VTK while looking for ways to render parametric equations in two variables. Having tried k3dsurf and mathmod, I wanted something that was faster and easier to use.

I got the Trefoil Knot code working with the help of Andrew Maclean.

While browsing the VTK documentation, I came across the ruled surface filter and remembered about the Oloid which I'd first heard about in Norman Wildberger's [Introduction to Differential Geometry](https://www.youtube.com/playlist?list=PLIljB45xT85DWUiFYYGqJVtfnkUFWkKtP) lectures.

I coded up what I now call a Fauxloid - an Oloid with the wrong equations. I used the VTK ruled surface filter, but then decided that if I wanted to 3D print one, I'd need a well behaved (watertight) triangle mesh. So I refactored my code to do that. I got one printed. It was immediately obvious that this was not a true Oloid, but I learned from it.

Unhappy and somewhat embarrassed by the Fauxloid, I studied [Dirnbock and Stachel's 1997 paper](http://www.heldermann-verlag.de/jgg/jgg01_05/jgg0113.pdf) and corrected my code by taking their parametrization pretty much verbatim. This gave me a true Oloid.

Now to understand their parametrization. D&S hint at conjugacy, but I prefer to think in terms of inversion with respect to a circle. I derived their equations.

Having got to an Oloid with transcendentals and square roots, I thought it would be nice if there was a rational parametrization. I derived some (still with a square root thanks to Pythagoras) and these are given in the rOloid code. The rOloid uses identical topology code to the Oloid.