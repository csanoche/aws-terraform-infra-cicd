# One-Week AWS Terraform Portfolio Project

## Repository Name

- `aws-terraform-infra-cicd`
## Project Statement

Build a small AWS environment for hosting a simple internal status/operations webpage. The page itself can be a static HTML page served by Nginx on a single EC2 instance.

The infrastructure will be provisioned with Terraform, stored in GitHub, and managed through a GitHub Actions CI/CD workflow. Terraform state will be remote so both the local machine and CI/CD workflow operate against the same infrastructure state. If the core Terraform and CI/CD workflow is completed on schedule, add basic AWS-native monitoring and alerting with CloudWatch.

The project is meant to demonstrate that I can work with AWS and Terraform at an entry-level Cloud/DevOps role: design a small environment, provision it repeatably, manage infrastructure changes through Git, automate Terraform operations, and observe the resulting infrastructure.

The webpage is deliberately simple. The portfolio focus is the **infrastructure lifecycle**, not application development.

## Project Stack

- **Cloud:** AWS
- **Infrastructure as Code:** Terraform
- **Source control:** GitHub
- **CI/CD:** GitHub Actions
- **Compute:** Amazon EC2
- **Networking:** Amazon VPC
- **Web server:** Nginx
- **Terraform state:** Remote backend on AWS
- **Monitoring:** Amazon CloudWatch *(if time allows)*
- **Development environment:** Windows + WSL

---

## Initial Project Components

The project should contain, at minimum:

### AWS Infrastructure

- A VPC
- Subnet(s) required by the chosen design
- Internet connectivity for the workload
- Routing required for that connectivity
- Security group(s)
- One EC2 instance hosting the internal status/operations webpage
- IAM resources required by the infrastructure or automation

The exact CIDR ranges, subnet layout, access rules, instance configuration, and other architectural choices are decisions to make during the project. The intended workload is already defined: a simple static status/operations webpage served from the EC2 instance.

### Terraform

Terraform will provision and manage the AWS infrastructure.

The project should include:

- AWS provider configuration
- Infrastructure resources
- Input variables where appropriate
- Useful outputs
- Remote Terraform state
- A structure that remains understandable for a small project

The exact Terraform file layout, use of modules, naming conventions, and state implementation remain design decisions.

### GitHub and CI/CD

The Terraform project will live in GitHub.

GitHub Actions should eventually provide an infrastructure workflow that can:

- Check Terraform formatting
- Validate Terraform configuration
- Produce a Terraform plan
- Apply approved infrastructure changes
- Authenticate to AWS without storing long-lived AWS credentials in the repository

The exact trigger rules, approval process, branch strategy, and workflow structure are design decisions to make during the project.

### Monitoring — If Core Project Is Complete

Add basic monitoring for the provisioned infrastructure using AWS-native tooling.

The goal is simply to demonstrate that the infrastructure can be observed after deployment.

Possible areas to cover:

- EC2 health or resource metrics
- Workload availability
- Logs if useful
- At least one meaningful alert

The exact monitoring design is not predetermined.

### Documentation

The finished repository should explain:

- What the project builds
- Architecture
- Terraform workflow
- CI/CD workflow
- AWS authentication approach
- Monitoring approach, if implemented
- Design decisions
- Cost considerations
- Known limitations
- Problems encountered and lessons learned

---

## Intended End-to-End Flow

```text
Local development in WSL
        |
        | Terraform changes
        v
GitHub repository
        |
        | Pull request / merge
        v
GitHub Actions
        |
        | Terraform checks / plan / approved apply
        v
AWS
        |
        +-- VPC and networking
        |
        +-- EC2 instance
        |      +-- Nginx
        |      +-- Static status/operations page
        |
        +-- Monitoring (if completed)
```

---

# Ground Rules

- Finish the core project before adding optional features.
- Make design decisions deliberately rather than copying an architecture blindly.
- Build and validate prerequisites before resources that depend on them.
- Do not introduce Kubernetes, Ansible, application frameworks, databases, or unrelated tools unless the project later has a clear need for them.
- Keep the webpage simple; do not turn this into an application-development project.
- Understand each component well enough to explain it in an interview.
- Document decisions and problems as they happen.

---

# Day 0 — Design the Small Environment

The project itself is already defined. Day 0 is for deciding **how this specific project will be built**.

Decide and document:

## Network

- CIDR range for the VPC
- Number of subnets needed
- Whether the EC2 instance should be directly internet reachable
- How internet connectivity will work
- Required routes
- What inbound and outbound traffic should be allowed

## Compute

- What the EC2 instance needs in order to serve the status/operations page
- How Nginx and the static page will be installed or started
- How you will verify that the page is working
- How you will access the instance if troubleshooting is required

## Terraform

- How you want to organize the Terraform configuration
- Which values should become variables
- Which outputs will be useful
- How remote state should be implemented

## CI/CD

