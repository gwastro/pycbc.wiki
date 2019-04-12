# Multiifo coincident rate estimation
This page details the testing done to the coinc_rate.multiifo_noise_coinc_rate function to chec that noise rates are being calculated correctly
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