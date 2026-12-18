---
title: "One Less Thing to Install: Kaoto Now Runs Camel for You"
date: 2026-12-18
summary: Kaoto 2.15 replaces Camel JBang with the official Camel Launcher by default, removing external CLI prerequisites and streamlining run, deploy, and export workflows.
authors:
  - Shivam
tags:
  - Kaoto 2.15
  - Camel Launcher
  - Apache Camel
  - VS Code
  - Release
aliases:
  - /blog/camel-launcher/
---

Running Apache Camel integrations in Kaoto used to require an initial setup step: installing JBang and adding it to your system `PATH` before pressing **Run** and waiting for dependencies to download.

While straightforward, managing an external CLI added extra friction across new development machines, fresh containers, and team onboarding.

Starting in **Kaoto 2.15 for VS Code**, that prerequisite is no longer required.

## What Changed?

Kaoto now executes your integrations using the official [Camel Launcher](https://camel.apache.org/manual/camel-jbang-launcher.html) instead of standalone Camel JBang. The launcher is a self-contained JAR published directly by the Apache Camel project, and Kaoto downloads it automatically in the background when it starts or when you select another runtime catalog.

The only prerequisite is now **Java 17 or newer**, configured in your `JAVA_HOME` or system `PATH`.

Open your route and click **Run**. Export and deploy actions use the launcher too—no external CLI to install and no CLI versions to keep up to date.

First introduced as an opt-in preview in Kaoto 2.11, the Camel Launcher has been polished across several releases and is now the default execution engine for all users.

## Automatic Runtime Alignment

Kaoto automatically downloads the launcher matching the **runtime catalog selected in the status bar**:

- **Community Catalogs:** Selecting Camel Main (e.g., `4.23.0`) runs your integration on Camel 4.23.0 fetched from Maven Central.
- **Enterprise / Red Hat Catalogs:** Switching to a Red Hat build of Apache Camel fetches the corresponding launcher from the Red Hat Maven repository, ensuring local execution matches your target deployment environment.

Because each launcher is self-contained and tied to a specific Camel release, runtime alignment is guaranteed out of the box—eliminating the need for custom version flags or the risk of stray `--camel-version` arguments redirecting your execution.

Launchers are downloaded once and shared across all your VS Code windows, with automatic cache cleanup for launchers unused after 30 days.

## Smooth Fallbacks and Actionable Prompts

To provide a resilient developer experience, Kaoto includes built-in recovery paths when network or catalog constraints arise:

- **Network Recovery:** If a launcher download fails due to network interruptions or dropped VPN connections, Kaoto displays an actionable notification with a **Retry** option. The run and deploy actions are hidden until the download succeeds, and come back on their own after that.

{{< figure src="retry.png" alt="Notification showing Retry option when Camel Launcher download fails" caption="Actionable retry prompt when launcher download encounters network issues" class="image" >}}

- **Legacy Catalog Support:** When selecting older Camel catalogs that predate the launcher (such as Camel 4.10 or earlier), Kaoto prompts you with a **Switch to JBang** action. Clicking it automatically configures your settings without requiring manual edits to `settings.json`.

{{< figure src="switch-to-jbang.png" alt="Notification prompting to switch to JBang when launcher is unavailable for the selected catalog" caption="One-click switch to JBang for legacy runtime catalogs" class="image" >}}

- **Instant Template Generation:** Creating a new Camel Route, Kamelet, or Pipe no longer invokes an external CLI process. Kaoto creates files instantly from built-in starter templates in the catalog with pre-populated IDs.

## Important Considerations

Here are two key details to keep in mind:

- **Citrus Integration Tests:** Citrus tests that execute Camel routes still rely on JBang internally to bootstrap the route. If you write Citrus tests, keep JBang installed in your environment.
- **Deployment on Red Hat Camel Main Catalogs:** Deploying with the Red Hat catalogs of Camel Main, including the default catalog, is coming in an upcoming release. In the meantime, select a community catalog (such as Camel Main 4.22.2 or newer) to deploy. Running and exporting routes already work with the Red Hat catalogs.

## Prefer JBang? Backward Compatibility is Preserved

JBang remains fully supported. If you previously configured JBang in your VS Code settings, Kaoto preserves your preference.

To switch back to JBang at any time, update your VS Code settings:

```json
{
  "kaoto.executor.type": "jbang"
}
```

---

## Let's Build it Together

We would love to hear your feedback on the new Camel Launcher experience, especially in environments with corporate proxies or restricted networks.

- Share your thoughts in our [GitHub discussions](https://github.com/orgs/KaotoIO/discussions).
- Report issues or request improvements in our [issue tracker](https://github.com/KaotoIO/kaoto/issues/new/choose).

---

## Give it a Try

* Check out the [Quickstart Guide](/docs/quickstart/)
* Install or update the [Kaoto VS Code Extension](https://marketplace.visualstudio.com/items?itemName=redhat.vscode-kaoto)
* Try the [Kaoto Web Showcase](https://red.ht/kaoto)

Happy integrating! 🐫✨