- What should run on a pull request
- What should run after merge
- Whether `apply` should be automatic or require approval
- How GitHub Actions should authenticate to AWS

## Definition of Done

Write a short checklist for the finished project before implementation begins.

---

# Day 1 — Repository, AWS Access, Terraform Foundation, and State

Set up the foundation needed before creating application infrastructure.

## Target for the day

By the end of Day 1:

- The GitHub repository is ready to use.
- Terraform runs correctly from WSL.
- Terraform can authenticate to the AWS account.
- Terraform can initialize and validate.
- The remote-state approach is established and tested.
- You understand which AWS identity is being used locally.

Do not start building the EC2 workload until this foundation is reliable.

---

# Day 2 — Build the Network for the EC2 Workload

Day 2 has a concrete target: **build the AWS network that the EC2 instance hosting the status/operations page will use.**

Using the design decisions from Day 0, provision the networking required for the single EC2 web host.

This will involve the applicable pieces of:

- VPC
- Subnet(s)
- Internet connectivity
- Routing
- Security boundaries

## Target for the day

By the end of Day 2, Terraform should be able to create the network that Day 3's EC2 instance will attach to.

Before moving on, verify that you can explain:

- Where the EC2 instance will live
- How it will reach the internet, if required
- How traffic will reach the workload, if required
- Which route makes that possible
- Which security rules allow or deny that traffic
- Which Terraform resources depend on each other

Do not provision EC2 just to test around an unfinished network. Finish and understand the network first.

---

# Day 3 — Add the EC2 Status Page Host

Add the single EC2 instance to the network built on Day 2 and make it serve the internal status/operations webpage through Nginx.

The page should remain simple. Its purpose is to prove that the infrastructure works and give you something real to operate and monitor.

## Target for the day

By the end of Day 3:

- Terraform provisions the EC2 instance.
- The instance uses the intended network and security configuration.
- Nginx serves the static status/operations page successfully.
- You can verify that the page is reachable in the way your design intended.
- Re-running `terraform plan` after deployment produces an expected result.

Be able to explain how Terraform connects the compute resource to the networking resources from Day 2.

---

# Day 4 — Build the GitHub Actions Terraform Workflow

Move the Terraform validation and planning workflow into GitHub Actions.

Build it incrementally rather than writing the entire workflow at once.

## Target for the day

GitHub Actions can work with the repository and perform the Terraform checks you decided on during Day 0.

Work through the pieces needed for:

- Terraform formatting checks
- Terraform initialization
- Terraform validation
- Terraform planning
- AWS authentication from GitHub Actions

Understand where every command runs: your WSL machine and the GitHub Actions runner are separate environments.

---

# Day 5 — Complete and Test Infrastructure CI/CD

Complete the infrastructure change workflow you designed.

## Target for the day

A Terraform change can travel through the intended Git workflow and CI/CD process from change to deployment.

Test failures deliberately, including some of the following:

- Bad formatting
- Invalid Terraform configuration
- Authentication failure
- A real infrastructure change
- A commit that produces no infrastructure change

Be able to explain:

- What triggers a plan
- What triggers an apply
- What prevents unintended changes
- How GitHub authenticates to AWS
- Where Terraform state is stored
- What happens when a workflow step fails

---

# Day 6 — Monitoring, or Core Project Cleanup

First assess the core project.

If Terraform + remote state + AWS infrastructure + GitHub Actions are not working reliably, **use Day 6 to finish them**.

If they are working, add the basic monitoring component.

## Monitoring target

Provide enough visibility to answer basic operational questions about the EC2 workload, such as:

- Is the infrastructure healthy?
- Is the instance running normally?
- Can a meaningful failure generate an alert?

Monitoring is secondary to completing the Terraform and CI/CD workflow.

---

# Day 7 — Documentation and Interview Preparation

Do not add major infrastructure features on Day 7.

Turn the working project into something another engineer can understand.

## Document

- Project purpose
- Architecture diagram
- AWS resources and their roles
- Networking design
- Terraform structure
- Remote state
- CI/CD flow
- AWS authentication from CI/CD
- Monitoring, if implemented
- Security considerations
- Cost considerations
- Known limitations
- Problems encountered
- Lessons learned
- What you would change for a production environment

## Interview test

Without reading the README, be able to explain:

1. What the project does.
2. How the AWS network works.
3. How Terraform provisions the environment.
4. Why Terraform state is remote.
5. How GitHub Actions interacts with Terraform.
6. How GitHub authenticates to AWS.
7. What happens when infrastructure code changes.
8. How you verify the workload is healthy.
9. What you intentionally left out and why.

---

# Daily Restart Note

At the end of each work session, update a short note:

```markdown
## Current State

What works:

What does not work:

What I was working on:

Next exact task:

Relevant files:

Important commands:

Questions I still need to answer:
```

Read this before beginning the next session so you do not have to reconstruct the project's state after every break.