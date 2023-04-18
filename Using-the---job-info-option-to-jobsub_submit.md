# Using the `--job-info` option to `jobsub_submit`

The --job-info option (or JOBSUB_EXTRA_JOB_INFO environemnt variable) is an easy way to add
logging / record keeping to your job submission workflow.  This document will give some examples
of how it can be used.

## A simple submission log

Lets say you wanted to keep a log of all your job submissions for a given project. You could
make a simple shell script `myproject_log_info`:

```
#!/bin/sh
{
  echo date: $(date)
  echo jobsub_job_id: $1
  shift 
  echo jobsub_command: $*
} >> $HOME/.myproject_job_log
```
(remember to `chmod +x myproject_log_info` so it is executable)

This will put a 3 line entry into a logfile in your home directory each time it is called.  Now just
add `--job-info myproject_log_info` to your job submissions for this project, and they will all be logged
in the log file.   Or if you have an existing script framework you are using, you can instead just

`export JOBSUB_EXTRA_JOB_INFO=myproject_log_info`

before submitting the jobs on that project.   Note that you can use `--job-info` multiple times, and each 
script will be called for each submission. 