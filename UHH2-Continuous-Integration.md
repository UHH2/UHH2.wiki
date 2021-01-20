_(Not really proper CI, but hey, it's as close as we get in HEP)_

## What is it

This is a semi-automated service to take the UHH2 repository, setup a clean CMSSW environment, download & compile the UHH2 code, and optionally run small test ntuples and produce plots of those ntuples.

It is designed to check:

- that the setup & installation procedure works and is easily deployable
- that the code compiles successfully
- that ntuples can be made successfully, for all the settings of interest
- that the ntuples have the desired content/fields
- that Pull Requests ensure the above still work, or have the desired effect
- that there are no unexpected changes to ntuple content, by directly comparing all ntuple fields with existing repository state, and with the PR applied
- that the tarball for CRAB jobs is under the size limit

It is particularly valuable since beginning with the `RunII_102X_*` release we must be able to cope with data & MC from 3 different years, each with specific configurations. Lessons learnt from previous releases have shown that it is easy to break things, and that ntuple content should be checked by all interested parties.

## Lessons learnt from previous failures (aka Why CI is a Good Idea)

- Having confidence that your installation/deployment works is very useful when users complain that their installation went awry

- Policing Pull Requests manually/visually will always let in errors: only by compiling and testing the changes can you be sure it won't break anything

- If you support multiple years, for data & MC, you should be sure that all the configs run successfully

- Failure to get ntuple variables "correct" before a big production of ntuples has a large cost, since ntuples take a while to process fully

- Having multiple sets of eyes checking plots is better

- Having plots to easily check if variable X gets filled sensibly is super valuable, especially when users say theirs isn't working

- Being able to A/B test changes and see their impact is very useful (e.g. changing Era, cut value)

- Doing the above manually is awful: automate as much as possible 

## How it is used

When a Pull Request is made, the default action is to run the full CI chain, including making ntuples and plotting them.

The user can also include a number of special phrases that have pre-assigned meanings:

- `[only compile]`: install & compile the code, but don't make ntuples (e.g for analysis modules that are only used on the ntuples)
- `[skip ci]`: skip any CI steps (e.g. python code that doesn't get checked explicitly in compilation)

Users can also use Github labels to have (re)trigger a Pull Request: adding the `Please Test` label, also triggers the CI pipeline.

Note that unlike CMSSW, we do not have the ability to make "smart" comments that a bot interprets. We are just keeping it simple for now.

## How it works (short version)

This is a tad complicated: our code is on Github, and we don't wish to move to Gitlab at the present.
However, the CERN Gitlab CI is the ideal setup for us. So most of this is how to convert a Pull Request on Github into a running CI Pipeline on Gitlab.

There are a few extra components:

- A CERN Gitlab repository, that triggers & does the actual CI (note: this is not a copy of the UHH2 repo, this is a separate repository that is solely there to run the CI)
- A CERN openshift flask webapp that listens for Github events
- A Github account that posts from Gitlab to Github

How it works:

1) User creates a Github Pull Request

2) Github sends this action as an event to the openshift webapp page (which is always listening)

3) The webapp parses the incoming event

4) The webapp decides what the various CI settings are (e.g. whether to make ntuples or not), and makes a new branch and commit to the Gitlab repo

5) Gitlab CI has been setup, so it sees the new branch & commit, which automatically triggers its CI Pipeline.

6) As the Pipeline runs, it can also post comments to the Pull Request (e.g. Compilation successful), and add/remove labels, using a special account.

A diagram of this whole thing is here:

[[images/UHH2-integration-flowchart.png]]

## The Gitlab CI pipeline

