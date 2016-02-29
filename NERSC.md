# Launching Python applications in NERSC.

**Q: My python script on NERSC computer takes forever to start. What do I do?**

A: use python-mpi-bcast

python-mpi-bcast is a tool to launch python via MPI_Bcast. A full anaconda environment is sent to the computing node before a python interpreter is launched. The shared system libraries are also sent to the computing nodes. As a result, the launching time of a python script is less sensitive to the load/stress level of the file system. You can see the benchmarks at https://github.com/rainwoodman/python-mpi-bcast/. 

**Q: What do I do to use python-mpi-bcast?**

We will give examples with the python/2.7-anaconda module. The same procedure works for python/3.4-anaconda as well.

**Case 1.** Runing a script off the vanilla anaconda environment installed at NERSC.

Just add a line in your job script to enable python-mpi-bcast. 
The jobs script shall look like this.

```
#! /bin/bash

#SBATCH -p debug
#SBATCH -t 10:00
#SBATCH -N 2

module swap python python/2.7-anaconda

# below is the added line. Must be after the module command!
source /project/projectdirs/m779/python-mpi/nersc/activate.sh

time srun -n 64 python-mpi -c 'from mpi4py import MPI; import scipy; print(MPI.COMM_WORLD.rank, scipy)'
```

**Case 2.** 
The script needs some dependency libraries that are not included in anaconda, or it needs some updated version of packages. 

Let's assume you have already install/update these packages with `pip --user`. All we need to do is repeat the same 
process -- not with pip, but with `tar-pip.sh`. This allows us to create a bundle file for these dependencies, later on can be broadcast to computing nodes.

For example, if the pip command line was
```
pip install --user \
pmesh numpy-1.10 bigfile kdcount
```

Then we will use (creating a bundle my-dependencies.tar.gz)
```
/project/projectdirs/m779/python-mpi/tar-pip.sh my-dependencies.tar.gz \
pmesh numpy-1.10 bigfile kdcount
```

The job script making use of `my-dependencies.tar.gz`, will look like this

```
#! /bin/bash

#SBATCH -p debug
#SBATCH -t 10:00
#SBATCH -N 2

module swap python python/2.7-anaconda

# below enables python-mpi-bcast. Must be after the module command!
source /project/projectdirs/m779/python-mpi/nersc/activate.sh

# below broadcasts the dependency bundle. Must be after activate.sh
bcast my-dependencies.tar.gz

time srun -n 64 python-mpi -c 'from mpi4py import MPI; import scipy; print(MPI.COMM_WORLD.rank, scipy)'
```

**Case 3.** My script is on a very slow file system. 
It takes a long time, even doing things as simple as opening the file with an editor.

python-mpi-bcast can help with that as well. We will create a bundle for the script, such that the script is moved to the computing node before the job is launched. We do need the script to be organized into some reasonable directory tree, e.g. 
```
   ~/my-app
      /bin
         main.py
         library1.py
         library2.py
      /data
         supporint_datafile.txt
```

We will create a bundle of the scripts in `bin` directory. The `data` directory can be bundled as well,
if the application needs to fetch files from a path relative to the package directory (e.g. via `__file__`). We do this via the `mirror` command, which is provided by the `activate.sh` script we sourced at the beginning of the job.

The final jobs script will look like

```
#! /bin/bash

#SBATCH -p debug
#SBATCH -t 10:00
#SBATCH -N 2

module swap python python/2.7-anaconda

source /project/projectdirs/m779/python-mpi/nersc/activate.sh

# the dependencies.
bcast my-dependencies.tar.gz
# now, the main scripts of the application
mirror ~/my-app bin data

# notice the prefix of the application file has changed to /dev/shm/local/
time srun -n 64 python-mpi /dev/shm/local/bin/main.py

```

** Q: I use python-mpi on NERSC and every program is giving segment fault. **
A: File an issue. NERSC has made a software updated, and we need to update python-mpi-cast installation to reflect this.
