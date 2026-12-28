<div align="center">

# 1983 Toyota Pickup 4WD (RN38) Build Log

**A project you can build yourself.**

Off-road · 3D printing · Raspberry Pi · Fabrication · TDI swap · DIY · CAN Bus · 3D scanning

[![License: GPL-3.0](https://img.shields.io/badge/License-GPL_3.0-blue.svg)](https://www.gnu.org/licenses/gpl-3.0)
![Status](https://img.shields.io/badge/status-early%20development-orange)

<!-- image source: https://media.toyota.ca/en/albums/1983/1983-toyota-trucks.html -->
<img src="https://github.com/user-attachments/assets/65ed5057-bf2d-4ba1-ba77-e49298aa0a2f" width="700" alt="RN38 Build Photo">

</div>


# What is this?

Comprehensive documentation of the partial restoration and modification of my 1983 Toyota Pickup 4WD. She's a 50/50 trail rig and daily driver.  

-   Project Overview

    -   Vehicle: 1983 Toyota Pickup 4WD
    -   Major Project: CBEA 2.0 TDI Engine Swap from 8P Audi
    -   Goals: Reliable daily driver with solid off-road capability and better power/economy

-   Key Components

    -   Engine: CBEA 2.0 TDI (toooned!)
    -   Transmission: R151F
    -   Other Upgrades: BMW CP3 HPFP, Fast Forward wiring, EHPS

-   Disclaimer

    This is my first time documenting a build like this publicly (and my first real go at a swap of  
    this magnitude). I’m learning as I go, so expect things to change, some rough edges, and the  
    occasional mistake. Feedback, corrections, and suggestions are very welcome!  


# CAD Work

CAD - Solidworks For Makers  
Scanner - Einscan Pro 2X 2020  

<https://github.com/user-attachments/assets/cdc6303a-8330-4c33-8ca4-62f4251baac9>  


# TDI Swap

-   CBEA/CJAA

    -   [EGR](./CAD/parts/tdi/block_off_plates)
    
    -   [Turbo](./docs/common_rail/turbo)
    
    -   [Oil Pan](./docs/common_rail/oil_pan)
    
    -   [Electrical](./docs/common_rail/electrical)
    
    -   [Fuel System](./docs/common_rail/fuel_system/)
    
    -   [Engine Mounts](./docs/common_rail/engine_mounts)
    
    -   [Exhaust](./docs/common_rail/exhaust)
    
    -   [Airconditioning](./docs/common_rail/airconditioning)

-   Supplementary

    -   [Vacuum Pump](./docs/common_rail/vacuum_pump)
    
    -   [Dashboard Display](./docs/dashboard)
    
    -   [Steering](./docs/common_rail/steering)


# Toyota Pickup

-   Brakes

    -   86 Toyota Pickup 4WD V6 hubs
    -   1st Gen Tacoma rotors
    -   1st Gen Tacoma calipers

-   Drivetrain

    -   e-locker differential (phase ii)
    -   R151f transmission (phase ii)


# Tasks & Progress

This is my living todo list for the build. Items are roughly in priority order.  

<table border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">


<colgroup>
<col  class="org-left" />

<col  class="org-left" />

<col  class="org-left" />

<col  class="org-left" />
</colgroup>
<thead>
<tr>
<th scope="col" class="org-left">Area</th>
<th scope="col" class="org-left">Task</th>
<th scope="col" class="org-left">Status</th>
<th scope="col" class="org-left">Notes</th>
</tr>
</thead>

<tbody>
<tr>
<td class="org-left">Engine / Mounts</td>
<td class="org-left">Design and fabricate engine mounts</td>
<td class="org-left">In Progress</td>
<td class="org-left">Welder is fixed! 😁 Chassis side mounts finished! Time to fit engine in the bay.</td>
</tr>


<tr>
<td class="org-left">Exhaust</td>
<td class="org-left">Route in CAD and cut once</td>
<td class="org-left">In Progress</td>
<td class="org-left">Version 1 done to get the mount out to laser</td>
</tr>


<tr>
<td class="org-left">Oil System</td>
<td class="org-left">Hybrid pan + Balance Shaft Delete (BSD)</td>
<td class="org-left">Started</td>
<td class="org-left">pan installed. BSD will be started when CBEA is pulled</td>
</tr>


<tr>
<td class="org-left">Fuel System v1</td>
<td class="org-left">CP4 + filter + lines routing</td>
<td class="org-left">Not Started</td>
<td class="org-left">Tank pickup, aux pump, and lines. Just to get the pickup running</td>
</tr>


<tr>
<td class="org-left">Fuel System v2</td>
<td class="org-left">CP3 and Fischer kit install</td>
<td class="org-left">Not Started</td>
<td class="org-left">Knockout timing kit while here</td>
</tr>


<tr>
<td class="org-left">Cooling</td>
<td class="org-left">Stock Radiator + Electric fans + piping</td>
<td class="org-left">Not Started</td>
<td class="org-left">pusher and puller fans or duals? Aluminum piping, learn to tig it!</td>
</tr>


<tr>
<td class="org-left">Intake plumbing</td>
<td class="org-left">Cold air intercooler + piping</td>
<td class="org-left">Not Started</td>
<td class="org-left">Mount in front of rad and push rad back, how much spacing?</td>
</tr>


<tr>
<td class="org-left">Electrical</td>
<td class="org-left">Full Fast Forward harness install</td>
<td class="org-left">Not Started</td>
<td class="org-left">Start when engine is in bay to get harness lengths for FF</td>
</tr>


<tr>
<td class="org-left">Steering</td>
<td class="org-left">EPS integration</td>
<td class="org-left">Not Started</td>
<td class="org-left">CAN Bus from raspberry pi</td>
</tr>


<tr>
<td class="org-left">Brakes</td>
<td class="org-left">Tacoma hub/rotor/caliper swap</td>
<td class="org-left">Done</td>
<td class="org-left">-</td>
</tr>


<tr>
<td class="org-left">CAN /Pi</td>
<td class="org-left">Dual CAN Bridge + MicroPDM</td>
<td class="org-left">Not Started</td>
<td class="org-left">Partial hardware in house need to order MicroPDM</td>
</tr>


<tr>
<td class="org-left">Air Conditioning</td>
<td class="org-left">Design AC system</td>
<td class="org-left">Not Started</td>
<td class="org-left">Compressor switches sides (was on right and now on left side)</td>
</tr>


<tr>
<td class="org-left">Fabrication</td>
<td class="org-left">Customize brackets &amp; Mounts</td>
<td class="org-left">Not Started</td>
<td class="org-left">Mocking up in CAD</td>
</tr>


<tr>
<td class="org-left">Documentation</td>
<td class="org-left">Update this build log</td>
<td class="org-left">Ongoing</td>
<td class="org-left">-</td>
</tr>
</tbody>
</table>


# Socials

[Instagram](https://www.instagram.com/kp61dude?igsh=b291eHM3bjZjZWVy&utm_source=qr)  
[YouTube](https://www.youtube.com/@Kp61dude_)  


# Third Party Content

The SSP PDF is copyrighted material from Volkswagen and included here for reference only.  