An outline of the steps it runs. This is all configured in the [`.gitlab-ci.yml`](https://gitlab.cern.ch/UHH2/UHH2-integration/blob/master/.gitlab-ci.yml) file.

- Setup CVMFS, and other things so that CMSSW can be installed
- Get UHH2 code from Github, both the current (reference) version, and with the new version with the PR patch.
- Deploy the new UHH2 version by running the usual `install.sh` script (i.e. what a user would do). This sets up SFrame, CMSSW, fastjet, etc. It does not compile UHH2 though.
- Compile SFrame & UHH2. Post to Github whether this was successful or failed.
- Check that the ntuple python configuration files are valid python: e.g. no tabs & spaces mix, unreferenced vars.
- Create the standard tarball that a CRAB job would create, and check its size is within the CRAB limits. 

If the user specified `[only compile]`, then the CI pipeline finishes here.

If ntuples are to be made, then the pipeline continues:

- The new UHH2 setup is compressed into a tarball, to be used in later jobs. This includes a script to setup the whole UHH2 release again in a new job.
- Also build the reference reference of UHH2, and save it to a tarball as well.

There are then many ntuple jobs, one per {data, MC} * {year}. Each one does the following:

- Get the reference input file from EOS (previously put there manually by me)
- Run `cmsRun` with the chosen ntuple configuration over it to make a ntuple
- Save timings to JSON, and save branch size info to JSON
- Also save flattened branch data (values) to awkward array
- Do this for both the new & reference UHH2 versions
- Make plots comparing the branch values for all variables in all branches
- Also do comparison of values, e.g. which variables have all 0s, which differ between the new & reference UHH2 ntuples.
- Make a webpage with all plots, plus timing and size info per branch as tables
- Deploy webpages to EOS
- Post a comment on the  Github PR with a "summary" (not a Github PR Review), with tables of differing variables, delta timings, and size per branch.

## Openshift explainer

Openshift is a PaaS (Platform-as-a-Service): basically a way to build & run an application or service in the cloud via containers. CERN has a central Openshift service to host small apps, like ours. Openshift can be linked to a Gitlab or Github repo. When you push an update the source code of the app, it will automatically build a new image, deploy it, and start it running.

In our case, we are running a small python HTTP server using the `gunicorn` package, and using the `Flask` package to run the app itself. The purpose of the app is to listen for HTTP `POST` requests coming from Github, interpreting them, and then telling Gitlab what to do by creating a new branch with an updated `.gitlab-ci.yaml`. The `POST` request is setup in Github using a webhook, specifying the destination address of our app. When e.g. a Pull Request is made, it will send the info about the PR to the app as JSON. 

There are a few files necessary for the Openshift python app:

- `requirements.txt` - to install gunicorn, Flask, etc when building the image
- `app.sh` - do any initial setup,  run gunicorn server. This is a "magic" filename: openshift will run this instead of `wsgi.py`
- `wsgi.py` - for gunicorn to run
- `openshiftapp.py` - actual server logic via Flask, handle incoming POST requests from Github on the `*/gitlab-forward` route.
- `testPR.sh` - updates `.gitlab-ci.yml` with new variables, and pushes to new branch on gitlab. This works because the openshift app is part of the same repository as the gitlab testing repository

## Various whys

- Why Gitlab CI?
	- Because CERN has their own version with lots of workers, space, good starting images, and it is relatively easy to configure via the `.gitlab-ci.yml` file

- Why not TravisCI/etc?
	- Because our jobs typically run much longer than the maximum time, and one would have to setup the base image as well.

- Why not use a custom Docker image?
	- That is one possibility, especially since we have some `yum` packages that have to be installed. The default SLC6/CC7 images are quite nice, and come with CVMFS setup on them already (the most crucial part, since we get our software through it.) However it does involve an additional setup of image building, and setting up the image correctly to be able to access CVMSFS, etc.

- Why have 2 different repositories?
	- We have one (Github) repository for the main UHH2 code, and another (Gitlab) repository just for the CI scripts. This way we can separately develop each. Additionally, putting it in the UHH2 repository (which relies on branches for different "releases") would be a nightmare to keep every branch up to date. Far better to separate it out as a branch-independent feature.

- Why not a system like CMSSW, with Jenkins?
	- This is overkill for us, and also more difficult to initially setup.

- Why not XXX?
	- Either I didn't know about it, was too much of a faff, or didn't understand it. This was setup relatively quickly, and I wanted to keep it as simple as possible.

## Improvements

- More tests? e.g. check all python files (not just cmsRun configs) for spaces vs tab mixture (pylint?), run clang-format on C++ files

- An easy way for users to cancel running CI pipelines

## NTuple flattening

We would like to compare ntuple content before & after a PR: more accurately, compare the `getters` from each class / collection. To compare ntuples from different codes is not trivial: each set of compiled code is accompanied by a dictionary of methods; if you change the class methods, this will change the dictionary. Hence you won't be able to properly compare all `getters` in both sets of code. So we have to dump each tree into a dictionary-independent format, that doesn't take up a lot of room. I chose awkward array, as it's lightweight and simple. Note that we use awkward0 (not the newer awkward1), and output in the awkward file format (which awkward1 doesn't support): due to changes and some bugs in the awkward package, we have to use an older version (any of 0.12 - 0.14). This is specified in `requirements_local.txt`, which gets installed prior to running tree dumping.

Note that the process of dumping to a flat format is not easy: (py)ROOT has a limitation about how many nested variable-length methods it can "see", whilst our objects can break this (e.g. methods for `Jets::subjets()`). So instead we must ourselves determine the getters for each class. Then we can iterate over each, and, knowing its return type, ask for nested getters appropriately.

## Links

### Gitlab

- Gitlab CI YAML: https://docs.gitlab.com/ee/ci/yaml/README.html
- Gitlab CI variables: https://docs.gitlab.com/ee/ci/variables/
- CERN Gitlab examples: https://gitlab.cern.ch/gitlabci-examples/
- CERN Gitlab intro: https://cern.service-now.com/service-portal/article.do?n=KB0003137
- CERN git service: http://information-technology.web.cern.ch/services/git-service/full
- CERN Gitlab Service Portal (CERN authentication required): https://cern.service-now.com/service-portal/faq.do?se=git-service
- Installing/configuring CVMFS: https://opensciencegrid.org/docs/worker-node/install-cvmfs/

### Openshift/flask app

- https://blog.openshift.com/getting-started-python/
- https://blog.openshift.com/beginners-guide-to-writing-flask-apps-on-openshift/
- https://blog.openshift.com/how-to-install-and-configure-a-python-flask-dev-environment-deploy-to-openshift/
- https://blog.openshift.com/day-3-flask-instant-python-web-development-with-python-and-openshift/
- https://github.com/OpenShiftDemos/os-sample-python
- https://github.com/carlos-jenkins/python-github-webhooks
- https://gunicorn.org/

 
## Detailed setup instructions

See: [UHH2 Continuous Integration Setup Instructions](UHH2-Continuous-Integration-Setup-Instructions)