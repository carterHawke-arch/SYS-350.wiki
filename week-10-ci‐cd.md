## Terraform CI/CD on GitHub Actions (Module 9 Enrichment)

[Code Here](https://github.com/carterHawke-arch/SYS-350/tree/cicd-floci)

In this lab I pushed a Terraform project to GitHub and had GitHub Actions run it automatically on every push. The pipeline checks the code, starts floci (a local AWS emulator) inside the runner, deploys an S3 website, a DynamoDB table, and a Lambda function, verifies them, then destroys everything. No AWS account needed.

```
automation-pd/
├── .github/workflows/cicd.yml
└── ci-cd/
    ├── main.tf
    ├── .gitignore
    ├── site/index.html
    ├── site/error.html
    └── lambda/lambda_function.py
```
<img width="1170" height="427" alt="image" src="https://github.com/user-attachments/assets/97e57cfa-410f-439f-bc87-223d40946839" />

## plan

| Step | What It Does |
|---|---|
| Check out / Set up Terraform | Copies the repo onto the runner and installs Terraform |
| fmt, init, validate | Checks formatting and catches config errors |
| Build Lambda package | Zips the Lambda code (CI builds it, so it's not committed) |
| Start floci | Starts the AWS emulator and waits until it's healthy |
| Plan | Saves what Terraform will change to a plan file |
| Apply | Deploys the saved plan (push only) |
| Verify | Checks the website and lists the table and function (push only) |
| Destroy | Tears everything down (push only) |

<img width="656" height="295" alt="image" src="https://github.com/user-attachments/assets/9e5f210a-c24f-44cb-9858-0fc9545daaed" />

## cicd.yml

The workflow only runs for the `cicd-floci` branch:

```yaml
on:
  push:
    branches: [cicd-floci]
  pull_request:
    branches: [cicd-floci]
```

`push.branches` checks the branch I pushed to. `pull_request.branches` checks the branch the PR is merging **into**. A push to `master` started no run at all, while the same push to `cicd-floci` did.

<img width="612" height="85" alt="image" src="https://github.com/user-attachments/assets/7cb03a87-4a34-461e-97eb-13e0fbdf7de1" />

## Breaking It

| Beat | What I Broke | What Failed |
|---|---|---|
| 1 | Removed spacing on one line in `main.tf` | `fmt -check` named `main.tf` |
| 2 | Typed `var.student_nam` | `validate` reported an undeclared variable |
| 3 | Deleted `skip_requesting_account_id` | Plan tried to reach real AWS STS |
| 4 | Built the zip after Apply | Apply couldn't find `lambda.zip` |
| 5 | No `env:` block | Verify got an empty bucket name and the AWS CLI had no credentials |

### 1: Formatting
<img width="1397" height="639" alt="image" src="https://github.com/user-attachments/assets/fbbfcb7b-282a-4ad1-9221-f790b34bc124" />

<img width="737" height="356" alt="image" src="https://github.com/user-attachments/assets/d8fe584f-397b-4d53-bb00-c132b6e4364c" />

### 2: Undeclared Variable
<img width="783" height="491" alt="image" src="https://github.com/user-attachments/assets/f40b6c7b-9a04-4938-9ba6-0dd0fd536198" />

<img width="716" height="333" alt="image" src="https://github.com/user-attachments/assets/e2428ef1-7d76-4a32-b6b9-72f505c049fa" />

### 3: Missing Skip Flag
<img width="1368" height="433" alt="image" src="https://github.com/user-attachments/assets/98cb0069-a8ad-436c-920c-be81b622b24d" />

<img width="1102" height="468" alt="image" src="https://github.com/user-attachments/assets/66556cf9-05da-423f-a9ef-75020c8359d0" />

### 4: Step Order
The zip is an input to Apply, so it has to be built first. I moved "Build Lambda package" above Plan.
<img width="942" height="507" alt="image" src="https://github.com/user-attachments/assets/7bd850a6-15c4-4e10-b720-79fffac79084" />

- Apply and plan work, run fails because of missing env block covered next.
<img width="1024" height="692" alt="image" src="https://github.com/user-attachments/assets/0d0abe86-0a57-4690-8be8-bf117814aeb8" />

### 5: Env Block
Each step runs in a fresh shell, so the variables have to live in the job's `env:` block.

```yaml
env:
  AWS_ACCESS_KEY_ID: test
  AWS_SECRET_ACCESS_KEY: test
  AWS_DEFAULT_REGION: us-east-1
  TF_VAR_student_name: student
```
<img width="1163" height="573" alt="image" src="https://github.com/user-attachments/assets/ac99d00c-1726-4d0a-9f93-4a077132dced" />

## Pull Request Gating

I made an `update-greeting` branch off `cicd-floci`, changed the paragraph on the index page (kept "Hello from S3"), and opened a PR into `cicd-floci`. The PR run checked and planned the change, and skipped Apply, Verify, and Destroy. Merging the PR triggered a full deploy.

<img width="868" height="208" alt="image" src="https://github.com/user-attachments/assets/eabe89ed-cd7e-4d17-80e4-d75f10a0a772" />

<img width="798" height="390" alt="image" src="https://github.com/user-attachments/assets/8ea07a17-dc8c-46f6-9e31-0074da6d74a8" />

## Final Green Run

<img width="917" height="298" alt="image" src="https://github.com/user-attachments/assets/697c2d68-8762-42a2-8241-de6fbae08b4a" />

<img width="853" height="221" alt="image" src="https://github.com/user-attachments/assets/43802098-3b85-4f2c-bedf-7620c74fcc1c" />

## Reflection

The first runs taught me the most because the pipeline couldn't find my Terraform at all. My repo holds several projects, so the workflow ran from the repo root where there was no `main.tf`, and `fmt -recursive` was scanning folders that weren't part of this lab. Adding `working-directory: ci-cd` showed me that a pipeline only knows what you tell it, and that where a command runs matters as much as what the command is.