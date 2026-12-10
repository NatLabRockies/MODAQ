# MODAQ

This repo contains the LabVIEW source code for the <a href="https://www.nlr.gov/water/annual-report-2022/" target="_blank">Waterpower Group</a> at NLR's MODAQ Reference Design data acquisition and control system. 

The Reference Design serves as an introduction to MODAQ and to publicly share some of the core logic and functionality of the MODAQ codebase. This code is fully functional and can acquire data from an inertial navigation system and/or GPS and 3-phase voltage and current from PT/CTs. NLR has built elaborate, distributed, and high channel count systems with supervisory control and automation from this same basic codebase architecture. 

We encourage users to provide feedback through the Issues or Discussions tab in this repo or directly through water.power (at) nlr.gov. 

There are also mechanisms for us to assist or partner in your projects. Read more about <a href="https://www.nlr.gov/water/work-with-us.html" target="_blank">working with NLR</a> and see <a href="https://www.nlr.gov/workingwithus/technology-partnership-agreements" target="_blank">this table</a> for the types of agreements available. 

NLR Software Record number: SWR-24-58 “MODAQ (Modular Offshore Data Acquisition System)

>MODAQ documentation is available here: https://NatLabRockies.github.io/MODAQ/


## Changes for LabVIEW 2026 Release

1. Updated all VIs to LabVIEW 2026 - changed filenames to v1.2026
2. Removed some of the unnecessary configurator items
3. Changed the 3-phase power to measure split phase (2 phase) power. This was necessary for validation and can be undone.
