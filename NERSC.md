# Launching Python applications in NERSC.

## Question: My python script on NERSC computer takes forever to start. What do I do?

A: use python-mpi-bcast

python-mpi-bcast is launching python via MPI_Bcast. A full anaconda environment is sent to the computing node before a python interpreter is launched. The shared system libraries are also sent to the computing nodes. As a result, the launching time of a python script is less sensitive to the load/stress level of the file system. You can see the benchmarks at https://github.com/rainwoodman/python-mpi-bcast/. 

## Q: What do I do to use python-mpi-bcast?

A: Here are some examples:

### 1. The script runs off vanilla anaconda environment

The jobs script shall look like this:

```
#! /bin/bash

#SBATCH -p debug
#SBATCH -t 10:00
#SBATCH -N 2

module swap python python/2.7-anaconda
....

source /project/projectdirs/m779/python-mpi/nersc/activate.sh
time srun -n 64 python-mpi -c 'from mpi4py import MPI; import scipy; print(MPI.COMM_WORLD.rank, scipy)'
```

### 2. The script needs some dependency libraries that are not included in anaconda, or we need some newer version of packages. 

Let's assume you know how to install/update these packages with `pip`/`pip --user`, and have already done so. All we need to do is run the same command, but use another script (tar-pip.sh) to create a bundle file.

```
/project/projectdirs/m779/python-mpi/tar-pip.sh my-dependencies.tar.gz my-original-pip-arguments
```

For example,
```
/project/projectdirs/m779/python-mpi/tar-pip.sh my-dependencies.tar.gz pmesh numpy-1.10 bigfile kdcount
```

The job script will look like this
```
#! /bin/bash

#SBATCH -p debug
#SBATCH -t 10:00
#SBATCH -N 2

module swap python python/2.7-anaconda
....

source /project/projectdirs/m779/python-mpi/nersc/activate.sh

bcast my-dependencies.tar.gz

time srun -n 64 python-mpi -c 'from mpi4py import MPI; import scipy; print(MPI.COMM_WORLD.rank, scipy)'
```

### 3. My scripts is on a very slow file system, and it takes a long time to just edit it with an editor!

No problem. We will create a bundle for the script. Support your original job script launches the application like

```
srun -n 64 python-mpi ~/myscriptdir/scripts/myscript.py ....
```
We will create a bundle with
```
/project/projectdirs/m779/python-mpi/tar-dir.sh my-application.tar.gz ~/myscriptdir scripts
```

The final jobs script will look like

```
#! /bin/bash

#SBATCH -p debug
#SBATCH -t 10:00
#SBATCH -N 2

module swap python python/2.7-anaconda
....

source /project/projectdirs/m779/python-mpi/nersc/activate.sh

bcast my-dependencies.tar.gz my-application.tar.gz

# notice the prefix of the script file has changed to /dev/shm/local/
time srun -n 64 python-mpi /dev/shm/local/scripts/myscript.py
```

