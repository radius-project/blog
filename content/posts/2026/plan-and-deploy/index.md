---
date: "2026-12-17T07:00:00-08:00"
title: "Day Three: From Pull Request to the Cloud"
linkTitle: "Day Three: From Pull Request to the Cloud"
author: "[Nithya Subramanian](https://github.com/nithyatsu)"
type: blog
---

In the [first post of this series](https://blog.radapp.io/posts/2026/09/30/day-one-in-an-unknown-repo/),
we got to know [Online Boutique](https://github.com/GoogleCloudPlatform/microservices-demo)
through its application graph. In the
[second post](https://blog.radapp.io/posts/2026/10/19/day-two-reviewing-ai-generated-changes/),
we asked Copilot to add an order history page and used the graph diff to review the
change before merging it.

The change is merged. Now it needs to run somewhere other than a laptop.

Deploying a change like this one raises its own questions. Where will it run? What will
be created in the cloud for the new PostgreSQL database? How do you know the deployment
did what you expected? In this post, we take the application from the merged pull
request to a running deployment on Azure, using the same application model we have
been working with all along.

## About this series

This post is the third in a series about [Radius Canvas for the GitHub Copilot app](https://docs.radapp.io/latest/integrations/github-copilot-app/). Radius Canvas gives you an application graph: a picture of your application's workloads, the resources they depend on, and the connections between them, drawn from an application model that lives in your repository.

Each post in the series follows a developer through one stage of working with an application: getting to know it, reviewing changes to it, and taking it all the way to the cloud. This post covers the last stage: **planning and deploying the application** and seeing what is actually running once the deployment is done.

## One model, from graph to deployment

The application model in `.radius/app.bicep` is the same file we explored on day one and
reviewed on day two. It now describes eleven services, the Redis cache, the new
PostgreSQL database and its credentials secret, and the route into the frontend.

That same model is what Radius plans and deploys. There is no separate deployment
manifest to keep in step with the graph: if the graph shows a connection, the
deployment creates it.

{{< image src="images/modeled-graph.png" alt="The Modeled view of Online Boutique, including orderhistoryservice and postgres" width="100%" >}}

## Setting up an environment

An environment tells Radius where the application runs. For this post, that is an
Azure Kubernetes Service (AKS) cluster in an Azure subscription.

From the **Modeled** view, select **Create Environment**. Radius Canvas walks you
through three things:

- **Cloud credentials.** A credential profile holds your Azure tenant and subscription,
  and Radius verifies that it can use them.
- **Connecting GitHub to the cloud.** Radius creates a Microsoft Entra app registration
  and sets up OIDC trust between it and GitHub Actions. Deployments then sign in to
  Azure with short-lived tokens, so no long-lived secrets are stored in the repository.
- **Infrastructure.** You pick the resource group, the AKS cluster, and the Kubernetes
  namespace for the application.

{{< image src="images/environment-creation.png" alt="Radius Canvas showing the demo environment configured and its credentials verified" width="100%" >}}

Radius also adds the GitHub Actions workflows that deploy the application to the
repository. They are ordinary files in `.github/workflows`, so you can read them, review
changes to them, and keep them alongside your code.

The [Radius Canvas documentation](https://docs.radapp.io/latest/integrations/github-copilot-app/canvas-extension/)
covers each step in detail.

## Planning the deployment

Once the environment is ready, select **Plan deployment** to open the **Planned** view.
It shows what Radius will deploy to this environment for each part of the model, before
anything changes in the cloud.

{{< image src="images/planned-graph.png" alt="The Planned view for Online Boutique in the demo environment" width="100%" >}}

The plan is a good place to look at the new parts from day two with fresh eyes. Every
container, including `orderhistoryservice`, will run on the Azure Kubernetes Service
cluster, and `redis` will be an Azure Cache for Redis Enterprise instance. The `postgres`
node still shows its Radius resource type, `Radius.Data/postgreSqlDatabases`. Which Azure
resource backs it is decided by the recipe registered in the environment, and in this
environment that is an Azure Database for PostgreSQL flexible server. The
`postgres-client-credentials` secret holds the connection details that
`orderhistoryservice` reads.

Selecting a resource shows its Radius resource type and connections, with links to
**View source code** and **View app definition**. Reviewing the plan doesn't deploy or
change any cloud resources, so it is safe to look around.

## Deploying

When the plan looks right, select **Deploy Application**. Radius Canvas starts the
deployment workflow in GitHub Actions and shows its progress in the **Deployed** view. The workflow
builds the container images, provisions the infrastructure the application needs, and
deploys the application to the cluster.

{{< image src="images/deployment-in-progress.png" alt="The Deployed view while the deployment runs, with some resources already deployed" width="100%" >}}

The graph refreshes as the deployment runs, and each resource gets a check mark once it
is deployed. You can also open the workflow run on GitHub for the full log. Our
first deployment took about fifteen minutes from start to finish: the workflow prepares
the environment, builds the container images, creates the PostgreSQL server and the
Redis cache, and then starts the containers.

## The deployed application

When the deployment completes, the **Deployed** view of the graph shows the application
and its resources as they are running in the environment. The nodes now show what was
actually created: Kubernetes deployments for the containers, and an Azure Database for
PostgreSQL flexible server for `postgres`. Selecting a node's name takes you to that
resource in the Azure portal.

{{< image src="images/deployed-graph.png" alt="The Deployed view of Online Boutique, with every resource deployed" width="100%" >}}

To try it out, ask Copilot:

> Access my deployed application

Copilot sets up port forwarding and gives you a URL. Open it, place an order, and then
open the **Orders** page. The order you just placed is there: the feature we reviewed on
day two, now running in the cloud.

{{< image src="images/order-history.png" alt="The Orders page of the deployed Online Boutique, showing a recent order" width="100%" >}}

## A few things to keep in mind

**Deployments are incremental.** Redeploying adds and updates resources, but it doesn't
delete resources that you remove from the model. If you remove something, delete it in
Azure yourself.

**Check your Azure region.** Not every Azure service is available in every region for
every subscription. If a deployment fails because a service isn't offered where your
resource group is, use a resource group in a region where it is.

**Cleaning up is part of the flow.** When you are done, select **Delete Deployment** in
the **Deployed** view. Radius deletes the application and the infrastructure it
owns. It doesn't delete the AKS cluster or the resource group.

**Azure is the first cloud.** The preview deploys containerized applications to Azure.
Support for AWS is coming soon.

## See it in action

{{< youtube TODO >}}

## Wrapping up the series

Over three posts, we followed one application from an unknown repository to the cloud:
understanding its architecture, reviewing an AI-generated change to it, and deploying
it. The application model in the repository tied it together, and the graph gave each
stage a shared picture to start from.

If you try Radius Canvas on an application of your own, we would love to hear how it
goes, what works well, and what doesn't.

## Learn More

- [Model, visualize, and deploy applications with Radius Canvas](https://docs.radapp.io/latest/integrations/github-copilot-app/canvas-extension/) in the Radius documentation
- [Day One in an Unknown Repo](https://blog.radapp.io/posts/2026/09/30/day-one-in-an-unknown-repo/), the first post in this series
- [Day Two: Reviewing AI-Generated Changes](https://blog.radapp.io/posts/2026/10/19/day-two-reviewing-ai-generated-changes/), the second post in this series
- [Introducing Radius Canvas](https://techcommunity.microsoft.com/blog/azuredevcommunityblog/introducing-radius-canvas-visualize-review-and-deploy-applications-in-the-github/4549760), the public preview announcement
- [Radius Canvas roadmap](https://github.com/orgs/radius-project/projects/27/views/1), where you can vote on what comes next
- Join the discussion or ask for help on the [Radius Discord server](https://aka.ms/radius/discord)
- Subscribe to the [Radius YouTube channel](https://www.youtube.com/@radapp_io) for more demos
