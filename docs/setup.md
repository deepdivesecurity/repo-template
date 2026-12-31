# Setup

## Release Please
Either:
1. Enable:
    > Allow GitHub Actions to create and approve pull requests
    - Navigate to Settings > Actions (General) > Allow GitHub Actions to create and approve pull requests

**OR**

2. Create a GitHub app
    - Navigate to Settings > Developer settings > GitHub Apps > New GitHub App
    - Name the app
    - Set the homepage URL to the repo URL
    - Uncheck Webhook -> Active
    - Set repository permissions
        - Contents: Read and write
        - Issues: Read and write
        - Pull requests: Read and write
    - Create app
    - Install app
        - Navigate to install app
        - Install app on account
        - Select repo to install app to
    - Generate credentials
        - Navigate to app through: Settings > Developer settings > GitHub Apps > Your_APP
        - Click Edit
        - Navigate to Credentials
        - Navigate to Key pairs
        - Click New key
        - Save the .pem file
    - Create repository secrets
        - Save the App ID from Settings > Developer settings > GitHub Apps > Your_APP > General into a repository secret `RELEASE_PLEASE_APP_ID`
        - Save the .pem file contents from the previous step into a repository secret `RELEASE_PLEASE_APP_PRIVATE_KEY`
