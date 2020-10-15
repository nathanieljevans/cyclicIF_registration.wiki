# Setting up a remote jupyter kernel

These are my personal notes for how to host a jupyter kernel on exahead and connect to it from a local browser. The alternative (and easier method) is to use `exajupyter.ohsu.edu`. However, this method does not let you manage custom python environments and you can only access from a campus network or via citrix.

OHSU instructions can be found (via citrix) [here](https://accdoc.ohsu.edu/exacloud/guide/jupyter/).

port forwarding through acc (off campus) will require some additional setup, which can be found [here](http://accdoc.ohsu.edu/main/howto/remote/#ssh-controlmaster). Essentially, exahead can only be accessed from acc, so to host a kernel on exahead1, you have to connect the kernel port to ACC then to your local machine. 

## Procedure

0. Read the docs above and set up your local `~.ssh/config` file as described in the port forwarding instructions.

1. Spawn a jupyter notebook kernel (`spawn_jupyter.sh` example can be found below) 

> $ sbatch spawn_jupyter.sh 

        - may need to change settings in `spawn_jupyter.sh` for different node configs (mem, cpu, partition, gpu, ...)
        - also, keep in mind that the jupyter file browser will open where you call it and can only navigate *down* the file structure. So either, navigate to the appropriate folder or, add a local symbolic link to the top directory. 
        - additional note, for the kernel to start can take a significant amount of time (5-10 minutes) for some reason - it's on my todo list to bring this up with ACC. May have something to do with the local python enviromment. 

2. Port forward
        a. find the .log file created by step 1, path will be specified in `spawn_jupyter.sh`
        b. `$ cat <logname>.log` file will show the contents, in it, there will be instructions to do port forwarding
        c. from a new terminal (on your local machine, eg no ssh yet), use the command from (b), which should look like:                `$ ssh evansna@exahead1.ohsu.edu -L 9397:exanode-1-17:9397`

3. connect to jupyter kernel from web browser
        a. in the log file, there will be a url link to connect to the jupyter notebook. Paste this into a web browser and. The url should look like:
        `http://127.0.0.1:9397/?token=f27e8671d9486ad4edfc020f2417ae9b25812d6285fed67f`

As a final note, importing libraries for the first time in the notebook can take a significant amount of time (5-10 minutes) - on my todo list to bring this up with ACC. 

--- 
your sbatch script, (`spawn_jupyter.sh`  above) should look something like this (this is included in the exacloud docs too).
---

```bash
#!/bin/bash
#SBATCH --partition exacloud
#SBATCH --account ngsdev
#SBATCH --cpus-per-task 6
#SBATCH --mem 32G
#SBATCH --time 5:00:00
#SBATCH --job-name jupyter-evans
#SBATCH --output=jupyter_evans_%j.log
pwd; hostname; date

# Path to environment containing jupyter
# make sure this is your local anaconda - this is how you manage custom environments
JUPYTER_ENV=/home/exacloud/lustre1/NGSdev/evansna/external/anaconda3

source $JUPYTER_ENV/bin/activate

# if you want to run a specific conda environment... 
conda activate cycIF_reg

node=$(hostname -s)
port=$(shuf -i8000-9999 -n1)

echo "Node: ${node}"
echo "Port: ${port}"
echo
echo "Example connection string:"
echo "  $ ssh ${USER}@exahead1.ohsu.edu -L ${port}:${node}:${port}"
echo
echo "Once the ssh connection is established, copy the URL printed below which"
echo "starts with http://127.0.0.1:${port}"
echo
echo "Navigate to that URL in your local browser."

srun jupyter-notebook --no-browser --port=${port} --ip=${node}
```
