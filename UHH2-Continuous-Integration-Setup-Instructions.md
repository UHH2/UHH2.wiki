Following the intro page: [UHH2 Continuous Integration](UHH2-Continuous-Integration)

Steps:

- [Assumptions](#Assumptions)
- [Enable UHH2 Github webhook](#Enable-UHH2-Github-webhook)
- [Setup Gitlab repo](#Setup-Gitlab-repo)
- [Setup Openshift app](#Setup-Openshift-app)
- [Setup Github collaborator account (Allowing Gitlab to write stuff to Github)](#Setup-Github-collaborator-account-(Allowing-Gitlab-to-write-stuff-to-Github))
- [Setup Gitlab CI](#Setup-Gitlab-CI)
  - [Kerberos token / CERN service account](#Kerberos-token-/-CERN-service-account)
- [Copy input MINIAOD files](#Copy-input-MINIAOD-files)
- [Setup webpage](#Setup-webpage)
- [Transferring to new admin](#Transferring-to-new-admin)
- [Linke](#Links)

## Assumptions

- Anything in `<...>` you should replace as appropriate
- This assumes the Openshift website is named `uhh2-paas`. It will be referred to as `<openshift_name>`

## Enable UHH2 Github webhook

- Go to ["UHH2" > "Settings" > "Webhooks"](https://github.com/UHH2/UHH2/settings/hooks) in Github
- If webhook isn't there: "Add webhook" button
  - Payload URL: `http://<openshift_name>.web.cern.ch/gitlab-forward` (the root URL should match your Openshift site name)
  - Content type: `application/JSON`
  - Under `Which events would you like to trigger this webhook?`, choose `Let me select individual events.`, and ensure `Labels` and `Pull Requests` are selected.
  - Ensure the `Active` checkbox is ticked


## Setup Gitlab repo

Needed since Openshift app is in the Gitlab repo

- Fork [UHH2/UHH2-integration](https://gitlab.cern.ch/UHH2/UHH2-integration) to your own CERN gitlab profile

> The CI pipeline is actually run on a fork of the UHH2/UHH2-integration gitlab repo, since it contains private variables (e.g. passwords). I highly recommend you also do the same, otherwise anyone with access to the repo settings (e.g. in an organisation) may also be able to see your secrets!

- "Settings" > "General": `Project visibility: Internal` (must be Internal or Public to work)

## Setup Openshift app

- Request an Openshift project:
  - Go to the [Web Services portal](https://webservices.web.cern.ch/)
  - Click on "Create a Website"
  - "Name": `<openshift_name>`, "Description": `PaaS for UHH2 integration`, "Category:: `Official website`, "Site type": `Paas Web Application`
  - After a few minutes, you will receive an e-mail telling you that your OpenShift website has been created.

- After being created, go to "Site Access & Permissions": ensure visibility is set to `Internet` (so it can be seen outside the CERN network by Github)

- To administer the Openshift server, go to `https://openshift.cern.ch/console/project/<openshift_name>`

- We need to get the Openshift "SSH key" to give to Gitlab repo as a "Deploy key". This allows it to commit to Gitlab.

> Each project in OpenShift provisions a unique SSH key that can be used to pull private repositories. Gitlab "Deploy keys" allow read-only or read-write (if enabled) access to your repository.

- First, obtain the public part of the SSH key. From your dashboard in OpenShift, in the sidebar go to "Resources" > "Secrets" and select `sshdeploykey`. Clicking on "show annotations" will display the public key (next to `cern.ch/ssh-public-key`)

- In your Gitlab repo, go to "Settings:" > "Repository", under "Deploy Keys" add a new key, with the public part you just copied. Also ensure that `Write access allowed` is ticked.

- We can now setup our project in Openshift. From the Openshift dashboard: "Add to Project" > "Browse Catalog" > "Python". In the popup box, hit "Next". Then leave the python version at "Latest", give it the name "uhh2-integration", and for the git repository give it your Gitlab **SSH** URL: e.g. `ssh://git@gitlab.cern.ch:7999/<yourCERNname>/UHH2-integration.git`. Then hit "Create".

> Must be SSH, not https, otherwise deploy key won't work

- Note that the deploy key is only available whilst it is _building_ the image (i.e. _pulling_ from gitlab), not when it is actually _running_. We also need access to it when running to be able to _push_ to gitlab. To do this, we will mount the secret as a volume. From Openshift dashboard sidebar, "Resources" > "Secrets". Click on "sshdeploykey", then "Add to Application" button in upper right. In the popup box, select your application (uhh2-integration), then select "Volume", and enter `/secret` as the Mount Path. This location is used in the `app.sh` script.

- You can see info about your application deployment. From Openshift dashboard sidebar, "Applications" > "Deployments", then click on the **name** of your deployment (e.g. `uhh2-integration`). You can also get here from the main dashboard page, by clicking on the name of your application ("uhh2-integration"). This will show you info about the running app, and show past versions. You should see 4 tabs: "History", "Configuration", "Environment", "Events". 

- We also need to add some variables for `git commit` & `push` to work properly. This is done by setting environment variables in the application. In the application deployment page, under the "Environment" tab, use the "Add Value" button to add `GIT_USERNAME` and `GIT_EMAIL` with your CERN Gitlab username & email. These are automatically used by the `app.sh` script.

- We can also set the building of the app to happen automatically, whenever the gitlab repo is updated. From the sidebar, click on "Builds" > "Builds". Then click on your app's name. This will show you info about the building of the app, and show past versions. You should see 4 tabs: "History", "Configuration", "Environment", "Events". Click on "Configuration". Copy the "Generic Webhook URL". Now go into your Gitlab repo, "Settings" > "Webhooks". Paste the copied URL into the "URL" field. Tick `Push events`, and type `master` into the "Branch name or wildcard pattern to trigger on" field. (This ensures builds only happen for master branch; other branches are for PR testing, so we don't want them to trigger a rebuild!). Also tick `Enable SSL verification`. Then click the "Add webhook" button.

- Test this by clicking the "Test" dropdown box, and selecting "Push event". It should say "Hook executed successfully: HTTP 200". 

- You can test your app is running & accessible by going to `http://<openshift_name>.web.cern.ch/`. It should say "Hello. This is your new app."

> How pages are routed is determined in `openshiftapp.py`. The contents of this index pages is defined by the function decorated with [`@app.route('/')`](https://gitlab.cern.ch/UHH2/UHH2-integration/-/blob/4b76208225f0e404ee04c3441a7ebc4ea7a085d0/openshiftapp.py#L97-99) 

- You can monitor what happens when a PR / label is added to Github: if you go to your Openshift application deployment page, and click "View log", you can see it printout the JSON that it gets from Github, as well as other info.

## Setup Github collaborator account (Allowing Gitlab to write stuff to Github)

- The last connection is allowing Gitlab to add labels, write comments etc to GitHub. To do this, I use a separate Github account, whose only purpose is this (to avoid any security leaking), `uhh2-bot`.

- To authenticate, we need a "Personal access token" for this account from Github: "Settings" > "Developer Settings" > "Personal access tokens". Click "Generate new token" button. Give it a name, and ensure that only `public_repo` is ticked. Then copy the token.

- We then add this to the Gitlab CI as an environment variable: In your Gitlab repo: "Settings" > "CI/CD" > expand "Variables". Add variable with key `GITHUB_TOKEN` and paste your deploy key in the "Value" field.

## Setup Gitlab CI

- Gitlab CI is automatically enabled when you have a `.gitlab-ci.yml` file.

- However, we need to define some more things & env vars.

### Kerberos token / CERN service account

- A kerberos token is needed to authenticate with CERN services, e.g. for copying files from EOS. You will need a CERN service account to get a kerberos token. Do not use your main CERN account.

- Go to https://account.cern.ch/account/Management/NewAccount.aspx, select "Service", click "Next" button, then:
  - Login: `uhh2integration`
  - Name: `UHH2 integration`
  - Email: `uhh2.integrationNOSPAM@cern.ch`
  - Description: `UHH2 integration CERN account`

- Set password

- In Gitlab, "Settings" > "CI/CD" > "Variables". Add `KRB_USERNAME` as the service account login, and `KRB_PASSWORD` as the service account password.

- You should also ask for an EOS project space: https://cernbox-manual.web.cern.ch/cernbox-manual/en/project_space/requesting_for_project_space.html Ours is currently `/eos/project/u/uhh2integration/`

- You should then add your personal CERN account to the admin egroup, and the writers egroup (in theory the latter inherits from the former, but it didn't work for me).

## Copy input MINIAOD files

- To get MINIAOD input files for ntuples, we put them on the project EOS/cernbox beforehand, then in the CI job we use `xrdcp` to copy then from EOS to the CI worker.

- First, the MINIAOD files must be copied across to the project EOS. The list of files is stored as part of the cmsRun configs in `cmsrun_jobs.py`. Use the `generateXrdcpCmds.py` to create the commands to copy the files across to EOS. I find it useful to pipe them into a script and execute it. This step only needs to be done once, or when you add new jobs to `cmsrun_jobs.py`. Note that this has to be done on LXPLUS as NAF can't access EOS. Also, you have to do `voms-proxy-init` beforehand, as well as a `kinit` for the service account, so that you can (a) get files via xrootd, (b) put them in service account EOS.

- Then in Gitlab add a CI variable (like for `KRB_USERNAME`) of `EOS_ACCOUNT_USERNAME` with service account username, and `EOS_ACCOUNT_PASSWORD` with the service account password. These will be needed for the website as well.

## Setup webpage

- We use an EOS website. This is much faster to upload to than DFS, and to maintain, and has more space.

- To get an EOS page: go to web services: https://webservices.web.cern.ch/webservices/, "Create a new website"
  - "Site category": `Official website`
  - "Site name": `uhh2-integration-results`
  - "Description": `UHH2 integration test results`
  - "Site type": `EOS`
  - "Project directory": `/eos/project/u/uhh2integration/www`

- We will be putting the webpages in `/eos/project/u/uhh2integration/www/UHH2integration` subdirectory. `mkdir` this directory on lxplus.

- Once created, you will need a `.htaccess` file in this directory, to enable directory listing. Create `/eos/project/u/uhh2integration/www/UHH2integration/.htaccess` with contents

```
Options +Indexes
```
 
- In Gitlab, add CI variables:
  - `EOS_PATH`: the path that website directories will be copied to. For us that's `/eos/project/u/uhh2integration/www/`

- The website will be available at https://uhh2-integration-results.web.cern.ch/

## Transferring to new admin

When a new person takes over the system, not every step needs to be done again, only the following:

- Make sure new person has control over CERN service account

- Make sure new person has control over github bot account `uhh2-bot`

- New person need fork of UHH2-integration repo, setup CI variables, add github bot account token

- New person will have to take control over openshift website, and change the openshift server to pull from their fork (set `GIT_USERNAME` and `GIT_EMAIL` in `Deployments > uhh2-integration > Environment`, for committing and pushing the new branch to gitlab to trigger the text)


## Links

https://cern.service-now.com/nav_to.do?uri=%2Fkb_view.do%3Fsysparm_article%3DKB0004358

https://cern.service-now.com/service-portal/?sys_kb_id=1423fd0a4f2cb2807db7d3ef0310c734&id=kb_article_view&sysparm_rank=12&sysparm_tsqueryId=ad5bbda51bada450f86e40498b4bcbbe

https://account.cern.ch/account/Help/?kbid=011010

https://espace.cern.ch/webservices-help/Websitemanagement/ConfiguringAFSSites/Pages/DirectoryBrowsingforAFSsites.aspx

https://gitlab.cern.ch/ci-tools/ci-web-deployer/-/blob/master/bin/deploy-eos
