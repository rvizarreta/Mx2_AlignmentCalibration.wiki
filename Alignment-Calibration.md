To run the alignment calibration, first source your environment:

```bash
source /cvmfs/minerva.opensciencegrid.org/minerva/software_releases/v22r1p1/setup.sh
```

Now go to the location where the calibration is:

```bash
cd /dune/app/users/rvizarr/Mx2_AlignmentCalibration
```

Now create playlist file:

```bash
source make_readNT.sh /pnfs/dune/persistent/users/cpernas/RockMuon_nTuples/pass2_12_14_2023 v10r8pre 847 2 898 11
```

Notice that `rawfiles` contain our .root files with the following structure: `{SomeText}_00040048_0001_{MoreText}.root`. The numbers in this name are the run and subrun number, respectively. 

Finally, run the alignment algorithm:

```bash
root -l DoAlignment.C
```

This will generate the AlignmentBook.pdf file that you can download. 

To build the xml file required for geometry, run:

```bash
python AlignmentXMLPrinter.py
```


