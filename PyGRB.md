# PyCBC multi-ifo coherent followup

**Note**: this page is _publicly viewable_ so should not be used to record sensitive or confidential information.

A [project board](https://github.com/orgs/gwastro/projects/1) is associated to this work.

## Context
PyGRB is a coherent matched-filtering search that looks for compact binary coalescence (CBC) signals associated with external triggers like gamma-ray bursts (GRBs). As of 2021 (i.e. O3 LVK analyses and before), the workflow used a mixture of `PyCBC` and `lalapps_coh_PTF` code, as well as parts of `PyLAL` during the post-processing.  A flowchart of the PyGRB workflow can be seen [here](https://github.com/gwastro/pycbc/files/5261117/pyGRB_workflow.pdf) (from p.85 of [Iain Dorrington's thesis](http://orca.cf.ac.uk/128124/1/2019DorringtonIPhD.pdf)).

## Objective
We are working to fully integrate PyGRB into PyCBC. This will allow us to use optimised PyCBC code to speed up the analysis, pick up any new feature introduced in PyCBC, and to drop the maintenance of `lalapps_cohPTF` and `PyLAL`.

## Development 
There are five main parts to the development

### The filtering engine
Make a [**coherent matched-filtering executable**](https://github.com/gwastro/pycbc/wiki/PyGRB#pycbc_multi_inspiral-tasks). This is called `pycbc_multi_inspiral`.
- [x] develop an executable to calculate the coherent SNR for a single sky point at and around the time of an event (e.g., a GRB)
- [x] allow for face-on / face-away projection of signals (appropriate for beamed GRBs)
- [x] add time slides (see [PR1](https://github.com/gwastro/pycbc/pull/4177) and [PR2](https://github.com/gwastro/pycbc/pull/4258))
- [ ] loop over a sky patch

### Injections
- [x] Migrate ["EM-bright material"](https://github.com/gwastro/pycbc/blob/07715891b47c77bb126803e94ca7acc1abaad91a/pycbc/tmpltbank/em_progenitors.py) so that we can use `pycbc_create_injections` and HDF files to directly produce EM-bright injection sets to use in our runs, and hence drop the `lalapps_insp_inj`+`pycbc_dark_vs_bright_injections` combination along with xml files.
https://github.com/gwastro/pycbc-pylal/blob/master/bin/ligolw_cbc_jitter_skyloc
- [x] Added [ligolw_cbc_align_total_spin](https://github.com/gwastro/pycbc-pylal/blob/master/bin/ligolw_cbc_align_total_spin) functionalities to PyCBC.
- [ ] Add [ligolw_cbc_jitter_skyloc](https://github.com/gwastro/pycbc-pylal/blob/master/bin/ligolw_cbc_jitter_skyloc) functionalities to PyCBC
  - [ ] Enable distributing injections over Fermi sky-localisation with pycbc_create_injections ([PR open](https://github.com/gwastro/pycbc/pull/4209), assigned to: Prasia)
  - [ ] Perform effective distance calculations, including folding phase error and amplitude error in distance draws. (Ongoing, assigned to: Sam)

Relevant (outdated!) [wikipage](https://github.com/gwastro/pycbc/wiki/PyGRB-Injection-Development).

### Ranking statistic
- [ ] Make (an equivalent of) the BestNR ranking statistic used by cohPTF available to `pycbc_multi_inspiral`.
- [ ] Implement the ranking statistic based on machine learning proposed in [this thesis](https://dcc.ligo.org/LIGO-P2100285).
- [ ] Test one against the other to perform an informed decision on wether to improve BestNR or pick up the machine-learning ranking statistic as the new standard.

### Post-processing
- [x] This area of development addresses the [**postprocessing** and the **output webpages**](https://github.com/gwastro/pycbc/wiki/PyGRB#post-processing-and-results-webpage).  The former is very memory consuming and will be rewritten so that it uses hdf5 files, rather than xml ones; further, we will migrate to PyCBC style output webpages. --- _As of October 2022 this work is complete._

### The workflow generator(s)
In order to run a PyGRB pipeline we need code that generates an analysis workflow, e.g., `pycbc_make_offline_grb_workflow` for offline GRB follow ups. This will work out the relationships between different elements of the pipleine (querying data servers, fetching template banks, gating data, filtering data, preparing injections, searching for injections, making plots, etc.).

Update the existing workflow generator to work with new executables to perform:
- [ ] filtering (relevant [PR](https://github.com/gwastro/pycbc/pull/4061))
- [ ] injections
- [ ] post-processing (relevant, dedicated [workflow generator](https://github.com/gwastro/pycbc/blob/d0db6048e3b7a9c194b411bbea858ed6f1f90340/bin/pygrb/pycbc_pygrb_pp_workflow))

- [ ] Design a lightweight / stripped-down workflow for medium latency analysis

Currently (as of October 2022), the new prototype workflow generator can run the updated code up, without injections, for a single sky point, with no timeslides, and with no post-processing. The following things will need to be handled in the future:
* Input for `pycbc_create_injections`
    * `pycbc_create_injections` takes a config file as input rather than command line arguments. This may require a base config file that is given parameters by the workflow generator such as sky position, min/max distances. These were previously able to be handled by command line arguments. 
    * This script also takes EITHER a number of injections OR start/end/step/window time options. If the number of injections is given, the time (`tc`) parameter must be specified within the given config file.
* Time slides with post-processing
    *  Once short time slides are implemented into `pycbc_multi_inspiral`, some work will need to be done for the trig combiner/cluster jobs to properly handle the time slides.
* Sky grid handling
    * Similar to time slides, once sky grid is enabled, the workflow generator may require updating.
* Post-processing
    * The dedicated post-processing workflow generator will need to be ported into the main workflow generator.
* Tune options
    * The values and options given to the current test workflow are not necessarily optimized for performance or results. 

Relevant [issue](https://github.com/gwastro/pycbc/issues/4045) and [PR](https://github.com/gwastro/pycbc/pull/4061).

See also [this link](https://git.ligo.org/jacob.buchanan/pycbc-config/-/tree/PyGRB-O4-tests/O4/pygrb/dev) for examples and instructions on the latest offline workflow generator.

**First milestone**: Integrate new post processing with pycbc_multi_inspiral to produce a webpage for a simple use case: short timeslides with one sky point and injections.

## pycbc_multi_inspiral Tasks
Tasks necessary for the first milestone are in bold. 
| Issue | Description | Assigned to | Status |
|---|---|---|---|
| [**Time slides**](PyGRB-TimeSlides-SkyGrids-Development) | Short (and maybe long) timeslides need to be implemented. This will require changes to event manager: keep track of which time slide we are on and to treat events from a different time slide as separate events. Also requires changes to trig cluster, trig combiner, inj cluster, and inj combiner. | Erin, Hannah, Apratim | [Wiki](PyGRB-TimeSlides-SkyGrids-Development). PR: [#4059](https://github.com/gwastro/pycbc/pull/4059)| 
| **Find a new reweighted SNR** | We are now using single detector chisq tests rather than coherent chisq. This means we need a new way of calculating the reweighted SNR. | Jam/(Tom) | First attempt pushed to master. [#3466](https://github.com/gwastro/pycbc/issues/3466)| 
| **Make work with injections** | Injections were originally too slow. Need to implement the pycbc injfilterrejector stuff to make it go faster. | Iain | Done |
| [**Rewrite injection code**](https://github.com/gwastro/pycbc/wiki/PyGRB-Injection-Development) | These should use hdf5 and generally not be so ad hoc. We should get rid of inspinj, em filter, jitter sky loc, and align spin codes and replace with one executable that makes suitable injections for a GRB search: piggy back on [pycbc_create_injections](https://github.com/gwastro/pycbc/blob/master/bin/pycbc_create_injections) and [pycbc_hdf5_splitbank](https://github.com/gwastro/pycbc/blob/master/bin/pycbc_hdf5_splitbank)| Sam/Prasia/Steve | Missing jittering stage. [#3468](https://github.com/gwastro/pycbc/issues/3468) [Wiki](https://github.com/gwastro/pycbc/wiki/PyGRB-Injection-Development)|
| [Search over sky grid](https://github.com/gwastro/pycbc/wiki/PyGRB-TimeSlides-SkyGrids-Development) | At the moment we can only search over a single sky point. pycbc_multi_inspiral will need to loop over a sky patch. Not critical for first milestone. | -- | functions which accept grid of objects have been written, need to be implemented in main script [wiki](https://github.com/tcarver1234/pycbc/wiki/Pygrb_Grid)| 
| Circularly polarised coherent SNR | This requires a new function to replace the old projection matrix function. It needs to find two matricies (left and right polarised), so it then requires changes later in the code to apply both of these matrices. Will be less sensitive but not necessary for first milestone. | Jam/(Tom)/Andrew | Done. [#3599] | 
| Frame filelist must be a list of GWFs | Cache file functionality to be removed. Can run with cache (so not urgent for first milestone). | -- | Not started |
| Remove precessing stuff from event manager | If we are sure we do not want precessing stuff, then there is no point event manager storing these values, so we should remove them. Steve: yes remove as never used and unlikely to be used (new ideas about how to do a precessing search would requrie a re-write). | -- | Not started. |
| Add other chisq tests | At the moment we only use the power chisq test. pycbc_multi_inspiral is (in theory) able to calculate the other chisq values if given the correct options (untested).  At the moment, however, the workflow generation script does not give it these values. Steve: New pycbc chi-sq calc would no longer be a bottle neck, but would be good to check that pygrb has no potential speed up by using these cheaper cuts. | Jacob | Issues fixed with chisq tests. Attempting to use BestNR as a metric for if the bank and auto chisq test give useful information. |  

## Post-processing and Results Webpage
The work undertaken focused on abandoning all PyLAL dependencies, on having one executable per plot/table-production task rather than a couple of scripts producing several outputs, and on using hdf5 as input instead of xml.

For the time being, all new post-processing exectuables are placed in [pycbc/bin/pygrb](https://github.com/gwastro/pycbc/tree/master/bin/pygrb) and all utility functions in [pycbc/results/pygrb_postprocessing_utils.py](https://github.com/gwastro/pycbc/blob/master/pycbc/results/pygrb_postprocessing_utils.py), or [pycbc/results/pygrb_plotting_utils.py](https://github.com/gwastro/pycbc/blob/master/pycbc/results/pygrb_plotting_utils.py), while [pycbc/results/legacy_grb.py](https://github.com/gwastro/pycbc/blob/master/pycbc/results/legacy_grb.py) is destined to disappear.

At the same time, a [post-processing-only workflow generator](https://github.com/gwastro/pycbc/blob/master/bin/pygrb/pycbc_pygrb_pp_workflow) is being written progressively: this calls each executable and then collects all the plots in a pycbc style webpage ([e.g.](http://ldas-jobs.ligo.caltech.edu/~francesco.pannarale/LVC/py3_pygrb_webpage_2/)).  Once all the plotting executables are rewritten, this post-processing workflow generator can be pasted at the end of the online/offline GRB workflow generators. 

The remaining PyLAL dependencies in PyGRB material on `gwastro/pycbc/master` are:
* `pycbc/results/legacy_grb.py: from pylal import antenna`
* `bin/pygrb/pycbc_make_offline_grb_workflow: from pylal import pygrb_cohptf_pp`

Both files are destined to be removed from PyCBC.

A list of todos and desiderata is maintained in issue [#3660](https://github.com/gwastro/pycbc/issues/3660).

Credit for development so far: Cameron, Duncan, Francesco, Gino, Michael, Nathan, Viviana, Shamita.

### Tasks
Tasks necessary for the first milestone are in bold. 
| Issue | Description | Assigned to | Status |
|---|---|---|---|
| **xml to hdf** | Switch from xml to hdf in the trigger combination and clustering. | Duncan | Done | 
| **Add chisq cut** | At the moment the power chisq is calculated and saved but no cut is made. This should be added to the post-processing so that we can make the cuts plots on the webpage. Possibly sanity check on order of magnitude that there is no speed/memory save by making this cut in the pycbc_multi_inspiral. But post-processing with h5py should be fine. Easy to lift from post-processing to run time, so for the sake of first milestone stick with post-processing.| -- | Not started |
| **Abandon PyLAL** | Rewrite of PyLAL plotting scripts and removal of all PyLAL dependencies. | Francesco, Gino, Cam | Done |
| **Make new plotting codes work for new filtering output** | Conversion of xml handling to hdf5 handling. Additionally, the new output has different statistics; the coherent chi2 tests are gone for example. | Francesco, Hannah, Viviana, Shamita | Done [#4034] |
| **Postprocessing and webpage production** | Switch to PyCBC style webpage and webpage generation (done), while maintaining a dedicated  [workflow generator](https://github.com/gwastro/pycbc/blob/master/bin/pygrb/pycbc_pygrb_pp_workflow). | Francesco, Michael, Nathan | Regularly updated with every new bit of development. |
| **Automatic follow up of loudest triggers and missed injections** | | Michael | Done |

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