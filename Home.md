# Welcome!

## Project Motivation

An Autonomous Underwater Vehicle (AUV) is tasked with imaging plankton in the upper water column. The imaging is done using a SilCam  mounted in a fixed position on a AUV, pointing parallel to the yaw direction of the vehicle. However, the presence of the approaching AUV disrupts the plankton, causing the zooplankton to shy away from the AUV, which in turn induces a systematic error in the measured plankton distribution.

In order to tackle this problem the AUVs propeller is occasionally disabled, simultaneously exploiting the AUVs natural buoyancy to let water flow through the capture volume. The center of buoyancy, however, is at the tail end of the AUV, causing the vehicle to float to the surface while pitching down towards the seabed. This, in turn, reduces the volume of water flowing through the camera capture volume, consequently reducing the sampling size of the plankton.

In order to solve this problem, a DUNE task of type maneuver was implemented. The maneuver will first steer the AUV to an operator specified way-point and depth, then let the AUV float towards the surface while monitoring the vehicle pitch angle, while occasionally actuating the propeller in order to keep the pitch as steep as possible. There is naturally a trade-off between pitch-angle and actuation, which should be specified as a task parameter.