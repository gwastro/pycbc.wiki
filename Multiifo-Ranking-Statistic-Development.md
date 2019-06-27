| Name of problem/issue | Status | Testing/Verification | 
| --- | --- | --- |
| Total noise rate for each type of coinc | Done | [predicted rate vs timeslide rate](https://github.com/gwastro/pycbc/wiki/Multiifo-coincident-rate-estimation) |
| Relate total number of single triggers to thresholded fit | Not yet, set up plotting script | see distribution and fitting of below-threshold triggers | 
| convert predicted noise rate into statistic | Statistic in stat.py under testing | coincident trigger [scatter plot](https://ldas-jobs.ligo.caltech.edu/~gdavies/testoutput/coinc_rate_statistic_testing/20190613-081045_all_combinations-exp_fit_sg_coinc_rate_vs_exp_fit_sg_csnr_scatter_aggregated.png), and comparison [histograms](https://ldas-jobs.ligo.caltech.edu/~gdavies/testoutput/coinc_rate_statistic_testing/20190613-081045_all_combinations-exp_fit_sg_coinc_rate_and_exp_fit_sg_csnr_histograms_allcoincs_log.png) (LIGO login required). See pull request [#2689](https://github.com/gwastro/pycbc/pull/2689/)|
| Proper combination of different types of coinc via statistic value (not FAR/trials factor) | in multiifo_add_statmap | compare unclustered event FAR assignments from trials factor vs adding histograms | 
| Approximation of network sensitivity from sigma^2 | Not yet, include in coinc_rate module | plot sensitivity vs time /mass/etc. compare to standard plots |
| Add in network sensitivity into statistic | Not yet, into stat.py | Newstat vs previousstat as function of time/coinc type  |
| Signal extent over time difference | In coinc_rate module | compare to noise trigger extent [allowed time differences for noise and signal triggers](https://ldas-jobs.ligo.caltech.edu/~gdavies/testoutput/coincidence_rate_estimates/allowed_time_differences.png) |
