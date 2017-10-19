I'm going to use this opportunity to give a quick tutorial on using the conda package manager as everyone will be required to start using it for managing their own software installs.  Some of you will know that I've had a system version of conda installed.  For various reasons we won't be using that any more.  These instructions supercede any previous instructions on using that version of conda.

## Step 1: Install Miniconda (do this only once)
These are install instruction for linux (damona) but you can install conda on Mac and Windows as well.  Full instructions are [here](https://conda.io/docs/install/quick.html#linux-miniconda-install).

On Damona in your home directory download the installer script by typing: 
```
wget https://repo.continuum.io/miniconda/Miniconda3-latest-Linux-x86_64.sh
```

Then type:
```
bash Miniconda3-latest-Linux-x86_64.sh
```

This will walk you through the license agreement (say yes) and ask you for an install location.  The default: `~/miniconda3` is fine.  Notice this is your home directory, which means you can install anything you like!  When the install is done the installer will ask you:
```
Do you wish the installer to prepend the Miniconda3 install location to 
PATH in your /home/<your_home_directory>/.bashrc ? [yes|no]
```

Say no then add the following line to your `.bash_profile` using a text editor.  Open the file (will be created if doesn't exist) 
```
nano ~/.bash_profile
```  
Note the `.`, this is important.  Add the following line at the end of the file then save and close. 
```
export PATH=~/miniconda3/bin:$PATH
```

> Note that to use conda in your pbs scripts you'll also need to add the above line to the beginning  
> of your script.  Alternatively, you can add source ~/.bash_profile to the beginning of your pbs script. 

Now log out and log back in for the changes to take effect.  Type `conda list` to test the install.  You'll see a list of things that conda has installed for you - mostly python packages.  Type `which python` to see that you now have your own python installed in your home directory.

To get access to many more bioinformatic programs, including R and Bioconductor add the following channels by typing:
```
conda config --add channels conda-forge 
conda config --add channels defaults 
conda config --add channels r 
conda config --add channels bioconda
```

## Step 2: Install something (do this whenever you need to install something)

As an example let's install snpeff

1. Figure out if it's available in conda by doing one of the following.
    1. Type `conda search snpeff`
    2.  Browse through [bioconda](https://bioconda.github.io/recipes.html#recipes)
2. Install it: `conda install snpeff`

The program should now be available on your path for you to use.

## Step 3: Use environments (advanced)
The real power of conda is using environments to manage multiple versions of software and keep your analysis reproducible.  However, you can use conda without knowing about environments, but if you want to go further the best place to start is the [documentation](https://conda.io/docs/using/envs.html).

More tutorials on this to come.