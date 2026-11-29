# LinkForge

A Go-based URL shortening service built around AWS serverless components. LinkForge provides short-link creation, redirection, usage statistics, and event notifications, with a modular design based on Ports and Adapters (Hexagonal Architecture).

> **Project note:** Update this README to match the features and deployment options that are actually implemented in your repository. In particular, verify the Redis, CloudFront, Slack, analytics, and CI/CD sections before presenting them as completed features.

[![Go](https://img.shields.io/badge/Go-1.21+-00ADD8?logo=go)](https://go.dev/)
[![AWS](https://img.shields.io/badge/AWS-Serverless-FF9900?logo=amazon-aws)](https://aws.amazon.com/)
[![Architecture](https://img.shields.io/badge/Architecture-Ports%20%26%20Adapters-blue)](https://alistair.cockburn.us/hexagonal-architecture/)

## Overview

LinkForge turns long URLs into compact links and redirects visitors to their original destinations. The application is organized so that its core URL-shortening logic is separated from infrastructure concerns such as storage, caching, and HTTP handling.

The repository also includes infrastructure and automation files for building, testing, and deploying the service to AWS.

## Features

- **Create short links** from submitted destination URLs.
- **Redirect visitors** from a short code to its stored destination.
- **Collect link statistics** such as click counts and usage information.
- **Manage links** through API operations, including deletion.
- **Cache frequently requested links** when the cache layer is enabled.
- **Send event notifications** through the configured Slack integration.
- **Validate incoming URLs** and handle invalid requests.
- **Deploy serverless components** using AWS SAM and CloudFormation.

The exact set of available features depends on the configuration used for a deployment.

## Technology

| Area | Tools | Role |
|---|---|---|
| Application | Go 1.21+ | API and business logic |
| Compute | AWS Lambda | Runs application functions |
| API | Amazon API Gateway | Exposes HTTP endpoints |
| Persistence | Amazon DynamoDB | Stores link data and related records |
| Cache | Redis / Amazon ElastiCache | Speeds up repeated lookups when enabled |
| Delivery | Amazon CloudFront | Edge delivery and caching, where configured |
| Messaging | Amazon SQS | Queues asynchronous work |
| Infrastructure | AWS SAM, CloudFormation | Defines and deploys cloud resources |
| Automation | GitHub Actions | Runs repository CI/CD workflows |

## Architecture

The application follows the Ports and Adapters approach. Business rules live in the core layer, while adapters connect that core to AWS services and external interfaces.

![System architecture](./assets/system_design.png)

### Request path

1. A client sends a request through API Gateway.
2. The relevant Lambda handler receives and validates the request.
3. The service layer applies the URL-shortening or link-management rules.
4. Repository and cache adapters communicate with DynamoDB and Redis.
5. Asynchronous tasks, such as analytics or notifications, can be passed to SQS.

![Class diagram](./assets/class_diagram.png)

### Why use this structure?

- The core logic can be tested without connecting to AWS.
- Infrastructure implementations can be changed behind interfaces.
- Handlers, storage, and business rules have separate responsibilities.
- Individual Lambda functions can scale independently.

## Repository layout

```text
linkforge/
├── internal/
│   ├── adapters/
│   │   ├── cache/          # Cache implementation
│   │   ├── repository/     # Persistence adapter
│   │   ├── handlers/       # HTTP handlers
│   │   └── functions/      # Lambda entry points
│   │       ├── delete/
│   │       ├── generate/
│   │       ├── notification/
│   │       ├── redirect/
│   │       └── stats/
│   ├── core/
│   │   ├── domain/         # Domain models
│   │   ├── ports/          # Interfaces used by the core
│   │   └── services/       # Application logic
│   ├── config/             # Application configuration
│   └── tests/
│       ├── benchmark/
│       ├── unit/
│       └── mock/
├── .github/
│   └── workflows/
│       └── deploy.yml
├── assets/
│   ├── system_design.png
│   ├── class_diagram.png
│   └── hexagonal.png
├── template.yaml
├── samconfig.toml
├── Makefile
├── .env.example
├── IMPROVEMENTS.md
├── MIGRATION_GUIDE.md
└── README.md
```

## Requirements

Before building or deploying, install:

- Go 1.21 or later
- AWS CLI
- AWS SAM CLI
- AWS credentials and permissions for the resources you intend to deploy

Some commands may also require the environment variables documented in `.env.example`.

## Getting started

Clone your repository and enter its directory:

```bash
git clone https://github.com/<your-github-username>/linkforge.git
cd linkforge
```

Build the application and run the unit tests:

```bash
make build
make unit-test
```

Check the Makefile for the complete list of available targets and any required environment configuration.

## Deployment

The project uses AWS SAM to package and deploy the serverless resources defined in `template.yaml`.

```bash
make build
make deploy
```

Review the SAM configuration and parameter values before deploying to an AWS account. Resource availability, permissions, and costs depend on the selected configuration and AWS region.

### Cache configuration

For a development deployment without ElastiCache, the repository documents this option:

```bash
make build
sam deploy --parameter-overrides EnableElastiCache=false
```

For a deployment with ElastiCache enabled, configure the cache parameters for your environment:

```bash
make build
sam deploy --parameter-overrides \
  EnableElastiCache=true \
  ElastiCacheNodeType=cache.t3.micro \
  Environment=prod
```

Choose instance sizes and environment values based on your workload rather than copying the sample production values unchanged.

## Continuous integration and delivery

The repository includes a GitHub Actions workflow at `.github/workflows/deploy.yml`. Review that workflow to see which checks and deployment steps are active for your branch.

If the workflow uses AWS or Slack credentials, add the corresponding values as GitHub Actions secrets. Common secret names in this project include:

- `AWS_ACCESS_KEY_ID`
- `AWS_SECRET_ACCESS_KEY`
- `SLACK_TOKEN` (if Slack notifications are enabled)
- `SLACK_CHANNEL_ID` (if Slack notifications are enabled)

Use an appropriately scoped AWS identity and avoid committing credentials to the repository.

## Tests and maintenance

Run the available checks with the Makefile:

```bash
make unit-test
make benchmark-test
```

Remove local build artifacts with:

```bash
make clean
```

To remove a deployed CloudFormation stack, use:

```bash
make delete
```

**Caution:** Check the target AWS account, region, and stack name before running the delete command. It can remove deployed resources.

## Cost considerations

AWS charges vary with region, request volume, data transfer, storage, and the resources enabled in the deployment. Lambda and other serverless services can be economical for variable workloads, but always estimate costs using the AWS Pricing Calculator and include any continuously running resources, such as an ElastiCache node.

Caching may reduce repeated database reads, although the actual savings depend on the request pattern and cache hit rate.

## Design pattern

![Hexagonal architecture](./assets/hexagonal.png)

In this codebase, the core layer contains domain concepts, interfaces, and application services. Adapters implement those interfaces for external systems such as HTTP, DynamoDB, and Redis.

A typical dependency flow looks like this:

```text
Incoming request
      |
      v
HTTP / Lambda adapter
      |
      v
Application service
      |
      v
Core port (interface)
      |
      v
Infrastructure adapter
      |
      v
DynamoDB / Redis / external service
```

This keeps infrastructure details outside the central business rules and makes the core easier to exercise in isolation.

## Possible next steps

- Add authentication and per-client rate limits.
- Define retention and privacy rules for analytics data.
- Add integration tests against local or test AWS resources.
- Review observability dashboards, alarms, and tracing.
- Document API request and response examples.
- Add load tests for redirect traffic and cache behavior.

## License

Add the license that applies to this repository. If this project is based on or adapted from another repository, retain the applicable attribution and license notices.
