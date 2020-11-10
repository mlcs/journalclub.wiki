# Tech-Tips

Here we summarize and collect our technical tips and manuals, such that not everyone has to invent the wheel again :)


**Table of Contents:**

[Virtual Machine](#vm)



***

<a name="vm"/>

# Virtual Machine

## Python environments on the VM

If you want to use python on the virtual machine you should create your own virtual environment. You can create your environment by  I summarized how to do that in our wiki:

> `virtualenv --python=/usr/bin/python3 /home/BENUTZER/python-test`

Then you have to source the environment to use it. It's best to add the following lines to your .bashrc

> `source /home/BENUTZER/python-test/bin/activate`
 
> `alias pip=/home/BENUTZER/python-test/bin/pip`

If you now rescource your bashrc you will automatically use your own python environment and pip as well.

## Slurm commands

[Slurm wiki page](https://gitlab.mlcloud.uni-tuebingen.de/doku/public/-/wikis/Slurm)



Get partitions and their specifications:
> `sinfo`

Check SLURM queue:
> `squeue -a`
