# PyCBC Offline multi-ifo search with coherent followup

Note that this page is _publicly viewable_ so should not be used to record sensitive or confidential information.

## Context
PyGRB is a matched-filtering search that looks for CBC signals associated with short duration gamma-ray bursts (GRBs). Currently the code is a mixture of PyCBC and lalapps_cohPTF_inspiral. We are working to fully integrate PyGRB into PyCBC, which will allow us to use optimised PyCBC code to speed up our analysis. 

## Development 
We are making a coherent matched-filtering executable, called pycbc_multi_inspiral. Development work is in this repo https://github.com/idorrington92/pycbc/tree/coherent_mfilter . The plan is to first develop an executable to calculate the coherent SNR for a single sky point (a lot of progress has already been made towards achieving this), then to make it loop over a sky patch, and finally to add time slides. 

