# The-Detail-of-DynPurge
Here, we will introduce the pseudo-code of the method "DynPurge" from the paper titled "DynPurge: Dynamic Point Removal via Spatiotemporal Distribution Range in Global-Scale LiDAR Maps," as well as its effectiveness in removing dynamic point clouds across different datasets. The validation was conducted on the following datasets: the SemanticKITTI dataset, the MCD dataset, and the Argoverse 2 dataset. It is worth noting that these datasets were collected using different LiDAR sensors: a Velodyne HDL-64E LiDAR sensor, a Livox MID-70 LiDAR sensor, and two VLP-32C LiDAR sensors, respectively.

<img width="598" height="400" alt="web0" src="[https://github.com/user-attachments/assets/8ad95fe5-876d-4b91-9e1f-1b808e5052d8](https://github.com/user-attachments/assets/19f25227-98fd-4fec-9841-7a1ec376f27f)" />


The pseudo-code of the algorithm:

![pseudo-code](https://github.com/user-attachments/assets/27d53a27-7c25-403d-b24f-7076059fd12d)


The results of SemanticKITTI dataset:

sequence 00

<img width="100" height="200" alt="web1" src="https://github.com/user-attachments/assets/8ad95fe5-876d-4b91-9e1f-1b808e5052d8" />

sequence 01

<img width="580" height="401" alt="web2" src="https://github.com/user-attachments/assets/b83ba78d-0404-4e57-ae12-18c9eb1fb501" />

sequence 06

<img width="617" height="401" alt="web3" src="https://github.com/user-attachments/assets/267b998d-065d-4068-9d82-4d4e30fbd485" />

The results of MCD dataset:

tuhh\_night\_08

![web4](https://github.com/user-attachments/assets/13da9c33-2254-4c7f-8723-10f5995ae2a2)


The results of Argoverse 2 dataset:

![web5](https://github.com/user-attachments/assets/c9531af2-ccd7-4098-8eda-e7bad87ea185)
