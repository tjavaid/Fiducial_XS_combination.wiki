# Preparing the datacards and workspace 
Corresponding to each `channel`, the datacards are updated with the corresponding `qqZZ`, `ggZZ` and `Z+X` background yields in `rate` line of the datacard. The yield is same for inclusive (single-binned) and differential (multi-binned) datacards corresponding to a decay channel. 
The yields are extracted for each year using the script which takes as input the background sample information and their paths. 
Additionally, the values of the nuisances as can be seen in the [datacard](https://github.com/vukasinmilosevic/Fiducial_XS/blob/CMSSW_10_X_Combine/FidXS_13TeV_2018_80X_preM19_newBinning_preApp/xs_125.0_1bin_2018/hzz4l_2e2muS_13TeV_xs_inclusive_bin0.txt) e.g. `CMS_eff_m` etc. currently corresponds to `rereco` and should be changed when moving to `UL`.  

In the [createXSWorkspace.py](https://github.com/vukasinmilosevic/Fiducial_XS/blob/CMSSW_10_X_Combine/FidXS_13TeV_2018_80X_preM19_newBinning_preApp/createXSworkspace.py#L144-L283) script takes as input the information about Higgs `shape pararmeterization` corresponding to a decay channel and `year`. Currently, these correspond to `rereco` samples which should be updated wit `UL` params. Further for the `observed` cross section in the workspace, this script requires as input data file produced after running [createdata.C](https://github.com/vukasinmilosevic/Fiducial_XS/blob/CMSSW_10_X_Combine/FidXS_13TeV_2018_80X_preM19_newBinning_preApp/createdata.C) which mainly requires `passedFullSelection` on the observables. 

Once all ingredients are in place, we can run for final steps for measurements. This is done by using [runHZZFiducialXS.py](https://github.com/vukasinmilosevic/Fiducial_XS/blob/CMSSW_10_X_Combine/FidXS_13TeV_2018_80X_preM19_newBinning_preApp/runHZZFiducialXS.py) script which triggers the necessary commandlines. Final steps starts from taking the datacards (which should be updated with the latest information on nuisances) and makes combination of those. Later it produces the workspace and runs the multi-dimensional fits and likelihood scans for cross section measurements in the differential bins. 
Final plots of the measurement, are also the output of this step which can be run by following command e.g. for an individual year:
```
nohup python -u runHZZFiducialXS.py --obsName="mass4l" --obsBins="|105.0|140.0|"  --calcSys --era="2018"  >& log_mass4l_2018.txt &
```
And for full Run 2 measurement corresponding to a particular observable:
```
nohup python -u runHZZFiducialXS.py --obsName="mass4l" --obsBins="|105.0|140.0|"  --calcSys --era="Full"  >& log_mass4l_Full.txt & 
```
For a single year, e.g. for 2018, and for several observables,  we can use the macro [doAllObs_2018.sh](https://github.com/vukasinmilosevic/Fiducial_XS/blob/CMSSW_10_X_Combine/FidXS_13TeV_2018_80X_preM19_newBinning_preApp/doAllObs_2018.sh) as:
```
sh doAllObs_2018.sh
```
For full Run 2 and various observables, we can use the macro [doAllObs_Full.sh](https://github.com/vukasinmilosevic/Fiducial_XS/blob/CMSSW_10_X_Combine/FidXS_13TeV_2018_80X_preM19_newBinning_preApp/doAllObs_Full.sh)
```
sh doAllObs_Full.sh
```

Output of this step are likelihood scans, asimov fits, differential yields and final differential measurements' plots which are stored in `plots_${era}/${obsName}` directory. For example, for `mass4l` if we run for `2018` year only, the output will be stored in `plots_2018/mass4l/`.