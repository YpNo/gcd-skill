# Troubleshooting overview

Source: https://berlin.devsitetest.how/filestore/docs/troubleshooting
Last updated: 2026-12-18

Some or all of the information on this page might not apply to Google Cloud Dedicated. See [Differences from Google Cloud](/filestore/docs/tpc-differences) for more details.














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

Storage

](https://berlin.devsitetest.how/docs/storage)






- 








[

Filestore

](https://berlin.devsitetest.how/filestore/docs)






- 








[

Guides

](https://berlin.devsitetest.how/filestore/docs/overview)












# Troubleshooting overview 

















This document lists the troubleshooting guides available to help you diagnose
and resolve issues with Filestore instances.

The following table lists the main Filestore troubleshooting
categories and links to each guide:



| 
Category | 
Description | 
Guide | 
|




| 
**Instance creation** | 
Resolve `PERMISSION DENIED` errors and quota limits on Virtual Private Cloud (VPC) networks. | 
[Troubleshoot instance creation](/filestore/docs/create-instance-issues) | 
|

| 
**Networking and mounting** | 
Resolve connectivity, firewall, routing, access control, protocol, and mount failures. | 
[Troubleshoot networking and mounting issues](/filestore/docs/mount-issues) | 
|

| 
**Google Kubernetes Engine (GKE) access** | 
Resolve access denied errors for file shares in GKE clusters. | 
[Troubleshoot file share access from GKE clusters](/filestore/docs/gke-access-issues) | 
|

| 
**Capacity** | 
Resolve inode exhaustion, `df` and `du` reporting differences, and client connection limits. | 
[Troubleshoot capacity issues](/filestore/docs/capacity-issues) | 
|

| 
**Performance and latency** | 
Diagnose slow reads and writes, decide when to add performance, and reduce mount or unmount latency. | 
[Troubleshoot slow performance](/filestore/docs/troubleshooting-performance-issues)
[Troubleshoot latency issues when mounting or unmounting](/filestore/docs/mount-latency) | 
|

| 
**Response errors** | 
Look up common error codes, resolve API errors, and diagnose unresponsive instances. | 
[Response errors](/filestore/docs/response-errors)
[Troubleshoot Filestore API response errors](/filestore/docs/api-issues)
[Troubleshoot Filestore instance response errors](/filestore/docs/unresponsive) | 
|

| 
**Known issues** | 
Review known limitations for IP ranges, Windows NFS clients, data copies, VPN mounts, quotas, and capacity. | 
[Known issues](/filestore/docs/known-issues) | 
|



## What's next

- [Monitor instances and quota](/filestore/docs/monitoring-instances).

- Review [instance performance options](/filestore/docs/performance).

- [Configure networking](/filestore/docs/networking).

- [Scale capacity](/filestore/docs/scale).

- Review [quotas and limits](/filestore/docs/limits).