# 【entity-Azure¦canonical_name=Azure】 Resources Security: 【entity-Azure¦canonical_name=Azure】 Resource Lock Learning Program

## Overview
In cloud engineering, accidental deletion or modification of critical infrastructure is a constant threat. 【entity-Azure¦canonical_name=Azure】 Resource Locks are a governance feature designed to prevent unauthorized or accidental changes to cloud resources at the subscription, resource group, and resource levels to ensure business continuity and data protection.

## Project Goals
- Understand the critical role of Resource Locks in cloud governance and disaster prevention
- Differentiate between CanNotDelete and ReadOnly lock types and their impact on different resource types
- Master the inheritance model of locks and how they interact with 【entity-Azure¦canonical_name=Azure】 Role-Based Access Control (RBAC)
- Learn to distinguish between management plane protections (Resource Manager) and data plane operations
- Develop a security-first mindset for implementing defensive configurations in production environments

## Lock Types

### 1. CanNotDelete
Authorized users can read and modify the resource, but they cannot delete it.
Best for: Production databases, storage accounts, virtual networks.

### 2. ReadOnly
Authorized users can read the resource, but they cannot delete or update it.
Best for: Critical configuration that must not change.
Note: ReadOnly is stricter and can break some services. For example, a ReadOnly lock on a storage account prevents listing keys.

## Inheritance
Locks applied at a higher level are inherited by lower levels:
Subscription > Resource Group > Resource

If you lock a Resource Group with CanNotDelete, every resource inside it is also protected from deletion, even if the resource itself has no lock.

## Locks vs RBAC
RBAC controls WHO can do an action.
Resource Locks control WHETHER the action is allowed at all.

Even an Owner cannot delete a CanNotDelete-locked resource until the lock is first removed. Removing a lock requires Microsoft.Authorization/locks/delete permission, which is included in Owner and User Access Administrator roles.

## Management Plane vs Data Plane
Resource Locks protect the management plane (【entity-Azure¦canonical_name=Azure】 Resource Manager operations like delete, update, move).
They do not protect data plane operations. Example: A CanNotDelete lock on a storage account stops the account being deleted, but it does not stop someone deleting a blob inside it.

## How to Apply a Lock in 【entity-Azure¦canonical_name=Azure】 Portal
1. Open the Subscription, Resource Group, or Resource
2. Go to Settings > Locks
3. Click + Add
4. Enter Lock name, select Lock type: CanNotDelete or ReadOnly
5. Add Notes explaining why the lock exists
6. Click OK

## How to Apply with Azure CLI
az lock create --name DoNotDelete --lock-type CanNotDelete --resource-group MyResourceGroup

az lock list --resource-group MyResourceGroup

az lock delete --name DoNotDelete --resource-group MyResourceGroup

## Key Lesson
Resource Locks are a safety guardrail, not a security boundary. Use CanNotDelete for most production resources, use ReadOnly carefully, and always document why a lock was applied.