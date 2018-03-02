# RAW Notes

just writing here some notes about the analysis of these scripts: what I've understood about how they work and what IMHO may be missing (or too CMS specific) for using them in the context of WLCG performance modelling WG.

The input is loaded from a set of json files listed in the command line (plus a couple of base files) which hierarchically determine the parameters (`configuration.configure` in `configure.py` does the job).

The configuration files contain (almost) all the needed inputs. 
> when time dependent they are listed (and gathered) with early granularity but this should not be difficult to generalize. 

> There are few things which are hardcoded rather than defined by input parameters. But this is also easily fixable

On a general ground should be easy to get and generalize a bit the functions that do the actual computing, get rid of CMS specifics and hardcoded stuff and make this a base for a computing tool for the WG.

There are however a couple of things that the model completely do not take into account and that may be probably more complex to include 
  * there is no concept of network capacity and how this interact with the other capacities (CPU, storage). For example the effect on CPU efficiency and storage occupancy of using remote access for a given fraction of readings. IMHO this may also require to have a concept of how much "distributed" are the resources which may not be trivial to implement.
  * there is no "flavour" in computing resources. For example to see if a part of needs can be satisfied by GPU-like resources. Again IMHO that would require to have a concept of "portability" of the soft which varies in the years and match the corresponding needs to different type of resources.  

## Some basic computing functions 

Here are some of the functions that do the basic calculations.

### Computing performance

this is the primitive for computing perf (HS06*s and MB per event)

```
def performance_by_year(model, year, tier, data_type=None, kind=None):
    """
    Return various performance metrics based on the year under consideration
    (allows for step and continuous variations)

    :param model: The model parameters
    :param year: The year in which processing is done
    :param tier: Data tier produced
    :param data_type: data or mc
    :param kind: The year flavor of MC or data. May differ from actual running year

    :return:  tuple of cpu time (HS06 * s) and data size
    """
```

__To get the event size__: in the model, under the `tier_sizes` section, each tier has a different size flagged by years. The size returned is that of the firs year after `kind`. `kind` is equal to `year` if not specified.

__To get the event cpu__: in the same way, under the `cpu_time` section, we can get the cpu time associated to the data type, tier and the kind (year). To this number it is applied a improvement factor. A ramp dictionary is looked up in the model from `improvement_factors::software_by_kind` for the current kind. Then for each `year` from `start_year` to the current year a `improved_year_factor` is linearly interpolated using the ramp dictionary. These factors are multiplied for each year and used to scale the cpu time. 

> Note: probably we may think of having a different improvement factor per tier of data as well...

This seems to be quite general. Basically it looks up things in the model table and return them. The only particular assumption is that the actual cpu time is given by

```
   CPU Time = (Data specific CPU time)*(integrated SW improvement factor)
```

Some observation:
> in order to look the cpu time up, the category of data is identified by 2 parameters "type" (mc, data) and "tier". I'm not sure if this is completely general. On the other hand I'm not sure I see the point of having a matrix considering that these are just flags.

> one can generalize to any time granularity (year and kind are just flags...). For the incremental improvement factor it may be tricky (...just a matter of weight the sum with the size of the time bin?)


### Number of data events per year

`run_model` function: 

```
def run_model(model, year, data_type='data'):
    """
    :param model: The configuration dictionary
    :param year: The year the model is being queried for
    :param data_type: The type of data (MC or data)
    :return: data events, in_shutdown
    """
```

this just looks up in the model the `trigger_rate` and `live_fraction` values for the concerned year in the model (using the `time_dependent_value` function) and multiply them (times the number of seconds per year) to have the number of events. If the data type is `mc` it looks up `mc_event_factor` and use it as a correction factor (I do not see anywhere this data type is used with this function). If the year is shutdown it returns 0 events and `shutdown=true`

### Number of MC event per year

`mc_event_model`

```
def mc_event_model(model, year):
    """
    Given the various types of MC and their fraction compared to data in mc_evolution,
    for a the queried year, return the number of events needed to be simulated of each
    "MC year" in that calendar year.

    :param model: The configuration dictionary
    :param year: The year the model is being queried for
    :return: dictionary of {year1: events, year2: events} of types of events needed to be simualted
    """
```

the description is quite clear. 'mc_evolution' item in the model is in the form

