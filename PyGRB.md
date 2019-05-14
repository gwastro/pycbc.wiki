# PyCBC multi-ifo coherent followup

Note that this page is _publicly viewable_ so should not be used to record sensitive or confidential information.

## Context
PyGRB is a matched-filtering search that looks for CBC signals associated with short duration gamma-ray bursts (GRBs). Currently the workflow uses a mixture of PyCBC and lalapps_cohPTF executable. We are working to fully integrate PyGRB into PyCBC. This will allow us to use optimised PyCBC code to speed up our analysis and to drop the maintenance of lalapps_cohPTF. 

## Development 
We are making a coherent matched-filtering executable, called pycbc_multi_inspiral. Development work is in the fork repositories https://github.com/idorrington92/pycbc/tree/coherent_mfilter and https://github.com/a-r-williamson/pycbc/tree/coherent_mfilter. The plan is to first develop an executable to calculate the coherent SNR for a single sky point (a lot of progress has already been made towards achieving this), then to make it loop over a sky patch, and finally to add time slides. The postprocessing, which is very memory consuming, will be rewritten so that it uses hdf5 files, rather than xml ones.

## To-Do
| Issue | description | Assigned to | Status |
|---|---|---|---|
| Frame filelist must be a list of GWFs | Cache file functionality to be removed at some point in the nearish future | ? | Not started |
| Remove precessing stuff from event manager | If we are sure we don't want precessing stuff, then there is no point event manager storing these values, so we should remove them. | Iain | Waiting for objections to removing this code |
| Add chisq cut | At the moment the power chisq is calculated and saved but no cut is made | Iain | Not started |
| Add other chisq tests | At the moment we only use the power chisq test. pycbc_multi_inspiral is (in theory) able to calculate the other chisq values if it is given the correct options (though this has not been tested). But at the moment the workflow generation script does not give it these values | Iain | Not started | 
| Find a new reweighted SNR | We are now using single detector chisq tests rather than coherent chisq. This means we need a new way of calculating the reweighted SNR. | Iain with help from Ian and Steve and anyone else who has a bright idea | Started this in the reweighted-snr-dev in Iain's git. | 
| Circularly polarised coherent SNR | This requires a new function to replace the current projection matrix function. It needs find two matricies (left and right polarised), so will then require changes later in the code to apply both of these matrices. | Iain | Not started | 
| Search over sky grid | At the moment we can only search over one sky point. | Tito agreed to this about 18 months ago, and I think did some work on it. Not sure how far he got. | Iain has made the output file event ids to be sky grid/time slide friendly by making functionality to not save multiple single ifo triggers when they are repeated due to sky grid/time slide | 
| Time slides | We need to implement long and short time slides. This will require changes to event manager: Keep track of which time slide we are on and to treat events from a different time slide as separate events | Iain | Not started - except for the event id stuff mentioned above. | 
| xml to hdf | Changing the postprocessing to use hdf instead of xml to speed things up. | Duncan | Started | 
| Postprocessing and webpage work | Ask Francesco, I can't remember | Francesco and his student | Don't know | 
| Make work with injections | At the moment injection runs are too slow. Need to implement the pycbc injfilterrejector stuff to make it go faster. | Iain | Works when run on head node. Testing it for a full analysis now. |