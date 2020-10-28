1. Install the windows subsystem linux (WSL). Instructions can be found [here](https://docs.microsoft.com/en-us/windows/wsl/install-win10). Please note, this may or may not require admin privileges, depending on if the DISM has been run to enable WSL. If it has, you can just download `Ubuntu` from the Windows store. 

2. Install [Anaconda](https://docs.anaconda.com/anaconda/install/linux/) on WSL (eg. use the `ubuntu` terminal). 

```bash 
$ wget https://repo.anaconda.com/archive/Anaconda3-2020.07-Linux-x86_64.sh
$ chmod +755 Anaconda3-2020.07-Linux-x86_64.sh
$ ./Anaconda3-2020.07-Linux-x86_64.sh
```

You may need to initialize conda, this can be done by restarting the terminal or using `$ source ~/.bashrc`. 
If this doesn't result in:
```(base) $ ```
being added to your command line, then you may need to use conda init (first navigate to the conda executable, wherever that was installed). This will append the necessary lines to your `.bashrc` file. 

3. Install the github repository 

```bash
$ cd navigate/to/directory/
$ git clone https://github.com/nathanieljevans/cyclicIF_registration.git
```

4. Create the conda environment 

```bash
$ cd cyclicIF_registration
$ conda env create --file environment.yml
```

5. activate conda environment 

```bash
$ conda activate cycIF_reg
> (cycIF_reg) $ 
```

--- 
INSTALL COMPLETE
---



