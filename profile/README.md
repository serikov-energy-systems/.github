### Energy systems · Mikhail Serikov

Energy system and grid models for planning under weather, climate and policy uncertainty.
Self-directed research studies on public data by [Mikhail Serikov](https://github.com/michaelserikov) (M.Sc. Ocean and Climate Physics, Universität Hamburg). Each README states what is observed, what is assumed and how the results were checked.

#### Weather, climate and adequacy
- **[de-power-adequacy](https://github.com/serikov-energy-systems/de-power-adequacy)** (flagship): resource adequacy of the German power system across 35 weather years (LOLE, EENS, ELCC) and under CMIP6 climate change factors
- [eu-weather-years-pypsa](https://github.com/serikov-energy-systems/eu-weather-years-pypsa): which weather year to design a renewable power system for (PyPSA capacity expansion, 40 weather years)
- [eu-power-stress-storylines](https://github.com/serikov-energy-systems/eu-power-stress-storylines): stressful events in the European power system from 2015-2025 observations to SSP3-7.0 storylines (ERA5, CESM2, PyPSA)
- [at-power-adequacy](https://github.com/serikov-energy-systems/at-power-adequacy): the Austrian power system across 29 weather years, with hydropower
- [energy-uncertainty-characterization](https://github.com/serikov-energy-systems/energy-uncertainty-characterization): input uncertainty of a planning model from data and the regret of plans

#### Energy system models
- [sweden-biomass-times-mini](https://github.com/serikov-energy-systems/sweden-biomass-times-mini): TIMES-inspired energy system model of Sweden 2025-2050, forest biomass allocation (GAMS)
- [messageix-westeros-residual-emissions](https://github.com/serikov-energy-systems/messageix-westeros-residual-emissions): scale-up rates and carbon removal in the MESSAGEix Westeros teaching model
- [de-district-heating](https://github.com/serikov-energy-systems/de-district-heating): investment and dispatch of a district heating network on the way to 2045 (Pyomo, HiGHS)
- [nordic-hydro-unit-commitment](https://github.com/serikov-energy-systems/nordic-hydro-unit-commitment): unit commitment of the German thermal fleet and water values of Norwegian hydropower (SDP)
- [h2-industry-europe](https://github.com/serikov-energy-systems/h2-industry-europe): steel and ammonia pathways in nine European regions
- [regional-biogas-flex](https://github.com/serikov-energy-systems/regional-biogas-flex): the value of flexible biogas production in a Swedish region
- [ptx-methanol-techno-economics](https://github.com/serikov-energy-systems/ptx-methanol-techno-economics): power-to-methanol: process balances, pinch analysis and dispatch
- [digital-energy-module](https://github.com/serikov-energy-systems/digital-energy-module): data centers and digital control of demand in an energy system model
- [north-sea-msp-tradeoffs](https://github.com/serikov-energy-systems/north-sea-msp-tradeoffs): offshore wind, nature protection and fishing in the eastern North Sea

#### Grids and planning
- [de-bidding-zones](https://github.com/serikov-energy-systems/de-bidding-zones): one German bidding zone against a north/south split on the open transmission grid (flow-based, redispatch, nodal benchmark)
- [de-feeder-storage-risk](https://github.com/serikov-energy-systems/de-feeder-storage-risk): battery or reinforcement on a medium-voltage feeder, two-stage planning with EVPI by uncertainty source
- [hamburg-ebus-scheduling](https://github.com/serikov-energy-systems/hamburg-ebus-scheduling): electric bus scheduling with opportunity charging on the Hamburg HVV timetable, ALNS, CP-SAT and MILP on one cost function, winter consumption scenarios, FastAPI service (assumed costs, no operator data)
- [tyndp-exit-tracing](https://github.com/serikov-energy-systems/tyndp-exit-tracing): what happens to German transmission investments after they leave the TYNDP
- [de-grid-delay-pypsa-eur](https://github.com/serikov-energy-systems/de-grid-delay-pypsa-eur): what delayed HVDC corridors change (PyPSA-Eur)
- [power-grid-state-estimation](https://github.com/serikov-energy-systems/power-grid-state-estimation): state estimation, bad data and monitoring on IEEE test systems
- [cgmes-qa](https://github.com/serikov-energy-systems/cgmes-qa): data quality rules and load flow checks for CGMES grid models
- [pv-regional-smoothing](https://github.com/serikov-energy-systems/pv-regional-smoothing): variability of regional PV production in Germany and southern Norway

#### Hydropower
- [hydro-sddp-julia](https://github.com/serikov-energy-systems/hydro-sddp-julia): water values of Austrian storage hydropower with SDDP.jl
- [nordic-inflow-forecast](https://github.com/serikov-energy-systems/nordic-inflow-forecast): 1-7 day inflow forecasts for four Swedish catchments with Shyft

#### Flexibility and control
- [datacenter-fleet-flexibility](https://github.com/serikov-energy-systems/datacenter-fleet-flexibility): flexibility functions of one data center and a fleet of 50
- [no-building-flex-mpc](https://github.com/serikov-energy-systems/no-building-flex-mpc): predictive control and flexibility of a heated building
- [feeder-flex-coordination](https://github.com/serikov-energy-systems/feeder-flex-coordination): value stacking on a congested low-voltage feeder
- [heat-grid-coupling](https://github.com/serikov-energy-systems/heat-grid-coupling): district heating heat pumps on a medium-voltage feeder
- [grid-safe-rl](https://github.com/serikov-energy-systems/grid-safe-rl): constrained reinforcement learning for batteries on a feeder
- [opinion-dynamics-energy](https://github.com/serikov-energy-systems/opinion-dynamics-energy): opinion dynamics on networks and a feeder planning decision

#### Data engineering
- [energy-data-pipeline](https://github.com/serikov-energy-systems/energy-data-pipeline): charging infrastructure and public transport data with dbt, DuckDB and Spark
- [forecast-stream-cs](https://github.com/serikov-energy-systems/forecast-stream-cs): Kafka forecast validation service in C#
- [de-wind-site-data](https://github.com/serikov-energy-systems/de-wind-site-data): the German wind turbine register turned into checked site data

**Related:** storm damage to the grid in [serikov-climate-risk](https://github.com/serikov-climate-risk) and market valuation of storage in [serikov-power-markets](https://github.com/serikov-power-markets)
