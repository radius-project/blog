---
date: "2026-11-01T07:00:00-07:00"
title: "Radius Community Update: November 2026"
linkTitle: "Community Update November 2026"
author: "Radius Maintainers"
type: blog
---

Welcome to the November 2026 Radius community update! [Radius](https://radapp.io/) is an open-source cloud-native application platform that helps developers define, deploy, and manage applications across any cloud or on-premises environment. It acts as an abstraction layer between your application and your infrastructure, letting you focus on building your app while platform teams keep control over how resources are provisioned.

November brings Radius plugin releases and community highlights from KubeCon and Ignite, alongside Dapr Resource Types and PostgreSQL TLS improvements in the contrib catalog. Read on for what shipped and what is coming next.

## Releases

There is no new core Radius release in November; [v0.62.0](https://github.com/radius-project/radius/releases/tag/v0.62.0), released October 27, remains the latest stable version at month-end. The Radius GitHub Copilot app plugin releases below are available separately.

## Recipes and Resource Types

The following updates are available in the `main` branch of [resource-types-contrib](https://github.com/radius-project/resource-types-contrib). You can register Resource Types from their YAML definitions and configure compatible Recipes in your Environment using the [Resource Types and Recipe packs guide](https://github.com/radius-project/resource-types-contrib/blob/main/docs/using-resource-types.md). Check each Recipe's requirements against your Radius version.

- **Model Dapr components with Recipes.** The `Radius.Dapr` catalog adds [state stores](https://github.com/radius-project/resource-types-contrib/blob/main/Dapr/stateStores/README.md), [pub/sub brokers](https://github.com/radius-project/resource-types-contrib/blob/main/Dapr/pubSubBrokers/README.md), [secret stores](https://github.com/radius-project/resource-types-contrib/blob/main/Dapr/secretStores/README.md), and [configuration stores](https://github.com/radius-project/resource-types-contrib/blob/main/Dapr/configurationStores/README.md), with Bicep and Terraform Kubernetes Recipes. Default mode supplies Redis-backed components where appropriate; setting `componentType` lets you configure an existing service. Optional `scopes` restrict which Dapr Application IDs can load a component; a connection alone does not restrict access. In a future release, the `Radius.Dapr` Resource Types will be added as built-in default types in Radius.

- **Enforce PostgreSQL transport policy.** Both [Kubernetes PostgreSQL Recipes](https://github.com/radius-project/resource-types-contrib/blob/main/Data/postgreSqlDatabases/README.md#kubernetes-tls) reject plaintext when TLS policy is omitted or `required`; `optional` permits authenticated plaintext. Generated development certificates are not automatically trusted. Existing plaintext clients must adopt TLS, and the ephemeral database storage requires backup and restore planning before updates or Pod replacement.

## Radius plugin for the GitHub Copilot app

The [Radius plugin for the GitHub Copilot app](https://docs.radapp.io/edge/integrations/github-copilot-app/canvas-extension/) has three November releases:

- [radius@0.5.0, November 10](https://github.com/radius-project/ai-extensions/releases/tag/radius%400.5.0), adds agent-callable Environment setup, status, and controls without requiring Canvas. Setup does not deploy your Application. The release also offers reviewed issue drafts after terminal failures and requests approval before plugin updates.
- [radius@0.6.0, November 18](https://github.com/radius-project/ai-extensions/releases/tag/radius%400.6.0), adds deployment and monitoring without Canvas, plus recovery tied to an exact workflow run. Deployment observation handles and repair attempt IDs remain separate.
- [radius@0.6.1, November 23](https://github.com/radius-project/ai-extensions/releases/tag/radius%400.6.1), fixes model-generation handoffs and pins pull request graph comparisons to commits pushed to GitHub. Local changes are not included until committed and pushed.

## Upcoming features

The following changes have merged to `main` and will be released in **Radius v0.63**.

- **AWS Environments in Radius Canvas.** Work is underway to configure and verify AWS Environments for deploying Applications to EKS through the Radius plugin. This capability is not yet generally available.

- **Give EKS Containers their own identity.** The [AWS EKS Containers Recipe](https://github.com/radius-project/resource-types-contrib/blob/main/recipe-packs/aws-eks/README.md#aws-credentials-for-containers) gives each `Radius.Compute/containers` resource an IAM role and EKS Pod Identity association. Pods receive short-lived credentials without stored access keys. The Recipe requires a permissions boundary and the Pod Identity Agent or EKS Auto Mode.

- **AWS Bicep Types.** [radius-project/radius#13801](https://github.com/radius-project/radius/pull/13801) adds types for S3 Requester Pays, Multi-Region Access Point routes, and S3 Tables replication configuration. Deletion resets Requester Pays to `BucketOwner`, restores active routes, or removes replication configuration while retaining replicas.

- **GitOps manifest generation.** The updated [`rad bicep generate-kubernetes-manifest` command](https://docs.radapp.io/edge/reference/cli/rad_bicep_generate-kubernetes-manifest/) supports standard-output YAML, custom names, source revisions, and `.bicepparam` files. Omitting empty parameter maps avoids a source of Argo CD out-of-sync reports.

- **ServiceAccount tokens for internal authentication.** [radius-project/radius#13728](https://github.com/radius-project/radius/pull/13728) replaces internal client-certificate authentication with audience-specific Kubernetes ServiceAccount tokens. Clients still verify server certificates; `off`, `dryRun`, and `enforce` retain distinct authorization behavior.

- **Safer Bicep downloads.** [radius-project/radius#13774](https://github.com/radius-project/radius/pull/13774) rejects unsuccessful HTTP responses and stages downloads before replacing the installed binary. Failed transfers preserve a working installation.

- **Backstage plugin installation.** The [edge integration guide](https://docs.radapp.io/edge/integrations/backstage/) documents plugin bundles, checksum verification, frontend registration, and Kubernetes access.

## Radius at KubeCon

Radius joined the cloud-native community in Salt Lake City through Microsoft booth sessions and the CNCF Project Pavilion. The sessions showed how Radius gives AI agents a shared understanding of an Application and lets you deploy the same Application across local Kubernetes, Azure Kubernetes Service (AKS), and Azure Container Instances (ACI). Both highlight the separation between Application requirements and platform-owned infrastructure choices.

Radius' approach to Application portability and infrastructure abstraction resonated with developers and platform engineers in conversations at KubeCon: developers can describe what their Applications need while platform teams retain control over how resources are provisioned. A recurring theme was that faster, AI-assisted development does not remove infrastructure complexity, reinforcing the need for a shared Application model between developers and platform teams.

## Radius at Microsoft Ignite

At Ignite, [Build once, deploy across AKS and ACI with Radius](https://ignite.microsoft.com/en-US/sessions/1787856708334001EYdE-1791588108308001CBL5) demonstrated portability with one Application definition and no Application-code changes. Try the [local, AKS, and ACI voting-app sample](https://github.com/radius-project/samples/tree/edge/samples/local-aks-aci) to explore how platform configuration changes while the Application definition stays the same.

Radius also featured in [Build portable applications with Adaptive Apps](https://www.youtube.com/watch?v=El-j55WMssI). The recorded session explores how Azure Arc, Radius, and Kubernetes separate Application intent from platform implementation across cloud, on-premises, and edge environments.

## Community

**New contributors.** Welcome [@NopeCharon](https://github.com/NopeCharon), whose first merged contributions across the organization include documentation search improvements and guidance explaining what Kubernetes uninstallation retains or removes.

**Community feedback.** Thanks to [@Andy-Wall](https://github.com/Andy-Wall) for helping improve Radius Canvas in the GitHub Copilot app! Andy reported an issue that prevented Canvas from refreshing the Application model. The issue is fixed in version 0.6.1 of the `radius` plugin.

To try Radius Canvas and visualize your Application's workloads, backing services, and connections, install the `radius` plugin from **Customize > Plugins**, restart your session, open a repository with a Dockerfile, and ask Copilot to "Show the application graph." Follow the [Radius Canvas guide](https://docs.radapp.io/edge/integrations/github-copilot-app/canvas-extension/) to model, review, and deploy your Application.

## Get involved

Whether you are a developer looking to simplify cloud deployments or a platform engineer building golden paths for your team, we would love to have you join the Radius community:

- **Get started:** Follow the [Radius Tutorial](https://docs.radapp.io/tutorials/)
- **Shape the future:** Check out the [Radius roadmap](https://aka.ms/radius-roadmap) and vote on features that matter to you
- **Join the conversation:** Ask questions and share ideas on the [Radius Discord server](https://aka.ms/radius/discord)
- **Stuck on something:** Raise an issue in the [Radius repository](https://github.com/radius-project/radius/issues/new/choose)
- **Watch demos:** Subscribe to the [Radius YouTube channel](https://www.youtube.com/@radapp_io)
