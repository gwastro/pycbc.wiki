# PyGRB Development: Time Slides & Sky Grids

`PyGRB` targets the time and sky positions of GRBs (and FRBs, etc.) but in order to perform this analysis we need two key features to be added: _time slides_ and _sky grids_. There may be overlap in the code development for both, hence combining the two in this page. There is a relevant issue [#3467](../pycbc/issues/3467).

## Time Slides
Time slides are used to build up an extended estimate of the background rate of noise triggers. They work by taking background data (data in the off-source) from different IFOs and combining them after applying unphysical time shifts. Under the assumption that the noise in the IFOs are independent and representative of the on-source, the distribution of triggers in the combined shifted data will approximate that in the un-shifted off-source and provide a legitimate way of estimating on-soure significance. See Section III in [Williamson et al. (2014)](https://arxiv.org/abs/1410.6042).

This technique is applied in the existing all-sky, all-time `PyCBC` search. Much of the code used to process slides can be found in the [`pycbc.events`](https://pycbc.org/pycbc/latest/html/pycbc.events.html) module ([source on GitHub](../../pycbc/blob/master/pycbc/events.py)).

We can adapt this approach for our use. Since we have an on-source trial we will need to ensure that this time, and any additional buffer time we define, isn't slid into a time slide background trial, which would unblind the analysis.

The old code performed _long_ and _short_ slides. Short slides are defined as those that are less than a segment duration. Data segments from each IFO are read into memory to collect the un-slid triggers, and while already in memory these data streams could be cheaply shifted with respect to one another to collect time slides. The old code could reach p-values down to around 10<sup>-4</sup> with this approach, but needed more slides to typically achieve p < 10<sup>-5</sup>.

Long slides involved taking completely separate data segments from each IFO, reading them into memory and sliding. This therefore involved aroughly linear additional computational cost per long slide since everything including data i/o was done afresh.

We may be able to achieve sufficient background without resorting to long slides in our new code, but it might still be desirable to add them as a feature since, for example, we might have so little science data for a GRB that short slides cannot generate enough trials.

## Sky Grids
The code will need to search over a list of points on the sky covering the GRB error box. We will also need to be able to generate grids.

At each different point on the sky there will be a different time offset between the IFOs and there will also be different antenna factors for each IFO. It might be possible to make use of time sliding routines to handle the timing shifts here? See Section V in [Williamson et al. (2014)](https://arxiv.org/abs/1410.6042).

Tessa Carver's commit [here](https://github.com/tcarver1234/pycbc/commit/98475066e1f8671f06bc4e9a7fc804c6bfe7fe6b) might be useful.