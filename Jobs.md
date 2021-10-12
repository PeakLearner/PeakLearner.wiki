The job system contains 4 different types of jobs.

FeatureJob: Generate a feature vec for a given contig

SingleModelJob: Used to generate a single model given a region, Usually used to generate a prediction

GridSearchJob: Generates equally spaced models between two existing models

PregenJob: Used for generating a few models for regions which a label has been added but no other models are generated

### Job Routes:

getJobs: Get all jobs, either returns as a webpage or json object depending on accept headers

queueNextTask: Finds the next task which can be queued, then queues it and returns the job which was queued

getJobWithId: Retrieves job, returns as webpage or json dependending on accept headers

postJobWithId: Provides a way to modify jobs, used by the slurm runner to update the current progress

resetJob: Resets all tasks which are not already done in a job

restartJob: Restarts all tasks in a job to a status of New

getTrackJobs: Used by jbrowse to retrieve jobs for a given region on a track

runJobSpawn: Handles the spawning of jobs, will check over various regions to determine what needs to be computed. This will not be ran when in a development environment, as it is called in startServer.py

checkRestartJobs: Checks job's last modified time, if longer than an hour then restart the job as whatever process was trying to run it probably terminated