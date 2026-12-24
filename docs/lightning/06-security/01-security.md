---
id: 01-security
title: Security in the Amazon Connect CTI Adapter
sidebar_label: Security
toc_max_heading_level: 4
---

Cloud security at AWS is the highest priority. As an AWS customer, you benefit from data centers and network architectures that are built to meet the requirements of the most security-sensitive organizations.

Security is a shared responsibility between AWS and you. The [shared responsibility model](https://aws.amazon.com/compliance/shared-responsibility-model/) describes this as security *of* the cloud and security *in* the cloud.

The [AWS Compliance Programs](https://aws.amazon.com/compliance/programs/) help you understand the robust controls in place at AWS to maintain security and compliance of the cloud.

This documentation helps you understand how to apply the shared responsibility model when using the CTI Adapter. The following topics show you how to configure the CTI Adapter to meet your security and compliance objectives. You also learn how to use other AWS services that help you to monitor and secure your CTI Adapter resources.

The CTI Adapter has two parts:

- **The CTI Adapter managed package.** You install it from AppExchange into your Salesforce org.
- **The Amazon Connect Salesforce Lambdas.** You deploy this AWS Serverless Application Repository application into your own AWS account.

The CTI Adapter is not a managed AWS service. It runs in your Salesforce org and in your AWS account, and you operate both parts. It is single-tenant: no part of it is shared with other customers. You own the Lambda stack and the IAM roles that it creates. You also own the Secrets Manager secret, AWS KMS key, S3 buckets and Kinesis stream that the stack uses. The stack does not create those resources.

## Data protection

The AWS [shared responsibility model](https://aws.amazon.com/compliance/shared-responsibility-model/) applies to data protection in the CTI Adapter. As described in this model, AWS is responsible for protecting the global infrastructure that runs all of the AWS Cloud. You are responsible for maintaining control over your content that is hosted on this infrastructure. You are also responsible for the security configuration and management tasks for the AWS services that you use. For more information about data privacy, see the [Data Privacy FAQ](https://aws.amazon.com/compliance/data-privacy-faq/). For information about data protection in Europe, see the [General Data Protection Regulation (GDPR) Center](https://aws.amazon.com/compliance/gdpr-center/).

For data protection purposes, we recommend that you protect AWS account credentials and set up individual users with AWS IAM Identity Center or AWS Identity and Access Management (IAM). That way, each user is given only the permissions necessary to fulfill their job duties. We also recommend that you secure your data in the following ways:

- Use multi-factor authentication (MFA) with each account.
- Use SSL/TLS to communicate with AWS resources. We require TLS 1.2 and recommend TLS 1.3.
- Set up API and user activity logging with AWS CloudTrail. For information about using CloudTrail trails to capture AWS activities, see [Working with CloudTrail trails](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-trails.html) in the *AWS CloudTrail User Guide*.
- Use AWS encryption solutions, along with all default security controls within AWS services.
- Use advanced managed security services such as Amazon Macie, which assists in discovering and securing sensitive data that is stored in Amazon S3.
- If you require FIPS 140-3 validated cryptographic modules when accessing AWS through a command line interface or an API, use a FIPS endpoint. For more information about the available FIPS endpoints, see [Federal Information Processing Standard (FIPS) 140-3](https://aws.amazon.com/compliance/fips/).

We strongly recommend that you never put confidential or sensitive information, such as your customers' email addresses, into tags or free-form text fields such as a **Name** field. This includes when you work with the CTI Adapter or other AWS services using the console, API, AWS CLI, or AWS SDKs. Any data that you enter into tags or free-form text fields used for names may be used for billing or diagnostic logs. If you provide a URL to an external server, we strongly recommend that you do not include credentials information in the URL to validate your request to that server.

### Data that the CTI Adapter stores and processes

**In your Salesforce org.** The managed package stores contact data in custom objects in your org. This data includes contact trace records, contact attributes, customer phone numbers, Contact Lens transcripts and sentiment, Voice ID results, queue and agent metrics, and the paths of call recordings. When you turn on post-call transcription or Contact Lens import, the Lambda functions also attach the full transcripts, and the Amazon Comprehend results, as files on AC Contact Channel Analytics records.

These records follow your Salesforce sharing settings and the permission sets that you assign. Twelve of the package's custom objects install with a **Public Read/Write** organization-wide default. Review who can see them:

- The organization-wide default alone does not limit adapter users. The AC_Agent and AC_Manager permission sets grant **View All** on `AC_ContactTraceRecord__c`, `AC_ContactChannelAnalytics__c`, `AC_ContactChannels__c`, `AC_VoiceIdChannel__c` and `Call_Campaign__c`, which holds phone numbers. View All overrides sharing settings. Both permission sets also grant **Modify All** on `AC_VoiceIdChannel__c`, and AC_Manager grants Modify All on `AC_ContactTraceRecord__c` and `AC_ContactChannelAnalytics__c`. Modify All lets users edit and delete every record of the object. To limit who sees and changes contact records, assign those permission sets only to users who need all contact records. Or give users your own permission set without View All, and test it before you use it in production.
- Agents must be able to read `AC_CtiAdapter__c` and `AC_ReplicaInstance__c`, or the adapter stops working. Set them to **Public Read Only**, not **Private**. CTI attributes, CTI flows, features and presence sync rules follow the sharing of their AC CTI Adapter record.

**In your AWS account.** Call recordings, exported reports, Amazon Transcribe output and Contact Lens files are stored in S3 buckets that you own. The Lambda functions read those buckets, and write only to the Amazon Transcribe output bucket. The stack limits its S3 permissions to buckets in your own account.

**Other AWS services.** When you turn on post-call transcription, the Lambda functions start Amazon Transcribe jobs that read call recordings from your S3 bucket, and they send transcripts to Amazon Comprehend in the Region of the stack. To learn how these services use content, and how to opt out of content use for service improvement, see [AI services opt-out policies](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_ai-opt-out.html) in the *AWS Organizations User Guide*.

### Data encryption

#### Encryption at rest

- The managed package does not encrypt its Salesforce fields. Encryption at rest for that data comes from your Salesforce configuration, for example Salesforce Shield Platform Encryption.
- The Lambda functions read your Salesforce credentials from an AWS Secrets Manager secret. You create that secret and encrypt it with your own AWS KMS key. See [Store Salesforce Credentials in AWS Secrets Manager](/docs/lightning/installation/04-salesforce-lambdas-manual-setup#store-salesforce-credentials-in-aws-secrets-manager).
- The Lambda functions do not set an output key when they start an Amazon Transcribe job, so Amazon Transcribe encrypts its output with Amazon S3 managed keys (SSE-S3).
- Your S3 buckets, Kinesis stream and CloudWatch log groups use the encryption that you configure on them. Turn on server-side encryption for the Kinesis stream that carries contact trace records.
- The stack grants AWS KMS permissions only on the key of the credentials secret. If you encrypt the Kinesis stream or the S3 buckets with a customer managed key, allow the stack's Lambda execution roles to use that key in its key policy: `kms:Decrypt` to read, and `kms:GenerateDataKey` to write to the Amazon Transcribe output bucket. Otherwise, the import and transcription features fail.

#### Encryption in transit

- The adapter loads the Contact Control Panel (CCP) from the value of the **Amazon Connect Instance** field on your AC CTI Adapter record. If the value contains neither `.com` nor `.aws`, the adapter treats it as an instance alias and uses `https://<alias>.awsapps.com/connect`. If the value contains `.awsapps.com`, the adapter adds `/connect`. Otherwise, it uses the value as you entered it, for example a `my.connect.aws` URL. Always enter an `https` URL.
- The CCP connects directly from the agent's browser to Amazon Connect over HTTPS.
- Calls from Salesforce to AWS go through Salesforce Named Credentials. Salesforce signs each request with AWS Signature Version 4. Use an `https` URL in each Named Credential.
- The Lambda functions call Salesforce only over HTTPS. Set **SalesforceHost** to your My Domain URL, which starts with `https`. The functions send all API calls to that host. In password mode with **SalesforceProduction** set to `true`, they request tokens from `https://login.salesforce.com`.

#### Key management

- You create and own the AWS KMS key that encrypts the Salesforce credentials secret. The stack gives the Lambda roles that call Salesforce only `kms:Decrypt` and `kms:GenerateDataKey` on that one key.
- When you create the key, give key administration and key use only to the people and roles that need them.
- The secret holds your Salesforce credentials and, under the `AuthToken` key, a current Salesforce access token. Anyone who can read the secret can call Salesforce as your API user. Limit `secretsmanager:GetSecretValue` on the secret to the Lambda roles and to administrators who need it. You can enforce this with a resource policy on the secret and with the key policy of the KMS key.
- Do not turn on automatic rotation for the credentials secret. The Lambda functions write the whole secret back when they refresh the access token, so a rotated value can be overwritten. To change the Salesforce credentials, update the secret yourself.
- The managed package stores the AWS access keys that it uses in Salesforce Named Credentials. Rotate those access keys regularly, as [Security best practices in IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) recommends, and update the Named Credentials when you do.

### Internetwork traffic privacy

- Add only the approved origins that your Amazon Connect instance needs. For Lightning, add the three origins that [Managed Package Manual Setup](/docs/lightning/installation/03-managed-package-manual-setup) lists: your My Domain URL, your Visualforce domain and your Lightning domain. For Salesforce Classic, add the origins that the [Classic setup guide](/docs/classic/installation/03-managed-package-manual-setup) lists. Add origins for other features that you use, such as the [chat widget](/docs/lightning/cti-adapter/11-chat-widget-integration). Review the list regularly, and remove origins that you no longer use.
- With Amazon Connect Global Resiliency, keep the same approved origins on the source and replica instances. See [Global Resiliency](/docs/lightning/cti-adapter/16-global-resiliency).
- By default, the Lambda functions run outside a VPC. To run them in your VPC, set **PrivateVpcEnabled** to `true`, and set **VpcSecurityGroupList** and **VpcSubnetList**.

## Identity and Access Management

AWS Identity and Access Management (IAM) is an AWS service that helps an administrator securely control access to AWS resources. IAM administrators control who can be authenticated (signed in) and authorized (have permissions) to use AWS resources. IAM is an AWS service that you can use with no additional charge.

### How the CTI Adapter works with IAM

The CTI Adapter is not an AWS service. It has no IAM actions, resource types or condition keys of its own. It uses IAM principals that you create to call other AWS services, such as Amazon Connect, Amazon S3, AWS Secrets Manager, AWS KMS, Amazon Transcribe, Amazon Comprehend, Amazon Kinesis, AWS Step Functions, Amazon EventBridge, Amazon CloudWatch, Amazon EC2 (for VPC network interfaces) and AWS Lambda.

| IAM feature | CTI Adapter support |
|---|---|
| Identity-based policies | Not applicable. You attach identity-based policies to the IAM users and roles that the CTI Adapter uses. |
| Resource-based policies | No. The Lambda stack creates none. Amazon Connect and Amazon S3 add them to functions when you connect them. See [Resource-based policy examples](#resource-based-policy-examples). |
| Policy actions, resources and condition keys | Not applicable |
| ABAC (tags in policies) | Not applicable |
| Temporary credentials | Partial. The Lambda functions use the temporary credentials of their execution roles, and agents who sign in with SAML use temporary credentials from AWS STS (`AssumeRoleWithSAML`) for a role that allows only `connect:GetFederationToken`. The managed package uses the long-term access keys that you store in Named Credentials. |
| Forward access sessions (FAS) | Not applicable |
| Service roles | Yes. The Lambda stack creates execution roles for its functions, two Step Functions roles and an EventBridge role. |
| Service-linked roles | No |

The CTI Adapter uses these principals:

- **Managed package.** Features that call AWS from Salesforce sign their requests as an IAM user that you create. You store that user's access keys in a Salesforce Named Credential, usually `AmazonConnectAPI`. With Global Resiliency, each replica Region has its own Named Credential, by default `AmazonConnectAPI_<region>` with underscores, for example `AmazonConnectAPI_us_west_2`. The package calls the Amazon Connect `ListInstances`, `StartContactRecording`, `StopContactRecording`, `SuspendContactRecording`, `ResumeContactRecording` and `UpdateContactAttributes` operations. `UpdateContactAttributes` is used by the **Update Contact Attributes** CTI Flow block.
- **Salesforce Lambdas.** The stack creates IAM execution roles for the Lambda functions. Some functions share a role. The stack grants access to your S3 buckets, your Amazon Connect instance and your Kinesis stream only for the import features that you turn on. It always grants the Amazon Transcribe and Amazon Comprehend permissions.
- **Salesforce API user.** The Lambda functions call Salesforce as an API user, or as the Run As user of your External Client App with the client credentials flow. This user needs the AC_Administrator permission set. See [Salesforce Lambdas Manual Setup](/docs/lightning/installation/04-salesforce-lambdas-manual-setup).
- **Agents.** Agents sign in to the CCP with your Amazon Connect instance's identity management, or with SAML 2.0 when Salesforce is your identity provider. See [Appendix B: Configuring Salesforce as Your Identity Provider](/docs/lightning/appendices/appendix-b-configuring-salesforce-as-your-identity-provider/01-configuration).
- **Salesforce users.** In Salesforce, the permission sets that the package installs control access. Their API names are AC_Administrator, AC_Manager, AC_Agent, AC_CallRecording, AC_Wisdom (shown as AC_AmazonQ) and AC_DisableEchoCancellation.

To get a high-level view of how other AWS services work with most IAM features, see [AWS services that work with IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_aws-services-that-work-with-iam.html) in the *IAM User Guide*.

### Identity-based policy examples

Identity-based policies determine whether someone can create, access, or delete resources in your AWS account. These actions can also incur costs for your account. Before you configure authentication or authorization for this or any other AWS service, be sure to read and then follow the [Security best practices in IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html).

Grant only the permissions that each principal needs. Use `*` for a resource only when the action does not support resource-level permissions.

**Named Credential IAM user.** Give the IAM user behind each Named Credential only the Amazon Connect actions that the package calls, listed in [How the CTI Adapter works with IAM](#how-the-cti-adapter-works-with-iam). Do not attach `AmazonConnect_FullAccess`. The recording and contact attribute actions support the `contact` resource type. `ListInstances` does not support resource-level permissions, and the package calls it only when Global Resiliency is off. With Global Resiliency, the replica instance keeps the instance ID of the source instance. Add `arn:aws:connect:<replica-region>:<account-id>:instance/<instance-id>/contact/*` as a second resource in the second statement.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "connect:ListInstances",
      "Resource": "*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "connect:StartContactRecording",
        "connect:StopContactRecording",
        "connect:SuspendContactRecording",
        "connect:ResumeContactRecording",
        "connect:UpdateContactAttributes"
      ],
      "Resource": "arn:aws:connect:<region>:<account-id>:instance/<instance-id>/contact/*"
    }
  ]
}
```

**SAML sign-in.** If Salesforce is your identity provider, allow only federation for the signed-in user. With Global Resiliency, add the user ARN of the replica instance as a second resource.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "connect:GetFederationToken",
      "Resource": "arn:aws:connect:<region>:<account-id>:instance/<instance-id>/user/${aws:userid}"
    }
  ]
}
```

**Salesforce credentials secret.** The Lambda stack creates this policy for you. It allows only the actions that the functions need, on your one secret:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["secretsmanager:GetSecretValue", "secretsmanager:PutSecretValue"],
      "Resource": "<SalesforceCredentialsSecretsManagerARN>"
    }
  ]
}
```

Some policies that the Lambda stack creates use `*` in a resource: the CloudWatch Logs actions, including `logs:CreateLogGroup`; `cloudwatch:PutMetricData`, limited by a `cloudwatch:namespace` condition; the Amazon Transcribe `StartTranscriptionJob` and `GetTranscriptionJob` actions; the Amazon Comprehend `Detect*` and `BatchDetect*` actions; and, when **PrivateVpcEnabled** is `true`, the Amazon EC2 network interface actions that Lambda needs to run in your VPC.

### Resource-based policy examples

The Lambda stack v5.29 and later creates no resource-based policies. Amazon Connect and Amazon S3 invoke some functions through resource-based policies that are added when you connect them:

- When you add a function to your Amazon Connect instance in the Amazon Connect console, Amazon Connect adds a resource-based policy to that function. If you add the policy yourself, set the principal to `connect.amazonaws.com`, the source account to your account and the source ARN to your instance ARN. See [Grant Amazon Connect access to your AWS Lambda functions](https://docs.aws.amazon.com/connect/latest/adminguide/connect-lambda-functions.html).
- When you add an S3 trigger to `sfIntervalQueue`, `sfIntervalAgent` or `sfProcessContactLens` in the Lambda console, Lambda adds a resource-based policy that lets Amazon S3 invoke the function. See [Historical Metrics](/docs/lightning/salesforce-lambdas/02-historical-metrics) and [Postcall Contact Lens Import](/docs/lightning/salesforce-lambdas/06-postcall-contact-lens-import).

For an example of these policies, see [Cross-service confused deputy prevention](#cross-service-confused-deputy-prevention).

If you deployed an earlier version with Guided Setup, see [Appendix H: Removing the Guided Setup Resources](/docs/lightning/appendices/appendix-h-restricting-sfexecuteawsservice/01-restricting-sfexecuteawsservice).

### AWS managed policies

The CTI Adapter provides no AWS managed policies. The Lambda stack creates its own customer managed policies.

### Troubleshooting

You can diagnose and fix common issues that you might encounter when working with the CTI Adapter and IAM. For general IAM information and procedures, see [Troubleshooting IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/troubleshoot.html) in the *IAM User Guide*.

- If an agent sees "You do not have authorization to access this API method", check that the agent has a permission set with read access to the AC CTI Adapter object. This check applies to Recording Controls and to the **Update Contact Attributes** CTI Flow block.
- If standard users can open adapter pages that they should not see, remove those page and class permissions from their profiles. See [CTI Adapter Installation Troubleshooting](/docs/lightning/installation/06-adapter-installation-troubleshooting).
- If a Lambda function returns an authentication or access error, check the `SalesforceAuthFailure` and `SalesforceAccessDenied` metrics and the function's CloudWatch log. Then check the values in the credentials secret and the permissions of the Salesforce API user.

### Service roles

The Lambda stack creates execution roles for its functions, a role for each of its two Step Functions state machines, and a role that lets EventBridge start the real-time metrics state machine.

> **Warning:** Changing the permissions for a service role might break CTI Adapter functionality. Edit service roles only when the CTI Adapter documentation provides guidance to do so.

### Using service-linked roles

The CTI Adapter does not create or use a service-linked role. Amazon Connect uses its own service-linked role. See [Use service-linked roles for Amazon Connect](https://docs.aws.amazon.com/connect/latest/adminguide/connect-slr.html).

## Incident response

If you discover a potential security issue in the CTI Adapter, notify AWS Security through the [vulnerability reporting page](https://aws.amazon.com/security/vulnerability-reporting/). Do not create a public GitHub issue.

If you think that a credential is exposed:

- **Credentials secret.** Between the credential reset and the secret update, every Lambda function that calls Salesforce uses the old credentials, including `sfInvokeAPI` calls from your contact flows. In the username-password flow, these failed logins can lock out the API user. Keep that window short:
  1. Disable the `sfRealTimeQueueMetricsCron` EventBridge rule. The function that it starts calls Salesforce several times a minute.
  2. Reset the API user's password and security token, or the consumer secret of your app, and revoke the API user's sessions.
  3. Right away, update `Password` and `AccessToken`, or `ConsumerSecret`, in the secret, and delete the `AuthToken` value.
  4. If the API user is locked out, unlock it in Salesforce Setup.
  5. Turn the rule back on, and check the `SalesforceAuthFailure` metric.
- **Named Credential access keys.** Deactivate the IAM user's access key, create a new one, and update the Named Credential.

## Compliance validation

The CTI Adapter runs in your Salesforce org and in your AWS account. Whether your use of it meets a compliance program depends on your Salesforce configuration, your Amazon Connect configuration and the AWS services in scope.

Our new AWS sign-up experience is not designed for regulated workloads. If you're using our new AWS sign-up experience, but you want to use AWS for regulated workloads, you can [sign up for AWS (advanced)](https://docs.aws.amazon.com/accounts/latest/reference/getting-started.html) or [activate advanced features](https://docs.aws.amazon.com/accounts/latest/reference/activate-advanced-features.html) for your AWS environment.

To learn whether an AWS service is within the scope of specific compliance programs, see [AWS services in Scope by Compliance Program](https://aws.amazon.com/compliance/services-in-scope/) and choose the compliance program that you are interested in. For general information, see [AWS Compliance Programs](https://aws.amazon.com/compliance/programs/).

You can download third-party audit reports using AWS Artifact. For more information, see [Downloading Reports in AWS Artifact](https://docs.aws.amazon.com/artifact/latest/ug/downloading-documents.html).

Your compliance responsibility when using AWS services is determined by the sensitivity of your data, your company's compliance objectives, and applicable laws and regulations. For more information about your compliance responsibility when using AWS services, see [AWS Security Documentation](https://docs.aws.amazon.com/security/).

## Resilience

The AWS global infrastructure is built around AWS Regions, Availability Zones, and partitions. AWS Regions provide multiple physically separated and isolated Availability Zones, which are connected with low-latency, high-throughput, and highly redundant networking. With Availability Zones, you can design and operate applications and databases that automatically fail over between zones without interruption. Availability Zones are more highly available, fault tolerant, and scalable than traditional single or multiple data center infrastructures. A partition is a group of AWS Regions. Each AWS account is scoped to one partition.

For more information about AWS Regions and Availability Zones, see [AWS Global Infrastructure](https://aws.amazon.com/about-aws/global-infrastructure/).

In addition to the AWS global infrastructure, the CTI Adapter offers several features to help support your data resiliency and backup needs.

### Disaster recovery

- The CTI Adapter supports Amazon Connect Global Resiliency. Add each replica instance as an AC Replica Instance record, and create a Named Credential for the replica Region. See [Global Resiliency](/docs/lightning/cti-adapter/16-global-resiliency).
- In the replica Region, deploy the Salesforce Lambdas with their own credentials secret, S3 buckets and Kinesis stream.
- If `sfCTRTrigger` fails to process a batch of contact trace records from the Kinesis stream, it retries the batch up to **CTREventSourceMappingMaximumRetryAttempts** times. The default is 100. After the last retry, Lambda skips the batch, and those contact trace records do not reach Salesforce. The stack sets no failure destination. Set a retention period on the stream that gives you time to replay records.

### Versioning

- You upgrade the managed package by installing a newer version from AppExchange. Test each version in a sandbox first, and read the [Release Notes](/docs/lightning/release-notes).
- You upgrade the Salesforce Lambdas by deploying the new version. See [Upgrading from an Earlier Version](/docs/lightning/installation/05-upgrading-from-an-earlier-version).

### Locking objects

Not applicable. The CTI Adapter creates no storage that supports object locking. To use S3 Object Lock on your recording buckets, configure it on those buckets.

## Infrastructure security

The Salesforce Lambdas run on AWS Lambda, which is protected by AWS global network security. For information about AWS security services and how AWS protects infrastructure, see [AWS Cloud Security](https://aws.amazon.com/security/). To design your AWS environment using the best practices for infrastructure security, see [Infrastructure Protection](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/infrastructure-protection.html) in *Security Pillar AWS Well-Architected Framework*.

- Install the managed package with **Install for Admins Only**. Then assign adapter permission sets to the users who need them. See [Installation](/docs/lightning/installation/01-installation).
- The Lambda functions must reach your Salesforce org over the internet. If you run them in your VPC, give their subnets a route to the internet, for example through a NAT gateway. They also need to reach the AWS services that they call, through that route or through VPC endpoints. See [Internetwork traffic privacy](#internetwork-traffic-privacy).

## Configuration and vulnerability analysis

Configuration and IT controls are a shared responsibility between AWS and you. For more information, see the AWS [shared responsibility model](https://aws.amazon.com/compliance/shared-responsibility-model/).

- AWS releases fixes as new versions of the managed package and of the Salesforce Lambdas. The [Release Notes](/docs/lightning/release-notes) list each version and any action that you must take. Check them regularly.
- A deployed Lambda stack keeps its code, runtime and libraries until you deploy a newer version. Version v5.29 uses the Python 3.12 runtime. Upgrade the Salesforce Lambdas when a new version is released, and before the runtime reaches end of support.

## Cross-service confused deputy prevention

The confused deputy problem is a security issue where an entity that doesn't have permission to perform an action can coerce a more-privileged entity to perform the action. In AWS, cross-service impersonation can result in the confused deputy problem. Cross-service impersonation can occur when one service (the *calling service*) calls another service (the *called service*). The calling service can be manipulated to use its permissions to act on another customer's resources in a way it should not otherwise have permission to access. To prevent this, AWS provides tools that help you protect your data for all services with service principals that have been given access to resources in your account. For more information, see [Cross-service confused deputy prevention](https://docs.aws.amazon.com/IAM/latest/UserGuide/confused-deputy.html#cross-service-confused-deputy-prevention) in the *IAM User Guide*.

- The managed package calls AWS directly as your IAM user, not through an AWS service principal.
- Amazon Connect and Amazon S3 invoke Lambda functions through resource-based policies. See [Resource-based policy examples](#resource-based-policy-examples). Check that each of these policies includes the `aws:SourceArn` condition, set to your instance or bucket ARN, and the `aws:SourceAccount` condition, set to your account ID. For example, a policy that lets your recording bucket invoke `sfProcessContactLens`:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "s3.amazonaws.com" },
      "Action": "lambda:InvokeFunction",
      "Resource": "arn:aws:lambda:<region>:<account-id>:function:<sfProcessContactLens function name>",
      "Condition": {
        "ArnLike": { "aws:SourceArn": "arn:aws:s3:::<recording bucket name>" },
        "StringEquals": { "aws:SourceAccount": "<account-id>" }
      }
    }
  ]
}
```

