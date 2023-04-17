# Overview
There are several changes in jobsub_lite that were added to make future versions of POMS related parts simpler.
This document will describe them.

# poms_jobsub_wrapper updates

Currently the poms_jobsub_wrapper package has a script called `jobsub_submit` which must be on the path in front
of the **real** `jobsub_submit`; this wrapper script adds several --lines and --environment options to the submit
command line, and then runs the real jobsub_submit piped into a second script called "slurp_jobid" which parses
the job id out of the job submission information. The two scripts report the jobid and command line options back
to POMS.   This has historically been a bit of a weak point in the POMS setup as, if the users launch action amends
the PATH, we can lose this wrapper behavior.

So for future, simpler versions of poms_jobsub_wrapper, we are providing environment variables: JOBSUB_EXTRA_LINES, JOBSUB_EXTRA_ENVIRONMENT, which provide values jobsub_submit will mix into the command line for you.
thus providing the first half of the functionality of the `jobsub_summit` wrapper.   The second half, collecting the jobid, command line arguments, and reporting them, can be implemented using a third environment variable JOBSUB_EXTRA_JOB_INFO, 
which lets you provide an informational script to be called by jobsub_lite, with  the jobid and jobsub command line arguments,
when the job has been submitted.  This job info script can, in one script, pass the information to POMS that the current jobsub_submit wrapper and slurp_jobid do.   Redoing poms_jobsub_wrapper in this fashion will make the job submission reporting back to POMS more reliable. 

# Production / managed token job launches

Managed token job launches currently set `_condor_SEC_CREDENTIAL_STORER=/bin/true` as earlier versions of the condor_vault_storer did not work properly without kerberos credentials.  This can be dropped as of jobsub_lite v1.3,
which ships with the newer condor_vault_storer (which will still later ship with htcondor 10.5 and be dropped from
later jobsub_lite releases...).   The other settings specific to this case, of setting HTGETTOKENOPTS for managed 
tokens, should in future be done by the experiment's experimentpro account .bash_profile, etc. but setting it also
in the POMS session is a belt-and-suspenders addition. 

# Analysis Launches

Analysis launches in POMS, which use the shared poms_launcher account, are currently setting several environment variables specific to this case:
* `export _condor_SEC_CREDENTIAL_STORER=/bin/true;`
* `export USER=$EXPERIMENTER; `
* `export XDG_CACHE_HOME=/tmp/$EXPERIMENTER;`
* `export BEARER_TOKEN_FILE=/tmp/token$UUID;`
* `export HTGETTOKENOPTS="-a htvaultprod.fnal.gov -r default -i $EXPERIMENT --vaulttokeninfile=$SANDBOX/vt_$EXPERIMENTER_Analysis_$EXPERIMENTER --credkey=$EXPERIMENTER"; `

In future (after jobsub_lite v1.3) we should change this to:
* `cp $SANDBOX/vt_$EXPERIMENTER_Analysis_$EXPERIMENTER /tmp/vt_$UUID;`
* `export CONDOR_VAULT_STORER_ID=$UUID;`
* `export CONDOR_VAULT_STORER_USER=$EXPERIMENTER;`
* `export BEARER_TOKEN_FILE=/tmp/token$UUID;`
* `export HTGETTOKENOPTS="-a htvaultprod.fnal.gov -r default -i $EXPERIMENT --credkey=$EXPERIMENTER";`

which will let the soon-to-be stock condor_vault_storer work properly in the shared-account environment.