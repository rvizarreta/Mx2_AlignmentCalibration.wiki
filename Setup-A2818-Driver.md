The A2818 is used for communication between our computer and the A2818 controller in our MINERvA crates. According the CAEN [documentation](https://www.caen.it/?downloadfile=3980): The Mod. A2818 is a “Plug and Play” card, any Operating System detects its installation or removal from the PC automatically; the card does not need to be manually configured by the User. It is plug on the PC motherboard.

<img width="233" alt="image" src="https://github.com/rvizarreta/Mx2_AlignmentCalibration/assets/34606228/ed5fa813-4691-4d00-8512-7b02e390c90f">

From the official driver documentation, to install the device driver we run (assuming a kernel >= 2.6):

```bash
cp ./Makefile.2.6-3.x Makefile
make
sh a2818_load
```

However, we need to make this run automatically.