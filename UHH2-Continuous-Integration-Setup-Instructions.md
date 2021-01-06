Following the intro page: [UHH2 Continuous Integration](UHH2-Continuous-Integration)

Steps:

1) Enable UHH2 Github webhook
2) Setup Openshift server to listen for Github
3) Setup Gitlab repo
4) Setup Gitlab CI
5) Copy input MINIAOD files
6) Setup webpage
7) Setup Github collaborator account


## 1: Enable UHH2 Github webhook

- Go to [UHH2 - Settings - Webhooks](https://github.com/UHH2/UHH2/settings/hooks)
- If webhook isn't there: `Add webhook` button
  - Payload URL: `http://uhh2-paas.web.cern.ch/gitlab-forward`
  - Content type: `application/JSON`
  - Under `Which events would you like to trigger this webhook?`, choose `Let me select individual events.`, and ensure `Labels` and `Pull Requests` are selected.
  - Ensure the `Active` checkbox is ticked

## 2: Setup Openshift server

## 3: