Welcome to the opengl_plot_prototype wiki!

This repository was created to get experience with scientific data plotting in OpenGL.

Reasons for this are:
- A plotter which can plot time dependent plots fluently 
- Calculation on GPU via OpenCL. The plotter should help during development of OpenCL stuff. 
- Easy integration of other languages like: Fortran, C, C++, Haskell, ...
- Numerical physics development environment. 

`**Our philosophy is to use python as a glue code. Do all that nasty  controlling stuff within python and all heavy tasks in other languages like OpenCL, CUDA, ...**`

We aim to split this prototype repo into several modules when we think the time is right:
- gpupy.gl
- gpupy.cl
- gpupy.cuda
- gpypy.numerics
- gpupy.physics
- ...

We are using this repository for our Bachelor thesis at DESY Hamburg (Workgroup ZOQ L. Mathey)