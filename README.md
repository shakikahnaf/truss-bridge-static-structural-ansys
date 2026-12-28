# Truss Bridge: Static Structural Analysis in Ansys Mechanical

Linear static analysis of a 4 m long, 13-member steel truss bridge. Both ends are held in place and a 30 kN load acts downwards at each of the three inner joints of the bottom chord.

Exercise from the course *Virtual Prototyping* (M.Sc., Università degli Studi della Tuscia). CAD in SolidWorks, simulation in Ansys Mechanical 2026 R1 Student.

<p align="center"><img src="total_deformation.png" width="820" alt="Total deformation contour of the truss bridge"></p>
<p align="center"><em>Total deformation: maximum 0.400 mm at the middle of the bottom chord. The deformed shape is exaggerated.</em></p>

## Results

| Quantity | Ansys | Excel model |
|---|---|---|
| Midspan deflection | 0.4001 mm | 0.4024 mm * |
| Vertical reaction at each support | 45.00 kN | 45.00 kN |
| Horizontal reaction at each support | 44.98 kN | 45.00 kN |
| End diagonals (members 2 and 13) | −63.44 kN | −63.64 kN |
| Top chord (members 6 and 10) | −59.76 kN | −60.00 kN |
| Outer verticals (members 3 and 11) | 29.86 kN | 30.00 kN |
| Inner diagonals (members 5 and 9) | 20.83 kN | 21.21 kN |

\* Adjusted to the member area used in Ansys, see [Checks](#checks). The Ansys member forces are calculated from the joint displacements.

The largest axial stress is 17.6 MPa, in compression, in the end diagonals.

The end diagonals and the top chord are in compression; the inner diagonals and the outer verticals are in tension. The bottom chord carries almost nothing, because both supports are fixed horizontally: they take the thrust that the bottom chord would carry if one end could slide.

## Setup

| Item | Value |
|---|---|
| Analysis | Static structural, linear elastic, line bodies (beam elements) |
| Geometry | 4 panels of 1 m, 1 m high, 13 members, 8 joints |
| Cross-section | Solid square, 60 × 60 mm (3600 mm²) |
| Material | Structural steel, E = 200 GPa, ν = 0.3, density 7850 kg/m³ |
| Supports | X, Y and Z displacement fixed to zero at both bottom ends |
| Loads | 30 kN downwards at x = 1, 2 and 3 m on the bottom chord. Self-weight is not included |
| Mesh | 1464 quadratic beam elements (BEAM188) |

## Checks

**Equilibrium.** The total load is 3 × 30 = 90 kN, and the two vertical reactions add up to 90 kN.

**Excel model.** `Truss_Bridge_FEM.xlsx` is a separate finite element calculation of the same bridge as an ideal pin-jointed truss. It assumes a member area of 1000 mm², not the 3600 mm² used in Ansys, so its midspan deflection is 1.4485 mm. Deflection is proportional to 1/area: 1.4485 × 1000/3600 = 0.4024 mm. The member forces do not depend on the area. The midspan deflection then agrees with Ansys to within 0.6 %, and the force in every loaded member to within 2 %.

**Why they are not identical.** An ideal truss has pinned joints, so its members carry only axial force. In the Ansys model the members are beams rigidly connected at the joints, so they also bend slightly:

<p align="center"><img src="total_bending_moment.png" width="820" alt="Total bending moment contour of the truss bridge"></p>
<p align="center"><em>Total bending moment: maximum 0.124 kN·m, which is 3.5 MPa of bending stress, small compared with the 17.6 MPa axial stress.</em></p>

Buckling of the compression members was not analysed.

## Files

| File | Content |
|---|---|
| `total_deformation.png`, `total_bending_moment.png`, `total_shear_force.png` | Contours exported from Ansys Mechanical |
| `Truss_Bridge_FEM.xlsx` | Finite element calculation in Excel |
| `Truss Bridge 1.SLDPRT` | SolidWorks part |
| `Truss_bridge_Ansys_project.zip` | Complete Ansys Workbench project with mesh, setup and solved results |

Joint numbering in the Excel file: 1, 2, 4, 6, 8 along the bottom chord from left to right, and 3, 5, 7 along the top chord.

## Open the project in Ansys

1. Download `Truss_bridge_Ansys_project.zip` and extract the whole zip to a short path such as `C:\Ansys`. Windows can lose files whose full path is longer than 260 characters.
2. Keep `Truss_bridge.wbpj` and the `Truss_bridge_files` folder side by side.
3. Open `Truss_bridge.wbpj` in Ansys Workbench 2026 R1 or later.

The geometry is stored inside the project, so nothing needs to be re-linked.
