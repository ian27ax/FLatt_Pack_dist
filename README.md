# FLatt Pack (the Functional Lattice Package)

**Free lattice design software for additive manufacturing research.**  FLatt Pack generates surface-based (TPMS), strut and honeycomb lattices in cuboids, cylinders, spheroids or any shape imported as an STL file, with uniform, graded or map-based volume fractions, and exports them as STL files for printing or as voxel and Abaqus FE meshes for analysis.

## ⬇ [Download FLatt Pack (latest version, Windows installer)](https://github.com/ian27ax/FLatt_Pack_dist/releases/latest/download/FLatt_Pack_Installer.exe)
This link always gives the newest version.  Release notes and earlier versions are on the [Releases page](https://github.com/ian27ax/FLatt_Pack_dist/releases).

* **Current version:** 5.2
* **Last update:** 2nd December 2026
* **License expiry date:** 2nd June 2027

![FLatt Pack: choosing a cell type and previewing the lattice](images/flatt_pack_5.2.png)

**What's new in 5.2:**
* Faster lattice building, using less memory.
* Warns before a large model, with the memory it needs and the likely time.
* Large lattices are simplified in the 3D preview only; output files stay at full resolution.
* Keyboard navigation, hover help on less obvious options, and a consistent look across windows.
* Many small fixes.
* Updated manual, included with the installer.

### Features

* 23 inbuilt cell types: network and matrix (sheet) TPMS cells such as gyroid, diamond, primitive and IWP, plus strut and honeycomb cells
* A cell generator offering a library of 428 further surface-based cells, chosen by volume fraction and anisotropy
* Lattices in a cuboid, cylinder, spheroid, or any shape imported as an STL file
* Uniform volume fraction, built-in grading functions (linear, sine, cosine and their squares) or an imported volume fraction map (.bmp or .mat)
* Optional solid or side skins
* 3D previews of cells, volume fraction and the finished lattice, with surface-to-volume and elastic modulus estimates for each cell
* Outputs: STL (with optional triangle reduction), Abaqus input files (mechanical or thermal), VTK, Matlab arrays and bitmap slice stacks

### Please read these notes on installation and use

1. A user manual is installed along with the main FLatt Pack program. It will guide you through the main operations of FLatt Pack and the features in its GUI.

2. The software installer will download the Matlab Runtime environment from the web.  This can take around 10 minutes.  Subsequent installations (such as updated versions of the software) will bypass this step and will be quite quick.

3. Please be aware that this is a product in-development and is used principally for research.  The chance of you encountering a bug of some kind is non-zero.  Get in touch and I'll try to fix it.  I rely on feedback from software users and fellow researchers to identify bugs and make improvements.

4. **Every time the program is run, a log file (*FLatt_Pack_Log_...txt*) will be generated and stored in the *Documents\FLatt_Pack* folder, alongside the files FLatt Pack creates.  If you have any problems, please attach the newest log file when you contact me.**  That way, I will be able to diagnose and fix the issue as quickly as possible.

### Citing FLatt Pack

If FLatt Pack helps your research, please cite:

I. Maskery, L. A. Parry, D. Padrão, R. J. M. Hague and I. A. Ashcroft, "FLatt Pack: A research-focussed lattice design program", *Additive Manufacturing* **49** (2022) 102510. [doi:10.1016/j.addma.2021.102510](https://doi.org/10.1016/j.addma.2021.102510)

### Contact

FLatt Pack is maintained by [Ian Maskery](https://www.ianmaskery.com/) of the University of Nottingham.  Please do not hesitate to contact me if you have any problems or cannot obtain the lattice design you have in mind.  Email: ian.maskery@nottingham.ac.uk
