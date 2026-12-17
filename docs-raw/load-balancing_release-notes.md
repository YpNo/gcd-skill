# Cloud Load Balancing release notes

Source: https://berlin.devsitetest.how/load-balancing/docs/release-notes
Last updated: 2026-12-10

Some or all of the information on this page might not apply to Google Cloud Dedicated. See [Differences from Google Cloud](/load-balancing/docs/tpc-differences) for more details.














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

Networking

](https://berlin.devsitetest.how/docs/networking)






- 








[

Load Balancing

](https://berlin.devsitetest.how/load-balancing/docs)






- 








[

Resources

](https://berlin.devsitetest.how/load-balancing/docs/resources)












# Cloud Load Balancing release notes 




















This page contains release notes for features and updates to
Cloud Load Balancing.







You can see the latest product updates for all of Google Cloud Dedicated in Germany on the
[
Google Cloud Dedicated](/release-notes) page, browse and filter all release notes in the
[Google Cloud Dedicated console](https://console.cloud.berlin-build0.goog/release-notes),
or programmatically access release notes in
[BigQuery](https://console.cloud.berlin-build0.goog/bigquery?p=bigquery-public-data&d=google_cloud_release_notes&t=release_notes&page=table).













To get the latest product updates delivered to you, add the URL of this page to your
[feed
reader](https://wikipedia.org/wiki/Comparison_of_feed_aggregators), or add the
[feed URL](https://berlin.devsitetest.how/feeds/cloudloadbalancing-release-notes.xml) directly.









## December 08, 2026


Breaking 


Cloud Load Balancing is enforcing a 180 KiB maximum combined size for client
request `Cookie` headers in HTTP/2 requests to the following services:

- Regional external Application Load Balancer

- Regional internal Application Load Balancer

The limit applies to incoming requests as follows:

- HTTP/2 `cookie` request headers: Clients can send cookies in a single `cookie`
header field or across multiple `cookie` header fields. The load balancer or
proxy limits the combined size of all `cookie` request headers to
180 KiB, while the request URL and all other HTTP/2 request headers
remain limited to 60 KiB combined. When an HTTP/2 request's combined
`cookie` headers exceed 180 KiB, the load balancer or proxy now rejects
the request by resetting the stream with an HTTP/2 `RST_STREAM` frame or by
returning an HTTP `431 Request Header Fields Too Large` status code.

- Response headers: Backend `Set-Cookie` response headers aren't affected by
this change.

- HTTP/1.1 requests: This change doesn't affect HTTP/1.1 traffic. For HTTP/1.1
requests, the combined size of the request URL and all request headers
(including `Cookie` headers) remains limited to 60 KiB.

**What you should do:** Review your client request patterns to stay within
HTTP/2 header limits:

- Verify that the combined size of all `cookie` headers in any HTTP/2 request
doesn't exceed 180 KiB.

- Keep the total header size under 60 KiB where possible.

- Audit applications that set large or accumulating session, SSO, or
identity-token cookies (such as OAuth or OIDC state cookies or JWTs). Where
possible, move large state into server-side storage and store only a
reference ID in the cookie.

For more information, see [Header size for
Application Load Balancers](/load-balancing/docs/quotas#https-lb-header-limits).



## November 23, 2026


Feature 


Support for IPv6-only backends is available in
[Preview](https://berlin.devsitetest.how/products#product-launch-stages) for regional
Application Load Balancers and regional proxy Network Load Balancers.

You can route client IPv4 or IPv6 traffic over IPv6 to IPv6-only VM instance
group backends and zonal network endpoint group (NEG) backends with
`GCE_VM_IP_PORT` endpoints. To use IPv6-only backends, set the backend service's
IP address selection policy (`ipAddressSelectionPolicy`) to `IPV6_ONLY`.
Regional load balancers require a dual-stack (`IPV4_IPV6`)
proxy-only subnet.

For more information, see the following documentation:

- [IPv6 for Application Load Balancers and proxy Network Load Balancers](/load-balancing/docs/ipv6)

- [Backend services overview](/load-balancing/docs/backend-service#supported-backends-scheme)

- [Proxy-only subnets for Envoy-based load balancers](/load-balancing/docs/proxy-only-subnets#dual_stack_proxy_only)




## November 06, 2026


Feature 


Frontend configuration for load balancing incoming IPv6 traffic is now generally
available (GA) for the following load balancers:

- Regional external Application Load Balancer

- Regional external proxy Network Load Balancer

- Regional internal Application Load Balancer

- Regional internal proxy Network Load Balancer

To support client IPv6 traffic, you can configure the proxy-only subnet with a
stack type of either `IPV4_ONLY` or `IPV4_IPV6` (dual-stack).

For more information, see the following documentation:

- [Forwarding rules overview](/load-balancing/docs/forwarding-rule-concepts)

- [IPv6 for Application Load Balancers and proxy Network Load Balancers](/load-balancing/docs/ipv6)

- [Convert Application Load Balancer to IPv6](/load-balancing/docs/https/convert-applb-dualstack)

- [Convert Proxy Network Load Balancer to IPv6](/load-balancing/docs/tcp/convert-proxynetlb-dualstack)

- [Proxy-only subnets for Envoy-based load balancers](/load-balancing/docs/proxy-only-subnets#proxy_only_subnet_create)




## October 27, 2026


Feature 


Regular expression URL rewrites (`regexRewrite`) for route rules in URL maps are
now **generally available** (GA) for Application Load Balancers. You can use
regular expression pattern rewrite actions to rewrite URL paths by substituting
or removing URL path components before forwarding requests to your backends.

This feature is available in:

- 

Regional external Application Load Balancers

- 

Regional internal Application Load Balancers

For more information, see [Regular expression URL rewrites for route
rules](/load-balancing/docs/url-map-concepts#regex-url-rewrite).



## October 12, 2026


Feature 


Regular expression matchers in host and route rules in URL maps are now **generally available** (GA).

You can now use regular expressions (regex) matchers to configure more flexible and precise traffic routing rules within URL maps for Application Load Balancers. This feature allows you to leverage the power of RE2 syntax for matching on:

- **URL Paths:** Using the `regexMatch` field within `routeRules`.

- **HTTP Headers:** Using the `regexMatch` field within `headerMatches` in `routeRules`.

- **HTTP Query Parameters:** Using the `regexMatch` field within `queryParameterMatches` in `routeRules`.

This feature is available in:

- Regional internal Application Load Balancers

- Regional external Application Load Balancers

For more information, see [URL map concepts: Regular expressions matchers in host and route rules](/load-balancing/docs/url-map-concepts#regex-support).



## August 26, 2026


Feature 


SSL policy cross-project referencing for regional SSL policies is now
available for regional Application Load Balancers in **Preview**. You can use
cross-project referencing to define and maintain a central regional SSL policy
in an administrative project and reference it from regional target HTTPS
proxies in different projects.

You can use cross-project referencing with the following load balancers:

- Regional external Application Load Balancer

- Regional internal Application Load Balancer

For more information, see
[Cross-project SSL policy referencing](/load-balancing/docs/ssl-policies-concepts#cross-project-referencing).



## August 04, 2026


Feature 


Regular expression URL rewrites (`regexRewrite`) for route rules in URL maps are
now available for regional external and regional internal
Application Load Balancers. You can use regular expression
pattern rewrite actions to rewrite URL paths by substituting or removing URL
path components before forwarding requests to your backends.

For more information, see [Regular expression URL rewrites for route
rules](/load-balancing/docs/url-map-concepts#regex-url-rewrite).

This feature is in **Preview**.



## May 26, 2026


Feature 


Frontend configuration for load balancing incoming IPv6 traffic is now supported
for the following load balancers:

- Regional external Application Load Balancer

- Regional external proxy Network Load Balancer

- Regional internal Application Load Balancer

- Regional internal proxy Network Load Balancer

This feature is in **Preview**.

For more information, see the following documentation:

- [Forwarding rules overview](/load-balancing/docs/forwarding-rule-concepts)

- [IPv6 for Application Load Balancers and proxy Network Load Balancers](/load-balancing/docs/ipv6)

- [Convert Application Load Balancer to IPv6](/load-balancing/docs/https/convert-applb-dualstack)

- [Convert Proxy Network Load Balancer to IPv6](/load-balancing/docs/tcp/convert-proxynetlb-dualstack)

- [Proxy-only subnets for Envoy-based load balancers](/load-balancing/docs/proxy-only-subnets#proxy_only_subnet_create)




## May 21, 2026


Feature 


Zonal affinity, which was previously available in Preview,
is generally available (GA).

For more information, see [Zonal affinity for internal passthrough Network Load Balancers](/load-balancing/docs/internal/zonal-affinity). 


## December 03, 2025


Feature 


**Regular expressions matchers in host and route rules in URL maps**

You can now use regular expressions to configure more flexible and precise
traffic routing rules within URL maps for Application Load Balancer. This feature
lets you leverage the power of RE2 syntax for matching on:

- **Route rules**: Within `pathMatchers`, the `matchRules` array now supports a
`regexMatch` field to validate the URL path against a specified regex pattern.

- **Header matches**: Within `matchRules`, the `headerMatches` array now
supports a `regexMatch` field for pattern matching against HTTP header values.

- **Query parameter matches**: Within `matchRules`, the `queryParameterMatches`
array now supports a `regexMatch` field for pattern matching against HTTP
query parameters values.

This feature is available for the following load balancers:

- Regional internal Application Load Balancer

- Regional external Application Load Balancer

For more details on usage and syntax, see [URL map concepts: Regular expressions
matchers in host and route
rules](/load-balancing/docs/url-map-concepts#regex-support).

This feature is in **Preview.** 


## October 29, 2025


Feature 


You can specify a custom ephemeral `/96` IPv6 address range when creating a
regional IPv6 forwarding rule. For more information, see the following:

- [Internal passthrough Network Load Balancer overview](/load-balancing/docs/internal)

- [Backend service-based external passthrough Network Load Balancer overview](/load-balancing/docs/network/networklb-backend-service)

- [Protocol forwarding overview](/load-balancing/docs/protocol-forwarding)

This feature is in **General availability**. 


## October 06, 2025


Feature 


Percentage-based request mirroring is now supported for the regional external Application Load Balancers. By default, the mirrored backend service receives all requests, even if the original traffic is being split between multiple weighted backend services. You
can now configure the mirrored backend service to receive only a percentage of the
requests by using the `mirrorPercent` flag to specify the percentage of
requests to be mirrored, expressed as a value between 0 and 100.0.

For an example, see [Set up traffic management for regional external Application Load Balancers](/load-balancing/docs/https/setting-up-reg-traffic-mgmt#mirror_traffic).

This feature is available in **General availability**.



## July 09, 2025


Feature 


Regional Application Load Balancers and regional proxy Network Load Balancers now support TLS certificates with large key sizes. Previously, these load balancers supported only certificates with RSA-2048 or ECDSA P-256 key types. With this update, you can now use Compute Engine regional self-managed SSL certificates with RSA-3072 and RSA-4096 keys.

For more information, see the documentation for [Supported key types](/load-balancing/docs/ssl-certificates#key-types).

This capability is now in **General Availability**.



## April 29, 2025


Feature 


Regional Application Load Balancers and regional proxy Network Load Balancers now support deployments where the load balancer frontend and the load balancer backend use different VPC networks. This is supported without the use of a [Shared VPC deployment](/vpc/docs/shared-vpc).

Connectivity between the load balancer's VPC network and the backend VPC network must be configured using either VPC Network Peering, Cloud VPN tunnels, or Cloud Interconnect VLAN attachments.

For more details, see the following pages:

- [External Application Load Balancer overview](/load-balancing/docs/https#backends_and_networks)

- [Internal Application Load Balancer overview](/load-balancing/docs/l7-internal#backend-networks)

- [External Proxy Network Load Balancer overview](/load-balancing/docs/tcp#backend-networks)

- [Internal Proxy Network Load Balancer overview](/load-balancing/docs/tcp/internal-proxy#backend-networks)




## February 20, 2025


Feature 


Cleartext HTTP/2 over TCP, also known as H2C, lets you use HTTP/2 without TLS. H2C is supported by regional internal and regional external Application Load Balancers for both of the following connections:

- 

Connections between clients and the load balancer. No special configuration is required. Support for this capability is in **General Availability**.

- 

Connections between the load balancer and its backends. Support for this capability is in **Preview**. 

To configure H2C for connections between the load balancer and its backends, you set the backend service protocol to `H2C`.




## February 19, 2025


Feature 


Internal and external passthrough Network Load Balancers now support connection draining for UDP and other non-TCP protocol traffic. For details, see [Enable connection draining](/load-balancing/docs/enabling-connection-draining).

This feature is now [generally available (GA)](https://berlin.devsitetest.how/products?e=48754805&hl=en#product-launch-stages).



## November 20, 2024


Feature 


Regional external Application Load Balancers, regional internal Application Load Balancers, regional internal proxy Network Load Balancers, and regional external proxy Network Load Balancers now support IPv4 and IPv6 (dual-stack) backends.

The following backends have dual-stack support:

- VM instance groups

- Zonal NEGs (`GCE_VM_IP_PORT` endpoints)

You can also convert your existing single-stack load balancers from IPv4-only to dual stack (IPv4 and IPv6) deployments. 

For details, see the following pages:

- [IPv6 overview](/load-balancing/docs/ipv6)

- [Convert your existing Application Load Balancer to IPv6](/load-balancing/docs/https/convert-applb-dualstack)

- [Convert your existing proxy Network Load Balancer to IPv6](/load-balancing/docs/tcp/convert-proxynetlb-dualstack)

This feature is available in **General Availability**.



## November 19, 2024


Feature 


Percentage-based request mirroring is now supported for the regional internal Application Load Balancers. By default, the mirrored backend service receives all requests, even if the
original traffic is being split between multiple weighted backend services. You
can now configure the mirrored backend service to receive only a percentage of the
requests by using the `mirrorPercent` flag to specify the percentage of
requests to be mirrored expressed as a value between 0 and 100.0.

For an example, see [Set up traffic management for regional internal Application Load Balancers](/load-balancing/docs/l7-internal/setting-up-traffic-management#mirror_traffic).

This capability is available in **Preview**.



## November 12, 2024


Feature 


Cloud Load Balancing resources now let you use custom constraints to define your own restrictions on Google Cloud services. To learn about which load balancing resources support custom constraints, and some sample use cases, see [Manage Cloud Load Balancing resources using custom constraints](/load-balancing/docs/custom-constraints). 

For more information about custom constraints, see the following:

- [Custom organization policies](/resource-manager/docs/organization-policy/overview#custom-organization-policies)

- [Custom constraint supported services](/resource-manager/docs/organization-policy/custom-constraint-supported-services)

This feature is available in **General Availability**.



## November 04, 2024


Feature 


Percentage-based request mirroring is now supported for the regional external Application Load Balancers. By default, the mirrored backend service receives all requests, even if the
original traffic is being split between multiple weighted backend services. You
can now configure the mirrored backend service to receive only a percentage of the
requests by using the `mirrorPercent` flag to specify the percentage of
requests to be mirrored expressed as a value between 0 and 100.0.

For an example, see [Set up traffic management for regional external Application Load Balancers](/load-balancing/docs/https/setting-up-reg-traffic-mgmt#mirror_traffic).

This capability is available in **Preview**.



## October 31, 2024


Feature 


Support for [IPv6 static routes](/vpc/docs/static-routes#static-route-next-hops) with a next hop internal passthrough Network Load Balancer (`next-hop-ilb`) is available in **Preview**.



## October 29, 2024


Feature 


Regional external Application Load Balancers and regional internal Application Load Balancers now support stateful cookie-based session affinity. When you use stateful cookie-based affinity, the load balancer includes an HTTP cookie in the `Set-Cookie` header in response to the initial HTTP request. With stateful session affinity, customers can preserve stickiness to the selected backend.

For details, see the following:

- External Application Load Balancers: [Stateful cookie-based session affinity](/load-balancing/docs/https/request-distribution#stateful-session-affinity)

- Internal Application Load Balancers: [Stateful cookie-based session affinity](/load-balancing/docs/l7-internal#stateful-session-affinity)

This capability is in **General Availability**.



## October 21, 2024


Feature 


Internal and external passthrough Network Load Balancers now support connection draining for UDP and other non-TCP protocol traffic.

For details, see [Enable connection draining](/load-balancing/docs/enabling-connection-draining).

This feature is available in **Preview**.



## October 18, 2024


Feature 


You can now use the Google Cloud Console to create the following load balancers in Premium Tier:

- Regional external Application Load Balancer

- Regional external proxy Network Load Balancer

Previously, only Standard Tier support was available in the Console.



## September 30, 2024


Feature 


The regional external Application Load Balancers and regional internal Application Load Balancers now support a configurable *client HTTP keepalive timeout*. The client HTTP keepalive timeout represents the maximum amount of time that a TCP connection can be idle between the (downstream) client and the target HTTP(S) proxy.

For details, see

- External Application Load Balancers: [Client HTTP keepalive timeout](/load-balancing/docs/https/setting-up-reg-ext-https-lb#update-keepalive-timeout)

- Internal Application Load Balancers: [Client HTTP keepalive timeout](/load-balancing/docs/l7-internal#http-keepalive-timeout)

This capability is available in **General Availability**.



## July 29, 2024


Feature 


Regional external Application Load Balancers and regional internal Application Load Balancers now support *stateful cookie-based session affinity*. When you use stateful cookie-based affinity, the load balancer includes an HTTP cookie in the `Set-Cookie` response header of the initial HTTP request. 

For details, see the following:

- External Application Load Balancers: [Stateful cookie-based session affinity](/load-balancing/docs/https/request-distribution#stateful-session-affinity)

- Internal Application Load Balancers: [Stateful cookie-based session affinity](/load-balancing/docs/l7-internal#stateful-session-affinity)

This capability is in **Preview**.



## July 19, 2024


Feature 


Regional external Application Load Balancers, regional internal Application Load Balancers, regional internal proxy Network Load Balancers, and regional external proxy Network Load Balancers support IPv4 and IPv6 (dual-stack) backends.

Ingress IPv4 traffic can now be proxied over an IPv4 or IPv6 connection to the IPv4 and IPv6 (dual-stack) backends.

The following backends support dual stack:

- VM instance group

- Zonal NEGs (GCE_VM_IP_PORT)

You can now convert the load balancers from IPv4 based deployments to dual stack (IPv4 and IPv6) deployments. 

For details, see:

- 

[IPv6 overview](/load-balancing/docs/ipv6)

- 

[Convert Application Load Balancer to IPv6](/load-balancing/docs/https/convert-applb-dualstack)

- 

[Convert proxy Network Load Balancer to IPv6](/load-balancing/docs/tcp/convert-proxynetlb-dualstack)

This feature is available in **Preview**.



## June 14, 2024


Feature 


You can now access backend services residing in different projects than the external or internal Application Load Balancers with cross-project service referencing.

For details, see:

- 

[Set up a global external Application Load Balancer with Shared VPC](/load-balancing/docs/https/set-up-global-ext-https-shared-vpc)

- 

[Set up regional external Application Load Balancers with Shared VPC](/load-balancing/docs/https/setting-up-reg-ext-shared-vpc)

- 

[Set up an internal Application Load Balancer with Shared VPC](/load-balancing/docs/l7-internal/l7-internal-shared-vpc)

This feature is available in **General Availability**.



## June 03, 2024


Feature 


Bring your own IP lets you [bring your own public IPv6 addresses](/vpc/docs/bring-your-own-ip#comparison) to Google Cloud. IPv6 BYOIP addresses can be used with [external passthrough Network Load Balancers](/load-balancing/docs/network/setting-up-network-backend-service#byoip-ipv6). Bring your own IP for IPv6 addresses is available in **General Availability**.