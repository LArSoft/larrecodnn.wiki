# tensorflow v2_6_0

## using a release of larrecodnn built with tensorflow v2_6_0

- Some packages that tensorflow needs were built with spack.  
  - These are installed using spack-to-ups in `/cvmfs/larsoft.opensciencegrid.org/packages`.
- We have provided `/cvmfs/larsoft.opensciencegrid.org/setup_larsoft.sh`, to be used instead of `/cvmfs/larsoft.opensciencegrid.org/products/setup`.
- Please replace `source /cvmfs/larsoft.opensciencegrid.org/products/setup` with `source /cvmfs/larsoft.opensciencegrid.org/setup_larsoft.sh`.
  - This script contains 2 lines:
```
source /cvmfs/larsoft.opensciencegrid.org/products/setup
export PRODUCTS=$PRODUCTS:/cvmfs/larsoft.opensciencegrid.org/packages
```

- tensorflow v2_6_0 is built with eigen v3_4_0
  - Please make the following change where needed.
```diff
-find_package (Eigen3 3.3...3.3.9 REQUIRED NO_MODULE)
+find_package (Eigen3 REQUIRED NO_MODULE)
```


## installing products

We strongly recommend using ups products and spack packages from `/cvmfs/larsoft.opensciencegrid.org`.  In the event this is not possible, `pullProducts` will have options to allow initializing and installing the spack packages area.

### bundle manifests

The plan is to add a spack instruction line to the manifest for each of the 3 required spack packages.

## building a larsoft release with tensorflow

At this time, buildFW has no knowledge of spack packages. 

For the first pass, we simply setup the cvmfs spack products area and used it when building [larsoft v09_47_00_01](https://larsoft.github.io/LArSoftWiki/releases/ReleaseNotes09470001), which is the test release for larsoft with tensorflow v2_6_0.

The initial tensorflow Jenkins build has mechanisms in place to install a packages directory.  However, when building a new larsoft release, buildFW will simply pull in the prebuilt tensorflow.  As a first temporary fix, a [special build script](https://github.com/LArSoft/larutils/blob/develop/buildScripts/build-larsoft-with-spack.sh) is available to install and populate a spack packages directory in the Jenkins working directory.  This script is NOT for use outside of a Jenkins build.

