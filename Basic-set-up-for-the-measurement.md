# Introduction
Code is updated to do the measurements in CMSSW_10_2_13, a CC7 release, w.r.t HIG-19-001 which was done with CMSSW_8_1_0 (the then recommended release to use [combine tool](https://cms-analysis.github.io/HiggsAnalysis-CombinedLimit/) ). Dedicated physics models for fiducial measurements are additionally used to run combine tool since they are not currently integrated with Higgs Combine package. 

# Set-up
The basic set-up to run the measurements can be obtained as follows:

```
export SCRAM_ARCH=slc7_amd64_gcc700
cmsrel CMSSW_10_2_13
cd CMSSW_10_2_13/src
cmsenv
git clone https://github.com/cms-analysis/HiggsAnalysis-CombinedLimit.git HiggsAnalysis/CombinedLimit
cd HiggsAnalysis/CombinedLimit
```
 Update to a recommended tag - currently the recommended tag is v8.2.0: see [release notes](https://github.com/cms-analysis/HiggsAnalysis-CombinedLimit/releases/tag/v8.2.0).
```
cd $CMSSW_BASE/src/HiggsAnalysis/CombinedLimit
git fetch origin
git checkout v8.2.0
scramv1 b clean; scramv1 b # always make a clean build
```
Once the the release is compiled. Then take the combine version of code:
```
cd $CMSSW_BASE/src/
git clone -b CMSSW_10_X_Combine git@github.com:vukasinmilosevic/Fiducial_XS.git
```
One additional set of models is needed in order to run the combine step. The models are currently plugged into combine package explicitly as:
```
cp /afs/cern.ch/user/v/vmilosev/public/HZZ4l_models/* $CMSSW_BASE/src/HiggsAnalysis/CombinedLimit/python/
```