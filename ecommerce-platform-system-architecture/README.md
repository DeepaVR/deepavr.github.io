[← Back to Home](../README.md)


# Modern E-Commerce Platform: System Architecture Overview
{: .no_toc}

Table of Contents

TOC {:toc}

This article provides an architectural overview of Modern E-Commerce Platform.

This architectural overview focuses on highlighted in the following Commerce architecture illustration.

Web storefront component-based architecture
The platform architecture uses a reuse-based approach to define, implement, and compose loosely coupled independent components. This approach emphasizes separation of concerns.

High-level design
The extensibility design avoids dependency between the platform and the application by running the application as a microservice. The application is built on Node.js and uses React as an underlying UX framework. The platform runs as a separate service. It handles all routing, integration with the content management system (CMS), and security.

Request flow
Here's a typical architectural flow when a customer requests a page from an online store that uses the Dynamics 365 Commerce platform.

1. The platform gets a request, and it authenticates, routes, and detects the locale.
2. The platform generates a hydrated page object that contains page configuration data and data from external services that use data actions.
Data actions allow for batching, aggregation, and chaining of multiple service calls, including deduplication.
The platform provides a set of core data actions that provide connections to Dynamics 365 Commerce services, such as the catalog and ratings.
After the platform generates the hydrated page object, it calls the React application that runs on a node express server.
The React application parses the view model, runs the React views on the server side, and generates HTML.
The React application consists of core SDK modules, module library modules, and custom modules.
The platform sends back the HTML together with the appropriate cookies, headers, and other data.
The React script initializes the components, takes over client-side execution on the browser, and renders the modules.
Node.js supports tool pages and other developer productivity tools that the platform provides.


To support independent scaling and fault isolation, the platform utilizes an event-driven microservices architecture fronted by an API Gateway. All incoming client requests are routed through the gateway to decouple two primary operational domains:

- High-Throughput Browsing: Product catalog and search services scale dynamically to absorb heavy read traffic.
- Transactional Workflows: Checkout, payment processing, and order fulfillment operate in isolated, secure environments to guarantee data integrity and compliance.



[← Back to Home](../README.md)
