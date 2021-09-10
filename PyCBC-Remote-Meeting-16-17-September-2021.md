The broader PyCBC community is holding a virtual meeting on the 16th and 17th September 2021. This will consist of two afternoon sessions on those two days. The first day will focus on updates about infrastructure changes and developments, with chance for people to highlight short-author work using PyCBC through sparkler talks. The second day will be a chance for people to work together, and participate in a "hackathon" to remove python2 backwards-compatibility from much of the PyCBC code base (and in doing so learn a little about how everything all fits together).

All times are given in **UTC**. UK time is UTC+1, CEST is UTC+2, PST is UTC-7 (those are the two timezones that Alex and I work in, please add others here so I don't get it wrong!)

## Background Materials ##
### General ###
Many of these are from the several [workshops held by the GWOSC](https://www.gw-openscience.org/workshops/).

* [Accessing open data / calibration](https://www.gw-openscience.org/static/workshop2/video/3_Agata_Trovato.mp4) : Argata Trovato
* [LIGO Strain and data quality](https://www.gw-openscience.org/static/workshop1/webFiles/odw-2018-mciver.mp4) : Jess McIver
* [Searches for Compact Binaries](https://www.gw-openscience.org/s/workshop2/video/6_Ian_Harry.mp4): Ian Harry

### PyCBC specific ###
These follow materials in the [PyCBC Tutorials repository](https://github.com/gwastro/PyCBC-Tutorials).

* [Basic of PyCBC](https://icerm.brown.edu/video_archive/?play=2406): Alex Nitz
* [Parameter Estimation with PyCBC](https://icerm.brown.edu/video_archive/?play=2407): Collin Capano

## DAY 1 12:00 - 13:35 UTC

* 12:00 (15 minutes) - Introductions
* 12:15 (10 minutes) - Retiring python2, v2.0.0 release plans, high-level roadmap (Alex Nitz)
* 12:25 (20 minutes) - Pegasus5 and PyCBC workflows in v2.X.X. (Ian Harry)
* 12:45 (10 minutes) - Using PyCBC to solve the problems of 3G observatories (Duncan Brown)
* 12:55 (20 minutes) - PE developments (Sumit Kumar)
* 13:15 (10 minutes) - Challenges of including LISA into PyCBC (Connor Weaving and Laura Nuttall)
* 13:25 (10 minutes) - How can we make PyCBC more accessible to new users? (Archana Pai)

## DAY 1 14:00 - 15:45 UTC

Sparkler talks for short author works. Duration will depend on number of interested parties. If we get few requests these can be longer talks, if there's lots we can do shorter APS, or even sparkler-style talks, with a longer recorded talk available (if desired) to give more details to anyone interested??

* 14:00 (15 minutes) - PyGRB: Developing a targeted search for GRBs with PyCBC (Andrew Williamson)
* 14:15 (10 minutes) - "Hierarchical all-sky search for compact binary mergers" (Kanchan Soni)
* 14:25 (10 minutes) - "Machine-Learning powered statistic in all sky searches" (Shreejit Jadav)
* 14:35 (10 minutes) - "Deep learning coincident gravitational-wave search algorithms" (Marlin Schäfer)
* 14:45 (10 minutes) - "A hierarchical approach to matched filtering using a reduced basis" (Rahul Dhurkunde)
* 14:55 (10 minutes) - "Targeting IMBH signals with PyCBC" (Koustav Chandra)
* 15:05 (10 minutes) - "Using Omicron to improve PyCBC search’s sensitivity" (Marion Pillas)
* 15:15 (10 minutes) - "Including the effects of non-stationary in PE with PyCBC" (Oliver Edy)
* 15:25 (10 minutes) - "Detection and sky localization of CBCs using Particle Swarm Optimization" (Souradeep Pal)
* 15:35 (10 minutes) - "Source classification for PyCBC" (Verónica Villa Ortega)

## DAY 2 12:00 - 15:30 UTC

Hackathon and group discussions. We'll use Zoom's Breakout Room functionality for this (make sure you have an up-to-date Zoom client!), which allows you to freely join and move about breakout rooms.

Possible Group Discussion Topics (Please propose more!) 
 * Future detector development
     * 3G oriented developments (ET/CE/NEMO)
     * low frequency / space-based (LISA/TAIJI/TIANQIN/DECIGO)
 * Integration of PyCBC with Astropy

Hackathon Topics (please add your own items of interest!) 
 * PE optimizations
 * [PyCBC Live O4 development ideas](/gwastro/pycbc/wiki/PyCBC-Live-O4-development)