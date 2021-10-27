Environment setup:
1. `git clone https://github.com/PeakLearner/PeakLearner.git`
2. `cd PeakLearner/`
3.`python3 -m pip install -r slurmRequirements.txt`
4. `mkdir bin/`
5. `cd bin/`
6. `wget http://hgdownload.soe.ucsc.edu/admin/exe/linux.x86_64.v385/bigWigToBedGraph`
7. `chmod a+x bigWigToBedGraph`

There are a few options for compute unit deployment. 

One is to run Slurm/runLoop.py. This is the current solution which is being used and is ran inside of a screen (does not use SLURM).

Another is to use PeakLearnerSlurm.sh as a template to write a slurm script for use on a slurm server. The output and chdir flags need to be changed for your configuration. There is also an option to add a venv or anaconda environment to the slurm script. The jobs can be spawned using sbatch --array=1-[num jobs] PeakLearnerSlurm.sh (does use SLURM).

either Slurm/runLoop.py or Slurm/run.py (called by SLURM script, does one job then terminates) needs to be ran at least once to generate the compute server configuration file. Then, the url/port needs to be changed to allow for the compute unit to connect to the web server.

## XSEDE Deployment

https://support.opensciencegrid.org/support/solutions/articles/12000024676-docker-and-singularity-containers

Please try this image:
/cvmfs/singularity.opensciencegrid.org/opensciencegrid/peaklearner:v1

To use it in your jobs, please use the following requirements and
image attribute:


Requirements = HAS_SINGULARITY == True && OSG_HOST_KERNEL_VERSION >= 31000
+SingularityImage = "
/cvmfs/singularity.opensciencegrid.org/opensciencegrid/peaklearner:v1"

Note that Docker attributes related to ENV and ENTRYPOINT/CMD are
ignored. Your job will just be started inside the container.

Let me know how that works out for you.