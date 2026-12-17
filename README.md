# FLatt Pack: free TPMS, gyroid and strut lattice generator

**FLatt Pack (the Functional Lattice Package) is free lattice design software for additive manufacturing (3D printing) research.**  It generates gyroid, diamond and other triply periodic minimal surface (TPMS) lattices, as well as strut and honeycomb lattices, with uniform or functionally graded volume fraction.  Fill a cuboid, cylinder, spheroid or your own STL shape, then export an STL file for printing or a mesh for finite element analysis (FEA) in Abaqus.

FLatt Pack is free for non-commercial use.  Files you create with it may be shared freely, but only for non-commercial purposes.

## ⬇ [Download FLatt Pack (latest version, Windows installer)](https://github.com/ian27ax/FLatt_Pack_dist/releases/latest/download/FLatt_Pack_Installer.exe)
This link always gives the newest version.  Release notes and earlier versions are on the [Releases page](https://github.com/ian27ax/FLatt_Pack_dist/releases).  Screenshots and more information are on the [FLatt Pack web page](https://www.ianmaskery.com/flatt-pack).

* **Current version:** 5.2
* **Last update:** 2nd December 2026
* **License expiry date:** 2nd June 2027

![FLatt Pack: choosing a cell type and previewing the lattice](images/flatt_pack_5.2.png)

**What's new in 5.2:**
* Faster lattice building, using less memory.
* Warns before a large model, with the memory it needs and the likely time.
* Keyboard navigation, hover help on less obvious options, and a consistent look across windows.
* Many small fixes.
* Updated manual, included with the installer.

### Features

* 23 inbuilt cell types: network and matrix (sheet) TPMS cells such as gyroid, diamond, primitive and IWP, plus strut and honeycomb cells.
* A cell generator offering a library of 428 further surface-based cells (159 distinct types), chosen by volume fraction and anisotropy.  These cells are also available as an [open dataset](#open-dataset-the-cell-generator-library).
* Lattices in a cuboid, cylinder, spheroid, or any shape imported as an STL file.
* Uniform volume fraction, built-in grading functions or an imported volume fraction map (.bmp or .mat).
* Optional solid or side skins.
* 3D previews of cells, volume fraction and the finished lattice, with surface-to-volume and elastic modulus estimates for each cell.
* Outputs: STL (with optional triangle reduction), Abaqus input files, VTK, Matlab arrays and bitmap slice stacks.

### Open dataset: the cell generator library

The 428 cells in the cell generator are published as an open dataset, **Random surface-based cellular structures (RSCS)**, under a CC BY 4.0 licence.  You can use it with or without FLatt Pack.  For each cell it includes the surface equation, volume fraction, symmetry, homogenised stiffness tensor, elastic properties and a watertight STL file.  Matlab and Python code is also included.

* **[Download the dataset from Mendeley Data](https://doi.org/10.17632/jhzrrmm7h3.1)**
* [Explore the cell types in the online viewer](https://www.ianmaskery.com/amlatt)

### Please read these notes on installation and use

1. A user manual is installed along with the main FLatt Pack program. It will guide you through the main operations of FLatt Pack and the features in its GUI.

2. The software installer will download the Matlab Runtime environment from the web.  This can take around 10 minutes.  Subsequent installations (such as updated versions of the software) will bypass this step and will be quite quick.

3. Please be aware that this is a product in-development and is used principally for research.  The chance of you encountering a bug of some kind is non-zero.  Get in touch and I'll try to fix it.  I rely on feedback from software users and fellow researchers to identify bugs and make improvements.

4. **Every time the program is run, a log file (*FLatt_Pack_Log_...txt*) will be generated and stored in the *Documents\FLatt_Pack* folder.  If you have any problems, please attach the newest log file when you contact me.**  That way, I will be able to diagnose and fix the issue as quickly as possible.

### Citing FLatt Pack

If FLatt Pack helps your research, please cite:

I. Maskery, L. A. Parry, D. Padrão, R. J. M. Hague and I. A. Ashcroft, "FLatt Pack: A research-focussed lattice design program", *Additive Manufacturing* **49** (2022) 102510. [doi:10.1016/j.addma.2021.102510](https://doi.org/10.1016/j.addma.2021.102510)

If you used a cell from the cell generator, please also cite the cell library:

I. Maskery and L. Parry, "Random surface-based cellular structures (RSCS): 428 manufacturable unit cells with equations and elastic properties", Mendeley Data, V1 (2026). [doi:10.17632/jhzrrmm7h3.1](https://doi.org/10.17632/jhzrrmm7h3.1)

See [HOW_TO_CITE.txt](HOW_TO_CITE.txt) for example text for your methods section and BibTeX entries.

### Contact

FLatt Pack is maintained by [Ian Maskery](https://www.ianmaskery.com/) of the University of Nottingham.  Please do not hesitate to contact me if you have any problems.
