---
layout: project
title: MAE 4272 Wind Turbine Blade Design
description: Designed, modeled, and wind-tunnel tested a 3D-printed small-scale wind turbine rotor
technologies: [CAD (Fusion 360), Blade Element Momentum (BEM), Aerodynamics, Wind Tunnel Testing, Data Analysis]
image: /assets/images/blade-cad-hero.png
---

# Small-Scale Wind Turbine Blade Design (MAE 4272)

### Project Overview
For MAE 4272 (Fluids and Heat Transfer Laboratory), our team of four (*The Blade Bandits*) was tasked with designing, fabricating, and testing a three-blade horizontal-axis wind turbine rotor to maximize shaft power extraction at a fixed operating speed. The blades were constrained to a maximum 6-inch radius, a 2-inch downstream axial envelope to clear the nacelle, and SLA 3D printing in Accura 25 resin. We targeted a design operating point of 2000 RPM at 5 m/s wind speed (tip-speed ratio $\lambda = 7.45$) and a power coefficient of $C_p = 0.30$, while staying safely within the 0.035 N·m torque and 3500 RPM limits of the test rig's magnetic particle brake.

### Design Process
To maximize aerodynamic efficiency at low Reynolds numbers, we selected the **SG6043** airfoil over the baseline NACA 4412, gaining an 18% improvement in peak lift-to-drag ratio ($L/D$) and a higher design lift coefficient ($C_L = 1.37$) that reduced required blade area and skin-friction drag. Using Blade Element Momentum (BEM) and Betz momentum theory, we optimized the spanwise pitch twist ($30.1^\circ$ total twist to maintain an optimal $8^\circ$ angle of attack) and chord taper (0.333 taper ratio, tapering from 34.2 mm at the root to 11.4 mm at the tip). Structural analysis at the worst-case 7 m/s wind speed confirmed a root bending stress of 4.12 MPa—yielding a 13.8 factor of safety on the Accura 25 material—before we generated the final 3D lofted geometry in CAD.

![CAD Model of the Final SG6043 Blade](/assets/images/blade-cad-model.png)
*Figure 1: Final 6-inch SG6043 wind turbine blade CAD model showing spanwise taper, $30.1^\circ$ pitch twist, and hub attachment geometry.*

### Testing Summary & Results
We fabricated the blades via SLA printing and evaluated the assembled rotor in the Upson 256 wind tunnel across three wind speeds (4.49 m/s, 5.09 m/s, and 6.22 m/s). For each run, we incrementally increased the Placid Industries B5Z magnetic particle brake load in a single direction to avoid hysteresis, recording torque, RPM, and Pitot tube velocity until stall. The rotor satisfied all geometric, structural, and safety constraints, surviving up to 3290 RPM with zero damage and achieving a peak output of **1.592 W at 2171 RPM** (6.22 m/s)—closely matching our 2000 RPM target. All three runs stalled at a consistent tip-speed ratio ($\lambda \approx 6.40\text{–}6.46$), validating our twist distribution. While our peak $C_p$ of 0.111 fell short of the 0.30 target, post-test analysis traced the loss to higher viscous drag and laminar separation in the wind tunnel's actual operating regime ($Re \approx 25{,}000\text{–}35{,}000$ vs. the $50{,}000\text{–}100{,}000$ design polars), providing a clear roadmap for a second-iteration redesign.

![Experimental Power Curves and Cp vs. TSR](/assets/images/blade-power-curves.png)
*Figure 2: Experimental mechanical power output vs. rotation rate across all three tested wind speeds, demonstrating peak power near the 2000 RPM design speed.*

### My Contribution
*[Replace this paragraph with your specific role on the team—for example: "I led the aerodynamic modeling and BEM optimization in MATLAB/Python, generated the 20-station lofted CAD geometry in Fusion 360, and developed the data-processing pipeline to compute shaft power, $C_p$, and tip-speed ratio from the wind tunnel runs."]*