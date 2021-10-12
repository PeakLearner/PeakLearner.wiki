There are a few options for compute unit deployment. 

One is to run Slurm/runLoop.py. This is the current solution which is being used and is ran inside of a screen

Another is to use PeakLearnerSlurm.sh as a template to write a slurm script for use on a slurm server.

either Slurm/runLoop or Slurm/run needs to be ran at least once to generate the configuration file. Then, the url/port needs to be changed to allow for the compute unit to connect to the web server.