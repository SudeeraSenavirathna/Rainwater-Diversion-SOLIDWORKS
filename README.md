# Rainwater Collection and Diversion System

A SOLIDWORKS assembly for a roof-fed rainwater collection system. The design brings together a roof and gutter, a rain sensor, a water quality measuring unit, a motorised three-way diverter valve and separate tanks for clean and contaminated water.

**Start with [Full System Assembly.SLDASM](cad/Full%20System%20Assembly.SLDASM).** Download the entire repository so SOLIDWORKS can locate the individual parts and tank assemblies.

## Open the design

1. On GitHub, choose **Code → Download ZIP** and extract the archive. You can also clone the repository.
2. In SOLIDWORKS, choose **File → Open** and select the full assembly in the cad folder.
3. Use **References** in the Open dialog to check where SOLIDWORKS will look for components. If a path points to another machine, select the matching file in the extracted cad folder.
4. Open the assembly, resolve lightweight components and press **Ctrl+Q** to rebuild. Check the FeatureManager tree for missing components and mate errors.

The original filenames and shared directory are intentional. Use SOLIDWORKS reference management if you move or rename components.

## Design walkthrough

| Area | What to inspect |
| --- | --- |
| Collection | Follow the roof edge to the gutter and check the connection to the inlet pipe. |
| Sensing | Locate the rain sensor and measuring unit relative to the water path. |
| Diversion | Trace both valve outlets to their respective tank pipes. |
| Storage | Open the two tank subassemblies to inspect the outlets and surrounding clearance. |

The [component guide](docs/components.md) links all four assemblies and 13 parts. The [review checklist](docs/review.md) covers reference checks and mechanical inspection.

## Scope

This repository contains native mechanical CAD files. The sensor and valve models represent hardware. The project does not include control software, water quality thresholds, hydraulic calculations or test data. The tank names indicate intended use and do not establish that collected water is safe to drink.
