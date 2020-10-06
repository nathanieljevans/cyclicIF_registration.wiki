OHSU Mills Lab Cyclic IF walk-through 

# Step 1 

Log onto exahead 

# Step 2 

Start interactive session by running: 

```bash
$ srun -A millslab -p light --pty bash -i
```

# Step 3 

Transfer your image files to exacloud by using the `smbclient`

```bash
$ cd path/to/images/directory 
$ smbclient //rdsdcw.ohsu.edu/MillsLab -U evansna -W OHSUM01
smb: get /path/to/files/*.tif  
```

`smbclient` can navigate with ls,cd to traverse file structure. 

# Step 4

Activate the conda environment by running: 

```bash
$ conda activate cycIF_reg
``` 

To create the environment, navigate to `enviroment.yml` and run: 

```bash
$ conda env create -f environment.yml
```

For more information on managing conda enviroments, see [this](https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html#creating-an-environment-from-an-environment-yml-file) 

# step 5 

```bash 
$ ./run_registration.sh --input /home/exacloud/lustre1/NGSdev/evansna/cyclicIF/data --output /home/exacloud/lustre1/NGSdev/evansna/cyclicIF/output --slide S1 --scene Scene-1
```

Or in parrallel: 

```bash 
$ ./run_registration_batch.sh --input /home/exacloud/lustre1/NGSdev/evansna/cyclicIF/data --output /home/exacloud/lustre1/NGSdev/evansna/cyclicIF/output --slide S1 --scene Scene-1
```

# step 6 

aggregate results by running: 

```bash
$ python aggregate_results.py --dir /home/exacloud/lustre1/NGSdev/evansna/cyclicIF/output
```

This will create or overwrite `aggregated_results.csv` in `/home/exacloud/lustre1/NGSdev/evansna/cyclicIF/output`. 

Registered images will be available in `/home/exacloud/lustre1/NGSdev/evansna/cyclicIF/output` in the following file structure: 

```bash 
output
│  └ registration_results.csv 
│       
│
└───<slide_name_01>
│   │
│   │       
│   └───<scene_name_01>
│   │     │
│   │     │
│   │     └──<core_label_01>
│   │     │      └ batch_log_file.log
│   │     │      └ core_meta.csv
│   │     │      └ registration_eval.csv
│   │     │      └ registered_core=1_round=R1_color=c1.tif
│   │     │      └ ...
│   │     │      └ unregistered_core=1_round=R1_color=c1.tif
│   │     │      └ ...
│   │     │
```