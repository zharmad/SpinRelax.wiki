# Introduction
Packaged workflow to predict NMR spin-relaxation based on MD simulation data. This is the self-code used in an upcoming paper, and will be uploaded after paper acceptance. It is a dirty hack of bash, python, and a C-coded npufunc.

Currently implemented on R1, R2, and NOE for 15N-1H dipoles. Naming convention as used in MDTraj, so may break for nucleic acids.

# Requirements
* Python2.7
* MDTraj
* transforms3d (for some quaternion manipulations)
* numpy
* scipy, 0.17.0+ for curve_fit.
* bash (currently) - I'm planning to try to merge all bash-related workflow steps into several python scripts with configuration files.

# Other notes:
May ask MDTraj maintainers about contributing the relevant code sections.

# Citation
To be filled.