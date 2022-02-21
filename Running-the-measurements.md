# Efficiency and Acceptance computations
Efficiencies, acceptances and other factors (also associated uncertainties) are among the basic ingredients of the cross section measurements. These are computed in the predefined differential bins of an observable (single bin for inclusive case) with **[efficiencyFactors.py](https://github.com/vukasinmilosevic/Fiducial_XS/blob/CMSSW_10_X_Combine/FidXS_13TeV_2018_80X_preM19_newBinning_preApp/efficiencyFactors.py)** script. These corrections factors are computed per year corresponding to a channel.  The Command line is as follows e.g. for inclusive case and for year `2018`:
```
nohup python -u efficiencyFactors.py -l -q -b --obsName="mass4l" --obsBins="|105.0|140.0|" -c "4mu"  --year="2018" >& effs_mass4l_4mu_2018.log &
nohup python -u efficiencyFactors.py -l -q -b --obsName="mass4l" --obsBins="|105.0|140.0|" -c "4e"  --year="2018" >& effs_mass4l_4e_2018.log &
nohup python -u efficiencyFactors.py -l -q -b --obsName="mass4l" --obsBins="|105.0|140.0|" -c "2e2mu"  --year="2018" >& effs_mass4l_2e2mu_2018.log &
nohup python -u efficiencyFactors.py -l -q -b --obsName="mass4l" --obsBins="|105.0|140.0|" -c "4l"  --year="2018" >& effs_mass4l_4l_2018.log &
```
Output of this step is stored in datacardsInputs_`year` and dumped in the form of dictionaries in a python file (inputs_sig_mass4l_`channel`.py) where `year` and `channel` can be `{4mu, 4e, 2e2mu, 4l}` and `{2016,2017,2018}` respectively. **Note:** For observables other than `mass4l`, channels can be `{4mu, 4e, 2e2mu}`. 

For the differential observables, the command lines are written in macro dedicated to each year and can be run as:
```
sh doAllEffs_channels_2016.sh
sh doAllEffs_channels_2017.sh
sh doAllEffs_channels_2018.sh
```
## Merging the channel outputs

