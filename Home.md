# RouteCTRL: Planning and Executing a Route – Quick Start Guide

> **Disclaimer:** This is internal software documentation for RouteCTRL, a transport and service management solution built by Marklite for Microsoft Dynamics 365. The content may change as the product evolves.

**_Read Time:5–8 minutes_**

---

## Table of Contents
- [What is RouteCTRL?](#what-is-routectrl)
- [What is a Route?](#what-is-a-route)
- [How to Create a Route Plan](#how-to-create-a-route-plan)
- [How to Create a Subplan](#how-to-create-a-subplan)
- [How to Generate a Route](#how-to-generate-a-route)
- [How to Release a Route](#how-to-release-a-route)
- [How the Operator Executes the Route](#how-the-operator-executes-the-route)
- [How to Confirm Deliveries](#how-to-confirm-deliveries)
- [Additional Quick Actions](#additional-quick-actions)
- [Support](#support)

---

## What is RouteCTRL?
RouteCTRL is a transport and service management solution built for **Microsoft Dynamics 365 Supply Chain Management** and **Business Central**. RouteCTRL is an all-in-one transport and field service management solution for Microsoft Dynamics 365 SCM and BC. It enables route planning, driver dispatch, real-time tracking, and logistics optimization.

It allows businesses to:
- Plan deliveries and pickups
- Assign operators and vehicles
- Track routes in real time
- Capture proof of delivery
- Automate shipping and invoicing

<img width="828" height="534" alt="image" src="https://github.com/user-attachments/assets/d5be3eba-31ba-4d3b-acec-34b6fa55928a" />

---

## What is a Route?
A **route** is the set of stops assigned to an operator for execution.

A route is created through three main steps:
1. Route Plan
2. Subplan
3. Route generation

<img width="640" height="369" alt="image" src="https://github.com/user-attachments/assets/ab21b07c-8fb0-4824-9f28-8b772d2e31c7" />

---

## How to Create a Route Plan
1. Open **RouteCTRL Workspace** in Dynamics 365.
2. Go to **Route Plans**.
3. Click **New**.
4. Enter:
   - Plan name
   - Date
   - Order selection criteria
5. Save the plan.
<img width="844" height="432" alt="image" src="https://github.com/user-attachments/assets/da64c06c-5d9d-401e-812e-38f0befb07a8" />

**Expected Result:**  
A new Route Plan is created and ready for subplan creation.

---

## How to Create a Subplan
1. Open the created **Route Plan**.
2. Click **Create Subplan**.
3. Select the orders to include.
4. Confirm the selection.

**Expected Result:**  
A subplan is created containing the selected orders.

<img width="844" height="432" alt="image" src="https://github.com/user-attachments/assets/73c2ee65-0f21-4423-983b-b94e5e48db50" />

---

## How to Generate a Route
1. Open the **Subplan**.
2. Click **Generate Route**.

<img width="844" height="432" alt="image" src="https://github.com/user-attachments/assets/348a55a6-ec7c-452e-b595-b6b6f2fae559" />

3. Select:
   - Operator
   - Vehicle
4. Confirm the generation.

**Expected Result:**  
A route is created with individual route legs for each stop.

<img width="844" height="432" alt="image" src="https://github.com/user-attachments/assets/d01aafc5-4e3e-4251-9ee8-94bd34bfd2e9" />

---

## How to Release a Route
1. Open the generated **Route**.
2. Click **Release**.

<img width="844" height="432" alt="image" src="https://github.com/user-attachments/assets/ba5aebe3-a52f-453a-993d-18e9580e000d" />

**Expected Result:**  
- The route is sent to the Operator App.
- Order automation actions may trigger:
  - Shipments
  - Receipts
  - Status updates

---

## How the Operator Executes the Route
In the **Operator App**:

1. Log in.
2. Sync assigned routes.
3. Open the route.
4. Start the route.

**Expected Result:**  
The route status changes to **In Progress**.

<img width="305" height="650" alt="image" src="https://github.com/user-attachments/assets/88c0fdc4-e134-4e8f-87a8-4b0d13fad2a7" />

---

## How to Confirm Deliveries
1. Open a stop in the Operator App.
2. Confirm delivered quantities.
3. Capture proof of delivery:
   - Signature
   - Photo
   - Barcode scan (if required)
4. Complete the stop.

**Expected Result:**  
- Actual quantities are recorded.
- Status updates in Dynamics 365.

<img width="305" height="650" alt="image" src="https://github.com/user-attachments/assets/c9530b00-f1bf-4f22-93c5-9a2ff00e2a0a" />

---

## Additional Quick Actions

### Sync Route
Refresh route data between the Operator App and the backend.

<img width="305" height="650" alt="image" src="https://github.com/user-attachments/assets/b37dfc15-5c28-402f-bf39-d59f680df57c" />

### Chat
Communicate with dispatch directly from the route.

<img width="305" height="650" alt="image" src="https://github.com/user-attachments/assets/30a2d497-a721-492b-9518-6ee417858284" />


### Skip Stop
Mark a stop as skipped or attempted.

<img width="305" height="650" alt="image" src="https://github.com/user-attachments/assets/7a33d21c-2f08-474e-b354-7162ed17897d" />

### Break
Start a break during route execution.

<img width="305" height="650" alt="image" src="https://github.com/user-attachments/assets/220adaf6-864d-4e79-88de-8891d205b661" />

---

## Support
For assistance:

- RouteCTRL Support:  
  [support@routectrl.com](mailto:support@routectrl.com)

- Internal Contact:  
  [mercy.otitoju@marklite.com](mailto:mercy.otitoju@marklite.com)

- General Support: [support@routectrl.com](https://marklite.com/contact)
