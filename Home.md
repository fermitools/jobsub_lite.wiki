
# Overview

jobsub_lite is a wrapper for Condor job submission, intended to be backwards compatible with the actively used options of the past Fermilab jobsub tools, while being smaller and easier to maintain, and handling new requirements (i.e SciTokens authentication, etc.)

## Commands

### jobsub_submit

Submits a new job or group of jobs into the batch system, where they will run and let you collect the output later,
with condor_transfer_data or jobsub_fetchlog.

```
   usage: jobsub_submit [-h] [-c APPEND_CONDOR_REQUIREMENTS]
                     [--blacklist BLACKLIST] [-r R] [-i I] [-t T]
                     [--cmtconfig CMTCONFIG] [--cpu CPU] [--dag DAG]
                     [--dataset_definition DATASET_DEFINITION] [--debug DEBUG]
                     [--disk DISK] [-d tag dir] [--email-to EMAIL_TO]
                     [-e ENVIRONMENT] [--expected-lifetime EXPECTED_LIFETIME]
                     [-f INPUT_FILE] [--generate-email-summary] [-G GROUP]
                     [-L LOG_FILE] [-l LINES] [-Q] [--mail_on_error]
                     [--mail_always] [--maxConcurrent MAXCONCURRENT]
                     [--memory MEMORY] [-N N] [-n] [--OS OS]
                     [--overwrite_condor_requirements OVERWRITE_CONDOR_REQUIREMENTS]
                     [--resource-provides RESOURCE_PROVIDES] [--role ROLE]
                     [--site SITE] [--subgroup SUBGROUP]
                     [--tar_file_name TAR_FILE_NAME]
                     [--tarball-exclusion-file TARBALL_EXCLUSION_FILE]
                     [--timeout TIMEOUT] [--use-cvmfs-dropbox]
                     [--use-pnfs-dropbox] [--verbose] [--devserver]
                     [executable] ...

   positional arguments:
      executable            executable for job to run
      exe_arguments         arguments to executable
  
   optional arguments:
    -h, --help            show this help message and exit
    -c APPEND_CONDOR_REQUIREMENTS, --append_condor_requirements APPEND_CONDOR_REQUIREMENTS
                        append condor requirements
    --blacklist BLACKLIST
                        enusure that jobs do not land at these sites
    -r R                  Experiment release version
    -i I                  Experiment release dir
    -t T                  Experiment test release dir
    --cmtconfig CMTCONFIG
                        Set up minervasoft release built with cmt
                        configuration. default is $CMTCONFIG
    --cpu CPU             request worker nodes have at least NUMBER cpus
    --dag DAG             submit and run a dagNabbit input file
    --dataset_definition DATASET_DEFINITION
                        SAM dataset definition used in a Directed Acyclic
                        Graph (DAG)
    --debug DEBUG         Turn on debugging
    --disk DISK           Request worker nodes have at least NUMBER[UNITS] of
                        disk space. If UNITS is not specified default is 'KB'
                        (a typo in earlier versions said that default was
                        'MB', this was wrong). Allowed values for UNITS are
                        'KB','MB','GB', and 'TB'
    -d tag dir            -d <tag> <dir> Writable directory $CONDOR_DIR_<tag>
                        will exist on the execution node. After job
                        completion, its contents will be moved to <dir>
                        automatically Specify as many <tag>/<dir> pairs as you
                        need.
    --email-to EMAIL_TO   email address to send job reports/summaries to
                        (default is $USER@fnal.gov)
    -e ENVIRONMENT, --environment ENVIRONMENT
                        -e ADDED_ENVIRONMENT exports this variable with its
                        local value to worker node environment. For example
                        export FOO='BAR'; jobsub -e FOO <more stuff>
                        guarantees that the value of $FOO on the worker node
                        is 'BAR' . Alternate format which does not require
                        setting the env var first is the -e VAR=VAL, idiom
                        which sets the value of $VAR to 'VAL' in the worker
                        environment. The -e option can be used as many times
                        in one jobsub_submit invocation as desired.
    --expected-lifetime EXPECTED_LIFETIME
                        'short'|'medium'|'long'|NUMBER[UNITS] Expected
                        lifetime of the job. Used to match against resources
                        advertising that they have REMAINING_LIFETIME seconds
                        left. The shorter your EXPECTED_LIFTIME is, the more
                        resources (aka slots, cpus) your job can potentially
                        match against and the quicker it should start. If your
                        job runs longer than EXPECTED_LIFETIME it *may* be
                        killed by the batch system. If your specified
                        EXPECTED_LIFETIME is too long your job may take a long
                        time to match against a resource a sufficiently long
                        REMAINING_LIFETIME. Valid inputs for this parameter
                        are 'short', 'medium', IF [UNITS] is omitted, value is
                        NUMBER seconds. Allowed values for UNITS are 's', 'm',
                        'h', 'd' representing seconds, minutes, etc.The values
                        for 'short','medium',and 'long' are configurable by
                        Grid Operations, they currently are '3h' , '8h' , and
                        '85200s' but this may change in the future.
    -f INPUT_FILE         INPUT_FILE at runtime, INPUT_FILE will be copied to
                        directory $CONDOR_DIR_INPUT on the execution node.
                        Example :-f /grid/data/minerva/my/input/file.xxx will
                        be copied to $CONDOR_DIR_INPUT/file.xxx Specify as
                        many -f INPUT_FILE_1 -f INPUT_FILE_2 args as you need.
                        To copy file at submission time instead of run time,
                        use -f dropbox://INPUT_FILE to copy the file.
    --generate-email-summary
                        generate and mail a summary report of
                        completed/failed/removed jobs in a DAG
    -G GROUP, --group GROUP
                        Group/Experiment/Subgroup for priorities and
                        accounting
    -L LOG_FILE, --log_file LOG_FILE
                        Log file to hold log output from job.
  -l LINES, --lines LINES
                        Lines to append to the job file.
    -Q, --mail_never      never send mail about job results (default)
    --mail_on_error       never send mail about job results (default)
    --mail_always         never send mail about job results (default)
    --maxConcurrent MAXCONCURRENT
                        max number of jobs running concurrently at given time.
                        Use in conjunction with -N option to protect a shared
                        resource. Example: jobsub -N 1000 -maxConcurrent 20
                        will only run 20 jobs at a time until all 1000 have
                        completed. This is implemented by running the jobs in
                        a DAG. Normally when jobs are run with the -N option,
                        they all have the same $CLUSTER number and differing,
                        sequential $PROCESS numbers, and many submission
                        scripts take advantage of this. When jobs are run with
                        this option in a DAG each job has a different $CLUSTER
                        number and a $PROCESS number of 0, which may break
                        scripts that rely on the normal -N numbering scheme
                        for $CLUSTER and $PROCESS. Groups of jobs run with
                        this option will have the same $JOBSUBPARENTJOBID,
                        each individual job will have a unique and sequential
                        $JOBSUBJOBSECTION. Scripts may need modification to
                        take this into account
    --memory MEMORY       Request worker nodes have at least NUMBER[UNITS] of
                        memory. If UNITS is not specified default is 'MB'.
                        Allowed values for UNITS are 'KB','MB','GB', and 'TB'
    -N N                  submit N copies of this job. Each job will have access
                        to the environment variable $PROCESS that provides the
                        job number (0 to NUM-1), equivalent to the number
                        following the decimal point in the job ID (the '2' in
                        134567.2).
    -n, --no_submit       generate condor_command file but do not submit
    --OS OS               specify OS version of worker node. Example --OS=SL5
                        Comma seperated list '--OS=SL4,SL5,SL6' works as well
                        . Default is any available OS
    --overwrite_condor_requirements OVERWRITE_CONDOR_REQUIREMENTS
                        overwrite default condor requirements with supplied
                        requirements
    --resource-provides RESOURCE_PROVIDES
                        request specific resources by changing condor jdf
                        file. For example: --resource-provides=CVMFS=OSG will
                        add +DESIRED_CVMFS="OSG" to the job classad attributes
                        and '&&(CVMFS=="OSG")' to the job requirements
    --role ROLE           VOMS Role for priorities and accounting
    --site SITE           submit jobs to these (comma-separated) sites
    --subgroup SUBGROUP   Subgroup for priorities and accounting. See
                        https://cdcvs.fnal.gov/redmine/projects/jobsub/wiki/
                        Jobsub_submit#Groups-Subgroups-Quotas-Priorities for
                        more documentation on using --subgroup to set job
                        quotas and priorities
    --tar_file_name TAR_FILE_NAME
                        d dropbox://PATH/TO/TAR_FILE
                        tardir://PATH/TO/DIRECTORY specify TAR_FILE or
                        DIRECTORY to be transferred to worker node. TAR_FILE
                        will be copied to an area specified in the jobsub
                        server configuration, transferred to the job and
                        unpacked there. TAR_FILE will be accessible to the
                        user job on the worker node via the environment
                        variable $INPUT_TAR_FILE. The unpacked contents will
                        be in the same directory as $INPUT_TAR_FILE.
                        Successive --tar_file_name options will be in
                        $INPUT_TAR_FILE_1, $INPUT_TAR_FILE_2, etc.
    --tarball-exclusion-file TARBALL_EXCLUSION_FILE
                        File with patterns to exclude from tarffile creation
    --timeout TIMEOUT     kill user job if still running after NUMBER[UNITS] of
                        time . UNITS may be `s' for seconds (the default), `m'
                        for minutes, `h' for hours or `d' h for days.
    --use-cvmfs-dropbox   use cvmfs for dropbox (default is pnfs)
    --use-pnfs-dropbox    use cvmfs for dropbox (default is pnfs)
    --verbose             dump internal state of program (useful for debugging)
    --devserver           Use jobsubdevgpvm01 etc. to submit
