# Review items for PyCBC Live analysis in O3

The major difference from the O2 analysis is that triggers are now generated from all detectors. This works by first generating double coincidences from all possible detector pairs, then picking the most significant double, and finally using the SNR time series in the remaining detectors to [derive a p-value](https://github.com/gwastro/pycbc/wiki/pvalue-combining-tests), which is then used to modify the FAR of the original double coincidence.

(See [[PyCBC-Live-O3-development]] for more discussion in context of the overall development plan.)

[GitHub milestone for ER14](https://github.com/gwastro/pycbc/milestone/44)

### A list of candidate events in O2 replay after changes in https://git.ligo.org/sccb/requests/issues/205
 - Added to the review call minutes: https://www.lsc-group.phys.uwm.edu/ligovirgo/cbcnote/PycbcReviewCall20190607

## Show that the analysis is stable on online data and has the accepted latency

Procedure: let the pipeline run on O2 replay data and monitor the duty factor, lag and memory usage, making sure all combinations of detectors are explored.

Contact: Tito

Outcome:
* Daily lag monitor for [replay analysis](https://ldas-jobs.ligo.caltech.edu/~pycbc.live/O2_replay/) and [production analysis](https://ldas-jobs.ligo.caltech.edu/~pycbc.live/production/lag_monitor/).
* Memory usage appears stable.

Signoff:

## Show that it produces false alarms at the expected rate

Procedure: plot the rate of triggers vs their FAR after running on replay data.

Contact: Tito

Outcome: [plot showing agreement over 6 days](https://ldas-jobs.ligo.caltech.edu/~tito/pycbc/live/o3_initial_review/trigger_rate_replay.png)

Signoff:

## Show that triggers can be uploaded to GraceDB and that BAYESTAR can create skymaps

Procedure: using the O2 replay analysis, wait for triggers to be uploaded (with all possible ifo combinations) and check that BAYESTAR completes successfully.

Contact:

Outcome:
* [GW170817](https://gracedb-playground.ligo.org/events/G12239/view/) (may disappear at some point)
* [GW170814](https://gracedb-playground.ligo.org/events/G15714/view/) (may disappear at some point)

Signoff:

## Show that the sensitivity computed with injections is comparable to some reference

Reference could be the O2 PyCBC Live configuration, or O3 offline search.

Procedure: TBD. Reuse the data/scripts for the O2 review?

Contact: Bhooshan/Tito

[reanalysis of old O2 injections](https://www.lsc-group.phys.uwm.edu/ligovirgo/cbcnote/PycbcReviewCall20190412#Tests_with_O2_injections)
[wiki page with O3-style injections](https://github.com/gwastro/pycbc/wiki/PyCBC-Live-O3-injection-Study)

## Show that the sensitivity increases with 3 detectors compared to 2

Optional?

Procedure: repeat the analysis done on step 4 with a different combination of detectors.

Contact:

## Agree on configuration choices

[Current configuration](https://git.ligo.org/ligo-cbc/pycbc-config/blob/master/O3/pycbc_live/run_O3.sh)

* Uses pre-gated strain
* State/DQ channels and flags as in O2
    * New ETMX saturation flag for H and L not yet used
    * Virgo's GOOD_DQ bit currently used as CAT2 rather than CAT1
    * Florent's veto stream for PyCBC not yet used
    * A [patch](https://github.com/gwastro/pycbc/pull/2636) is being tested to enable the above points
* SNR and NewSNR thresholds lowered to 4.5
* GraceDB upload threshold
* Ranking statistic uses sine-Gaussian veto and phase-time-amplitude check for all detector pairs

Signoff:

## Show effectualness of template bank with most up to date PSDs
 * Template Bank is in used for ER14/EarlyO3 is [here](https://git.ligo.org/soumen.roy/HybridBankResults/tree/master/ER13/H1L1/OptFlow)

Procedure: banksim

Contact: Soumen?

Signoff: