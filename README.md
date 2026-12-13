# Terraform GitHub lab

Managed repository: https://github.com/al7xey/devops-terraform-lab

Requires Terraform >=1.6. Provider 6.7.5 replaces PDF version 6.7.2 because 6.7.2 fails internal schema validation (destroy_on_drift in github_actions_secret).

Copy terraform.tfvars.example to terraform.tfvars and set owner/webhook URL. The live configuration manages the repository, main protection and webhook. A consenting reviewer has not been identified; full-main.tf.example/full-variables.tf.example retain the four-resource exercise template.

Supply GITHUB_TOKEN only through the process environment. Run terraform init, fmt, validate, plan -out=lab.tfplan, inspect the plan, then apply lab.tfplan. Do not copy state or tokens into Git. Cloning this repository does not restore state; use the protected original state or import the existing objects.

Branch protection drift was detected with exit code 2 and repaired by Terraform; subsequent plan returned 0. Webhook issues/opened delivery returned HTTP 200. Review exercise is awaiting an independent consenting reviewer: https://github.com/al7xey/devops-terraform-lab/pull/2

Do not remove branch protection or webhook before evidence is saved. Cleanup must use a reviewed Terraform plan. No infrastructure destroy is run by these instructions.
