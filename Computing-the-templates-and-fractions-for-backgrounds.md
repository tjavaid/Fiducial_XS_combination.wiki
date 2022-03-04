Parallel to the efficiencies and acceptances computation step, we can run for background templates and fractions in the differential bins. Currently, there are dedicated template makers for each year (e.g. for 2018 it is [fiducialXSTemplates.C](https://github.com/vukasinmilosevic/Fiducial_XS/blob/CMSSW_10_X_Combine/FidXS_13TeV_2018_80X_preM19_newBinning_preApp/templates_2018/fiducialXSTemplates.C)) which can be generalised to use the single in next iteration. Arguments to the template makers are provided in main [runHZZFiducialXS.py](https://github.com/vukasinmilosevic/Fiducial_XS/blob/CMSSW_10_X_Combine/FidXS_13TeV_2018_80X_preM19_newBinning_preApp/templates_2018/runHZZFiducialXS.py#L96) script. Inputs to this step are the `qqZZ` and `ggZZ` (MC) background samples, and also `data` for `Z+X` background.    The background samples are slimmed using the macro [slimNtuple.C](https://github.com/qyguo/WoW/blob/VM_add_data_and_miss_wght/slimNtuple.C) (by setting `isSignal` to `false` and also setting `isMC` to `true` or `false` depending upon the type of sample). The data root files is used here after duplicated events removed. Using the slimmed samples significantly reduces the processing time for this step. Names of the slimmed background samples and their paths should be updated in [sample_shortnames.py](https://github.com/vukasinmilosevic/Fiducial_XS/blob/CMSSW_10_X_Combine/FidXS_13TeV_2018_80X_preM19_newBinning_preApp/sample_shortnames.py) and [datapaths_full.py](https://github.com/vukasinmilosevic/Fiducial_XS/blob/CMSSW_10_X_Combine/FidXS_13TeV_2018_80X_preM19_newBinning_preApp/datapaths_full.py) respectively. Once this is done, the template maker can be run with e.g. following command line:
```
nohup python -u runHZZFiducialXS.py --obsName="mass4l" --obsBins="|105.0|140.0|" --redoTemplates --templatesOnly --era="2018" >& templates_mass4l_2018.log &
```
It is suggested to simultaneously run for all three years with argument `--era="Full"`
```
nohup python -u runHZZFiducialXS.py --obsName="mass4l" --obsBins="|105.0|140.0|" --redoTemplates --templatesOnly --era="Full" >& templates_mass4l_Full.log &
```
And for various observables [doAllTemplates_Full.sh](https://github.com/vukasinmilosevic/Fiducial_XS/blob/CMSSW_10_X_Combine/FidXS_13TeV_2018_80X_preM19_newBinning_preApp/doAllTemplates_Full.sh) can be used:
```
sh doAllTemplates_Full.sh
```
**Note:** The template maker script takes as input `root` file(s) which carry the electron and muon fake rates histograms e.g. for `2018` [the file](https://github.com/vukasinmilosevic/Fiducial_XS/tree/CMSSW_10_X_Combine/FidXS_13TeV_2018_80X_preM19_newBinning_preApp/templates_2018/Hist_Data_ptl3_WZremoved.root) which currently corresponds to **rereco** version and should be updated with UL one(s). The file(s) is(are) meant to be existing in `templates_{year}` directory. The script also takes as input the root file to load `ggZZ` kfactor graphs e.g. [the file](https://github.com/vukasinmilosevic/Fiducial_XS/tree/CMSSW_10_X_Combine/FidXS_13TeV_2018_80X_preM19_newBinning_preApp/templates_2018/HZZ4l-KDFactorGraph.root). 
The script is updated to take into account new observables which can be run on UL samples. 


