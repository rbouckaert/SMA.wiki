To start, select the SMA template in BEAUti (menu File/Templates/SMA). This can be used for setting up an analysis where you can set up the site model (= substitution model + gamma rate heterogeneity + proportion invariable, or bModelTest, or whatever other site models are available).

To minimise interference of clock model and tree prior:
* The clock model is fixed to a strict clock. All tips are sampled, so branch lengths are in units of substitutions per site.
* The tree prior is the product over all branches of an exponential with a mean that is estimated, and by default has a uniform(0,1) hyper-prior.

After setting up the analysis in BEAUti, save as XML and run with BEAST. At the end of the BEAST run, a small report will be printed with the following statistics:

    statistic : name of the substitution model statistic
    2.5%      : 2.5% quantile of statistics based on simulated data
    5%        : 5% quantile
    50%       : median
    95%       : 95% quantile
    97.5%     : 97.5% quantile
    p-value   : p-value representing the proportion of statistic values of simulated data below that of statistics on original data

The statistics can also be re-calculated from the log file produced by the BEAST run by launching the SMAAnalyser. This can be done in BEAUti:
* select menu File/Launch Apps.
* Select SMAAnalyser from the dialog that pops up.
* Select the `launch` button. 
* After a little while a new dialog pops up, fill in the fields and click OK to produce the same report as outlined above.

