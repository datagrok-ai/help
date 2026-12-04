---
title: "Secrets Managers"
mdx:
  format: mdx
sidebar_position: 2
description: Configure Datagrok connections to AWS and GCP secrets managers to supply credentials for other connections.
keywords:
  - secrets manager
  - aws secrets manager
  - google secret manager
  - credential vault
  - iam credentials
  - service account key
  - connection credentials
---

# Secrets Managers

Datagrok supports secure connections to **AWS** and **GCP**, allowing you to:

- Access cloud services such as **BigQuery**, **S3**, and **Athena**.
- Configure log exports to **CloudWatch** or **Google Cloud Logging**.
- Securely provide credentials for other Datagrok connections by fetching them from the respective secrets manager.

> **Note:** To create or edit these connections, you need the **Create Security Connection** [global permission](access-control.md#global-permissions).

---

## AWS Connection

Datagrok supports three authentication methods for AWS:

1. **IAM credentials** – Manually provide an **Access Key ID** and **Secret Access Key**.
2. **Task role credentials** – When Datagrok is running on **EC2** or **ECS/Fargate**, it can fetch temporary credentials automatically from the IAM role assigned to the environment.
    - **EC2:** Credentials are retrieved from the Instance Metadata Service (IMDS).
    - **ECS/Fargate:** Credentials are fetched from the task role endpoint.
3. **Database IAM** – The platform's role signs IAM authentication tokens for PostgreSQL connections, such as
   Amazon RDS. The connection lists the database endpoints and database users it may sign tokens for. Setting
   it up needs the **Admin System Connections** [global permission](access-control.md#global-permissions).

### Creating an AWS Connection

1. Navigate to **Platform → Credentials → AWS**.
2. Right-click the provider and select **Add connection...**.
3. Select the **Authentication Method**.
4. Fill in the required fields and **save** the connection.

### Using an AWS Connection

The IAM or task role used by Datagrok must have the necessary permissions for the resources you intend to use, such as:

- **Athena:** `athena:*`, `s3:*`, and `glue:*` (for the Data Catalog).
- **Logging:** `logs:CreateLogGroup`, `logs:CreateLogStream`, `logs:PutLogEvents`.

#### As credentials provider for Athena

1. Navigate to **Databases → Athena**.
2. Right-click the provider and select **Add connection...**.
3. Set **Credentials** to the AWS connection you created, then complete the remaining parameters.
4. (Optional) Specify a **Secret name**. Datagrok will fetch the credentials object from [AWS Secrets Manager](https://docs.aws.amazon.com/secretsmanager/latest/userguide/introduction.html) using this **AWS** connection.

#### As credentials provider for PostgreSQL (Database IAM)

1. Create an AWS connection with the **Database IAM** method. Set **Region**, list the endpoints in **Allowed Endpoints**
   (`host[:port]`, where `*` matches one DNS label), and the database users in **Allowed Db Users**.
2. In the PostgreSQL connection, turn on SSL and set **Credentials** to that AWS connection.

Datagrok signs a token only for the connection's own host, port and login, and only when they are on the lists.

#### For logs export to CloudWatch

1. Navigate to **Browse** > **Platform** > **Health** > **Log settings** and click **+** in the **Endpoints** header.
2. In **Cloud**, select **Amazon CloudWatch** and choose the AWS connection in the **Connection** field.
3. Tick the endpoint in a log group's **Save to** ([Export logs](../audit/audit.md#export-logs)).

---

## GCP Connection

Datagrok supports two authentication methods for GCP:

1. **Service account key** – Upload a JSON key file for a GCP service account.
2. **Service account impersonation** – Provide a **Service Account Email**. If Datagrok runs under a service account with the **Service Account Token Creator** role, it can impersonate the specified account.

### Creating a GCP Connection

1. Navigate to **Platform → Credentials → GCP**.
2. Right-click the provider and select **Add connection...**.
3. Select the **Authentication Method**.
4. Fill in the required fields and **save** the connection.

### Using a GCP Connection

The service account (or impersonated account) must have the necessary permissions:

- **BigQuery:** `roles/bigquery.dataViewer` (dataset access).
- **Logging:** `roles/logging.logWriter` (permission to write logs).

#### As credentials provider for BigQuery

1. Navigate to **Databases → BigQuery**.
2. Right-click the provider and select **Add connection...**.
3. Set **Credentials** to the GCP connection you created, then complete the remaining parameters.
4. (Optional) Specify a **Secret name**. Datagrok will fetch the credentials object from [Google Secret Manager](https://cloud.google.com/security/products/secret-manager) using this **GCP** connection.

#### For logs export to Google Cloud Logging

1. Navigate to **Browse** > **Platform** > **Health** > **Log settings** and click **+** in the **Endpoints** header.
2. In **Cloud**, select **Google Cloud Logging** and choose the GCP connection in the **Connection** field.
3. Tick the endpoint in a log group's **Save to** ([Export logs](../audit/audit.md#export-logs)).

---

See also:

* [Data connection](../../access/access.md#data-connection)
* [Adding connection](../../access/databases/databases.md#adding-connection)
