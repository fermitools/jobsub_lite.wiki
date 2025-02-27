Recently, one of the FIFE experiments\' production team brought to our
attention that they were running a large amount of job submissions using
`jobsub_submit` in parallel for a particular workflow. Prior to
jobsub_lite version [1.10](Jobsub_lite_Release_notes#1.10 "wikilink"),
every `jobsub_submit` invocation resulted in a `condor_vault_storer`
command, which in turn runs `htgettoken` twice - once to obtain/check a
vault token on the submitter machine and store it in the HTCondor credd,
and once to [weaken the bearer token sent with the submitted
job](https://fifewiki.fnal.gov/wiki/Token-weakening_in_jobsub_lite). As a result, this
experiment\'s production submissions were contacting the Fermilab token
issuer far more times than allowed or necessary.

This experiment, and many others, use the
[Managed
Tokens](https://github.com/fermitools/managed-tokens)
service to keep their vault and refresh tokens always valid. The jobsub
team realized that we could take advantage of this fact to introduce a
feature that would intelligently determine whether or not a
`condor_vault_storer` invocation was actually necessary during a
`jobsub_submit` execution, or whether it could be skipped.

To this end, we created a flag and accompanying environment variable,
`--managed-token` and `JOBSUB_MANAGED_TOKEN`, that any user could use
with all of their `jobsub_submit` invocations to limit
`condor_vault_storer` calls, under the following conditions:

1.  They use an externally-managed vault token (either through the
    Managed Tokens service or through a simple cron process that keeps
    their vault token refreshed)
2.  They are submitting from the same user account on the same submit
    machine
3.  The scopes they are requesting between different `jobsub_submit`
    invocations are the same. Changing scopes between submissions could
    spawn a new `condor_vault_storer` call. For more details, see the
    \"More information about implementation\" section below.

Because a good deal of the job submission time taken up by credential
management, a side-effect benefit of using this feature where possible
is that job submission time speeds up.

This feature is available for jobsub_lite 1.10 and later.

## Ways to activate managed-token flag/mode {#ways_to_activate_managed_token_flagmode}

There are two ways to use this feature:

1.  `--managed-token` flag
2.  `JOBSUB_MANAGED_TOKEN` environment variable

Here is an example of using the `--managed-token` flag.

    jobsub_submit -G myexpt --role myrole --managed-token file:///usr/bin/sleep 300

To use the environment variable, do the following, for example:

    export JOBSUB_MANAGED_TOKEN=1
    jobsub_submit -G myexpt --role myrole file:///usr/bin/sleep 300

The environment variable `JOBSUB_MANAGED_TOKENS` can be set to any value
that is not one of the various capitalizations of the strings `0`,
`False`, `No`, or the empty string `""`.

## Behavior

If a user with an externally-managed token passes this flag to all of
their `jobsub_submit` commands, their on-machine vault token will be
refreshed by `condor_vault_storer` approximately every six days. Besides
that, all of their job submissions on the same machine with the same set
of requested token scopes will skip the step to run
`condor_vault_storer` command.

## More information about implementation {#more_information_about_implementation}

This feature was implemented in PRs #597, #598, and #603 in the
[jobsub_lite](https://github.com/fermitools/jobsub_lite) github
repository.

The first time a user with an externally-managed token passes the
`--managed-token` flag or sets the `JOBSUB_MANAGED_TOKEN` environment
variable, the code will check to see if a particular 0-byte file exists
(more on that later), and see that the file does not. It will signal the
subsequent `condor_submit` to run `condor_vault_storer` by setting the
`_condor_SEC_CREDENTIAL_STORER` environment variable appropriately.
After submission, it will write out a 0-byte file in the configured
directory, usually `$XDG_CACHE_HOME/jobsub_lite`. The filename will
contain the schedd the job was submitted to, as well as the OAuth handle
from the
[weakening](https://fifewiki.fnal.gov/wiki/Token-weakening_in_jobsub_lite%7Ctoken),
which is simply an encoding of the hash of the scopes of the weakened
token. This convention ensures that the corresponding schedd has the
proper vault and bearer tokens at all times.

On subsequent submissions, the jobsub code checks for this file. If it
has not been modified for 6 days, the `condor_vault_storer` step is
skipped (more precisely, it is changed into a no-op). If the file is
over 6 days old, jobsub will rerun the `condor_vault_storer` step and
will `touch` the corresponding file to signal future runs that a vault
token has recently been stored on the corresponding schedd.
