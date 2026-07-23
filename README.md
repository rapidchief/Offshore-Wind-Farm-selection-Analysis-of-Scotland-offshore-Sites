Scotland Wind site Analysis

Preliminary technical feasibility study for a 1000 MW offshore wind farm off the east coast of Scotland, prepared as part of the Advanced Analysis of Offshore Systems coursework at the University of Rostock (Chair of Wind Energy Technology).

Overview

The study takes a proposed offshore wind development from site selection through to a preliminary business case, combining publicly available environmental and geographical data (via QGIS) with engineering analysis to evaluate site suitability and develop an initial wind farm concept.

Site: North Sea, off the east coast of Scotland (E1 lease area, ~66–71 m water depth) Target capacity: ~1000 MW Turbine: 67 × Vestas V236-15.0 MW (236 m rotor diameter) Foundation: Four-legged steel jacket with driven piles

Report Structure
Introduction – project background, site geographical information, standards & guidelines (IEC 61400 series, DNV)
Basis of Design – substructure, wind turbine, and substation selection
Site Conditions and Assessment – wind resource (Weibull distribution), wave/metocean conditions, seabed characterisation, environmental & ecological constraints
Wind Farm Configuration – turbine layout and Annual Energy Production (AEP)
Business Case – CAPEX, OPEX, and Levelized Cost of Energy (LCOE)
Summary & Future Work
Key Results
Parameter	Value
Installed capacity	1005 MW (67 × 15 MW turbines)
Gross AEP (no wake losses)	5,311.5 GWh/year
Net AEP (10% wake loss, reference case)	4,780.4 GWh/year
Effective capacity factor	~54.3%
Estimated CAPEX	~€2.40 billion (~€2.39M/MW)

Wind resource was characterised using a Weibull distribution (k = 2.45, c = 10.95 m/s at 100 m hub height, based on 2025 site data), combined with the Vestas V236-15.0 MW power curve to derive AEP. Site selection used a multi-criteria benefit analysis over wind, wave, bathymetry, seabed, environmental, and logistical constraints.

Contents of this Repository
report/
└── Scotland Wind site Analysis
Methodology Notes
Site suitability assessed via multi-criteria analysis in QGIS, layering wind, wave, bathymetry, seabed, marine protected areas, shipping, and fisheries data.
Substructure selection driven by water depth (66–71 m) and seabed conditions (sand / slightly gravelly sand), favouring a steel jacket over a monopile.
Turbine layout uses a rotated grid at 4.5 rotor-diameter spacing, oriented along the dominant wind sector (~230°) to reduce wake losses.
Economic assessment benchmarked against IEA, WindEurope, NREL, and DNV cost data for comparable North Sea fixed-bottom projects, since the study sits at the conceptual design stage (no contractor quotations).
Disclaimer

This is a preliminary, coursework-level feasibility assessment. Metocean values, geotechnical data, and cost estimates are based on desk-study and industry-benchmark data rather than site-specific surveys, and results should not be used for investment or engineering decisions without further site investigation (met mast / floating LiDAR campaign, CPT/borehole geotechnical survey, detailed wake modelling, and contractor-level cost quotations).

Author

Mathew Mathew George MSc Sustainable Maritime Engineering, University of Rostock mathew.george@uni-rostock.de
