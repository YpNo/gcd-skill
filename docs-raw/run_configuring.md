# Configure Cloud Run services

Source: https://berlin.devsitetest.how/run/docs/configuring
Last updated: 2026-12-18

Some or all of the information on this page might not apply to Google Cloud Dedicated. See [Differences from Google Cloud](/run/docs/tpc-differences) for more details.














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

Application hosting

](https://berlin.devsitetest.how/docs/application-hosting)






- 








[

Cloud Run

](https://berlin.devsitetest.how/run/docs)






- 








[

Guides

](https://berlin.devsitetest.how/run/docs/overview/what-is-cloud-run)












# Configure Cloud Run services 

















This page provides an overview of the configuration options for
Cloud Run services. In the [Google Cloud Dedicated console](https://console.cloud.berlin-build0.goog/run),
these settings are available when you click
**Edit advanced configuration** while deploying a new service. The same
tabs are available on the service details page after the service is created,
so you can view and update the configuration inline at any time.

Some configuration settings require additional permissions or enabling APIs,
and some additional settings appear if you select GitHub or Functions as your
deployment option.

## Deployment settings

The **Deployment settings** tab is the landing tab. Use it to set the service
name, region, and custom URLs. For repository or function deployments, you can
also set deployment settings. These are the same inputs shown on the initial
service creation page.

## Containers

You can customize your container by configuring the following settings in the
**Containers** tab.

### Container settings

Configure the following settings in the **Container settings** section.

- **Container port:** Specify the port you want requests to be sent to. The
default value is `8080`. For Cloud Run services,
Cloud Run injects the `PORT` environment variable into the
container. If you deploy multiple containers to a service, this is the
ingress container. See [Configure the container port for a service](/run/docs/configuring/services/containers#configure-port).

- **Commands and arguments**: [Configure entrypoint and arguments for services](/run/docs/configuring/services/containers#configure-entrypoint-services) if you want to override the image's defaults.

- **Memory**: Specify the amount of
[memory](/run/docs/configuring/services/memory-limits) for your service.

- **CPU**: Specify the amount of
[CPU](/run/docs/configuring/services/cpu) for your service.

- **Ephemeral disk**: Specify the amount of
[ephemeral disk](/run/docs/configuring/services/ephemeral-disk) for your
service. This disk persists only for the duration of your instance.

- **GPU**: If you need to host AI workloads, such as inference models and
model training, you can configure Cloud Run services with
[GPUs](/run/docs/configuring/services/gpu).

- **Health checks**: Configure three types of health check probes. The
startup probe determines when the container is ready to accept traffic,
the liveness probe determines whether to restart the container, and the
readiness probe (Preview) determines when an instance in your
Cloud Run service should serve traffic. Learn more about
[container health checks](/run/docs/configuring/healthchecks).

### Variables & Secrets

Configure the following settings in the **Variables & Secrets** section.

- **Environment variables**: Create key-value pairs for use with your
Cloud Run service. See
[Configure environment variables for services](/run/docs/configuring/services/environment-variables).

- **Secrets**: Use
[Secret Manager](/secret-manager/docs#docs) with your
Cloud Run to securely store API keys, passwords, and other
sensitive information. See
[Configure secrets](/run/docs/configuring/services/secrets).

### Volumes

Cloud Run volume mounts lets you access shared data stored in a
local file system, such as a storage bucket or file server content, from your
container. You can mount a
[Cloud Storage bucket](/run/docs/configuring/services/cloud-storage-volume-mounts),
an [NFS share](/run/docs/configuring/services/nfs-volume-mounts) like a
Filestore instance, an [in-memory filesystem provided by Cloud Run](/run/docs/configuring/services/in-memory-volume-mounts), or a [CIFS/SMB network file system](/run/docs/using-smb).
You can also [mount secrets as volumes](/run/docs/configuring/services/secrets)
and configure [ephemeral disk](/run/docs/configuring/services/ephemeral-disk).

### Cloud SQL connections

Connect to a [Cloud SQL](/sql/docs/mysql/connect-run) instance from a service
running in Cloud Run.

### CPU Boost

The [startup CPU boost](/run/docs/configuring/services/cpu#startup-boost) for
revisions provides additional CPU during instance startup time and for 10
seconds after the instance has started.

### Execution environment

Cloud Run has two execution environments. Learn about the
differences between both [execution environments](/run/docs/configuring/execution-environments),
and how to choose which one to use.

## Networking

You can configure the following settings in the **Networking** tab:

- 

**Ingress**: Use ingress settings to [restrict network access to your Cloud Run service](/run/docs/securing/ingress).

- 

**Endpoints**:

- **Default run.app URLs**: Enable/disable the `run.app` URLs of a Cloud Run
service to only allow traffic from the service's other ingress paths.

- **Domain mappings**: Set custom URLs or domains.

- 

**VPC**: Enable your Cloud Run service to send traffic to a
VPC network by using Direct VPC egress. See
[VPC options](/run/docs/configuring/connecting-vpc).

- 

**SSH**: Enable SSH on your service to establish a secure, interactive shell
connection to your running container instances. This provides direct access to
the container's file system and runtime environment, enabling you to inspect
system resources, verify configurations, and troubleshoot. To learn more, see
[Connect to a running container with SSH](/run/docs/connect-ssh).

- 

**Traffic settings**:

- **Use HTTP/2 end-to-end**: This prevents Cloud Run
from downgrading requests to HTTP/1.

- **Session affinity**: Each time you deploy or redeploy a service, a
new revision of the underlying Cloud Run service is
automatically created. See [Session affinity and traffic splitting](/run/docs/configuring/session-affinity#affinity-and-traffic-splitting) for more details.

- 

**Service Mesh**: Enable mesh advanced traffic management capabilities, such
as weighted traffic splitting and global load balancing, as well as
observability and security policies for traffic from one
Cloud Run service to another.

## Security

You can configure the following settings in the **Security** tab:

- 

**Authentication**: All Cloud Run services are deployed privately by default, which
means that they can't be accessed without providing
[authentication](/run/docs/authenticating/overview) credentials in the request.
You can choose to [allow public (unauthenticated) access](/run/docs/authenticating/public)
instead, or protect the service with
[Identity-Aware Proxy (IAP)](/run/docs/securing/identity-aware-proxy-cloud-run).

- 

**Service account**: The [Cloud Run service identity](/run/docs/configuring/services/service-identity)
is the service account that is used as the authenticated account for accessing
Google Cloud Dedicated in Germany APIs from your Cloud Run instance container. We
recommend that you create a service account and determine the most minimal set
of permissions that the service account needs to access specific Google Cloud Dedicated in Germany
resources.

- 

**Binary Authorization**: [Binary Authorization](/binary-authorization/docs/run/overview)
is a deploy-time security control that ensures only trusted container images
are deployed to your Cloud Run resources.

- 

**Encryption**: If you want to control your encryption keys, you can use
[customer-managed encryption keys](/run/docs/securing/using-cmek).

## Scaling

You can configure the following settings in the **Scaling** tab:

### Service scaling

You can set your service to autoscaling or manual scaling, depending on how much
control you need over your scaling behavior. When using autoscaling, each
Cloud Run revision is automatically scaled to the number of
instances needed to handle all incoming requests, events, or CPU utilization.
You can control how many instances your Cloud Run service creates
to serve requests by setting [maximum instances](/run/docs/configuring/max-instances)
and [minimum instances](/run/docs/configuring/min-instances).

You can avoid cold starts for your application and reduce application latency
by setting a minimum number of instances. Setting a maximum number of instances
can help to curb costs and guard against
[abnormally high request levels](/run/docs/configuring/max-instances-limits#best-practices).

[Manual scaling](/run/docs/configuring/services/manual-scaling) lets you set
a specific instance count, regardless of traffic or utilization, and without
requiring redeployment. By default, Cloud Run automatically
scales out to a specified or default maximum number of instances. However, for
some use cases, you might want the ability to set a specific number of instances.

Select **Customize autoscaling factors** to configure revision-level scaling
settings such as [scaling controls](/run/docs/configuring/scaling-controls).

### Billing

Use [billing settings](/run/docs/configuring/billing-settings) to control how
you are charged, either per request and only when the instance processes a
request, or for the entire lifecycle of the instance.

### Requests

- **Request timeout**: You can set a [Cloud Run request timeout](/run/docs/configuring/request-timeout)
that specifies the time within which a response must be returned.

- **Maximum concurrent requests per instance**: You can configure the
[maximum concurrent requests per instance](/run/docs/configuring/concurrency)
to specify the maximum number of requests that can be processed simultaneously
by a given instance. You can increase this to a maximum of
1,000.

## Postdeployment

After your service is successfully deployed, you can continue to configure
additional settings for your service.

### Labels

[Cloud Run labels](/run/docs/configuring/services/labels) are key/value
pairs that you can apply to Cloud Run services, revisions, and Cloud Run functions. Labels
help you organize your Cloud Run resources, and manage costs at scale
with the granularity you need.

Labels you previously set for your Cloud Run functions using either
`gcloud functions` commands or the Cloud Functions v2 API propagate to Cloud Run when you [deploy your functions in Cloud Run](/run/docs/deploy-functions).

### Tag services

Tags are key-value pairs you can apply to your resources for fine-grained access
control using Cloud Run console.

Tag administrators create tags for resources across Google Cloud Dedicated in Germany at the
organization or project level. Tags provides a way to conditionally allow or
deny policies based on whether a resource has a specific tag. To learn more,
see [Tag services](/run/docs/configuring/tags).