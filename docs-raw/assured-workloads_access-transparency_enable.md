# Verify that Access Transparency is enabled

Source: https://berlin.devsitetest.how/assured-workloads/access-transparency/docs/enable
Last updated: 2026-12-10

- 





[

Home

](https://berlin.devsitetest.how/)






- 








[

Access Transparency

](https://berlin.devsitetest.how/assured-workloads/access-transparency/docs)






- 








[

Guides

](https://berlin.devsitetest.how/assured-workloads/access-transparency/docs/overview)



























# Verify that Access Transparency is enabled



Access Transparency is a default security control for every Google Cloud Dedicated in Germany
organization, so you don't need to enable it. You can confirm its status for
your organization on the **Settings** page in
**IAM & Admin** in the Google Cloud Dedicated console. You
might need to confirm this status to provide evidence for an audit.

## Before you begin


































To get the permissions that
you need to verify that Access Transparency is enabled,

ask your administrator to grant you the
[Access Transparency Admin ](/iam/docs/roles-permissions/axt#axt.admin) (`roles/axt.admin`) IAM role on your organization.






For more information about granting roles, see [Manage access to projects, folders, and organizations](/iam/docs/granting-changing-revoking-access).









You might also be able to get
the required permissions through [custom
roles](/iam/docs/creating-custom-roles) or other [predefined
roles](/iam/docs/roles-overview#predefined).









To check which roles you have, go to the **IAM** page in the
Google Cloud Dedicated console, select your organization in the resource selector, and
find your principal in the list.

[Go to IAM](https://console.cloud.berlin-build0.goog/iam-admin/iam) 

## Check Access Transparency status

- 

In the Google Cloud Dedicated console, go to the
**IAM & Admin  > Settings** page.

[Go to Settings](https://console.cloud.berlin-build0.goog/iam-admin/settings) 

- 

On the Google Cloud Dedicated console toolbar, click the resource selector, and then
select your organization or any project in the organization.

- 

In the **Access Transparency** section, confirm that Access Transparency is
enabled for your organization.