```

### jobsub_q

```
 jobsub_q  [general-opts] [output-opts] [analyze-opts]
    [general-opts] are 
         -submitter owner
         -name schedd
          @schedd
          cluster.proc@schedd
          owner@schedd
    [output-opts] are
	-limit <num>		 Limit the number of results to <num>
	-cputime		 Display CPU_TIME instead of RUN_TIME
	-currentrun		 Display times only for current run
	-debug			 Display debugging info to console
	-dag			 Sort DAG jobs under their DAGMan
	-expert			 Display shorter error messages
	-grid			 Get information about grid jobs (includes globus)
	-goodput		 Display job goodput statistics
	-help [Universe|State]	 Display this screen, JobUniverses, JobStates
	-hold			 Get information about jobs on hold
	-io			 Display information regarding I/O
	-batch			 Display DAGs or batches of similar jobs as a single line
	-nobatch		 Display one line per job, rather than one line per batch
	-idle			 Get information about idle jobs
	-run			 Get information about running jobs
	-totals			 Display only job totals
	-stream-results 	 Produce output as jobs are fetched
	-version		 Print the HTCondor version and exit
	-wide[:<width>]		 Don't truncate data to fit in 80 columns.
				 Truncates to console width or <width> argument.
	-autoformat[:jlhVr,tng] <attr> [<attr2> [...]]
	-af[:jlhVr,tng] <attr> [attr2 [...]]
	    Print attr(s) with automatic formatting
	    the [jlhVr,tng] options modify the formatting
	        j   Display Job id
	        l   attribute labels
	        h   attribute column headings
	        V   %V formatting (string values are quoted)
	        r   %r formatting (raw/unparsed values)
	        ,   comma after each value
	        t   tab before each value (default is space)
	        n   newline after each value
	        g   newline between ClassAds, no space before values
	    use -af:h to get tabular values with headings
	    use -af:lrng to get -long equivalent format
	-format <fmt> <attr>	 Print attribute attr using format fmt
	-print-format <file>	 Use <file> to set display attributes and formatting
				 (experimental, see htcondor-wiki for more information)
	-long[:<form>]		 Display entire ClassAds in <form> format
				 See -jobads for <form> choices
	-xml			 Display entire ClassAds in XML form
	-json			 Display entire ClassAds in JSON form
	-attributes X,Y,...	 Attributes to show in -xml, -json, and -long

    [analyze-opts] are
	-analyze[:<qual>]	 Perform matchmaking analysis on jobs
	-better-analyze[:<qual>] Perform more detailed match analysis
	    <qual> is a comma separated list of one or more of
	    priority	Consider user priority during analysis
	    summary	Show a one-line summary for each job or machine
	    reverse	Analyze machines rather than jobs
	-machine <name>		 Machine name or slot name for analysis
	-mconstraint <expr>	 Machine constraint for analysis
	-slotads[:<form>] <file> Read Machine ClassAds for analysis from <file>
				 <file> can be the output of condor_status -long
	-userprios <file>	 Read user priorities for analysis from <file>
				 <file> can be the output of condor_userprio -l
	-nouserprios		 Don't consider user priority during analysis (default)
	-reverse-analyze	 Analyze Machine requirements against jobs
	-verbose		 Show progress and machine names in results
