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

- Go to [UHH2 - Settings - Webhooks](https://github.com/UHH2/UHH2/settings/hooks)
- If webhook isn't there: `Add webhook` button
  - Payload URL: `http://uhh2-paas.web.cern.ch/gitlab-forward` (the root URL should match your Openshift site name)
  - Content type: `application/JSON`
  - Under `Which events would you like to trigger this webhook?`, choose `Let me select individual events.`, and ensure `Labels` and `Pull Requests` are selected.
  - Ensure the `Active` checkbox is ticked


## Setup Gitlab repo

Needed since Openshift app is in the Gitlab repo

- Fork [UHH2/UHH2-integration](https://gitlab.cern.ch/UHH2/UHH2-integration) to your own CERN gitlab profile

> The CI pipeline is actually run on a fork of the UHH2/UHH2-integration gitlab repo, since it contains private variables (e.g. passwords). I highly recommend you also do the same, otherwise anyone with access to the repo settings (e.g. in an organisation) may also be able to see your secrets!

- `Settings - General: Project visibility: Internal` (must be Internal or Public to work)

## Setup Openshift repo

- Request an Openshift project:
  - Go to the [Web Services portal](https://webservices.web.cern.ch/)
  - Click on 'Create a Website'
  - 'Name': `uhh2-paas`, 'Description': `PaaS for UHH2 integration`, 'Category': `Official website`, 'Site type': `Paas Web Application`
  - After a few minutes, you will receive an e-mail telling you that your OpenShift website has been created.




https://cern.service-now.com/nav_to.do?uri=%2Fkb_view.do%3Fsysparm_article%3DKB0004358