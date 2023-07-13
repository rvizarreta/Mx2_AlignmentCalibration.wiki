You can skip this and just follow the instructions [here](https://cdcvs.fnal.gov/redmine/projects/argoncube-2x2-demonstrator/wiki#acd-srv01-at-LArTF-acdemo-account).

## SSH to acd-srv

The VNCs are computers that are always working. We will use them to monitor our slow controls for Mx2. First you need to send your kerberos ID to Geoff, he will add you to the users list. Then, and assuming you can SSH with no errors, you should be able to:

```bash
ssh -J acdemo@acd-gw01.fnal.gov acdemo@acd-srv01.fnal.gov
```

Once you are here you will be able to access all the share folders/files/scripts we have. 

## Connect to Argon Cube

You can also connect to VNC web display by making an SSH tunnel to your local computer by:

```bash
ssh -L 11443:acd-srv01.fnal.gov:443 acdemo@acd-gw01.fnal.gov
```
Then just go to port 11443 on your browser: `https://localhost:11443`

![image](https://github.com/rvizarreta/Mx2_Detector/assets/34606228/03b49cb2-1cb9-4d12-bec6-3f2816c69ab7)