```

## jobsub_fetchlog

Gets the logfiles, etc. from a job submission, either as a gzipped tarfile, or copied to a specified destination directory.

```
usage: jobsub_fetchlog [-h] [-G GROUP] [--role ROLE] [--subgroup SUBGROUP]
                       [--verbose] [-J JOBID] [--destdir DESTDIR]
                       [--archive-format ARCHIVE_FORMAT]
                       [job_id]

positional arguments:
  job_id                job/submission ID

optional arguments:
  -h, --help            show this help message and exit
  -J JOBID, --jobid JOBID
                        job/submission ID
  --destdir DESTDIR, --dest-dir DESTDIR, --unzipdir DESTDIR
                        Directory to automatically unarchive logs into
  --archive-format ARCHIVE_FORMAT
                        format for downloaded archive: "tar" (default,
                        compressed with gzip) or "zip"

general arguments:
  -G GROUP, --group GROUP
                        Group/Experiment/Subgroup for priorities and
                        accounting
  --role ROLE           VOMS Role for priorities and accounting
  --subgroup SUBGROUP   Subgroup for priorities and accounting. See
                        https://cdcvs.fnal.gov/redmine/projects/jobsub/wiki/
                        Jobsub_submit#Groups-Subgroups-Quotas-Priorities for
                        more documentation on using --subgroup to set job
                        quotas and priorities
  --verbose             dump internal state of program (useful for debugging)
```

## jobsub_hold

    jobsub_hold cluster.proc@schedd

## jobsub_release

    jobsub_release cluster.proc@schedd

## jobsub_rm

    jobsub_rm cluster.proc@schedd

## jobsub_wait

    jobsub_wait cluster.proc@schedd