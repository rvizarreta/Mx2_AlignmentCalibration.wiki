To run this we need to call the script `submit_single_nearline.sh`, which submits a single subrun of data. As before, we need to copy this script from Carlos' environment.  First let's go to our $HOME area and create a directory called nearlinetest and copy the script from Carlos environment here:

```bash
cp -r /minerva/app/users/cpernas/nearlinetest/submit_single_nearline.sh .
```
This is an example of my $HOME area. Notice that the nearlinetest is in there along with the cmtuser one.

<img width="500" alt="image" src="https://github.com/rvizarreta/PhD_HEP_Repo/assets/34606228/45177559-471c-450e-a4af-34cc09ac3ee9">

Also, we need to copy the options file from Carlos' environment as well. Go to /cmtuser/Minerva_v.../Tools/DaqRecv/options/ and copy the options file to that location:

```bash
cp -r /minerva/app/users/cpernas/cmtuser/Minerva_v22r1p1_2x2/Tools/DaqRecv/options/Nearline_2x2.opts .
```
Finally, we need to copy the setup script from Carlos' environment, this script will be called by `submit_single_nearline.sh`. Go to /cmtuser/Minerva_v.../Tools/ControlRoomTools/nearline_scripts/ and copy the file here:

```bash
cp -r /minerva/app/users/cpernas/cmtuser/Minerva_v22r1p1_2x2/Tools/ControlRoomTools/nearline_scripts/setup_nearline_software_adm.sh .
```

That's all. Now go back to /nearlinetest directory and run:

```bash
./submit_single_nearline.sh
```

Also, it is preferred that you write the output in a .txt file for a better practice:

```bash
./submit_single_nearline.sh > out.txt
```

Don't forget to source before submitting if you just shh-in:
```bash
source /cvmfs/minerva.opensciencegrid.org/minerva/software_releases/v22r1p1/setup.sh
```
<img width="500" alt="image" src="https://github.com/rvizarreta/PhD_HEP_Repo/assets/34606228/904c4de1-57de-496b-9713-71b346fa186e">


This will generate the ROOT file we want: `nt.root`.
