# EV-Charging-Load-Impact-on-a-UAE-Residential-Grid-Feeder
A Python model that tests how electric vehicle (EV) home charging affects the peak load of a residential distribution feeder in the UAE, and how much of that impact can be removed by shifting charging to off-peak hours.

Status: Complete | Language: Python | Type: Independent project

Overview

As EV adoption grows, many vehicles will be plugged in at the same time in the evening, when household demand is already high. This project models a feeder serving 1,000 households and compares two charging behaviours across three EV adoption levels:

Unmanaged charging: vehicles charge in the evening when they are plugged in.
Managed charging: the same charging energy is shifted to overnight, off-peak hours.

Adoption scenarios of 10%, 20% and 30% EV penetration are based on the UAE's published EV adoption targets. Baseline household load profiles are calibrated to published UAE utility peak-demand patterns.

Key result

EV penetration	Unmanaged evening charging	Managed off-peak charging

10%	[add result]	[add result]

20%	[add result]	[add result]

30%	up to +16.7% peak load	0% increase in peak load

Overnight charging served the same EV energy demand as unmanaged charging with no increase in the feeder's peak demand.

Feeder load profile: unmanaged vs managed charging


Method
Baseline load: build a 24-hour load profile for 1,000 households, calibrated to published UAE utility peak-demand patterns.
EV scenarios: add EV charging load at 10%, 20% and 30% penetration, based on UAE adoption targets.
Charging behaviours: simulate unmanaged evening charging and managed off-peak charging.
Compare: measure the change in feeder peak load against the baseline for each scenario.

Full assumptions (charger rating, energy per vehicle, charging start times and so on) are documented in the report: report/.

Repository structure
ev-charging/

├── README.md

├── ev_charging_model.py     # main simulation  

├── data/                    # baseline load inputs

├── results/                 # plots and output tables

└── report/                  # assumptions, methodology and results


Python, grid load modelling, EV charging scenarios.

Limitations and next steps
Results depend on the assumed baseline profile and charging behaviour, which are stated in the report.
Possible extensions: feeder voltage and transformer loading analysis, time-of-use tariff signals, a mix of home and public charging.
Author

Mohit Kumar | B.Tech, Energy Science and Engineering, IIT Delhi - Abu Dhabi Campus (2025-2029) LinkedIn | GitHub
