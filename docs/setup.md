# Setup

## GitHub Repo Settings
GitHub template repositories do not copy over repository settings - these must be done manually. Some settings to consider are as follows.

### Branch ruleset(s)
- Consider creating a ruleset that:
    - Blocks force pushes
    - Requires a pull request (PR) before merging with at least 1 approver
    - Optionally requires signed commits
    - Optionally requires CI checks
    - Any other rules applicable to your project

### Advanced Security
#### Private Vulnerability Reporting
- Enable private vulnerability reporting
- Configure settings to require CWE assignment if desired
- Configure settings with a daily advisory limit

#### Dependabot
- Enable Dependabot security updates
- Edit `.github/dependabot.yml` for your package ecosystem

#### Code Security
- Enable CodeQL analysis
- Optionally use CodeQL advanced

#### Secret Protection
- Confirm `Push Protection` is on

## File Changes
- TODO: Provide command users can run to replace all project-specific naming across the repo

## GitHub Actions
### Release Please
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
