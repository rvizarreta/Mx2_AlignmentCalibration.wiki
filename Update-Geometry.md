Now that our setup is ready, we need to take action in the geometry of the detector. There is a new geometry/plex that haven't been committed anywhere yet, but eventually it is going to be forked to a new software release of the MINERvA framework. For now we need to extract the current 2x2 geometry from Carlos' work area by creating a new directory /Det on /cmtuser/Minerva_v... and copy these files in there:

```bash
cp -r /minerva/app/users/cpernas/cmtuser/Minerva_v22r1p1_2x2/Det/MinervaDDDB/ . 
cp -r /minerva/app/users/cpernas/cmtuser/Minerva_v22r1p1_2x2/Det/MinervaXmlConditions/ .
```

Our /cmtuser/Minerva_v... should now have the following content:

<img width="731" alt="image" src="https://github.com/rvizarreta/PhD_HEP_Repo/assets/34606228/3e098294-21ce-4641-84af-2a1eaf506f2a">

That's it, now we have the last version of the 2x2 geometry ready to be used.