## Security best practices

The CTI Adapter provides a number of security features to consider as you develop and implement your own security policies. The following best practices are general guidelines and don't represent a complete security solution. Because these best practices might not be appropriate or sufficient for your environment, treat them as helpful considerations rather than prescriptions.

### Detective

- **Lower the log level in production.** At the default `INFO` level, the Lambda functions write the events that they receive, and their Salesforce requests and responses, to CloudWatch Logs. These can include contact data. Set **LambdaLoggingLevel** to `WARNING` or higher in production. At `WARNING` and higher, error messages can still include contact IDs and request data.
- **Set log retention.** The stack does not create log groups. Lambda creates them on first use, with no expiry. Set a retention period that matches your data policy on each function's log group.
- **Alarm on failures.** Create CloudWatch alarms on the `SalesforceAuthFailure`, `SalesforceAccessDenied` and `SecretsManagerLimitExceeded` metrics, with the `StackName` dimension. The Lambda functions publish them in the `AmazonConnectSalesforceLambda` namespace, only when an error occurs, so treat missing data as not breaching. When **MonitoringDashboardEnabled** is `true`, the default, the stack also creates a CloudWatch dashboard that graphs two of these metrics: `SalesforceAuthFailure` and `SecretsManagerLimitExceeded`.
- **Monitor API activity.** Use AWS CloudTrail to monitor calls made with the access keys in your Named Credentials and by the Lambda roles. Watch for `GetSecretValue` calls on the credentials secret by any other principal.
- **Monitor Salesforce changes.** Use the Salesforce Setup Audit Trail to watch for changes to the adapter's permission sets and Named Credentials.
- **Limit Salesforce debug logs.** Limit who can turn on Salesforce debug logs, because adapter Apex can write request and response data to them.

