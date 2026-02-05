# RouteCTRL Internal Wiki

RouteCTRL is a transport and service management solution built for Microsoft Dynamics 365 Supply Chain Management and Business Central.

This wiki contains internal technical documentation, integration guides, deployment processes, and testing standards used by Marklite teams.

## Core Areas
- Product Overview
- Application Suite
- Dynamics 365 Integration
- Backend & Cloud Services
- Operator App
- Customer Portals
- DevOps & Release Process
- QIK Testing & Documentation
- Troubleshooting
- Support

# RouteCTRL Product Overview

## Overview
RouteCTRL is a transport and service management platform embedded in Microsoft Dynamics 365.

It supports:
- Delivery
- Pickup
- Service operations
- Fleet coordination
- Carrier shipping

## Core Capabilities
- Route planning and optimization
- Operator and vehicle assignment
- Real-time tracking
- Proof of delivery (ePOD)
- Shipment notifications
- Cost analysis

# RouteCTRL Application Suite

RouteCTRL consists of multiple connected applications.

## Core Components

### Dynamics 365 Supply Chain Module
Handles route planning, shipment processing, and execution inside SCM.

### Dynamics 365 Business Central Module
Provides routing, dispatch, and delivery execution for BC environments.

### Operator App
Mobile application for operators to:
- Execute routes
- Capture proof of delivery
- Complete checklists
- Communicate with dispatch

### Customer Portals
- B2B Portal
- B2C Portal

Used for:
- Shipment tracking
- Delivery updates
- Feedback collection

# Dynamics 365 Integration

RouteCTRL is embedded directly inside Microsoft Dynamics 365.

## Supported Systems
- Dynamics 365 Supply Chain Management
- Dynamics 365 Business Central

## Integrated Processes
- Sales orders
- Purchase orders
- Transfer orders
- Service tasks

# Order Automation

## Overview
Orders are automatically transferred to RouteCTRL for planning and execution.

## Logic by Order Type
- Sales Orders: Sent on confirmation.
- Purchase Orders: Sent on posting/confirmation.
- Transfer Orders: Sent on release.

# Cloud Architecture

## Core Stack
- Azure App Services
- Azure Functions
- MongoDB Atlas
- HERE Maps APIs
- Firebase (legacy components)

## Responsibilities
- Route processing
- Tracking
- Notifications
- Chat services

# Environment Types

RouteCTRL environments represent separate system instances.

## Types
- Dev
- Test
- Staging
- Demo
- UAT
- Production

# Operator App Overview

## Purpose
The Operator App enables operators to execute assigned routes.

## Core Functions
- Route execution
- Proof of delivery
- Checklist completion
- Real-time chat
- Offline support

# Customer Portal Overview

RouteCTRL provides two portal types.

## B2B Portal
Used by business customers to:
- Track shipments
- Review delivery status
- Access order details

## B2C Portal
Used by end customers to:
- Track deliveries
- Receive updates
- Provide feedback

# DevOps Workflow

## Work Item Types
- Feature
- User Story
- Task
- Bug

## Release Flow
1. Development in Dev environment
2. Testing in Test/Staging
3. Customer validation in UAT
4. Production deployment

# QIK Team Overview

The QIK team handles:
- Feature validation
- Test plans
- Bug tracking
- Tutorial creation
- Documentation reviews

# Test Plan Structure

Standard sections:
- Experiment
- Date/Env
- Test Plan ID
- Objective/Hypothesis
- Methodology
- Sample Data
- Test Variations
- Metrics & Success Criteria
- Analysis/Conclusion

# Common Issues

## Synchronize Button Not Activating
After entering credentials, the Synchronize button may remain disabled until the Credentials page is reopened and exited.

## Workaround
Reopen the Credentials page and exit to activate the button.

Each environment supports a specific stage of development or customer usage.

- General Support: [support@routectrl.com](https://marklite.com/contact)

Or contact:
[mercy.otitoju@marklite.com](mailto:mercy.otitoju@marklite.com?subject=RouteCTRL%20Support%20Request)