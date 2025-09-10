# The-Detail-of-DynPurge
Here, we will introduce the pseudo-code of the method "DynPurge" from the paper titled "DynPurge: Dynamic Point Removal via Spatiotemporal Distribution Range in Global-Scale LiDAR Maps," as well as its effectiveness in removing dynamic point clouds across different datasets. The validation was conducted on the following datasets: the SemanticKITTI dataset, the MCD dataset, and the Argoverse 2 dataset. It is worth noting that these datasets were collected using different LiDAR sensors: a Velodyne HDL-64E LiDAR sensor, a Livox MID-70 LiDAR sensor, and two VLP-32C LiDAR sensors, respectively.

<img width="929" height="529" alt="used_10" src="https://github.com/user-attachments/assets/fade7482-8234-4fca-9e38-bb89302dcc9a" />

The pseudo-code of the algorithm:
![pseudo-code](https://github.com/user-attachments/assets/27d53a27-7c25-403d-b24f-7076059fd12d)


The results of SemanticKITTI dataset:
frames 4380-4500 (sequence 00)

frames 180-390 (sequence 01)

frames 900-1140 (sequence 02)

frames 90-300 (sequence 03)

The results of MCD dataset:
frames 4622–5342 (tuhh\_night\_08)


The results of Argoverse 2 dataset:
