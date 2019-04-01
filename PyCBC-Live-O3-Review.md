# Review items for PyCBC Live analysis in O3

The major difference from the O2 analysis is that triggers are now generated from all detectors. This works by first generating double coincidences from all possible detector pairs, then picking the most significant double, and finally using the SNR time series in the remaining detectors to [derive a p-value](https://github.com/gwastro/pycbc/wiki/pvalue-combining-tests), which is then used to modify the FAR of the original double coincidence.

(See [[PyCBC-Live-O3-development]] for more discussion in context of the overall development plan.)

[GitHub milestone for ER14](https://github.com/gwastro/pycbc/milestone/44)

## Show that the analysis is stable on online data and has the accepted latency

Procedure: let the pipeline run on O2 replay data and monitor the duty factor, lag and memory usage, making sure all combinations of detectors are explored.

Contact: Tito

Outcome:
* [daily cumulative distributions of lag](https://ldas-jobs.ligo.caltech.edu/~pycbc.live/O2_replay/)
* Memory usage appears stable.
* Remaining lag issues when 3 detectors are observing, under investigation.

Signoff:

## Show that it produces false alarms at the expected rate

Procedure: plot the rate of triggers vs their FAR after running on replay data.

Contact: Tito

Outcome: [preliminary plot showing agreement](https://ldas-jobs.ligo.caltech.edu/~tito/pycbc/live/rate_replay_2.png)

Signoff:

## Show that triggers can be uploaded to GraceDB and that BAYESTAR can create skymaps

Procedure: using the O2 replay analysis, wait for triggers to be uploaded (with all possible ifo combinations) and check that BAYESTAR completes successfully.

Contact:

Outcome:
* [GW170817](https://gracedb-playground.ligo.org/events/G12239/view/)

Signoff:

## Show that the sensitivity computed with injections is comparable to some reference

Reference could be the O2 PyCBC Live configuration, or O3 offline search.

Procedure: TBD. Reuse the data/scripts for the O2 review?

Contact: Bhooshan

Scripts to run the example are on IUCAA cluster at: /home/bhooshan.gadre/work/pycbc_O3_online_test/injection/scripts
(THe script with hw_inj will be finalize soon)

## Show that the sensitivity increases with 3 detectors compared to 2

Optional?

Procedure: repeat the analysis done on step 4 with a different combination of detectors.

Contact:

## Agree on configuration choices

[Current configuration](https://git.ligo.org/ligo-cbc/pycbc-config/blob/master/O3/pycbc_live/run_O3.sh)

* Pregated/ungated strain
* State/DQ channels and flags
* SNR threshold, NewSNR threshold, GraceDB upload threshold
* Choice of ranking statistic

Signoff:

## Show effectualness of template bank with most up to date PSDs

Procedure: banksim

Contact: Soumen?

Signoff: