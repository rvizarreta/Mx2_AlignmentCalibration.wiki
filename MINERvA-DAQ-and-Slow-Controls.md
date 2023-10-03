Data sources: 
* Connection: https://cdcvs.fnal.gov/redmine/projects/argoncube-2x2-demonstrator/wiki/Wiki
* DAQ Config: https://cdcvs.fnal.gov/redmine/projects/argoncube-2x2-demonstrator/wiki/DAQ_Software_Configuration
* Run DAQ: https://cdcvs.fnal.gov/redmine/projects/argoncube-2x2-demonstrator/wiki/Ac2x2-labf-operations_

The vnc servers are always running and automatically starts when the computer boots. When connecting for the first time your browser will display a security warning. You are tunneling through ssh so the connection is secure. To access acdaq account in MINOS we need to connect to srv03 through a double SSH tunnel: 

```bash
ssh -L 31443:acd-srv03.fnal.gov:443 acdemo@acd-gw03.fnal.gov
```

Once we do this, we can connect to the VNC server here: https://localhost:31443/

Then, we need to kinit as someone in the MINERvA .k5login file:

```bash
kinit rvizarr
```

Once we kinit, then we ssh to srv03:

```bash
ssh minerva@acd-srv03
```

Then we need to setup our DAQ environment:

```bash
cd
source ./setupdaqenv.sh
```

# Slow Controls

Now we can start the slow controls:

```bash
./slowcontrol.sh
```

A GUI will appear:

![image](https://github.com/rvizarreta/Mx2_AlignmentCalibration/assets/34606228/d645d8d6-f7c2-4836-9688-d8f116622194)

You can see we have some interesting error messages here. The complain is ConfigureREFE (Raising Edge Falling Edge), it is related to the logic signal when going from 0-1 and 1-0. If it can figure it out it raises the error message.

First thing you have to do: go to `File/Find Hardware`. It may complain that we just have one crate, that's normal. Now it tells us about the hardware it found:

![image](https://github.com/rvizarreta/Mx2_AlignmentCalibration/assets/34606228/aff41444-e2d4-4863-82c0-b0c27793a587)

We have CRIMs, CROCs, Chains, and FEBs.

The first step to fix potential issues is to give everything a hard reset. To do that we can:

### **Reload CRATE/CHAIN/FEB** 

Text is not clearly visible, but we need to click on "Show Advanced GUI" to display all the options.

![image](https://github.com/rvizarreta/Mx2_AlignmentCalibration/assets/34606228/180ae6e8-7c08-4ce1-bf53-c3713682b631)
![image](https://github.com/rvizarreta/Mx2_AlignmentCalibration/assets/34606228/be75be88-9243-496e-aaa5-9f0e7cac58d7)

On the GUI, we press "Reload this CRATE" to reset all of the chains. This is the first step we usually do to make all problems go away. Then do `File/Find Hardware` again. Here you can play reloading different chains and FEBs.

### **Download Configuration File** 

Go to `File/Load hwcfg from file` and load the off file.

![image](https://github.com/rvizarreta/Mx2_AlignmentCalibration/assets/34606228/0b67a7d9-dcd4-4a41-a823-b3c803242d1f)

When you click open you will see it scrolls through all the chips on the FEB. Sometimes this just makes stuff to fix automatically.

### **Go to Network Fuse Panel** 

In a new browser open:

* http://nfp1.fnal.gov/INDEX.HTM 
* http://nfp2.fnal.gov/INDEX.HTM 
* http://nfp3.fnal.gov/INDEX.HTM 

This allows you to see the FEBs status for each chain. You can also turn it on/off. You can set all the spares off if you want, doesn't really matter.

<img width="951" alt="image" src="https://github.com/rvizarreta/Mx2_AlignmentCalibration/assets/34606228/fa14c998-4626-49b5-be45-a52fc9398354">

# Run the DAQ

To run the DAQ you need to run:

```bash
./acquisitionmanager.sh
./dispatcher.sh
./runcontrol.sh
```

This will open the run control GUI:

![image](https://github.com/rvizarreta/Mx2_AlignmentCalibration/assets/34606228/0d761f7b-0c91-4fe4-95e8-9eacfe14b4ba)

To do anything you first need to `request control`. It runs in terms of subruns. Each run is a pre-defined number of events. Once you are done you press `relinquish control`.














