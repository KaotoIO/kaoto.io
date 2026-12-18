---
title: "Documentation"
aliases:
  - /docs/manual/
backlinks: false
---

Welcome to the **official Kaoto documentation**!

Kaoto is a visual designer for Apache Camel integrations that helps you create, edit, and deploy integration flows with ease.

Kaoto stands out as an intuitive visual platform for [Apache Camel](https://camel.apache.org/) integrations, specifically designed to streamline the development process. It offers an accessible entry point for junior integration engineers through its low-code/no-code capabilities, making the initial steps of integration development straightforward. Moreover, Kaoto supports a seamless transition to more sophisticated features, allowing expert Camel developers to develop and fine-tune complex integration routes effectively.

The audience for this guide is Apache Camel developers. This guide assumes familiarity with Apache Camel and the processing requirements for your organization.

Kaoto is an acronym for **KA**mel **O**rchestration **TO**ol. It is an integration designer to create and edit integrations based on Apache Camel. Kaoto is extendable, flexible, and adaptable to different use cases.

Kaoto offers a rich catalog of building blocks for use in graphical design. By default, Kaoto loads the official upstream Camel Catalog and Kamelet Catalog while also providing Red Hat supported Catalogs. You can also create **custom Kamelets** directly in the Kaoto editor — save a `.kamelet.yaml` file in your workspace and the tile appears in the catalog automatically, ready to be dropped into any route with per-step configuration.

Benefits of using Kaoto can be listed as follows:

- **Enhanced Visual Development Experience**

  By leveraging Kaoto’s visual designing capabilities, users can intuitively create, view, and edit Camel integrations through the user interface. This low-code/no-code approach significantly reduces the learning curve for new users and accelerates the development process for seasoned developers.

- **Comprehensive Component Catalog Accessibility**

  Kaoto provides immediate access to a rich catalog of Camel components, enterprise integration patterns (EIPs), and Kamelets. This extensive Catalog enables developers to easily find and implement the necessary components for their integration solutions. By having these resources readily available, developers can focus more on solving business problems rather than spending time searching for and learning about different components.

- **Streamlined Integration Development Process**

  The platform is designed with an efficient user experience in mind, optimizing the steps required to create comprehensive integrations. This efficiency is achieved through features like auto-completion, configuration forms, and interactive feedback mechanisms. As a result, developers can quickly assemble and configure integrations, reducing the overall development time. This streamlined process encourages experimentation and innovation by making it easier to prototype and test different approaches.

- **Integration Testing with Citrus**

  Kaoto integrates with [Citrus](https://citrusframework.org/), a test framework for automated integration tests, so you can write and run tests for your Apache Camel integrations directly from your workspace. Citrus lets you verify message exchanges, validate endpoint behaviour, and simulate external systems, giving you confidence that your routes work correctly end-to-end.

This documentation is organized into several sections that you can access from the side menu:

- **[Installation](installation/)** - Get started by installing Kaoto in your environment
- **[Quickstart](quickstart/)** - Learn the basics with a quick tutorial
- **[Designer](designer/)** - Explore the visual designer interface and features
- **[DataMapper](datamapper/)** - Transform and map data between different formats
- **[REST](rest/)** - Work with REST APIs in your integrations
- **[Beans](beans/)** - Configure and use beans in your Camel routes
- **[Custom Kamelets](designer/07-custom-kamelets/)** - Build reusable Kamelets and use them across routes from the catalog
- **[Testing](testing-citrus/)** - Write and run automated tests for your Camel integrations using the Citrus framework
- **[Camel Language Server](camel-language-server/)** - Get completion, validation, and documentation while you edit the source of your integrations


<!--
Instructions: place before User Guide the new sections added. The last section from this list will also delete the User Guide.
- **[Metadata](metadata/)** - Understand and manage integration metadata
-->

> [!TIP]
> New to Kaoto? Start with the [Quickstart](quickstart/) guide to create your first integration in minutes!
