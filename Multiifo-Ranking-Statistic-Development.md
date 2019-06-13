| Name of problem/issue | Status | Testing/Verification | 
| --- | --- | --- |
| Total noise rate for each type of coinc | Done | [predicted rate vs timeslide rate](https://github.com/gwastro/pycbc/wiki/Multiifo-coincident-rate-estimation) |
| Relate total number of single triggers to thresholded fit | Not yet, set up plotting script | see distribution and fitting of below-threshold triggers | 
| convert predicted noise rate into statistic | Statistic in stat.py under testing | coincident trigger scatter plot is [here](https://ldas-jobs.ligo.caltech.edu/~gdavies/testoutput/coinc_rate_statistic_testing/20190612-091854_all_combinations-exp_fit_sg_coinc_rate_vs_exp_fit_sg_csnr_scatter_aggregated.png) (LIGO login required). See pull request [#2689](https://github.com/gwastro/pycbc/pull/2689/)|
| Approximation of network sensitivity from sigma^2 | Not yet, include in coinc_rate module | plot sensitivity vs time /mass/etc. compare to standard plots |
| Add in network sensitivity into statistic | Not yet, into stat.py | Newstat vs previousstat as function of time/coinc type  |
| Signal extent over time difference | In coinc_rate module | compare to noise trigger extent [allowed time differences for noise and signal triggers](https://ldas-jobs.ligo.caltech.edu/~gdavies/analyses/multiifodev/test_output/allowed_time_differences.png) |
| Proper combination of different types of coinc via statistic value (not FAR) | Will be in multiifo_combine_statmap | compare foundmissed/sensitivity before and after | 