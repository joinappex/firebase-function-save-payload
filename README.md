# Firebase Function Save Payload - Deployment

This repo deploys the [`savePayload`](https://github.com/TechArtists/backend-firebase-function-save-payload) Firebase Cloud Function to our projects using a reusable GitHub Actions workflow from the upstream repo.

## How It Works

The [deploy workflow](.github/workflows/deploy.yml) calls the reusable workflow from [TechArtists/backend-firebase-function-save-payload](https://github.com/TechArtists/backend-firebase-function-save-payload) to deploy the `savePayload` function across multiple Firebase projects.

## Deploying

1. Go to the **Actions** tab in this repository
2. Select **Deploy Firebase Functions**
3. Choose a Firebase project or **all**, then click **Run workflow**.

**All** deploys to all configured projects in parallel.

### Dedicated runtime service accounts

To opt a Firebase project in, create a runtime service account in that project. In Google Cloud IAM, grant:

- The runtime account `roles/storage.objectUser` on the `appex_app_payloads` bucket in `appex-data-imports`. This includes the permission to delete the function's temporary write-probe object and applies to all objects in the shared bucket.
- The runtime account a custom role containing `firebase.clients.list` in its own Firebase project.
- The GitHub Actions deploy account `roles/iam.serviceAccountUser` on the new runtime account.

Under **Settings → Secrets and variables → Actions → Variables**, set the repository variable `SAVE_PAYLOAD_SERVICE_ACCOUNTS` to a JSON object mapping Firebase project IDs to full service account emails:

```json
{
  "example-staging": "save-payload-runtime@example-staging.iam.gserviceaccount.com"
}
```

Projects without an entry use the default runtime account selection. For a rollout, select a staging project first. Verify the runtime account on the live revision and check that a payload submitted by an existing build reaches the importer before deploying to production.

## Adding a New Project

1. Run the setup script to configure permissions:

   ```bash
   ./scripts/setup-project-permissions.sh <PROJECT_ID>

   # Or with bucket permissions in one go:
   ./scripts/setup-project-permissions.sh <PROJECT_ID> firebase-function-deploy@appex-data-imports.iam.gserviceaccount.com <BUCKET_PROJECT> <BUCKET_NAME>
   ```

   See [scripts/README.md](scripts/README.md) for full documentation.

2. Add the project ID to both the target choices and the all-projects list in [.github/workflows/deploy.yml](.github/workflows/deploy.yml).

## Prerequisites

- A `GCP_SA_KEY` GitHub secret with the service account key (already configured)
- Target projects must have the required IAM permissions and APIs enabled — see the [upstream README](https://github.com/TechArtists/backend-firebase-function-save-payload#readme) for details

## Project Structure

```
.github/workflows/deploy.yml   # Calls the upstream reusable workflow
scripts/                        # Project setup/permissions scripts
```
