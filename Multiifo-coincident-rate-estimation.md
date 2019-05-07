# Multiifo coincident rate estimation
This page details the testing done to the coinc_rate.multiifo_noise_coinc_rate function to check that noise rates are being calculated correctly

## 3-detector coincidence calculation of trigger rates vs true (background) rates
Note that there is some 'blocking' (grouping of templates with similar duration) in order to obtain better statistics for the triple coincident events
[[https://raw.githubusercontent.com/wiki/gwastro/pycbc/images/H1L1V1_coinc_rate_pred_vs_true_fit_by_template.png| lt=H1L1V1 true vs predicted trigger rates]]

## 3-detector coincidence overestimate of trigger rates
This 'overestimate' is the predicted rate divided by the true rate, there may be a small bias due to the true rate being an integer
[[https://raw.githubusercontent.com/wiki/gwastro/pycbc/images/H1L1V1_overestimate_hist_fit_by_template.png| lt=H1L1V1 overestimate of trigger rates]]

## 2-detector coincidence calculation of trigger rates vs true (background) rates
[[https://raw.githubusercontent.com/wiki/gwastro/pycbc/images/H1L1_coinc_rate_pred_vs_true_fit_by_template.png| lt=H1L1 true vs predicted trigger rates]]

## 2-detector coincidence overestimate of trigger rates
[[https://raw.githubusercontent.com/wiki/gwastro/pycbc/images/H1L1_overestimate_hist_fit_by_template.png| lt=H1L1 overestimate of trigger rates]]

## Mean H1L1 expected coincidence rate from some example runs

This rate can be used as a benchmark/constant standard for scaling rates from other ifo combinations and/or data periods to obtain numbers of order 1. 

* directory `/home/tdent/o2/analysis/o3dev/a22/multiifo_20190406_klsgv/output`

mean **actual** noise coinc rate per template = 4.5e-7 Hz

* _O2 a22: 15 splitbanks, random-sort, keep-loudest-interval=1, keep-loudest-num=100_

directory: `/home/tdent/o2/analysis/o3dev/a22/multiifo_20190419_expfit_decim_shuffle2/output`

mean expected rate per template in different coincidences:

Mean trigger rate in each template for HLV coincidences is 1.101e-10 Hz

Mean trigger rate in each template for HL coincidences is 4.563e-07 Hz

Mean trigger rate in each template for LV coincidences is 9.555e-07 Hz

Mean trigger rate in each template for HV coincidences is 9.750e-07 Hz


* _O2 a20: 15 splitbanks, random-sort keep-loudest-interval=1, keep-loudest-num=100_

directory: `/home/tdent/o2/analysis/o3dev/a20/multiifo_20190419_expfit_decim_shuffle/output`

mean expected rate per template in different coincidences:

Mean trigger rate in each template for HLV coincidences is 1.095e-10 Hz

Mean trigger rate in each template for HL coincidences is 4.550e-07 Hz

Mean trigger rate in each template for LV coincidences is 9.524e-07 Hz

Mean trigger rate in each template for HV coincidences is 9.712e-07 Hz

* _O3 a1: 20 splitbanks, mchirp-sort, keep-loudest-interval=1.072, keep-loudest-num=50, minimal DQ_

directory: `/home/tdent/o3/analysis/c00_clean/hl/a1/redo_coinc/output`