```
  "mc_evolution": {
    "2017": {
      "2017": 1.9,
      "2024": 1.9,
      "2025": 0.5,
      "2026": 0.03,
      "2027": 0.0,
      "2050": 0.0
    },
    "2026": {
      "2017": 0.0108,
      "2024": 0.03,
      "2025": 1.0,
      "2026": 2.0,
      "2050": 2.0
    }
  },
```

so, the function, for each `mc_year` ("2017","2026"), gets the fraction which is associated to `year`. This fraction is multiplied by the number of data event.
Data events are those expected in `year`(or in the last non-shutdown year before `year`) if `mc_year <= year`. Otherwise it is the max number between events at `year` and at `mc_year`.

## Actual calculations about cpu

Using the functions detailed above, in `cpu.py`, the actual calculations of cpu requirements (and capacities) are performed. 

> The way the computations are done imply a lot of hardcoded assumptions. But I think these can be easily moved to the input parameters 

### CPU time and capacities for data processing

Multiplying the reconstruction time (obtained with `performance_by_year`) and the number of data events (obtained with `run_mode`) we have the needed cpu time for data. 
This is multiplied by a factor 1.5 for  express, repacking, AlCa, CAF functionality and skimming. 
We have in this way the estimated CPU time for data processing (not including re-reco). It is supposed to be processed in almost-real-time so, to get the cpu capacity it has to be divided by the beam time.

> The 1.5 factor is hardcoded (and a bit rough) and should be moved to the input data.  

### CPU time and capacities for re-reco

For what concernes re-reco, the scripts assumes that we re-reco 25% of the current year data in max 1 month and 25% of previous year data (in the script `0.25% * year[n-1] = year[n]`) in max 3 months. 

This leaves a total time used for re-reco which is 125% of the reco time computed with the number of data times the perf. 

