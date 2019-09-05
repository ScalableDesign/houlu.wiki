# Welcome to the houlu wiki!

# Architecture
- Based on Docker containers with shared volumes for data et models
- Master container ==> light container with X-Windows and some tools
- One container per tool ==> 

TO DO:
- Use based container image with openCL/CUDA (see https://github.com/pkienzle/opencl_docker.git) to improve performance
https://marmelab.com/blog/2018/03/21/using-nvidia-gpu-within-docker-container.html

# Things to check
## meshes (3D surface mesh)
* [ASSIMP](http://www.assimp.org) for 3d files import/export
* [OpenMESH](http://www.openmesh.org) generic and efficient data structure for representing and manipulating polygonal meshes
* [OpenFlipper](http://www.openflipper.org) OpenSource multi-platform application and programming framework designed for processing, modeling and rendering of geometric data
