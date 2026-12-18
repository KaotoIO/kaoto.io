---
title: "Kaoto 2.15 release"
date: 2026-12-18
summary: Kaoto 2.15 is available.
authors:
  - lordrip
tags:
  - Kaoto
  - Release
  - Kaoto 2.15
---

## What's New?

Kaoto 2.15 runs your integrations with the Camel Launcher by default, so you no longer need to install JBang to run, export, or deploy them. It also brings the Camel Language Server to the source editor, shows Citrus test results on the canvas, lets the DataMapper validate its output, and makes the Infrastructure view available to everyone. Kaoto 2.15 includes support for [Apache Camel](https://camel.apache.org) 4.23.0.

Upgrading from an earlier version? Read [Before you upgrade](#before-you-upgrade) first, as some defaults have changed.

### Camel Launcher is the Default Executor

Kaoto now runs Camel commands with the [Camel Launcher](https://camel.apache.org/manual/camel-jbang-launcher.html) instead of Camel JBang. All you need is **Java 17 or newer**, from `JAVA_HOME` or the `PATH`. Kaoto downloads the launcher that matches your selected runtime catalog.

You still need JBang in two cases:

- **Citrus tests that run a Camel route**, because Citrus starts the route with JBang.
- **Catalogs without a Camel Launcher**, such as Camel 4.10. Kaoto offers to switch to JBang when you select one.

To go back to Camel JBang, set `kaoto.executor.type` to `jbang`.

> [!NOTE]
> **Coming in an upcoming release:** deploying with the Red Hat catalogs of Camel Main, including the default catalog. In the meantime, select a community catalog, such as Camel Main 4.22.2, to deploy your integration. Running and exporting already work with the Red Hat catalogs.

### Camel Language Server in the Source Editor

Kaoto now starts the [Camel Language Server](https://github.com/camel-tooling/camel-language-server) when you open a Camel file as text, or its source next to the canvas:

- **Completion** - Get suggestions for EIPs, components, endpoint options, and Kamelet properties, with their documentation.
- **Validation** - See unknown endpoint options and invalid values as you type.
- **Hover Help** - Read the documentation of EIPs, endpoint options, and Kamelet properties.

{{< figure src="camel-ls-completion.gif" alt="Completion of the timer options, a misspelled option flagged as unknown, and the documentation of an option on hover" caption="Completion, validation, and documentation next to the canvas" class="image" >}}

It works with Camel YAML and XML routes, Kamelets, and `application*.properties` files. The suggestions follow the runtime catalog you selected and include your local Kamelets.

{{< figure src="camel-ls-kamelets.png" alt="Completion of Kamelet names for templateId, with the local greeting-source Kamelet and its description" caption="Local Kamelets show up in completion" class="image" >}}

### A New Look That Follows Your VS Code Theme

More of the editor now uses the Carbon design system, including the configuration forms, the icons, and the Beans and REST editors. Open editors also follow a VS Code theme change right away, without reopening them.

{{< figure src="theme-follows-vscode.gif" alt="The Kaoto canvas switching from the light to the dark theme together with VS Code" caption="The editor switches theme together with VS Code" class="image" >}}

When the source of a file cannot be parsed, the canvas shows the parser's message and pauses canvas edits until you fix the file. Its content is preserved.

{{< figure src="broken-file.png" alt="The canvas of a route that cannot be parsed, showing the parser message" caption="The canvas explains why a file cannot be shown" class="image" >}}

### Canvas Improvements

- **Clearer Selection** - Hover, selection, and keyboard focus now each have their own outline around steps, groups, and placeholders.
- **Context Menus from the Keyboard** - Press `Shift+F10` or the Menu key on a step, a group, or the canvas.
- **Arrow Key Navigation** - The arrow keys now reach route groups and stay within each route.
- **Continuous Catalog** - Scroll through all the catalog tiles instead of going page by page.

{{< figure src="canvas-keyboard.gif" alt="Moving between canvas steps with the arrow keys, then duplicating a step from its context menu" caption="Duplicate a step without leaving the keyboard" class="image" >}}

### New Files from Starter Templates

The **New File...** menu now creates Camel routes, Kamelets, and Pipes from starter templates in the Kaoto catalog, without running a Camel command. New routes also come with an id. New Citrus tests are still created with the Camel CLI.

{{< figure src="new-route-from-template.gif" alt="Creating a new Camel route from the Integrations view, which opens on the canvas" caption="Create a route from a starter template" class="image" >}}

### Citrus Test Results on the Canvas

After a test run, each test action is highlighted in green when it passed or in red when it failed, with the error in a tooltip. This release also includes the **Citrus 5.2.0** catalog.

{{< figure src="citrus-test-results.png" alt="A Citrus test on the canvas with passed actions in green and a failed action in red with its error" caption="See which test action failed, and why" class="image" >}}

### DataMapper Enhancements

**Output Validation**

Tick **Validate output** on a DataMapper step to check the transformed message against the target XML schema at runtime. The option turns on by itself the first time you attach a target schema. It does not cover JSON schemas yet.

{{< figure src="datamapper-output-validation.png" alt="A DataMapper step with Validate output ticked, and the validator that Kaoto added to the route source" caption="Validate the DataMapper output against the target schema" class="image" >}}

**Simpler Optional Mappings**

The `xsl:if` that Kaoto adds between two optional fields is now hidden, so the mapping looks like a plain line. Hover the **Opt** badge to see the condition, or use **Remove optional guard** to always write the field.

{{< figure src="datamapper-optional-guard.png" alt="A mapping between two optional fields with the hover text of the Opt badge and the Remove optional guard action" caption="The Opt badge shows that a mapping is guarded" class="image" >}}

**Schema Support and Usability**

- **XML Schema Redefinitions** - Schemas that use `xs:redefine` now load with their redefined types and groups.
- **JSON Schema References** - `$ref` references across files are now resolved.
- **Namespace Prefixes** - The prefixes declared in your XSLT are kept, without duplicate aliases.
- **Field Details** - The field popover shows both the field's own and effective occurrences.
- **Complete Exports** - Exporting to a Quarkus or Spring Boot project now also copies the DataMapper's metadata, XSLT, and schema files.
- **Tidier XPath Editor** - Use **Hide all variables** and **Hide all parameters** to focus on the fields you need.

{{< figure src="datamapper-field-details.png" alt="The field details popover showing own and effective occurrences" caption="Own and effective occurrences of a field" class="image" >}}

{{< figure src="datamapper-hide-all.gif" alt="Hiding all variables and then all parameters in the XPath editor" caption="Hide all variables and parameters in the XPath editor" class="image" >}}

### Infrastructure View for Everyone

The Infrastructure view is now available by default, and the `kaoto.infrastructure.enabled` setting has been removed. When a service has a web UI running, you can open it with **Open UI in VS Code** or **Open UI in Browser**.

{{< figure src="infrastructure-open-ui.png" alt="The context menu of a running Kafka service, and the Kafka UI open in a VS Code tab" caption="Open the UI of a service inside VS Code" class="image" >}}

---

## Before you upgrade

- **Executor** - The default of `kaoto.executor.type` is now `camel-launcher`. If you set it yourself, your value is kept. With the launcher, the Camel version comes from the selected runtime catalog, so Kaoto ignores `--camel-version` in your arguments.
- **File Extensions** - Kaoto now opens Camel routes, Kamelets, and Pipes only from `.yaml` files. Rename files such as `*.camel.yml` to `*.camel.yaml`.
- **Camel Plugins** - Integrations now run with `--skip-plugins` by default. If yours need a Camel plugin, remove it from `kaoto.executor.runArguments` and `kaoto.executor.runFolderOrWorkspaceArguments`.
- **Spring Boot and Quarkus on Windows** - With Camel 4.21 and newer, these integrations run without `--dev` because of [CAMEL-28391](https://issues.apache.org/jira/browse/CAMEL-28391). Run the integration again to apply your changes.
- **Red Hat Maven Repository** - `kaoto.executor.redHatMavenRepository.global` is now `kaoto.executor.redHatMavenRepositoryGlobal`, and it is off by default. Remove the old name from your settings.
- **Restricted Networks** - Kaoto downloads the Camel Launcher from Maven Central, or from `maven.repository.redhat.com` for the Red Hat catalogs. It downloads the Camel Language Server from Maven Central. You can provide your own server with `kaoto.lsp.serverJarPath`, or turn it off with `kaoto.lsp.enabled`.
- **Other Extensions** - If you also use Language Support for Apache Camel, you will see completions twice. Turn off `kaoto.lsp.enabled`, or disable the other extension for the workspace.

---

## Catalog Version

Kaoto 2.15 includes the **Apache Camel 4.23.0**, 4.22.2, 4.18.4, 4.14.9, and 4.10.7 catalogs, the Red Hat builds of Apache Camel 4.22, 4.18, and 4.10, Kamelets 4.23.0, and Citrus 5.2.0.

For a full list of changes, please refer to the [change log](https://github.com/KaotoIO/kaoto/releases/tag/2.15.0).

---

## Let's Build it Together

Let us know what you think by joining us in the [GitHub discussions](https://github.com/orgs/KaotoIO/discussions).
Do you have an idea how to improve Kaoto? Would you love to see a useful feature implemented or simply ask a question? Please [create an issue](https://github.com/KaotoIO/kaoto/issues/new/choose).

## A big shoutout to our amazing contributors

Thank you to everyone who made this release possible!

Whether you are contributing code, reporting bugs, or sharing feedback in our [GitHub discussions](https://github.com/orgs/KaotoIO/discussions), your involvement is what keeps the Camel riding! 🐫🎉

### New Contributors

We're excited to welcome new contributors to the Kaoto community:

* [@anushacodes](https://github.com/anushacodes) made their first contribution in [#4279](https://github.com/KaotoIO/kaoto/pull/4279)
* [@BengalPirate](https://github.com/BengalPirate) made their first contribution in [#4388](https://github.com/KaotoIO/kaoto/pull/4388)
* [@davigrossis](https://github.com/davigrossis) made their first contribution in [#4371](https://github.com/KaotoIO/kaoto/pull/4371)
* [@dineshigdd](https://github.com/dineshigdd) made their first contribution in [#4412](https://github.com/KaotoIO/kaoto/pull/4412)
* [@dodoshell](https://github.com/dodoshell) made their first contribution in [#4417](https://github.com/KaotoIO/kaoto/pull/4417)
* [@fbricon](https://github.com/fbricon) made their first contribution in [#4524](https://github.com/KaotoIO/kaoto/pull/4524)
* [@jeff-sp](https://github.com/jeff-sp) made their first contribution in [#4306](https://github.com/KaotoIO/kaoto/pull/4306)
* [@utk2602](https://github.com/utk2602) made their first contribution in [#4387](https://github.com/KaotoIO/kaoto/pull/4387)

---

## Give it a try

* Kaoto [quickstart](/docs/quickstart/).
* Kaoto is available as a [VS Code extension](https://marketplace.visualstudio.com/items?itemName=redhat.vscode-kaoto).
* Kaoto [showcase deployment](https://red.ht/kaoto).
