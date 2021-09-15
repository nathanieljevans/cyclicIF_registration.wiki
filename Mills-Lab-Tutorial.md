# Tutorial 

This is a brief overview of how to run the cyclicIF registration pipeline on the Mills Lab workstation (RWS1360).

This tutorial assumes that: 

1. Windows subsystem linux (WSL) has been installed properly, for instructions, see [here](https://docs.microsoft.com/en-us/windows/wsl/install-win10). 
2. The proper conda environment has been installed, more info [here](https://towardsdatascience.com/a-guide-to-conda-environments-bc6180fc533). 
3. The unregistered images are located on the MillsLab server (\\rdsdcw.ohsu.edu), which should be mapped to the Z:\\ drive. Info on mapping a network drive [here](https://support.microsoft.com/en-us/windows/map-a-network-drive-in-windows-10-29ce55d1-34e3-a7e2-4801-131475f9557d). 
4. We have space and access to the D:\\ drive to save our outputs to. 
5. Assumes the github repo has been installed in the Public folder. Info [here](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository) 

For this example, we will register the images located in the folder: `Z:\Marilyne\Axioscan\6-Dhivya\split\No_Scene`   (WSL file structure: `/mnt/z/Marilyne/Axioscan/6-Dhivya`)   
Output will be saved to the folder: `D:\cyclicIF_outputs\6_Dhivya_EXAMPLE`     (WSL file structure: `/mnt/d/cyclicIF_outputs`) 

--- 
--- 

# Step 1: Activate conda environment and [mount z network drive on WSL[(https://github.com/nathanieljevans/cyclicIF_registration/wiki/mounting-RDS-partition-on-WSL). 

![](./step1.gif) 

# Step 2: Initialize project folder 












