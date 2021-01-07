Following the intro page: [UHH2 Continuous Integration](UHH2-Continuous-Integration)

Steps:

- Enable UHH2 Github webhook
- Setup Gitlab repo
- Setup Openshift server to listen for Github
- Setup Gitlab CI
- Copy input MINIAOD files
- Setup webpage
- Setup Github collaborator account

## Assumptions

- This assumes the Openshift website is named `uhh2-paas`
- 

## Enable UHH2 Github webhook

- Go to [UHH2 > Settings > Webhooks](https://github.com/UHH2/UHH2/settings/hooks)
- If webhook isn't there: `Add webhook` button
  - Payload URL: `http://uhh2-paas.web.cern.ch/gitlab-forward` (the root URL should match your Openshift site name)
  - Content type: `application/JSON`
  - Under `Which events would you like to trigger this webhook?`, choose `Let me select individual events.`, and ensure `Labels` and `Pull Requests` are selected.
  - Ensure the `Active` checkbox is ticked


## Setup Gitlab repo

Needed since Openshift app is in the Gitlab repo

- Fork [UHH2/UHH2-integration](https://gitlab.cern.ch/UHH2/UHH2-integration) to your own CERN gitlab profile

> The CI pipeline is actually run on a fork of the UHH2/UHH2-integration gitlab repo, since it contains private variables (e.g. passwords). I highly recommend you also do the same, otherwise anyone with access to the repo settings (e.g. in an organisation) may also be able to see your secrets!

- `Settings` > `General`: `Project visibility: Internal` (must be Internal or Public to work)

## Setup Openshift repo

- Request an Openshift project:
  - Go to the [Web Services portal](https://webservices.web.cern.ch/)
  - Click on 'Create a Website'
  - 'Name': `uhh2-paas`, 'Description': `PaaS for UHH2 integration`, 'Category': `Official website`, 'Site type': `Paas Web Application`
  - After a few minutes, you will receive an e-mail telling you that your OpenShift website has been created.

- After being created, go to `Site Access & Permissions`: ensure visibility is set to `Internet` (so it can be seen outside the CERN network by Github)

- To administer the Openshift server, go to `https://openshift.cern.ch/console/project/uhh2-paas`

- We need to get the Openshift "SSH key" to give to Gitlab repo as a "Deploy key". This allows it to commit to Gitlab.

> Each project in OpenShift provisions a unique SSH key that can be used to pull private repositories. Gitlab "Deploy keys" allow read-only or read-write (if enabled) access to your repository.

- First, obtain the public part of the SSH key. From your dashboard in OpenShift, go to 'Resources' > 'Secrets' and select `sshdeploykey`. Clicking on 'show annotations' will display the public key (next to 'cern.ch/ssh-public-key')

- In your Gitlab repo, go to 'Settings' > 'Repository' (https://gitlab.cern.ch/raggleto/UHH2-integration/-/settings/repository), under "Deploy Keys" add a new key, with the public part you just copied. Also ensure that "Write access allowed" is ticked.

- We can now setup our project in Openshift. From the Openshift dashboard: "Add to Project" > "Browse Catalog" > "Python". In the popup box, hit "Next". Then leave the python version at "Latest", give it the name "uhh2-integration", and for the git repository give it the Gitlab **SSH** URL: e.g. `ssh://git@gitlab.cern.ch:7999/XXX/UHH2-integration.git`. Then hit "Create".

> Must be SSH, not https, otherwise deploy key won't work

- Note that the deploy key is only available whilst it is _building_ the image, not when it is actually _running_. We also need access to it when running to be able to push to gitlab. To do this, we will mount the secret as a volume. From Openshift dashboard sidebar, "Resources" > "Secrets". Click on "sshdeploykey", then "Add to Application" button in upper right. In the popup box, select your application (uhh2-integration), 
then select "Volume", and enter `/secret` as the Mount Path.

From Openshift dashboard sidebar, "Applications" > "Deployments", then click on the **name** of your deployment (e.g. `uhh2-integration`). This will show you info about the running app, and show past versions. You should see 4 tabs: "History", "Configuration", "Environment", "Events". Click on "Configuration".


## Links

https://cern.service-now.com/nav_to.do?uri=%2Fkb_view.do%3Fsysparm_article%3DKB0004358

https://cern.service-now.com/service-portal/?sys_kb_id=1423fd0a4f2cb2807db7d3ef0310c734&id=kb_article_view&sysparm_rank=12&sysparm_tsqueryId=ad5bbda51bada450f86e40498b4bcbbe