If we want to get the capacity required by re-reco we have to get the max requested cpu between the `year[n]` reconstruction in 1 month and the `y[n-1]`  reconstruction in 3 months. (The script computes it... but I'd say the the result is always the latter).

> Again a lot of hardocded stuff which may be moved in imput parameters

### CPU time and capacities for MC

MC cpu is extimated by multiplying the GEN, SIMI, DIGI, RECO time  (obtained with `performance_by_year`) with the number of mc events in one year (obtained with `mc_event_model`). We assume MC runs all year long so the capacity is computed dividing by the number of seconds in the year. Same for HL-LHC.

## New detectors

years with new detectors are accounted in the model under the key `new_detector_years`. Given an `year`, for each year in the `new_detector_years`, the script doubles the LHC MC (if the year is earlier than 2026) or the HL-LHC MC.

> this is quite crude and a bit too much hardcoded

### CPU time and capacity for Analysis

For analysis the script just multiply by a 0.75 factor the sum of all the other activities.
Then all is corrected with this

```
# But do something a little funkier for the time up to HL-LHC.  We are
# accumulating data, so analysis should keep taking longer.  Assume 2018 is
# "right".  In 2019 we will analyze 2018 data in addition to 2016 and 2017,
# so make 2019 1/3 bigger.  Keep the same amount through the shutdown when
# we don't accumulate data.  Then after the shutdown we keep adding in data
# years that are the same size as the previous ones, and then keep that
# flat until we ramp up HL-LHC studies in 2025 and we revert back to the
# 75% model.  Implemented here as a complete kludge.  Note that by kludging
# this way we don't absorb the software improvement factors...but that's
# OK, the analysis is I/O bound anyway and doesn't benefit from such
# improvements.

analysis_cpu_time[2019] = (4/3) * analysis_cpu_time[2018]
analysis_cpu_time[2020] = analysis_cpu_time[2019]
analysis_cpu_time[2021] = analysis_cpu_time[2019]
analysis_cpu_time[2022] = (5/4)* analysis_cpu_time[2021]
analysis_cpu_time[2023] = (6/5)* analysis_cpu_time[2022]
analysis_cpu_time[2024] = (7/6)* analysis_cpu_time[2023]
```

> this has to be improved, of course.

Analysis can run all the year so to get teh capacity needed one just have to divide by the number of seconds in a year.

### Long Shutdowns

During the first year of LS, the script accounts the reconstruction of the data of the 3 previous years and 3 times the MC amount of the previuos year. This over the whole year.

Summing up all the CPU time to get the totals.

###  Available CPUs 

If I understand correctly this is computed with 2 methods. 
method 1 (simpler one):

  * use 1.4 MHS06 in 2016 as baseline
  * remove 5% each year
  * add 300 kHS06 each year before 2020 and 600 kHS06 each year after 2020
  * multiply everything for the key '''improvement_factors::hardware"
  

method 2: use the following entries in the model dictionary

```
  "capacity_model": {
    "cpu_delta": {
      "2017": 300000.0,
      "2020": 800000.0
    },
    "cpu_lifetime": 5,
    "cpu_start": 1630000.0,
    "cpu_year": 2017,
 ```

Now, we use as base `cpu_start` capacity at the year `cpu_year` and assume that such capacity was purchased linearly in the past `cpu_lifetime` years.

For all the future years looking up in `cpu_delta` which was the value (`cpuDelta`) and the year (`lastCpuYear`) of the last step in CPU capacity, we compute the added cpu at `year`

        cpuAdded[year] = cpuDelta * cpuFactor ** (year - lastCpuYear)

where `cpuFactor` is given by `improvement_factors::hardware`.

Then we compute the decommissioned cpu `cpuRetired` at `year` as the cpu that was added in `year` minus `cpu_lifetime`.

So in the end the capacity at `year` us just the capacity at `year - 1` plus the added cpus minus the retired cpus

> Note: this second method seems much better as it has no hardcoded parameters in computing the evolution and it is thus rather flexible. I'd probably not consider the cpu lifetime as something completely fixed in time, but this is easy to fix.

## Data Requirements

I focus here on disk. Computations for tapes goes basically in the same way.

### disk copies

The input data for the expected number of disk copies are in 

```
  "storage_model": {
    "disk_replicas": {
      "AOD": [0.2, 0, 0],
      "GENSIM": [0.1, 0, 0],
      "MICROAOD": [5, 3, 3],
      "MINIAOD": [1, 0.5, 0],
      "RAW": [0.1, 0, 0],
      "USER": [2, 1, 1]
    },
    "tape_replicas": {
      "AOD": [1, 1, 1],
      "GENSIM": [0, 0, 0],
    "MICROAOD": [1, 1, 1],
    "MINIAOD": [1, 1, 1],
    "RAW": [1, 1, 1],
    "USER": [0, 0, 0]
    },
    "versions": {
      "AOD": [1, 1, 0],
      "GENSIM": [1, 0, 0],
      "MICROAOD": [10, 5, 5],
      "MINIAOD": [2, 1, 0],
      "RAW": [1, 1, 1],
      "USER": [2, 1, 1]
    }
  },
```
The triplets correspond to ["this year", "next year", "next-to-next year"]
for each TIER we can calculate the number of disk copies (`diskCopies`)  as the product of versions and replicas for `year`, `year+ 1` and `year + 2`.
> Note: is this really static in time?

### Data produced 

Then we can determine the data produced by year, type (mc or data) and tier by using `performance_by_year` to get the event size and `run_model` or `mc_event_model` to get the number of events. 
Summing up mc and data one has the data produced by year by tier.

### Data stored

Now, for each year, we can take the data produced at some previous year `producedYear` (per type and tier, as before).
To determine the umber of revisions on disk `revOnDisk` we use `diskCopies` (if `year > productionYear + 2` we can keep the `next-to-next year` value).

If `year` is a shutdown `year` we use the last running year instead of `year`.

By multiplying the size of the produced data by the number of revisions on disk, and summing over all production years, we have the storage size for `year`

### Static storage
To this we add a `static` storage according to 

```
  "static_disk": {
    "Ops space": {
      "2017": 1.3e+16,
      "2026": 6.5e+16
    },
    "Run1 & 2": {
      "2017": 0
    }
  },
  "static_tape": {
    "Run1 & 2": {
      "2017": 1.21e+17
    }
  },
```

with obvious meaning.

### Disk/Tape capacities
   
the disk and tape capacity are computed in the same way as cpu expected capacity (method 2) using the following parameters 

```
  "capacity_model": {
....
   "disk_delta": {
      "2017": 5.7e+16
    },
    "disk_lifetime": 5,
    "disk_start": 1.5e+17,
    "disk_year": 2017,
    "tape_delta": {
      "2017": 6e+16
    },
    "tape_lifetime": 8,
    "tape_start": 2.45e+17,
    "tape_year": 2017
  },
```

as well as `improvement_factors::disk` and `improvement_factors::tape` with the obvios meaning.

