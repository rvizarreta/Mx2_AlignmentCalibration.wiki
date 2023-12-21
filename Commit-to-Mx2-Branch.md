First making a commit to the Mx2 branch, make sure you are on the correct branch by:

```bash
cvs status
```
You will see the Sticky Tag line with the branch name on it:

![image](https://github.com/rvizarreta/Mx2_AlignmentCalibration/assets/34606228/28ffd3ee-2dff-4d8d-bed2-9c511d128883)

Now you can add your changes locally.

Once this is done, it is time to commit them to the repository.

```bash
cvs update -d
```

```bash
cvs commit -m 'message'
```

You can see the CVS repository here https://cdcvs.fnal.gov/cgi-bin/public-cvs/cvsweb-public.cgi/AnalysisFramework/?cvsroot=mnvsoft;only_with_tag=Mx2_Init to verify that your changes have been committed successfully. Notice that the additions you made need to be approved first, so you will probably see the updated files only at the beginning. CVS places new folders and files that are not on the MAIN branch in the attic folder.


