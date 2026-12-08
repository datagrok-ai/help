---
title: "Export logs to Amazon CloudWatch"
description: Configure log endpoints and log groups to send Datagrok logs to Amazon CloudWatch, Google Cloud Logging, or any OpenTelemetry (OTLP) collector.
keywords:
  - cloudwatch logging
  - log groups
  - aws log groups
  - opentelemetry
  - centralized logging
---

Datagrok can send logs to [Amazon CloudWatch](https://aws.amazon.com/cloudwatch/) through an endpoint in the log
settings. The same settings also send logs to Google Cloud Logging or to any OpenTelemetry (OTLP) collector.

Datagrok sends events to each destination as they are posted. Events don't need to be saved to the database first.

Without a connection, Datagrok authenticates with the instance role and creates the log group and stream if they don't
exist. With a connection, create the log group and stream in CloudWatch first.

## To create a connection to AWS

A connection is optional. Without one, Datagrok authenticates with the instance role.

  1. Go to **Browse** > **Databases**.

  2. Right-click the **AWS** data source and select **New connection...**.

  3. Fill the form with the region and credentials of the IAM user that has [PutLogEvents](https://docs.aws.amazon.com/AmazonCloudWatchLogs/latest/APIReference/API_PutLogEvents.html) permission.

## To add a CloudWatch endpoint

1. Go to **Browse** > **Platform** > **Health** > **Log settings**.
2. In the **Endpoints** header, click **+**. A new endpoint appears.
3. Set **Cloud** to **Amazon CloudWatch**, then fill in **Log Group** and **Stream**. Optionally, give the endpoint a
   **Name** and choose a **Connection**.
4. Under **Log groups**, open the group whose records you want to send, for example **Errors and warnings**, or
   click **+** in the header for a new group. In **Save to**, tick the endpoint.
5. Click **Save**.

![Adding a CloudWatch endpoint in Log settings](./log-export-cw.gif "Export logs to CloudWatch")

To send different records to different CloudWatch log groups, streams, or clouds, add an endpoint for each and tick
each one in its own log group. A group picks its records by **Levels**, **Who**, and an optional **Filter**.
For **Google Cloud Logging**, set **Log Name** and a connection. For **OpenTelemetry (OTLP)**, set **Endpoint** and **Auth**.
To send alert records and the heartbeat, add a group of kind **Alerts** and tick the endpoint in its **Save to**.
For every setting, see [Export logs](../../../../govern/audit/audit.md#export-logs).

:::note

On a platform-managed instance, the **Endpoints** section is hidden. The deployment owns the destinations.

:::

## To stop sending logs

To pause an endpoint without deleting it, turn off **Enabled** in its block. To delete it, click the trash icon
(**Delete this endpoint**). To stop one group from sending, untick the endpoint in its **Save to**.
