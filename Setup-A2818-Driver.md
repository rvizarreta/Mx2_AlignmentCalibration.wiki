The A2818 is used for communication between our computer and the A2818 controller in our MINERvA crates. According the CAEN [documentation](https://www.caen.it/?downloadfile=3980): The Mod. A2818 is a “Plug and Play” card, any Operating System detects its installation or removal from the PC automatically; the card does not need to be manually configured by the User. **It is plug on the PC motherboard.**

<img width="233" alt="image" src="https://github.com/rvizarreta/Mx2_AlignmentCalibration/assets/34606228/ed5fa813-4691-4d00-8512-7b02e390c90f">

First, let's make sure the card is installed:

```bash
lspci | grep PLX
```

![image](https://github.com/rvizarreta/Mx2_AlignmentCalibration/assets/34606228/d6d3523d-9cf3-4df4-937b-54566b745677)

Good! It is installed. In case it says it is not, then someone should remove the A2818 card, rebooting, and check lspci again. 

Go to the official caen drivers directory: `/home/nfs/minerva/caen` and cd into the latest version. If you download any newer version, this is the place to store it.

From the official driver documentation, to install the device driver we run (assuming a kernel >= 2.6):

```bash
cp ./Makefile.2.6-3.x Makefile
make
sh a2818_load
```

Notice that to run the last command we need two things:
1)  Have root access.
2) `a2818.ko` needs additional permissions. If not, we will get this:

![image](https://github.com/rvizarreta/Mx2_AlignmentCalibration/assets/34606228/004d0ef9-5524-4c9f-97b5-a7f06302d01e)

Give the permissions required just by:

```bash
chmod 777 a2818.ko
```

We need to make this run automatically. To do this is to add a Udev rule to load the module automatically when the A2818 is connected. First, we go to the `/etc/udev/rules.d/` directory and create the file `99-a2818.rules`. The 99 prefix indicates the priority in where this command will be run, the lower the number the higher the priority. 

Now add the following command to the file:

```bash
ACTION=="add", KERNEL=="a2818", RUN+="/sbin/insmod /home/nfs/minerva/caen/A2818Drv-1.24/a2818.ko"
```

After making this, you won't need to manually load the module every time you open a new terminal session. The Udev rule should automatically load the kernel module. You can test this by running:

```bash
dmesg | grep a2818
```
<img width="714" alt="image" src="https://github.com/rvizarreta/Mx2_AlignmentCalibration/assets/34606228/ee7522dd-4129-4449-bace-2d8d70753f30">
