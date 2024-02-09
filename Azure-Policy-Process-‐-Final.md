# Azure Policy Process

**Overview**  

_Prepared by_

**Microsoft Services**

Version: **1.0**

## Table of Contents

[1. Process](https://github.com/radali/pandoctest/wiki#1-process)  
[1. Azure Policy Compliance](https://github.com/radali/pandoctest/wiki#2-azure-policy-compliance)  
[2.1. Effects](https://github.com/radali/pandoctest/wiki#21-effects)  
[2.2. Remediate non-compliant resources](https://github.com/radali/pandoctest/wiki#22-remediate-non-compliant-resources)  

# 1. Process

This document covers the process to assist ITAU in the implementation of
Azure Policies and Configuration Items that are associated with the
Guardrails (security controls) defined by the ITAU Security Team for
different Azure products / components.

The overall process is detailed as follows:

1.  The ITAU Security Team triggers a request for a security baseline to
    the Microsoft team based on requirements from an internal team to
    use specific Azure features / components. This is associated with a
    specific “product” / component, i.e., Network, SQL, AKS, etc.

2.  The Microsoft team delivers the associated baseline for the Azure
    product / component requested (if available). This is usually
    covered by a Microsoft cloud security benchmark (MCSB) baseline
    associated with it. The data is provided in an Excel file plus a URL
    pointer to the detailed baseline definition that covers all the
    security controls associated with it. For future reference, the
    current location of the MCSB is
    [here](https://learn.microsoft.com/en-us/security/benchmark/azure/security-baselines-overview),
    and the one for the baselines for each product / component is
    [here](https://github.com/MicrosoftDocs/SecurityBenchmarks/tree/master/Azure%20Offer%20Security%20Baselines/3.0).

3.  The ITAU Security Team generates the guardrails definition /
    hardening file per Azure product / component using the above data as
    one of the inputs for it, the files are located
    [here](https://confluence-itau.tecnologia.prod.ops.aws.cloud.ihf/display/ASI/Azure+Cloud+GuardRails).
    Due to current regulatory and security requirements of the industry,
    not only is the MCSB used as an input for the generation of the
    final guardrail, but also other benchmarks like the one defined by
    the Center for Internet Security (CIS), and recommended practices
    from vendors. Microsoft’s reference for CIS is located
    [here](https://learn.microsoft.com/en-us/compliance/regulatory/offering-CIS-Benchmark).

4.  The guardrails definition / hardening file with the detailed
    security controls includes the following data:

-   **Control**  
-   **Classification**  
-   **Profile Applicability**  
-   **Rational**  
-   **Remediation**  
-   **Vulnerability**  
-   **Threat**  
-   **Effect**  
-   **Evaluation**  
-   **Justification**  

5.  After having the above file defined, the Microsoft team reviews it
    to determine if it is possible to implement it with an Azure Policy,
    or a Configuration Item, or if it cannot be implemented. For the
    first two options the following can occur:

> **Azure Policy:**
>
>> **Built-in azure policy**, the policy already exists in the tenant,
>> just needs to be assigned within it.
>>
>> **Custom policy,** required to generate it from scratch, so it can be
>> assigned as well to the tenant.
>
> **Configuration Item**
>
>> If the guardrail cannot be covered by an Azure Policy, it is necessary
>> to follow the associated steps to cover it by either:
>>
>>> **Embedding the configuration in the pipeline code** during the
>>> feature / component deployment.
>>>
>>> **Automating the configuration** with a script within Terraform,
>>> PowerShell or other approach.
>>>
>>> **Performing manual configuration**, in some cases the only approach
>>> is to implement the security control manually.

6.  Once the implementation for the guardrails / security controls have
    been defined, the DevOps team is responsible for the assignment /
    creation of the Azure Policy or code required to implement it,
    supported by the security team and the owner of the product.

7.  The above implementation is deployed in the DEV environment and
    validated accordingly.

8.  Once it is validated, the guardrails / security controls are
    deployed in the production environment.

# 2. Azure Policy Compliance

Azure Policy assists on the enforcement of organizational standards and
to assess compliance at-scale, it provides an overall evaluation of the
state of the environment, it also helps to bring your resources to
compliance through bulk remediation for existing resources and automatic
remediation for new resources.

## 2.1. Effects

Each Policy definition has an effect, which determines what happens when
the policy is evaluated it, that effect is set in the policy rule
section of the policy definition. The effects supported are the
following:

-   **Disabled.** Makes it possible to disable a single assignment
    instead of disabling all that policy's assignments. for testing
    situations or for when the policy definition has parameterized the
    effect.  
-   **Append**. Used to add more fields to the requested resource during
    creation or update.  
-   **Modify.** Used to add, update, or remove properties or tags on a
    subscription or resource during creation or update.  
-   **Deny.** Used to prevent a resource request that doesn't match
    defined standards through a policy definition and fails the request.
    Also prevents the request before being sent to the Resource
    Provider.  
-   **Audit**. Used to create a warning event in the activity log when
    evaluating a non-compliant resource, but it doesn't stop the
    request. Audit is the last effect checked during the creation or
    update of a resource.  
-   **Manual.** Enables you to self-attest the compliance of resources
    or scopes. Unlike other policy definitions that actively scan for
    evaluation, the Manual effect allows for manual changes to the
    compliance state.  
-   **AuditIfNotExists**. Enables auditing of resources related to the
    resource that matches the if condition, but don't have the
    properties specified in the details of the then condition.  
-   **DenyAction.** Used to block requests based on intended action to
    resources at scale.  

-   **AddToNetworkGroup**. used in Azure Virtual Network Manager to
    define dynamic network group membership.

-   **DeployIfNotExists.** Execute a template deployment when the
    condition is met. Policy assignments with effect set as
    DeployIfNotExists require a managed identity to do remediation.

-   **Mutate (preview).** Used in Azure Policy for Kubernetes to
    remediate AKS cluster components, like pods.

The latest reference on effects in Azure Policy is located
[here](https://learn.microsoft.com/en-us/azure/governance/policy/concepts/effects).

## 2.2. Remediate non-compliant resources

While these effects primarily affect a resource when is created or
updated, Azure Policy also supports dealing with existing non-compliant
resources to policies with **deployIfNotExists** or **modify** effects.
Remediation is accomplished through remediation tasks that deploy the
**deployIfNotExists** template or the **modify** operations of the
assigned policy on your existing resources.

When Azure Policy initiates a template deployment with the effects
mentioned in the last paragraph, it utilizes a managed identity
associated with the policy assignment. For effective remediation of
resources, the managed identity must be assigned the minimum Role-Based
Access Control (RBAC) role(s) necessary.

The managed identities for Azure resource authorization can be one of
the following:

-   System-assigned managed identity. Automatically created.
-   User-assigned identity. Provided by the user.

The remediation can be configured through the following steps:

1.  Configure the policy definition.
2.  Configure the managed identity.
3.  Grant permissions to the managed identity through defined roles.
4.  Create a remediation task.

All these steps have been or are in the process of being automated. Each
policy definition with the effects defined can be found in the excel
file ***Audit_Policy_info.xlsx***. The tab called *Remediation* has all
the Policies which consider a remediation task.