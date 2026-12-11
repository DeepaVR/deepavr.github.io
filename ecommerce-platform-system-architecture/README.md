[← Back to Home](../README.md)


# Modern E-Commerce Platform: System Architecture Overview
{: .no_toc}

**Table of Contents**

TOC {:toc}

This article provides a high-level architectural overview of a modern e-Commerce platform.

E-commerce platforms are complex distributed systems that connect customers, product catalogs, pricing, shopping carts, payments, inventory, order management, warehouses, shipping providers, and customer service. E-commerce architecture defines how the platform's business capabilities, software services, data stores, integration mechanisms, and infrastructure work together to support online commerce.

A typical platform must support the following capabilities:

- Customer registration, authentication, and account management.
- Product discovery, catalog browsing, search, and recommendations.
- Pricing, promotions, discounts, tax calculation, and shipping estimates.
- Shopping carts, checkout, order placement, and payment processing.
- Inventory availability, reservation, fulfillment, and shipment tracking.
- Returns, refunds, customer support, and order history.
- Analytics, reporting, fraud detection, and operational monitoring.

The architecture must balance several competing requirements: fast customer experiences, accurate financial transactions, reliable inventory management, high availability, security, and the ability to evolve individual capabilities independently.

High-Level E-Commerce Architecture
A commerce platform can be organized into customer-facing channels, edge services, business capabilities, data and integration infrastructure, and external systems.

diagram 1

This diagram represents logical capabilities, not necessarily separate deployable applications. A smaller organization might implement several capabilities in one application, while a large enterprise might split them into independently deployed services.

## Architectural layers
1. Customer experience layer

Web storefronts, mobile applications, and other sales channels provide product discovery, cart management, checkout, and order visibility.

2. Edge and access layer

A content delivery network (CDN), web application firewall (WAF), API gateway, and identity integration provide caching, routing, protection, authentication enforcement, and traffic management.

3. Commerce business layer

Catalog, search, pricing, promotions, cart, checkout, order management, payment, inventory, fulfillment, and returns implement the business rules.

4. Data and integration layer

Relational databases, search indexes, caches, object storage, event brokers, and external integrations support persistence, discovery, asynchronous communication, and data exchange.

5. Operations and intelligence layer

Monitoring, tracing, audit logs, analytics, reporting, fraud detection, and operational dashboards support reliability and business decisions.

## Core Business Capabilities and Service Boundaries
A good architecture gives each business capability a clear responsibility and a well-defined contract.

| Capability	| Primary responsibility |	Typical data ownership |
|---|---|---|
|Customer service	|Profiles, addresses, preferences	|Customer records|
|Catalog service	|Product details, attributes, categories	|Product catalog|
|Search service	|Product discovery and filtering	|Search index|
|Pricing service	|Base prices, price rules, promotions	|Pricing rules|
|Cart service	|Customer's selected items	|Cart state|
|Checkout service	|Coordinate validation and purchase initiation	|Checkout session and workflow|
|Order service	|Order record, line items, lifecycle	|Orders|
|Payment service	|Payment authorization, capture, refund tracking	|Payment transactions|
|Inventory service	|Stock balances and reservations	|Inventory ledger and balances|
|Fulfillment service	|Picking, packing, warehouse work	|Fulfillment tasks|
|Shipping service	|Carrier booking and shipment tracking	|Shipment records|
|Returns service	|Return eligibility, inspection, refund workflow	|Return cases|
|Notification service	|Email, SMS, push notifications	|Delivery status and preferences|

Microservices versus a modular monolith
Choose a modular monolith when the team is small, the domain is still evolving, deployment independence is not yet valuable, or operational complexity would outweigh the benefits of distribution.

Choose microservices when independent scaling, deployment, ownership, fault isolation, or organizational boundaries justify the added cost.

A practical starting point is a modular architecture with explicit domain boundaries. Modules can be separated into services when measured business and technical needs justify the transition.

The Customer Purchase Journey
The purchase journey connects multiple business capabilities into one customer experience.

diagram 2

The important architectural goal is to define a consistent workflow, persist each meaningful transition, and provide recovery when a step fails.

Example checkout scenario
A customer purchases two products:

Product A: quantity 1.
Product B: quantity 2.
Shipping address: validated.
Payment method: tokenized card.
Inventory: available at a fulfillment location.
A successful checkout might follow these steps:

Validate the cart and current prices.
Recalculate promotions, taxes, and shipping costs.
Validate the delivery address and shipping options.
Reserve the required inventory.
Create or update the order in a pending state.
Authorize payment through the payment provider.
Confirm the order and initiate the configured capture workflow.
Publish order events for fulfillment and customer notifications.

# Common performance strategies
CDN and edge caching

Cache static assets and eligible public content close to customers. Use cache-control policies and invalidation mechanisms appropriate to catalog changes.

Application-level caching

Cache frequently accessed, relatively stable data such as product summaries and category metadata. Avoid serving stale prices or stock information as the final authority during checkout.

Horizontal scaling

Run stateless application instances behind load balancers and scale based on traffic, CPU, latency, queue depth, and other relevant signals.

Database optimization

Use suitable indexes, connection pooling, query optimization, read replicas for eligible read workloads, and partitioning when justified by measured growth.

Asynchronous processing

Move suitable tasks, such as analytics updates and noncritical notifications, into durable queues. This reduces coupling between the checkout response and downstream workloads.

Search indexing

Use a search engine for full-text search, facets, relevance ranking, and autocomplete rather than forcing a transactional database to serve every search workload.
--------------
Observability
Use logs, metrics, and distributed traces to understand both technical health and business progress.

Security Architecture
E-commerce systems process personal information, addresses, order histories, and financial transactions. Security must be built into the architecture rather than added at the end.

Security controls
Identity and access management

Use an established identity provider and appropriate authentication mechanisms. Enforce authorization at the API and business-resource level.

Customer data protection

Encrypt data in transit and at rest. Restrict access to customer information according to business need and retention policy.

Payment security

Use a payment provider's tokenization and hosted payment capabilities where appropriate. Reduce the scope of systems that handle sensitive cardholder data.

API protection

Use input validation, rate limiting, request-size limits, bot protection, and abuse monitoring.

Secrets management

Store credentials and keys in an appropriate secrets manager. Avoid hardcoding secrets in source code, configuration files, or container images.

Auditability

Record security-sensitive actions, order changes, payment state transitions, refunds, and administrative operations with appropriate access controls.

Supply-chain security

Scan dependencies and container images, protect build pipelines, sign or verify artifacts where required, and limit deployment permissions.

Privacy

Collect only necessary information, apply retention controls, and support applicable data access and deletion requirements without compromising mandatory financial records.

====================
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

This architectural overview focuses on highlighted in the following Commerce architecture illustration.

Web storefront component-based architecture
The platform architecture uses a reuse-based approach to define, implement, and compose loosely coupled independent components. This approach emphasizes separation of concerns.



[← Back to Home](../README.md)
