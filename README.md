# Magento 2 Extension Workflow Automation

> Commercial Magento 2 Open Source & Adobe Commerce extension by **[SoftwareSilo](https://softwaresilo.io/en/magento-extensions)** (formerly **MageB2B**).
> **[Product Page & Live Demo](https://softwaresilo.io/en/magento2-extension-workflow-automation)** · **[Documentation](https://kb.softwaresilo.io/workflow)** · **[B2B Commerce Suite](https://softwaresilo.io/en/b2b-commerce-suite)**

This Magento 2 Extension lets merchants design, validate, version, and run automated business workflows inside Magento using a visual workflow builder. Runs can be triggered by Magento events, schedules, authenticated API calls, or HMAC-SHA256 signed webhooks.

Workflows combine conditional branching, switch routing, wait timers, entity updates, external HTTP/API actions, and human approval tasks — with full version history, dry-run simulation, and per-run execution logs.

## What it is used for

- Model repeatable order, customer, and B2B approval processes in a visual drag-and-drop builder
- Trigger workflows from Magento events, cron schedules, API requests, or signed webhooks
- Branch execution with condition and switch nodes based on live payload data
- Pause workflows for wait intervals or human review/approval tasks in Magento Admin
- Validate and simulate workflow drafts before publishing immutable versions
- Monitor active runs, completed runs, payloads, and audit trails under Content > Workflow
- Import and export workflow definitions across staging and production environments

## Typical Magento 2 use cases

- Automated high-value B2B order review and manager approval queues
- Post-order or new-customer onboarding follow-up sequences
- Conditional ERP/CRM webhook notifications when orders or customers meet specific criteria
- Human-in-the-loop compliance checks before fulfillment or account activation
- Replacing brittle custom observers with auditable, versioned admin workflows

## Feature overview

Workflow Automation separates draft definitions from immutable published versions, ensuring in-flight runs always complete on the version they started with. Background consumers process queued steps reliably without blocking storefront requests.

Built-in simulation tools let teams test conditions and routing paths before publishing, while human tasks appear in a dedicated Magento Admin task queue for approval or rejection.

## Screenshots

### Published workflow definitions

![Published workflow definitions](screenshots/workflow-definitions-published.png)

Manage published workflow definitions and inspect latest run status in Magento Admin.

### Visual workflow builder with conditions

![Visual workflow builder with conditions](screenshots/order-approval-condition-final.png)

Design event-driven approval flows with visual nodes, conditions, and actions.

### Workflow simulation

![Workflow simulation](screenshots/order-approval-simulation.png)

Validate and simulate workflow paths before publishing to production.

### Human approval task review

![Human approval task review](screenshots/human-task-review.png)

Review pending human decision tasks directly inside Magento Admin.

### Completed approval decision

![Completed approval decision](screenshots/human-task-approved.png)

Approved human tasks resume the workflow run with full audit history.

### Completed workflow run log

![Completed workflow run log](screenshots/workflow-run-completed.png)

Inspect executed nodes, payloads, and status for every workflow run.

### Workflow version history

![Workflow version history](screenshots/workflow-version-history.png)

Track published workflow revisions so running instances stay deterministic.

## Compatibility, Pricing & Add-ons

| Attribute | Details |
| --- | --- |
| **Vendor** | SoftwareSilo LLC (formerly MageB2B) |
| **Platform Compatibility** | Magento 2 Open Source & Adobe Commerce |
| **Composer Package(s)** | `mageb2b/workflow` (private Composer repository) |
| **Base License** | **$399 USD** one-time fee per Magento domain (includes 3 months of support & updates; optional 6- and 12-month support extensions) |
| **Optional Installation Service** | $99 USD |

> Prices reflect the current SoftwareSilo catalog and are subject to change. Check live pricing, bundles, and agency/reseller discounts on the [product page](https://softwaresilo.io/en/magento2-extension-workflow-automation).

## Part of the SoftwareSilo Magento 2 B2B Suite

SoftwareSilo (formerly MageB2B) develops a modular ecosystem of 25+ commercial Magento 2 Open Source and Adobe Commerce extensions designed to work standalone or together as a complete B2B storefront:

- **Accounts & Sales Operations**: [Sublogin / Company Accounts](https://softwaresilo.io/en/magento2-extension-subaccounts) · [Sales Staff](https://softwaresilo.io/en/magento2-extension-salesstaff) · [Customer ID](https://softwaresilo.io/en/magento2-extension-customerid) · [Customer Documents](https://softwaresilo.io/en/magento2-extension-customerdocuments) · [Customer 2FA](https://softwaresilo.io/en/magento2-extension-customer-two-factor-authentication)
- **Quoting, Procurement & Ordering**: [B2B Quote](https://softwaresilo.io/en/magento2-extension-b2b-quote) · [OCI & cXML PunchOut](https://softwaresilo.io/en/magento2-extension-punchout) · [Quick Order](https://softwaresilo.io/en/magento2-extension-quick-order) · [Ordered Products](https://softwaresilo.io/en/magento2-extension-ordered-products) · [One Step Checkout](https://softwaresilo.io/en/magento2-extension-one-step-checkout)
- **B2B Pricing & Catalog Control**: [Price System (Full Suite)](https://softwaresilo.io/en/magento2-extension-pricesystem) · [Customer-Specific Prices](https://softwaresilo.io/en/magento2-extension-customerspecific-prices) · [Category-Specific Prices](https://softwaresilo.io/en/magento2-extension-categoryspecific-prices) · [Price Lists](https://softwaresilo.io/en/magento2-extension-pricelists) · [Product-Customer Matrix](https://softwaresilo.io/en/magento2-extension-productcustomermatrix-prices) · [Custom Catalog](https://softwaresilo.io/en/magento2-extension-custom-catalog) · [Product Fees](https://softwaresilo.io/en/magento2-extension-product-fees)
- **Checkout, Shipping & Order Management**: [Payment Profiles](https://softwaresilo.io/en/magento2-extension-paymentprofiles) · [Shipping Conditions](https://softwaresilo.io/en/magento2-extension-shipping-conditions) · [Flex Shipping](https://softwaresilo.io/en/magento2-extension-flex-shipping) · [Order Split](https://softwaresilo.io/en/magento2-extension-order-split) · [Flexible Order Cancellation](https://softwaresilo.io/en/magento2-extension-flexible-order-cancellation) · [Workflow Automation](https://softwaresilo.io/en/magento2-extension-workflow-automation)
- **EU / DACH Compliance & Accounting**: [E-Invoice (XRechnung / ZUGFeRD)](https://softwaresilo.io/en/magento2-extension-e-invoice) · [DATEV Export Pro](https://softwaresilo.io/en/magento2-extension-datev-export) · [Digital Product Passport (DPP)](https://softwaresilo.io/en/magento2-extension-digital-product-passport)

Explore the complete catalog at [softwaresilo.io/en/b2b-commerce-suite](https://softwaresilo.io/en/b2b-commerce-suite).

## Installation

This is a commercial Magento 2 / Adobe Commerce extension. **The source code is not published in this repository** — this repository serves as an official information and documentation overview page.

Licensed customers install and update the module (`mageb2b/workflow`) via Composer from SoftwareSilo's private package repository using the credentials provided in their SoftwareSilo account. Full setup instructions are available in the [documentation](https://kb.softwaresilo.io/workflow).

## Documentation & Resources

- **Product page & demo**: https://softwaresilo.io/en/magento2-extension-workflow-automation
- **Knowledge Base documentation**: https://kb.softwaresilo.io/workflow
- **All Magento 2 extensions**: https://softwaresilo.io/en/magento-extensions
- **B2B Commerce Suite overview**: https://softwaresilo.io/en/b2b-commerce-suite
- **Agency & Reseller Program (25% partner discount)**: https://softwaresilo.io/en/reseller
- **Support & sales contact**: https://softwaresilo.io/en/contact
- **Machine-readable catalog (`llms.txt`)**: https://softwaresilo.io/llms.txt
- **AI / Agent Commerce MCP server**: https://softwaresilo.io/mcp

## License

Commercial license by SoftwareSilo LLC. This repository is an information page only and does not contain source code or grant usage rights for the extension.
