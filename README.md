# Terraform Zero to Hero course

## Quick Navigation

- **[Day 1: Getting Started with Terraform](https://github.com/SeshadriRC/terraform-zero-to-hero/tree/main/Day-1)**
- **[Day 2: Advanced Terraform Configuration](https://github.com/SeshadriRC/terraform-zero-to-hero/tree/main/Day-2)**
- **[Day 3: Building Reusable Infrastructure with Modules](https://github.com/SeshadriRC/terraform-zero-to-hero/tree/main/Day-3)**
- **[Day 4: Collaboration and State Management](https://github.com/SeshadriRC/terraform-zero-to-hero/tree/main/Day-4)**
- **[Day 5: Provisioning and Provisioners](https://github.com/SeshadriRC/terraform-zero-to-hero/tree/main/Day-5)**
- **[Day 6: Managing Environments with Workspaces](https://github.com/SeshadriRC/terraform-zero-to-hero/tree/main/Day-6)**
- **[Day 7: Security and Advanced Topics](https://github.com/SeshadriRC/terraform-zero-to-hero/tree/main/Day-7)**
- **[Day 8: Migration to Terraform & Drift Detection](https://github.com/SeshadriRC/terraform-zero-to-hero/tree/main/Day-8)**
- **[My Activities](https://github.com/SeshadriRC/terraform-zero-to-hero/tree/main/My-activities)** — Hands-on practice notes ([EC2 Instance Creation](https://github.com/SeshadriRC/terraform-zero-to-hero/blob/main/My-activities/1.EC2-instance-creation.md))
- **[Terraform Commands Cheat Sheet](https://github.com/SeshadriRC/terraform-zero-to-hero/blob/main/terraform-commands.md)**
- **[Terraform HCL / YAML Examples](https://github.com/SeshadriRC/terraform-zero-to-hero/blob/main/terraform-yamls.md)**

---

## [Day 1: Getting Started with Terraform](https://github.com/SeshadriRC/terraform-zero-to-hero/tree/main/Day-1)

#### [Introduction to Terraform and IaC](https://github.com/SeshadriRC/terraform-zero-to-hero/blob/main/Day-1/01-fundamentals.md)

In this session, we'll introduce you to the fundamental concepts of Terraform and Infrastructure as Code (IaC). Learn why Terraform is crucial for managing infrastructure and how IaC streamlines provisioning.

#### [Installing Terraform on MacOS, Linux and Windows](https://github.com/SeshadriRC/terraform-zero-to-hero/blob/main/Day-1/03-install.md)

Get your hands dirty by installing Terraform on both MacOS, Linux and Windows. We'll guide you through the process with clear instructions and commands.

#### [Setting up Terraform for AWS](https://github.com/SeshadriRC/terraform-zero-to-hero/blob/main/Day-1/04-aws-connection.md)

Dive into AWS integration with Terraform. You'll learn how to set up your AWS credentials and configure the AWS provider within Terraform to start provisioning resources.

#### [Writing Your First Terraform Code](https://github.com/SeshadriRC/terraform-zero-to-hero/blob/main/Day-1/02-getting-started.md)

Start writing actual Terraform code with a simple example. Learn about the basic structure of a Terraform configuration file and how to define resources using the HCL language.

### [Terraform Lifecycle](https://github.com/SeshadriRC/terraform-zero-to-hero/blob/main/Day-1/02-getting-started.md)

Understand the lifecycle of terraform. What is terraform `init`, `plan` and `apply`.

#### [Launching an EC2 Instance](https://github.com/SeshadriRC/terraform-zero-to-hero/tree/main/Day-1/PROJECT-ec2-instance-creation)

Take your skills up a notch by provisioning an EC2 instance on AWS using Terraform. Explore attributes like instance type, AMI, and tags to customize your instance.
- Project files: [`main.tf`](https://github.com/SeshadriRC/terraform-zero-to-hero/blob/main/Day-1/PROJECT-ec2-instance-creation/main.tf) | [`steps.md`](https://github.com/SeshadriRC/terraform-zero-to-hero/blob/main/Day-1/PROJECT-ec2-instance-creation/steps.md)

#### [Terraform State Basics](https://github.com/SeshadriRC/terraform-zero-to-hero/blob/main/Day-1/02-getting-started.md)

Understand the importance of Terraform state files. Learn about desired and current states, and how Terraform manages these states to ensure infrastructure consistency.

## [Day 2: Advanced Terraform Configuration](https://github.com/SeshadriRC/terraform-zero-to-hero/tree/main/Day-2)

#### [Understanding Providers and Resources](https://github.com/SeshadriRC/terraform-zero-to-hero/blob/main/Day-2/01-providers.md)

Deepen your knowledge of providers and resources. Explore the role of different providers for various cloud platforms and understand how resources define infrastructure components.
- Notes: [`01-providers.md`](https://github.com/SeshadriRC/terraform-zero-to-hero/blob/main/Day-2/01-providers.md) | [`02-multiple-providers.md`](https://github.com/SeshadriRC/terraform-zero-to-hero/blob/main/Day-2/02-multiple-providers.md) | [`03-multiple-regions.md`](https://github.com/SeshadriRC/terraform-zero-to-hero/blob/main/Day-2/03-multiple-regions.md) | [`04-required-providers.md`](https://github.com/SeshadriRC/terraform-zero-to-hero/blob/main/Day-2/04-required-providers.md)

#### [Variables and Outputs in Terraform](https://github.com/SeshadriRC/terraform-zero-to-hero/blob/main/Day-2/05-variables.md)

Discover the power of variables for dynamic configurations. Learn how to define, declare, and utilize variables effectively. Explore outputs to retrieve and display essential information.
- Files: [`05-variables.md`](https://github.com/SeshadriRC/terraform-zero-to-hero/blob/main/Day-2/05-variables.md) | [`06-variables-implementation.tf`](https://github.com/SeshadriRC/terraform-zero-to-hero/blob/main/Day-2/06-variables-implementation.tf) | [`07-tfvars.md`](https://github.com/SeshadriRC/terraform-zero-to-hero/blob/main/Day-2/07-tfvars.md)

#### [Conditional Expressions and Functions](https://github.com/SeshadriRC/terraform-zero-to-hero/blob/main/Day-2/08-conditional-expressions.md)

Elevate your configurations with conditional expressions, adding logic to your code. We'll introduce you to Terraform's built-in functions for tasks like string manipulation and calculations.
- Notes: [`08-conditional-expressions.md`](https://github.com/SeshadriRC/terraform-zero-to-hero/blob/main/Day-2/08-conditional-expressions.md) | [`09-builtin-functions.md`](https://github.com/SeshadriRC/terraform-zero-to-hero/blob/main/Day-2/09-builtin-functions.md)

#### [Debugging and Formatting Terraform Files](https://github.com/SeshadriRC/terraform-zero-to-hero/tree/main/Day-2)

Master the art of debugging Terraform configurations. Plus, learn why proper formatting with `terraform fmt` is crucial.
- Mini Project: [`PROJECT-vpc-with-ec2`](https://github.com/SeshadriRC/terraform-zero-to-hero/tree/main/Day-2/PROJECT-vpc-with-ec2)

## [Day 3: Building Reusable Infrastructure with Modules](https://github.com/SeshadriRC/terraform-zero-to-hero/tree/main/Day-3)

- Day 3 files: [`modules.md`](https://github.com/SeshadriRC/terraform-zero-to-hero/blob/main/Day-3/modules.md) | [`main.tf`](https://github.com/SeshadriRC/terraform-zero-to-hero/blob/main/Day-3/main.tf) | [`modules/ec2_instance`](https://github.com/SeshadriRC/terraform-zero-to-hero/tree/main/Day-3/modules/ec2_instance) | [`modules/S3`](https://github.com/SeshadriRC/terraform-zero-to-hero/tree/main/Day-3/modules/S3)

#### [Creating Modular Infrastructure with Terraform Modules](https://github.com/SeshadriRC/terraform-zero-to-hero/blob/main/Day-3/modules.md)

Unlock the potential of reusability with Terraform modules. Understand how modules enable you to create shareable and organized infrastructure components.

#### [Local Values and Data Sources](https://github.com/SeshadriRC/terraform-zero-to-hero/blob/main/Day-3/modules.md)

Simplify complex expressions using local values. Dive into data sources and learn how to fetch data from existing resources or external systems, enhancing your configurations' flexibility.

#### [Using Variables and Inputs with Modules](https://github.com/SeshadriRC/terraform-zero-to-hero/tree/main/Day-3/modules)

Explore the versatility of using variables within modules to customize their behavior. Learn how inputs work within modules and the benefits they offer.

#### [Leveraging Outputs from Modules](https://github.com/SeshadriRC/terraform-zero-to-hero/tree/main/Day-3/modules)

Utilize module outputs to access critical information or propagate data to your root configuration. Learn how to make your modules more informative and useful.

#### [Exploring Terraform Registry for Modules](https://github.com/SeshadriRC/terraform-zero-to-hero/blob/main/Day-3/modules.md)

Embark on a journey through the Terraform Registry. Discover pre-built, community-contributed modules and learn how to incorporate them into your own configurations.

## [Day 4: Collaboration and State Management](https://github.com/SeshadriRC/terraform-zero-to-hero/tree/main/Day-4)

- Day 4 files: [`statefile_scenarios.md`](https://github.com/SeshadriRC/terraform-zero-to-hero/blob/main/Day-4/statefile_scenarios.md) | [`backend.tf`](https://github.com/SeshadriRC/terraform-zero-to-hero/blob/main/Day-4/backend.tf) | [`main.tf`](https://github.com/SeshadriRC/terraform-zero-to-hero/blob/main/Day-4/main.tf)

#### [Collaborating with Git and Version Control](https://github.com/SeshadriRC/terraform-zero-to-hero/tree/main/Day-4)

Collaborate effectively using Git and version control. Grasp fundamental Git commands such as cloning, pulling, and pushing repositories to enhance teamwork.

#### [Handling Sensitive Data and .gitignore](https://github.com/SeshadriRC/terraform-zero-to-hero/blob/main/Day-4/statefile_scenarios.md)

Tackle security challenges associated with sensitive data in version control. Explore the importance of `.gitignore` to exclude sensitive files from being committed.

#### [Introduction to Terraform Backends](https://github.com/SeshadriRC/terraform-zero-to-hero/blob/main/Day-4/statefile_scenarios.md)

Uncover the role of Terraform backends in remote state storage. Learn why they're essential for maintaining infrastructure state and configurations.

#### [Implementing S3 Backend for State Storage](https://github.com/SeshadriRC/terraform-zero-to-hero/blob/main/Day-4/backend.tf)

Get hands-on experience configuring an S3 bucket as a backend for remote state storage. Understand how this setup improves collaboration and state management.

#### [State Locking with DynamoDB](https://github.com/SeshadriRC/terraform-zero-to-hero/blob/main/Day-4/backend.tf)

Dive into state locking and the prevention of concurrent updates. Implement state locking using DynamoDB as a backend mechanism, ensuring state consistency.

## [Day 5: Provisioning and Provisioners](https://github.com/SeshadriRC/terraform-zero-to-hero/tree/main/Day-5)

- Day 5 files: [`provisioners.md`](https://github.com/SeshadriRC/terraform-zero-to-hero/blob/main/Day-5/provisioners.md) | [`main.tf`](https://github.com/SeshadriRC/terraform-zero-to-hero/blob/main/Day-5/main.tf) | [`app.py`](https://github.com/SeshadriRC/terraform-zero-to-hero/blob/main/Day-5/app.py)

#### [Understanding Provisioners in Terraform](https://github.com/SeshadriRC/terraform-zero-to-hero/blob/main/Day-5/provisioners.md)

Learn about provisioners, mechanisms for executing actions on resources during creation and destruction. Understand how they facilitate customization.

#### [Remote-exec and Local-exec Provisioners](https://github.com/SeshadriRC/terraform-zero-to-hero/blob/main/Day-5/main.tf)

Differentiate between remote-exec and local-exec provisioners. Explore how remote-exec provisions actions on remote servers, while local-exec performs tasks locally.

#### [Applying Provisioners at Creation and Destruction](https://github.com/SeshadriRC/terraform-zero-to-hero/blob/main/Day-5/provisioners.md)

Discover when to use provisioners during resource creation or destruction. Configure provisioners within resource blocks to execute specific actions.

#### [Failure Handling for Provisioners](https://github.com/SeshadriRC/terraform-zero-to-hero/blob/main/Day-5/provisioners.md)

Gain insights into handling provisioner failures. Learn about retry mechanisms, timeouts, and the `on_failure` attribute to control provisioner behavior on failure.

## [Day 6: Managing Environments with Workspaces](https://github.com/SeshadriRC/terraform-zero-to-hero/tree/main/Day-6)

- Day 6 files: [`terraform-workspace.md`](https://github.com/SeshadriRC/terraform-zero-to-hero/blob/main/Day-6/terraform-workspace.md) | [`main.tf`](https://github.com/SeshadriRC/terraform-zero-to-hero/blob/main/Day-6/main.tf) | [`terraform.tfvars`](https://github.com/SeshadriRC/terraform-zero-to-hero/blob/main/Day-6/terraform.tfvars) | [`modules/ec2_instance`](https://github.com/SeshadriRC/terraform-zero-to-hero/tree/main/Day-6/modules/ec2_instance)

#### [Introduction to Terraform Workspaces](https://github.com/SeshadriRC/terraform-zero-to-hero/blob/main/Day-6/terraform-workspace.md)

Understand the concept of workspaces and their role in managing different environments. Learn how workspaces aid in isolating configurations.

#### [Creating and Switching Between Workspaces](https://github.com/SeshadriRC/terraform-zero-to-hero/blob/main/Day-6/terraform-workspace.md)

Learn how to create new workspaces and switch between them using `terraform workspace` commands. Understand their significance in environment management.

#### [Using Workspaces for Environment Management](https://github.com/SeshadriRC/terraform-zero-to-hero/blob/main/Day-6/main.tf)

Learn deeper into how workspaces streamline environment management. Comprehend their benefits in maintaining separate state files for various settings.

## [Day 7: Security and Advanced Topics](https://github.com/SeshadriRC/terraform-zero-to-hero/tree/main/Day-7)

- Day 7 files: [`01-secure-terraform.md`](https://github.com/SeshadriRC/terraform-zero-to-hero/blob/main/Day-7/01-secure-terraform.md) | [`02-vault-integration.md`](https://github.com/SeshadriRC/terraform-zero-to-hero/blob/main/Day-7/02-vault-integration.md) | [`main.tf`](https://github.com/SeshadriRC/terraform-zero-to-hero/blob/main/Day-7/main.tf)

#### [HashiCorp Vault Overview](https://github.com/SeshadriRC/terraform-zero-to-hero/blob/main/Day-7/01-secure-terraform.md)

Gain an overview of HashiCorp Vault, a powerful tool for secret management and data protection. Understand its significance in maintaining secure configurations.

#### [Integrating Terraform with Vault for Secrets](https://github.com/SeshadriRC/terraform-zero-to-hero/blob/main/Day-7/02-vault-integration.md)

Learn how to integrate Terraform with Vault to manage sensitive data securely. Discover how Vault can be used to store and distribute secrets within configurations.

## [Day 8: Migration to Terraform & Drift Detection](https://github.com/SeshadriRC/terraform-zero-to-hero/tree/main/Day-8)

- Day 8 files: [`README.md`](https://github.com/SeshadriRC/terraform-zero-to-hero/blob/main/Day-8/README.md) | [`Scenarios.md`](https://github.com/SeshadriRC/terraform-zero-to-hero/blob/main/Day-8/Scenarios.md)

#### [Terraform Import & Drift Detection Scenarios](https://github.com/SeshadriRC/terraform-zero-to-hero/blob/main/Day-8/Scenarios.md)

Practice migrating existing cloud resources into Terraform state using `terraform import` and handling configuration drift.
