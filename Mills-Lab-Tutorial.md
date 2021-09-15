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

# Step 1: Activate conda environment and mount z network drive on WSL

[mounting instructions](https://github.com/nathanieljevans/cyclicIF_registration/wiki/mounting-RDS-partition-on-WSL). 

![](https://github.com/nathanieljevans/cyclicIF_registration/blob/master/docs/step1.gif) 

# Step 2: Initialize project folder 

![](https://github.com/nathanieljevans/cyclicIF_registration/blob/master/docs/step2.gif) 

# Step 3: Update paths in "run_experiment_registration.sh" 

Use WSL file structure. Note, in the gif below, I missed several changes:   
line 11 ->  `output_dir` should have been changed to: `/mnt/e/CycIF_analysis/registration_outputs/registered_cores/`    
line 54 -> `$dedust_out` should be replaced by `$data_dir`  
Additionally, there were multiple redundant lines (I was using during dev)  

These changes have since been updated in the repo, so `init_project.sh` will copy the updated (and improved) files into your project folder.   

![](https://github.com/nathanieljevans/cyclicIF_registration/blob/master/docs/step3.gif) 

# Step 4: Update/check "config.py" parameters 

Note, I don't actually change anything of importance in the below gif. It's intended to give you an overview of the `config.py` file. 

![](https://github.com/nathanieljevans/cyclicIF_registration/blob/master/docs/step4.gif) 

# Step 5: Run the registration 

![](https://github.com/nathanieljevans/cyclicIF_registration/blob/master/docs/step5.gif)




















