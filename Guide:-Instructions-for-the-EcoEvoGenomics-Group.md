### Launching XENO on NRIS Saga
After preparing your inputs and options, open a screen terminal:
```
screen
```
Then, load and activate Conda:
```
module load Miniconda3/22.11.1-1
source ${EBROOTMINICONDA3}/bin/activate
```
Nextflow is installed in our group's project directory, so you should not install it with Conda yourself. Instead, activate the existing Conda environment:
```
conda activate /cluster/projects/nn10082k/conda_group/Nextflow25.04.6
```
Now you are ready to launch XENO. Navigate to the XENO directory if you had not already, and run:
```
bash XENO
```
Please also refer to the main README.

### Slurm script for group members
It is best to run XENO from a [screen](https://github.com/EcoEvoGenomics/XENO/wiki/Guide:-Instructions-for-the-EcoEvoGenomics-Group#launching-xeno-on-nris-saga). If nonetheless you must launch XENO via the Slurm job scheduler, you may use this script is a template:
```sh
#!/bin/bash

# ADMIN
#SBATCH --job-name=XENO
#SBATCH --output=SLURM-%j-%x.out
#SBATCH --error=SLURM-%j-%x.err
#SBATCH --account=nn10082k

# RESOURCE ALLOCATION
#SBATCH --nodes=1
#SBATCH --tasks=1
#SBATCH --ntasks-per-node=1
#SBATCH --cpus-per-task=1
#SBATCH --mem-per-cpu=5G
#SBATCH --time=99:00:00

# This script must be launched from directory XENO/

module --quiet purge
module load Miniconda3/22.11.1-1
source ${EBROOTMINICONDA3}/bin/activate
conda activate /cluster/projects/nn10082k/conda_group/Nextflow25.04.6
bash ./XENO
```

### Ploidy file for the *Passer domesticus* reference genome
```
NC_087511.1	1	47418805	F	1
NC_087512.1	1	84808660	F	1
NC_087511.1	1	84808660	M	0
NC_087512.1	1	84808660	M	2
NC_025611.1	1	16802	F	1
NC_025611.1	1	16802	M	1
*	*	*	F	2
*	*	*	M	2
```
Please note that the contig names here are the [original](https://www.ncbi.nlm.nih.gov/datasets/genome/GCF_036417665.1/) ones and you *must* change them - this is because you must also change the contig names in the reference genome to use XENO.

---
_An in-depth guide will follow later ..._