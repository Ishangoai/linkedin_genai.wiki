### These steps outline what needs to be done to configure IaC (tofu) for a new GCP project
* Add the following Github CodeSpaces secrets: `GCP_PROJECT_NAME` eg. ishango-ai-project
* Add the following GitHuB Action Secrets: `GCP_PROJECT_NAME` eg. ishango-ai-project, `BUCKET_NAME` eg. ishango-ai-project-state-bucket
* Start GitHub CodeSpaces and type `gcloud auth login` into the terminal. Follow the instruction to authenticate GCP access. 
* Run the `cloud_config.sh` file by typing `cd /workspaces/AIMS_course/opentofu && source cloud_config.sh` in the terminal
* copy-paste `tofu-key.json` into GitHub CodeSpaces secrets as `GOOGLE_CREDENTIALS`
* get the project number with `gcloud list projects` and create a GitHub Actions secret called `PROJECT_NUMBER`
* initialize Opentofu `tofu init -backend-config="bucket=${GCP_PROJECT_NAME}_state_bucket"`
**NB: If you don't initializee the tofu to  use the GCP bucket backend at this stage, Github action action will attempt to initialize it, and fail with "Message: 403 permission denied or bucket doesn't exist"**