---
date: "2026-12-02T07:00:00-08:00"
title: "Radius Community Update: November 2026"
linkTitle: "Community Update November 2026"
author: "Radius Maintainers"
type: blog
---

Welcome to the November 2026 Radius community update! [Radius](https://radapp.io/) is an open-source cloud-native application platform that helps developers define, deploy, and manage applications across any cloud or on-premises environment. It acts as an abstraction layer between your application and your infrastructure, letting you focus on building your app while platform teams keep control over how resources are provisioned.

November brought three releases of the Radius plugin for the GitHub Copilot app, a new `Radius.Dapr` namespace in the Resource Types catalog, and a large amount of work on `main` that broadens AWS support and hardens the control plane. Read on for what shipped, what is coming next, and who joined the community.

## Releases

### Radius plugin for the GitHub Copilot app

The `radius` plugin that powers Radius Canvas in the [GitHub Copilot app](https://docs.github.com/en/copilot/concepts/agents/github-copilot-app) shipped [radius@0.5.0](https://github.com/radius-project/ai-extensions/releases/tag/radius%400.5.0) (November 10), [radius@0.6.0](https://github.com/radius-project/ai-extensions/releases/tag/radius%400.6.0) (November 18), and [radius@0.6.1](https://github.com/radius-project/ai-extensions/releases/tag/radius%400.6.1) (November 23). Highlights include:

- **Environment setup without Canvas.** You or your agent can configure and verify an Azure or AWS Environment with `radius_setup_environment`, check on it with `radius_environment_status`, and resume or stop it with `radius_environment_control`. Setup only verifies credentials and cluster access, and never deploys. ([#1073](https://github.com/radius-project/ai-extensions/pull/1073))
- **Deployments without Canvas.** Deploy and monitor an Application through the plugin's tools, and `radius_deploy_status` now returns `in_progress`, `success`, or `failed`, so callers know when to stop polling. ([#1229](https://github.com/radius-project/ai-extensions/pull/1229))
- **Issue reports after failures.** After a terminal Radius failure, the plugin offers an issue draft with sanitized diagnostics. You review it and give separate permission before anything is submitted. ([#1171](https://github.com/radius-project/ai-extensions/pull/1171))
- **Approval before plugin updates.** The plugin asks before it updates itself from its marketplace. Set `COPILOT_AUTO_UPDATE=false` to turn off the request. ([#1162](https://github.com/radius-project/ai-extensions/pull/1162))
- **Accurate pull request graph diffs.** Graph diffs are generated from the commits pushed to GitHub and report their exact SHAs, so unpushed work no longer appears in a review. ([#1283](https://github.com/radius-project/ai-extensions/pull/1283))
- **Per-app AWS roles.** AWS support is still behind the `RADIUS_CANVAS_AWS` switch. Setup now lets the `aws-eks` containers Recipe give each app its own IAM role through EKS Pod Identity, scoped by a permissions boundary that also blocks changes to account-wide security settings. Environments set up by an earlier build must be set up again. ([#1216](https://github.com/radius-project/ai-extensions/pull/1216), [#1278](https://github.com/radius-project/ai-extensions/pull/1278))

Radius Canvas is in preview. Try it from the [how-to guide](https://docs.radapp.io/integrations/github-copilot-app/canvas-extension/) and tell us what you think by [opening an issue](https://github.com/radius-project/ai-extensions/issues/new/choose).

### Recipes and Resource Types

[resource-types-contrib](https://github.com/radius-project/resource-types-contrib) published new versions of several namespaces and Recipe packs on November 16 and 17:

- **[Radius.Dapr/v0.1.0](https://github.com/radius-project/resource-types-contrib/releases/tag/Radius.Dapr/v0.1.0)** is the first release of the `Radius.Dapr` namespace, with `stateStores`, `pubSubBrokers`, `secretStores`, and `configurationStores`. These Resource Types replace the legacy `Applications.Dapr/*` types. By default, the Kubernetes Recipes deploy the same Redis-backed components as the legacy `local-dev` Recipes. Set `componentType` to bring your own component instead, and use `scopes` to limit which Dapr app IDs can load it. ([#405](https://github.com/radius-project/resource-types-contrib/pull/405))
- **[recipe-pack/aws-eks/v0.2.0](https://github.com/radius-project/resource-types-contrib/releases/tag/recipe-pack/aws-eks/v0.2.0)** gives EKS Containers their own IAM role through EKS Pod Identity, and the MySQL Recipe now rejects invalid values before it creates AWS resources.
- **[Radius.Data/v0.4.0](https://github.com/radius-project/resource-types-contrib/releases/tag/Radius.Data/v0.4.0)** adds PostgreSQL extensions and server settings, and runs Azure `initSql` after provisioning. The Kubernetes PostgreSQL Recipe now enforces TLS transport, which also ships in [recipe-pack/kubernetes/v0.4.0](https://github.com/radius-project/resource-types-contrib/releases/tag/recipe-pack/kubernetes/v0.4.0).

## Upcoming features

The following work merged to `main` in November and is not yet part of a Radius release. It offers a preview of what is coming next.

### Broader AWS coverage

Radius sends AWS requests through Cloud Control, which can't create every type in every region, and some AWS resources have no CloudFormation type at all. UCP now has a registry of native handlers that call a service's own API when Cloud Control can't provision a type in your region ([#13662](https://github.com/radius-project/radius/pull/13662)), with handlers for database, storage, network, and analytics types ([#13672](https://github.com/radius-project/radius/pull/13672), [#13693](https://github.com/radius-project/radius/pull/13693)).

Radius also supports hand-written types for resources with no CloudFormation type ([#13699](https://github.com/radius-project/radius/pull/13699)). The first ones include an S3 bucket's Requester Pays setting, Multi-Region Access Point routes, and S3 Tables replication ([#13801](https://github.com/radius-project/radius/pull/13801)), plus `AWS::KMS::Grant` ([#13819](https://github.com/radius-project/radius/pull/13819)) and EC2 and RDS instance state ([#13826](https://github.com/radius-project/radius/pull/13826)). On the Bicep side, create-and-delete-only and read-only AWS types were added to the AWS extension ([bicep-types-aws#364](https://github.com/radius-project/bicep-types-aws/pull/364)).

### Control plane hardening

- **Pod Security labels.** Radius can add Pod Security Admission labels to Environment and Application namespaces, controlled by the `global.rbac.enabled` and `global.rbac.dryRun` Helm values, with a `baseline` or `restricted` level. Existing labels are never changed. ([#13534](https://github.com/radius-project/radius/pull/13534))
- **Safer Secret cleanup.** Deleting an `Applications.Core/secretStores` resource now removes only the Kubernetes Secrets that store created. Review retained Secrets before removing them yourself. ([#13694](https://github.com/radius-project/radius/pull/13694))
- **Authenticated internal calls.** Radius services authenticate calls to each other with Kubernetes ServiceAccount tokens and per-service certificates. ([#13725](https://github.com/radius-project/radius/pull/13725), [#13726](https://github.com/radius-project/radius/pull/13726))
- **Automatic SHA-256 migration.** Values that older releases derived with SHA-1 are migrated to SHA-256 in the background after an upgrade, with no restarts or action needed. ([#13614](https://github.com/radius-project/radius/pull/13614))

### CLI and installation

- **GitOps-ready manifests.** `rad bicep generate-kubernetes-manifest` can write to stdout with `-d -`, accepts `--name` and `--source-revision`, and compiles `.bicepparam` files, so tools like Argo CD can use it without post-processing. ([#13717](https://github.com/radius-project/radius/pull/13717))
- **Gateway API CRDs.** `rad install kubernetes` and `rad upgrade kubernetes` reuse Gateway API CRDs owned by another installer instead of taking them over, and wait for k3s to finish installing its Traefik CRDs. ([#13552](https://github.com/radius-project/radius/pull/13552))
- **Bicep downloads.** The CLI rejects a failed Bicep download and keeps your installed binary. ([#13774](https://github.com/radius-project/radius/pull/13774))

## Docs and samples

- **Radius in Backstage.** A new guide explains how to install the Radius Backstage plugin from Dashboard release bundles, starting with Radius v0.63 ([docs#2084](https://github.com/radius-project/docs/pull/2084), [dashboard#452](https://github.com/radius-project/dashboard/pull/452)).
- **Lifecycle docs.** The docs now explain what `rad uninstall kubernetes` retains and removes ([docs#2092](https://github.com/radius-project/docs/pull/2092)), and that a redeploy deletes infrastructure a Recipe no longer manages ([docs#2087](https://github.com/radius-project/docs/pull/2087)).
- **One app, three targets.** The new [`local-aks-aci` sample](https://github.com/radius-project/samples/tree/edge/samples/local-aks-aci) deploys one unchanged `app.bicep` to local Kubernetes, AKS, and confidential Azure Container Instances, with only the platform configuration changing between targets ([samples#2727](https://github.com/radius-project/samples/pull/2727)).

## Community

**New contributors.** Welcome to [@NopeCharon](https://github.com/NopeCharon), who documented what `rad uninstall kubernetes` keeps and removes, improved docs search indexing, and tightened Bicep validation in the docs CI, and to [@jeefy](https://github.com/jeefy), who pointed the project's artwork at its `cncf/artwork` directory.

**Activity.** More than 300 pull requests merged across the `radius-project` organization in November, and more than 200 new issues were opened.

**Contributing.** A Recipe is self-contained Bicep or Terraform, which makes [resource-types-contrib](https://github.com/radius-project/resource-types-contrib) one of the easiest places to start contributing. If you want to add support for infrastructure you use, browse the [good first issues](https://aka.ms/radius-first-issues).

## Get involved

Whether you are a developer looking to simplify cloud deployments or a platform engineer building golden paths for your team, we would love to have you join the Radius community:

- **Get started:** Follow the [Radius Tutorial](https://docs.radapp.io/tutorials/) to deploy your first app in minutes
- **Shape the future:** Check out the [Radius roadmap](https://aka.ms/radius-roadmap) and vote on features that matter to you
- **Join the conversation:** Ask questions and share ideas on the [Radius Discord server](https://aka.ms/radius/discord)
- **Stuck on something:** Raise an issue in the [Radius repository](https://github.com/radius-project/radius/issues/new/choose)
