To run the alignment calibration, we nee to run the script inside a SL7 container. Let's go into the container by doing:

```bash
/exp/dune/app/users/cpernas/runSL7Apptainer.sh
``` 
Go to your work area:
```bash
cd /exp/dune/app/users/rvizarr/Mx2BuildArea
```
Now source your environment:

```bash
source /cvmfs/minerva.opensciencegrid.org/minerva/software_releases/v22r1p1/setup.sh
```

In case that didn't work, do instead:

```bash
source container_2x2_dunegpvm_setup.sh
```
Go to your work area again in case the source put you in the wrong place:
```bash
cd /exp/dune/app/users/rvizarr/Mx2BuildArea
```

Now create playlist file:

```bash
source make_readNT.sh /pnfs/dune/persistent/users/cpernas/RockMuon_nTuples/pass2_12_14_2023 v10r8pre 847 2 898 11
```

Notice that `rawfiles` contain our .root files. The numbers in this name are the run and subrun number, respectively. 

Finally, run the alignment algorithm:

```bash
root -l DoAlignment.C
```

This will generate the AlignmentBook.pdf file that you can download. 

To build the xml file required for geometry, run:

```bash
python AlignmentXMLPrinter.py
```


