# Monitor instances with Cloud Monitoring

Source: https://berlin.devsitetest.how/spanner/docs/monitoring-cloud
Last updated: 2026-12-03

Some or all of the information on this page might not apply to Google Cloud Dedicated. See [Differences from Google Cloud](/spanner/docs/tpc-differences) for more details.














- 





[

Home

](https://berlin.devsitetest.how/)






- 








[

Documentation

](https://berlin.devsitetest.how/docs)






- 








[

Databases

](https://berlin.devsitetest.how/docs/databases)






- 








[

Spanner

](https://berlin.devsitetest.how/spanner/docs)






- 








[

Guides

](https://berlin.devsitetest.how/spanner/docs/create-query-database-console)












# Monitor instances with Cloud Monitoring 
















This document describes how to use the Cloud Monitoring console to monitor
your Spanner instances.

The Cloud Monitoring console provides several monitoring tools for
Spanner:

- A *curated dashboard*, which shows pre-made charts for your
Spanner resources

- *Custom charts*, including
[ad-hoc charts in the Metrics Explorer](/monitoring/charts/metrics-explorer)
as well as [charts in custom dashboards](/monitoring/charts)

- *Alerts*, which notify you if a metric exceeds a threshold that you specify

If you prefer to monitor Spanner programmatically, use the [Cloud
Client Libraries for Cloud Monitoring](/monitoring/docs/reference/libraries) to
retrieve metrics.

## Use the Cloud Monitoring curated dashboard

Cloud Monitoring provides you with a curated dashboard that summarizes key
information about your Spanner instances, including:

- *Incidents*: User-created monitoring alerts that are open, active, or
resolved

- *Events*: A list of Spanner [audit logs](/spanner/docs/logs) (if
enabled and available)

- *Instances*: A high-level summary of your Spanner instances,
including [compute capacity](/spanner/docs/compute-capacity), database count, and instance health

- *Aggregated charts* of throughput and storage use

To view the Spanner dashboard, do the following:

- 

In the Google Cloud Dedicated console, select **Monitoring**, or use the following button:

[Go to Monitoring](https://console.cloud.berlin-build0.goog/monitoring) 

- 

If **Resources** is shown in the navigation pane, then select **Resources**
and then select **Cloud Spanner**. Otherwise, select **Dashboards** and then
select the dashboard named **Cloud Spanner**.

### View instance and database details

When you open the curated dashboard for Spanner, it shows
aggregated data for all of your instances. You can view more details about a
specific instance by clicking the instance's name under **Instances**.

The dashboard displays information such as instance metadata, databases in the
instance, and charts of various metrics broken down by region.

From the instance dashboard page, you can also see charts for a specific
database in the instance:

- 

On the right-hand side, above the instance metrics charts, click **Database
metrics**.

- 

In the **Select a breakdown** drop-down list, select the database that you
want to examine.

The Cloud Monitoring console displays charts for the database.

## Create custom charts for Spanner metrics

You can use Cloud Monitoring to create custom charts for
Spanner metrics. You can use the Metrics Explorer to create
temporary, ad-hoc charts, or you can create charts that appear on custom
dashboards.

In particular, Cloud Monitoring lets you create a custom chart that shows
whether two or more metrics are correlated with each other. For example, you can
check for a correlation between [CPU utilization](/spanner/docs/cpu-utilization) and
[latency](/spanner/docs/latency-guide) in a Spanner instance, which might indicate
that your instance needs more [compute capacity](/spanner/docs/compute-capacity) or that some of your
queries are causing high CPU utilization.

To get started with this example, follow these steps:

- 

In the Google Cloud Dedicated console, select **Monitoring**, or use the following button:

[Go to Monitoring](https://console.cloud.berlin-build0.goog/monitoring) 

- 

If **Metrics Explorer** is shown in the navigation pane, select it.
Otherwise, select **Resources** and then select **Metrics Explorer**.

- 

Click the **View options** tab, then select the **Log scale on Y-axis**
checkbox. This option helps you compare multiple metrics when one metric has
much larger values than the others.

- 

In the drop-down list above the right pane, select **Line**.

- 

Click the **Metrics** tab. You can now add metrics to the chart.

To add latency metrics to the chart, follow these steps:

- In the **Find resource type and metric** box, enter the value
`spanner.googleapis.com/api/request_latencies`, then click the row that
appears below the box.

- In the **Filter** box, enter the value `instance_id`, then enter the
instance ID you want to examine and click **Apply**.

- In the **Aggregator** drop-down list, click **max**.

- 

Optional: Change the latency percentile:

- Click **Show advanced options**.

- Click the **Aligner** drop-down list, then click the latency percentile
that you want to view.

In most cases, you should look at either the 50th percentile latency, to
understand the typical amount of latency, or the 99th percentile
latency, to understand the latency for the slowest 1% of requests.

To add CPU utilization metrics to the chart, follow these steps:

- Click ** add Add metric**.

- In the **Find resource type and metric** box, enter the value
`spanner.googleapis.com/instance/cpu/utilization`, then click the row that
appears below the box.

- In the **Filter** box, enter the value `instance_id`, then enter the
instance ID you want to examine and click **Apply**.

- In the **Aggregator** drop-down list, click **max**.

You now have a chart that shows the CPU utilization and latency metrics for a
Spanner instance. If both metrics are higher than expected at the
same time, you can
[take additional steps to correct the issue](/spanner/docs/latency-metrics).

For more information about creating custom charts, see the [Cloud Monitoring
documentation](/monitoring/charts).

## Create alerts for Spanner metrics

When you create a Spanner [instance](/spanner/docs/instances), you choose the
[compute capacity](/spanner/docs/compute-capacity) for the instance. As the instance's workload changes,
Spanner does not automatically adjust compute capacity of the
instance. As a result, you need to set up several alerts to ensure that the
instance stays within the
[recommended maximums for CPU utilization](/spanner/docs/cpu-utilization#recommended-max) and the
[recommended limit for storage](/spanner/docs/limits).

The following examples show how to set up alerting policies for some
Spanner metrics. For a full list of available metrics, see [metrics
list for Spanner](/monitoring/api/metrics_gcp_p_z#gcp-spanner).




### High-priority CPU 





To create an alerting policy that triggers when your high priority cpu utilization for
[Spanner](/spanner/docs) is above a recommended threshold,
use the following settings.



#### Steps to create an [alerting policy](/monitoring/alerts/using-alerting-ui#create-policy).



To create an alerting policy, do the following:




- 

In the Google Cloud Dedicated console, go to the
*notifications* **Alerting** page:


[Go to **Alerting**](https://console.cloud.berlin-build0.goog/monitoring/alerting)

If you use the search bar to find this page, then select the result whose subheading is
**Monitoring**.


- If you haven't created your notification channels and if you want to be notified, then click
**Edit Notification Channels** and add your notification channels. Return to the
**Alerting** page after you add your channels.

- From the **Alerting** page, select **Create policy**.

- To select the resource, metric, and filters, expand the **Select a metric** menu and
then use the values in the **New condition** table:



- Optional: To limit the menu to relevant entries, enter the resource or
metric name in the filter bar. 

- Select a **Resource type**. For example, select **VM instance**.

- Select a **Metric category**. For example, select **instance**.

- Select a **Metric**. For example, select **CPU Utilization**.

- Select **Apply**.




- Click **Next** and then configure the alerting policy trigger.
To complete these fields, use the values in the **Configure alert trigger** table.


- Click **Next**.

- 

Optional: To add notifications to your alerting policy, click
**Notification channels**. In the dialog, select one or more notification
channels from the menu, and then click **OK**.



To be notified when alerts are opened and closed, check
**Notify on alert closure**. By default, notifications are sent only when
alerts are opened.



- Optional: Update the **Alert autoclose duration**. This field determines when
Monitoring closes alerts in the absence of metric data.

- Optional: Click **Documentation**, and then add any information that you
want included in a notification message.

- Click **Alert name** and enter a name for the alerting policy.

- Click **Create Policy**.






| 
**New condition**
Field | 

Value | 
|



| 
**Resource and Metric** | 
In the **Resources** menu, select **Spanner Instance**.

In the **Metric categories** menu, select **Instance**.

In the **Metrics** menu, select **CPU Utilization by priority**.

(The metric.type is `spanner.googleapis.com/instance/cpu/utilization_by_priority`).
| 
|

| 
**Filter** | 
`instance_id = YOUR_INSTANCE_ID `

`priority = high`
| 
|

| 
**Across time series

Time series group by** | 
`location` for multi-region instances; 

leave it blank for regional instances.
| 
|

| 
**Across time series

Time series aggregation** | 
`sum`

|

| 
**Rolling window** | 
`10 m`

|

| 
**Rolling window function** | 
`mean` | 
|





| 
**Configure alert trigger**
Field | 

Value | 
|



| 
**Condition type** | 
`Threshold` | 
|

| 
**Alert trigger** | 
`Any time series violates` | 
|

| 
**Threshold position** | 
`Above threshold` | 
|

| 
**Threshold value** | 
`45%` for multi-region instances; 

`65%` for regional instances.
| 
|

| 
**Retest window** | 
`10 minutes` | 
|







### 24 hour rolling average CPU 





To create an alerting policy that triggers when the 24 hour rolling average of your cpu
utilization for [Spanner](/spanner/docs) is above a recommended threshold,
use the following settings.



#### Steps to create an [alerting policy](/monitoring/alerts/using-alerting-ui#create-policy).



To create an alerting policy, do the following:




- 

In the Google Cloud Dedicated console, go to the
*notifications* **Alerting** page:


[Go to **Alerting**](https://console.cloud.berlin-build0.goog/monitoring/alerting)

If you use the search bar to find this page, then select the result whose subheading is
**Monitoring**.


- If you haven't created your notification channels and if you want to be notified, then click
**Edit Notification Channels** and add your notification channels. Return to the
**Alerting** page after you add your channels.

- From the **Alerting** page, select **Create policy**.

- To select the resource, metric, and filters, expand the **Select a metric** menu and
then use the values in the **New condition** table:



- Optional: To limit the menu to relevant entries, enter the resource or
metric name in the filter bar. 

- Select a **Resource type**. For example, select **VM instance**.

- Select a **Metric category**. For example, select **instance**.

- Select a **Metric**. For example, select **CPU Utilization**.

- Select **Apply**.




- Click **Next** and then configure the alerting policy trigger.
To complete these fields, use the values in the **Configure alert trigger** table.


- Click **Next**.

- 

Optional: To add notifications to your alerting policy, click
**Notification channels**. In the dialog, select one or more notification
channels from the menu, and then click **OK**.



To be notified when alerts are opened and closed, check
**Notify on alert closure**. By default, notifications are sent only when
alerts are opened.



- Optional: Update the **Alert autoclose duration**. This field determines when
Monitoring closes alerts in the absence of metric data.

- Optional: Click **Documentation**, and then add any information that you
want included in a notification message.

- Click **Alert name** and enter a name for the alerting policy.

- Click **Create Policy**.






| 
**New condition**
Field | 

Value | 
|



| 
**Resource and Metric** | 
In the **Resources** menu, select **Spanner Instance**.

In the **Metric categories** menu, select **Instance**.

In the **Metrics** menu, select **Smoothed CPU utilization**.

(The metric.type is `spanner.googleapis.com/instance/cpu/smoothed_utilization`).
| 
|

| 
**Filter** | 
`instance_id = YOUR_INSTANCE_ID ` | 
|

| 
**Across time series

Time series aggregation** | 
`sum`

|

| 
**Rolling window** | 
`10 m`

|

| 
**Rolling window function** | 
`mean` | 
|





| 
**Configure alert trigger**
Field | 

Value | 
|



| 
**Condition type** | 
`Threshold` | 
|

| 
**Alert trigger** | 
`Any time series violates` | 
|

| 
**Threshold position** | 
`Above threshold` | 
|

| 
**Threshold** | 
`90%`
| 
|

| 
**Retest window** | 
`10 minutes` | 
|







### Storage 





To create an alerting policy that triggers when your storage for your
[Spanner](/spanner/docs) instance is above a recommended threshold,
use the following settings.



#### Steps to create an [alerting policy](/monitoring/alerts/using-alerting-ui#create-policy).



To create an alerting policy, do the following:




- 

In the Google Cloud Dedicated console, go to the
*notifications* **Alerting** page:


[Go to **Alerting**](https://console.cloud.berlin-build0.goog/monitoring/alerting)

If you use the search bar to find this page, then select the result whose subheading is
**Monitoring**.


- If you haven't created your notification channels and if you want to be notified, then click
**Edit Notification Channels** and add your notification channels. Return to the
**Alerting** page after you add your channels.

- From the **Alerting** page, select **Create policy**.

- To select the resource, metric, and filters, expand the **Select a metric** menu and
then use the values in the **New condition** table:



- Optional: To limit the menu to relevant entries, enter the resource or
metric name in the filter bar. 

- Select a **Resource type**. For example, select **VM instance**.

- Select a **Metric category**. For example, select **instance**.

- Select a **Metric**. For example, select **CPU Utilization**.

- Select **Apply**.




- Click **Next** and then configure the alerting policy trigger.
To complete these fields, use the values in the **Configure alert trigger** table.


- Click **Next**.

- 

Optional: To add notifications to your alerting policy, click
**Notification channels**. In the dialog, select one or more notification
channels from the menu, and then click **OK**.



To be notified when alerts are opened and closed, check
**Notify on alert closure**. By default, notifications are sent only when
alerts are opened.



- Optional: Update the **Alert autoclose duration**. This field determines when
Monitoring closes alerts in the absence of metric data.

- Optional: Click **Documentation**, and then add any information that you
want included in a notification message.

- Click **Alert name** and enter a name for the alerting policy.

- Click **Create Policy**.






| 
**New condition**
Field | 

Value | 
|



| 
**Resource and Metric** | 
In the **Resources** menu, select **Spanner Instance**.

In the **Metric categories** menu, select **Instance**.

In the **Metrics** menu, select **Storage used**.

(The metric.type is `spanner.googleapis.com/instance/storage/utilization`).
| 
|

| 
**Filter** | 
`instance_id = YOUR_INSTANCE_ID ` | 
|

| 
**Across time series

Time series aggregation** | 
`sum`

|

| 
**Rolling window** | 
`10 m`

|

| 
**Rolling window function** | 
`max` | 
|





| 
**Configure alert trigger**
Field | 

Value | 
|



| 
**Condition type** | 
`Threshold` | 
|

| 
**Condition triggers if** | 
`Any time series violates` | 
|

| 
**Threshold position** | 
`Above threshold` | 
|

| 
**Threshold value** | 

You don't need to set a specific threshold for the maximum storage per node. However, we recommended
that you set up an alert for when you are approaching the maximum storage limit. To learn more, see
[Storage utilization metrics](/spanner/docs/storage-utilization#recommended-max).

| 
|

| 
**Retest window** | 
`10 minutes` | 
|







## Monitor metrics for geo-partitioned databases

If you use [geo-partitioning](/spanner/docs/geo-partitioning), then you can
monitor resources such as data placements and instance partitions.

### View placement quotas, limits, and utilization metrics

You can view storage utilization and row placement utilization values
on the **Instance partitions** page of the Google Cloud Dedicated console.

- 

In the Google Cloud Dedicated console, go to the **Spanner Instances** page.

[Go to Instances](https://console.cloud.berlin-build0.goog/spanner/instances) 

- 

Select an instance.

- 

In the navigation menu, click **Instance partitions**. On the **Instance
partitions** page, you can view the **Storage utilization** and **Row
placement utilization** values.

### View instance partition details

Spanner provides several metrics to help you monitor your
instance partitions. After you've created an additional partition, you see an
additional filter for **Instance partitions** on the **System insights** page in
the Google Cloud Dedicated console. The default selection is to show metrics for all
instance partitions. You can filter the metrics for a specific instance
partition.

To see metrics for a specific instance partition:

- 

In the Google Cloud Dedicated console, go to the **Spanner Instances** page.

[Go to Instances](https://console.cloud.berlin-build0.goog/spanner/instances) 

- 

Select an instance.

- 

In the navigation menu, click **System insights**.

- 

Select the partition.

- 

Optional: Specify metric types in the filter menu.

To view resource metrics for a specific partition, you can filter using the
`instance_config` label in the Metrics Explorer. The following
Spanner metrics support grouping by instance partition using this
label:

- `instance/backup/used_bytes`

- `instance/cpu/smoothed_utilization`

- `instance/cpu/utilization`

- `instance/cpu/utilization_by_operation_type`

- `instance/cpu/utilization_by_priority`

- `instance/leader_percentage_by_region`

- `instance/node_count`

- `instance/placement_row_limit`

- `instance/placement_row_limit_per_processing_unit`

- `instance/placement_rows`

- `instance/processing_units`

- `instance/storage/limit_bytes`

- `instance/storage/limit_bytes_per_processing_unit`

- `instance/storage/used_bytes`

- `instance/storage/utilization`

### Monitor a partition with a custom query

To build a custom query to monitor your partition through Metrics Explorer:

- 

In the Google Cloud Dedicated console, go to the **Metrics Explorer** page.

[Go to Metrics Explorer](https://console.cloud.berlin-build0.goog/projectselector/monitoring/metrics-explorer?supportedpurview=project,folder,organizationId)

- 

Filter the metrics that you want to view:

- In the **Metric** field, choose a Spanner resource metric to
query (for example,
[`spanner.googleapis.com/instance/node_count`](http://spanner.googleapis.com/instance/node_count)).

- Specify any filters that you need using the **Filter** field.

- To group metrics by each partition in your instance, in the
**Aggregation** field, select **Sum** for the `instance_config` value.
Optionally, you can add other grouping labels.

### Monitor latency for geo-partitioning

You can monitor latency for your geo-partitioned database by viewing metrics for
partitions and read request latency. You can also view
[transaction statistics](/spanner/docs/introspection/transaction-statistics#table_schema)
and [lock statistics](/spanner/docs/introspection/lock-statistics) to investigate performance
issues.

To learn about choosing the right index for latency optimization, see
[General guidelines for choosing an index type for optimal latency](/spanner/docs/index-geo-partitioning#choose-index-latency).

To identify the high-level components involved in a Spanner
request and how each component can affect latency, see
[Latency points in a Spanner request](/spanner/docs/latency-points).

You can also use
[Spanner trace collection](/spanner/docs/tracing-overview)
with OpenTelemetry to help you understand and debug latency issues.

## What's next

- Understand the [CPU utilization](/spanner/docs/cpu-utilization) and [latency](/spanner/docs/latency-guide)
metrics for Spanner.

- [Use the Google Cloud Dedicated console](/spanner/docs/monitoring-console) to get a quick view of
the most important metrics for your instance.

- Learn more about [Cloud Monitoring](/monitoring/docs).