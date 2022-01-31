# PyCBC multi-ifo coherent followup

**Note**: this page is _publicly viewable_ so should not be used to record sensitive or confidential information.

## Context
PyGRB is a matched-filtering search that looks for CBC signals associated with short duration gamma-ray bursts (GRBs). Currently the workflow uses a mixture of PyCBC and lalapps_cohPTF executables, as well as parts of PyLAL during the post-processing.  A flowchart of the PyGRB workflow can be seen [here](https://github.com/gwastro/pycbc/files/5261117/pyGRB_workflow.pdf) (from p.85 of [Iain's thesis](http://orca.cf.ac.uk/128124/1/2019DorringtonIPhD.pdf)).

## Objective
We are working to fully integrate PyGRB into PyCBC by **Early 2022**. This will allow us to use optimised PyCBC code to speed up our analysis, pick up any new feature introduced in PyCBC, and to drop the maintenance of lalapps_cohPTF and PyLAL, all in time for the next LVK observing runs.

## Development 
There are two main parts to the development, and they are largely independent.  One is to make a [**coherent matched-filtering executable**](https://github.com/gwastro/pycbc/wiki/PyGRB#pycbc_multi_inspiral-tasks).   Work in this direction has started and the new executable is called pycbc_multi_inspiral. There three steps involved:
1. develop an executable to calculate the coherent SNR for a single sky point (now finished, by Iain);
2. make it loop over a sky patch;
3. and finally to add time slides.

The second area of development deals with the [**postprocessing** and the **output webpages**](https://github.com/gwastro/pycbc/wiki/PyGRB#post-processing-and-results-webpage).  The former is very memory consuming and will be rewritten so that it uses hdf5 files, rather than xml ones; further, we will migrate to PyCBC style output webpages. 

**First milestone end of January 2021**: Integrate new post processing with pycbc_multi_inspiral to produce a webpage for a simpler use case: short timeslides with one sky point and injections.

## pycbc_multi_inspiral Tasks
Tasks necessary for the first milestone are in bold. 
| Issue | Description | Assigned to | Status |
|---|---|---|---|
| [**Time slides**](PyGRB-TimeSlides-SkyGrids-Development) | Short and long timeslides need to be implemented. Short slides by end of November. This will require changes to event manager: keep track of which time slide we are on and to treat events from a different time slide as separate events. Also requires changes to trig cluster, trig combiner, inj cluster, and inj combiner. | Erin, Max, Andrew | [Wiki](PyGRB-TimeSlides-SkyGrids-Development). Preliminary work has started for short slides in [pycbc_multi_inspiral_slides](https://github.com/tcarver1234/pycbc/blob/timeslides/bin/pycbc_multi_inspiral_slides). [#3467](https://github.com/gwastro/pycbc/issues/3467) work should be largely overlapping with skygrid [wiki](https://github.com/tcarver1234/pycbc/wiki/Pygrb_Grid)| 
| **Find a new reweighted SNR** | We are now using single detector chisq tests rather than coherent chisq. This means we need a new way of calculating the reweighted SNR. | Jam/(Tom) | First attempt pushed to master. [#3466](https://github.com/gwastro/pycbc/issues/3466)| 
| **Make work with injections** | At the moment injection runs are too slow. Need to implement the pycbc injfilterrejector stuff to make it go faster. | Iain | Done |
| **Rewrite injection code** | These should use hdf5 and generally not be so ad hoc. We should get rid of inspinj, em filter, jitter sky loc, and align spin codes and replace with one executable that makes suitable injections for a GRB search: piggy back on [pycbc_create_injections](https://github.com/gwastro/pycbc/blob/master/bin/pycbc_create_injections) and [pycbc_hdf5_splitbank](https://github.com/gwastro/pycbc/blob/master/bin/pycbc_hdf5_splitbank)| Andrew/Steve/Sam | Starting after Christmas break 2020. [#3468](https://github.com/gwastro/pycbc/issues/3468) [Wiki](https://github.com/gwastro/pycbc/wiki/PyGRB-Injection-Development)|
| Search over sky grid | At the moment we can only search over a single sky point. pycbc_multi_inspiral will need to loop over a sky patch. Not critical for first milestone. | Tessa | functions which accept grid of objects have been written, need to be implemented in main script [wiki](https://github.com/tcarver1234/pycbc/wiki/Pygrb_Grid)| 
| Circularly polarised coherent SNR | This requires a new function to replace the current projection matrix function. It needs to find two matricies (left and right polarised), so will then require changes later in the code to apply both of these matrices. Will be less sensitive but not necessary for first milestone. | Jam/(Tom)/Andrew | [Pull request 3599](https://github.com/gwastro/pycbc/pull/3599) | 
| Frame filelist must be a list of GWFs | Cache file functionality to be removed. Can run with cache (so not urgent for first milestone). | -- | Not started |
| Remove precessing stuff from event manager | If we are sure we do not want precessing stuff, then there is no point event manager storing these values, so we should remove them. Steve: yes remove as never used and unlikely to be used (new ideas about how to do a precessing search would requrie a re-write). | -- | Not started. |
| Add other chisq tests | At the moment we only use the power chisq test. pycbc_multi_inspiral is (in theory) able to calculate the other chisq values if given the correct options (untested).  At the moment, however, the workflow generation script does not give it these values. Steve: New pycbc chi-sq calc would no longer be a bottle neck, but would be good to check that pygrb has no potential speed up by using these cheaper cuts. | Jacob | This led to the discovery of an [issue](https://github.com/gwastro/pycbc/issues/3753) with the time delay application which causes incorrect chisq values. Work has been done [here](https://github.com/jakeb245/pycbc/blob/time-delay-test/bin/pycbc_multi_inspiral_new) to test a different application of time delay. Auto chisq also crashes if segment padding is used, which should also be fixed there (to be tested further). |  

## Post-processing and Results Webpage
There are 6 executables used in the PyGRB post-processing:
1. [pylal_cbc_cohptf_sbv_plotter](https://github.com/gwastro/pycbc-pylal/blob/master/bin/pylal_cbc_cohptf_sbv_plotter)
1. [pylal_cbc_cohptf_injcombiner](https://github.com/gwastro/pycbc-pylal/blob/master/bin/pylal_cbc_cohptf_injcombiner)
1. [pylal_cbc_cohptf_injfinder](https://github.com/gwastro/pycbc-pylal/blob/master/bin/pylal_cbc_cohptf_injfinder)
1. [pylal_cbc_cohptf_trig_cluster](https://github.com/gwastro/pycbc-pylal/blob/master/bin/pylal_cbc_cohptf_trig_cluster)
1. [pylal_cbc_cohptf_trig_combiner](https://github.com/gwastro/pycbc-pylal/blob/master/bin/pylal_cbc_cohptf_trig_combiner)
1. [pylal_cbc_cohptf_efficiency](https://github.com/gwastro/pycbc-pylal/blob/master/bin/pylal_cbc_cohptf_efficiency)

Francesco and Gino worked on the first one, Duncan rewrote 2-5; the 6th is the last one pending (Cameron and Francesco picked up this task and work is in progress [here](https://github.com/millsjc/pycbc/blob/pylal-be-gone/bin/pygrb/pylal_cbc_cohptf_efficiency)).  The goal is to abandon PyLAL, moving everything to PyCBC (this includes using hdf5 files rather than xml files).

* pylal_cbc_cohptf_sbv_plotter produces several plots and the results webpage.  Many lines of code were repeated multiple times.  The first step was to write an [executable](https://github.com/gwastro/pycbc/blob/master/bin/pygrb/pycbc_pygrb_plot_snr_timeseries) to handle SNR timeseries plots and a [function](https://github.com/gwastro/pycbc/blob/master/pycbc/results/pygrb_plotting_utils.py#L604) to handle scatter plots: the repeated lines of code were then replaced by appropriate calls to the latter function, while `pycbc_pygrb_plot_snr_timeseries` can be called at workflow level directly.  Indeed a [post-processing-only workflow generator](https://github.com/gwastro/pycbc/blob/master/bin/pygrb/pycbc_pygrb_pp_workflow) is being written progressively: this calls each executable and then collects all the plots in a pycbc style webpage ([e.g.](https://ligo.gravity.cf.ac.uk/~francesco.pannarale/LVC/new_pygrb_webpage_3/)).  Once all the plotting executables are rewritten, this post-processing workflow generator can be pasted at the end of the online/offline GRB workflow generators.  For now, the exectuables are placed in [pycbc/bin/pygrb](https://github.com/gwastro/pycbc/tree/master/bin/pygrb) and all utils in [pycbc/results/pygrb_plotting_utils.py](https://github.com/gwastro/pycbc/blob/master/pycbc/results/pygrb_plotting_utils.py).  **Note that some development work took place in Cam's [repo](https://github.com/millsjc/pycbc/tree/summary_page/bin/pygrb) but has not been pushed to master.**

* The work completed by Duncan changes the input that all these plotting scripts need to handle from xml to hdf5 format.  In order to glue work by Duncan and Francesco/Gino, we decided to tackle pylal_cbc_cohptf_efficiency first and then enable hdf5 everywhere. The next step is therefore to adequately replace functions from [here](https://github.com/gwastro/pycbc/blob/master/pycbc/results/pygrb_plotting_utils.py#L347) onwards that handle xml files.  Note that these functions are called by the new plotting scripts ([e.g.](https://github.com/gwastro/pycbc/blob/master/bin/pygrb/pycbc_pygrb_plot_coh_ifosnr#L103)).  Also note that the class defined [here](https://github.com/gwastro/pycbc/blob/master/pycbc/results/pygrb_plotting_utils.py#L191) will need to be updated. Will we need a transition period in which both xml and hdf5 are admitted?

There are PyLAL dependencies in PyGRB that we have to kill eventually.  In `gwastro/pycbc/master` we have:
* `pycbc/results/legacy_grb.py: from pylal import antenna`
* `bin/pycbc_fit_sngl_trigs: from pylal import SnglInspiralUtils as sniuls`
* `bin/pygrb/pycbc_make_grb_summary_page: from pylal import grbsummary,rate,antenna,git_version`
* `bin/pygrb/pycbc_make_offline_grb_workflow: from pylal import pygrb_cohptf_pp`

In `gwastro/pycbc/master/pycbc/bin/pygrb/*` we have:
* `from pylal import MultiInspiralUtils`
* `from pylal.dq import dqSegmentUtils`
* `from pylal.coh_PTF_pyutils import get_bestnr, calculate_contours, readSegFiles, get_det_response`
* `from pylal import SimInspiralUtils,MultiInspiralUtils,plotutils,git_version`
* `from pylal.dq import dqSegmentUtils,dqHTMLUtils`
* `from pylal.coh_PTF_pyutils import get_bestnr, readSegFiles, get_f_resp, sim_inspiral_get_theta # makePaperPlots`

Some of these will be removed naturally when switching to reading in hdf5 files instead of xml ones.

### Tasks
Tasks necessary for the first milestone are in bold. 
| Issue | Description | Assigned to | Status |
|---|---|---|---|
| **xml to hdf** | Switch from hdf to xml in the post-processing. | Duncan | Done | 
| **Add chisq cut** | At the moment the power chisq is calculated and saved but no cut is made. This should be added to the post-processing so that we can make the cuts plots on the webpage. Possibly sanity check on order of magnitude that there is no speed/memory save by making this cut in the pycbc_multi_inspiral. But post-processing with h5py should be fine. Easy to lift from post-processing to run time, so for the sake of first milestone stick with post-processing.| -- | Not started |
| **Rewrite pylal_inj_efficiency** | Remove pylal dependency by mid-November. Convert xml to hdf5. Make work with the new output and statistics. | Francesco and Cam | WIP [here](https://github.com/millsjc/pycbc/blob/pylal-be-gone/); [first semi-complete page](https://ligo.gravity.cf.ac.uk/~francesco.pannarale/LVC/new_pygrb_webpage_1/); related [issue](https://github.com/gwastro/pycbc/issues/3660). |
| **Make new plotting codes work for new filtering output** | This is partly just converting xml to hdf5, but also the new output has different statistics. The coherent chi2 tests are gone for example. | Francesco/Cam/Sam | To be started once `pylal_inj_efficiency` is rewritten. |
| **Postprocessing and webpage work (includes updating the workflow generator).** | Switch to PyCBC style webpage and webpage generation, abandon PyLAL. | Francesco, Cam (previous contributions from Gino), Michael, Nathan | [WIP](https://github.com/gwastro/pycbc/wiki/PyGRB#post-processing-and-results-webpage) | 
| Tools developed outside the workflow | Need to include these consistently in the workflow (e.g., Andrew's new plots, Michael's missed injection follow up, etc.) | Cam, Francesco, Michael, and Nathan? | Not started |

## Telecons
**17 January 2022**
* Attendance: Andrew, Francesco, Erin, Hannah, Sam, Viviana, Steve
* Call will move to 1 hour earlier from next week (2pm UTC)
* Erin, Max, Andrew met to discuss time slides work, will be testing/developing together on branch this coming week
* Francesco, Hannah, Viviana, Andrew to meet to plan work on outstanding post-processing tasks\
* Sam and Steve have discussed EM-bright injections work and Sam has started coding
* We might have HEALPix sky grids coming in during O4 (TBC), so we may want to make use of that for injection placement as well as grids for filtering

**13 September 2021**
* Attendance: Andrew, Francesco, Max, Jam
* Andrew: Injection code has an open PR. With Sam will look at getting that merged. Then integrating the EM-bright cut is next on list.
* ACTION: Finish off injection PR.
* Jam: Talking with Steve. Issue with the matrix definition, apparent inconsistency needs to be investigated a bit more. Will talk to Tom about the tuning of detection statistic.
* Max: Can start by looking at workflow generation to check everything still runs end-to-end. Also can test the pycbc_multi_inspiral executable to see how that runs and look at the output. This can feed into the post processing development tasks.
* ACTION: Andrew to send Max example scripts and config files for these tests.
* Francesco: Post processing tasks can move on once the code output in hdf5 format can be used.
* ACTION: Andrew to email usual contributors to check for other updates and send poll on the best time to have meetings this term.

**08 Mar 2021**
* Attendance: Andrew, Francesco, Jam, Michael, Ryan, Sam
* Action item (Francesco): create an issue on gwastro/pycbc for the new PyGRB webpage.
* Can start including missed injection/loudest offsource event follow-up [work by Michael](https://ligo.gravity.cf.ac.uk/~michael.patel/offsource_test/4._loudest_offsource/) in the webpages/
* Jam hits an error on CIT running `/home/jam.sadiq/pygrbtest/pycbc/IainCodes/ExperimentswithInjections/runscript_pycbcMultiInspiral.sh`. Discussed how to proceed. 
* Sam will have to check the reference frame spins of injections are defined in; if it is the one aligned with the total angular momentum, we should be fine and no extra layer of coding will be needed.

**01 Mar 2021**
* Attendance: Cam, Francesco, Jam, Michael, Sam
* Discussed use of injections in `pycbc_multi_inspiral` and `dc-errs` in `pycbc_pygrb_efficiency`

**22 Feb 2021**
* Attendance: Cam, Francesco, Jam, Ryan, Sam
* Francesco & Cam: old `pylal_cbc_cohptf_efficiency` code split up in 4 independent executables that tackle a specific need (injection plots, statistics vs FAP distributions, html tables, efficiency calculations.  Now we can clean these up idependently, optimize, etc.
* Sam: manage to reproduce original injection distributions with my tools for a single point and I know have to work on the sky-jittering.
* Jam: able to use pycbc_create_injections and learning about inclination angles.  Problems with options to then use these in pycbc_multi_inspiral.

The rest of the call is dedicated to debugging this and it appears a more recent installation of PyCBC is needed.



**15 Feb 2021**
* Attendance: Francesco, Jam, Ryan, Sam
* Francesco: progress on simplifying pylal_cohptf_efficiency.  All injection related scatter plots are now produced in a loop rather than serially.  The loop will then be handled at workflow level and the plot production by a stand-alone executable.  Once efficiency curve plots are also handled similarly, we will be able to abandon pylal_cohptf_efficiency, generate PyGRB output pages in PyCBC style, and move on to hdf5.
* Jam: trying to experiment with new definitions of reweighted SNR.  Help needed in generating injections.  Will iterate with Sam on slack
* Sam: learning more about hdf5 file creation and manipulation.
* Ryan: starting summer student on PyGRB.  Expected to work on chi-square cuts in June and July.

**8 Feb 2021**
* Attendance: Andrew, Cam, Francesco, Jam, Ryan, Sam
* Jam: expect to start making progress on new reweighted SNR starting next week 
* Sam: rudimentary `ligolw_cbc_jitter_skyloc` runs with hdf5 files I/O.
* Jam: Circularly polarised coherent SNR function now works.  Discussion follows on trigger timeseries with [standard](https://ldas-jobs.ligo.caltech.edu/~jam.sadiq/pygrb/StdTscattersnr.png) SNR and [left-polarized](https://ldas-jobs.ligo.caltech.edu/~jam.sadiq/pygrb/LTscattersnr.png)
SNR and how to compare them.  Suggestion is to compare noise distributions and start with face-on injections.  Then increase inclination and compare behaviours.

**25 Jan 2021**
* Attendance: Andrew, Francesco, Jam, Michal, Michael
* Summary of previous call.
* Jam made good progress on circular polarization.  His implementation runs without failures.  Will check and understand all output and the submit for review in the coming 1-2 weeks.

**18 Jan 2021**
* Updates on `pylal_cbc_cohptf_efficiency` rewrite and injection handling.
* Sorted out usage of Gaussian prior distribution in setting up injection configuration files.

**17 Dec 2020**

**10 Dec 2020**
* Please document your task(s), indicating git repo where devel work happens and code(s) that will be changed.
* Injections work (Andrew/Sam/Steve): had a telecon about this, starting after Christmas break.
* Iain’s thesis (linked above) formulated a few ideas for new reweighted SNR and he had carried out tests on raven/hawk.  He tried to write a chi-square that focuses on a single det SNR.  This was weighted by the detector SNR.
* Jam (and Tom) on this task.
* Jam (with Andrew and Tom’s guidance) also on circular polarized SNR but the reweighted SNR task has higher priority.  This involves implementing the formula from Andrew’s paper and checking the paper-code conventions are consistent.
* KAGRA colleagues can log on clusters and run (short!) tests on the headnodes, but cannot sumbit to queues.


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