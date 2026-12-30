# tank-filling-mixing-draining
PLC-based tank filling, mixing and draining automation with HMI process visualisation.
Project Overview

An automated liquid tank processing system developed using PLC ladder logic and an HMI interface.

Main Operations

Automatic tank filling

Level-based sensor monitoring

Filling valve control

Timer-based mixing

Controlled draining

HMI process visualisation

Tools & Technologies

Delta ISPSoft

Delta PLC

Ladder Diagram (LAD)

Delta DOP HMI Emulator

Input / Output Mapping

The project uses digital inputs X0–X4, digital outputs Y0–Y3, timer T0 and internal bit M0.

Refer to Documentation/Tank_IO_List_Siemens_S7-1200_Mapping.xlsx for the Delta-to-Siemens symbolic tag mapping.

Siemens Integration

Proposed Siemens S7-1200 symbolic tags have been documented for future PLC-to-PLC communication. Communication configuration and physical validation are pending.

Project Status

PLC ladder logic developed.

HMI screen developed.

Compilation completed with 0 errors and 0 warnings.

Hardware validation and Siemens integration remain future work.

Repository Structure

PLC_Program/ — Original ISPSoft project files.

HMI_Screenshots/ — HMI screenshots.

Documentation/ — I/O mapping and technical documentation.
