# Queue Staffing Simulation with SimPy

A small operations analytics project by [Hussain Ali](https://github.com/itshussainsprojects). The question: **how many parallel servers are needed to keep a queue stable, and what changes when we add one more?**

## Project walkthrough

The project tests a staffing choice before committing resources. Holding arrival and service assumptions constant, it changes only the number of servers and observes the waiting time. The chart is one stored, synthetic run, not a real-world staffing guarantee.

![Saved SimPy notebook chart: waiting times by number of servers](images/staffing-scenario-comparison.png)

## Model

The notebook uses SimPy resources to simulate 500 minutes per scenario. Synthetic customers arrive at 3 per minute on average. Each server serves 2 per minute on average. Interarrival and service times are exponential; all scenarios use the same rates, changing only server count.

| Servers | Offered load per server | Mean wait in the saved run |
| --- | --- | ---: |
| 1 | 150% — overloaded | 87.27 min |
| 2 | 75% | 0.46 min |
| 3 | 50% | 0.07 min |

![Original notebook chart comparing waiting times for 1, 2 and 3 servers](images/staffing-scenario-comparison.png)

## What the result means

One server cannot match the arrival rate: backlog builds, so its finite-run average is **not** a steady-state estimate. Two servers are the first capacity that can meet demand under these assumptions; the third reduces waiting further. The difference between two and three is a staffing trade-off, not a universal recommendation.

This chart is an original stored output from one unseeded simulation. It only counts customers who started service before the simulation stopped. To use this for a staffing decision, repeat seeded runs, include backlog at the cutoff, report p90 waits and cost, and validate demand using real aggregate observations.

## Run it locally

1. Install dependencies: `python -m pip install -r requirements.txt`.
2. Open [queue-staffing.ipynb](queue-staffing.ipynb) in a Python notebook environment and run the code cell.
3. Expect variation between runs; this is a stochastic simulation. No private data is required.
