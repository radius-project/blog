---
date: "2026-12-15T07:00:00-08:00"
title: "Radius Year in Review: 2026"
linkTitle: "Year in Review 2026"
author: "Radius Maintainers"
type: blog
---

As 2026 wraps up, we want to pause and look back on the year we spent building [Radius](https://radapp.io/) together. It was a year of big changes: Radius became fully extensible, a shared catalog of Resource Types and Recipes grew around it, and Radius Canvas brought your application into the GitHub Copilot app. You helped make it happen, with more than 2,200 pull requests merged and more than 2,300 issues opened across the public Radius repositories.

{{< image src="images/thank-you.png" alt="Avatars of people who merged pull requests to Radius in 2026, under the heading Thank you, Radius community" width="90%" >}}

To everyone who wrote code, reviewed a pull request, filed an issue, improved the docs, answered a question on Discord, or simply tried Radius and told us what you thought: thank you. Radius is better because of you, and we can't wait to keep building with you in 2027.

Here is a recap of the major milestones from 2026.

## Radius is now fully extensible

When Radius started, it shipped with a fixed list of resources, and Radius decided how each one was deployed. That works until your organization needs something that isn't on the list, or needs a database deployed according to its own standards.

In 2026, that changed. Radius is now fully extensible: your organization decides what an Application can be made of, and how each piece gets built. Every resource, even the Container that runs your code, is now a Resource Type that you can use as is, customize, or define yourself.

Here is what that means day to day:

- **For developers.** You ask for a Container, a PostgreSQL database, or a Secret, and connect them. You don't need to know which cloud service sits behind each one.
- **For platform teams.** A Recipe, written in the Bicep or Terraform you already use, decides how each Resource Type turns into real infrastructure, with your security, networking, and cost rules built in. You can even use an existing module as a Recipe.
- **Multi-cloud and multi-compute.** Swap the Recipe pack on an Environment, and the same Application definition moves across clouds and compute platforms without changes. Run it on Kubernetes, on Azure Kubernetes Service or Azure Container Instances, or on Amazon EKS, all from one definition.

This model arrived as a preview in the spring and became the default in October. Today, a new Environment works out of the box with a built-in Kubernetes [Recipe pack](https://docs.radapp.io/latest/concepts/recipe-packs/). If your Applications use the older `Applications.*` resources, the new `Radius.*` Resource Types are their replacement. Start with the [Resource Types overview](https://docs.radapp.io/latest/concepts/resource-types/) to see how the new model works, and ask on the [Radius Discord server](https://aka.ms/radius/discord) if you need help moving your Applications over.

## The Resource Types catalog

The [resource-types-contrib](https://github.com/radius-project/resource-types-contrib) repository is a shared catalog of ready-to-use Resource Types, along with Recipes that deploy them to Kubernetes, Azure, and AWS. Instead of defining every type from scratch, you can start from the catalog and customize it for your platform. Radius maintainers and community members added 14 new Resource Types in 2026, bringing the catalog to 20. Here is what you can pick up and use today:

- **Compute:** Containers, container images, persistent volumes, and Routes
- **Data:** MongoDB, MySQL, PostgreSQL, SQL Server, Redis, and Neo4j
- **Messaging:** Kafka and RabbitMQ
- **Storage and security:** object storage and Secrets
- **Dapr:** state stores, pub/sub brokers, secret stores, and configuration stores in the new `Radius.Dapr` namespace
- **AI:** models and search, with Recipes for Azure OpenAI and Azure AI Search on Azure, and Amazon Bedrock and Amazon OpenSearch on AWS

Most include Kubernetes Recipes in Bicep and Terraform, so you can try them on any cluster. Cloud Recipes cover Azure Container Instances, Azure Files, Azure Database for PostgreSQL, and Azure Key Vault on Azure, plus Amazon EKS and AWS-backed databases, caches, messaging, and object storage on AWS.

Four ready-made **Recipe packs**, for Kubernetes, Azure Kubernetes Service, Azure Container Instances, and Amazon EKS, bundle these Recipes for each platform and have published versioned releases starting in August.

Need something that isn't there yet? [Contribute your own Resource Type or Recipe](https://github.com/radius-project/resource-types-contrib/blob/main/docs/contributing/contributing-resource-types-recipes.md) to the catalog, or pick one up from the [good first issues](https://aka.ms/radius-first-issues).

## Radius Canvas in the GitHub Copilot app

As AI helps write more of the code, understanding how an application fits together matters as much as writing it. In September, we [introduced Radius Canvas](https://techcommunity.microsoft.com/blog/azuredevcommunityblog/introducing-radius-canvas-visualize-review-and-deploy-applications-in-the-github/4549760), which brings Radius into the [GitHub Copilot app](https://docs.github.com/en/copilot/concepts/copilot-surfaces/github-copilot-app). Install the `radius` plugin, open a repository, and ask Copilot to model your application. Copilot reads your code, writes an application definition, and Canvas draws it as a graph of your services, the resources they depend on, and the connections between them.

{{< image src="images/canvas-graph.png" alt="Radius Canvas showing the Application graph, with the services in an application and the connections between them" width="90%" >}}

From there, Canvas follows your Application through its whole lifecycle:

- **Application graph.** Explore the graph, select any service, and jump straight to its source code or its definition. It is a quick way to get to know an unfamiliar repository.
- **Graph diff for pull requests.** The graph diff shows exactly which services and resources a pull request adds or changes, so you can review AI-generated changes at the level of the architecture, not just the lines of code.
- **Environment setup.** Create and verify a cloud Environment on Azure from Canvas (AWS coming soon), without switching tools.
- **Deployment.** Canvas provisions the infrastructure and deploys the Application through a generated GitHub Actions workflow, and shows live progress as each resource comes up.

The `radius` plugin shipped 13 releases between September and December. Each one smoothed a rough edge, from clearer error messages to deploying and checking on your Application straight from chat. To see Canvas in action, follow the application graph blog series, starting with [Day One in an Unknown Repo](https://blog.radapp.io/posts/2026/09/30/day-one-in-an-unknown-repo/) and [Day Two: Reviewing AI-Generated Changes](https://blog.radapp.io/posts/2026/10/19/day-two-reviewing-ai-generated-changes/). Canvas is in preview, so try the [how-to guide](https://docs.radapp.io/integrations/github-copilot-app/canvas-extension/) and [tell us what you think](https://github.com/radius-project/ai-extensions/issues/new/choose).

## Other highlights

Beyond Resource Types, these features and fixes made Radius easier to run day to day:

- **Sensitive data management.** Mark a Resource Type property as sensitive, and Radius [encrypts it](https://docs.radapp.io/latest/extensibility/resource-types/#step-4-handle-sensitive-properties) for you. Connected resources can also share [Secrets](https://docs.radapp.io/latest/reference/resources/radius.security/2025-08-01-preview/secrets/) with each other.
- **Existing modules as Recipes.** Use an Azure Verified Module or a Terraform Registry module [directly as a Recipe](https://docs.radapp.io/latest/management/existing-recipes/), with no wrapper to maintain.
- **Terraform state storage.** [Store Recipe state](https://docs.radapp.io/latest/management/terraform-state/) in your own Amazon S3 bucket or Azure Blob Storage container.
- **Simplified Gateway configuration for Routes.** Radius now [automatically configures a shared Gateway](https://docs.radapp.io/latest/integrations/routes/) to expose applications, using either the default Contour installation or your own ingress controller.
- **Expanded AWS resource support.** Radius can deploy AWS resources that have no CloudFormation type, and redeploys update the existing resource instead of creating a new one.
- **Deployment reliability.** Automatic retries help deployments recover from transient failures.

## Community stories

Some of the best moments of the year came from you sharing how you use Radius:

- [Filipe Revez](https://github.com/filipevrevez) of Millennium bcp showed [how he built a Radius plugin for Headlamp](https://blog.radapp.io/posts/2026/03/19/how-i-built-a-radius-plugin-for-headlamp/), so his teams can browse Radius Applications alongside their Kubernetes workloads.
- At KubeCon + CloudNativeCon Europe, Nuno Guedes of Millennium bcp joined Will Tsai to present [Leveling up with Radius: Custom Resources and Headlamp Integration](https://youtu.be/MTFkMRngf3M) ([session details](https://sched.co/2CVzX)).
- Microsoft MVP Dan Rios wrote a [hands-on walkthrough of Radius](https://rios.engineer/project-radius/) from install to first deployment.
- [@willvelida](https://github.com/willvelida) built [step-challenge](https://github.com/willvelida/step-challenge), a sample that brings Dapr, Radius, and Drasi together in one application.

In March, Radius was at KubeCon + CloudNativeCon Europe with a kiosk in the CNCF Project Pavilion and a Microsoft Booth Theater session. In November, the team headed to KubeCon + CloudNativeCon North America in Salt Lake City for two more Booth Theater sessions and another Pavilion kiosk. Thank you to everyone who stopped by to chat.

## What's next

The team is already hard at work on what comes next. Here are a few of the big items in progress:

- **Role-based access control.** Today, access to Radius depends on access to the Kubernetes cluster. Built-in RBAC will add role-based access to Resource Groups, with ready-made roles and a dry-run mode that shows what would be blocked before you turn enforcement on. Follow along in [roadmap#27](https://github.com/radius-project/roadmap/issues/27).
- **GitOps with Argo CD.** Commit your Radius Application to Git and let Argo CD deploy it and keep it in sync, across its full lifecycle. Follow along in [roadmap#46](https://github.com/radius-project/roadmap/issues/46).
- **Azure Container Apps.** A new Recipe pack will let you run the same Application on Azure Container Apps, alongside Kubernetes and Azure Container Instances. Follow along in [roadmap#53](https://github.com/radius-project/roadmap/issues/53).
- **AWS in Radius Canvas.** Set up an AWS Environment and deploy to Amazon EKS right from the GitHub Copilot app. Follow along in [ai-extensions#1103](https://github.com/radius-project/ai-extensions/issues/1103).

Want a say in what we build? Vote and comment on the [Radius roadmap](https://aka.ms/radius-roadmap).

## Get involved

Whether you are a developer looking to simplify cloud deployments or a platform engineer building golden paths for your team, we would love to have you join the Radius community:

- **Get started:** Follow the [Radius Tutorial](https://docs.radapp.io/tutorials/) to deploy your first app in minutes
- **Shape the future:** Check out the [Radius roadmap](https://aka.ms/radius-roadmap) and vote on features that matter to you
- **Join the conversation:** Ask questions and share ideas on the [Radius Discord server](https://aka.ms/radius/discord)
- **Stuck on something:** Raise an issue in the [Radius repository](https://github.com/radius-project/radius/issues/new/choose)
