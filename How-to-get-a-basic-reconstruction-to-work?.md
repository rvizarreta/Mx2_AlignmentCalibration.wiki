> _Special thanks to Carlos Pernas and Faiza Akbar for providing this instructions._ <br>
> These are the instructions to run a basic job in the MINERvA framework. It is aimed to be used within the context of the MINERvA reconstruction for the 2x2 demonstrator.


* Source the current software release from Open Science Grid (OSG), an international consortium that provides computing infrastructure for science:
```bash
source /cvmfs/minerva.opensciencegrid.org/minerva/software_releases/v22r1p1/setup.sh
```
<img src="https://github.com/rvizarreta/PhD_HEP_Repo/assets/34606228/14552f1e-a2e9-4a83-af63-bca1a44bd4e2" width="500">

* Assuming you are in your $HOME area after SSHing to MINERvA, create a new directory inside /cmtuser:

```bash
mkdir cmtuser/Minerva_v22r1p1_2x2
```

CMTUSER is your local environment where all your code and packages will be stored without interfering with other users. CMT (Configuration Management Tool) provides an integrated tool for building, installing, configuring, and managing large software projects [[source](http://bes.ihep.ac.cn/bes3/internal/software/offline/GuideAndTraining/cmt.html)].  


* Now it's time to create our work environment:
```bash
setenvMinerva v22r1p1_2x2
```

<img src="https://github.com/rvizarreta/PhD_HEP_Repo/assets/34606228/1ebc88e9-3835-47c2-953c-69bf3f24ab89" width="500">

* Go to cmtuser/Minerva_v22r1p1_2x2/cmt, you will see a file called project.cmt. Open it and you will see:

<img src="https://github.com/rvizarreta/PhD_HEP_Repo/assets/34606228/85fa68ca-ccc7-47d5-9eab-ecc1b5d26298)" width="500">

Remove the __2x2_ from the second line and save it.

* Ok, now we have to build each package individually.If you go to cmtuser/Minerva_v22r1p1_2x2 you will see each of these packages. We are going to build them one by one:

<img src="https://github.com/rvizarreta/PhD_HEP_Repo/assets/34606228/6da19362-4276-41e1-8bc8-b622a6860adb)" width="500">

Run the following code to build these packages:

```bash
cvs co Tools/DaqRecv
cvs co Online/mnvdaqrunscripts/
cvs co Tools/ControlRoomTools
cvs co Ana/Histogramatron
cvs co Cal/CalibrationTools
cvs co Cal/PedestalSuppression
cvs co Event/MinervaEvent
cvs co Rec/ChronoBuncher
```

Go to each of these package paths, you will see a /cmt folder for each one. Inside of each /cmt folder run (with the exception of Online/mnvdaqrunscripts, that one is not required):

```bash
cmt config
source setup.sh
cmt make
```
<img src="https://github.com/rvizarreta/PhD_HEP_Repo/assets/34606228/1c76231f-11f0-4384-822d-a8bed2734f4d)" width="500">

This is all the basic setup we need to start working with MINERvA in the context of the 2x2 module. 


