---
id: 01-security
title: Security in the Amazon Connect CTI Adapter
sidebar_label: Security
---

Cloud security at AWS is the highest priority. Security is a shared responsibility between AWS and you. The [shared responsibility model](https://aws.amazon.com/compliance/shared-responsibility-model/) describes this as security *of* the cloud and security *in* the cloud.

The CTI Adapter managed package and the Amazon Connect Salesforce Lambdas work the same way in Salesforce Classic and in Lightning Experience. Their security is described in one chapter. Two things differ in Salesforce Classic: add the approved origins that the [Classic setup guide](/docs/classic/installation/03-managed-package-manual-setup) lists, and to remove the Guided Setup resources, follow [Appendix E](/docs/classic/appendices/appendix-e-restricting-sfexecuteawsservice/01-restricting-sfexecuteawsservice). To learn how to configure the CTI Adapter to meet your security and compliance objectives, see [Security in the Amazon Connect CTI Adapter](/docs/lightning/security/01-security). It covers these topics:

- [Data protection](/docs/lightning/security/01-security#data-protection)
- [Identity and Access Management](/docs/lightning/security/01-security#identity-and-access-management)
- [Incident response](/docs/lightning/security/01-security#incident-response)
- [Compliance validation](/docs/lightning/security/01-security#compliance-validation)
- [Resilience](/docs/lightning/security/01-security#resilience)
- [Infrastructure security](/docs/lightning/security/01-security#infrastructure-security)
- [Configuration and vulnerability analysis](/docs/lightning/security/01-security#configuration-and-vulnerability-analysis)
- [Cross-service confused deputy prevention](/docs/lightning/security/01-security#cross-service-confused-deputy-prevention)
- [Security best practices](/docs/lightning/security/01-security#security-best-practices)
