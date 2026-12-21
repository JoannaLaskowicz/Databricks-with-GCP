DATABRICKS  |  GOOGLE CLOUD PLATFORM

Databricks & GCP Project
<img width="1859" height="846" alt="Architektura projektu_ przepływ danych" src="https://github.com/user-attachments/assets/b5b839c7-ab9c-49ab-918d-5b7d62291ded" />


Auto Loader  |  Structured Streaming  |  Workflow Orchestration

Project implementation sequence  —  infrastructure setup, data pipeline development, orchestration and promotion from DEV to UAT.

I. Infrastructure Setup — DEV Environment

1.  Create two projects in Google Cloud Platform (GCP): DEV and UAT.

2.  Create the Databricks Unity Catalog metastore, including a GCS bucket for metadata. Configure the service account permissions required to access the bucket (Storage Admin role).

3.  Create two Databricks workspaces.

4.  Assign both workspaces to the metastore to enable Unity Catalog.

5.  Set up the DEV environment:

5.1. Create the DEV storage bucket in GCP

5.2. Set up the bucket folder structure

landing/

raw_traffic/

raw_roads/

checkpoints/

medallion/

bronze/

silver/

gold/

5.3. Create the DEV catalog

Catalog name: dev_catalog

5.4. Create storage credentials

Create dev_storage credentials to access the Google Cloud Storage bucket.

5.5. Create five external locations to access Google Cloud Storage

landing_dev

checkpoints_dev

bronze_dev

silver_dev

gold_dev

5.6. Create the Databricks cluster

Cluster name: dev-cluster

II. Development Steps

01-NB — Create schemas dynamically

bronze

silver

gold

02-NB — Create Bronze tables dynamically

raw_roads

raw_traffic

03-NB — Load data to Bronze (Auto Loader)

Load data from the landing location into Bronze tables.

04-NB — Transform Silver traffic (Structured Streaming)

Bronze → clean and transform → Silver tables.

05-NB — Transform Silver roads (Structured Streaming)

Bronze → clean and transform → Silver tables.

06-NB — Perform Gold transformations (Structured Streaming)

Silver → aggregations → Gold tables.

Gold tables

gold_traffic

gold_roads

Traffic volume by year

Traffic by region

Road usage statistics

EV adoption trend

III. Workflow orchestration

A. Configure the DEV workflow

Ensure that all notebooks are production-ready.

Create an ETL workflow and set the parameter: env = dev.

Task 1: Load to Bronze (03-NB)

Task 2: Silver traffic transformation (04-NB)

Task 3: Silver roads transformation (05-NB)

Task 4: Gold transformations (06-NB)

Configure the trigger: file arrival in the raw_traffic GCS location.

B. Set up GitHub

Set up GitHub for the DEV → UAT → PRD promotion flow.

Integrate GitHub with Databricks.

Create the following branches:

main — PRD

dev

uat

C. Commit and test the DEV code

Move the DEV code to the dev branch.

Commit and push the changes. Note: install Databricks on top of GitHub (as specified in the original project notes).

Update the pipeline Git settings (repository URL and branch) for all tasks, and select the relevant notebook paths.

Run and test the pipeline; confirm that it completes successfully.

D. Set up the UAT infrastructure

Open the UAT project in GCP.

Create the UAT bucket in GCS.

UAT bucket folder structure

landing/

raw_traffic/

raw_roads/

checkpoints/

medallion/

bronze/

silver/

gold/

Create storage credentials: bkt-uat-creds.

Create five external locations to access GCS:

landing_uat

checkpoints_uat

bronze_uat

silver_uat

gold_uat

Create the UAT catalog: uat_catalog.

Create the UAT cluster: uat-cluster.

E. Configure UAT workflow orchestration

Complete code implementation in the DEV environment and commit it to the dev branch.

Integrate GitHub with the Databricks UAT workspace.

Create a pull request (PR) in GitHub to promote code from dev to uat.

Pull request process

Open GitHub and create the pull request.

After the PR is successful, the code is available on the UAT branch.

Pull the changes from the uat branch into the Databricks workspace.

Create schemas and Bronze tables in UAT

Run 01-NB to create the following schemas dynamically:

bronze

silver

gold

Run 02-NB to create Bronze tables dynamically:

raw_roads

raw_traffic

Create and test the UAT ETL workflow

Ensure that all notebooks are production-ready.

Create the ETL workflow and set the parameter: env = uat.

Task 1: Load to Bronze (03-NB)

Task 2: Silver traffic transformation (04-NB)

Task 3: Silver roads transformation (05-NB)

Task 4: Gold transformations (06-NB)

Configure the trigger: file arrival in the raw_traffic GCS location.

Run a test execution.


