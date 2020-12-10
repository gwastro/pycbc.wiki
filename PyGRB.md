# PyCBC multi-ifo coherent followup

**Note**: this page is _publicly viewable_ so should not be used to record sensitive or confidential information.

## Context
PyGRB is a matched-filtering search that looks for CBC signals associated with short duration gamma-ray bursts (GRBs). Currently the workflow uses a mixture of PyCBC and lalapps_cohPTF executables, as well as parts of PyLAL during the post-processing.  A flowchart of the PyGRB workflow can be seen [here](https://github.com/gwastro/pycbc/files/5261117/pyGRB_workflow.pdf) (from p.85 of [Iain's thesis](http://orca.cf.ac.uk/128124/1/2019DorringtonIPhD.pdf)).

## Objective
We are working to fully integrate PyGRB into PyCBC by **April 2021**. This will allow us to use optimised PyCBC code to speed up our analysis, pick up any new feature introduced in PyCBC, and to drop the maintenance of lalapps_cohPTF and PyLAL. 

## Development 
There are two main parts to the development, and they are largely independent.  One is to make a [**coherent matched-filtering executable**](https://github.com/gwastro/pycbc/wiki/PyGRB#pycbc_multi_inspiral-tasks).   Work in this direction has started and the new executable is called pycbc_multi_inspiral. There three steps involved:
1. develop an executable to calculate the coherent SNR for a single sky point (now finished, by Iain);
2. make it loop over a sky patch;
3. and finally to add time slides.

The second area of development deals with the [**postprocessing** and the **output webpages**](https://github.com/gwastro/pycbc/wiki/PyGRB#post-processing-and-results-webpage).  The former is very memory consuming and will be rewritten so that it uses hdf5 files, rather than xml ones; further, we will migrate to PyCBC style output webpages. 

**First milestone christmas 2020**: Integrate new post processing with pycbc_multi_inspiral to produce a webpage for a simpler use case: short timeslides with one sky point and injections.

## pycbc_multi_inspiral Tasks
Tasks necessary for the first milestone are in bold. 
| Issue | Description | Assigned to | Status |
|---|---|---|---|
| **Time slides** | Short and long timeslides need to be implemented. Short slides by end of November. This will require changes to event manager: keep track of which time slide we are on and to treat events from a different time slide as separate events. Also requires changes to trig cluster, trig combiner, inj cluster, and inj combiner. | Tessa | Preliminary work has started for short slides in [pycbc_multi_inspiral_slides](https://github.com/tcarver1234/pycbc/blob/timeslides/bin/pycbc_multi_inspiral_slides). [#3467](https://github.com/gwastro/pycbc/issues/3467)| 
| **Find a new reweighted SNR** | We are now using single detector chisq tests rather than coherent chisq. This means we need a new way of calculating the reweighted SNR. | Jam/(Tom) | First attempt pushed to master. [#3466](https://github.com/gwastro/pycbc/issues/3466)| 
| **Make work with injections** | At the moment injection runs are too slow. Need to implement the pycbc injfilterrejector stuff to make it go faster. | Iain | Done |
| **Rewrite injection code** | These should use hdf5 and generally not be so ad hoc. We should get rid of inspinj, em filter, jitter sky loc, and align spin codes and replace with one executable that makes suitable injections for a GRB search: piggy back on [pycbc_create_injections](https://github.com/gwastro/pycbc/blob/master/bin/pycbc_create_injections) and [pycbc_hdf5_splitbank](https://github.com/gwastro/pycbc/blob/master/bin/pycbc_hdf5_splitbank)| Andrew/Steve | Not started. [#3468](https://github.com/gwastro/pycbc/issues/3468)|
| Search over sky grid | At the moment we can only search over a single sky point. pycbc_multi_inspiral will need to loop over a sky patch. Not critical for first milestone. | Tessa | functions which accept grid of objects have been written, need to be implemented in main script [wiki](https://github.com/tcarver1234/pycbc/wiki/Pygrb_Grid)| 
| Circularly polarised coherent SNR | This requires a new function to replace the current projection matrix function. It needs to find two matricies (left and right polarised), so will then require changes later in the code to apply both of these matrices. Will be less sensitive but not necessary for first milestone. | Jam/(Tom)/Andrew | Not started | 
| Frame filelist must be a list of GWFs | Cache file functionality to be removed. Can run with cache (so not urgent for first milestone). | -- | Not started |
| Remove precessing stuff from event manager | If we are sure we do not want precessing stuff, then there is no point event manager storing these values, so we should remove them. Steve: yes remove as never used and unlikely to be used (new ideas about how to do a precessing search would requrie a re-write). | -- | Not started. |
| Add other chisq tests | At the moment we only use the power chisq test. pycbc_multi_inspiral is (in theory) able to calculate the other chisq values if given the correct options (untested).  At the moment, however, the workflow generation script does not give it these values. Steve: New pycbc chi-sq calc would no longer be a bottle neck, but would be good to check that pygrb has no potential speed up by using these cheaper cuts. | -- | Not started. Is it worth keeping the other cuts? |  

## Post-processing and Results Webpage
There are 6 executables used in the PyGRB post-processing:
1. [pylal_cbc_cohptf_sbv_plotter](https://github.com/gwastro/pycbc-pylal/blob/master/bin/pylal_cbc_cohptf_sbv_plotter)
1. [pylal_cbc_cohptf_injcombiner](https://github.com/gwastro/pycbc-pylal/blob/master/bin/pylal_cbc_cohptf_injcombiner)
1. [pylal_cbc_cohptf_injfinder](https://github.com/gwastro/pycbc-pylal/blob/master/bin/pylal_cbc_cohptf_injfinder)
1. [pylal_cbc_cohptf_trig_cluster](https://github.com/gwastro/pycbc-pylal/blob/master/bin/pylal_cbc_cohptf_trig_cluster)
1. [pylal_cbc_cohptf_trig_combiner](https://github.com/gwastro/pycbc-pylal/blob/master/bin/pylal_cbc_cohptf_trig_combiner)
1. [pylal_cbc_cohptf_efficiency](https://github.com/gwastro/pycbc-pylal/blob/master/bin/pylal_cbc_cohptf_efficiency)

Francesco and Gino worked on the first one, Duncan rewrite 2-5; the 6th is the last one that needs.  Once again, the intention is to abandon PyLAL, moving everything to PyCBC.

* pylal_cbc_cohptf_sbv_plotter produces many plots and the results webpage.  Since it had many lines of code that were repeated over and over, the first step was to write two functions, one to handle timeseries plots and one to handle “scatter plots:” the repeated lines of code were then removed and replaced by calls to the two functions.  Now we rely on those two functions and have single PyCBC executables that can produce families of plots (e.g., a zoomed in version and a standard version of the same plot, or the single IFO timeseries, etc.).  In parallel, a post-processing-only workflow generator is being written: this calls each executable and then collects all the plots in a pycbc style webpage ([e.g.](https://ligo.gravity.cf.ac.uk/~francesco.pannarale/raven_public_html/LVC/new_pygrb_webpage/)).  Once all the plotting executables are rewritten, this post-processing workflow generator can be pasted at the end of the online/offline GRB workflow generators.  For now, the exectuables are placed in pycbc/bin/pygrb and all utils in pycbc/results/pygrb_plotting_utils.py.  Once we are done, we can move things around to better places.
* The work completed by Duncan changes the input that all these plotting scripts need to handle from xml to hdf5 format.  The next step is to rewrite things like lines 85 to 157 of https://github.com/ginoContestabile/pycbc/blob/pygrb_pp_rewrite/bin/pygrb/pycbc_pygrb_plot_coh_coinc (presumably this referred to what are now, say, lines 102-124 of [this script](https://github.com/gwastro/pycbc/blob/master/bin/pygrb/pycbc_pygrb_plot_coh_ifosnr)).  This is where all the input is read by one of the new plotting scripts (right now those lines are copied and pasted around, as it did not make sense to touch them much before the switch to hdf5).  The lines should be redesigned so that they can read the new hdf5 files, and so that they call functions and use classes to be placed in pycbc/results/pygrb_plotting_utils.py.  Note that the class defined in https://github.com/gwastro/pycbc/blob/master/pycbc/results/pygrb_plotting_utils.py#L191 will need to be adjusted.
* How do we merger work by Duncan and Francesco/Gino: do we want to have a transition period in which xml is still admitted?  This would allow us to carry out tests on old runs.  Do we wnat to tackle pylal_cbc_cohptf_efficiency and then enable hdf5, or vice versa?

There are PyLAL dependencies here and there in PyGRB that we have to kill eventually.  In gwastro/pycbc/master we have:
* pycbc/results/legacy_grb.py: from pylal import antenna
* bin/pycbc_fit_sngl_trigs: from pylal import SnglInspiralUtils as sniuls
* bin/pygrb/pycbc_make_grb_summary_page: from pylal import grbsummary,rate,antenna,git_version
* bin/pygrb/pycbc_make_offline_grb_workflow: from pylal import pygrb_cohptf_pp

In gwastro/pycbc/master/pycbc/bin/pygrb/* we have:
* from pylal import MultiInspiralUtils
* from pylal.dq import dqSegmentUtils
* from pylal.coh_PTF_pyutils import get_bestnr, calculate_contours, readSegFiles, get_det_response
* from pylal import SimInspiralUtils,MultiInspiralUtils,plotutils,git_version
* from pylal.dq import dqSegmentUtils,dqHTMLUtils
* from pylal.coh_PTF_pyutils import get_bestnr, readSegFiles, get_f_resp, sim_inspiral_get_theta # makePaperPlots

Some of these will be removed naturally when switching to reading in hdf5 files instead of xml ones.

### Tasks
Tasks necessary for the first milestone are in bold. 
| Issue | Description | Assigned to | Status |
|---|---|---|---|
| **xml to hdf** | Switch from hdf to xml in the post-processing. | Duncan | Done | 
| **Add chisq cut** | At the moment the power chisq is calculated and saved but no cut is made. This should be added to the post-processing so that we can make the cuts plots on the webpage. Possibly sanity check on order of magnitude that there is no speed/memory save by making this cut in the pycbc_multi_inspiral. But post-processing with h5py should be fine. Easy to lift from post-processing to run time, so for the sake of first milestone stick with post-processing.| -- | Not started |
| **Rewrite pylal_inj_efficiency** | Remove pylal dependency by mid-November. Convert xml to hdf5. Make work with the new output and statistics. | Francesco and Cam | [WIP](https://github.com/millsjc/pycbc/blob/pylal-be-gone/bin/pygrb/pylal_cbc_cohptf_efficiency) |
| **Make new plotting codes work for new filtering output** | This is partly just converting xml to hdf5, but also the new output has different statistics. The coherent chi2 tests are gone for example. | Francesco/Cam | To be started once `pylal_inj_efficiency` is rewritten. |
| **Postprocessing and webpage work (includes updating the workflow generator).** | Switch to PyCBC style webpage and webpage generation, abandon PyLAL. | Francesco, Cam (previous contributions from Gino), Michael, Nathan | [WIP](https://github.com/gwastro/pycbc/wiki/PyGRB#post-processing-and-results-webpage) | 
| Tools developed outside the workflow | Need to include these consistently in the workflow (e.g., Andrew's new plots, Michael's missed injection follow up, etc.) | Cam, Francesco, Michael, and Nathan? | Not started |

## Telecons

**3 Dec 2020**
* Attendance: Francesco, Hideyuki, Jam, Patrick, Philippe, Ryan, Samuel, Tessa
* **We will host this call at 2 PM GMT until the end of the year**. Francesco will set up a new poll for the first half of 2021.
* Tessa: I set up repo for end-to-end test runs; contains a very reduced template bank and a few GRBs from O3a.
* Timeslides and skyloc fine with Tessa and Cam, but not the rest: Tessa will update the tables in this wikipage accordingly.
* Cameron has started work on `pylal_inj_efficiency`.  Francesco committing to it too.
* Sam taking over from where Cam and Tessa leave.
* Next call: continue assigning tasks and outlining work to be done.
* 2 weeks from now: add a wikipage to your taks(s) and document work done and todo as much as possible.  Point to commits, lines of code, etc.
* Jam will inquire about picking up the two 2 SNR-related items.

**20 Sep 2020**
 * Tasks were discussed and prioritized. Task specific comments were added to the descriptions above. Other general remarks below. 
 * Steve: Overarching goal is to get a pipeline that runs and produce a webpage maybe for a single sky point with just short slides.
 * Francesco: pycbc_multi_inspiral does not support xml.
 * Patrick: split execs into “do calculations” and “make plots” so that different versions of the code can be compared.
 * Francesco: Yes this is the plan.
 * Francesco: would be good to work on the efficiency stuff now so that when we have the new executable can make a webpage.
 * Andrew: suggest development cycles with forks to implement a specific task and merge often.
 * The timeline is April 2021. Mid November goal: pylal efficiency gone. End of November: time slides. First milestone by Christmas 2020: get short timeslides with one sky point webpage working.

***Action items:***
* Create git issues for dev goals and milestones (Andrew)
* Circulate doodle poll for biweekly dev call to pycbc and grb+cbc (Patrick)