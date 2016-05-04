To compile custom GROMACS with PLUMED and ProDy under Ubuntu do as follow:

Add dynamics repository and install PyMOL, PLUMED and ProDy:

_sudo add-apt-repository ppa:tomaszm/dynamics_

_sudo apt-get install pymol plumed python-prody_


Install basic building tools:

_sudo apt-get install build-essential cmake git_

Install GROMACS dependencies:

_sudo apt-get build-dep gromacs_


Download latest GROMACS

_git clone git://git.gromacs.org/gromacs.git_


Apply PLUMED patches:

_cd gromacs_

_plumed patch -p --shared_


Follow patch instruction and after it, configure and compile GROMACS:

_mkdir build_dir_

_cd build_dir_

_cmake -DCMAKE_INSTALL_PREFIX=../install -DGMX_OPENMP=ON .._

_make install_


Set environment variables:

_export LD_LIBRARY_PATH=/home/user-name/Dokumenty/gromacs-5.?.?/install/lib_

_export PATH=/home/user-name/Dokumenty/gromacs-5.?.?/install/bin:$PATH_


and start PyMOL:

_pymol_