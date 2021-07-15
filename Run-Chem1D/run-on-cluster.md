In order to run chem1D in a supercomputer cluster we need to provide a job script and then submit the job script (RunCHEM1D.run for example) with the following command to be run on the cluster:

in the HPC cluster:
`sbatch RunCHEM1D.run`

in the new cluster :
`qsub RunCHEM1D.run`

after submitting your job to the cluster, your job goes to the queue and will be started automatically as soon as it finds the required computational resources from the supercomputer cluster.
the typical contents of the job script file look like this:

```
#!/usr/bin/bash

#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH --partition=mech.pf.q
#SBATCH --error=CHEM1D-%j.err
#SBATCH --output=CHEM1D-%j.out
#SBATCH --time=72:00:00

~/chem1D/chem1d/src/chem1d -d .
```

the first line makes the shell run the commands that follow

2nd line specifies the number of nodes to be used

3rd line specifies the number of processors to be used

4th line specifies that the job should be run in the node which is located in the defined partition

5th line specifies the name of the file in which the error will be written

6th line specifies the name of the file in which the output of chem1d will be written

7th line specifies the approximate time needed for the job

the last specifies the path of bin (binary executable) file of chem1d and the directory where chem1d needs to be executed (if the script is located in the same directory where chem1d input files are present, this directory will be the current directory, denoted by dot `.`)

In addition, in order to request a specified amount of memory we use the following syntax:

`#SBATCH --mem=2G           # total memory per node`

`#SBATCH --mem-per-cpu=2G   # memory per cpu-core`

one other useful command for defining which Node we want to submit a job to:

`#SBATCH --nodelist=nodename`

in the new cluster :

it is similar to the HPC cluster but the lines start with #PBS



```
#!/bin/bash
#PBS -N TableLibICE
#PBS -o outputFileName
#PBS -e errorFileName
#PBS -l nodes=1:ppn=1
#PBS -l walltime=6:00:00
#PBS -l mem=4gb

~/chem1D/chem1d/src/chem1d -d .
```


-N specifies the name of the job

`-o outputFileName` specifies that outputs of chem1d have to be written to outputFileName (optional file name)

`-e errorFileName` specifies that error outputs of chem1d have to be written to errorFileName(optional file name)

`#PBS -l nodes=1:ppn=1`   is used to specify how many nodes and processors are needed 

`#PBS -l walltime=44:00:00` specifies the approximate time needed for the job

`#PBS -l mem=4gb` specifies how much memory (in total) the job required

`#PBS -l pmem=2gb` specifies how much memory (per core) the job required