### Preventative

- **Use MFA in Salesforce.** Require multi-factor authentication or single sign-on for Salesforce administrators and for users who have the AC_Administrator permission set. This protects the users who can change the adapter's configuration.
- **Remove the Guided Setup resources.** Guided Setup is retired. If you used it, remove its resources in the order in [Appendix H](/docs/lightning/appendices/appendix-h-restricting-sfexecuteawsservice/01-restricting-sfexecuteawsservice): upgrade the CTI Adapter to v5.34 or later, deactivate the setup user's access keys and detach its policy, upgrade the Salesforce Lambdas to v5.29 or later, and then delete the setup IAM user, its access keys and each `ExecuteAwsService` Named Credential. This removes AWS access that your integration no longer needs.
- **Use the client credentials flow.** Use `client_credentials` authentication for the Lambda functions instead of the username-password flow. See [Client Credentials Migration](/docs/lightning/salesforce-lambdas/07-client-credentials-migration). After the migration, the secret still holds the `Password` value so that you can roll back. When you no longer need to roll back, remove it and reset the API user's password.
- **Limit who can use `sfInvokeAPI`.** Contact flows that call `sfInvokeAPI` can create, read, update and delete Salesforce records as the API user. Treat permission to edit Amazon Connect flows, and to invoke `sfInvokeAPI`, as access to Salesforce data, and limit both. The setup guide creates the API user's profile from **System Administrator**. After you test your flows, remove from that profile the access to objects that your flows do not use. Keep the AC_Administrator permission set on the API user.
- **Turn off the features that you do not use.** Set each import feature parameter to `false` if you do not use it. The stack then does not grant that feature's S3, Amazon Connect or Kinesis permissions.
- **Give least access in Salesforce.** Give each user only the adapter permission set that their role needs. Give AC_Administrator only to administrators and to the Salesforce API user of the Lambda functions.
- **Restrict record access.** Review the organization-wide defaults of the adapter's custom objects. See [Data that the CTI Adapter stores and processes](#data-that-the-cti-adapter-stores-and-processes).
