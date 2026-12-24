---
title: "Run a Kaoto route on OpenShift with a community operator"
date: 2026-12-24
summary: Install a community operator from OperatorHub, design a short Camel route in the Kaoto canvas inside the OpenShift console, and run it with Quick Try.
authors:
  - maximilianopizarro
tags:
  - Kaoto
  - Apache Camel
  - OpenShift
  - Community
---

You already design Apache Camel routes in **Kaoto**. Getting that same route onto an OpenShift cluster usually means exporting a Maven project and deploying by hand. This post walks through a **community** path that keeps the Kaoto canvas inside the OpenShift console and runs a short flow with an ephemeral **Quick Try** — without Tekton or Argo CD for that first try.

{{< linkedin id="urn:li:activity:7473875956810768384" title="OpenShift Integration Operator demo" >}}

## What this is (and what it is not)

The [OpenShift Integration Operator](https://operatorhub.io/operator/openshift-integration-operator) is a **community** project (OperatorHub, alpha channel). It orchestrates Camel (and related) integration lifecycles on OpenShift: console plugin with an embedded Kaoto designer, `IntegrationFlow` custom resources, and Quick Try for ephemeral runs.

It is **not** the official [Kaoto Operator](https://operatorhub.io/operator/kaoto-operator) from the Kaoto project. That operator installs and manages the Kaoto designer itself in a cluster. This post is about a community lifecycle layer that **embeds** Kaoto in the console while you design and try a flow — labeled clearly as community work, not as a Kaoto release.

Docs and source:

- [Operator documentation](https://maximilianopizarro.github.io/openshift-integration-operator/)
- [GitHub repository](https://github.com/maximilianoPizarro/openshift-integration-operator)
- [OperatorHub listing](https://operatorhub.io/operator/openshift-integration-operator)

## Install from OperatorHub

1. Log in to an OpenShift cluster with OperatorHub enabled (for example OpenShift Local or a Developer Sandbox).
2. Open **Operators → OperatorHub** and search for **OpenShift Integration Operator**.
3. Install from the **alpha** channel. Accept the defaults unless your cluster needs a different target namespace.
4. Wait until the operator and the console plugin report as available.

After install, the dynamic console plugin registers Integration Flows and related views. Refresh the console if the new navigation items do not appear immediately.

## Design a short route in the console

Open the Integration Flows view from the console. Create a new flow and open the embedded **Kaoto** canvas.

Build a minimal Camel route you can verify quickly — for example a timer that sets a body and logs it. Keep the first run small: the goal is to confirm the designer, the CR, and the worker path, not to model a production integration.

Save the flow so the operator has a concrete `IntegrationFlow` to reconcile.

## Run with Quick Try

**Quick Try** deploys the flow into the cluster for a short-lived test. You do not need Git, Tekton, or Argo CD for this step.

1. Choose Quick Try (ephemeral) for the flow.
2. Let the operator pick or confirm a worker image suited to the route.
3. Wait until the worker pods are ready, then check logs or the status in the console.

When you are done, the ephemeral deployment can expire on its TTL, or you can stop it from the console. If the flow is worth keeping, promote it later — that is a separate step.

## After the first try: GitOps (optional)

When you want a durable pipeline, the same operator can scaffold source to Git and drive builds and sync with Tekton and Argo CD when those APIs are present. That path is documented in the [operator docs](https://maximilianopizarro.github.io/openshift-integration-operator/) and is outside the scope of this walkthrough. Start with Quick Try; promote when the route is ready.

## Further reading

If you want to see how the operator itself was built (Quarkus + Java Operator SDK, OLM bundle, OpenShift Local), the [Quarkus Club session](https://quarkusclub.github.io/events/kubernetes-operators-in-java-quarkus-josdk-on-openshift/) covers that scaffolding story. That talk is further reading for operator authors — it is not required to follow the install and Quick Try steps above.

## Try it yourself

- Install from [OperatorHub](https://operatorhub.io/operator/openshift-integration-operator)
- Read the [operator documentation](https://maximilianopizarro.github.io/openshift-integration-operator/)
- Design locally with the [Kaoto playground](https://kaotoio.github.io/kaoto/) or the [VS Code extension](https://marketplace.visualstudio.com/items?itemName=redhat.vscode-kaoto)

Questions or feedback on this community path are welcome in the [Kaoto GitHub discussions](https://github.com/orgs/KaotoIO/discussions) and on the operator repository.
