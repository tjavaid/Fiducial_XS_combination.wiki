# Efficiency and Acceptance computations
Efficiencies, acceptances and other factors (also associated uncertainties) are among the basic ingredients of the cross section measurements. These are computed in the predefined differential bins of an observable (single bin for inclusive case) with **[efficiencyFactors.py](https://github.com/vukasinmilosevic/Fiducial_XS/blob/CMSSW_10_X_Combine/FidXS_13TeV_2018_80X_preM19_newBinning_preApp/efficiencyFactors.py)** script. This script takes as input `MC` signal sample names information from [sample_shortnames.py](https://github.com/vukasinmilosevic/Fiducial_XS/blob/CMSSW_10_X_Combine/FidXS_13TeV_2018_80X_preM19_newBinning_preApp/sample_shortnames.py) used in `LoadData_${year}.py` (e.g. [LoadData_2018.py](https://github.com/vukasinmilosevic/Fiducial_XS/blob/CMSSW_10_X_Combine/FidXS_13TeV_2018_80X_preM19_newBinning_preApp/https://github.com/vukasinmilosevic/Fiducial_XS/blob/CMSSW_10_X_Combine/FidXS_13TeV_2018_80X_preM19_newBinning_preApp/LoadData_2018.py)). Signal samples are slimmed using the macro [slimNtuple.C](https://github.com/qyguo/WoW/blob/VM_add_data_and_miss_wght/slimNtuple.C) (by setting `isSignal` and `isMC` to `true`) before running this step. Paths to the slimmed samples should be appended in [datapaths_full.py](https://github.com/vukasinmilosevic/Fiducial_XS/blob/CMSSW_10_X_Combine/FidXS_13TeV_2018_80X_preM19_newBinning_preApp/datapaths_full.py). These corrections factors are computed for different production modes of Higgs per year.  The commandline is as follows e.g. for inclusive case and for year `2018` for different decay channels:
```
nohup python -u efficiencyFactors.py -l -q -b --obsName="mass4l" --obsBins="|105.0|140.0|" -c "4mu"  --year="2018" >& effs_mass4l_4mu_2018.log &
nohup python -u efficiencyFactors.py -l -q -b --obsName="mass4l" --obsBins="|105.0|140.0|" -c "4e"  --year="2018" >& effs_mass4l_4e_2018.log &
nohup python -u efficiencyFactors.py -l -q -b --obsName="mass4l" --obsBins="|105.0|140.0|" -c "2e2mu"  --year="2018" >& effs_mass4l_2e2mu_2018.log &
nohup python -u efficiencyFactors.py -l -q -b --obsName="mass4l" --obsBins="|105.0|140.0|" -c "4l"  --year="2018" >& effs_mass4l_4l_2018.log &
```
Output of this step is stored in `datacardsInputs_${year}`  directory dumped in the form of dictionaries in a python file `inputs_sig_mass4l_${channel}.py` where `year` and `channel` can be `{4mu, 4e, 2e2mu, 4l}` and `{2016,2017,2018}` respectively. **Note:** For observables other than `mass4l`, channels can be `{4mu, 4e, 2e2mu}`. 

For the differential observables, the command lines are written in macro dedicated to each year e.g. [doAllEffs_channels_2018.sh](https://github.com/vukasinmilosevic/Fiducial_XS/blob/CMSSW_10_X_Combine/FidXS_13TeV_2018_80X_preM19_newBinning_preApp/doAllEffs_channels_2018.sh) and can be run as:
```
sh doAllEffs_channels_2016.sh
sh doAllEffs_channels_2017.sh
sh doAllEffs_channels_2018.sh
```
**Note:** The `efficiencyFactors.py` script can additionally produce fits for Higgs signal and fake components with additional arguments `--doFit --doPlots` to the command lines whose output fit plots in differential bins corresponding to the production modes of Higgs are stored in `Eff_plots_{year}/{obsName}` directory. Shape parameterization is currently the one extracted from rereco `ggH` samples which should be updated with new parameterization with UL samples. The script is updated to take into account new observables which can be run on UL samples. 

## Merging the channel outputs
Once the efficiencies, acceptances and other correction factors are computed per channel, then next step is to combine the channels' output to a single output file. This can be done using the a dedicated script [collectInputs.py](https://github.com/vukasinmilosevic/Fiducial_XS/blob/CMSSW_10_X_Combine/FidXS_13TeV_2018_80X_preM19_newBinning_preApp/collectInputs.py). This is used as follows:
```
python -u collectInputs.py --obsName="mass4l" --year="2018"
```
Output of above is `inputs_sig_mass4l.py` meant to exist in `datacardsInputs_2018`. This can be done for several observables and for all three years by using macros e.g. [collectInputs_2018.sh](https://github.com/vukasinmilosevic/Fiducial_XS/blob/CMSSW_10_X_Combine/FidXS_13TeV_2018_80X_preM19_newBinning_preApp/collectInputs_2018.sh):
```
sh collectInputs_2016.sh
sh collectInputs_2017.sh
sh collectInputs_2018.sh
```

## Interpolations of efficiencies and acceptances for `m(H)=125.38 GeV`
The centrally available samples are available corresponding to Higgs masses `124,125,126 GeV`. However, the cross section measurements are performed for `m(H)=125.38 GeV`. As recommended by `HComb` acceptances computed for `124,125,126 GeV` mass points are interpolated to extract the ones corresponding to `m(H)=125.38 GeV` to be used for the later steps of the measurements. This is done by the script [interpolate_differential_full.py](https://github.com/vukasinmilosevic/Fiducial_XS/blob/CMSSW_10_X_Combine/FidXS_13TeV_2018_80X_preM19_newBinning_preApp/interpolate_differential_full.py) with following commandlines:
```
nohup python -u interpolate_differential_full.py --obsName="mass4l" --obsBins="|105.0|140.0|"  --year="2018" >& full_interpolation_mass4l_2018.txt &
```
For the various observables in years, such interpolations can be done by following bash commands:
```
sh interpolate_differential_full_all_2016.sh
sh interpolate_differential_full_all_2017.sh
sh interpolate_differential_full_all_2018.sh
```
**Note:** Interpolations are done only for `ggH` production mode of Higgs. Since contribution of other production modes in Higgs production cross section is very minute, the acceptances and efficiencies corresponding to `m(H)=125 GeV` are also applicable for `m(H)=125.38 GeV`. 

# Computing the uncertainties for theory predictions in differential bins
This step is used to compute the pdf and QCD uncertainties in differential bins. This is gen-level computation and remains similar across the years. Hence, 2018 numbers can be used for either year or for full Run2 purposes. This is done by the script [getUnc_Unc.py](https://github.com/vukasinmilosevic/Fiducial_XS/blob/CMSSW_10_X_Combine/FidXS_13TeV_2018_80X_preM19_newBinning_preApp/getUnc_Unc.py).
**Note:** For N(jets) observable, currently the [getUnc_njets_Unc.py](https://github.com/vukasinmilosevic/Fiducial_XS/blob/CMSSW_10_X_Combine/FidXS_13TeV_2018_80X_preM19_newBinning_preApp/getUnc_njets_Unc.py) script is used; however, later we will merge it in the first macro. This step is done with following command line, e.g. for `mass4l` observable:
```
nohup python -u getUnc_Unc.py -l -q -b --obsName="mass4l" --obsBins="|105.0|140.0|" --year="2018" >& unc_mass4l_2018.unc &
```
For the various observables, [following macro](https://github.com/vukasinmilosevic/Fiducial_XS/blob/CMSSW_10_X_Combine/FidXS_13TeV_2018_80X_preM19_newBinning_preApp/doAllUnc_2018.sh) can be used:
```
sh doAllUnc_2018.sh
```
**Note:** Currently, we use `powheg` and `Madgraph5` (at `NLO`) and `NNLOPS` (at `NNLO`) samples to be used as theory predictions for the measurements.  
## Interpolations of the theory uncertainties for `m(H)=125.38 GeV`
Just like efficiencies and acceptances, the computed theory uncertainties are also required to be interpolated for `m(H)=125.38 GeV`. This is done by using the script [interpolate_differential_pred.py](https://github.com/vukasinmilosevic/Fiducial_XS/blob/CMSSW_10_X_Combine/FidXS_13TeV_2018_80X_preM19_newBinning_preApp/interpolate_differential_pred.py) and following commandline e.g. for `mass4l` observable:
```
nohup python -u interpolate_differential_pred.py --obsName="mass4l" --obsBins="|105.0|140.0|"  --year="2018" >& pred_interpolation_mass4l_2018.txt &
```
For several observables in differential bins following macro can be used:
```
sh interpolate_differential_pred_all_2018.sh
```

**Note:** Since `NNLOPS` samples are not currently available for several mass points; therefore, `NNLOPS` theory uncertainties are scaled using `ggH` scaling factor as done here in the [script](https://github.com/vukasinmilosevic/Fiducial_XS/blob/CMSSW_10_X_Combine/FidXS_13TeV_2018_80X_preM19_newBinning_preApp/interpolate_differential_pred.py#L103). Also the Madgraph5 numbers currently correspond to 125 GeV mass point. It can be included in the macro once its strategy to interpolate for 125.38 GeV is clarified. 