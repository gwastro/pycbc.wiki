# PyCBC multi-ifo coherent followup

Note that this page is _publicly viewable_ so should not be used to record sensitive or confidential information.

## Context
PyGRB is a matched-filtering search that looks for CBC signals associated with short duration gamma-ray bursts (GRBs). Currently the workflow uses a mixture of PyCBC and lalapps_cohPTF executable. We are working to fully integrate PyGRB into PyCBC. This will allow us to use optimised PyCBC code to speed up our analysis and to drop the maintenance of lalapps_cohPTF. 

A flowchart of the PyGRB workflow can be seen [here](https://geo2.arcca.cf.ac.uk/~c1551011/thesis_plots/pygrb_flowchart.png).

## Development 
We are making a coherent matched-filtering executable, called pycbc_multi_inspiral. The plan is to first develop an executable to calculate the coherent SNR for a single sky point (now finished), then to make it loop over a sky patch, and finally to add time slides. The postprocessing, which is very memory consuming, will be rewritten so that it uses hdf5 files, rather than xml ones. We will also start using PyCBC style webpages for the output. 

## To-Do
| Issue | description | Assigned to | Status |
|---|---|---|---|
| Frame filelist must be a list of GWFs | Cache file functionality to be removed at some point in the nearish future | ? | Not started |
| Remove precessing stuff from event manager | If we are sure we don't want precessing stuff, then there is no point event manager storing these values, so we should remove them. | Iain | Waiting for objections to removing this code |
| Add chisq cut | At the moment the power chisq is calculated and saved but no cut is made. This should be added in post-processing so that we can make the cuts plots on the webpage. | Iain | Not started |
| Add other chisq tests | At the moment we only use the power chisq test. pycbc_multi_inspiral is (in theory) able to calculate the other chisq values if it is given the correct options (though this has not been tested). But at the moment the workflow generation script does not give it these values | Iain | Not started | 
| Find a new reweighted SNR | We are now using single detector chisq tests rather than coherent chisq. This means we need a new way of calculating the reweighted SNR. | Iain | First attempt pushed to master | 
| Circularly polarised coherent SNR | This requires a new function to replace the current projection matrix function. It needs find two matricies (left and right polarised), so will then require changes later in the code to apply both of these matrices. | Iain | Not started | 
| Search over sky grid | At the moment we can only search over one sky point. | Tito agreed to this about 18 months ago, and I think did some work on it. Not sure how far he got. | Iain has made the output file event ids to be sky grid/time slide friendly by making functionality to not save multiple single ifo triggers when they are repeated due to sky grid/time slide | 
| Time slides | We need to implement long and short time slides. This will require changes to event manager: Keep track of which time slide we are on and to treat events from a different time slide as separate events. Also requires changes to trig cluster, trig combiner, inj cluster, and inj combiner. | Iain (and maybe Duncan) | Not started - except for the event id stuff mentioned above. | 
| xml to hdf | Changing the postprocessing to use hdf instead of xml to speed things up. | Duncan | Trig combiner and trig cluster have been done (though they will not work for timeslides). Inj finder and inj combiner to be done soon. | 
| Postprocessing and webpage work. Includes writing the workflow. | Switch to PyCBC style webpage and webpage generation. | Francesco and his student Gino | [WIP](https://github.com/ginoContestabile/pycbc/tree/pygrb_pp_rewrite) | 
| Make work with injections | At the moment injection runs are too slow. Need to implement the pycbc injfilterrejector stuff to make it go faster. | Iain | Done |
| Make new plotting codes work for new filtering output | This is partly just converting xml to hdf5, but also the new output has different statistics. The coherent chi2 tests are gone for example. | Tessa/Cam | Starting soon |
| Rewrite injection code | These should use hdf5 and generally not be so ad hoc. We should get rid of inspinj, em filter, jitter sky loc, and align spin codes and replace with one executable that makes suitable injections for a GRB search | Needs a volunteer | Not started |
| Rewrite efficiencies codes | Need to use hdf5 | Needs a volunteer | Not started |

## Results webpage
There are 6 executables used in the PyGRB post-processing:
1. [pylal_cbc_cohptf_sbv_plotter](https://github.com/gwastro/pycbc-pylal/blob/master/bin/pylal_cbc_cohptf_sbv_plotter)
1. [pylal_cbc_cohptf_injcombiner](https://github.com/gwastro/pycbc-pylal/blob/master/bin/pylal_cbc_cohptf_injcombiner)
1. [pylal_cbc_cohptf_injfinder](https://github.com/gwastro/pycbc-pylal/blob/master/bin/pylal_cbc_cohptf_injfinder)
1. [pylal_cbc_cohptf_trig_cluster](https://github.com/gwastro/pycbc-pylal/blob/master/bin/pylal_cbc_cohptf_trig_cluster)
1. [pylal_cbc_cohptf_trig_combiner](https://github.com/gwastro/pycbc-pylal/blob/master/bin/pylal_cbc_cohptf_trig_combiner)
1. [pylal_cbc_cohptf_efficiency](https://github.com/gwastro/pycbc-pylal/blob/master/bin/pylal_cbc_cohptf_efficiency)

Francesco and Gino are working on the first one, Duncan is rewriting 2-5, and the 6th one can be tackled at the end. The intention is to abandon PyLAL, moving everything to pycbc.

pylal_cbc_cohptf_sbv_plotter produces many plots and the results webpage.  Since it had many lines of code that were repeated over and over, we began by writing two functions, one for timeseries plots and one for “scatter plots,” we removed the repeated lines of code and we called the two functions instead.  Right now we are relying on those two functions and creating single pycbc executables for individual plots (actually in some cases they generate 2: a zoomed in version and a standard version of the same plot).  While we do this, we are writing up a post-processing-only workflow generator that calls each executable and then collects all the plots in a pycbc style webpage ([e.g.](https://geo2.arcca.cf.ac.uk/~spxfp1/LVC/new_pygrb_webpage_workflow/)).  Therefore, once we are done writing all the plotting executables, we will have a post-processing workflow generator that can be pasted at the end of the online/offline GRB workflow generators.

All this is happening on https://github.com/ginoContestabile/pycbc/tree/pygrb_pp_rewrite.  For now, we are gathering the exectuables in pycbc/bin/pygrb and all utils in pycbc/results/pygrb_plotting_utils.py.  Once we are done, we can move things around to better places.

The work Duncan is about to complete will essentially change the input that all these plotting scripts need to handle (from xml to hdf5 format).  So what it would make sense for Cameron and/or Tessa to do, once Duncan is done, is to rewrite things like lines 85 to 157 of https://github.com/ginoContestabile/pycbc/blob/pygrb_pp_rewrite/bin/pygrb/pycbc_pygrb_plot_coh_coinc.  This is where all the input is read by one of the new plotting scripts (right now those lines are copied and pasted around, as it didn’t make sense to touch them much before the switch to hdf5).  You should redesign those lines so that they can read the new hdf5 files, and so that they call functions and use classes to be placed in pycbc/results/pygrb_plotting_utils.py.  Note that you will have to adjust the class defined in https://github.com/ginoContestabile/pycbc/blob/pygrb_pp_rewrite/pycbc/results/pygrb_plotting_utils.py#L106.

Duncan and Gino will more or less finish at the same time.  We should then merge their work, so that Cameron and Tessa can kick-start their tasks.  And finally, after that, we can move on to pylal_cbc_cohptf_efficiency.

For the record, there are PyLAL dependencies here and there in PyGRB that we have to kill eventually.  In gwastro/pycbc/master we have:
* pycbc/results/legacy_grb.py: from pylal import antenna
* bin/pycbc_fit_sngl_trigs: from pylal import SnglInspiralUtils as sniuls
* bin/pygrb/pycbc_make_grb_summary_page: from pylal import grbsummary,rate,antenna,git_version
* bin/pygrb/pycbc_make_offline_grb_workflow: from pylal import pygrb_cohptf_pp

In ginoContestabile/pycbc/pygrb_pp_rewrite/bin/pygrb/* we have:
* from pylal import MultiInspiralUtils
* from pylal.dq import dqSegmentUtils
* from pylal.coh_PTF_pyutils import get_bestnr, calculate_contours, readSegFiles, get_det_response
* from pylal import SimInspiralUtils,MultiInspiralUtils,plotutils,git_version
* from pylal.dq import dqSegmentUtils,dqHTMLUtils
* from pylal.coh_PTF_pyutils import get_bestnr, readSegFiles, get_f_resp, sim_inspiral_get_theta # makePaperPlots

Some of these will be removed naturally when switching to reading in hdf5 files instead of xml ones.