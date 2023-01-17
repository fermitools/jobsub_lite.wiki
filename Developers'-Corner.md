This page will contain extra notes for contributors to this repository.

## Development workflow

Coming soon

## Building a new jobsub_lite release (RPM and git tag - beta/pre-1.0 versions)

0. Update the release notes (https://fifewiki.fnal.gov/wiki/Jobsub_lite_Release_notes)
1. Ensure that you have the latest master branch. Assuming that the git remote here (https://github.com/marcmengel/jobsub_lite) is called "upstream" in a developer's copy of the repository:
```
git fetch upstream
git checkout master
git merge --ff-only upstream/master
```

If the `git merge` fails, that means that the `master` branch on a developer's local machine and the `upstream/master` branch have diverged.  The developer must either delete their local `master` branch and recreate it from `upstream/master`, or do these operations on a branch that's not `master`.

Make sure, as well, that you have the proper config submodule.  Run 
```
git submodule update
```

If you have the correct permissions for the jobsub_lite_config repo and `ssh-agent` running on your dev machine, it should checkout the proper commit of the submodule.

2. Run unit tests
3. Change version in jobsub_lite/config/spec/jobsub_lite.spec and lib/version.py, if it has not already been done.  If you have to change the version, make sure in step (5) to commit the change in the config repo, push it to the upstream repository, and run a `git add` and `git commit` in the jobsub_lite repository to lock in the new config.
4. Build the RPM.  Note: @shreyb has a script to do this, but it is not ready for the repository yet.  He will clean it up and add it.  For now, the steps are generally:
```
cd ..
cp -r jobsub_lite jobsub_lite-<version> # Make copy of repo to tar it up for safety
tar -czvf <version>.tar.gz jobsub_lite-<version>
cp <version>.tar.gz ~/rpmbuild/SOURCES
cp jobsub_lite/spec/jobsub_lite.spec ~/rpmbuild/SPECS/
cd ~/rpmbuild/SPECS/
rpmbuild -ba jobsub_lite.spec
```
5.  Commit the change and tag the release

a.  First, the config submodule:
```
cd jobsub_lite/config
git checkout main
git add spec/jobsub_lite.spec
git commit
git push origin main  # Assumes that no changes have been made to the git remote configuration locally
```

b.  Next, the main repository:
```
cd jobsub_lite
git add config
git commit
git push upstream master    # direct push to upstream, since we're changing the version number and nothing else.  Only maintainers of upstream can do this step
git tag <version>
git push upstream <TAG>  # direct push to upstream.  Again, only maintainers can do this
```

Note:  These steps will change slightly when we move to production.  The tagging will probably happen on github using the releases feature.