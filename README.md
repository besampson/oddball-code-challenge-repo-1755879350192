# oddball-code-challenge-repo-1755879350192

# Coding Challenge

## Problem Description

Hello,

As a DevOps Engineer for Oddball, you will be expected to have experience with Kubernetes, AWS, and CI/CD pipelines. To assess your skills, we would like you to automate a simple deployment process using these technologies.

You are given a simple web application. Your task is to write an automation script using Terraform and Ansible to deploy this application on a Kubernetes cluster in AWS ECS. You will also need to set up a CI/CD pipeline using Github Actions to automate the build and deployment process every time a change is pushed to the main branch.

## Requirements

1. Set up an AWS ECS environment using Terraform.
2. Write an Ansible playbook to deploy the web application on a Kubernetes cluster.
3. Set up a CI/CD pipeline using Github Actions. The pipeline should automate the build and deployment process every time a change is pushed to the main branch.
4. Document the steps and commands used in the process.

## Technical Specifications

This challenge requires:

- Terraform for creating and managing your AWS ECS environment.
- Kubernetes for container orchestration.
- Ansible for writing your deployment playbook.
- Github Actions for your CI/CD pipeline.

We have provided a simple web application for you to deploy, located in the `/app` directory.

## Evaluation Criteria

The solutions will be evaluated on:

- Correct setup of AWS ECS environment using Terraform.
- Correct deployment of the application on Kubernetes using Ansible.
- Correct setup of CI/CD pipeline using Github Actions.
- Quality of documentation.

## Submission Instructions

Please submit your solution by pushing your code to a Github repository and sharing the link with us. Please make sure to include a README file documenting the steps and commands used in the process. 

Please also include any additional notes or assumptions you made during the challenge.

## Starter Code

We have provided some starter code files to help you get started:

- main.tf: A starter Terraform file for setting up your AWS ECS environment. Note: there might be a few bugs in this file.
- playbook.yml: A starter Ansible playbook for deploying your application on Kubernetes.
- .github/workflows/main.yaml: A starter Github Actions workflow file for your CI/CD pipeline.

Please note that these starter files may have bugs and it is your responsibility to identify and fix them.

Good luck!