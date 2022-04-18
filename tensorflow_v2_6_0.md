# tensorflow v2_6_0

## using a release of larrecodnn built with tensorflow v2_6_0

Tensorflow  v2_6_0 is built with eigen v3_4_0.  Current LArSoft CMakeLists.txt files contain `find_package (Eigen3 3.3...3.3.9  ....`.  When updating, please remove `3.3...3.3.9` from the find_package call.

Some packages that tensorflow needs were built with spack.  These are installed using spack-to-ups in `/cvmfs/larsoft.opensciencegrid.org/packages`.  We have provided `/cvmfs/larsoft.opensciencegrid.org/setup_larsoft.sh`, to be used instead of `/cvmfs/larsoft.opensciencegrid.org/products/setup`.  Note that `setup_larsoft.sh` has only 2 lines.  It will source the products setup and append the packages directory to PRODUCTS.

## installing products

We strongly recommend using ups products and spack packages from `/cvmfs/larsoft.opensciencegrid.org`.  In the event this is not possible, `pullProducts` will have options to allow initializing and installing the spack packages area.

## building a larsoft release

At this time, buildFW has no knowledge of spack packages.  The initial tensorflow Jenkins build has mechanisms in place to install a packages directory.  However, when building a new larsoft release, buildFW will simply pull in the prebuilt tensorflow.  As a first temporary fix, a [special build script](https://github.com/LArSoft/larutils/blob/develop/buildScripts/build-larsoft-with-spack.sh) is available to install and populate a spack packages directory in the Jenkins working directory.

The plan is to add a spack instruction line to the manifest for each of the 3 required spack packages.
