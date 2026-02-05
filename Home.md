# RouteCTRL Internal Wiki

Welcome to the RouteCTRL engineering and operations wiki.

This wiki contains technical setup guides, architecture notes, integration instructions, and internal processes used by the Marklite teams.

## Main Sections
- Getting Started
- Environment & Deployment
- Dynamics 365 Integration
- Operator App
- Backend Services
- Customer Portal
- DevOps & Release Process
- QIK Testing & Documentation
- Troubleshooting
- Support Contacts
# Getting Started

## Overview
This section helps developers and team members understand the RouteCTRL ecosystem and how to begin working with the platform.

## Contents
- System Overview
- Local Development Setup
- Required Tools
- Repository Structure

## Related Pages
- [System Architecture](System-Architecture)
- [Local Development Setup](Local-Development-Setup)

# System Architecture

## Overview
RouteCTRL is a cloud-native transportation management platform integrated with Microsoft Dynamics 365.

## Core Components
- Dynamics 365 SCM / BC module
- Operator App (Flutter)
- Command Center
- Customer Portal
- Azure Functions backend
- MongoDB datastore
- HERE Maps services

## Key Technologies
- Azure App Services
- Azure Functions
- MongoDB Atlas
- HERE Maps API
- Flutter

# Local Development Setup

## Prerequisites
- Visual Studio / VS Code
- Dynamics 365 dev environment
- Node.js (LTS)
- Flutter SDK
- Azure CLI

## Steps
1. Clone the repository.
2. Configure environment variables.
3. Start local services.
4. Connect to test environment.

# Environment Provisioning

## Overview
RouteCTRL environments are provisioned using automated scripts across three providers.

## Provisioning Order
1. MongoDB resources
2. Firebase resources
3. Azure resources

## Outputs
- Connection strings
- Authentication credentials
- Service endpoints
# Deployment Process

## Overview
All deployments are managed through Azure DevOps pipelines.

## Steps
1. Code committed to main branch.
2. Build pipeline runs.
3. Artifacts generated.
4. Release pipeline deploys to target environment.

## Environments
- Dev → Test → Staging → UAT → Production

# Dynamics 365 Integration

## Supported Systems
- Dynamics 365 Supply Chain Management
- Dynamics 365 Business Central

## Core Capabilities
- Route planning
- Shipment management
- Operator assignment
- Proof of delivery

# Order Automation

## Overview
Orders are automatically sent to RouteCTRL when released or confirmed.

## Order Types
- Sales Orders
- Purchase Orders
- Transfer Orders

## Logic
- Sales Orders: Sent on confirmation.
- Purchase Orders: Sent on posting/confirmation.
- Transfer Orders: Sent on release.

# Operator App Overview

## Overview
The Operator App is used by operators to execute routes, complete deliveries, and capture proof of delivery.

## Key Features
- Route execution
- ePOD
- Checklist handling
- Chat
- Offline mode

# Operator App Setup

## Steps
1. Install the app.
2. Log in with assigned credentials.
3. Sync assigned routes.
4. Start route execution.

# Backend Overview

## Core Services
- Route processing
- Notification service
- Chat service
- Tracking service

## Hosting
- Azure Functions
- Azure App Services

# Notification Service

## Overview
Handles all outbound communication to customers and operators.

## Channels
- Email
- SMS
- WhatsApp

## Providers
- SendGrid
- Twilio

# Customer Portal Overview

## Portal Types
- B2B Portal
- B2C Portal

## Capabilities
- Shipment tracking
- Delivery updates
- Feedback submission

# DevOps Workflow

## Work Item Types
- Feature
- User Story
- Task
- Bug

## Process
1. Feature defined.
2. User stories created.
3. Tasks assigned.
4. Code developed.
5. QIK testing.
6. Release notes prepared.

# Release Notes Format

## Structure
- Release Title and Version
- Release Date
- New Features
- Improvements
- Bug Fixes

# QIK Team Overview

## Purpose
Quality, Innovation, and Knowledge (QIK) ensures product quality and documentation accuracy.

## Responsibilities
- Test plans
- Bug reporting
- Feature validation
- Tutorial creation

# Test Plan Structure

## Standard Sections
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

## Sync Button Not Activating
After entering credentials, the Synchronize button may remain disabled until the Credentials page is reopened and exited.

## Fix
Reopen the Credentials page and exit to activate the button.

# Support

For internal assistance:

- General Support: [support@routectrl.com](https://marklite.com/contact)

Or contact:
[mercy.otitoju@marklite.com](mailto:mercy.otitoju@marklite.com?subject=RouteCTRL%20Support%20Request)