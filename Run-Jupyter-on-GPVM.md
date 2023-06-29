## Using UpROOT Only 

Running Jupyter on a GPVM sounds like a dream for anyone who appreciates their time. Luckily, we can do this following this simple steps (this works if you use Python 2.6 provided by sourcing on MINERvA):

1) Create a python [environment](https://www.freecodecamp.org/news/how-to-setup-virtual-environments-in-python/) in a central location. I personally have it on `/nashome/r/rvizarr/management`:

```bash
# Creating new virtual environment called 'env'
python3.6 -m venv env
```

Use the oldest version of python you have installed.

2) Once we create the virtual environment, source it to activate it each time you want to work with the notebook:

```bash
source env/bin/activate
```

3) Once activated we have the freedom to install whatever we want, even if it is not supported by Fermilab. In my case I installed [uproot](https://hsf-training.github.io/hsf-training-uproot-webpage/index.html). To use Jupyter, you must install Jupyter lab (or Jupyter notebook, but I prefer Jupyter lab):

```bash
pip install --upgrade pip
pip install jupyterlab
```

4) Once installed you just type `jupyter lab` on the terminal, you will see the following output. 

<img width="946" alt="image" src="https://github.com/rvizarreta/Mx2_Detector/assets/34606228/db2aa926-da81-42d2-a344-2e0bc0e572af">

From this output, take note of the **port** that is being used on the GPVM. Also, take note of your **token** (it should be a long string).

5) Now open a new terminal window and run:

```bash
ssh -L 1200:localhost:{PORT NUMBER} {HOST_NAME}
```

Here, 1200 is the port number where you will be working locally, pick the one you want/have, not necessarily 1200 as this is only an example. You can probably use the same as the one used on the GPVM.
{PORT NUMBER} is the port number we got from step 4). Finally, from {HOST} you will need to put the host name you use for SSH. See [here](https://github.com/rvizarreta/Mx2_Detector/wiki/Terminal-Pro-Tips) if you don't have it. If everything worked, you should access the Fermilab GPVM with no error messages.

7) Finally, go to `localhost:1200` (or the port number you selected) in your browser and that's it! A fully functional Jupyter.

## Using PyROOT and UpROOT together

1) This is a bit more complicated. I could not find an intuitive way to use a notebook with UpROOT and PyROOT together using python 2.6 provided by sourcing on MINERvA. Luckily, we are working on [DUNE](https://dune.github.io/computing-training-basics-short/03-data-management/index.html), which means we have access to additional resources.

Let's start by setting up our environment:

```bash
export DUNESW_VERSION=v09_48_01d00
source /cvmfs/dune.opensciencegrid.org/products/dune/setup_dune.sh
```

Now let's get DUNE LArSOFT software by:

```bash
 setup dunesw $DUNESW_VERSION -q e20:prof
```

2) Excellent! With this now we have Python 3.9 or a more recent version. Also, it works with the pip command which means we can install uproot, Jupyter lab, and other libraries. Notice that we have Numpy and ROOT by default, so we don't have to instale them!

3) To use Jupyter, you must install Jupyter lab (or Jupyter notebook, but I prefer Jupyter lab):

```bash
pip install jupyterlab
```

4) Be careful, if you just run `jupyter lab` it won't work. You may need to change your $PATH variable and use the one where the `jupyter-lab` command is installed: `nashome/{USERNAME FIRTS LETTER}/{USERNAME}/.local/bin/`. What I prefer doing instead of messing the $PATH variable is to run:
```bash
/nashome/r/rvizarr/.local/bin/jupyter-lab 
```

5) Now it should be working. From this point you can just refer to step 4) of the previous section.

## Additional Notes

* Instead of installing Jupyter lab you can install Jupyter notebook and follow the same process. Once you go to your localhost in your browser you will be asked to put the {TOKEN} we found on step 4).
* Fermilab is trying to implement an [ecosystem](https://eafjupyter.readthedocs.io/en/latest/00_eaf_dae.html) called the 'Fermilab Elastic Analysis Facility Ecosystem' that allows you to use a Jupyter notebook and (sort of) allows you to access your files from the GPVM. However, it does not allow you to install external packages like uproot, just use the ones already installed.
![image](https://github.com/rvizarreta/Mx2_Detector/assets/34606228/311a3472-5a63-4be9-9fbe-353db20d60bd)

*  Just in case something weird happen during the installation, you may notice that the ports you want to use are already being used. [Here](https://dev.to/sylwiavargas/how-to-properly-close-a-port-2p36) you will find how to close a port, but be careful.


