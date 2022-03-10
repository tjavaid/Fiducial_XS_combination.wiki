## Preparing the datacards and workspace 
Corresponding to each `channel`, the datacards are updated with the corresponding `qqZZ`, `ggZZ` and `Z+X` background yields in `rate` line of the datacard. The yield is same for inclusive (single-binned) and differential (multi-binned) datacards corresponding to a decay channel. 
The yields are extracted for each year using the script `HZZPlots_80X_combine_{year}.py` in `rates_{year}` directory which takes as input the background sample information and their paths in `LoadData.py` in each year's directory. For 2018, it is run in `rates_2018` as:
```
python HZZPlots_80X_combine_2018.py
```
This is run for `mass4l` observable and its yields can also be used for differential observables' datacards. Output of this step are *txt files for each channel with the `qqZZ`, `ggZZ` and `Z+X` background yields.

Additionally, the values of the nuisances as can be seen in the [datacard](https://github.com/vukasinmilosevic/Fiducial_XS/blob/CMSSW_10_X_Combine/FidXS_13TeV_2018_80X_preM19_newBinning_preApp/xs_125.0_1bin_2018/hzz4l_2e2muS_13TeV_xs_inclusive_bin0.txt) e.g. `CMS_eff_m` currently corresponds to `rereco` and should be changed when moving to `UL`. 
**Note**: Nuisances `QCDscale_ggVV`,`QCDscale_VV`,`pdf_gg`, `pdf_qqbar` and `kfactor_ggzz` are correlated among the `channels` and `years` would be same in the datacards as long as center of mass energy is same.

In the [createXSWorkspace.py](https://github.com/vukasinmilosevic/Fiducial_XS/blob/CMSSW_10_X_Combine/FidXS_13TeV_2018_80X_preM19_newBinning_preApp/createXSworkspace.py#L144-L283) script takes as input the information about Higgs `shape pararmeterization` corresponding to a decay channel and `year`. Currently, these correspond to `rereco` samples which should be updated wit `UL` params. Further for the `observed` cross section in the workspace, this script requires as input data file produced after running [createdata.C](https://github.com/vukasinmilosevic/Fiducial_XS/blob/CMSSW_10_X_Combine/FidXS_13TeV_2018_80X_preM19_newBinning_preApp/createdata.C) which mainly requires `passedFullSelection` on the observables.
 
## Running for final measurement (with toy data)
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
**Note**: The theory predictions for Madgraph5 currently correspond to 125 GeV mass point. Should be updated to 125.38 GeV in final plotting macro e.g. [here](https://github.com/vukasinmilosevic/Fiducial_XS/blob/4ed25d31d5cd36456523c4708e380f3b349813b1/FidXS_13TeV_2018_80X_preM19_newBinning_preApp/producePlots.py#L318) once the interpolation strategy is clarified as discussed earlier. 

## Running for final measurement (with observed data)
To run for the final measurement with observed data, in above command lines, the argument `--calcSys` is replaced with `--unblind`, e.g. for `mass4l` observable for `2018` : 

```
nohup python -u runHZZFiducialXS.py --obsName="mass4l" --obsBins="|105.0|140.0|"  --unblind --era="2018"  >& log_mass4l_2018.txt &
```

Similarly, the commandlines can be modified for other observables accordingly. 

### channel wise inclusive XS plotter 
The inclusive cross section can simultaneously be plotted in different channels i.e. `4l`,`2e2mu`,`4mu` and `4e` for individual `year` and as well for full Run2 by using the following scrip and command lines (with and without `log` scale):

```
nohup python -u producePlots_mass4l_comb.py -l -q -b --obsName="mass4l" --obsBins="|105.0|140.0|" --unfoldModel="SM_125" --theoryMass="125.38"  >&  final_plots_only_mass4l_combine.log &
nohup python -u producePlots_mass4l_comb.py -l -q -b --obsName="mass4l" --obsBins="|105.0|140.0|" --unfoldModel="SM_125" --theoryMass="125.38"  --setLog >&  final_plots_only_mass4l_combine_log.log &
```
Inputs to above script are provided in [lines](https://github.com/vukasinmilosevic/Fiducial_XS/blob/CMSSW_10_X_Combine/FidXS_13TeV_2018_80X_preM19_newBinning_preApp/producePlots_mass4l_comb.py#L70-L94) which are the output of individual year cross sections and full Run2 combination stored in `resultsXS_mass4l_{v2/v3}_{year}.py` for individual year and `resultsXS_mass4l_{v2/v3}.py` for full Run 2 respectively. Before running this, it is required to run the measurement for each `year` and then for Full Run 2, e.g. by following commands:
```
nohup python -u runHZZFiducialXS.py --obsName="mass4l" --obsBins="|105.0|140.0|"  --calcSys --era="2016"  >& log_mass4l_2016.txt &
nohup python -u runHZZFiducialXS.py --obsName="mass4l" --obsBins="|105.0|140.0|"  --calcSys --era="2017"  >& log_mass4l_2017.txt &
nohup python -u runHZZFiducialXS.py --obsName="mass4l" --obsBins="|105.0|140.0|"  --calcSys --era="2018"  >& log_mass4l_2018.txt &
nohup python -u runHZZFiducialXS.py --obsName="mass4l" --obsBins="|105.0|140.0|"  --calcSys --era="Full"  >& log_mass4l_Full.txt &
```
For `observed` measurement, `--calcSys` is replaced with `--unblind` in above commandlines.


### Plotting the observed inclusive cross section as function of Center of mass energies (only for observed cross section)
Inclusive cross section can be plotted as function center of mass energies i.e. at `7TeV`, `8TeV` and `13TeV` by following plotter:
```
python plot_XS_vs_sqrts_Paper.py
```

In this script the, cross sections and the uncertainties are hard-coded and for `13TeV`, it is to be taken from `inclusive` measurement done with full Run2 as described in previous step. 
**Note**: The theory cross sections at `12TeV` and `14TeV` are available for `125 GeV` and are scaled with ratio of `ggH` acceptance at `125.38GeV` to acceptance at `125 GeV`. The corresponding uncertainties are scaled with ratio of `NNLOPS` uncertainty at `125.38 GeV` to the one at `125 GeV`.

### Plotting the impacts
Impact plots for the differential observables can be plotted in the differential bins to see the impact of `nuisances` on the measured cross section. This can be done by running the respective `macros` in the `impacts` [directory](https://github.com/vukasinmilosevic/Fiducial_XS/tree/CMSSW_10_X_Combine/FidXS_13TeV_2018_80X_preM19_newBinning_preApp/impacts). For example for `mass4l`:
```
sh impacts_125pt38_mass4l.sh
```
This will produce the impact plots for `toy` data. For the the `observed` data, in the respective macro, `-D toy_asimov --expectSignal 1` can be changed to `-D data_obs` and be run to see the impact plots.
