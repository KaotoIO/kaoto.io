---
title: "Camel Language Server"
description: "Get completion, validation, and documentation while you edit the source of Camel routes, Kamelets, and application properties in VS Code"
date: 2026-12-18
weight: 9
---

## Overview

Since Kaoto 2.15, the Kaoto extension for VS Code runs the [Camel Language Server](https://github.com/camel-tooling/camel-language-server) while you edit the source of your integrations. As you type, you get:

- **Completion** of EIPs, components, endpoint options, Kamelets, and their values, with their documentation
- **Validation** that flags unknown options, invalid values, and unknown components or EIPs
- **Hover** documentation of EIPs, options, and Kamelets

It works in Camel YAML and XML routes, Kamelets, and `application.properties` files, and it follows the runtime catalog that you selected for the canvas.

{{< image-sh src="camel-ls-completion.gif" text="Completion, validation, and hover documentation in the source of a route next to the canvas" >}}

The server is on by default. It needs Java 17 or later, and Kaoto downloads it the first time you open a Camel file.

---

## Requirements

- **Java 17 or later** - Kaoto runs the server with the Java of `JAVA_HOME`. When `JAVA_HOME` is not set, or its Java is older than 17 or does not run, Kaoto uses the `java` on your `PATH`.
- **Access to Maven Central** - The first time, Kaoto downloads the server from Maven Central (about 70 MB). Without access, see [Restricted networks](#restricted-networks).

The server also loads the Camel catalog of the selected runtime with Maven: from Maven Central, and from the Red Hat Maven repository (`maven.repository.redhat.com`) for the Red Hat catalogs.

---

## Supported files

| File | Name |
|------|------|
| Camel routes in YAML | `*.camel.yaml` |
| Kamelets | `*.kamelet.yaml` |
| Camel routes in XML | `*.camel.xml` |
| Application properties | `application*.properties`, such as `application.properties` or `application-dev.properties` |

Kaoto picks the files by their name, whatever language mode VS Code shows for them. The server does not check Pipes, Citrus tests, or routes in Java.

---

## Editing the source

To edit the source of a file:

- **Next to its canvas** - In the Kaoto editor, click **Open Source Code** in the editor toolbar, or press `Ctrl+K V` (`Cmd+K V` on macOS).
- **On its own** - In the **Integrations** view, right-click the file and choose **Show Source**, or use **Open With... > Text Editor** in the Explorer.

The server checks every supported file that is open, also a file that is open only on the canvas, and lists the problems that it finds in the **Problems** view.

---

## Completion

Press `Ctrl+Space` to see the suggestions for the cursor position. Each suggestion comes with its documentation.

In Camel YAML routes and Kamelets:

| Cursor position | Suggestions |
|-----------------|-------------|
| A new item under `steps` | The EIPs, such as `log`, `choice`, or `to` |
| Inside an EIP | The options of the EIP |
| The value of `uri` | The components, with their syntax, such as `kafka:topic` |
| Under the `parameters` of an endpoint | The options of the component, path parameters such as `timerName` included |
| The value of an option | The values of an enum option, or `true` and `false` |
| The value of `templateId`, and the `name` of the `kamelet` EIP | The Kamelets: sources in `from`, sinks and actions in the steps |
| Under the `parameters` of a Kamelet step | The properties of the Kamelet |

In Camel XML routes, the `uri` attribute completes the components and their options.

In `application.properties`, completion offers the Camel configuration keys, for example after `camel.main.`, `camel.component.kafka.`, or `camel.jbang.`. With a Camel Quarkus catalog you also get the `quarkus.camel.` keys, and with a Camel Spring Boot catalog the `camel.springboot.` keys.

---

## Validation

The server checks the files as you type, underlines the problems in the editor, and lists them in the **Problems** view. For example, this route has four mistakes:

```yaml
- route:
    id: route-1000
    from:
      id: from-1000
      uri: timer
      parameters:
        timerName: orders
        perid: "5000"
      steps:
        - log:
            id: log-1000
            mesage: ${body}
        - to:
            id: to-1000
            uri: log
            parameters:
              loggerName: orders
              level: LOUD
```

| Line | Problem | Severity |
|------|---------|----------|
| `perid: "5000"` | `Unknown option` | Error |
| `- log:` | `Missing required option 'message' for 'log'` | Warning |
| `mesage: ${body}` | `Unknown option 'mesage' for 'log'` | Warning |
| `level: LOUD` | `Invalid enum value: LOUD. Possible values: [TRACE, DEBUG, INFO, WARN, ERROR, OFF]...` | Error |

The server also reports unknown components, such as `uri: timr`, unknown EIPs, such as `- lgo:`, invalid values of EIP options, and unknown keys or invalid values in `application.properties`, such as `camel.main.nme` or `camel.main.routesReloadEnabled=maybe`.

In XML routes, where the options are part of the `uri`, the quick fix (`Ctrl+.`, or `Cmd+.` on macOS) suggests the closest option name. For `<from uri="timer:orders?perid=5000"/>`, it offers **Did you mean period?**

---

## Hover

Hover over a key or a value to read its documentation: EIPs and their options, endpoint options, Kamelets and their properties, and the keys of `application.properties`. In XML routes, hover also documents the component of a `uri`.

---

## Outline of XML routes

In Camel XML routes, the **Outline** view and **Go to Symbol in Editor** (`Ctrl+Shift+O`, or `Cmd+Shift+O` on macOS) list the routes, their endpoints, and their steps.

---

## Runtime catalog

The server uses the Camel catalog of the runtime that you select for the canvas in the status bar, such as **Camel Main 4.23.0** or **Camel Quarkus 3.40.0**. See [Runtime Selector](../designer/04-runtime-selector/). When you select another catalog, the server switches to it without a restart.

When every folder of your workspace is a Maven project, with a `pom.xml` at its root, Kaoto hides the catalog selector, and the server uses the default catalog: the latest Red Hat build of Camel Main.

The server downloads the catalog of the selected version with Maven into your local Maven repository (`~/.m2/repository`), and reuses it later, also offline. When it cannot load the catalog, it falls back to the catalog that it ships with, Apache Camel 4.23.0, and logs `Cannot load Camel catalog with version <version>` in the **Kaoto - Camel Language Server** output.

---

## Local Kamelets

Your own Kamelets show up in completion and hover, next to the Kamelets of the catalog.

{{< image-sh src="camel-ls-kamelets.png" text="Completion of Kamelet names for templateId, with the local greeting-source Kamelet and its description" >}}

The server finds them in the directories of the `kaoto.localKameletDirectories` setting, the same setting that Kaoto uses to run your integrations. By default, it is the `kamelets` folder in the folder of the file that you edit. The setting supports the `${workspaceFolder}`, `${workspaceFolderBasename}`, `${cwd}`, and `${homeDir}` variables, and a change applies without a restart.

A local Kamelet replaces a catalog Kamelet of the same name. The server reads the Kamelet files from the disk, so save a new or changed Kamelet to see it in completion.

To build your own Kamelets, see [Custom Kamelets](../designer/07-custom-kamelets/).

---

## Starting and stopping

The server starts when you open a supported file, in the text editor or on the canvas, and stops about a minute after you close the last one.

The first time, Kaoto downloads the server from Maven Central, checks its SHA-256 checksum, and shows the progress in a notification. Later starts reuse the downloaded server.

While a supported file is the active tab, the status bar shows the state of the server:

| Status bar | State |
|------------|-------|
| **Camel LS** with spinning arrows | Starting |
| **Camel LS** with a check mark | Running |
| **Camel LS** with a warning sign | Failed to start, see [Troubleshooting](#troubleshooting) |

When the server fails to start, Kaoto tries again the next time you open a supported file.

---

## Settings

Search for `kaoto.lsp` in the VS Code settings to find the settings of the server:

- **`kaoto.lsp.enabled`** (default `true`) turns the server on or off. Turning it off stops the server and cancels its download.
- **`kaoto.lsp.serverJarPath`** (empty by default) runs a Camel Language Server JAR of your choice, 1.38.0 or later, instead of the downloaded one, such as a local build. Set it in your user settings. A change restarts the server.
- **`kaoto.lsp.extraComponents`** (experimental, empty by default) adds components that are not in the Camel catalog, see [Adding your own components](#adding-your-own-components).

The server also reads **`kaoto.localKameletDirectories`** (default `["./kamelets"]`), see [Local Kamelets](#local-kamelets).

### Adding your own components

If your routes use a component that is not in the Camel catalog, such as one that your team built, describe it in the `kaoto.lsp.extraComponents` setting of your `settings.json`, in the format of the Camel catalog. The server then completes, documents, and checks it like any other component.

```json
{
  "kaoto.lsp.extraComponents": [
    {
      "component": {
        "kind": "component",
        "scheme": "acme",
        "syntax": "acme:queue",
        "title": "ACME Orders",
        "description": "Sends orders to the ACME order system.",
        "javaType": "com.acme.camel.AcmeComponent"
      },
      "properties": {
        "queue": {
          "kind": "path",
          "required": true,
          "type": "string",
          "javaType": "java.lang.String",
          "description": "The name of the order queue."
        },
        "priority": {
          "kind": "parameter",
          "type": "string",
          "javaType": "java.lang.String",
          "enum": ["low", "normal", "high"],
          "defaultValue": "normal",
          "description": "The priority of the orders."
        }
      }
    }
  ]
}
```

With this setting, the value of `uri` completes `acme:queue`, and its `parameters` offer `queue` and `priority`, with the values `low`, `normal`, and `high`:

```yaml
- to:
    id: to-1000
    uri: acme
    parameters:
      queue: orders
      priority: high
```

Each entry needs at least `component.scheme`. Kaoto leaves out the other entries and logs a warning in the **Kaoto** output. The components of Apache Camel ship this description in their JAR, such as `META-INF/org/apache/camel/component/timer/timer.json` in `camel-timer`, which you can use as a template.

---

## Working with other extensions

### YAML extension

With the [YAML extension](https://marketplace.visualstudio.com/items?itemName=redhat.vscode-yaml) by Red Hat installed, the Camel problems, completion, and hover of `*.camel.yaml` routes come from the Camel Language Server only, so you don't see them twice. The YAML extension keeps checking the YAML syntax and the structure of the route: lists of one-key steps, a `from` with `steps`, and a `route` with a `from`. Its status bar shows `kaoto-camel-lsp://schemas/camel-route.json` as the schema of the file.

While the server is turned off or fails to start, the YAML extension uses the Camel YAML DSL schema of SchemaStore again. A file that names its own schema, with a `$schema` key or a `yaml-language-server` modeline, keeps that schema.

### Language Support for Apache Camel

[Language Support for Apache Camel](https://marketplace.visualstudio.com/items?itemName=redhat.vscode-apache-camel) runs its own Camel Language Server on the same files, so you see completion items and problems twice. Keep one of them: turn off `kaoto.lsp.enabled`, or disable the other extension for the workspace.

---

## Restricted networks

Kaoto 2.15 uses Camel Language Server 1.38.0. If your machine cannot reach Maven Central:

1. On a machine that can, download `camel-lsp-server-1.38.0.jar` from [Maven Central](https://repo1.maven.org/maven2/com/github/camel-tooling/camel-lsp-server/1.38.0/).
2. Copy it to your machine, and set `kaoto.lsp.serverJarPath` to its path in your user settings.

The server then starts without a download. It still needs the Camel catalog of the selected runtime: a catalog that is already in your local Maven repository loads offline, and otherwise the server uses the Apache Camel 4.23.0 catalog that it ships with.

If you don't need the server, turn it off with `kaoto.lsp.enabled`.

---

## Troubleshooting

| Symptom | What to do |
|---------|------------|
| `Java 17+ is required for Camel Language Server features (completion, hover, validation)...` | Install Java 17 or later, set `JAVA_HOME` or add `java` to your `PATH`, then restart VS Code. **Install JDK** opens the installation guide of Adoptium. |
| `Java 17+ is required for Camel Language Server, but found Java <version> at <path>...` | Point `JAVA_HOME` to Java 17 or later, or put a newer `java` first on your `PATH`, then restart VS Code. |
| `Could not run Java at <path> for Camel Language Server...` | Click **Show Output** to read the error in the **Kaoto** output. |
| `Could not download Camel Language Server 1.38.0: <reason>` | Check your network or proxy and click **Retry**, or see [Restricted networks](#restricted-networks). |
| `The Camel Language Server JAR set in kaoto.lsp.serverJarPath does not exist: <path>` | Fix the path, or clear the setting to use the downloaded server. |
| **Camel LS** shows a warning sign | Read the **Kaoto** and **Kaoto - Camel Language Server** outputs for the reason. |
| Completion items and problems show twice | See [Language Support for Apache Camel](#language-support-for-apache-camel). |
| Suggestions don't match your Camel version | Check the catalog in the status bar, and look for `Cannot load Camel catalog with version` in the **Kaoto - Camel Language Server** output. |

To open an output, choose **View > Output** and pick the channel. The **Kaoto** output tells which Java and which server JAR Kaoto runs, how the download went, and which settings Kaoto sends to the server. The **Kaoto - Camel Language Server** output has the log of the server itself, such as the catalog that it loaded.

---

## Limitations

Camel Language Server 1.38.0 does not yet:

- Show hover documentation on a `to` step whose `uri` is on the next line, which is how Kaoto writes it ([#1481](https://github.com/camel-tooling/camel-language-server/issues/1481))
- Show hover documentation on a `uri` without a path, such as `uri: timer` ([#1482](https://github.com/camel-tooling/camel-language-server/issues/1482))
- Check the Kamelet names and Kamelet properties in routes ([#1480](https://github.com/camel-tooling/camel-language-server/issues/1480))
- Report Camel problems in a YAML file that does not parse ([#1519](https://github.com/camel-tooling/camel-language-server/issues/1519))
- Offer quick fixes for the options under `parameters`
- List the steps of YAML routes and Kamelets in the **Outline** view ([#1489](https://github.com/camel-tooling/camel-language-server/issues/1489))
- Complete the first element of an empty file ([#1485](https://github.com/camel-tooling/camel-language-server/issues/1485))

---

## Next Steps

- **[Runtime Selector](../designer/04-runtime-selector/)** - Choose the Camel catalog for the canvas and the Camel Language Server
- **[Custom Kamelets](../designer/07-custom-kamelets/)** - Build Kamelets that show up in the catalog and in completion
- **[Executing Integrations](../designer/05-executing-integrations/)** - Run your Camel routes locally from VS Code
