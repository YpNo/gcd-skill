# Select an execution environment for services

Source: https://berlin.devsitetest.how/run/docs/about-execution-environments
Last updated: 2026-12-17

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












# Select an execution environment for services 

















All Cloud Run instances are sandboxed. The sandboxing technology and
available features differ depending on the 
*execution environment*.

Only the second generation execution environment is available in Google Cloud Dedicated in Germany.

The first generation execution environment is based on [gVisor](https://gvisor.dev/)
and features fast [cold start](/run/docs/tips/general#using_minimum_instances_to_reduce_cold_starts)
times and emulation of most, but not all operating system calls.

The second generation execution environment is a microVM and provides full
Linux compatibility rather than system call emulation. This execution environment
provides:

- Faster CPU performance

- Faster network performance, especially in the presence of packet loss

- Full Linux compatibility, including support for all system calls, namespaces,
and cgroups

- Network file system support

Although the second generation execution environment generally performs faster
under sustained load, it has longer [cold start times](/run/docs/tips/general#starting_services_quickly)
than first generation for some services.

Both execution environments have the same pricing. See the
[Cloud Run pricing page](https://berlin.devsitetest.how/run/pricing)
for details.

## Graceful shutdowns

When a Cloud Run instance is shutting down, it receives a
[`SIGTERM` signal](/run/docs/container-contract#instance-shutdown)
to enable a 10 second graceful shutdown.

### Handling SIGTERM signal

We recommend that your container install a [SIGTERM handler](/run/docs/container-contract#instance-shutdown),
especially if you are using [request-based billing](/run/docs/configuring/billing-settings).

Handling SIGTERM gives your container a chance to perform any necessary cleanup
tasks such as flushing logs before exiting. If your container does not catch
SIGTERM, it will still be given 10 seconds to
perform these tasks; those 10 seconds are
billed.

#### How to check whether your container handles SIGTERM

To determine whether your container has a SIGTERM handler installed:

- 

Start Cloud Shell. You can find

**Activate Cloud Shell** in the header of the documentation
page you're on. You may need to authorize it and wait for it to provision.
Alternatively, [start a standalone session](/shell/docs/launching-cloud-shell#launch_a_standalone_session).

- 

Run the container locally in Cloud Shell:


```
docker run IMAGE_URL 
```


Replace ` IMAGE_URL ` with a reference to the container image, for
example, `us-docker.pkg.dev/cloudrun/container/hello:latest`. If you use Artifact Registry,
the [repository](/artifact-registry/docs/repositories/create-repos#docker) REPO_NAME must
already be created. The URL follows the format of ` LOCATION -docker.pkg.dev/ PROJECT_ID / REPO_NAME / PATH : TAG `
.

- 

Open another tab in Cloud Shell and get a list of the containers running
in the current Cloud Shell session:


```
docker container ls
```


You need to locate the container ID returned from the command.

- 

Using the container ID, send your container a SIGTERM signal


```
docker kill -s SIGTERM CONTAINER_ID 
```


- 

Return to the tab where you invoked `docker run` to see whether the container
has exited (stopped). If the SIGTERM signal caused your container to exit, your
container is handling SIGTERM.

### How to handle SIGTERM

If your container does not handle SIGTERM, the simplest way to add a SIGTERM
handler is to wrap your service with `tini`. Doing this makes your service run
as a subprocess of `tini`, which takes on the role of the container init process.
Refer to the [Docker instructions](https://github.com/docker-library/official-images#init)
for instructions.

Alternatively, you can change your application to directly handle SIGTERM.

## What's next

- To use Filestore with Cloud Run, refer to [Using Filestore with Cloud Run](/run/docs/tutorials/network-filesystems-filestore).

- To use Cloud Storage FUSE with Cloud Run, refer to [Using Cloud Storage FUSE with Cloud Run](/run/docs/tutorials/network-filesystems-fuse).