# Overview

The history of jobsub related scripts at Fermilab involves a **lot** of issues with alternate python environments setup as UPS packages.
Prior to jobsub_lite, the approach was to make jobsub a UPS package that ran under/inside these experiment python environments.
This approach has become increasingly untenable as experiments migrate from python2 to python3, and have increasingly broad python environments that are harder and harder to unify.
In jobsub_lite, the decision was to instead avoid the experiment python environments, and run under the system python3, and have jobsub_lite setup/load any packages needed from UPS and/or Spack at runtime when it starts -- or optionally have them all be RPM dependencies if jobsub_lite is installed as an RPM.   
This turns out to be particularly important for the python condor bindings, which need to be compiled against both the right python version and the right condor version, leading to multiple package builds for each new condor release -- using the system python lets us use the RPMs for the python condor bindings.

# Summary of issues

The UPS python packages have used several mechanisms over the years to make the python package area useful; older versions prepended `PYTHONPATH` heavily in the environment to push the appropriate package area to the front of the sys.path; newer versions set `PYTHONHOME` in the environment; but they all rely on environment variables to change python's search behavior for packages and modules.  

# Simple solution

It turns out that python interpreters have for years had a simple workaround for all of these environment variable tricks; the -E flag to the interpreter.  You can simply start your script with:

`#!/usr/bin/python3 -E`

and you magically prevent the effect of `PYTHONPATH`, `PYTHONHOME`, etc.  In python 3.4 and later there is also 

`#!/usr/bin/python3 -I`

("isolated" mode) where [sys.path](https://docs.python.org/3/library/sys.html#sys.path) contains neither the script’s directory nor the user’s site-packages directory.
The script can then do its own manipulations of sys.path, etc. as needed to find packages it might need to execute.
In jobsub_lite we have added the `package.find_pkg` to allow us to find non-system dependencies if needed.
Then each jobsub script can attach UPS or Spack dependencies at runtime if needed, and not have those dependencies
setup in the user's environment where they might conflict with the experiment's production environment.

# Except LD_LIBRARY_PATH...

The only flaw in the above `python3 -I `solution is if the environment has `LD_LIBRARY_PATH` set to include libraries that affect something we're importing in python.  The case that actually came up in practice was `libuuid.so`, which if you have an old enough version in your LD_LIBRARY_PATH prevents you from doing a python `import htcondor`.  To avoid that problem, we have to clear LD_LIBRARY_PATH, which you might think is as simple as `del os.environ['LD_LIBRARY_PATH']`, but isn't, because the dynamic linker already read LD_LIBRARY_PATH when it started your current python executable, and doesn't re-read it.   So you have to get rid of LD_LIBRARY_PATH and re-exec python, which leads to:
```
if os.environ.get("LD_LIBRARY_PATH", ""):
    del os.environ["LD_LIBRARY_PATH"]
    os.execv(sys.argv[0], sys.argv)
```
or similar code, as well as the `python3 -I `workaround above.

# Previous Attempts

The initial code for jobsub_lite tried instead the approach of scrubbing sys.path when it first started up; However this is not sufficient for dealing with the PYTHONHOME-induced behavior, and in fact /usr/bin/python3 crashes under the setup of the most recent python packages in UPS, because it can't find its internal encodings package.
