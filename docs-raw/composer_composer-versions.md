# Managed Service for Apache Airflow version list

Source: https://berlin.devsitetest.how/composer/docs/composer-versions
Last updated: 2026-12-21

Some or all of the information on this page might not apply to Google Cloud Dedicated. See [Differences from Google Cloud](/composer/docs/tpc-differences) for more details.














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

Data analytics

](https://berlin.devsitetest.how/docs/data)






- 








[

Managed Service for Apache Airflow

](https://berlin.devsitetest.how/composer/docs)






- 








[

Resources

](https://berlin.devsitetest.how/composer/docs/resources)












# Managed Service for Apache Airflow version list 






















You can review released versions, support dates, and upgrade options for
Managed Service for Apache Airflow images across product generations, including Gen 3, Gen 2,
and Legacy Gen 1. For a list of changes in each release and how to subscribe to
updates, see [Release notes](/composer/docs/release-notes).

## About Managed Airflow images

Managed Airflow images bundle Airflow releases with other common
binaries and Python libraries. These Docker images are versioned in the
following way:

- 

In Managed Airflow (Gen 3), new Airflow builds become available with
each Managed Airflow release. When you create an environment, as
an option, you can specify a specific build to use with the chosen Airflow
version. After an environment is created, it keeps using the same build of
Airflow until you upgrade it to a later build or a later version of Airflow.

- 

In Managed Airflow (Gen 2) and Managed Airflow (Legacy Gen 1), new images become available with
each Managed Airflow release. When you create an environment, you
specify an image version to use. After an environment is created, it keeps
using the specified image version until you upgrade it to a later version.

## Default and latest versions in Managed Airflow (Gen 3)

Latest versions in Managed Airflow (Gen 3) are most recently released builds of
Airflow. If a release contains two Airflow versions, both of them are marked as
the latest version in the [list of images](#images).

In Managed Airflow (Gen 3), the default version is one of the latest versions. When
you create a Managed Airflow (Gen 3) environment without specifying an Airflow
version, this version and build of Airflow are used.

## Default and latest versions in Managed Airflow (Gen 2)

Latest versions in Managed Airflow (Gen 2) are most recently released Managed Airflow images. Each Managed Airflow version supports more than one
Airflow version.

In Managed Airflow (Gen 2), the default version is one of the latest versions. If you
don't specify an image version when you create a Managed Airflow (Gen 2)
environment, the image that is marked as the default version is used.

## Versions with an extended upgrade timeline

We label some Managed Airflow versions and Airflow builds as extended
upgrade timeline versions. Extended upgrade timeline versions have the
following differences compared to regular versions:

- You can upgrade your environment to this version for 18 months after the
release date.

- You can create an environment with this version for 18 months after the
release date.

## Maintenance release versions of Managed Airflow (Legacy Gen 1)

Maintenance release versions of Managed Airflow (Legacy Gen 1) are new Managed Airflow (Legacy Gen 1)
images that provide only bug fixes and small improvements.

Support dates for maintenance release versions correspond to the support dates
of the last Managed Airflow (Legacy Gen 1) version 1.20.12 that
was released on April 25, 2023.

## Versions with disabled upgrades

For some versions of Managed Airflow images, it is not possible to
upgrade an environment to a later version:

- composer-1.7.7-airflow-1.10.2

- composer-1.7.7-airflow-1.10.1

- composer-1.7.7-airflow-1.9.0

If you use a version with disabled upgrades, we recommend to create a new
environment side-by-side, then migrate all your DAGs to the new environment.
Once you confirm that the new environment works, delete the environment with
disabled upgrades if you don't need it anymore.

## Version support dates

Each Managed Airflow (Gen 2) image and Managed Airflow (Gen 3) Airflow build has a release date and one or more support dates associated with it:

- 

The support dates are based on Managed Airflow
[version deprecation and support periods](/composer/docs/composer-versioning-overview#version-deprecation-and-support).

- 

You might see discrepancies in support end dates between this documentation
and Google Cloud Dedicated console UI. For clarity, consider the later of these dates
as the official end of support.

The image releases aren't simultaneous across Google Cloud Dedicated in Germany regions. This
means the Google Cloud Dedicated console indicates a support end date that is one year
after the image was released in your specific region, based on
Managed Airflow
[version deprecation and support periods](/composer/docs/composer-versioning-overview#version-deprecation-and-support).

For Managed Airflow versions with an
[extended upgrade timeline](#extended-upgrade-timeline), this duration might
occasionally be longer than one year. However, this documentation refers to
the initial release date in the first region.

## End of life dates

Managed Airflow (Legacy Gen 1) and Managed Airflow (Gen 2) environments with version 2.0.x are
approaching their end of life.

On the end of life date listed for these versions, the environments with these
versions **will stop working** and you will no longer be able to use them.

## Available upgrade choices in Managed Airflow (Gen 2)

- 

In Google Cloud Dedicated console, you can create a new environment or
[upgrade](/composer/docs/composer-2/upgrade-environments) an existing environment only using one of the
[latest supported versions](#composer-2-latest-default) of
Managed Airflow (Gen 2).

- 

In Google Cloud CLI, API, or Terraform, you can create a new environment
using any version that is still within its full support date.

- 

In Google Cloud CLI, API, or Terraform, you can upgrade an existing
environment to the latest supported versions, three previous
versions of Managed Airflow (Gen 2), the last patch version of the
previous minor version of Managed Airflow (Gen 2), and to versions with an
extended upgrade timeline. It's not possible to upgrade to other versions of
Managed Airflow (Gen 2), even if they are still supported and can be used
to create a new environment.

Example of upgrade choices for Google Cloud CLI, API, and Terraform:

- Latest versions: `composer-2.11.5-airflow-*`

- Three previous Managed Airflow (Gen 2) versions:
`composer-2.11.4-airflow-*`, `composer-2.11.3-airflow-*`,
`composer-2.11.2-airflow-*`.

- Last patch of the previous Managed Airflow (Gen 2) minor version:
`composer-2.10.2-airflow-*`

- Managed Airflow (Gen 2) versions with an extended upgrade timeline:
`composer-2.10.2-airflow-*`, `composer-2.10.1-ariflow-*`,
`composer-2.9.7-airflow-*`, and other versions with an extended upgrade
timeline.

## Managed Airflow images

- [Managed Airflow (Gen 3) images](#images-composer-3)

- [Managed Airflow (Gen 2) images](#images-composer-2)

- [Managed Airflow (Legacy Gen 1) images](#images-composer-1)

### Managed Airflow (Gen 3) images

The following table lists the released Managed Airflow images.




| 
Version | 
Python version | 
PyPI packages | 
Release date | 
Support end date | 
Notes | 
|




| 
composer-3-airflow-3.3.1-build.16 | 
3.12.16 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-3-3-1-build-16) | 
December 17, 2026 | 
December 17, 2027 | 
Latest build, Default build | 
|

| 
composer-3-airflow-3.2.2-build.20 | 
3.12.16 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-3-2-2-build-20) | 
December 17, 2026 | 
December 17, 2027 | 
Latest build | 
|

| 
composer-3-airflow-2.11.1-build.33 | 
3.12.16 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-11-1-build-33) | 
December 17, 2026 | 
December 17, 2027 | 
Latest build | 
|

| 
composer-3-airflow-3.3.1-build.15 | 
3.12.16 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-3-3-1-build-15) | 
December 15, 2026 | 
December 15, 2027 | 
| 
|

| 
composer-3-airflow-3.2.2-build.19 | 
3.12.16 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-3-2-2-build-19) | 
December 15, 2026 | 
December 15, 2027 | 
| 
|

| 
composer-3-airflow-2.11.1-build.32 | 
3.12.16 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-11-1-build-32) | 
December 15, 2026 | 
December 15, 2027 | 
| 
|

| 
composer-3-airflow-3.3.1-build.14 | 
3.12.16 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-3-3-1-build-14) | 
December 09, 2026 | 
December 09, 2027 | 
Extended upgrade timeline version | 
|

| 
composer-3-airflow-3.2.2-build.18 | 
3.12.16 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-3-2-2-build-18) | 
December 09, 2026 | 
December 09, 2027 | 
Extended upgrade timeline version | 
|

| 
composer-3-airflow-2.11.1-build.31 | 
3.12.16 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-11-1-build-31) | 
December 09, 2026 | 
December 09, 2027 | 
Extended upgrade timeline version | 
|

| 
composer-3-airflow-3.3.1-build.12 | 
3.12.16 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-3-3-1-build-12) | 
December 02, 2026 | 
December 02, 2027 | 
| 
|

| 
composer-3-airflow-3.2.2-build.16 | 
3.12.16 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-3-2-2-build-16) | 
December 02, 2026 | 
December 02, 2027 | 
| 
|

| 
composer-3-airflow-2.11.1-build.29 | 
3.12.16 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-11-1-build-29) | 
December 02, 2026 | 
December 02, 2027 | 
| 
|

| 
composer-3-airflow-3.3.1-build.10 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-3-3-1-build-10) | 
November 20, 2026 | 
November 20, 2027 | 
Extended upgrade timeline version | 
|

| 
composer-3-airflow-3.2.2-build.14 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-3-2-2-build-14) | 
November 20, 2026 | 
November 20, 2027 | 
Extended upgrade timeline version | 
|

| 
composer-3-airflow-2.11.1-build.27 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-11-1-build-27) | 
November 20, 2026 | 
November 20, 2027 | 
Extended upgrade timeline version | 
|

| 
composer-3-airflow-3.3.1-build.9 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-3-3-1-build-9) | 
November 16, 2026 | 
November 16, 2027 | 
| 
|

| 
composer-3-airflow-3.2.2-build.13 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-3-2-2-build-13) | 
November 16, 2026 | 
November 16, 2027 | 
| 
|

| 
composer-3-airflow-2.11.1-build.26 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-11-1-build-26) | 
November 16, 2026 | 
November 16, 2027 | 
| 
|

| 
composer-3-airflow-3.3.1-build.8 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-3-3-1-build-8) | 
November 10, 2026 | 
November 10, 2027 | 
| 
|

| 
composer-3-airflow-3.2.2-build.12 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-3-2-2-build-12) | 
November 10, 2026 | 
November 10, 2027 | 
| 
|

| 
composer-3-airflow-2.11.1-build.25 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-11-1-build-25) | 
November 10, 2026 | 
November 10, 2027 | 
| 
|

| 
composer-3-airflow-3.3.1-build.6 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-3-3-1-build-6) | 
November 06, 2026 | 
November 06, 2027 | 
| 
|

| 
composer-3-airflow-3.2.2-build.10 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-3-2-2-build-10) | 
November 06, 2026 | 
November 06, 2027 | 
| 
|

| 
composer-3-airflow-2.11.1-build.23 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-11-1-build-23) | 
November 06, 2026 | 
November 06, 2027 | 
| 
|

| 
composer-3-airflow-3.3.1-build.5 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-3-3-1-build-5) | 
October 20, 2026 | 
October 20, 2027 | 
| 
|

| 
composer-3-airflow-3.2.2-build.9 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-3-2-2-build-9) | 
October 20, 2026 | 
October 20, 2027 | 
| 
|

| 
composer-3-airflow-2.11.1-build.22 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-11-1-build-22) | 
October 20, 2026 | 
October 20, 2027 | 
| 
|

| 
composer-3-airflow-3.3.1-build.4 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-3-3-1-build-4) | 
October 13, 2026 | 
October 13, 2027 | 
| 
|

| 
composer-3-airflow-3.2.2-build.8 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-3-2-2-build-8) | 
October 13, 2026 | 
October 13, 2027 | 
| 
|

| 
composer-3-airflow-2.11.1-build.21 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-11-1-build-21) | 
October 13, 2026 | 
October 13, 2027 | 
| 
|

| 
composer-3-airflow-3.3.1-build.3 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-3-3-1-build-3) | 
September 25, 2026 | 
September 25, 2027 | 
Extended upgrade timeline version | 
|

| 
composer-3-airflow-3.2.2-build.7 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-3-2-2-build-7) | 
September 25, 2026 | 
September 25, 2027 | 
Extended upgrade timeline version | 
|

| 
composer-3-airflow-2.11.1-build.20 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-11-1-build-20) | 
September 25, 2026 | 
September 25, 2027 | 
Extended upgrade timeline version | 
|

| 
composer-3-airflow-3.3.1-build.2 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-3-3-1-build-2) | 
September 02, 2026 | 
September 02, 2027 | 
| 
|

| 
composer-3-airflow-3.2.2-build.6 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-3-2-2-build-6) | 
September 02, 2026 | 
September 02, 2027 | 
| 
|

| 
composer-3-airflow-2.11.1-build.19 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-11-1-build-19) | 
September 02, 2026 | 
September 02, 2027 | 
| 
|

| 
composer-3-airflow-2.10.5-build.52 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-10-5-build-52) | 
September 02, 2026 | 
September 02, 2027 | 
| 
|

| 
composer-3-airflow-3.3.1-build.1 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-3-3-1-build-1) | 
August 26, 2026 | 
August 26, 2027 | 
| 
|

| 
composer-3-airflow-3.2.2-build.5 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-3-2-2-build-5) | 
August 26, 2026 | 
August 26, 2027 | 
| 
|

| 
composer-3-airflow-2.11.1-build.18 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-11-1-build-18) | 
August 26, 2026 | 
August 26, 2027 | 
| 
|

| 
composer-3-airflow-2.10.5-build.51 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-10-5-build-51) | 
August 26, 2026 | 
August 26, 2027 | 
| 
|

| 
composer-3-airflow-3.3.1-build.0 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-3-3-1-build-0) | 
August 20, 2026 | 
August 20, 2027 | 
Extended upgrade timeline version | 
|

| 
composer-3-airflow-3.2.2-build.4 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-3-2-2-build-4) | 
August 20, 2026 | 
August 20, 2027 | 
Extended upgrade timeline version | 
|

| 
composer-3-airflow-2.11.1-build.17 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-11-1-build-17) | 
August 20, 2026 | 
August 20, 2027 | 
Extended upgrade timeline version | 
|

| 
composer-3-airflow-2.10.5-build.50 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-10-5-build-50) | 
August 20, 2026 | 
August 20, 2027 | 
Extended upgrade timeline version | 
|

| 
composer-3-airflow-3.2.2-build.2 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-3-2-2-build-2) | 
August 10, 2026 | 
August 10, 2027 | 
| 
|

| 
composer-3-airflow-3.1.8-build.4 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-3-1-8-build-4) | 
August 10, 2026 | 
August 10, 2027 | 
| 
|

| 
composer-3-airflow-2.11.1-build.15 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-11-1-build-15) | 
August 10, 2026 | 
August 10, 2027 | 
| 
|

| 
composer-3-airflow-2.10.5-build.48 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-10-5-build-48) | 
August 10, 2026 | 
August 10, 2027 | 
| 
|

| 
composer-3-airflow-3.2.2-build.1 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-3-2-2-build-1) | 
August 05, 2026 | 
August 05, 2027 | 
Extended upgrade timeline version | 
|

| 
composer-3-airflow-3.1.8-build.3 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-3-1-8-build-3) | 
August 05, 2026 | 
August 05, 2027 | 
Extended upgrade timeline version | 
|

| 
composer-3-airflow-2.11.1-build.14 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-11-1-build-14) | 
August 05, 2026 | 
August 05, 2027 | 
Extended upgrade timeline version | 
|

| 
composer-3-airflow-2.10.5-build.47 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-10-5-build-47) | 
August 05, 2026 | 
August 05, 2027 | 
Extended upgrade timeline version | 
|

| 
composer-3-airflow-3.2.2-build.0 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-3-2-2-build-0) | 
July 29, 2026 | 
July 29, 2027 | 
| 
|

| 
composer-3-airflow-3.1.8-build.2 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-3-1-8-build-2) | 
July 29, 2026 | 
July 29, 2027 | 
| 
|

| 
composer-3-airflow-2.11.1-build.13 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-11-1-build-13) | 
July 29, 2026 | 
July 29, 2027 | 
| 
|

| 
composer-3-airflow-2.10.5-build.46 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-10-5-build-46) | 
July 29, 2026 | 
July 29, 2027 | 
| 
|

| 
composer-3-airflow-3.1.8-build.0 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-3-1-8-build-0) | 
July 16, 2026 | 
July 16, 2027 | 
| 
|

| 
composer-3-airflow-2.11.1-build.11 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-11-1-build-11) | 
July 16, 2026 | 
July 16, 2027 | 
| 
|

| 
composer-3-airflow-2.10.5-build.44 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-10-5-build-44) | 
July 16, 2026 | 
July 16, 2027 | 
| 
|

| 
composer-3-airflow-3.1.7-build.13 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-3-1-7-build-13) | 
July 07, 2026 | 
July 07, 2027 | 
| 
|

| 
composer-3-airflow-2.11.1-build.9 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-11-1-build-9) | 
July 07, 2026 | 
July 07, 2027 | 
| 
|

| 
composer-3-airflow-2.10.5-build.42 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-10-5-build-42) | 
July 07, 2026 | 
July 07, 2027 | 
| 
|

| 
composer-3-airflow-3.1.7-build.12 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-3-1-7-build-12) | 
June 29, 2026 | 
June 29, 2027 | 
| 
|

| 
composer-3-airflow-2.11.1-build.8 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-11-1-build-8) | 
June 29, 2026 | 
June 29, 2027 | 
| 
|

| 
composer-3-airflow-2.10.5-build.41 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-10-5-build-41) | 
June 29, 2026 | 
June 29, 2027 | 
| 
|

| 
composer-3-airflow-3.1.7-build.11 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-3-1-7-build-11) | 
June 26, 2026 | 
June 26, 2027 | 
| 
|

| 
composer-3-airflow-2.11.1-build.7 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-11-1-build-7) | 
June 26, 2026 | 
June 26, 2027 | 
| 
|

| 
composer-3-airflow-2.10.5-build.40 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-10-5-build-40) | 
June 26, 2026 | 
June 26, 2027 | 
| 
|

| 
composer-3-airflow-3.1.7-build.10 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-3-1-7-build-10) | 
May 27, 2026 | 
May 27, 2027 | 
| 
|

| 
composer-3-airflow-2.11.1-build.6 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-11-1-build-6) | 
May 27, 2026 | 
May 27, 2027 | 
| 
|

| 
composer-3-airflow-2.10.5-build.39 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-10-5-build-39) | 
May 27, 2026 | 
May 27, 2027 | 
| 
|

| 
composer-3-airflow-3.1.7-build.9 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-3-1-7-build-9) | 
May 14, 2026 | 
May 14, 2027 | 
| 
|

| 
composer-3-airflow-2.11.1-build.5 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-11-1-build-5) | 
May 14, 2026 | 
May 14, 2027 | 
| 
|

| 
composer-3-airflow-2.10.5-build.38 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-10-5-build-38) | 
May 14, 2026 | 
May 14, 2027 | 
| 
|

| 
composer-3-airflow-3.1.7-build.8 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-3-1-7-build-8) | 
May 11, 2026 | 
May 11, 2027 | 
| 
|

| 
composer-3-airflow-2.11.1-build.4 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-11-1-build-4) | 
May 11, 2026 | 
May 11, 2027 | 
| 
|

| 
composer-3-airflow-2.10.5-build.37 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-10-5-build-37) | 
May 11, 2026 | 
May 11, 2027 | 
| 
|

| 
composer-3-airflow-3.1.7-build.7 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-3-1-7-build-7) | 
April 28, 2026 | 
April 28, 2027 | 
Extended upgrade timeline version | 
|

| 
composer-3-airflow-2.11.1-build.3 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-11-1-build-3) | 
April 28, 2026 | 
April 28, 2027 | 
Extended upgrade timeline version | 
|

| 
composer-3-airflow-2.10.5-build.36 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-10-5-build-36) | 
April 28, 2026 | 
April 28, 2027 | 
Extended upgrade timeline version | 
|

| 
composer-3-airflow-3.1.7-build.5 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-3-1-7-build-5) | 
April 10, 2026 | 
April 10, 2027 | 
Extended upgrade timeline version | 
|

| 
composer-3-airflow-2.11.1-build.1 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-11-1-build-1) | 
April 10, 2026 | 
April 10, 2027 | 
Extended upgrade timeline version | 
|

| 
composer-3-airflow-2.10.5-build.34 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-10-5-build-34) | 
April 10, 2026 | 
April 10, 2027 | 
Extended upgrade timeline version | 
|

| 
composer-3-airflow-2.9.3-build.54 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-9-3-build-54) | 
April 10, 2026 | 
April 10, 2027 | 
Extended upgrade timeline version | 
|

| 
composer-3-airflow-3.1.7-build.4 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-3-1-7-build-4) | 
April 01, 2026 | 
April 01, 2027 | 
| 
|

| 
composer-3-airflow-2.11.1-build.0 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-11-1-build-0) | 
April 01, 2026 | 
April 01, 2027 | 
| 
|

| 
composer-3-airflow-2.10.5-build.33 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-10-5-build-33) | 
April 01, 2026 | 
April 01, 2027 | 
| 
|

| 
composer-3-airflow-2.9.3-build.53 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-9-3-build-53) | 
April 01, 2026 | 
April 01, 2027 | 
| 
|

| 
composer-3-airflow-3.1.7-build.3 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-3-1-7-build-3) | 
March 27, 2026 | 
March 27, 2027 | 
| 
|

| 
composer-3-airflow-2.10.5-build.32 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-10-5-build-32) | 
March 27, 2026 | 
March 27, 2027 | 
| 
|

| 
composer-3-airflow-2.9.3-build.52 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-9-3-build-52) | 
March 27, 2026 | 
March 27, 2027 | 
| 
|

| 
composer-3-airflow-3.1.7-build.2 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-3-1-7-build-2) | 
March 19, 2026 | 
March 19, 2027 | 
| 
|

| 
composer-3-airflow-2.10.5-build.31 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-10-5-build-31) | 
March 19, 2026 | 
March 19, 2027 | 
| 
|

| 
composer-3-airflow-2.9.3-build.51 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-9-3-build-51) | 
March 19, 2026 | 
March 19, 2027 | 
| 
|

| 
composer-3-airflow-3.1.7-build.1 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-3-1-7-build-1) | 
March 17, 2026 | 
March 17, 2027 | 
| 
|

| 
composer-3-airflow-2.10.5-build.30 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-10-5-build-30) | 
March 17, 2026 | 
March 17, 2027 | 
| 
|

| 
composer-3-airflow-2.9.3-build.50 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-9-3-build-50) | 
March 17, 2026 | 
March 17, 2027 | 
| 
|

| 
composer-3-airflow-3.1.7-build.0 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-3-1-7-build-0) | 
March 03, 2026 | 
March 03, 2027 | 
| 
|

| 
composer-3-airflow-2.10.5-build.29 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-10-5-build-29) | 
March 03, 2026 | 
March 03, 2027 | 
| 
|

| 
composer-3-airflow-2.9.3-build.49 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-9-3-build-49) | 
March 03, 2026 | 
March 03, 2027 | 
| 
|

| 
composer-3-airflow-3.1.0-build.10 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-3-1-0-build-10) | 
February 20, 2026 | 
February 20, 2027 | 
Extended upgrade timeline version | 
|

| 
composer-3-airflow-2.10.5-build.27 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-10-5-build-27) | 
February 20, 2026 | 
February 20, 2027 | 
Extended upgrade timeline version | 
|

| 
composer-3-airflow-2.9.3-build.47 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-9-3-build-47) | 
February 20, 2026 | 
February 20, 2027 | 
Extended upgrade timeline version | 
|

| 
composer-3-airflow-3.1.0-build.9 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-3-1-0-build-9) | 
February 16, 2026 | 
February 16, 2027 | 
| 
|

| 
composer-3-airflow-2.10.5-build.26 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-10-5-build-26) | 
February 16, 2026 | 
February 16, 2027 | 
| 
|

| 
composer-3-airflow-2.9.3-build.46 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-9-3-build-46) | 
February 16, 2026 | 
February 16, 2027 | 
| 
|

| 
composer-3-airflow-3.1.0-build.8 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-3-1-0-build-8) | 
January 29, 2026 | 
January 29, 2027 | 
| 
|

| 
composer-3-airflow-2.10.5-build.25 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-10-5-build-25) | 
January 29, 2026 | 
January 29, 2027 | 
| 
|

| 
composer-3-airflow-2.9.3-build.45 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-9-3-build-45) | 
January 29, 2026 | 
January 29, 2027 | 
| 
|

| 
composer-3-airflow-3.1.0-build.7 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-3-1-0-build-7) | 
January 14, 2026 | 
January 14, 2027 | 
| 
|

| 
composer-3-airflow-2.10.5-build.24 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-10-5-build-24) | 
January 14, 2026 | 
January 14, 2027 | 
| 
|

| 
composer-3-airflow-2.9.3-build.44 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-9-3-build-44) | 
January 14, 2026 | 
January 14, 2027 | 
| 
|

| 
composer-3-airflow-3.1.0-build.6 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-3-1-0-build-6) | 
December 12, 2025 | 
December 12, 2026 | 
Extended upgrade timeline version | 
|

| 
composer-3-airflow-2.10.5-build.23 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-10-5-build-23) | 
December 12, 2025 | 
December 12, 2026 | 
Extended upgrade timeline version | 
|

| 
composer-3-airflow-2.9.3-build.43 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-9-3-build-43) | 
December 12, 2025 | 
December 12, 2026 | 
Extended upgrade timeline version | 
|

| 
composer-3-airflow-3.1.0-build.5 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-3-1-0-build-5) | 
December 09, 2025 | 
December 09, 2026 | 
| 
|

| 
composer-3-airflow-2.10.5-build.22 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-10-5-build-22) | 
December 09, 2025 | 
December 09, 2026 | 
| 
|

| 
composer-3-airflow-2.9.3-build.42 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-9-3-build-42) | 
December 09, 2025 | 
December 09, 2026 | 
| 
|

| 
composer-3-airflow-3.1.0-build.2 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-3-1-0-build-2) | 
November 17, 2025 | 
November 17, 2026 | 
| 
|

| 
composer-3-airflow-2.10.5-build.19 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-10-5-build-19) | 
November 05, 2025 | 
November 05, 2026 | 
| 
|

| 
composer-3-airflow-2.9.3-build.39 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-9-3-build-39) | 
November 05, 2025 | 
November 05, 2026 | 
| 
|

| 
composer-3-airflow-2.10.5-build.18 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-10-5-build-18) | 
October 30, 2025 | 
October 30, 2026 | 
Extended upgrade timeline version | 
|

| 
composer-3-airflow-2.9.3-build.38 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-9-3-build-38) | 
October 30, 2025 | 
October 30, 2026 | 
Extended upgrade timeline version | 
|

| 
composer-3-airflow-2.10.5-build.17 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-10-5-build-17) | 
October 22, 2025 | 
October 22, 2026 | 
| 
|

| 
composer-3-airflow-2.9.3-build.37 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-9-3-build-37) | 
October 22, 2025 | 
October 22, 2026 | 
| 
|

| 
composer-3-airflow-2.10.5-build.16 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-10-5-build-16) | 
October 10, 2025 | 
October 10, 2026 | 
| 
|

| 
composer-3-airflow-2.9.3-build.36 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-9-3-build-36) | 
October 10, 2025 | 
October 10, 2026 | 
| 
|

| 
composer-3-airflow-2.10.5-build.15 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-10-5-build-15) | 
September 30, 2025 | 
September 30, 2026 | 
| 
|

| 
composer-3-airflow-2.9.3-build.35 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-9-3-build-35) | 
September 30, 2025 | 
September 30, 2026 | 
| 
|

| 
composer-3-airflow-2.10.5-build.14 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-10-5-build-14) | 
September 11, 2025 | 
September 11, 2026 | 
Extended upgrade timeline version | 
|

| 
composer-3-airflow-2.9.3-build.34 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-9-3-build-34) | 
September 11, 2025 | 
September 11, 2026 | 
Extended upgrade timeline version | 
|

| 
composer-3-airflow-2.10.5-build.13 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-10-5-build-13) | 
September 03, 2025 | 
September 03, 2026 | 
| 
|

| 
composer-3-airflow-2.9.3-build.33 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-9-3-build-33) | 
September 03, 2025 | 
September 03, 2026 | 
| 
|

| 
composer-3-airflow-2.10.5-build.12 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-10-5-build-12) | 
August 21, 2025 | 
August 21, 2026 | 
| 
|

| 
composer-3-airflow-2.9.3-build.32 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-9-3-build-32) | 
August 21, 2025 | 
August 21, 2026 | 
| 
|

| 
composer-3-airflow-2.10.5-build.11 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-10-5-build-11) | 
August 05, 2025 | 
August 05, 2026 | 
| 
|

| 
composer-3-airflow-2.9.3-build.31 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-9-3-build-31) | 
August 05, 2025 | 
August 05, 2026 | 
| 
|

| 
composer-3-airflow-2.10.5-build.10 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-10-5-build-10) | 
July 23, 2025 | 
July 23, 2026 | 
| 
|

| 
composer-3-airflow-2.9.3-build.30 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-9-3-build-30) | 
July 23, 2025 | 
July 23, 2026 | 
| 
|

| 
composer-3-airflow-2.10.5-build.9 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-10-5-build-9) | 
July 09, 2025 | 
July 09, 2026 | 
| 
|

| 
composer-3-airflow-2.9.3-build.29 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-9-3-build-29) | 
July 09, 2025 | 
July 09, 2026 | 
| 
|

| 
composer-3-airflow-2.10.5-build.8 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-10-5-build-8) | 
July 01, 2025 | 
[July 01, 2026](#version-support-dates) | 
| 
|

| 
composer-3-airflow-2.9.3-build.28 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-9-3-build-28) | 
July 01, 2025 | 
[July 01, 2026](#version-support-dates) | 
| 
|

| 
composer-3-airflow-2.10.5-build.7 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-10-5-build-7) | 
June 23, 2025 | 
[July 01, 2026](#version-support-dates) | 
| 
|

| 
composer-3-airflow-2.9.3-build.27 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-9-3-build-27) | 
June 23, 2025 | 
[June 23, 2026](#version-support-dates) | 
| 
|

| 
composer-3-airflow-2.10.5-build.6 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-10-5-build-6) | 
June 10, 2025 | 
[July 01, 2026](#version-support-dates) | 
| 
|

| 
composer-3-airflow-2.9.3-build.26 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-9-3-build-26) | 
June 10, 2025 | 
[June 10, 2026](#version-support-dates) | 
| 
|

| 
composer-3-airflow-2.10.5-build.5 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-10-5-build-5) | 
June 02, 2025 | 
[July 01, 2026](#version-support-dates) | 
| 
|

| 
composer-3-airflow-2.9.3-build.25 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-9-3-build-25) | 
June 02, 2025 | 
[June 02, 2026](#version-support-dates) | 
| 
|

| 
composer-3-airflow-2.10.5-build.4 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-10-5-build-4) | 
May 26, 2025 | 
[July 01, 2026](#version-support-dates) | 
| 
|

| 
composer-3-airflow-2.9.3-build.24 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-9-3-build-24) | 
May 26, 2025 | 
[May 26, 2026](#version-support-dates) | 
| 
|

| 
composer-3-airflow-2.10.5-build.3 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-10-5-build-3) | 
May 14, 2025 | 
[July 01, 2026](#version-support-dates) | 
Extended upgrade timeline version | 
|

| 
composer-3-airflow-2.9.3-build.23 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-3-airflow-2-9-3-build-23) | 
May 14, 2025 | 
[May 14, 2026](#version-support-dates) | 
Extended upgrade timeline version | 
|

| 
composer-3-airflow-2.10.5-build.2 | 
3.11.8 | 





Packages







absl-py==2.2.2




agate==1.9.1




aiodebug==2.3.0




aiofiles==24.1.0




aiohappyeyeballs==2.6.1




aiohttp==3.11.18




aiomysql==0.2.0




aiosignal==1.3.2




alembic==1.15.2




amqp==5.3.1




annotated-types==0.7.0




anyio==4.9.0




apache-airflow==2.10.5+composer




apache-airflow-providers-apache-beam==6.0.4




apache-airflow-providers-celery==3.10.0




apache-airflow-providers-cncf-kubernetes==10.1.0




apache-airflow-providers-common-compat==1.6.0




apache-airflow-providers-common-io==1.5.4




apache-airflow-providers-common-sql==1.26.0




apache-airflow-providers-dbt-cloud==4.3.3




apache-airflow-providers-fab==1.5.3




apache-airflow-providers-ftp==3.12.3




apache-airflow-providers-google==15.1.0




apache-airflow-providers-hashicorp==4.1.1




apache-airflow-providers-http==5.2.2




apache-airflow-providers-imap==3.8.3




apache-airflow-providers-mysql==6.2.2




apache-airflow-providers-openlineage==2.2.0




apache-airflow-providers-postgres==6.1.3




apache-airflow-providers-redis==4.0.2




apache-airflow-providers-sendgrid==4.0.1




apache-airflow-providers-smtp==2.0.3




apache-airflow-providers-sqlite==4.0.2




apache-airflow-providers-ssh==4.0.1




apache-airflow-providers-standard==1.0.0




apache-beam==2.64.0




apispec==6.8.1




appdirs==1.4.4




argcomplete==3.6.2




asgiref==3.8.1




astunparse==1.6.3




asyncpg==0.30.0




attrs==25.3.0




babel==2.17.0




backoff==2.2.1




backports.tarfile==1.2.0




bcrypt==4.3.0




billiard==4.2.1




blinker==1.9.0




CacheControl==0.14.2




cachelib==0.13.0




cachetools==5.5.2




cattrs==24.1.3




celery==5.5.1




certifi==2025.1.31




cffi==1.17.1




chardet==5.2.0




charset-normalizer==3.4.1




click==8.1.8




click-didyoumean==0.3.1




click-plugins==1.1.1




click-repl==0.3.0




clickclick==20.10.2




cloudpickle==2.2.1




colorama==0.4.6




colorlog==6.9.0




ConfigUpdater==3.2




connexion==2.14.2




crcmod==1.7




cron-descriptor==1.4.5




croniter==6.0.0




cryptography==44.0.2




daff==1.3.46




db-dtypes==1.4.2




dbt-adapters==1.14.6




dbt-bigquery==1.9.1




dbt-common==1.23.0




dbt-core==1.9.4




dbt-extractor==0.6.0




dbt-semantic-interfaces==0.7.4




decorator==5.2.1




deepdiff==7.0.1




Deprecated==1.2.18




diff_cover==9.2.4




dill==0.3.1.1




distlib==0.3.9




dnspython==2.7.0




docopt==0.6.2




docstring_parser==0.16




durationpy==0.9




email_validator==2.2.0




fastavro==1.10.0




fasteners==0.19




filelock==3.18.0




firebase-admin==6.7.0




Flask==2.2.5




Flask-AppBuilder==4.5.3




Flask-Babel==2.0.0




Flask-Bcrypt==1.0.1




Flask-Caching==2.3.1




Flask-JWT-Extended==4.7.1




Flask-Limiter==3.12




Flask-Login==0.6.3




Flask-Session==0.5.0




Flask-SQLAlchemy==2.5.1




Flask-WTF==1.2.2




flatbuffers==25.2.10




flower==2.0.1




frozenlist==1.6.0




fsspec==2025.3.2




gast==0.6.0




gcloud-aio-auth==5.4.1




gcloud-aio-bigquery==7.1.0




gcloud-aio-storage==9.4.0




gcsfs==2025.3.2




google-ads==26.1.0




google-analytics-admin==0.24.0




google-api-core==2.24.2




google-api-python-client==2.167.0




google-apitools==0.5.32




google-auth==2.39.0




google-auth-httplib2==0.2.0




google-auth-oauthlib==1.2.2




google-cloud-access-context-manager==0.2.2




google-cloud-aiplatform==1.90.0




google-cloud-alloydb==0.4.5




google-cloud-appengine-logging==1.6.1




google-cloud-asset==3.29.2




google-cloud-audit-log==0.3.2




google-cloud-automl==2.16.3




google-cloud-batch==0.17.35




google-cloud-bigquery==3.31.0




google-cloud-bigquery-datatransfer==3.19.1




google-cloud-bigtable==2.30.1




google-cloud-build==3.31.1




google-cloud-common==1.5.1




google-cloud-compute==1.30.0




google-cloud-container==2.56.1




google-cloud-core==2.4.3




google-cloud-datacatalog==3.27.0




google-cloud-datacatalog-lineage==0.3.11




google-cloud-datacatalog-lineage-producer-client==0.2.2




google-cloud-dataflow-client==0.8.17




google-cloud-dataform==0.6.1




google-cloud-dataplex==2.10.1




google-cloud-dataproc==5.18.1




google-cloud-dataproc-metastore==1.18.2




google-cloud-datastore==2.21.0




google-cloud-dlp==3.29.0




google-cloud-documentai==3.4.0




google-cloud-filestore==1.13.1




google-cloud-firestore==2.20.2




google-cloud-kms==3.4.1




google-cloud-language==2.17.1




google-cloud-logging==3.12.1




google-cloud-managedkafka==0.1.9




google-cloud-memcache==1.12.1




google-cloud-monitoring==2.27.1




google-cloud-orchestration-airflow==1.17.5




google-cloud-org-policy==1.14.0




google-cloud-os-config==1.20.1




google-cloud-os-login==2.17.1




google-cloud-pubsub==2.29.0




google-cloud-pubsublite==0.6.1




google-cloud-redis==2.18.1




google-cloud-resource-manager==1.14.2




google-cloud-run==0.10.17




google-cloud-secret-manager==2.23.3




google-cloud-spanner==3.53.0




google-cloud-speech==2.32.0




google-cloud-storage==2.19.0




google-cloud-storage-transfer==1.16.1




google-cloud-tasks==2.19.2




google-cloud-texttospeech==2.26.0




google-cloud-translate==3.20.2




google-cloud-videointelligence==2.16.1




google-cloud-vision==3.10.1




google-cloud-workflows==1.18.1




google-crc32c==1.7.1




google-pasta==0.2.0




google-re2==1.1.20240702




google-resumable-media==2.7.2




googleapis-common-protos==1.70.0




greenlet==3.2.1




grpc-google-iam-v1==0.14.2




grpc-interceptor==0.15.4




grpcio==1.65.5




grpcio-gcp==0.2.2




grpcio-status==1.65.5




gunicorn==23.0.0




h11==0.14.0




h5py==3.13.0




hdfs==2.7.3




httpcore==1.0.8




httplib2==0.22.0




httpx==0.28.1




humanize==4.12.2




hvac==2.3.0




idna==3.10




immutabledict==4.2.1




importlib-metadata==6.11.0




inflection==0.5.1




iniconfig==2.1.0




isodate==0.6.1




itsdangerous==2.2.0




jaraco.classes==3.4.0




jaraco.context==6.0.1




jaraco.functools==4.1.0




jeepney==0.9.0




Jinja2==3.1.6




jmespath==1.0.1




joblib==1.4.2




jsonpickle==3.4.2




jsonschema==4.23.0




jsonschema-specifications==2025.4.1




keras==3.9.2




keyring==25.6.0




keyrings.google-artifactregistry-auth==1.1.2




kombu==5.5.3




kubernetes==31.0.0




kubernetes_asyncio==30.3.1




lazy-object-proxy==1.11.0




leather==0.4.0




libclang==18.1.1




limits==5.1.0




linkify-it-py==2.0.3




lockfile==0.12.2




looker-sdk==25.4.0




Mako==1.3.10




Markdown==3.8




markdown-it-py==3.0.0




MarkupSafe==3.0.2




marshmallow==3.26.1




marshmallow-oneofschema==3.1.1




marshmallow-sqlalchemy==0.28.2




mashumaro==3.14




mdit-py-plugins==0.4.2




mdurl==0.1.2




methodtools==0.4.7




ml_dtypes==0.5.1




more-itertools==10.7.0




msgpack==1.1.0




multidict==6.4.3




mysql-connector-python==9.3.0




mysqlclient==2.2.7




namex==0.0.9




networkx==3.4.2




numpy==1.26.4




oauth2client==4.1.3




oauthlib==3.2.2




objsize==0.7.1




openlineage-integration-common==1.31.0




openlineage-python==1.31.0




openlineage_sql==1.31.0




opentelemetry-api==1.32.1




opentelemetry-exporter-otlp==1.32.1




opentelemetry-exporter-otlp-proto-common==1.32.1




opentelemetry-exporter-otlp-proto-grpc==1.32.1




opentelemetry-exporter-otlp-proto-http==1.32.1




opentelemetry-proto==1.32.1




opentelemetry-sdk==1.32.1




opentelemetry-semantic-conventions==0.53b1




opt_einsum==3.4.0




optree==0.15.0




ordered-set==4.1.0




orjson==3.10.16




overrides==6.5.0




packaging==25.0




pandas==2.1.4




pandas-gbq==0.28.0




paramiko==3.5.1




parsedatetime==2.6




pathspec==0.12.1




pendulum==3.1.0




pip==23.2.1




pipdeptree==2.23.1




platformdirs==4.3.7




pluggy==1.5.0




prison==0.2.1




prometheus_client==0.21.1




prompt_toolkit==3.0.51




propcache==0.3.1




proto-plus==1.26.1




protobuf==5.29.4




psutil==7.0.0




psycopg2-binary==2.9.10




pyarrow==16.1.0




pyarrow-hotfix==0.6




pyasn1==0.6.1




pyasn1_modules==0.4.1




pycparser==2.22




pydantic==2.11.3




pydantic_core==2.33.1




pydata-google-auth==1.9.1




pydot==1.4.2




Pygments==2.19.1




PyJWT==2.10.1




pymongo==4.12.0




PyMySQL==1.1.1




PyNaCl==1.5.0




pyOpenSSL==25.0.0




pyparsing==3.2.3




pytest==8.3.5




python-daemon==3.1.2




python-dateutil==2.9.0.post0




python-http-client==3.3.7




python-nvd3==0.16.0




python-slugify==8.0.4




pytimeparse==1.1.8




pytz==2025.2




PyYAML==6.0.2




redis==5.2.1




referencing==0.36.2




regex==2024.11.6




requests==2.32.3




requests-oauthlib==2.0.0




requests-toolbelt==1.0.0




rfc3339-validator==0.1.4




rich==13.9.4




rich-argparse==1.7.0




rpds-py==0.24.0




rsa==4.9.1




ruamel.yaml==0.18.10




ruamel.yaml.clib==0.2.12




scikit-learn==1.6.1




scipy==1.15.2




SecretStorage==3.3.3




sendgrid==6.11.0




setproctitle==1.3.5




setuptools==79.0.1




shapely==2.1.0




six==1.17.0




sniffio==1.3.1




snowplow-tracker==1.1.0




sortedcontainers==2.4.0




SQLAlchemy==1.4.54




sqlalchemy-bigquery==1.13.0




SQLAlchemy-JSONField==1.0.2




sqlalchemy-spanner==1.10.0




SQLAlchemy-Utils==0.41.2




sqlfluff==2.3.3




sqllineage==1.4.8




sqlparse==0.5.3




sshtunnel==0.4.0




starkbank-ecdsa==2.2.0




statsd==4.0.1




tabulate==0.9.0




tblib==3.1.0




tenacity==9.1.2




tensorboard==2.19.0




tensorboard-data-server==0.7.2




tensorflow==2.19.0




tensorflow-io-gcs-filesystem==0.37.1




termcolor==3.0.1




text-unidecode==1.3




threadpoolctl==3.6.0




tornado==6.4.2




tqdm==4.67.1




types-protobuf==5.29.1.20250403




typing_extensions==4.13.2




typing-inspection==0.4.0




tzdata==2025.2




uc-micro-py==1.0.3




universal_pathlib==0.2.6




uritemplate==4.1.1




urllib3==2.4.0




vine==5.1.0




virtualenv==20.28.1




wcwidth==0.2.13




websocket-client==1.8.0




websockets==15.0.1




Werkzeug==2.2.3




wheel==0.46.1




wirerope==1.0.0




wrapt==1.17.2




WTForms==3.1.2




yarl==1.20.0




zipp==3.21.0




zstandard==0.23.0










| 
May 07, 2025 | 
[July 01, 2026](#version-support-dates) | 
| 
|

| 
composer-3-airflow-2.9.3-build.22 | 
3.11.8 | 





Packages







absl-py==2.2.1




agate==1.9.1




aiodebug==2.3.0




aiofiles==24.1.0




aiohappyeyeballs==2.6.1




aiohttp==3.11.14




aiomysql==0.2.0




aiosignal==1.3.2




aiosqlite==0.21.0




alembic==1.15.1




amqp==5.3.1




annotated-types==0.7.0




anyio==4.9.0




apache-airflow==2.9.3+composer




apache-airflow-providers-apache-beam==6.0.3




apache-airflow-providers-celery==3.10.0




apache-airflow-providers-cncf-kubernetes==10.1.0




apache-airflow-providers-common-compat==1.5.1




apache-airflow-providers-common-io==1.5.1




apache-airflow-providers-common-sql==1.24.0




apache-airflow-providers-dbt-cloud==4.2.1




apache-airflow-providers-fab==1.2.2




apache-airflow-providers-ftp==3.12.3




apache-airflow-providers-google==14.0.0




apache-airflow-providers-hashicorp==4.1.0




apache-airflow-providers-http==5.2.1




apache-airflow-providers-imap==3.8.3




apache-airflow-providers-mysql==6.2.0




apache-airflow-providers-openlineage==2.1.1




apache-airflow-providers-postgres==6.1.1




apache-airflow-providers-sendgrid==4.0.1




apache-airflow-providers-smtp==2.0.1




apache-airflow-providers-sqlite==4.0.1




apache-airflow-providers-ssh==4.0.1




apache-airflow-providers-standard==0.1.1




apache-beam==2.63.0




apispec==6.8.1




appdirs==1.4.4




argcomplete==3.6.1




asgiref==3.8.1




astunparse==1.6.3




asyncpg==0.30.0




attrs==25.3.0




babel==2.17.0




backoff==2.2.1




backports.tarfile==1.2.0




bcrypt==4.3.0




billiard==4.2.1




blinker==1.9.0




CacheControl==0.14.2




cachelib==0.13.0




cachetools==5.5.2




cattrs==24.1.3




celery==5.4.0




certifi==2025.1.31




cffi==1.17.1




chardet==5.2.0




charset-normalizer==3.4.1




click==8.1.8




click-didyoumean==0.3.1




click-plugins==1.1.1




click-repl==0.3.0




clickclick==20.10.2




cloudpickle==2.2.1




colorama==0.4.6




colorlog==4.8.0




ConfigUpdater==3.2




connexion==2.14.2




crcmod==1.7




cron-descriptor==1.4.5




croniter==6.0.0




cryptography==44.0.2




daff==1.3.46




db-dtypes==1.4.2




dbt-adapters==1.14.3




dbt-bigquery==1.9.1




dbt-common==1.16.0




dbt-core==1.9.3




dbt-extractor==0.5.1




dbt-semantic-interfaces==0.7.4




decorator==5.2.1




deepdiff==7.0.1




Deprecated==1.2.18




diff_cover==9.2.4




dill==0.3.1.1




distlib==0.3.9




dnspython==2.7.0




docopt==0.6.2




docstring_parser==0.16




durationpy==0.9




email_validator==2.2.0




fastavro==1.10.0




fasteners==0.19




filelock==3.18.0




firebase-admin==6.7.0




Flask==2.2.5




Flask-AppBuilder==4.5.0




Flask-Babel==2.0.0




Flask-Bcrypt==1.0.1




Flask-Caching==2.3.1




Flask-JWT-Extended==4.7.1




Flask-Limiter==3.12




Flask-Login==0.6.3




Flask-Session==0.5.0




Flask-SQLAlchemy==2.5.1




Flask-WTF==1.2.2




flatbuffers==25.2.10




flower==2.0.1




frozenlist==1.5.0




fsspec==2025.3.0




gast==0.6.0




gcloud-aio-auth==5.4.0




gcloud-aio-bigquery==7.1.0




gcloud-aio-storage==9.4.0




gcsfs==2025.3.0




google-ads==26.0.1




google-analytics-admin==0.23.6




google-api-core==2.24.2




google-api-python-client==2.166.0




google-apitools==0.5.32




google-auth==2.38.0




google-auth-httplib2==0.2.0




google-auth-oauthlib==1.2.1




google-cloud-access-context-manager==0.2.2




google-cloud-aiplatform==1.86.0




google-cloud-alloydb==0.4.5




google-cloud-appengine-logging==1.6.1




google-cloud-asset==3.29.2




google-cloud-audit-log==0.3.2




google-cloud-automl==2.16.3




google-cloud-batch==0.17.35




google-cloud-bigquery==3.31.0




google-cloud-bigquery-datatransfer==3.19.1




google-cloud-bigtable==2.30.0




google-cloud-build==3.31.1




google-cloud-common==1.5.1




google-cloud-compute==1.28.0




google-cloud-container==2.56.1




google-cloud-core==2.4.3




google-cloud-datacatalog==3.26.0




google-cloud-datacatalog-lineage==0.3.11




google-cloud-datacatalog-lineage-producer-client==0.2.2




google-cloud-dataflow-client==0.8.17




google-cloud-dataform==0.6.1




google-cloud-dataplex==2.8.0




google-cloud-dataproc==5.18.1




google-cloud-dataproc-metastore==1.18.2




google-cloud-datastore==2.20.2




google-cloud-dlp==3.29.0




google-cloud-documentai==3.3.0




google-cloud-filestore==1.13.1




google-cloud-firestore==2.20.1




google-cloud-kms==3.4.1




google-cloud-language==2.17.1




google-cloud-logging==3.11.4




google-cloud-managedkafka==0.1.9




google-cloud-memcache==1.12.1




google-cloud-monitoring==2.27.1




google-cloud-orchestration-airflow==1.17.3




google-cloud-org-policy==1.13.1




google-cloud-os-config==1.20.1




google-cloud-os-login==2.17.1




google-cloud-pubsub==2.29.0




google-cloud-pubsublite==0.6.1




google-cloud-redis==2.18.1




google-cloud-resource-manager==1.14.2




google-cloud-run==0.10.17




google-cloud-secret-manager==2.23.2




google-cloud-spanner==3.53.0




google-cloud-speech==2.31.1




google-cloud-storage==2.19.0




google-cloud-storage-transfer==1.16.1




google-cloud-tasks==2.19.2




google-cloud-texttospeech==2.25.1




google-cloud-translate==3.20.2




google-cloud-videointelligence==2.16.1




google-cloud-vision==3.10.1




google-cloud-workflows==1.18.0




google-crc32c==1.7.1




google-pasta==0.2.0




google-re2==1.1.20240702




google-resumable-media==2.7.2




googleapis-common-protos==1.69.2




greenlet==3.1.1




grpc-google-iam-v1==0.14.2




grpc-interceptor==0.15.4




grpcio==1.65.5




grpcio-gcp==0.2.2




grpcio-status==1.65.5




gunicorn==23.0.0




h11==0.14.0




h5py==3.13.0




hdfs==2.7.3




httpcore==1.0.7




httplib2==0.22.0




httpx==0.28.1




humanize==4.12.2




hvac==2.3.0




idna==3.10




immutabledict==4.2.1




importlib-metadata==6.11.0




inflection==0.5.1




iniconfig==2.1.0




isodate==0.6.1




itsdangerous==2.2.0




jaraco.classes==3.4.0




jaraco.context==6.0.1




jaraco.functools==4.1.0




jeepney==0.9.0




Jinja2==3.1.6




jmespath==1.0.1




joblib==1.4.2




json-merge-patch==0.3.0




jsonpickle==3.4.2




jsonschema==4.23.0




jsonschema-specifications==2024.10.1




keras==3.9.1




keyring==25.6.0




keyrings.google-artifactregistry-auth==1.1.2




kombu==5.5.1




kubernetes==31.0.0




kubernetes_asyncio==30.3.1




lazy-object-proxy==1.10.0




leather==0.4.0




libclang==18.1.1




limits==4.4.1




linkify-it-py==2.0.3




lockfile==0.12.2




looker-sdk==25.4.0




Mako==1.3.9




Markdown==3.7




markdown-it-py==3.0.0




MarkupSafe==3.0.2




marshmallow==3.26.1




marshmallow-oneofschema==3.1.1




marshmallow-sqlalchemy==0.28.2




mashumaro==3.14




mdit-py-plugins==0.4.2




mdurl==0.1.2




methodtools==0.4.7




ml_dtypes==0.5.1




more-itertools==10.6.0




msgpack==1.1.0




multidict==6.2.0




mysql-connector-python==9.2.0




mysqlclient==2.2.7




namex==0.0.8




networkx==3.4.2




numpy==1.26.4




oauth2client==4.1.3




oauthlib==3.2.2




objsize==0.7.1




openlineage-integration-common==1.30.1




openlineage-python==1.30.1




openlineage_sql==1.30.1




opentelemetry-api==1.31.1




opentelemetry-exporter-otlp==1.31.1




opentelemetry-exporter-otlp-proto-common==1.31.1




opentelemetry-exporter-otlp-proto-grpc==1.31.1




opentelemetry-exporter-otlp-proto-http==1.31.1




opentelemetry-proto==1.31.1




opentelemetry-sdk==1.31.1




opentelemetry-semantic-conventions==0.52b1




opt_einsum==3.4.0




optree==0.14.1




ordered-set==4.1.0




orjson==3.10.16




overrides==6.5.0




packaging==24.2




pandas==2.1.4




pandas-gbq==0.28.0




paramiko==3.5.1




parsedatetime==2.6




pathspec==0.12.1




pendulum==3.0.0




pip==23.2.1




pipdeptree==2.23.1




platformdirs==4.3.7




pluggy==1.5.0




prison==0.2.1




prometheus_client==0.21.1




prompt_toolkit==3.0.50




propcache==0.3.1




proto-plus==1.26.1




protobuf==5.29.4




psutil==7.0.0




psycopg2-binary==2.9.10




pyarrow==16.1.0




pyarrow-hotfix==0.6




pyasn1==0.6.1




pyasn1_modules==0.4.1




pycparser==2.22




pydantic==2.10.6




pydantic_core==2.27.2




pydata-google-auth==1.9.1




pydot==1.4.2




Pygments==2.19.1




PyJWT==2.10.1




pymongo==4.11.3




PyMySQL==1.1.1




PyNaCl==1.5.0




pyOpenSSL==25.0.0




pyparsing==3.2.3




pytest==7.4.4




python-daemon==3.1.2




python-dateutil==2.9.0.post0




python-http-client==3.3.7




python-nvd3==0.16.0




python-slugify==8.0.4




pytimeparse==1.1.8




pytz==2025.2




PyYAML==6.0.2




redis==5.2.1




referencing==0.36.2




regex==2024.11.6




requests==2.32.3




requests-oauthlib==2.0.0




requests-toolbelt==1.0.0




rfc3339-validator==0.1.4




rich==13.9.4




rich-argparse==1.7.0




rpds-py==0.24.0




rsa==4.9




scikit-learn==1.6.1




scipy==1.15.2




SecretStorage==3.3.3




sendgrid==6.11.0




setproctitle==1.3.5




setuptools==78.1.0




shapely==2.0.7




six==1.17.0




sniffio==1.3.1




snowplow-tracker==1.1.0




sortedcontainers==2.4.0




SQLAlchemy==1.4.54




sqlalchemy-bigquery==1.13.0




SQLAlchemy-JSONField==1.0.2




sqlalchemy-spanner==1.10.0




SQLAlchemy-Utils==0.41.2




sqlfluff==2.3.3




sqllineage==1.4.8




sqlparse==0.5.3




sshtunnel==0.4.0




starkbank-ecdsa==2.2.0




statsd==4.0.1




tabulate==0.9.0




tblib==3.0.0




tenacity==9.0.0




tensorboard==2.19.0




tensorboard-data-server==0.7.2




tensorflow==2.19.0




tensorflow-io-gcs-filesystem==0.37.1




termcolor==2.5.0




text-unidecode==1.3




threadpoolctl==3.6.0




time-machine==2.16.0




tornado==6.4.2




tqdm==4.67.1




typing_extensions==4.13.0




tzdata==2025.1




uc-micro-py==1.0.3




unicodecsv==0.14.1




universal_pathlib==0.2.6




uritemplate==4.1.1




urllib3==2.3.0




vine==5.1.0




virtualenv==20.28.1




wcwidth==0.2.13




websocket-client==1.8.0




websockets==15.0.1




Werkzeug==2.2.3




wheel==0.45.1




wirerope==1.0.0




wrapt==1.17.2




WTForms==3.1.2




yarl==1.18.3




zipp==3.21.0




zstandard==0.23.0










| 
May 07, 2025 | 
[May 07, 2026](#version-support-dates) | 
| 
|

| 
composer-3-airflow-2.10.5-build.0 | 
3.11.8 | 





Packages







absl-py==2.2.1




agate==1.9.1




aiodebug==2.3.0




aiofiles==24.1.0




aiohappyeyeballs==2.6.1




aiohttp==3.11.14




aiomysql==0.2.0




aiosignal==1.3.2




aiosqlite==0.21.0




alembic==1.15.2




amqp==5.3.1




annotated-types==0.7.0




anyio==4.9.0




apache-airflow==2.10.5+composer




apache-airflow-providers-apache-beam==6.0.3




apache-airflow-providers-celery==3.10.0




apache-airflow-providers-cncf-kubernetes==10.1.0




apache-airflow-providers-common-compat==1.5.1




apache-airflow-providers-common-io==1.5.1




apache-airflow-providers-common-sql==1.24.0




apache-airflow-providers-dbt-cloud==4.2.1




apache-airflow-providers-fab==1.5.3




apache-airflow-providers-ftp==3.12.3




apache-airflow-providers-google==14.0.0




apache-airflow-providers-hashicorp==4.1.0




apache-airflow-providers-http==5.2.1




apache-airflow-providers-imap==3.8.3




apache-airflow-providers-mysql==6.2.0




apache-airflow-providers-openlineage==2.1.1




apache-airflow-providers-postgres==6.1.1




apache-airflow-providers-redis==4.0.2




apache-airflow-providers-sendgrid==4.0.1




apache-airflow-providers-smtp==2.0.1




apache-airflow-providers-sqlite==4.0.1




apache-airflow-providers-ssh==4.0.1




apache-airflow-providers-standard==0.1.1




apache-beam==2.63.0




apispec==6.8.1




appdirs==1.4.4




argcomplete==3.6.1




asgiref==3.8.1




astunparse==1.6.3




asyncpg==0.30.0




attrs==25.3.0




babel==2.17.0




backoff==2.2.1




backports.tarfile==1.2.0




bcrypt==4.3.0




billiard==4.2.1




blinker==1.9.0




CacheControl==0.14.2




cachelib==0.13.0




cachetools==5.5.2




cattrs==24.1.3




celery==5.4.0




certifi==2025.1.31




cffi==1.17.1




chardet==5.2.0




charset-normalizer==3.4.1




click==8.1.8




click-didyoumean==0.3.1




click-plugins==1.1.1




click-repl==0.3.0




clickclick==20.10.2




cloudpickle==2.2.1




colorama==0.4.6




colorlog==6.9.0




ConfigUpdater==3.2




connexion==2.14.2




crcmod==1.7




cron-descriptor==1.4.5




croniter==6.0.0




cryptography==44.0.2




daff==1.3.46




db-dtypes==1.4.2




dbt-adapters==1.14.3




dbt-bigquery==1.9.1




dbt-common==1.16.0




dbt-core==1.9.3




dbt-extractor==0.5.1




dbt-semantic-interfaces==0.7.4




decorator==5.2.1




deepdiff==7.0.1




Deprecated==1.2.18




diff_cover==9.2.4




dill==0.3.1.1




distlib==0.3.9




dnspython==2.7.0




docopt==0.6.2




docstring_parser==0.16




durationpy==0.9




email_validator==2.2.0




fastavro==1.10.0




fasteners==0.19




filelock==3.18.0




firebase-admin==6.7.0




Flask==2.2.5




Flask-AppBuilder==4.5.3




Flask-Babel==2.0.0




Flask-Bcrypt==1.0.1




Flask-Caching==2.3.1




Flask-JWT-Extended==4.7.1




Flask-Limiter==3.12




Flask-Login==0.6.3




Flask-Session==0.5.0




Flask-SQLAlchemy==2.5.1




Flask-WTF==1.2.2




flatbuffers==25.2.10




flower==2.0.1




frozenlist==1.5.0




fsspec==2025.3.0




gast==0.6.0




gcloud-aio-auth==5.4.0




gcloud-aio-bigquery==7.1.0




gcloud-aio-storage==9.4.0




gcsfs==2025.3.0




google-ads==26.0.1




google-analytics-admin==0.23.6




google-api-core==2.24.2




google-api-python-client==2.166.0




google-apitools==0.5.32




google-auth==2.38.0




google-auth-httplib2==0.2.0




google-auth-oauthlib==1.2.1




google-cloud-access-context-manager==0.2.2




google-cloud-aiplatform==1.86.0




google-cloud-alloydb==0.4.5




google-cloud-appengine-logging==1.6.1




google-cloud-asset==3.29.2




google-cloud-audit-log==0.3.2




google-cloud-automl==2.16.3




google-cloud-batch==0.17.35




google-cloud-bigquery==3.31.0




google-cloud-bigquery-datatransfer==3.19.1




google-cloud-bigtable==2.30.0




google-cloud-build==3.31.1




google-cloud-common==1.5.1




google-cloud-compute==1.29.0




google-cloud-container==2.56.1




google-cloud-core==2.4.3




google-cloud-datacatalog==3.26.0




google-cloud-datacatalog-lineage==0.3.11




google-cloud-datacatalog-lineage-producer-client==0.2.2




google-cloud-dataflow-client==0.8.17




google-cloud-dataform==0.6.1




google-cloud-dataplex==2.9.0




google-cloud-dataproc==5.18.1




google-cloud-dataproc-metastore==1.18.2




google-cloud-datastore==2.20.2




google-cloud-dlp==3.29.0




google-cloud-documentai==3.3.0




google-cloud-filestore==1.13.1




google-cloud-firestore==2.20.1




google-cloud-kms==3.4.1




google-cloud-language==2.17.1




google-cloud-logging==3.11.4




google-cloud-managedkafka==0.1.9




google-cloud-memcache==1.12.1




google-cloud-monitoring==2.27.1




google-cloud-orchestration-airflow==1.17.3




google-cloud-org-policy==1.13.1




google-cloud-os-config==1.20.1




google-cloud-os-login==2.17.1




google-cloud-pubsub==2.29.0




google-cloud-pubsublite==0.6.1




google-cloud-redis==2.18.1




google-cloud-resource-manager==1.14.2




google-cloud-run==0.10.17




google-cloud-secret-manager==2.23.2




google-cloud-spanner==3.53.0




google-cloud-speech==2.31.1




google-cloud-storage==2.19.0




google-cloud-storage-transfer==1.16.1




google-cloud-tasks==2.19.2




google-cloud-texttospeech==2.25.1




google-cloud-translate==3.20.2




google-cloud-videointelligence==2.16.1




google-cloud-vision==3.10.1




google-cloud-workflows==1.18.0




google-crc32c==1.7.1




google-pasta==0.2.0




google-re2==1.1.20240702




google-resumable-media==2.7.2




googleapis-common-protos==1.69.2




greenlet==3.1.1




grpc-google-iam-v1==0.14.2




grpc-interceptor==0.15.4




grpcio==1.65.5




grpcio-gcp==0.2.2




grpcio-status==1.65.5




gunicorn==23.0.0




h11==0.14.0




h5py==3.13.0




hdfs==2.7.3




httpcore==1.0.7




httplib2==0.22.0




httpx==0.28.1




humanize==4.12.2




hvac==2.3.0




idna==3.10




immutabledict==4.2.1




importlib-metadata==6.11.0




inflection==0.5.1




iniconfig==2.1.0




isodate==0.6.1




itsdangerous==2.2.0




jaraco.classes==3.4.0




jaraco.context==6.0.1




jaraco.functools==4.1.0




jeepney==0.9.0




Jinja2==3.1.6




jmespath==1.0.1




joblib==1.4.2




json-merge-patch==0.3.0




jsonpickle==3.4.2




jsonschema==4.23.0




jsonschema-specifications==2024.10.1




keras==3.9.1




keyring==25.6.0




keyrings.google-artifactregistry-auth==1.1.2




kombu==5.5.1




kubernetes==31.0.0




kubernetes_asyncio==30.3.1




lazy-object-proxy==1.10.0




leather==0.4.0




libclang==18.1.1




limits==4.4.1




linkify-it-py==2.0.3




lockfile==0.12.2




looker-sdk==25.4.0




Mako==1.3.9




Markdown==3.7




markdown-it-py==3.0.0




MarkupSafe==3.0.2




marshmallow==3.26.1




marshmallow-oneofschema==3.1.1




marshmallow-sqlalchemy==0.28.2




mashumaro==3.14




mdit-py-plugins==0.4.2




mdurl==0.1.2




methodtools==0.4.7




ml_dtypes==0.5.1




more-itertools==10.6.0




msgpack==1.1.0




multidict==6.2.0




mysql-connector-python==9.2.0




mysqlclient==2.2.7




namex==0.0.8




networkx==3.4.2




numpy==1.26.4




oauth2client==4.1.3




oauthlib==3.2.2




objsize==0.7.1




openlineage-integration-common==1.30.1




openlineage-python==1.30.1




openlineage_sql==1.30.1




opentelemetry-api==1.31.1




opentelemetry-exporter-otlp==1.31.1




opentelemetry-exporter-otlp-proto-common==1.31.1




opentelemetry-exporter-otlp-proto-grpc==1.31.1




opentelemetry-exporter-otlp-proto-http==1.31.1




opentelemetry-proto==1.31.1




opentelemetry-sdk==1.31.1




opentelemetry-semantic-conventions==0.52b1




opt_einsum==3.4.0




optree==0.14.1




ordered-set==4.1.0




orjson==3.10.16




overrides==6.5.0




packaging==24.2




pandas==2.1.4




pandas-gbq==0.28.0




paramiko==3.5.1




parsedatetime==2.6




pathspec==0.12.1




pendulum==3.0.0




pip==23.2.1




pipdeptree==2.23.1




platformdirs==4.3.7




pluggy==1.5.0




prison==0.2.1




prometheus_client==0.21.1




prompt_toolkit==3.0.50




propcache==0.3.1




proto-plus==1.26.1




protobuf==5.29.4




psutil==7.0.0




psycopg2-binary==2.9.10




pyarrow==16.1.0




pyarrow-hotfix==0.6




pyasn1==0.6.1




pyasn1_modules==0.4.1




pycparser==2.22




pydantic==2.11.0




pydantic_core==2.33.0




pydata-google-auth==1.9.1




pydot==1.4.2




Pygments==2.19.1




PyJWT==2.10.1




pymongo==4.11.3




PyMySQL==1.1.1




PyNaCl==1.5.0




pyOpenSSL==25.0.0




pyparsing==3.2.3




pytest==8.3.5




python-daemon==3.1.2




python-dateutil==2.9.0.post0




python-http-client==3.3.7




python-nvd3==0.16.0




python-slugify==8.0.4




pytimeparse==1.1.8




pytz==2025.2




PyYAML==6.0.2




redis==5.2.1




referencing==0.36.2




regex==2024.11.6




requests==2.32.3




requests-oauthlib==2.0.0




requests-toolbelt==1.0.0




rfc3339-validator==0.1.4




rich==13.9.4




rich-argparse==1.7.0




rpds-py==0.24.0




rsa==4.9




scikit-learn==1.6.1




scipy==1.15.2




SecretStorage==3.3.3




sendgrid==6.11.0




setproctitle==1.3.5




setuptools==78.1.0




shapely==2.0.7




six==1.17.0




sniffio==1.3.1




snowplow-tracker==1.1.0




sortedcontainers==2.4.0




SQLAlchemy==1.4.54




sqlalchemy-bigquery==1.13.0




SQLAlchemy-JSONField==1.0.2




sqlalchemy-spanner==1.10.0




SQLAlchemy-Utils==0.41.2




sqlfluff==2.3.3




sqllineage==1.4.8




sqlparse==0.5.3




sshtunnel==0.4.0




starkbank-ecdsa==2.2.0




statsd==4.0.1




tabulate==0.9.0




tblib==3.0.0




tenacity==9.0.0




tensorboard==2.19.0




tensorboard-data-server==0.7.2




tensorflow==2.19.0




tensorflow-io-gcs-filesystem==0.37.1




termcolor==2.5.0




text-unidecode==1.3




threadpoolctl==3.6.0




time-machine==2.16.0




tornado==6.4.2




tqdm==4.67.1




typing_extensions==4.13.0




typing-inspection==0.4.0




tzdata==2025.1




uc-micro-py==1.0.3




universal_pathlib==0.2.6




uritemplate==4.1.1




urllib3==2.3.0




vine==5.1.0




virtualenv==20.28.1




wcwidth==0.2.13




websocket-client==1.8.0




websockets==15.0.1




Werkzeug==2.2.3




wheel==0.45.1




wirerope==1.0.0




wrapt==1.17.2




WTForms==3.1.2




yarl==1.18.3




zipp==3.21.0




zstandard==0.23.0










| 
April 17, 2025 | 
[July 01, 2026](#version-support-dates) | 
| 
|

| 
composer-3-airflow-2.10.2-build.13 | 
3.11.8 | 





Packages







absl-py==2.2.1




agate==1.9.1




aiodebug==2.3.0




aiofiles==24.1.0




aiohappyeyeballs==2.6.1




aiohttp==3.11.14




aiomysql==0.2.0




aiosignal==1.3.2




aiosqlite==0.21.0




alembic==1.15.1




amqp==5.3.1




annotated-types==0.7.0




anyio==4.9.0




apache-airflow==2.10.2+composer




apache-airflow-providers-apache-beam==6.0.3




apache-airflow-providers-celery==3.10.0




apache-airflow-providers-cncf-kubernetes==10.1.0




apache-airflow-providers-common-compat==1.5.1




apache-airflow-providers-common-io==1.5.1




apache-airflow-providers-common-sql==1.24.0




apache-airflow-providers-dbt-cloud==4.2.1




apache-airflow-providers-fab==1.3.0




apache-airflow-providers-ftp==3.12.3




apache-airflow-providers-google==14.0.0




apache-airflow-providers-hashicorp==4.1.0




apache-airflow-providers-http==5.2.1




apache-airflow-providers-imap==3.8.3




apache-airflow-providers-mysql==6.2.0




apache-airflow-providers-openlineage==2.1.1




apache-airflow-providers-postgres==6.1.1




apache-airflow-providers-sendgrid==4.0.1




apache-airflow-providers-smtp==2.0.1




apache-airflow-providers-sqlite==4.0.1




apache-airflow-providers-ssh==4.0.1




apache-airflow-providers-standard==0.1.1




apache-beam==2.63.0




apispec==6.8.1




appdirs==1.4.4




argcomplete==3.6.1




asgiref==3.8.1




astunparse==1.6.3




asyncpg==0.30.0




attrs==25.3.0




babel==2.17.0




backoff==2.2.1




backports.tarfile==1.2.0




bcrypt==4.3.0




billiard==4.2.1




blinker==1.9.0




CacheControl==0.14.2




cachelib==0.13.0




cachetools==5.5.2




cattrs==24.1.3




celery==5.4.0




certifi==2025.1.31




cffi==1.17.1




chardet==5.2.0




charset-normalizer==3.4.1




click==8.1.8




click-didyoumean==0.3.1




click-plugins==1.1.1




click-repl==0.3.0




clickclick==20.10.2




cloudpickle==2.2.1




colorama==0.4.6




colorlog==6.9.0




ConfigUpdater==3.2




connexion==2.14.2




crcmod==1.7




cron-descriptor==1.4.5




croniter==6.0.0




cryptography==44.0.2




daff==1.3.46




db-dtypes==1.4.2




dbt-adapters==1.14.3




dbt-bigquery==1.9.1




dbt-common==1.16.0




dbt-core==1.9.3




dbt-extractor==0.5.1




dbt-semantic-interfaces==0.7.4




decorator==5.2.1




deepdiff==7.0.1




Deprecated==1.2.18




diff_cover==9.2.4




dill==0.3.1.1




distlib==0.3.9




dnspython==2.7.0




docopt==0.6.2




docstring_parser==0.16




durationpy==0.9




email_validator==2.2.0




fastavro==1.10.0




fasteners==0.19




filelock==3.18.0




firebase-admin==6.7.0




Flask==2.2.5




Flask-AppBuilder==4.5.0




Flask-Babel==2.0.0




Flask-Bcrypt==1.0.1




Flask-Caching==2.3.1




Flask-JWT-Extended==4.7.1




Flask-Limiter==3.12




Flask-Login==0.6.3




Flask-Session==0.5.0




Flask-SQLAlchemy==2.5.1




Flask-WTF==1.2.2




flatbuffers==25.2.10




flower==2.0.1




frozenlist==1.5.0




fsspec==2025.3.0




gast==0.6.0




gcloud-aio-auth==5.4.0




gcloud-aio-bigquery==7.1.0




gcloud-aio-storage==9.4.0




gcsfs==2025.3.0




google-ads==26.0.1




google-analytics-admin==0.23.6




google-api-core==2.24.2




google-api-python-client==2.166.0




google-apitools==0.5.32




google-auth==2.38.0




google-auth-httplib2==0.2.0




google-auth-oauthlib==1.2.1




google-cloud-access-context-manager==0.2.2




google-cloud-aiplatform==1.86.0




google-cloud-alloydb==0.4.5




google-cloud-appengine-logging==1.6.1




google-cloud-asset==3.29.2




google-cloud-audit-log==0.3.2




google-cloud-automl==2.16.3




google-cloud-batch==0.17.35




google-cloud-bigquery==3.31.0




google-cloud-bigquery-datatransfer==3.19.1




google-cloud-bigtable==2.30.0




google-cloud-build==3.31.1




google-cloud-common==1.5.1




google-cloud-compute==1.28.0




google-cloud-container==2.56.1




google-cloud-core==2.4.3




google-cloud-datacatalog==3.26.0




google-cloud-datacatalog-lineage==0.3.11




google-cloud-datacatalog-lineage-producer-client==0.2.2




google-cloud-dataflow-client==0.8.17




google-cloud-dataform==0.6.1




google-cloud-dataplex==2.8.0




google-cloud-dataproc==5.18.1




google-cloud-dataproc-metastore==1.18.2




google-cloud-datastore==2.20.2




google-cloud-dlp==3.29.0




google-cloud-documentai==3.3.0




google-cloud-filestore==1.13.1




google-cloud-firestore==2.20.1




google-cloud-kms==3.4.1




google-cloud-language==2.17.1




google-cloud-logging==3.11.4




google-cloud-managedkafka==0.1.9




google-cloud-memcache==1.12.1




google-cloud-monitoring==2.27.1




google-cloud-orchestration-airflow==1.17.3




google-cloud-org-policy==1.13.1




google-cloud-os-config==1.20.1




google-cloud-os-login==2.17.1




google-cloud-pubsub==2.29.0




google-cloud-pubsublite==0.6.1




google-cloud-redis==2.18.1




google-cloud-resource-manager==1.14.2




google-cloud-run==0.10.17




google-cloud-secret-manager==2.23.2




google-cloud-spanner==3.53.0




google-cloud-speech==2.31.1




google-cloud-storage==2.19.0




google-cloud-storage-transfer==1.16.1




google-cloud-tasks==2.19.2




google-cloud-texttospeech==2.25.1




google-cloud-translate==3.20.2




google-cloud-videointelligence==2.16.1




google-cloud-vision==3.10.1




google-cloud-workflows==1.18.0




google-crc32c==1.7.1




google-pasta==0.2.0




google-re2==1.1.20240702




google-resumable-media==2.7.2




googleapis-common-protos==1.69.2




greenlet==3.1.1




grpc-google-iam-v1==0.14.2




grpc-interceptor==0.15.4




grpcio==1.65.5




grpcio-gcp==0.2.2




grpcio-status==1.65.5




gunicorn==23.0.0




h11==0.14.0




h5py==3.13.0




hdfs==2.7.3




httpcore==1.0.7




httplib2==0.22.0




httpx==0.28.1




humanize==4.12.2




hvac==2.3.0




idna==3.10




immutabledict==4.2.1




importlib-metadata==6.11.0




inflection==0.5.1




iniconfig==2.1.0




isodate==0.6.1




itsdangerous==2.2.0




jaraco.classes==3.4.0




jaraco.context==6.0.1




jaraco.functools==4.1.0




jeepney==0.9.0




Jinja2==3.1.6




jmespath==1.0.1




joblib==1.4.2




json-merge-patch==0.3.0




jsonpickle==3.4.2




jsonschema==4.23.0




jsonschema-specifications==2024.10.1




keras==3.9.1




keyring==25.6.0




keyrings.google-artifactregistry-auth==1.1.2




kombu==5.5.1




kubernetes==31.0.0




kubernetes_asyncio==30.3.1




lazy-object-proxy==1.10.0




leather==0.4.0




libclang==18.1.1




limits==4.4.1




linkify-it-py==2.0.3




lockfile==0.12.2




looker-sdk==25.4.0




Mako==1.3.9




Markdown==3.7




markdown-it-py==3.0.0




MarkupSafe==3.0.2




marshmallow==3.26.1




marshmallow-oneofschema==3.1.1




marshmallow-sqlalchemy==0.28.2




mashumaro==3.14




mdit-py-plugins==0.4.2




mdurl==0.1.2




methodtools==0.4.7




ml_dtypes==0.5.1




more-itertools==10.6.0




msgpack==1.1.0




multidict==6.2.0




mysql-connector-python==9.2.0




mysqlclient==2.2.7




namex==0.0.8




networkx==3.4.2




numpy==1.26.4




oauth2client==4.1.3




oauthlib==3.2.2




objsize==0.7.1




openlineage-integration-common==1.30.1




openlineage-python==1.30.1




openlineage_sql==1.30.1




opentelemetry-api==1.31.1




opentelemetry-exporter-otlp==1.31.1




opentelemetry-exporter-otlp-proto-common==1.31.1




opentelemetry-exporter-otlp-proto-grpc==1.31.1




opentelemetry-exporter-otlp-proto-http==1.31.1




opentelemetry-proto==1.31.1




opentelemetry-sdk==1.31.1




opentelemetry-semantic-conventions==0.52b1




opt_einsum==3.4.0




optree==0.14.1




ordered-set==4.1.0




orjson==3.10.16




overrides==6.5.0




packaging==24.2




pandas==2.1.4




pandas-gbq==0.28.0




paramiko==3.5.1




parsedatetime==2.6




pathspec==0.12.1




pendulum==3.0.0




pip==23.2.1




pipdeptree==2.23.1




platformdirs==4.3.7




pluggy==1.5.0




prison==0.2.1




prometheus_client==0.21.1




prompt_toolkit==3.0.50




propcache==0.3.1




proto-plus==1.26.1




protobuf==5.29.4




psutil==7.0.0




psycopg2-binary==2.9.10




pyarrow==16.1.0




pyarrow-hotfix==0.6




pyasn1==0.6.1




pyasn1_modules==0.4.1




pycparser==2.22




pydantic==2.10.6




pydantic_core==2.27.2




pydata-google-auth==1.9.1




pydot==1.4.2




Pygments==2.19.1




PyJWT==2.10.1




pymongo==4.11.3




PyMySQL==1.1.1




PyNaCl==1.5.0




pyOpenSSL==25.0.0




pyparsing==3.2.3




pytest==8.3.5




python-daemon==3.1.2




python-dateutil==2.9.0.post0




python-http-client==3.3.7




python-nvd3==0.16.0




python-slugify==8.0.4




pytimeparse==1.1.8




pytz==2025.2




PyYAML==6.0.2




redis==5.2.1




referencing==0.36.2




regex==2024.11.6




requests==2.32.3




requests-oauthlib==2.0.0




requests-toolbelt==1.0.0




rfc3339-validator==0.1.4




rich==13.9.4




rich-argparse==1.7.0




rpds-py==0.24.0




rsa==4.9




scikit-learn==1.6.1




scipy==1.15.2




SecretStorage==3.3.3




sendgrid==6.11.0




setproctitle==1.3.5




setuptools==78.1.0




shapely==2.0.7




six==1.17.0




sniffio==1.3.1




snowplow-tracker==1.1.0




sortedcontainers==2.4.0




SQLAlchemy==1.4.54




sqlalchemy-bigquery==1.13.0




SQLAlchemy-JSONField==1.0.2




sqlalchemy-spanner==1.10.0




SQLAlchemy-Utils==0.41.2




sqlfluff==2.3.3




sqllineage==1.4.8




sqlparse==0.5.3




sshtunnel==0.4.0




starkbank-ecdsa==2.2.0




statsd==4.0.1




tabulate==0.9.0




tblib==3.0.0




tenacity==9.0.0




tensorboard==2.19.0




tensorboard-data-server==0.7.2




tensorflow==2.19.0




tensorflow-io-gcs-filesystem==0.37.1




termcolor==2.5.0




text-unidecode==1.3




threadpoolctl==3.6.0




time-machine==2.16.0




tornado==6.4.2




tqdm==4.67.1




typing_extensions==4.13.0




tzdata==2025.1




uc-micro-py==1.0.3




unicodecsv==0.14.1




universal_pathlib==0.2.6




uritemplate==4.1.1




urllib3==2.3.0




vine==5.1.0




virtualenv==20.28.1




wcwidth==0.2.13




websocket-client==1.8.0




websockets==15.0.1




Werkzeug==2.2.3




wheel==0.45.1




wirerope==1.0.0




wrapt==1.17.2




WTForms==3.1.2




yarl==1.18.3




zipp==3.21.0




zstandard==0.23.0










| 
April 17, 2025 | 
April 17, 2026 | 
| 
|

| 
composer-3-airflow-2.9.3-build.20 | 
3.11.8 | 





Packages







absl-py==2.2.1




agate==1.9.1




aiodebug==2.3.0




aiofiles==24.1.0




aiohappyeyeballs==2.6.1




aiohttp==3.11.14




aiomysql==0.2.0




aiosignal==1.3.2




aiosqlite==0.21.0




alembic==1.15.1




amqp==5.3.1




annotated-types==0.7.0




anyio==4.9.0




apache-airflow==2.9.3+composer




apache-airflow-providers-apache-beam==6.0.3




apache-airflow-providers-celery==3.10.0




apache-airflow-providers-cncf-kubernetes==10.1.0




apache-airflow-providers-common-compat==1.5.1




apache-airflow-providers-common-io==1.5.1




apache-airflow-providers-common-sql==1.24.0




apache-airflow-providers-dbt-cloud==4.2.1




apache-airflow-providers-fab==1.2.2




apache-airflow-providers-ftp==3.12.3




apache-airflow-providers-google==14.0.0




apache-airflow-providers-hashicorp==4.1.0




apache-airflow-providers-http==5.2.1




apache-airflow-providers-imap==3.8.3




apache-airflow-providers-mysql==6.2.0




apache-airflow-providers-openlineage==2.1.1




apache-airflow-providers-postgres==6.1.1




apache-airflow-providers-sendgrid==4.0.1




apache-airflow-providers-smtp==2.0.1




apache-airflow-providers-sqlite==4.0.1




apache-airflow-providers-ssh==4.0.1




apache-airflow-providers-standard==0.1.1




apache-beam==2.63.0




apispec==6.8.1




appdirs==1.4.4




argcomplete==3.6.1




asgiref==3.8.1




astunparse==1.6.3




asyncpg==0.30.0




attrs==25.3.0




babel==2.17.0




backoff==2.2.1




backports.tarfile==1.2.0




bcrypt==4.3.0




billiard==4.2.1




blinker==1.9.0




CacheControl==0.14.2




cachelib==0.13.0




cachetools==5.5.2




cattrs==24.1.3




celery==5.4.0




certifi==2025.1.31




cffi==1.17.1




chardet==5.2.0




charset-normalizer==3.4.1




click==8.1.8




click-didyoumean==0.3.1




click-plugins==1.1.1




click-repl==0.3.0




clickclick==20.10.2




cloudpickle==2.2.1




colorama==0.4.6




colorlog==4.8.0




ConfigUpdater==3.2




connexion==2.14.2




crcmod==1.7




cron-descriptor==1.4.5




croniter==6.0.0




cryptography==44.0.2




daff==1.3.46




db-dtypes==1.4.2




dbt-adapters==1.14.3




dbt-bigquery==1.9.1




dbt-common==1.16.0




dbt-core==1.9.3




dbt-extractor==0.5.1




dbt-semantic-interfaces==0.7.4




decorator==5.2.1




deepdiff==7.0.1




Deprecated==1.2.18




diff_cover==9.2.4




dill==0.3.1.1




distlib==0.3.9




dnspython==2.7.0




docopt==0.6.2




docstring_parser==0.16




durationpy==0.9




email_validator==2.2.0




fastavro==1.10.0




fasteners==0.19




filelock==3.18.0




firebase-admin==6.7.0




Flask==2.2.5




Flask-AppBuilder==4.5.0




Flask-Babel==2.0.0




Flask-Bcrypt==1.0.1




Flask-Caching==2.3.1




Flask-JWT-Extended==4.7.1




Flask-Limiter==3.12




Flask-Login==0.6.3




Flask-Session==0.5.0




Flask-SQLAlchemy==2.5.1




Flask-WTF==1.2.2




flatbuffers==25.2.10




flower==2.0.1




frozenlist==1.5.0




fsspec==2025.3.0




gast==0.6.0




gcloud-aio-auth==5.4.0




gcloud-aio-bigquery==7.1.0




gcloud-aio-storage==9.4.0




gcsfs==2025.3.0




google-ads==26.0.1




google-analytics-admin==0.23.6




google-api-core==2.24.2




google-api-python-client==2.166.0




google-apitools==0.5.32




google-auth==2.38.0




google-auth-httplib2==0.2.0




google-auth-oauthlib==1.2.1




google-cloud-access-context-manager==0.2.2




google-cloud-aiplatform==1.86.0




google-cloud-alloydb==0.4.5




google-cloud-appengine-logging==1.6.1




google-cloud-asset==3.29.2




google-cloud-audit-log==0.3.2




google-cloud-automl==2.16.3




google-cloud-batch==0.17.35




google-cloud-bigquery==3.31.0




google-cloud-bigquery-datatransfer==3.19.1




google-cloud-bigtable==2.30.0




google-cloud-build==3.31.1




google-cloud-common==1.5.1




google-cloud-compute==1.28.0




google-cloud-container==2.56.1




google-cloud-core==2.4.3




google-cloud-datacatalog==3.26.0




google-cloud-datacatalog-lineage==0.3.11




google-cloud-datacatalog-lineage-producer-client==0.2.2




google-cloud-dataflow-client==0.8.17




google-cloud-dataform==0.6.1




google-cloud-dataplex==2.8.0




google-cloud-dataproc==5.18.1




google-cloud-dataproc-metastore==1.18.2




google-cloud-datastore==2.20.2




google-cloud-dlp==3.29.0




google-cloud-documentai==3.3.0




google-cloud-filestore==1.13.1




google-cloud-firestore==2.20.1




google-cloud-kms==3.4.1




google-cloud-language==2.17.1




google-cloud-logging==3.11.4




google-cloud-managedkafka==0.1.9




google-cloud-memcache==1.12.1




google-cloud-monitoring==2.27.1




google-cloud-orchestration-airflow==1.17.3




google-cloud-org-policy==1.13.1




google-cloud-os-config==1.20.1




google-cloud-os-login==2.17.1




google-cloud-pubsub==2.29.0




google-cloud-pubsublite==0.6.1




google-cloud-redis==2.18.1




google-cloud-resource-manager==1.14.2




google-cloud-run==0.10.17




google-cloud-secret-manager==2.23.2




google-cloud-spanner==3.53.0




google-cloud-speech==2.31.1




google-cloud-storage==2.19.0




google-cloud-storage-transfer==1.16.1




google-cloud-tasks==2.19.2




google-cloud-texttospeech==2.25.1




google-cloud-translate==3.20.2




google-cloud-videointelligence==2.16.1




google-cloud-vision==3.10.1




google-cloud-workflows==1.18.0




google-crc32c==1.7.1




google-pasta==0.2.0




google-re2==1.1.20240702




google-resumable-media==2.7.2




googleapis-common-protos==1.69.2




greenlet==3.1.1




grpc-google-iam-v1==0.14.2




grpc-interceptor==0.15.4




grpcio==1.65.5




grpcio-gcp==0.2.2




grpcio-status==1.65.5




gunicorn==23.0.0




h11==0.14.0




h5py==3.13.0




hdfs==2.7.3




httpcore==1.0.7




httplib2==0.22.0




httpx==0.28.1




humanize==4.12.2




hvac==2.3.0




idna==3.10




immutabledict==4.2.1




importlib-metadata==6.11.0




inflection==0.5.1




iniconfig==2.1.0




isodate==0.6.1




itsdangerous==2.2.0




jaraco.classes==3.4.0




jaraco.context==6.0.1




jaraco.functools==4.1.0




jeepney==0.9.0




Jinja2==3.1.6




jmespath==1.0.1




joblib==1.4.2




json-merge-patch==0.3.0




jsonpickle==3.4.2




jsonschema==4.23.0




jsonschema-specifications==2024.10.1




keras==3.9.1




keyring==25.6.0




keyrings.google-artifactregistry-auth==1.1.2




kombu==5.5.1




kubernetes==31.0.0




kubernetes_asyncio==30.3.1




lazy-object-proxy==1.10.0




leather==0.4.0




libclang==18.1.1




limits==4.4.1




linkify-it-py==2.0.3




lockfile==0.12.2




looker-sdk==25.4.0




Mako==1.3.9




Markdown==3.7




markdown-it-py==3.0.0




MarkupSafe==3.0.2




marshmallow==3.26.1




marshmallow-oneofschema==3.1.1




marshmallow-sqlalchemy==0.28.2




mashumaro==3.14




mdit-py-plugins==0.4.2




mdurl==0.1.2




methodtools==0.4.7




ml_dtypes==0.5.1




more-itertools==10.6.0




msgpack==1.1.0




multidict==6.2.0




mysql-connector-python==9.2.0




mysqlclient==2.2.7




namex==0.0.8




networkx==3.4.2




numpy==1.26.4




oauth2client==4.1.3




oauthlib==3.2.2




objsize==0.7.1




openlineage-integration-common==1.30.1




openlineage-python==1.30.1




openlineage_sql==1.30.1




opentelemetry-api==1.31.1




opentelemetry-exporter-otlp==1.31.1




opentelemetry-exporter-otlp-proto-common==1.31.1




opentelemetry-exporter-otlp-proto-grpc==1.31.1




opentelemetry-exporter-otlp-proto-http==1.31.1




opentelemetry-proto==1.31.1




opentelemetry-sdk==1.31.1




opentelemetry-semantic-conventions==0.52b1




opt_einsum==3.4.0




optree==0.14.1




ordered-set==4.1.0




orjson==3.10.16




overrides==6.5.0




packaging==24.2




pandas==2.1.4




pandas-gbq==0.28.0




paramiko==3.5.1




parsedatetime==2.6




pathspec==0.12.1




pendulum==3.0.0




pip==23.2.1




pipdeptree==2.23.1




platformdirs==4.3.7




pluggy==1.5.0




prison==0.2.1




prometheus_client==0.21.1




prompt_toolkit==3.0.50




propcache==0.3.1




proto-plus==1.26.1




protobuf==5.29.4




psutil==7.0.0




psycopg2-binary==2.9.10




pyarrow==16.1.0




pyarrow-hotfix==0.6




pyasn1==0.6.1




pyasn1_modules==0.4.1




pycparser==2.22




pydantic==2.10.6




pydantic_core==2.27.2




pydata-google-auth==1.9.1




pydot==1.4.2




Pygments==2.19.1




PyJWT==2.10.1




pymongo==4.11.3




PyMySQL==1.1.1




PyNaCl==1.5.0




pyOpenSSL==25.0.0




pyparsing==3.2.3




pytest==7.4.4




python-daemon==3.1.2




python-dateutil==2.9.0.post0




python-http-client==3.3.7




python-nvd3==0.16.0




python-slugify==8.0.4




pytimeparse==1.1.8




pytz==2025.2




PyYAML==6.0.2




redis==5.2.1




referencing==0.36.2




regex==2024.11.6




requests==2.32.3




requests-oauthlib==2.0.0




requests-toolbelt==1.0.0




rfc3339-validator==0.1.4




rich==13.9.4




rich-argparse==1.7.0




rpds-py==0.24.0




rsa==4.9




scikit-learn==1.6.1




scipy==1.15.2




SecretStorage==3.3.3




sendgrid==6.11.0




setproctitle==1.3.5




setuptools==78.1.0




shapely==2.0.7




six==1.17.0




sniffio==1.3.1




snowplow-tracker==1.1.0




sortedcontainers==2.4.0




SQLAlchemy==1.4.54




sqlalchemy-bigquery==1.13.0




SQLAlchemy-JSONField==1.0.2




sqlalchemy-spanner==1.10.0




SQLAlchemy-Utils==0.41.2




sqlfluff==2.3.3




sqllineage==1.4.8




sqlparse==0.5.3




sshtunnel==0.4.0




starkbank-ecdsa==2.2.0




statsd==4.0.1




tabulate==0.9.0




tblib==3.0.0




tenacity==9.0.0




tensorboard==2.19.0




tensorboard-data-server==0.7.2




tensorflow==2.19.0




tensorflow-io-gcs-filesystem==0.37.1




termcolor==2.5.0




text-unidecode==1.3




threadpoolctl==3.6.0




time-machine==2.16.0




tornado==6.4.2




tqdm==4.67.1




typing_extensions==4.13.0




tzdata==2025.1




uc-micro-py==1.0.3




unicodecsv==0.14.1




universal_pathlib==0.2.6




uritemplate==4.1.1




urllib3==2.3.0




vine==5.1.0




virtualenv==20.28.1




wcwidth==0.2.13




websocket-client==1.8.0




websockets==15.0.1




Werkzeug==2.2.3




wheel==0.45.1




wirerope==1.0.0




wrapt==1.17.2




WTForms==3.1.2




yarl==1.18.3




zipp==3.21.0




zstandard==0.23.0










| 
April 17, 2025 | 
[April 17, 2026](#version-support-dates) | 
| 
|

| 
composer-3-airflow-2.10.2-build.12 | 
3.11.8 | 





Packages







absl-py==2.1.0




agate==1.9.1




aiodebug==2.3.0




aiofiles==23.2.1




aiohappyeyeballs==2.6.1




aiohttp==3.11.13




aiomysql==0.2.0




aiosignal==1.3.2




aiosqlite==0.21.0




alembic==1.15.1




amqp==5.3.1




annotated-types==0.7.0




anyio==4.8.0




apache-airflow==2.10.2+composer




apache-airflow-providers-apache-beam==6.0.3




apache-airflow-providers-celery==3.10.0




apache-airflow-providers-cncf-kubernetes==10.1.0




apache-airflow-providers-common-compat==1.5.1




apache-airflow-providers-common-io==1.5.1




apache-airflow-providers-common-sql==1.24.0




apache-airflow-providers-dbt-cloud==4.2.1




apache-airflow-providers-fab==1.3.0




apache-airflow-providers-ftp==3.12.3




apache-airflow-providers-google==14.0.0




apache-airflow-providers-hashicorp==4.1.0




apache-airflow-providers-http==5.2.1




apache-airflow-providers-imap==3.8.3




apache-airflow-providers-mysql==6.2.0




apache-airflow-providers-openlineage==2.1.1




apache-airflow-providers-postgres==6.1.1




apache-airflow-providers-sendgrid==4.0.1




apache-airflow-providers-smtp==2.0.1




apache-airflow-providers-sqlite==4.0.1




apache-airflow-providers-ssh==4.0.1




apache-airflow-providers-standard==0.1.1




apache-beam==2.63.0




apispec==6.8.1




appdirs==1.4.4




argcomplete==3.6.0




asgiref==3.8.1




astunparse==1.6.3




asyncpg==0.30.0




attrs==25.3.0




babel==2.17.0




backoff==2.2.1




backports.tarfile==1.2.0




bcrypt==4.3.0




billiard==4.2.1




blinker==1.9.0




CacheControl==0.14.2




cachelib==0.13.0




cachetools==5.5.2




cattrs==24.1.2




celery==5.4.0




certifi==2025.1.31




cffi==1.17.1




chardet==5.2.0




charset-normalizer==3.4.1




click==8.1.8




click-didyoumean==0.3.1




click-plugins==1.1.1




click-repl==0.3.0




clickclick==20.10.2




cloudpickle==2.2.1




colorama==0.4.6




colorlog==6.9.0




ConfigUpdater==3.2




connexion==2.14.2




crcmod==1.7




cron-descriptor==1.4.5




croniter==6.0.0




cryptography==44.0.2




daff==1.3.46




db-dtypes==1.4.2




dbt-adapters==1.14.1




dbt-bigquery==1.9.1




dbt-common==1.15.0




dbt-core==1.9.3




dbt-extractor==0.5.1




dbt-semantic-interfaces==0.7.4




decorator==5.2.1




deepdiff==7.0.1




Deprecated==1.2.18




diff_cover==9.2.4




dill==0.3.1.1




distlib==0.3.9




dnspython==2.7.0




docopt==0.6.2




docstring_parser==0.16




durationpy==0.9




email_validator==2.2.0




fastavro==1.10.0




fasteners==0.19




filelock==3.18.0




firebase-admin==6.7.0




Flask==2.2.5




Flask-AppBuilder==4.5.0




Flask-Babel==2.0.0




Flask-Bcrypt==1.0.1




Flask-Caching==2.3.1




Flask-JWT-Extended==4.7.1




Flask-Limiter==3.11.0




Flask-Login==0.6.3




Flask-Session==0.5.0




Flask-SQLAlchemy==2.5.1




Flask-WTF==1.2.2




flatbuffers==25.2.10




flower==2.0.1




frozenlist==1.5.0




fsspec==2025.3.0




gast==0.6.0




gcloud-aio-auth==5.3.2




gcloud-aio-bigquery==7.1.0




gcloud-aio-storage==9.3.0




gcsfs==2025.3.0




google-ads==26.0.1




google-analytics-admin==0.23.5




google-api-core==2.24.2




google-api-python-client==2.164.0




google-apitools==0.5.32




google-auth==2.38.0




google-auth-httplib2==0.2.0




google-auth-oauthlib==1.2.1




google-cloud-access-context-manager==0.2.1




google-cloud-aiplatform==1.84.0




google-cloud-alloydb==0.4.3




google-cloud-appengine-logging==1.6.0




google-cloud-asset==3.29.1




google-cloud-audit-log==0.3.1




google-cloud-automl==2.16.2




google-cloud-batch==0.17.34




google-cloud-bigquery==3.30.0




google-cloud-bigquery-datatransfer==3.19.0




google-cloud-bigtable==2.29.0




google-cloud-build==3.31.0




google-cloud-common==1.5.0




google-cloud-compute==1.26.0




google-cloud-container==2.56.0




google-cloud-core==2.4.3




google-cloud-datacatalog==3.25.1




google-cloud-datacatalog-lineage==0.3.11




google-cloud-datacatalog-lineage-producer-client==0.2.2




google-cloud-dataflow-client==0.8.16




google-cloud-dataform==0.6.0




google-cloud-dataplex==2.7.1




google-cloud-dataproc==5.18.0




google-cloud-dataproc-metastore==1.18.1




google-cloud-datastore==2.20.2




google-cloud-dlp==3.28.0




google-cloud-documentai==3.2.0




google-cloud-filestore==1.13.0




google-cloud-firestore==2.20.1




google-cloud-kms==3.4.0




google-cloud-language==2.17.0




google-cloud-logging==3.11.4




google-cloud-managedkafka==0.1.7




google-cloud-memcache==1.12.0




google-cloud-monitoring==2.27.0




google-cloud-orchestration-airflow==1.17.0




google-cloud-org-policy==1.13.0




google-cloud-os-config==1.20.0




google-cloud-os-login==2.17.0




google-cloud-pubsub==2.28.0




google-cloud-pubsublite==0.6.1




google-cloud-redis==2.18.0




google-cloud-resource-manager==1.14.1




google-cloud-run==0.10.16




google-cloud-secret-manager==2.23.1




google-cloud-spanner==3.53.0




google-cloud-speech==2.31.0




google-cloud-storage==2.19.0




google-cloud-storage-transfer==1.16.0




google-cloud-tasks==2.19.1




google-cloud-texttospeech==2.25.0




google-cloud-translate==3.20.1




google-cloud-videointelligence==2.16.0




google-cloud-vision==3.10.0




google-cloud-workflows==1.17.0




google-crc32c==1.6.0




google-pasta==0.2.0




google-re2==1.1.20240702




google-resumable-media==2.7.2




googleapis-common-protos==1.69.1




greenlet==3.1.1




grpc-google-iam-v1==0.14.1




grpc-interceptor==0.15.4




grpcio==1.65.5




grpcio-gcp==0.2.2




grpcio-status==1.65.5




gunicorn==23.0.0




h11==0.14.0




h5py==3.13.0




hdfs==2.7.3




httpcore==1.0.7




httplib2==0.22.0




httpx==0.28.1




humanize==4.12.1




hvac==2.3.0




idna==3.10




immutabledict==4.2.1




importlib-metadata==6.11.0




inflection==0.5.1




iniconfig==2.0.0




isodate==0.6.1




itsdangerous==2.2.0




jaraco.classes==3.4.0




jaraco.context==6.0.1




jaraco.functools==4.1.0




jeepney==0.9.0




Jinja2==3.1.6




jmespath==1.0.1




joblib==1.4.2




json-merge-patch==0.2




jsonpickle==3.4.2




jsonschema==4.23.0




jsonschema-specifications==2024.10.1




keras==3.9.0




keyring==25.6.0




keyrings.google-artifactregistry-auth==1.1.2




kombu==5.5.0




kubernetes==31.0.0




kubernetes_asyncio==30.3.1




lazy-object-proxy==1.10.0




leather==0.4.0




libclang==18.1.1




limits==4.2




linkify-it-py==2.0.3




lockfile==0.12.2




looker-sdk==25.4.0




Mako==1.3.9




Markdown==3.7




markdown-it-py==3.0.0




MarkupSafe==3.0.2




marshmallow==3.26.1




marshmallow-oneofschema==3.1.1




marshmallow-sqlalchemy==0.28.2




mashumaro==3.14




mdit-py-plugins==0.4.2




mdurl==0.1.2




methodtools==0.4.7




ml_dtypes==0.5.1




more-itertools==10.6.0




msgpack==1.1.0




multidict==6.1.0




mysql-connector-python==9.2.0




mysqlclient==2.2.7




namex==0.0.8




networkx==3.4.2




numpy==1.26.4




oauth2client==4.1.3




oauthlib==3.2.2




objsize==0.7.1




openlineage-integration-common==1.29.0




openlineage-python==1.29.0




openlineage_sql==1.29.0




opentelemetry-api==1.31.0




opentelemetry-exporter-otlp==1.31.0




opentelemetry-exporter-otlp-proto-common==1.31.0




opentelemetry-exporter-otlp-proto-grpc==1.31.0




opentelemetry-exporter-otlp-proto-http==1.31.0




opentelemetry-proto==1.31.0




opentelemetry-sdk==1.31.0




opentelemetry-semantic-conventions==0.52b0




opt_einsum==3.4.0




optree==0.14.1




ordered-set==4.1.0




orjson==3.10.15




overrides==6.5.0




packaging==24.2




pandas==2.1.4




pandas-gbq==0.28.0




paramiko==3.5.1




parsedatetime==2.6




pathspec==0.12.1




pendulum==3.0.0




pip==23.2.1




pipdeptree==2.23.1




platformdirs==4.3.6




pluggy==1.5.0




prison==0.2.1




prometheus_client==0.21.1




prompt_toolkit==3.0.50




propcache==0.3.0




proto-plus==1.26.1




protobuf==5.29.3




psutil==7.0.0




psycopg2-binary==2.9.10




pyarrow==16.1.0




pyarrow-hotfix==0.6




pyasn1==0.6.1




pyasn1_modules==0.4.0




pycparser==2.22




pydantic==2.10.6




pydantic_core==2.27.2




pydata-google-auth==1.9.1




pydot==1.4.2




Pygments==2.19.1




PyJWT==2.10.1




pymongo==4.11.2




PyMySQL==1.1.1




PyNaCl==1.5.0




pyOpenSSL==25.0.0




pyparsing==3.2.1




pytest==8.3.5




python-daemon==3.1.2




python-dateutil==2.9.0.post0




python-http-client==3.3.7




python-nvd3==0.16.0




python-slugify==8.0.4




pytimeparse==1.1.8




pytz==2025.1




PyYAML==6.0.2




redis==5.2.1




referencing==0.36.2




regex==2024.11.6




requests==2.32.3




requests-oauthlib==2.0.0




requests-toolbelt==1.0.0




rfc3339-validator==0.1.4




rich==13.9.4




rich-argparse==1.7.0




rpds-py==0.23.1




rsa==4.9




scikit-learn==1.6.1




scipy==1.15.2




SecretStorage==3.3.3




sendgrid==6.11.0




setproctitle==1.3.5




setuptools==76.0.0




shapely==2.0.7




six==1.17.0




sniffio==1.3.1




snowplow-tracker==1.1.0




sortedcontainers==2.4.0




SQLAlchemy==1.4.54




sqlalchemy-bigquery==1.13.0




SQLAlchemy-JSONField==1.0.2




sqlalchemy-spanner==1.9.0




SQLAlchemy-Utils==0.41.2




sqlfluff==2.3.3




sqllineage==1.4.8




sqlparse==0.5.3




sshtunnel==0.4.0




starkbank-ecdsa==2.2.0




statsd==4.0.1




tabulate==0.9.0




tblib==3.0.0




tenacity==9.0.0




tensorboard==2.19.0




tensorboard-data-server==0.7.2




tensorflow==2.19.0




tensorflow-io-gcs-filesystem==0.37.1




termcolor==2.5.0




text-unidecode==1.3




threadpoolctl==3.6.0




time-machine==2.16.0




tornado==6.4.2




tqdm==4.67.1




typing_extensions==4.12.2




tzdata==2025.1




uc-micro-py==1.0.3




unicodecsv==0.14.1




universal_pathlib==0.2.6




uritemplate==4.1.1




urllib3==2.3.0




vine==5.1.0




virtualenv==20.28.1




wcwidth==0.2.13




websocket-client==1.8.0




websockets==15.0.1




Werkzeug==2.2.3




wheel==0.45.1




wirerope==1.0.0




wrapt==1.17.2




WTForms==3.1.2




yarl==1.18.3




zipp==3.21.0




zstandard==0.23.0










| 
March 26, 2025 | 
April 17, 2026 | 
Extended upgrade timeline version | 
|

| 
composer-3-airflow-2.9.3-build.19 | 
3.11.8 | 





Packages







absl-py==2.1.0




agate==1.9.1




aiodebug==2.3.0




aiofiles==23.2.1




aiohappyeyeballs==2.6.1




aiohttp==3.11.13




aiomysql==0.2.0




aiosignal==1.3.2




aiosqlite==0.21.0




alembic==1.15.1




amqp==5.3.1




annotated-types==0.7.0




anyio==4.8.0




apache-airflow==2.9.3+composer




apache-airflow-providers-apache-beam==6.0.3




apache-airflow-providers-celery==3.10.0




apache-airflow-providers-cncf-kubernetes==10.1.0




apache-airflow-providers-common-compat==1.5.1




apache-airflow-providers-common-io==1.5.1




apache-airflow-providers-common-sql==1.24.0




apache-airflow-providers-dbt-cloud==4.2.1




apache-airflow-providers-fab==1.2.2




apache-airflow-providers-ftp==3.12.3




apache-airflow-providers-google==14.0.0




apache-airflow-providers-hashicorp==4.1.0




apache-airflow-providers-http==5.2.1




apache-airflow-providers-imap==3.8.3




apache-airflow-providers-mysql==6.2.0




apache-airflow-providers-openlineage==2.1.1




apache-airflow-providers-postgres==6.1.1




apache-airflow-providers-sendgrid==4.0.1




apache-airflow-providers-smtp==2.0.1




apache-airflow-providers-sqlite==4.0.1




apache-airflow-providers-ssh==4.0.1




apache-airflow-providers-standard==0.1.1




apache-beam==2.63.0




apispec==6.8.1




appdirs==1.4.4




argcomplete==3.6.0




asgiref==3.8.1




astunparse==1.6.3




asyncpg==0.30.0




attrs==25.3.0




babel==2.17.0




backoff==2.2.1




backports.tarfile==1.2.0




bcrypt==4.3.0




billiard==4.2.1




blinker==1.9.0




CacheControl==0.14.2




cachelib==0.13.0




cachetools==5.5.2




cattrs==24.1.2




celery==5.4.0




certifi==2025.1.31




cffi==1.17.1




chardet==5.2.0




charset-normalizer==3.4.1




click==8.1.8




click-didyoumean==0.3.1




click-plugins==1.1.1




click-repl==0.3.0




clickclick==20.10.2




cloudpickle==2.2.1




colorama==0.4.6




colorlog==4.8.0




ConfigUpdater==3.2




connexion==2.14.2




crcmod==1.7




cron-descriptor==1.4.5




croniter==6.0.0




cryptography==44.0.2




daff==1.3.46




db-dtypes==1.4.2




dbt-adapters==1.14.1




dbt-bigquery==1.9.1




dbt-common==1.15.0




dbt-core==1.9.3




dbt-extractor==0.5.1




dbt-semantic-interfaces==0.7.4




decorator==5.2.1




deepdiff==7.0.1




Deprecated==1.2.18




diff_cover==9.2.4




dill==0.3.1.1




distlib==0.3.9




dnspython==2.7.0




docopt==0.6.2




docstring_parser==0.16




durationpy==0.9




email_validator==2.2.0




fastavro==1.10.0




fasteners==0.19




filelock==3.18.0




firebase-admin==6.7.0




Flask==2.2.5




Flask-AppBuilder==4.5.0




Flask-Babel==2.0.0




Flask-Bcrypt==1.0.1




Flask-Caching==2.3.1




Flask-JWT-Extended==4.7.1




Flask-Limiter==3.11.0




Flask-Login==0.6.3




Flask-Session==0.5.0




Flask-SQLAlchemy==2.5.1




Flask-WTF==1.2.2




flatbuffers==25.2.10




flower==2.0.1




frozenlist==1.5.0




fsspec==2025.3.0




gast==0.6.0




gcloud-aio-auth==5.3.2




gcloud-aio-bigquery==7.1.0




gcloud-aio-storage==9.3.0




gcsfs==2025.3.0




google-ads==26.0.1




google-analytics-admin==0.23.5




google-api-core==2.24.2




google-api-python-client==2.164.0




google-apitools==0.5.32




google-auth==2.38.0




google-auth-httplib2==0.2.0




google-auth-oauthlib==1.2.1




google-cloud-access-context-manager==0.2.1




google-cloud-aiplatform==1.84.0




google-cloud-alloydb==0.4.3




google-cloud-appengine-logging==1.6.0




google-cloud-asset==3.29.1




google-cloud-audit-log==0.3.1




google-cloud-automl==2.16.2




google-cloud-batch==0.17.34




google-cloud-bigquery==3.30.0




google-cloud-bigquery-datatransfer==3.19.0




google-cloud-bigtable==2.29.0




google-cloud-build==3.31.0




google-cloud-common==1.5.0




google-cloud-compute==1.26.0




google-cloud-container==2.56.0




google-cloud-core==2.4.3




google-cloud-datacatalog==3.25.1




google-cloud-datacatalog-lineage==0.3.11




google-cloud-datacatalog-lineage-producer-client==0.2.2




google-cloud-dataflow-client==0.8.16




google-cloud-dataform==0.6.0




google-cloud-dataplex==2.7.1




google-cloud-dataproc==5.18.0




google-cloud-dataproc-metastore==1.18.1




google-cloud-datastore==2.20.2




google-cloud-dlp==3.28.0




google-cloud-documentai==3.2.0




google-cloud-filestore==1.13.0




google-cloud-firestore==2.20.1




google-cloud-kms==3.4.0




google-cloud-language==2.17.0




google-cloud-logging==3.11.4




google-cloud-managedkafka==0.1.7




google-cloud-memcache==1.12.0




google-cloud-monitoring==2.27.0




google-cloud-orchestration-airflow==1.17.0




google-cloud-org-policy==1.13.0




google-cloud-os-config==1.20.0




google-cloud-os-login==2.17.0




google-cloud-pubsub==2.28.0




google-cloud-pubsublite==0.6.1




google-cloud-redis==2.18.0




google-cloud-resource-manager==1.14.1




google-cloud-run==0.10.16




google-cloud-secret-manager==2.23.1




google-cloud-spanner==3.53.0




google-cloud-speech==2.31.0




google-cloud-storage==2.19.0




google-cloud-storage-transfer==1.16.0




google-cloud-tasks==2.19.1




google-cloud-texttospeech==2.25.0




google-cloud-translate==3.20.1




google-cloud-videointelligence==2.16.0




google-cloud-vision==3.10.0




google-cloud-workflows==1.17.0




google-crc32c==1.6.0




google-pasta==0.2.0




google-re2==1.1.20240702




google-resumable-media==2.7.2




googleapis-common-protos==1.69.1




greenlet==3.1.1




grpc-google-iam-v1==0.14.1




grpc-interceptor==0.15.4




grpcio==1.65.5




grpcio-gcp==0.2.2




grpcio-status==1.65.5




gunicorn==23.0.0




h11==0.14.0




h5py==3.13.0




hdfs==2.7.3




httpcore==1.0.7




httplib2==0.22.0




httpx==0.28.1




humanize==4.12.1




hvac==2.3.0




idna==3.10




immutabledict==4.2.1




importlib-metadata==6.11.0




inflection==0.5.1




iniconfig==2.0.0




isodate==0.6.1




itsdangerous==2.2.0




jaraco.classes==3.4.0




jaraco.context==6.0.1




jaraco.functools==4.1.0




jeepney==0.9.0




Jinja2==3.1.6




jmespath==1.0.1




joblib==1.4.2




json-merge-patch==0.2




jsonpickle==3.4.2




jsonschema==4.23.0




jsonschema-specifications==2024.10.1




keras==3.9.0




keyring==25.6.0




keyrings.google-artifactregistry-auth==1.1.2




kombu==5.5.0




kubernetes==31.0.0




kubernetes_asyncio==30.3.1




lazy-object-proxy==1.10.0




leather==0.4.0




libclang==18.1.1




limits==4.2




linkify-it-py==2.0.3




lockfile==0.12.2




looker-sdk==25.4.0




Mako==1.3.9




Markdown==3.7




markdown-it-py==3.0.0




MarkupSafe==3.0.2




marshmallow==3.26.1




marshmallow-oneofschema==3.1.1




marshmallow-sqlalchemy==0.28.2




mashumaro==3.14




mdit-py-plugins==0.4.2




mdurl==0.1.2




methodtools==0.4.7




ml_dtypes==0.5.1




more-itertools==10.6.0




msgpack==1.1.0




multidict==6.1.0




mysql-connector-python==9.2.0




mysqlclient==2.2.7




namex==0.0.8




networkx==3.4.2




numpy==1.26.4




oauth2client==4.1.3




oauthlib==3.2.2




objsize==0.7.1




openlineage-integration-common==1.29.0




openlineage-python==1.29.0




openlineage_sql==1.29.0




opentelemetry-api==1.31.0




opentelemetry-exporter-otlp==1.31.0




opentelemetry-exporter-otlp-proto-common==1.31.0




opentelemetry-exporter-otlp-proto-grpc==1.31.0




opentelemetry-exporter-otlp-proto-http==1.31.0




opentelemetry-proto==1.31.0




opentelemetry-sdk==1.31.0




opentelemetry-semantic-conventions==0.52b0




opt_einsum==3.4.0




optree==0.14.1




ordered-set==4.1.0




orjson==3.10.15




overrides==6.5.0




packaging==24.2




pandas==2.1.4




pandas-gbq==0.28.0




paramiko==3.5.1




parsedatetime==2.6




pathspec==0.12.1




pendulum==3.0.0




pip==23.2.1




pipdeptree==2.23.1




platformdirs==4.3.6




pluggy==1.5.0




prison==0.2.1




prometheus_client==0.21.1




prompt_toolkit==3.0.50




propcache==0.3.0




proto-plus==1.26.1




protobuf==5.29.3




psutil==7.0.0




psycopg2-binary==2.9.10




pyarrow==16.1.0




pyarrow-hotfix==0.6




pyasn1==0.6.1




pyasn1_modules==0.4.0




pycparser==2.22




pydantic==2.10.6




pydantic_core==2.27.2




pydata-google-auth==1.9.1




pydot==1.4.2




Pygments==2.19.1




PyJWT==2.10.1




pymongo==4.11.2




PyMySQL==1.1.1




PyNaCl==1.5.0




pyOpenSSL==25.0.0




pyparsing==3.2.1




pytest==7.4.4




python-daemon==3.1.2




python-dateutil==2.9.0.post0




python-http-client==3.3.7




python-nvd3==0.16.0




python-slugify==8.0.4




pytimeparse==1.1.8




pytz==2025.1




PyYAML==6.0.2




redis==5.2.1




referencing==0.36.2




regex==2024.11.6




requests==2.32.3




requests-oauthlib==2.0.0




requests-toolbelt==1.0.0




rfc3339-validator==0.1.4




rich==13.9.4




rich-argparse==1.7.0




rpds-py==0.23.1




rsa==4.9




scikit-learn==1.6.1




scipy==1.15.2




SecretStorage==3.3.3




sendgrid==6.11.0




setproctitle==1.3.5




setuptools==76.0.0




shapely==2.0.7




six==1.17.0




sniffio==1.3.1




snowplow-tracker==1.1.0




sortedcontainers==2.4.0




SQLAlchemy==1.4.54




sqlalchemy-bigquery==1.13.0




SQLAlchemy-JSONField==1.0.2




sqlalchemy-spanner==1.9.0




SQLAlchemy-Utils==0.41.2




sqlfluff==2.3.3




sqllineage==1.4.8




sqlparse==0.5.3




sshtunnel==0.4.0




starkbank-ecdsa==2.2.0




statsd==4.0.1




tabulate==0.9.0




tblib==3.0.0




tenacity==9.0.0




tensorboard==2.19.0




tensorboard-data-server==0.7.2




tensorflow==2.19.0




tensorflow-io-gcs-filesystem==0.37.1




termcolor==2.5.0




text-unidecode==1.3




threadpoolctl==3.6.0




time-machine==2.16.0




tornado==6.4.2




tqdm==4.67.1




typing_extensions==4.12.2




tzdata==2025.1




uc-micro-py==1.0.3




unicodecsv==0.14.1




universal_pathlib==0.2.6




uritemplate==4.1.1




urllib3==2.3.0




vine==5.1.0




virtualenv==20.28.1




wcwidth==0.2.13




websocket-client==1.8.0




websockets==15.0.1




Werkzeug==2.2.3




wheel==0.45.1




wirerope==1.0.0




wrapt==1.17.2




WTForms==3.1.2




yarl==1.18.3




zipp==3.21.0




zstandard==0.23.0










| 
March 26, 2025 | 
[March 26, 2026](#version-support-dates) | 
Extended upgrade timeline version | 
|

| 
composer-3-airflow-2.10.2-build.11 | 
3.11.8 | 





Packages







absl-py==2.1.0




agate==1.9.1




aiodebug==2.3.0




aiofiles==23.2.1




aiohappyeyeballs==2.4.6




aiohttp==3.11.12




aiomysql==0.2.0




aiosignal==1.3.2




aiosqlite==0.21.0




alembic==1.14.1




amqp==5.3.1




annotated-types==0.7.0




anyio==4.8.0




apache-airflow==2.10.2+composer




apache-airflow-providers-apache-beam==6.0.0




apache-airflow-providers-celery==3.10.0




apache-airflow-providers-cncf-kubernetes==10.1.0




apache-airflow-providers-common-compat==1.3.0




apache-airflow-providers-common-io==1.5.0




apache-airflow-providers-common-sql==1.21.0




apache-airflow-providers-dbt-cloud==4.0.0




apache-airflow-providers-fab==1.3.0




apache-airflow-providers-ftp==3.12.0




apache-airflow-providers-google==10.26.0




apache-airflow-providers-hashicorp==4.0.0




apache-airflow-providers-http==5.0.0




apache-airflow-providers-imap==3.8.0




apache-airflow-providers-mysql==6.0.0




apache-airflow-providers-openlineage==2.0.0




apache-airflow-providers-postgres==5.14.0




apache-airflow-providers-sendgrid==4.0.0




apache-airflow-providers-smtp==1.9.0




apache-airflow-providers-sqlite==4.0.0




apache-airflow-providers-ssh==4.0.0




apache-airflow-providers-standard==0.0.3




apache-beam==2.63.0




apispec==6.8.1




appdirs==1.4.4




argcomplete==3.5.3




asgiref==3.8.1




astunparse==1.6.3




attrs==25.1.0




babel==2.17.0




backoff==2.2.1




backports.tarfile==1.2.0




bcrypt==4.2.1




billiard==4.2.1




blinker==1.9.0




CacheControl==0.14.2




cachelib==0.9.0




cachetools==5.5.1




cattrs==24.1.2




celery==5.4.0




certifi==2025.1.31




cffi==1.17.1




chardet==5.2.0




charset-normalizer==3.4.1




click==8.1.8




click-didyoumean==0.3.1




click-plugins==1.1.1




click-repl==0.3.0




clickclick==20.10.2




cloudpickle==2.2.1




colorama==0.4.6




colorlog==6.9.0




ConfigUpdater==3.2




connexion==2.14.2




crcmod==1.7




cron-descriptor==1.4.5




croniter==6.0.0




cryptography==44.0.1




daff==1.3.46




db-dtypes==1.4.1




dbt-adapters==1.14.0




dbt-bigquery==1.9.1




dbt-common==1.15.0




dbt-core==1.9.2




dbt-extractor==0.5.1




dbt-semantic-interfaces==0.7.4




decorator==5.1.1




deepdiff==7.0.1




Deprecated==1.2.18




diff_cover==9.2.3




dill==0.3.1.1




distlib==0.3.9




dnspython==2.7.0




docopt==0.6.2




docstring_parser==0.16




durationpy==0.9




email_validator==2.2.0




fastavro==1.10.0




fasteners==0.19




filelock==3.17.0




firebase-admin==6.6.0




Flask==2.2.5




Flask-AppBuilder==4.5.0




Flask-Babel==2.0.0




Flask-Bcrypt==1.0.1




Flask-Caching==2.3.0




Flask-JWT-Extended==4.7.1




Flask-Limiter==3.10.1




Flask-Login==0.6.3




Flask-Session==0.5.0




Flask-SQLAlchemy==2.5.1




Flask-WTF==1.2.2




flatbuffers==25.2.10




flower==2.0.1




frozenlist==1.5.0




fsspec==2025.2.0




gast==0.6.0




gcloud-aio-auth==5.3.2




gcloud-aio-bigquery==7.1.0




gcloud-aio-storage==9.3.0




gcsfs==2025.2.0




google-ads==25.1.0




google-analytics-admin==0.23.4




google-api-core==2.24.1




google-api-python-client==2.161.0




google-apitools==0.5.32




google-auth==2.38.0




google-auth-httplib2==0.2.0




google-auth-oauthlib==1.2.1




google-cloud-access-context-manager==0.2.1




google-cloud-aiplatform==1.81.0




google-cloud-appengine-logging==1.6.0




google-cloud-asset==3.29.0




google-cloud-audit-log==0.3.0




google-cloud-automl==2.16.0




google-cloud-batch==0.17.34




google-cloud-bigquery==3.29.0




google-cloud-bigquery-datatransfer==3.19.0




google-cloud-bigtable==2.28.1




google-cloud-build==3.30.0




google-cloud-common==1.5.0




google-cloud-compute==1.25.0




google-cloud-container==2.56.0




google-cloud-core==2.4.1




google-cloud-datacatalog==3.25.0




google-cloud-datacatalog-lineage==0.3.11




google-cloud-datacatalog-lineage-producer-client==0.2.2




google-cloud-dataflow-client==0.8.16




google-cloud-dataform==0.5.15




google-cloud-dataplex==2.7.0




google-cloud-dataproc==5.17.0




google-cloud-dataproc-metastore==1.18.0




google-cloud-datastore==2.20.2




google-cloud-dlp==3.27.0




google-cloud-documentai==3.2.0




google-cloud-filestore==1.12.0




google-cloud-firestore==2.20.0




google-cloud-kms==3.3.0




google-cloud-language==2.17.0




google-cloud-logging==3.11.4




google-cloud-memcache==1.12.0




google-cloud-monitoring==2.27.0




google-cloud-orchestration-airflow==1.17.0




google-cloud-org-policy==1.13.0




google-cloud-os-config==1.20.0




google-cloud-os-login==2.17.0




google-cloud-pubsub==2.28.0




google-cloud-pubsublite==0.6.1




google-cloud-redis==2.17.0




google-cloud-resource-manager==1.14.0




google-cloud-run==0.10.15




google-cloud-secret-manager==2.23.0




google-cloud-spanner==3.51.0




google-cloud-speech==2.31.0




google-cloud-storage==2.19.0




google-cloud-storage-transfer==1.16.0




google-cloud-tasks==2.19.0




google-cloud-texttospeech==2.25.0




google-cloud-translate==3.20.0




google-cloud-videointelligence==2.16.0




google-cloud-vision==3.10.0




google-cloud-workflows==1.17.0




google-crc32c==1.6.0




google-pasta==0.2.0




google-re2==1.1.20240702




google-resumable-media==2.7.2




googleapis-common-protos==1.67.0




greenlet==3.1.1




grpc-google-iam-v1==0.14.0




grpc-interceptor==0.15.4




grpcio==1.65.5




grpcio-gcp==0.2.2




grpcio-status==1.65.5




gunicorn==23.0.0




h11==0.14.0




h5py==3.13.0




hdfs==2.7.3




httpcore==1.0.7




httplib2==0.22.0




httpx==0.28.1




humanize==4.12.1




hvac==2.3.0




idna==3.10




immutabledict==4.2.1




importlib-metadata==6.11.0




inflection==0.5.1




iniconfig==2.0.0




isodate==0.6.1




itsdangerous==2.2.0




jaraco.classes==3.4.0




jaraco.context==6.0.1




jaraco.functools==4.1.0




jeepney==0.8.0




Jinja2==3.1.5




jmespath==1.0.1




joblib==1.4.2




json-merge-patch==0.2




jsonpickle==3.4.2




jsonschema==4.23.0




jsonschema-specifications==2024.10.1




keras==3.8.0




keyring==25.6.0




keyrings.google-artifactregistry-auth==1.1.2




kombu==5.4.2




kubernetes==31.0.0




kubernetes_asyncio==30.3.1




lazy-object-proxy==1.10.0




leather==0.4.0




libclang==18.1.1




limits==4.0.1




linkify-it-py==2.0.3




lockfile==0.12.2




looker-sdk==25.2.0




Mako==1.3.9




Markdown==3.7




markdown-it-py==3.0.0




MarkupSafe==3.0.2




marshmallow==3.26.1




marshmallow-oneofschema==3.1.1




marshmallow-sqlalchemy==0.28.2




mashumaro==3.14




mdit-py-plugins==0.4.2




mdurl==0.1.2




methodtools==0.4.7




ml-dtypes==0.4.1




more-itertools==10.6.0




msgpack==1.1.0




multidict==6.1.0




mysql-connector-python==9.2.0




mysqlclient==2.2.7




namex==0.0.8




networkx==3.4.2




numpy==1.26.4




oauth2client==4.1.3




oauthlib==3.2.2




objsize==0.7.1




openlineage-integration-common==1.28.0




openlineage-python==1.28.0




openlineage_sql==1.28.0




opentelemetry-api==1.30.0




opentelemetry-exporter-otlp==1.30.0




opentelemetry-exporter-otlp-proto-common==1.30.0




opentelemetry-exporter-otlp-proto-grpc==1.30.0




opentelemetry-exporter-otlp-proto-http==1.30.0




opentelemetry-proto==1.30.0




opentelemetry-sdk==1.30.0




opentelemetry-semantic-conventions==0.51b0




opt_einsum==3.4.0




optree==0.14.0




ordered-set==4.1.0




orjson==3.10.15




overrides==6.5.0




packaging==24.2




pandas==2.1.4




pandas-gbq==0.27.0




paramiko==3.5.1




parsedatetime==2.6




pathspec==0.12.1




pendulum==3.0.0




pip==23.2.1




pipdeptree==2.23.1




platformdirs==4.3.6




pluggy==1.5.0




prison==0.2.1




prometheus_client==0.21.1




prompt_toolkit==3.0.50




propcache==0.2.1




proto-plus==1.26.0




protobuf==5.29.3




psutil==7.0.0




psycopg2-binary==2.9.10




pyarrow==16.1.0




pyarrow-hotfix==0.6




pyasn1==0.6.1




pyasn1_modules==0.4.0




pycparser==2.22




pydantic==2.10.6




pydantic_core==2.27.2




pydata-google-auth==1.9.1




pydot==1.4.2




Pygments==2.19.1




PyJWT==2.10.1




pymongo==4.11.1




PyMySQL==1.1.1




PyNaCl==1.5.0




pyOpenSSL==25.0.0




pyparsing==3.2.1




pytest==8.3.4




python-daemon==3.1.2




python-dateutil==2.9.0.post0




python-http-client==3.3.7




python-nvd3==0.16.0




python-slugify==8.0.4




pytimeparse==1.1.8




pytz==2025.1




PyYAML==6.0.2




redis==5.2.1




referencing==0.36.2




regex==2024.11.6




requests==2.32.3




requests-oauthlib==2.0.0




requests-toolbelt==1.0.0




rfc3339-validator==0.1.4




rich==13.9.4




rich-argparse==1.7.0




rpds-py==0.22.3




rsa==4.9




scikit-learn==1.6.1




scipy==1.15.2




SecretStorage==3.3.3




sendgrid==6.11.0




setproctitle==1.3.4




setuptools==75.8.0




shapely==2.0.7




six==1.17.0




sniffio==1.3.1




snowplow-tracker==1.0.4




sortedcontainers==2.4.0




SQLAlchemy==1.4.54




sqlalchemy-bigquery==1.12.1




SQLAlchemy-JSONField==1.0.2




sqlalchemy-spanner==1.8.0




SQLAlchemy-Utils==0.41.2




sqlfluff==2.3.3




sqllineage==1.4.8




sqlparse==0.5.3




sshtunnel==0.4.0




starkbank-ecdsa==2.2.0




statsd==4.0.1




tabulate==0.9.0




tblib==3.0.0




tenacity==9.0.0




tensorboard==2.18.0




tensorboard-data-server==0.7.2




tensorflow==2.18.0




tensorflow-io-gcs-filesystem==0.37.1




termcolor==2.5.0




text-unidecode==1.3




threadpoolctl==3.5.0




time-machine==2.16.0




tornado==6.4.2




tqdm==4.67.1




types-requests==2.32.0.20241016




typing_extensions==4.12.2




tzdata==2025.1




uc-micro-py==1.0.3




unicodecsv==0.14.1




universal_pathlib==0.2.6




uritemplate==4.1.1




urllib3==2.3.0




vine==5.1.0




virtualenv==20.28.1




wcwidth==0.2.13




websocket-client==1.8.0




websockets==15.0




Werkzeug==2.2.3




wheel==0.45.1




wirerope==1.0.0




wrapt==1.17.2




WTForms==3.1.2




yarl==1.18.3




zipp==3.21.0




zstandard==0.23.0










| 
March 11, 2025 | 
April 17, 2026 | 
| 
|

| 
composer-3-airflow-2.9.3-build.18 | 
3.11.8 | 





Packages







absl-py==2.1.0




agate==1.9.1




aiodebug==2.3.0




aiofiles==23.2.1




aiohappyeyeballs==2.4.6




aiohttp==3.11.12




aiomysql==0.2.0




aiosignal==1.3.2




aiosqlite==0.21.0




alembic==1.14.1




amqp==5.3.1




annotated-types==0.7.0




anyio==4.8.0




apache-airflow==2.9.3+composer




apache-airflow-providers-apache-beam==6.0.0




apache-airflow-providers-celery==3.10.0




apache-airflow-providers-cncf-kubernetes==10.1.0




apache-airflow-providers-common-compat==1.3.0




apache-airflow-providers-common-io==1.5.0




apache-airflow-providers-common-sql==1.21.0




apache-airflow-providers-dbt-cloud==4.0.0




apache-airflow-providers-fab==1.2.2




apache-airflow-providers-ftp==3.12.0




apache-airflow-providers-google==10.26.0




apache-airflow-providers-hashicorp==4.0.0




apache-airflow-providers-http==5.0.0




apache-airflow-providers-imap==3.8.0




apache-airflow-providers-mysql==6.0.0




apache-airflow-providers-openlineage==2.0.0




apache-airflow-providers-postgres==5.14.0




apache-airflow-providers-sendgrid==4.0.0




apache-airflow-providers-smtp==1.9.0




apache-airflow-providers-sqlite==4.0.0




apache-airflow-providers-ssh==4.0.0




apache-airflow-providers-standard==0.0.3




apache-beam==2.63.0




apispec==6.8.1




appdirs==1.4.4




argcomplete==3.5.3




asgiref==3.8.1




astunparse==1.6.3




attrs==25.1.0




babel==2.17.0




backoff==2.2.1




backports.tarfile==1.2.0




bcrypt==4.2.1




billiard==4.2.1




blinker==1.9.0




CacheControl==0.14.2




cachelib==0.9.0




cachetools==5.5.1




cattrs==24.1.2




celery==5.4.0




certifi==2025.1.31




cffi==1.17.1




chardet==5.2.0




charset-normalizer==3.4.1




click==8.1.8




click-didyoumean==0.3.1




click-plugins==1.1.1




click-repl==0.3.0




clickclick==20.10.2




cloudpickle==2.2.1




colorama==0.4.6




colorlog==4.8.0




ConfigUpdater==3.2




connexion==2.14.2




crcmod==1.7




cron-descriptor==1.4.5




croniter==6.0.0




cryptography==44.0.1




daff==1.3.46




db-dtypes==1.4.1




dbt-adapters==1.14.0




dbt-bigquery==1.9.1




dbt-common==1.15.0




dbt-core==1.9.2




dbt-extractor==0.5.1




dbt-semantic-interfaces==0.7.4




decorator==5.1.1




deepdiff==7.0.1




Deprecated==1.2.18




diff_cover==9.2.3




dill==0.3.1.1




distlib==0.3.9




dnspython==2.7.0




docopt==0.6.2




docstring_parser==0.16




durationpy==0.9




email_validator==2.2.0




fastavro==1.10.0




fasteners==0.19




filelock==3.17.0




firebase-admin==6.6.0




Flask==2.2.5




Flask-AppBuilder==4.5.0




Flask-Babel==2.0.0




Flask-Bcrypt==1.0.1




Flask-Caching==2.3.0




Flask-JWT-Extended==4.7.1




Flask-Limiter==3.10.1




Flask-Login==0.6.3




Flask-Session==0.5.0




Flask-SQLAlchemy==2.5.1




Flask-WTF==1.2.2




flatbuffers==25.2.10




flower==2.0.1




frozenlist==1.5.0




fsspec==2025.2.0




gast==0.6.0




gcloud-aio-auth==5.3.2




gcloud-aio-bigquery==7.1.0




gcloud-aio-storage==9.3.0




gcsfs==2025.2.0




google-ads==25.1.0




google-analytics-admin==0.23.4




google-api-core==2.24.1




google-api-python-client==2.161.0




google-apitools==0.5.32




google-auth==2.38.0




google-auth-httplib2==0.2.0




google-auth-oauthlib==1.2.1




google-cloud-access-context-manager==0.2.1




google-cloud-aiplatform==1.81.0




google-cloud-appengine-logging==1.6.0




google-cloud-asset==3.29.0




google-cloud-audit-log==0.3.0




google-cloud-automl==2.16.0




google-cloud-batch==0.17.34




google-cloud-bigquery==3.29.0




google-cloud-bigquery-datatransfer==3.19.0




google-cloud-bigtable==2.28.1




google-cloud-build==3.30.0




google-cloud-common==1.5.0




google-cloud-compute==1.25.0




google-cloud-container==2.56.0




google-cloud-core==2.4.1




google-cloud-datacatalog==3.25.0




google-cloud-datacatalog-lineage==0.3.11




google-cloud-datacatalog-lineage-producer-client==0.2.2




google-cloud-dataflow-client==0.8.16




google-cloud-dataform==0.5.15




google-cloud-dataplex==2.7.0




google-cloud-dataproc==5.17.0




google-cloud-dataproc-metastore==1.18.0




google-cloud-datastore==2.20.2




google-cloud-dlp==3.27.0




google-cloud-documentai==3.2.0




google-cloud-filestore==1.12.0




google-cloud-firestore==2.20.0




google-cloud-kms==3.3.0




google-cloud-language==2.17.0




google-cloud-logging==3.11.4




google-cloud-memcache==1.12.0




google-cloud-monitoring==2.27.0




google-cloud-orchestration-airflow==1.17.0




google-cloud-org-policy==1.13.0




google-cloud-os-config==1.20.0




google-cloud-os-login==2.17.0




google-cloud-pubsub==2.28.0




google-cloud-pubsublite==0.6.1




google-cloud-redis==2.17.0




google-cloud-resource-manager==1.14.0




google-cloud-run==0.10.15




google-cloud-secret-manager==2.23.0




google-cloud-spanner==3.51.0




google-cloud-speech==2.31.0




google-cloud-storage==2.19.0




google-cloud-storage-transfer==1.16.0




google-cloud-tasks==2.19.0




google-cloud-texttospeech==2.25.0




google-cloud-translate==3.20.0




google-cloud-videointelligence==2.16.0




google-cloud-vision==3.10.0




google-cloud-workflows==1.17.0




google-crc32c==1.6.0




google-pasta==0.2.0




google-re2==1.1.20240702




google-resumable-media==2.7.2




googleapis-common-protos==1.67.0




greenlet==3.1.1




grpc-google-iam-v1==0.14.0




grpc-interceptor==0.15.4




grpcio==1.65.5




grpcio-gcp==0.2.2




grpcio-status==1.65.5




gunicorn==23.0.0




h11==0.14.0




h5py==3.13.0




hdfs==2.7.3




httpcore==1.0.7




httplib2==0.22.0




httpx==0.28.1




humanize==4.12.1




hvac==2.3.0




idna==3.10




immutabledict==4.2.1




importlib-metadata==6.11.0




inflection==0.5.1




iniconfig==2.0.0




isodate==0.6.1




itsdangerous==2.2.0




jaraco.classes==3.4.0




jaraco.context==6.0.1




jaraco.functools==4.1.0




jeepney==0.8.0




Jinja2==3.1.5




jmespath==1.0.1




joblib==1.4.2




json-merge-patch==0.2




jsonpickle==3.4.2




jsonschema==4.23.0




jsonschema-specifications==2024.10.1




keras==3.8.0




keyring==25.6.0




keyrings.google-artifactregistry-auth==1.1.2




kombu==5.4.2




kubernetes==31.0.0




kubernetes_asyncio==30.3.1




lazy-object-proxy==1.10.0




leather==0.4.0




libclang==18.1.1




limits==4.0.1




linkify-it-py==2.0.3




lockfile==0.12.2




looker-sdk==25.2.0




Mako==1.3.9




Markdown==3.7




markdown-it-py==3.0.0




MarkupSafe==3.0.2




marshmallow==3.26.1




marshmallow-oneofschema==3.1.1




marshmallow-sqlalchemy==0.28.2




mashumaro==3.14




mdit-py-plugins==0.4.2




mdurl==0.1.2




methodtools==0.4.7




ml-dtypes==0.4.1




more-itertools==10.6.0




msgpack==1.1.0




multidict==6.1.0




mysql-connector-python==9.2.0




mysqlclient==2.2.7




namex==0.0.8




networkx==3.4.2




numpy==1.26.4




oauth2client==4.1.3




oauthlib==3.2.2




objsize==0.7.1




openlineage-integration-common==1.28.0




openlineage-python==1.28.0




openlineage_sql==1.28.0




opentelemetry-api==1.30.0




opentelemetry-exporter-otlp==1.30.0




opentelemetry-exporter-otlp-proto-common==1.30.0




opentelemetry-exporter-otlp-proto-grpc==1.30.0




opentelemetry-exporter-otlp-proto-http==1.30.0




opentelemetry-proto==1.30.0




opentelemetry-sdk==1.30.0




opentelemetry-semantic-conventions==0.51b0




opt_einsum==3.4.0




optree==0.14.0




ordered-set==4.1.0




orjson==3.10.15




overrides==6.5.0




packaging==24.2




pandas==2.1.4




pandas-gbq==0.27.0




paramiko==3.5.1




parsedatetime==2.6




pathspec==0.12.1




pendulum==3.0.0




pip==23.2.1




pipdeptree==2.23.1




platformdirs==4.3.6




pluggy==1.5.0




prison==0.2.1




prometheus_client==0.21.1




prompt_toolkit==3.0.50




propcache==0.2.1




proto-plus==1.26.0




protobuf==5.29.3




psutil==7.0.0




psycopg2-binary==2.9.10




pyarrow==16.1.0




pyarrow-hotfix==0.6




pyasn1==0.6.1




pyasn1_modules==0.4.0




pycparser==2.22




pydantic==2.10.6




pydantic_core==2.27.2




pydata-google-auth==1.9.1




pydot==1.4.2




Pygments==2.19.1




PyJWT==2.10.1




pymongo==4.11.1




PyMySQL==1.1.1




PyNaCl==1.5.0




pyOpenSSL==25.0.0




pyparsing==3.2.1




pytest==7.4.4




python-daemon==3.1.2




python-dateutil==2.9.0.post0




python-http-client==3.3.7




python-nvd3==0.16.0




python-slugify==8.0.4




pytimeparse==1.1.8




pytz==2025.1




PyYAML==6.0.2




redis==5.2.1




referencing==0.36.2




regex==2024.11.6




requests==2.32.3




requests-oauthlib==2.0.0




requests-toolbelt==1.0.0




rfc3339-validator==0.1.4




rich==13.9.4




rich-argparse==1.7.0




rpds-py==0.22.3




rsa==4.9




scikit-learn==1.6.1




scipy==1.15.2




SecretStorage==3.3.3




sendgrid==6.11.0




setproctitle==1.3.4




setuptools==75.8.0




shapely==2.0.7




six==1.17.0




sniffio==1.3.1




snowplow-tracker==1.0.4




sortedcontainers==2.4.0




SQLAlchemy==1.4.54




sqlalchemy-bigquery==1.12.1




SQLAlchemy-JSONField==1.0.2




sqlalchemy-spanner==1.8.0




SQLAlchemy-Utils==0.41.2




sqlfluff==2.3.3




sqllineage==1.4.8




sqlparse==0.5.3




sshtunnel==0.4.0




starkbank-ecdsa==2.2.0




statsd==4.0.1




tabulate==0.9.0




tblib==3.0.0




tenacity==9.0.0




tensorboard==2.18.0




tensorboard-data-server==0.7.2




tensorflow==2.18.0




tensorflow-io-gcs-filesystem==0.37.1




termcolor==2.5.0




text-unidecode==1.3




threadpoolctl==3.5.0




time-machine==2.16.0




tornado==6.4.2




tqdm==4.67.1




types-requests==2.32.0.20241016




typing_extensions==4.12.2




tzdata==2025.1




uc-micro-py==1.0.3




unicodecsv==0.14.1




universal_pathlib==0.2.6




uritemplate==4.1.1




urllib3==2.3.0




vine==5.1.0




virtualenv==20.28.1




wcwidth==0.2.13




websocket-client==1.8.0




websockets==15.0




Werkzeug==2.2.3




wheel==0.45.1




wirerope==1.0.0




wrapt==1.17.2




WTForms==3.1.2




yarl==1.18.3




zipp==3.21.0




zstandard==0.23.0










| 
March 11, 2025 | 
[March 11, 2026](#version-support-dates) | 
| 
|

| 
composer-3-airflow-2.10.2-build.10 | 
3.11.8 | 





Packages







absl-py==2.1.0




agate==1.9.1




aiodebug==2.3.0




aiofiles==23.2.1




aiohappyeyeballs==2.4.6




aiohttp==3.11.12




aiomysql==0.2.0




aiosignal==1.3.2




aiosqlite==0.21.0




alembic==1.14.1




amqp==5.3.1




annotated-types==0.7.0




anyio==4.8.0




apache-airflow==2.10.2+composer




apache-airflow-providers-apache-beam==6.0.0




apache-airflow-providers-celery==3.10.0




apache-airflow-providers-cncf-kubernetes==10.1.0




apache-airflow-providers-common-compat==1.3.0




apache-airflow-providers-common-io==1.5.0




apache-airflow-providers-common-sql==1.21.0




apache-airflow-providers-dbt-cloud==4.0.0




apache-airflow-providers-fab==1.3.0




apache-airflow-providers-ftp==3.12.0




apache-airflow-providers-google==10.26.0




apache-airflow-providers-hashicorp==4.0.0




apache-airflow-providers-http==5.0.0




apache-airflow-providers-imap==3.8.0




apache-airflow-providers-mysql==6.0.0




apache-airflow-providers-openlineage==2.0.0




apache-airflow-providers-postgres==5.14.0




apache-airflow-providers-sendgrid==4.0.0




apache-airflow-providers-smtp==1.9.0




apache-airflow-providers-sqlite==4.0.0




apache-airflow-providers-ssh==4.0.0




apache-airflow-providers-standard==0.0.3




apache-beam==2.63.0




apispec==6.8.1




appdirs==1.4.4




argcomplete==3.5.3




asgiref==3.8.1




astunparse==1.6.3




attrs==25.1.0




babel==2.17.0




backoff==2.2.1




backports.tarfile==1.2.0




bcrypt==4.2.1




billiard==4.2.1




blinker==1.9.0




CacheControl==0.14.2




cachelib==0.9.0




cachetools==5.5.1




cattrs==24.1.2




celery==5.4.0




certifi==2025.1.31




cffi==1.17.1




chardet==5.2.0




charset-normalizer==3.4.1




click==8.1.8




click-didyoumean==0.3.1




click-plugins==1.1.1




click-repl==0.3.0




clickclick==20.10.2




cloudpickle==2.2.1




colorama==0.4.6




colorlog==6.9.0




ConfigUpdater==3.2




connexion==2.14.2




crcmod==1.7




cron-descriptor==1.4.5




croniter==6.0.0




cryptography==44.0.1




daff==1.3.46




db-dtypes==1.4.1




dbt-adapters==1.14.0




dbt-bigquery==1.9.1




dbt-common==1.15.0




dbt-core==1.9.2




dbt-extractor==0.5.1




dbt-semantic-interfaces==0.7.4




decorator==5.1.1




deepdiff==7.0.1




Deprecated==1.2.18




diff_cover==9.2.3




dill==0.3.1.1




distlib==0.3.9




dnspython==2.7.0




docopt==0.6.2




docstring_parser==0.16




durationpy==0.9




email_validator==2.2.0




fastavro==1.10.0




fasteners==0.19




filelock==3.17.0




firebase-admin==6.6.0




Flask==2.2.5




Flask-AppBuilder==4.5.0




Flask-Babel==2.0.0




Flask-Bcrypt==1.0.1




Flask-Caching==2.3.0




Flask-JWT-Extended==4.7.1




Flask-Limiter==3.10.1




Flask-Login==0.6.3




Flask-Session==0.5.0




Flask-SQLAlchemy==2.5.1




Flask-WTF==1.2.2




flatbuffers==25.2.10




flower==2.0.1




frozenlist==1.5.0




fsspec==2025.2.0




gast==0.6.0




gcloud-aio-auth==5.3.2




gcloud-aio-bigquery==7.1.0




gcloud-aio-storage==9.3.0




gcsfs==2025.2.0




google-ads==25.1.0




google-analytics-admin==0.23.4




google-api-core==2.24.1




google-api-python-client==2.161.0




google-apitools==0.5.32




google-auth==2.38.0




google-auth-httplib2==0.2.0




google-auth-oauthlib==1.2.1




google-cloud-access-context-manager==0.2.1




google-cloud-aiplatform==1.81.0




google-cloud-appengine-logging==1.6.0




google-cloud-asset==3.29.0




google-cloud-audit-log==0.3.0




google-cloud-automl==2.16.0




google-cloud-batch==0.17.34




google-cloud-bigquery==3.29.0




google-cloud-bigquery-datatransfer==3.19.0




google-cloud-bigtable==2.28.1




google-cloud-build==3.30.0




google-cloud-common==1.5.0




google-cloud-compute==1.25.0




google-cloud-container==2.56.0




google-cloud-core==2.4.1




google-cloud-datacatalog==3.25.0




google-cloud-datacatalog-lineage==0.3.11




google-cloud-datacatalog-lineage-producer-client==0.2.2




google-cloud-dataflow-client==0.8.16




google-cloud-dataform==0.5.15




google-cloud-dataplex==2.7.0




google-cloud-dataproc==5.17.0




google-cloud-dataproc-metastore==1.18.0




google-cloud-datastore==2.20.2




google-cloud-dlp==3.27.0




google-cloud-documentai==3.2.0




google-cloud-filestore==1.12.0




google-cloud-firestore==2.20.0




google-cloud-kms==3.3.0




google-cloud-language==2.17.0




google-cloud-logging==3.11.4




google-cloud-memcache==1.12.0




google-cloud-monitoring==2.27.0




google-cloud-orchestration-airflow==1.17.0




google-cloud-org-policy==1.13.0




google-cloud-os-config==1.20.0




google-cloud-os-login==2.17.0




google-cloud-pubsub==2.28.0




google-cloud-pubsublite==0.6.1




google-cloud-redis==2.17.0




google-cloud-resource-manager==1.14.0




google-cloud-run==0.10.15




google-cloud-secret-manager==2.23.0




google-cloud-spanner==3.51.0




google-cloud-speech==2.31.0




google-cloud-storage==2.19.0




google-cloud-storage-transfer==1.16.0




google-cloud-tasks==2.19.0




google-cloud-texttospeech==2.25.0




google-cloud-translate==3.20.0




google-cloud-videointelligence==2.16.0




google-cloud-vision==3.10.0




google-cloud-workflows==1.17.0




google-crc32c==1.6.0




google-pasta==0.2.0




google-re2==1.1.20240702




google-resumable-media==2.7.2




googleapis-common-protos==1.67.0




greenlet==3.1.1




grpc-google-iam-v1==0.14.0




grpc-interceptor==0.15.4




grpcio==1.65.5




grpcio-gcp==0.2.2




grpcio-status==1.65.5




gunicorn==23.0.0




h11==0.14.0




h5py==3.13.0




hdfs==2.7.3




httpcore==1.0.7




httplib2==0.22.0




httpx==0.28.1




humanize==4.12.1




hvac==2.3.0




idna==3.10




immutabledict==4.2.1




importlib-metadata==6.11.0




inflection==0.5.1




iniconfig==2.0.0




isodate==0.6.1




itsdangerous==2.2.0




jaraco.classes==3.4.0




jaraco.context==6.0.1




jaraco.functools==4.1.0




jeepney==0.8.0




Jinja2==3.1.5




jmespath==1.0.1




joblib==1.4.2




json-merge-patch==0.2




jsonpickle==3.4.2




jsonschema==4.23.0




jsonschema-specifications==2024.10.1




keras==3.8.0




keyring==25.6.0




keyrings.google-artifactregistry-auth==1.1.2




kombu==5.4.2




kubernetes==31.0.0




kubernetes_asyncio==30.3.1




lazy-object-proxy==1.10.0




leather==0.4.0




libclang==18.1.1




limits==4.0.1




linkify-it-py==2.0.3




lockfile==0.12.2




looker-sdk==25.2.0




Mako==1.3.9




Markdown==3.7




markdown-it-py==3.0.0




MarkupSafe==3.0.2




marshmallow==3.26.1




marshmallow-oneofschema==3.1.1




marshmallow-sqlalchemy==0.28.2




mashumaro==3.14




mdit-py-plugins==0.4.2




mdurl==0.1.2




methodtools==0.4.7




ml-dtypes==0.4.1




more-itertools==10.6.0




msgpack==1.1.0




multidict==6.1.0




mysql-connector-python==9.2.0




mysqlclient==2.2.7




namex==0.0.8




networkx==3.4.2




numpy==1.26.4




oauth2client==4.1.3




oauthlib==3.2.2




objsize==0.7.1




openlineage-integration-common==1.28.0




openlineage-python==1.28.0




openlineage_sql==1.28.0




opentelemetry-api==1.30.0




opentelemetry-exporter-otlp==1.30.0




opentelemetry-exporter-otlp-proto-common==1.30.0




opentelemetry-exporter-otlp-proto-grpc==1.30.0




opentelemetry-exporter-otlp-proto-http==1.30.0




opentelemetry-proto==1.30.0




opentelemetry-sdk==1.30.0




opentelemetry-semantic-conventions==0.51b0




opt_einsum==3.4.0




optree==0.14.0




ordered-set==4.1.0




orjson==3.10.15




overrides==6.5.0




packaging==24.2




pandas==2.1.4




pandas-gbq==0.27.0




paramiko==3.5.1




parsedatetime==2.6




pathspec==0.12.1




pendulum==3.0.0




pip==23.2.1




pipdeptree==2.23.1




platformdirs==4.3.6




pluggy==1.5.0




prison==0.2.1




prometheus_client==0.21.1




prompt_toolkit==3.0.50




propcache==0.2.1




proto-plus==1.26.0




protobuf==5.29.3




psutil==7.0.0




psycopg2-binary==2.9.10




pyarrow==16.1.0




pyarrow-hotfix==0.6




pyasn1==0.6.1




pyasn1_modules==0.4.0




pycparser==2.22




pydantic==2.10.6




pydantic_core==2.27.2




pydata-google-auth==1.9.1




pydot==1.4.2




Pygments==2.19.1




PyJWT==2.10.1




pymongo==4.11.1




PyMySQL==1.1.1




PyNaCl==1.5.0




pyOpenSSL==25.0.0




pyparsing==3.2.1




pytest==8.3.4




python-daemon==3.1.2




python-dateutil==2.9.0.post0




python-http-client==3.3.7




python-nvd3==0.16.0




python-slugify==8.0.4




pytimeparse==1.1.8




pytz==2025.1




PyYAML==6.0.2




redis==5.2.1




referencing==0.36.2




regex==2024.11.6




requests==2.32.3




requests-oauthlib==2.0.0




requests-toolbelt==1.0.0




rfc3339-validator==0.1.4




rich==13.9.4




rich-argparse==1.7.0




rpds-py==0.22.3




rsa==4.9




scikit-learn==1.6.1




scipy==1.15.2




SecretStorage==3.3.3




sendgrid==6.11.0




setproctitle==1.3.4




setuptools==75.8.0




shapely==2.0.7




six==1.17.0




sniffio==1.3.1




snowplow-tracker==1.0.4




sortedcontainers==2.4.0




SQLAlchemy==1.4.54




sqlalchemy-bigquery==1.12.1




SQLAlchemy-JSONField==1.0.2




sqlalchemy-spanner==1.8.0




SQLAlchemy-Utils==0.41.2




sqlfluff==2.3.3




sqllineage==1.4.8




sqlparse==0.5.3




sshtunnel==0.4.0




starkbank-ecdsa==2.2.0




statsd==4.0.1




tabulate==0.9.0




tblib==3.0.0




tenacity==9.0.0




tensorboard==2.18.0




tensorboard-data-server==0.7.2




tensorflow==2.18.0




tensorflow-io-gcs-filesystem==0.37.1




termcolor==2.5.0




text-unidecode==1.3




threadpoolctl==3.5.0




time-machine==2.16.0




tornado==6.4.2




tqdm==4.67.1




types-requests==2.32.0.20241016




typing_extensions==4.12.2




tzdata==2025.1




uc-micro-py==1.0.3




unicodecsv==0.14.1




universal_pathlib==0.2.6




uritemplate==4.1.1




urllib3==2.3.0




vine==5.1.0




virtualenv==20.28.1




wcwidth==0.2.13




websocket-client==1.8.0




websockets==15.0




Werkzeug==2.2.3




wheel==0.45.1




wirerope==1.0.0




wrapt==1.17.2




WTForms==3.1.2




yarl==1.18.3




zipp==3.21.0




zstandard==0.23.0










| 
March 05, 2025 | 
April 17, 2026 | 
| 
|

| 
composer-3-airflow-2.9.3-build.17 | 
3.11.8 | 





Packages







absl-py==2.1.0




agate==1.9.1




aiodebug==2.3.0




aiofiles==23.2.1




aiohappyeyeballs==2.4.6




aiohttp==3.11.12




aiomysql==0.2.0




aiosignal==1.3.2




aiosqlite==0.21.0




alembic==1.14.1




amqp==5.3.1




annotated-types==0.7.0




anyio==4.8.0




apache-airflow==2.9.3+composer




apache-airflow-providers-apache-beam==6.0.0




apache-airflow-providers-celery==3.10.0




apache-airflow-providers-cncf-kubernetes==10.1.0




apache-airflow-providers-common-compat==1.3.0




apache-airflow-providers-common-io==1.5.0




apache-airflow-providers-common-sql==1.21.0




apache-airflow-providers-dbt-cloud==4.0.0




apache-airflow-providers-fab==1.2.2




apache-airflow-providers-ftp==3.12.0




apache-airflow-providers-google==10.26.0




apache-airflow-providers-hashicorp==4.0.0




apache-airflow-providers-http==5.0.0




apache-airflow-providers-imap==3.8.0




apache-airflow-providers-mysql==6.0.0




apache-airflow-providers-openlineage==2.0.0




apache-airflow-providers-postgres==5.14.0




apache-airflow-providers-sendgrid==4.0.0




apache-airflow-providers-smtp==1.9.0




apache-airflow-providers-sqlite==4.0.0




apache-airflow-providers-ssh==4.0.0




apache-airflow-providers-standard==0.0.3




apache-beam==2.63.0




apispec==6.8.1




appdirs==1.4.4




argcomplete==3.5.3




asgiref==3.8.1




astunparse==1.6.3




attrs==25.1.0




babel==2.17.0




backoff==2.2.1




backports.tarfile==1.2.0




bcrypt==4.2.1




billiard==4.2.1




blinker==1.9.0




CacheControl==0.14.2




cachelib==0.9.0




cachetools==5.5.1




cattrs==24.1.2




celery==5.4.0




certifi==2025.1.31




cffi==1.17.1




chardet==5.2.0




charset-normalizer==3.4.1




click==8.1.8




click-didyoumean==0.3.1




click-plugins==1.1.1




click-repl==0.3.0




clickclick==20.10.2




cloudpickle==2.2.1




colorama==0.4.6




colorlog==4.8.0




ConfigUpdater==3.2




connexion==2.14.2




crcmod==1.7




cron-descriptor==1.4.5




croniter==6.0.0




cryptography==44.0.1




daff==1.3.46




db-dtypes==1.4.1




dbt-adapters==1.14.0




dbt-bigquery==1.9.1




dbt-common==1.15.0




dbt-core==1.9.2




dbt-extractor==0.5.1




dbt-semantic-interfaces==0.7.4




decorator==5.1.1




deepdiff==7.0.1




Deprecated==1.2.18




diff_cover==9.2.3




dill==0.3.1.1




distlib==0.3.9




dnspython==2.7.0




docopt==0.6.2




docstring_parser==0.16




durationpy==0.9




email_validator==2.2.0




fastavro==1.10.0




fasteners==0.19




filelock==3.17.0




firebase-admin==6.6.0




Flask==2.2.5




Flask-AppBuilder==4.5.0




Flask-Babel==2.0.0




Flask-Bcrypt==1.0.1




Flask-Caching==2.3.0




Flask-JWT-Extended==4.7.1




Flask-Limiter==3.10.1




Flask-Login==0.6.3




Flask-Session==0.5.0




Flask-SQLAlchemy==2.5.1




Flask-WTF==1.2.2




flatbuffers==25.2.10




flower==2.0.1




frozenlist==1.5.0




fsspec==2025.2.0




gast==0.6.0




gcloud-aio-auth==5.3.2




gcloud-aio-bigquery==7.1.0




gcloud-aio-storage==9.3.0




gcsfs==2025.2.0




google-ads==25.1.0




google-analytics-admin==0.23.4




google-api-core==2.24.1




google-api-python-client==2.161.0




google-apitools==0.5.32




google-auth==2.38.0




google-auth-httplib2==0.2.0




google-auth-oauthlib==1.2.1




google-cloud-access-context-manager==0.2.1




google-cloud-aiplatform==1.81.0




google-cloud-appengine-logging==1.6.0




google-cloud-asset==3.29.0




google-cloud-audit-log==0.3.0




google-cloud-automl==2.16.0




google-cloud-batch==0.17.34




google-cloud-bigquery==3.29.0




google-cloud-bigquery-datatransfer==3.19.0




google-cloud-bigtable==2.28.1




google-cloud-build==3.30.0




google-cloud-common==1.5.0




google-cloud-compute==1.25.0




google-cloud-container==2.56.0




google-cloud-core==2.4.1




google-cloud-datacatalog==3.25.0




google-cloud-datacatalog-lineage==0.3.11




google-cloud-datacatalog-lineage-producer-client==0.2.2




google-cloud-dataflow-client==0.8.16




google-cloud-dataform==0.5.15




google-cloud-dataplex==2.7.0




google-cloud-dataproc==5.17.0




google-cloud-dataproc-metastore==1.18.0




google-cloud-datastore==2.20.2




google-cloud-dlp==3.27.0




google-cloud-documentai==3.2.0




google-cloud-filestore==1.12.0




google-cloud-firestore==2.20.0




google-cloud-kms==3.3.0




google-cloud-language==2.17.0




google-cloud-logging==3.11.4




google-cloud-memcache==1.12.0




google-cloud-monitoring==2.27.0




google-cloud-orchestration-airflow==1.17.0




google-cloud-org-policy==1.13.0




google-cloud-os-config==1.20.0




google-cloud-os-login==2.17.0




google-cloud-pubsub==2.28.0




google-cloud-pubsublite==0.6.1




google-cloud-redis==2.17.0




google-cloud-resource-manager==1.14.0




google-cloud-run==0.10.15




google-cloud-secret-manager==2.23.0




google-cloud-spanner==3.51.0




google-cloud-speech==2.31.0




google-cloud-storage==2.19.0




google-cloud-storage-transfer==1.16.0




google-cloud-tasks==2.19.0




google-cloud-texttospeech==2.25.0




google-cloud-translate==3.20.0




google-cloud-videointelligence==2.16.0




google-cloud-vision==3.10.0




google-cloud-workflows==1.17.0




google-crc32c==1.6.0




google-pasta==0.2.0




google-re2==1.1.20240702




google-resumable-media==2.7.2




googleapis-common-protos==1.67.0




greenlet==3.1.1




grpc-google-iam-v1==0.14.0




grpc-interceptor==0.15.4




grpcio==1.65.5




grpcio-gcp==0.2.2




grpcio-status==1.65.5




gunicorn==23.0.0




h11==0.14.0




h5py==3.13.0




hdfs==2.7.3




httpcore==1.0.7




httplib2==0.22.0




httpx==0.28.1




humanize==4.12.1




hvac==2.3.0




idna==3.10




immutabledict==4.2.1




importlib-metadata==6.11.0




inflection==0.5.1




iniconfig==2.0.0




isodate==0.6.1




itsdangerous==2.2.0




jaraco.classes==3.4.0




jaraco.context==6.0.1




jaraco.functools==4.1.0




jeepney==0.8.0




Jinja2==3.1.5




jmespath==1.0.1




joblib==1.4.2




json-merge-patch==0.2




jsonpickle==3.4.2




jsonschema==4.23.0




jsonschema-specifications==2024.10.1




keras==3.8.0




keyring==25.6.0




keyrings.google-artifactregistry-auth==1.1.2




kombu==5.4.2




kubernetes==31.0.0




kubernetes_asyncio==30.3.1




lazy-object-proxy==1.10.0




leather==0.4.0




libclang==18.1.1




limits==4.0.1




linkify-it-py==2.0.3




lockfile==0.12.2




looker-sdk==25.2.0




Mako==1.3.9




Markdown==3.7




markdown-it-py==3.0.0




MarkupSafe==3.0.2




marshmallow==3.26.1




marshmallow-oneofschema==3.1.1




marshmallow-sqlalchemy==0.28.2




mashumaro==3.14




mdit-py-plugins==0.4.2




mdurl==0.1.2




methodtools==0.4.7




ml-dtypes==0.4.1




more-itertools==10.6.0




msgpack==1.1.0




multidict==6.1.0




mysql-connector-python==9.2.0




mysqlclient==2.2.7




namex==0.0.8




networkx==3.4.2




numpy==1.26.4




oauth2client==4.1.3




oauthlib==3.2.2




objsize==0.7.1




openlineage-integration-common==1.28.0




openlineage-python==1.28.0




openlineage_sql==1.28.0




opentelemetry-api==1.30.0




opentelemetry-exporter-otlp==1.30.0




opentelemetry-exporter-otlp-proto-common==1.30.0




opentelemetry-exporter-otlp-proto-grpc==1.30.0




opentelemetry-exporter-otlp-proto-http==1.30.0




opentelemetry-proto==1.30.0




opentelemetry-sdk==1.30.0




opentelemetry-semantic-conventions==0.51b0




opt_einsum==3.4.0




optree==0.14.0




ordered-set==4.1.0




orjson==3.10.15




overrides==6.5.0




packaging==24.2




pandas==2.1.4




pandas-gbq==0.27.0




paramiko==3.5.1




parsedatetime==2.6




pathspec==0.12.1




pendulum==3.0.0




pip==23.2.1




pipdeptree==2.23.1




platformdirs==4.3.6




pluggy==1.5.0




prison==0.2.1




prometheus_client==0.21.1




prompt_toolkit==3.0.50




propcache==0.2.1




proto-plus==1.26.0




protobuf==5.29.3




psutil==7.0.0




psycopg2-binary==2.9.10




pyarrow==16.1.0




pyarrow-hotfix==0.6




pyasn1==0.6.1




pyasn1_modules==0.4.0




pycparser==2.22




pydantic==2.10.6




pydantic_core==2.27.2




pydata-google-auth==1.9.1




pydot==1.4.2




Pygments==2.19.1




PyJWT==2.10.1




pymongo==4.11.1




PyMySQL==1.1.1




PyNaCl==1.5.0




pyOpenSSL==25.0.0




pyparsing==3.2.1




pytest==7.4.4




python-daemon==3.1.2




python-dateutil==2.9.0.post0




python-http-client==3.3.7




python-nvd3==0.16.0




python-slugify==8.0.4




pytimeparse==1.1.8




pytz==2025.1




PyYAML==6.0.2




redis==5.2.1




referencing==0.36.2




regex==2024.11.6




requests==2.32.3




requests-oauthlib==2.0.0




requests-toolbelt==1.0.0




rfc3339-validator==0.1.4




rich==13.9.4




rich-argparse==1.7.0




rpds-py==0.22.3




rsa==4.9




scikit-learn==1.6.1




scipy==1.15.2




SecretStorage==3.3.3




sendgrid==6.11.0




setproctitle==1.3.4




setuptools==75.8.0




shapely==2.0.7




six==1.17.0




sniffio==1.3.1




snowplow-tracker==1.0.4




sortedcontainers==2.4.0




SQLAlchemy==1.4.54




sqlalchemy-bigquery==1.12.1




SQLAlchemy-JSONField==1.0.2




sqlalchemy-spanner==1.8.0




SQLAlchemy-Utils==0.41.2




sqlfluff==2.3.3




sqllineage==1.4.8




sqlparse==0.5.3




sshtunnel==0.4.0




starkbank-ecdsa==2.2.0




statsd==4.0.1




tabulate==0.9.0




tblib==3.0.0




tenacity==9.0.0




tensorboard==2.18.0




tensorboard-data-server==0.7.2




tensorflow==2.18.0




tensorflow-io-gcs-filesystem==0.37.1




termcolor==2.5.0




text-unidecode==1.3




threadpoolctl==3.5.0




time-machine==2.16.0




tornado==6.4.2




tqdm==4.67.1




types-requests==2.32.0.20241016




typing_extensions==4.12.2




tzdata==2025.1




uc-micro-py==1.0.3




unicodecsv==0.14.1




universal_pathlib==0.2.6




uritemplate==4.1.1




urllib3==2.3.0




vine==5.1.0




virtualenv==20.28.1




wcwidth==0.2.13




websocket-client==1.8.0




websockets==15.0




Werkzeug==2.2.3




wheel==0.45.1




wirerope==1.0.0




wrapt==1.17.2




WTForms==3.1.2




yarl==1.18.3




zipp==3.21.0




zstandard==0.23.0










| 
March 05, 2025 | 
[March 05, 2026](#version-support-dates) | 
| 
|

| 
composer-3-airflow-2.10.2-build.9 | 
3.11.8 | 





Packages







absl-py==2.1.0




agate==1.9.1




aiodebug==2.3.0




aiofiles==23.2.1




aiohappyeyeballs==2.4.6




aiohttp==3.11.12




aiomysql==0.2.0




aiosignal==1.3.2




aiosqlite==0.21.0




alembic==1.14.1




amqp==5.3.1




annotated-types==0.7.0




anyio==4.8.0




apache-airflow==2.10.2+composer




apache-airflow-providers-apache-beam==6.0.0




apache-airflow-providers-celery==3.10.0




apache-airflow-providers-cncf-kubernetes==10.1.0




apache-airflow-providers-common-compat==1.3.0




apache-airflow-providers-common-io==1.5.0




apache-airflow-providers-common-sql==1.21.0




apache-airflow-providers-dbt-cloud==4.0.0




apache-airflow-providers-fab==1.3.0




apache-airflow-providers-ftp==3.12.0




apache-airflow-providers-google==10.26.0




apache-airflow-providers-hashicorp==4.0.0




apache-airflow-providers-http==5.0.0




apache-airflow-providers-imap==3.8.0




apache-airflow-providers-mysql==6.0.0




apache-airflow-providers-openlineage==2.0.0




apache-airflow-providers-postgres==5.14.0




apache-airflow-providers-sendgrid==4.0.0




apache-airflow-providers-smtp==1.9.0




apache-airflow-providers-sqlite==4.0.0




apache-airflow-providers-ssh==4.0.0




apache-airflow-providers-standard==0.0.3




apache-beam==2.62.0




apispec==6.8.1




appdirs==1.4.4




argcomplete==3.5.3




asgiref==3.8.1




astunparse==1.6.3




attrs==25.1.0




babel==2.17.0




backoff==2.2.1




backports.tarfile==1.2.0




bcrypt==4.2.1




billiard==4.2.1




blinker==1.9.0




CacheControl==0.14.2




cachelib==0.9.0




cachetools==5.5.1




cattrs==24.1.2




celery==5.4.0




certifi==2025.1.31




cffi==1.17.1




chardet==5.2.0




charset-normalizer==3.4.1




click==8.1.8




click-didyoumean==0.3.1




click-plugins==1.1.1




click-repl==0.3.0




clickclick==20.10.2




cloudpickle==2.2.1




colorama==0.4.6




colorlog==6.9.0




ConfigUpdater==3.2




connexion==2.14.2




crcmod==1.7




cron-descriptor==1.4.5




croniter==6.0.0




cryptography==44.0.1




daff==1.3.46




db-dtypes==1.4.1




dbt-adapters==1.14.0




dbt-bigquery==1.9.1




dbt-common==1.14.0




dbt-core==1.9.2




dbt-extractor==0.5.1




dbt-semantic-interfaces==0.7.4




decorator==5.1.1




deepdiff==7.0.1




Deprecated==1.2.18




diff_cover==9.2.2




dill==0.3.1.1




distlib==0.3.9




dnspython==2.7.0




docopt==0.6.2




docstring_parser==0.16




durationpy==0.9




email_validator==2.2.0




fastavro==1.10.0




fasteners==0.19




filelock==3.17.0




firebase-admin==6.6.0




Flask==2.2.5




Flask-AppBuilder==4.5.0




Flask-Babel==2.0.0




Flask-Bcrypt==1.0.1




Flask-Caching==2.3.0




Flask-JWT-Extended==4.7.1




Flask-Limiter==3.10.1




Flask-Login==0.6.3




Flask-Session==0.5.0




Flask-SQLAlchemy==2.5.1




Flask-WTF==1.2.2




flatbuffers==25.2.10




flower==2.0.1




frozenlist==1.5.0




fsspec==2025.2.0




gast==0.6.0




gcloud-aio-auth==5.3.2




gcloud-aio-bigquery==7.1.0




gcloud-aio-storage==9.3.0




gcsfs==2025.2.0




google-ads==25.1.0




google-analytics-admin==0.23.4




google-api-core==2.24.1




google-api-python-client==2.160.0




google-apitools==0.5.32




google-auth==2.38.0




google-auth-httplib2==0.2.0




google-auth-oauthlib==1.2.1




google-cloud-access-context-manager==0.2.1




google-cloud-aiplatform==1.80.0




google-cloud-appengine-logging==1.6.0




google-cloud-asset==3.29.0




google-cloud-audit-log==0.3.0




google-cloud-automl==2.16.0




google-cloud-batch==0.17.34




google-cloud-bigquery==3.29.0




google-cloud-bigquery-datatransfer==3.19.0




google-cloud-bigtable==2.28.1




google-cloud-build==3.30.0




google-cloud-common==1.5.0




google-cloud-compute==1.25.0




google-cloud-container==2.56.0




google-cloud-core==2.4.1




google-cloud-datacatalog==3.25.0




google-cloud-datacatalog-lineage==0.3.11




google-cloud-datacatalog-lineage-producer-client==0.2.2




google-cloud-dataflow-client==0.8.16




google-cloud-dataform==0.5.15




google-cloud-dataplex==2.7.0




google-cloud-dataproc==5.17.0




google-cloud-dataproc-metastore==1.18.0




google-cloud-datastore==2.20.2




google-cloud-dlp==3.27.0




google-cloud-documentai==3.2.0




google-cloud-filestore==1.12.0




google-cloud-firestore==2.20.0




google-cloud-kms==3.3.0




google-cloud-language==2.17.0




google-cloud-logging==3.11.4




google-cloud-memcache==1.12.0




google-cloud-monitoring==2.27.0




google-cloud-orchestration-airflow==1.17.0




google-cloud-org-policy==1.13.0




google-cloud-os-config==1.20.0




google-cloud-os-login==2.17.0




google-cloud-pubsub==2.28.0




google-cloud-pubsublite==0.6.1




google-cloud-redis==2.17.0




google-cloud-resource-manager==1.14.0




google-cloud-run==0.10.15




google-cloud-secret-manager==2.23.0




google-cloud-spanner==3.51.0




google-cloud-speech==2.31.0




google-cloud-storage==2.19.0




google-cloud-storage-transfer==1.16.0




google-cloud-tasks==2.19.0




google-cloud-texttospeech==2.25.0




google-cloud-translate==3.20.0




google-cloud-videointelligence==2.16.0




google-cloud-vision==3.10.0




google-cloud-workflows==1.17.0




google-crc32c==1.6.0




google-pasta==0.2.0




google-re2==1.1.20240702




google-resumable-media==2.7.2




googleapis-common-protos==1.67.0




greenlet==3.1.1




grpc-google-iam-v1==0.14.0




grpc-interceptor==0.15.4




grpcio==1.65.5




grpcio-gcp==0.2.2




grpcio-status==1.65.5




gunicorn==23.0.0




h11==0.14.0




h5py==3.12.1




hdfs==2.7.3




httpcore==1.0.7




httplib2==0.22.0




httpx==0.28.1




humanize==4.11.0




hvac==2.3.0




idna==3.10




immutabledict==4.2.1




importlib-metadata==6.11.0




inflection==0.5.1




iniconfig==2.0.0




isodate==0.6.1




itsdangerous==2.2.0




jaraco.classes==3.4.0




jaraco.context==6.0.1




jaraco.functools==4.1.0




jeepney==0.8.0




Jinja2==3.1.5




jmespath==1.0.1




joblib==1.4.2




json-merge-patch==0.2




jsonpickle==3.4.2




jsonschema==4.23.0




jsonschema-specifications==2024.10.1




keras==3.8.0




keyring==25.6.0




keyrings.google-artifactregistry-auth==1.1.2




kombu==5.4.2




kubernetes==31.0.0




kubernetes_asyncio==30.3.1




lazy-object-proxy==1.10.0




leather==0.4.0




libclang==18.1.1




limits==4.0.1




linkify-it-py==2.0.3




lockfile==0.12.2




looker-sdk==25.2.0




Mako==1.3.9




Markdown==3.7




markdown-it-py==3.0.0




MarkupSafe==3.0.2




marshmallow==3.26.1




marshmallow-oneofschema==3.1.1




marshmallow-sqlalchemy==0.28.2




mashumaro==3.14




mdit-py-plugins==0.4.2




mdurl==0.1.2




methodtools==0.4.7




ml-dtypes==0.4.1




more-itertools==10.6.0




msgpack==1.1.0




multidict==6.1.0




mysql-connector-python==9.2.0




mysqlclient==2.2.7




namex==0.0.8




networkx==3.4.2




numpy==1.26.4




oauth2client==4.1.3




oauthlib==3.2.2




objsize==0.7.1




openlineage-integration-common==1.28.0




openlineage-python==1.28.0




openlineage_sql==1.28.0




opentelemetry-api==1.30.0




opentelemetry-exporter-otlp==1.30.0




opentelemetry-exporter-otlp-proto-common==1.30.0




opentelemetry-exporter-otlp-proto-grpc==1.30.0




opentelemetry-exporter-otlp-proto-http==1.30.0




opentelemetry-proto==1.30.0




opentelemetry-sdk==1.30.0




opentelemetry-semantic-conventions==0.51b0




opt_einsum==3.4.0




optree==0.14.0




ordered-set==4.1.0




orjson==3.10.15




overrides==6.5.0




packaging==24.2




pandas==2.1.4




pandas-gbq==0.27.0




paramiko==3.5.1




parsedatetime==2.6




pathspec==0.12.1




pendulum==3.0.0




pip==23.2.1




pipdeptree==2.23.1




platformdirs==4.3.6




pluggy==1.5.0




prison==0.2.1




prometheus_client==0.21.1




prompt_toolkit==3.0.50




propcache==0.2.1




proto-plus==1.26.0




protobuf==5.29.3




psutil==6.1.1




psycopg2-binary==2.9.10




pyarrow==16.1.0




pyarrow-hotfix==0.6




pyasn1==0.6.1




pyasn1_modules==0.4.0




pycparser==2.22




pydantic==2.10.6




pydantic_core==2.27.2




pydata-google-auth==1.9.1




pydot==1.4.2




Pygments==2.19.1




PyJWT==2.10.1




pymongo==4.11.1




PyMySQL==1.1.1




PyNaCl==1.5.0




pyOpenSSL==25.0.0




pyparsing==3.2.1




pytest==8.3.4




python-daemon==3.1.2




python-dateutil==2.9.0.post0




python-http-client==3.3.7




python-nvd3==0.16.0




python-slugify==8.0.4




pytimeparse==1.1.8




pytz==2025.1




PyYAML==6.0.2




redis==5.2.1




referencing==0.36.2




regex==2024.11.6




requests==2.32.3




requests-oauthlib==2.0.0




requests-toolbelt==1.0.0




rfc3339-validator==0.1.4




rich==13.9.4




rich-argparse==1.7.0




rpds-py==0.22.3




rsa==4.9




scikit-learn==1.6.1




scipy==1.15.1




SecretStorage==3.3.3




sendgrid==6.11.0




setproctitle==1.3.4




setuptools==75.8.0




shapely==2.0.7




six==1.17.0




sniffio==1.3.1




snowplow-tracker==1.0.4




sortedcontainers==2.4.0




SQLAlchemy==1.4.54




sqlalchemy-bigquery==1.12.1




SQLAlchemy-JSONField==1.0.2




sqlalchemy-spanner==1.8.0




SQLAlchemy-Utils==0.41.2




sqlfluff==2.3.3




sqllineage==1.4.8




sqlparse==0.5.3




sshtunnel==0.4.0




starkbank-ecdsa==2.2.0




statsd==4.0.1




tabulate==0.9.0




tblib==3.0.0




tenacity==9.0.0




tensorboard==2.18.0




tensorboard-data-server==0.7.2




tensorflow==2.18.0




tensorflow-io-gcs-filesystem==0.37.1




termcolor==2.5.0




text-unidecode==1.3




threadpoolctl==3.5.0




time-machine==2.16.0




tornado==6.4.2




tqdm==4.67.1




types-requests==2.32.0.20241016




typing_extensions==4.12.2




tzdata==2025.1




uc-micro-py==1.0.3




unicodecsv==0.14.1




universal_pathlib==0.2.6




uritemplate==4.1.1




urllib3==2.3.0




vine==5.1.0




virtualenv==20.28.1




wcwidth==0.2.13




websocket-client==1.8.0




websockets==14.2




Werkzeug==2.2.3




wheel==0.45.1




wirerope==1.0.0




wrapt==1.17.2




WTForms==3.1.2




yarl==1.18.3




zipp==3.21.0




zstandard==0.23.0










| 
February 20, 2025 | 
April 17, 2026 | 
| 
|

| 
composer-3-airflow-2.9.3-build.16 | 
3.11.8 | 





Packages







absl-py==2.1.0




agate==1.9.1




aiodebug==2.3.0




aiofiles==23.2.1




aiohappyeyeballs==2.4.6




aiohttp==3.11.12




aiomysql==0.2.0




aiosignal==1.3.2




aiosqlite==0.21.0




alembic==1.14.1




amqp==5.3.1




annotated-types==0.7.0




anyio==4.8.0




apache-airflow==2.9.3+composer




apache-airflow-providers-apache-beam==6.0.0




apache-airflow-providers-celery==3.10.0




apache-airflow-providers-cncf-kubernetes==10.1.0




apache-airflow-providers-common-compat==1.3.0




apache-airflow-providers-common-io==1.5.0




apache-airflow-providers-common-sql==1.21.0




apache-airflow-providers-dbt-cloud==4.0.0




apache-airflow-providers-fab==1.2.2




apache-airflow-providers-ftp==3.12.0




apache-airflow-providers-google==10.26.0




apache-airflow-providers-hashicorp==4.0.0




apache-airflow-providers-http==5.0.0




apache-airflow-providers-imap==3.8.0




apache-airflow-providers-mysql==6.0.0




apache-airflow-providers-openlineage==2.0.0




apache-airflow-providers-postgres==5.14.0




apache-airflow-providers-sendgrid==4.0.0




apache-airflow-providers-smtp==1.9.0




apache-airflow-providers-sqlite==4.0.0




apache-airflow-providers-ssh==4.0.0




apache-airflow-providers-standard==0.0.3




apache-beam==2.62.0




apispec==6.8.1




appdirs==1.4.4




argcomplete==3.5.3




asgiref==3.8.1




astunparse==1.6.3




attrs==25.1.0




babel==2.17.0




backoff==2.2.1




backports.tarfile==1.2.0




bcrypt==4.2.1




billiard==4.2.1




blinker==1.9.0




CacheControl==0.14.2




cachelib==0.9.0




cachetools==5.5.1




cattrs==24.1.2




celery==5.4.0




certifi==2025.1.31




cffi==1.17.1




chardet==5.2.0




charset-normalizer==3.4.1




click==8.1.8




click-didyoumean==0.3.1




click-plugins==1.1.1




click-repl==0.3.0




clickclick==20.10.2




cloudpickle==2.2.1




colorama==0.4.6




colorlog==4.8.0




ConfigUpdater==3.2




connexion==2.14.2




crcmod==1.7




cron-descriptor==1.4.5




croniter==6.0.0




cryptography==44.0.1




daff==1.3.46




db-dtypes==1.4.1




dbt-adapters==1.14.0




dbt-bigquery==1.9.1




dbt-common==1.14.0




dbt-core==1.9.2




dbt-extractor==0.5.1




dbt-semantic-interfaces==0.7.4




decorator==5.1.1




deepdiff==7.0.1




Deprecated==1.2.18




diff_cover==9.2.2




dill==0.3.1.1




distlib==0.3.9




dnspython==2.7.0




docopt==0.6.2




docstring_parser==0.16




durationpy==0.9




email_validator==2.2.0




fastavro==1.10.0




fasteners==0.19




filelock==3.17.0




firebase-admin==6.6.0




Flask==2.2.5




Flask-AppBuilder==4.5.0




Flask-Babel==2.0.0




Flask-Bcrypt==1.0.1




Flask-Caching==2.3.0




Flask-JWT-Extended==4.7.1




Flask-Limiter==3.10.1




Flask-Login==0.6.3




Flask-Session==0.5.0




Flask-SQLAlchemy==2.5.1




Flask-WTF==1.2.2




flatbuffers==25.2.10




flower==2.0.1




frozenlist==1.5.0




fsspec==2025.2.0




gast==0.6.0




gcloud-aio-auth==5.3.2




gcloud-aio-bigquery==7.1.0




gcloud-aio-storage==9.3.0




gcsfs==2025.2.0




google-ads==25.1.0




google-analytics-admin==0.23.4




google-api-core==2.24.1




google-api-python-client==2.160.0




google-apitools==0.5.32




google-auth==2.38.0




google-auth-httplib2==0.2.0




google-auth-oauthlib==1.2.1




google-cloud-access-context-manager==0.2.1




google-cloud-aiplatform==1.80.0




google-cloud-appengine-logging==1.6.0




google-cloud-asset==3.29.0




google-cloud-audit-log==0.3.0




google-cloud-automl==2.16.0




google-cloud-batch==0.17.34




google-cloud-bigquery==3.29.0




google-cloud-bigquery-datatransfer==3.19.0




google-cloud-bigtable==2.28.1




google-cloud-build==3.30.0




google-cloud-common==1.5.0




google-cloud-compute==1.25.0




google-cloud-container==2.56.0




google-cloud-core==2.4.1




google-cloud-datacatalog==3.25.0




google-cloud-datacatalog-lineage==0.3.11




google-cloud-datacatalog-lineage-producer-client==0.2.2




google-cloud-dataflow-client==0.8.16




google-cloud-dataform==0.5.15




google-cloud-dataplex==2.7.0




google-cloud-dataproc==5.17.0




google-cloud-dataproc-metastore==1.18.0




google-cloud-datastore==2.20.2




google-cloud-dlp==3.27.0




google-cloud-documentai==3.2.0




google-cloud-filestore==1.12.0




google-cloud-firestore==2.20.0




google-cloud-kms==3.3.0




google-cloud-language==2.17.0




google-cloud-logging==3.11.4




google-cloud-memcache==1.12.0




google-cloud-monitoring==2.27.0




google-cloud-orchestration-airflow==1.17.0




google-cloud-org-policy==1.13.0




google-cloud-os-config==1.20.0




google-cloud-os-login==2.17.0




google-cloud-pubsub==2.28.0




google-cloud-pubsublite==0.6.1




google-cloud-redis==2.17.0




google-cloud-resource-manager==1.14.0




google-cloud-run==0.10.15




google-cloud-secret-manager==2.23.0




google-cloud-spanner==3.51.0




google-cloud-speech==2.31.0




google-cloud-storage==2.19.0




google-cloud-storage-transfer==1.16.0




google-cloud-tasks==2.19.0




google-cloud-texttospeech==2.25.0




google-cloud-translate==3.20.0




google-cloud-videointelligence==2.16.0




google-cloud-vision==3.10.0




google-cloud-workflows==1.17.0




google-crc32c==1.6.0




google-pasta==0.2.0




google-re2==1.1.20240702




google-resumable-media==2.7.2




googleapis-common-protos==1.67.0




greenlet==3.1.1




grpc-google-iam-v1==0.14.0




grpc-interceptor==0.15.4




grpcio==1.65.5




grpcio-gcp==0.2.2




grpcio-status==1.65.5




gunicorn==23.0.0




h11==0.14.0




h5py==3.12.1




hdfs==2.7.3




httpcore==1.0.7




httplib2==0.22.0




httpx==0.28.1




humanize==4.11.0




hvac==2.3.0




idna==3.10




immutabledict==4.2.1




importlib-metadata==6.11.0




inflection==0.5.1




iniconfig==2.0.0




isodate==0.6.1




itsdangerous==2.2.0




jaraco.classes==3.4.0




jaraco.context==6.0.1




jaraco.functools==4.1.0




jeepney==0.8.0




Jinja2==3.1.5




jmespath==1.0.1




joblib==1.4.2




json-merge-patch==0.2




jsonpickle==3.4.2




jsonschema==4.23.0




jsonschema-specifications==2024.10.1




keras==3.8.0




keyring==25.6.0




keyrings.google-artifactregistry-auth==1.1.2




kombu==5.4.2




kubernetes==31.0.0




kubernetes_asyncio==30.3.1




lazy-object-proxy==1.10.0




leather==0.4.0




libclang==18.1.1




limits==4.0.1




linkify-it-py==2.0.3




lockfile==0.12.2




looker-sdk==25.2.0




Mako==1.3.9




Markdown==3.7




markdown-it-py==3.0.0




MarkupSafe==3.0.2




marshmallow==3.26.1




marshmallow-oneofschema==3.1.1




marshmallow-sqlalchemy==0.28.2




mashumaro==3.14




mdit-py-plugins==0.4.2




mdurl==0.1.2




methodtools==0.4.7




ml-dtypes==0.4.1




more-itertools==10.6.0




msgpack==1.1.0




multidict==6.1.0




mysql-connector-python==9.2.0




mysqlclient==2.2.7




namex==0.0.8




networkx==3.4.2




numpy==1.26.4




oauth2client==4.1.3




oauthlib==3.2.2




objsize==0.7.1




openlineage-integration-common==1.28.0




openlineage-python==1.28.0




openlineage_sql==1.28.0




opentelemetry-api==1.30.0




opentelemetry-exporter-otlp==1.30.0




opentelemetry-exporter-otlp-proto-common==1.30.0




opentelemetry-exporter-otlp-proto-grpc==1.30.0




opentelemetry-exporter-otlp-proto-http==1.30.0




opentelemetry-proto==1.30.0




opentelemetry-sdk==1.30.0




opentelemetry-semantic-conventions==0.51b0




opt_einsum==3.4.0




optree==0.14.0




ordered-set==4.1.0




orjson==3.10.15




overrides==6.5.0




packaging==24.2




pandas==2.1.4




pandas-gbq==0.27.0




paramiko==3.5.1




parsedatetime==2.6




pathspec==0.12.1




pendulum==3.0.0




pip==23.2.1




pipdeptree==2.23.1




platformdirs==4.3.6




pluggy==1.5.0




prison==0.2.1




prometheus_client==0.21.1




prompt_toolkit==3.0.50




propcache==0.2.1




proto-plus==1.26.0




protobuf==5.29.3




psutil==6.1.1




psycopg2-binary==2.9.10




pyarrow==16.1.0




pyarrow-hotfix==0.6




pyasn1==0.6.1




pyasn1_modules==0.4.0




pycparser==2.22




pydantic==2.10.6




pydantic_core==2.27.2




pydata-google-auth==1.9.1




pydot==1.4.2




Pygments==2.19.1




PyJWT==2.10.1




pymongo==4.11.1




PyMySQL==1.1.1




PyNaCl==1.5.0




pyOpenSSL==25.0.0




pyparsing==3.2.1




pytest==7.4.4




python-daemon==3.1.2




python-dateutil==2.9.0.post0




python-http-client==3.3.7




python-nvd3==0.16.0




python-slugify==8.0.4




pytimeparse==1.1.8




pytz==2025.1




PyYAML==6.0.2




redis==5.2.1




referencing==0.36.2




regex==2024.11.6




requests==2.32.3




requests-oauthlib==2.0.0




requests-toolbelt==1.0.0




rfc3339-validator==0.1.4




rich==13.9.4




rich-argparse==1.7.0




rpds-py==0.22.3




rsa==4.9




scikit-learn==1.6.1




scipy==1.15.1




SecretStorage==3.3.3




sendgrid==6.11.0




setproctitle==1.3.4




setuptools==75.8.0




shapely==2.0.7




six==1.17.0




sniffio==1.3.1




snowplow-tracker==1.0.4




sortedcontainers==2.4.0




SQLAlchemy==1.4.54




sqlalchemy-bigquery==1.12.1




SQLAlchemy-JSONField==1.0.2




sqlalchemy-spanner==1.8.0




SQLAlchemy-Utils==0.41.2




sqlfluff==2.3.3




sqllineage==1.4.8




sqlparse==0.5.3




sshtunnel==0.4.0




starkbank-ecdsa==2.2.0




statsd==4.0.1




tabulate==0.9.0




tblib==3.0.0




tenacity==9.0.0




tensorboard==2.18.0




tensorboard-data-server==0.7.2




tensorflow==2.18.0




tensorflow-io-gcs-filesystem==0.37.1




termcolor==2.5.0




text-unidecode==1.3




threadpoolctl==3.5.0




time-machine==2.16.0




tornado==6.4.2




tqdm==4.67.1




types-requests==2.32.0.20241016




typing_extensions==4.12.2




tzdata==2025.1




uc-micro-py==1.0.3




unicodecsv==0.14.1




universal_pathlib==0.2.6




uritemplate==4.1.1




urllib3==2.3.0




vine==5.1.0




virtualenv==20.28.1




wcwidth==0.2.13




websocket-client==1.8.0




websockets==14.2




Werkzeug==2.2.3




wheel==0.45.1




wirerope==1.0.0




wrapt==1.17.2




WTForms==3.1.2




yarl==1.18.3




zipp==3.21.0




zstandard==0.23.0










| 
February 20, 2025 | 
[February 20, 2026](#version-support-dates) | 
| 
|

| 
composer-3-airflow-2.10.2-build.8 | 
3.11.8 | 





Packages







absl-py==2.1.0




agate==1.9.1




aiodebug==2.3.0




aiofiles==23.2.1




aiohappyeyeballs==2.4.4




aiohttp==3.11.11




aiomysql==0.2.0




aiosignal==1.3.2




aiosqlite==0.20.0




alembic==1.14.1




amqp==5.3.1




annotated-types==0.7.0




anyio==4.8.0




apache-airflow==2.10.2+composer




apache-airflow-providers-apache-beam==6.0.0




apache-airflow-providers-celery==3.10.0




apache-airflow-providers-cncf-kubernetes==10.1.0




apache-airflow-providers-common-compat==1.3.0




apache-airflow-providers-common-io==1.5.0




apache-airflow-providers-common-sql==1.21.0




apache-airflow-providers-dbt-cloud==4.0.0




apache-airflow-providers-fab==1.3.0




apache-airflow-providers-ftp==3.12.0




apache-airflow-providers-google==10.26.0




apache-airflow-providers-hashicorp==4.0.0




apache-airflow-providers-http==5.0.0




apache-airflow-providers-imap==3.8.0




apache-airflow-providers-mysql==6.0.0




apache-airflow-providers-openlineage==2.0.0




apache-airflow-providers-postgres==5.14.0




apache-airflow-providers-sendgrid==4.0.0




apache-airflow-providers-smtp==1.9.0




apache-airflow-providers-sqlite==4.0.0




apache-airflow-providers-ssh==4.0.0




apache-airflow-providers-standard==0.0.3




apache-beam==2.62.0




apispec==6.8.1




appdirs==1.4.4




argcomplete==3.5.3




asgiref==3.8.1




astunparse==1.6.3




attrs==25.1.0




babel==2.16.0




backoff==2.2.1




backports.tarfile==1.2.0




bcrypt==4.2.1




billiard==4.2.1




blinker==1.9.0




CacheControl==0.14.2




cachelib==0.9.0




cachetools==5.5.1




cattrs==24.1.2




celery==5.4.0




certifi==2025.1.31




cffi==1.17.1




chardet==5.2.0




charset-normalizer==3.4.1




click==8.1.8




click-didyoumean==0.3.1




click-plugins==1.1.1




click-repl==0.3.0




clickclick==20.10.2




cloudpickle==2.2.1




colorama==0.4.6




colorlog==6.9.0




ConfigUpdater==3.2




connexion==2.14.2




crcmod==1.7




cron-descriptor==1.4.5




croniter==6.0.0




cryptography==44.0.0




daff==1.3.46




db-dtypes==1.4.0




dbt-adapters==1.13.2




dbt-bigquery==1.9.1




dbt-common==1.14.0




dbt-core==1.9.2




dbt-extractor==0.5.1




dbt-semantic-interfaces==0.7.4




decorator==5.1.1




deepdiff==7.0.1




Deprecated==1.2.18




diff_cover==9.2.2




dill==0.3.1.1




distlib==0.3.9




dnspython==2.7.0




docopt==0.6.2




docstring_parser==0.16




durationpy==0.9




email_validator==2.2.0




fastavro==1.10.0




fasteners==0.19




filelock==3.17.0




firebase-admin==6.6.0




Flask==2.2.5




Flask-AppBuilder==4.5.0




Flask-Babel==2.0.0




Flask-Bcrypt==1.0.1




Flask-Caching==2.3.0




Flask-JWT-Extended==4.7.1




Flask-Limiter==3.10.1




Flask-Login==0.6.3




Flask-Session==0.5.0




Flask-SQLAlchemy==2.5.1




Flask-WTF==1.2.2




flatbuffers==25.1.24




flower==2.0.1




frozenlist==1.5.0




fsspec==2024.12.0




gast==0.6.0




gcloud-aio-auth==5.3.2




gcloud-aio-bigquery==7.1.0




gcloud-aio-storage==9.3.0




gcsfs==2024.12.0




google-ads==25.1.0




google-analytics-admin==0.23.3




google-api-core==2.24.1




google-api-python-client==2.160.0




google-apitools==0.5.32




google-auth==2.38.0




google-auth-httplib2==0.2.0




google-auth-oauthlib==1.2.1




google-cloud-access-context-manager==0.2.1




google-cloud-aiplatform==1.79.0




google-cloud-appengine-logging==1.5.0




google-cloud-asset==3.28.0




google-cloud-audit-log==0.3.0




google-cloud-automl==2.15.0




google-cloud-batch==0.17.33




google-cloud-bigquery==3.29.0




google-cloud-bigquery-datatransfer==3.18.0




google-cloud-bigtable==2.28.1




google-cloud-build==3.29.0




google-cloud-common==1.4.0




google-cloud-compute==1.24.0




google-cloud-container==2.55.1




google-cloud-core==2.4.1




google-cloud-datacatalog==3.24.1




google-cloud-datacatalog-lineage==0.3.11




google-cloud-datacatalog-lineage-producer-client==0.2.2




google-cloud-dataflow-client==0.8.15




google-cloud-dataform==0.5.14




google-cloud-dataplex==2.6.0




google-cloud-dataproc==5.16.0




google-cloud-dataproc-metastore==1.17.0




google-cloud-datastore==2.20.2




google-cloud-dlp==3.26.0




google-cloud-documentai==3.1.0




google-cloud-filestore==1.11.0




google-cloud-firestore==2.20.0




google-cloud-kms==3.2.2




google-cloud-language==2.16.0




google-cloud-logging==3.11.4




google-cloud-memcache==1.11.0




google-cloud-monitoring==2.26.0




google-cloud-orchestration-airflow==1.16.1




google-cloud-org-policy==1.12.0




google-cloud-os-config==1.19.0




google-cloud-os-login==2.16.0




google-cloud-pubsub==2.28.0




google-cloud-pubsublite==0.6.1




google-cloud-redis==2.17.0




google-cloud-resource-manager==1.14.0




google-cloud-run==0.10.14




google-cloud-secret-manager==2.22.1




google-cloud-spanner==3.51.0




google-cloud-speech==2.30.0




google-cloud-storage==2.19.0




google-cloud-storage-transfer==1.15.0




google-cloud-tasks==2.18.0




google-cloud-texttospeech==2.24.0




google-cloud-translate==3.19.0




google-cloud-videointelligence==2.15.0




google-cloud-vision==3.9.0




google-cloud-workflows==1.16.0




google-crc32c==1.6.0




google-pasta==0.2.0




google-re2==1.1.20240702




google-resumable-media==2.7.2




googleapis-common-protos==1.66.0




greenlet==3.1.1




grpc-google-iam-v1==0.14.0




grpc-interceptor==0.15.4




grpcio==1.65.5




grpcio-gcp==0.2.2




grpcio-status==1.65.5




gunicorn==23.0.0




h11==0.14.0




h5py==3.12.1




hdfs==2.7.3




httpcore==1.0.7




httplib2==0.22.0




httpx==0.28.1




humanize==4.11.0




hvac==2.3.0




idna==3.10




immutabledict==4.2.1




importlib-metadata==6.11.0




inflection==0.5.1




iniconfig==2.0.0




isodate==0.6.1




itsdangerous==2.2.0




jaraco.classes==3.4.0




jaraco.context==6.0.1




jaraco.functools==4.1.0




jeepney==0.8.0




Jinja2==3.1.5




jmespath==1.0.1




joblib==1.4.2




json-merge-patch==0.2




jsonpickle==3.4.2




jsonschema==4.23.0




jsonschema-specifications==2024.10.1




keras==3.8.0




keyring==25.6.0




keyrings.google-artifactregistry-auth==1.1.2




kombu==5.4.2




kubernetes==31.0.0




kubernetes_asyncio==30.3.1




lazy-object-proxy==1.10.0




leather==0.4.0




libclang==18.1.1




limits==4.0.1




linkify-it-py==2.0.3




lockfile==0.12.2




looker-sdk==25.0.0




Mako==1.3.8




Markdown==3.7




markdown-it-py==3.0.0




MarkupSafe==3.0.2




marshmallow==3.26.0




marshmallow-oneofschema==3.1.1




marshmallow-sqlalchemy==0.28.2




mashumaro==3.14




mdit-py-plugins==0.4.2




mdurl==0.1.2




methodtools==0.4.7




ml-dtypes==0.4.1




more-itertools==10.6.0




msgpack==1.1.0




multidict==6.1.0




mysql-connector-python==9.2.0




mysqlclient==2.2.7




namex==0.0.8




networkx==3.4.2




numpy==1.26.4




oauth2client==4.1.3




oauthlib==3.2.2




objsize==0.7.1




openlineage-integration-common==1.27.0




openlineage-python==1.27.0




openlineage_sql==1.27.0




opentelemetry-api==1.29.0




opentelemetry-exporter-otlp==1.29.0




opentelemetry-exporter-otlp-proto-common==1.29.0




opentelemetry-exporter-otlp-proto-grpc==1.29.0




opentelemetry-exporter-otlp-proto-http==1.29.0




opentelemetry-proto==1.29.0




opentelemetry-sdk==1.29.0




opentelemetry-semantic-conventions==0.50b0




opt_einsum==3.4.0




optree==0.14.0




ordered-set==4.1.0




orjson==3.10.15




overrides==6.5.0




packaging==24.2




pandas==2.1.4




pandas-gbq==0.26.1




paramiko==3.5.0




parsedatetime==2.6




pathspec==0.12.1




pendulum==3.0.0




pip==23.2.1




pipdeptree==2.23.1




platformdirs==4.3.6




pluggy==1.5.0




prison==0.2.1




prometheus_client==0.21.1




prompt_toolkit==3.0.50




propcache==0.2.1




proto-plus==1.26.0




protobuf==5.29.3




psutil==6.1.1




psycopg2-binary==2.9.10




pyarrow==16.1.0




pyarrow-hotfix==0.6




pyasn1==0.6.1




pyasn1_modules==0.4.0




pycparser==2.22




pydantic==2.10.6




pydantic_core==2.27.2




pydata-google-auth==1.9.1




pydot==1.4.2




Pygments==2.19.1




PyJWT==2.10.1




pymongo==4.11




PyMySQL==1.1.1




PyNaCl==1.5.0




pyOpenSSL==25.0.0




pyparsing==3.2.1




pytest==8.3.4




python-daemon==3.1.2




python-dateutil==2.9.0.post0




python-http-client==3.3.7




python-nvd3==0.16.0




python-slugify==8.0.4




pytimeparse==1.1.8




pytz==2025.1




PyYAML==6.0.2




redis==5.2.1




referencing==0.36.2




regex==2024.11.6




requests==2.32.3




requests-oauthlib==2.0.0




requests-toolbelt==1.0.0




rfc3339-validator==0.1.4




rich==13.9.4




rich-argparse==1.6.0




rpds-py==0.22.3




rsa==4.9




scikit-learn==1.6.1




scipy==1.15.1




SecretStorage==3.3.3




sendgrid==6.11.0




setproctitle==1.3.4




setuptools==75.8.0




shapely==2.0.7




six==1.17.0




sniffio==1.3.1




snowplow-tracker==1.0.4




sortedcontainers==2.4.0




SQLAlchemy==1.4.54




sqlalchemy-bigquery==1.12.1




SQLAlchemy-JSONField==1.0.2




sqlalchemy-spanner==1.8.0




SQLAlchemy-Utils==0.41.2




sqlfluff==2.3.3




sqllineage==1.4.8




sqlparse==0.5.3




sshtunnel==0.4.0




starkbank-ecdsa==2.2.0




statsd==4.0.1




tabulate==0.9.0




tblib==3.0.0




tenacity==9.0.0




tensorboard==2.18.0




tensorboard-data-server==0.7.2




tensorflow==2.18.0




tensorflow-io-gcs-filesystem==0.37.1




termcolor==2.5.0




text-unidecode==1.3




threadpoolctl==3.5.0




time-machine==2.16.0




tornado==6.4.2




tqdm==4.67.1




types-requests==2.32.0.20241016




typing_extensions==4.12.2




tzdata==2025.1




uc-micro-py==1.0.3




unicodecsv==0.14.1




universal_pathlib==0.2.6




uritemplate==4.1.1




urllib3==2.3.0




vine==5.1.0




virtualenv==20.29.1




wcwidth==0.2.13




websocket-client==1.8.0




websockets==14.2




Werkzeug==2.2.3




wheel==0.45.1




wirerope==1.0.0




wrapt==1.17.2




WTForms==3.1.2




yarl==1.18.3




zipp==3.21.0




zstandard==0.23.0










| 
February 13, 2025 | 
April 17, 2026 | 
| 
|

| 
composer-3-airflow-2.9.3-build.15 | 
3.11.8 | 





Packages







absl-py==2.1.0




agate==1.9.1




aiodebug==2.3.0




aiofiles==23.2.1




aiohappyeyeballs==2.4.4




aiohttp==3.11.11




aiomysql==0.2.0




aiosignal==1.3.2




aiosqlite==0.20.0




alembic==1.14.1




amqp==5.3.1




annotated-types==0.7.0




anyio==4.8.0




apache-airflow==2.9.3+composer




apache-airflow-providers-apache-beam==6.0.0




apache-airflow-providers-celery==3.10.0




apache-airflow-providers-cncf-kubernetes==10.1.0




apache-airflow-providers-common-compat==1.3.0




apache-airflow-providers-common-io==1.5.0




apache-airflow-providers-common-sql==1.21.0




apache-airflow-providers-dbt-cloud==4.0.0




apache-airflow-providers-fab==1.2.2




apache-airflow-providers-ftp==3.12.0




apache-airflow-providers-google==10.26.0




apache-airflow-providers-hashicorp==4.0.0




apache-airflow-providers-http==5.0.0




apache-airflow-providers-imap==3.8.0




apache-airflow-providers-mysql==6.0.0




apache-airflow-providers-openlineage==2.0.0




apache-airflow-providers-postgres==5.14.0




apache-airflow-providers-sendgrid==4.0.0




apache-airflow-providers-smtp==1.9.0




apache-airflow-providers-sqlite==4.0.0




apache-airflow-providers-ssh==4.0.0




apache-airflow-providers-standard==0.0.3




apache-beam==2.62.0




apispec==6.8.1




appdirs==1.4.4




argcomplete==3.5.3




asgiref==3.8.1




astunparse==1.6.3




attrs==25.1.0




babel==2.16.0




backoff==2.2.1




backports.tarfile==1.2.0




bcrypt==4.2.1




billiard==4.2.1




blinker==1.9.0




CacheControl==0.14.2




cachelib==0.9.0




cachetools==5.5.1




cattrs==24.1.2




celery==5.4.0




certifi==2025.1.31




cffi==1.17.1




chardet==5.2.0




charset-normalizer==3.4.1




click==8.1.8




click-didyoumean==0.3.1




click-plugins==1.1.1




click-repl==0.3.0




clickclick==20.10.2




cloudpickle==2.2.1




colorama==0.4.6




colorlog==4.8.0




ConfigUpdater==3.2




connexion==2.14.2




crcmod==1.7




cron-descriptor==1.4.5




croniter==6.0.0




cryptography==44.0.0




daff==1.3.46




db-dtypes==1.4.0




dbt-adapters==1.13.2




dbt-bigquery==1.9.1




dbt-common==1.14.0




dbt-core==1.9.2




dbt-extractor==0.5.1




dbt-semantic-interfaces==0.7.4




decorator==5.1.1




deepdiff==7.0.1




Deprecated==1.2.18




diff_cover==9.2.2




dill==0.3.1.1




distlib==0.3.9




dnspython==2.7.0




docopt==0.6.2




docstring_parser==0.16




durationpy==0.9




email_validator==2.2.0




fastavro==1.10.0




fasteners==0.19




filelock==3.17.0




firebase-admin==6.6.0




Flask==2.2.5




Flask-AppBuilder==4.5.0




Flask-Babel==2.0.0




Flask-Bcrypt==1.0.1




Flask-Caching==2.3.0




Flask-JWT-Extended==4.7.1




Flask-Limiter==3.10.1




Flask-Login==0.6.3




Flask-Session==0.5.0




Flask-SQLAlchemy==2.5.1




Flask-WTF==1.2.2




flatbuffers==25.1.24




flower==2.0.1




frozenlist==1.5.0




fsspec==2024.12.0




gast==0.6.0




gcloud-aio-auth==5.3.2




gcloud-aio-bigquery==7.1.0




gcloud-aio-storage==9.3.0




gcsfs==2024.12.0




google-ads==25.1.0




google-analytics-admin==0.23.3




google-api-core==2.24.1




google-api-python-client==2.160.0




google-apitools==0.5.32




google-auth==2.38.0




google-auth-httplib2==0.2.0




google-auth-oauthlib==1.2.1




google-cloud-access-context-manager==0.2.1




google-cloud-aiplatform==1.79.0




google-cloud-appengine-logging==1.5.0




google-cloud-asset==3.28.0




google-cloud-audit-log==0.3.0




google-cloud-automl==2.15.0




google-cloud-batch==0.17.33




google-cloud-bigquery==3.29.0




google-cloud-bigquery-datatransfer==3.18.0




google-cloud-bigtable==2.28.1




google-cloud-build==3.29.0




google-cloud-common==1.4.0




google-cloud-compute==1.24.0




google-cloud-container==2.55.1




google-cloud-core==2.4.1




google-cloud-datacatalog==3.24.1




google-cloud-datacatalog-lineage==0.3.11




google-cloud-datacatalog-lineage-producer-client==0.2.2




google-cloud-dataflow-client==0.8.15




google-cloud-dataform==0.5.14




google-cloud-dataplex==2.6.0




google-cloud-dataproc==5.16.0




google-cloud-dataproc-metastore==1.17.0




google-cloud-datastore==2.20.2




google-cloud-dlp==3.26.0




google-cloud-documentai==3.1.0




google-cloud-filestore==1.11.0




google-cloud-firestore==2.20.0




google-cloud-kms==3.2.2




google-cloud-language==2.16.0




google-cloud-logging==3.11.4




google-cloud-memcache==1.11.0




google-cloud-monitoring==2.26.0




google-cloud-orchestration-airflow==1.16.1




google-cloud-org-policy==1.12.0




google-cloud-os-config==1.19.0




google-cloud-os-login==2.16.0




google-cloud-pubsub==2.28.0




google-cloud-pubsublite==0.6.1




google-cloud-redis==2.17.0




google-cloud-resource-manager==1.14.0




google-cloud-run==0.10.14




google-cloud-secret-manager==2.22.1




google-cloud-spanner==3.51.0




google-cloud-speech==2.30.0




google-cloud-storage==2.19.0




google-cloud-storage-transfer==1.15.0




google-cloud-tasks==2.18.0




google-cloud-texttospeech==2.24.0




google-cloud-translate==3.19.0




google-cloud-videointelligence==2.15.0




google-cloud-vision==3.9.0




google-cloud-workflows==1.16.0




google-crc32c==1.6.0




google-pasta==0.2.0




google-re2==1.1.20240702




google-resumable-media==2.7.2




googleapis-common-protos==1.66.0




greenlet==3.1.1




grpc-google-iam-v1==0.14.0




grpc-interceptor==0.15.4




grpcio==1.65.5




grpcio-gcp==0.2.2




grpcio-status==1.65.5




gunicorn==23.0.0




h11==0.14.0




h5py==3.12.1




hdfs==2.7.3




httpcore==1.0.7




httplib2==0.22.0




httpx==0.28.1




humanize==4.11.0




hvac==2.3.0




idna==3.10




immutabledict==4.2.1




importlib-metadata==6.11.0




inflection==0.5.1




iniconfig==2.0.0




isodate==0.6.1




itsdangerous==2.2.0




jaraco.classes==3.4.0




jaraco.context==6.0.1




jaraco.functools==4.1.0




jeepney==0.8.0




Jinja2==3.1.5




jmespath==1.0.1




joblib==1.4.2




json-merge-patch==0.2




jsonpickle==3.4.2




jsonschema==4.23.0




jsonschema-specifications==2024.10.1




keras==3.8.0




keyring==25.6.0




keyrings.google-artifactregistry-auth==1.1.2




kombu==5.4.2




kubernetes==31.0.0




kubernetes_asyncio==30.3.1




lazy-object-proxy==1.10.0




leather==0.4.0




libclang==18.1.1




limits==4.0.1




linkify-it-py==2.0.3




lockfile==0.12.2




looker-sdk==25.0.0




Mako==1.3.8




Markdown==3.7




markdown-it-py==3.0.0




MarkupSafe==3.0.2




marshmallow==3.26.0




marshmallow-oneofschema==3.1.1




marshmallow-sqlalchemy==0.28.2




mashumaro==3.14




mdit-py-plugins==0.4.2




mdurl==0.1.2




methodtools==0.4.7




ml-dtypes==0.4.1




more-itertools==10.6.0




msgpack==1.1.0




multidict==6.1.0




mysql-connector-python==9.2.0




mysqlclient==2.2.7




namex==0.0.8




networkx==3.4.2




numpy==1.26.4




oauth2client==4.1.3




oauthlib==3.2.2




objsize==0.7.1




openlineage-integration-common==1.27.0




openlineage-python==1.27.0




openlineage_sql==1.27.0




opentelemetry-api==1.29.0




opentelemetry-exporter-otlp==1.29.0




opentelemetry-exporter-otlp-proto-common==1.29.0




opentelemetry-exporter-otlp-proto-grpc==1.29.0




opentelemetry-exporter-otlp-proto-http==1.29.0




opentelemetry-proto==1.29.0




opentelemetry-sdk==1.29.0




opentelemetry-semantic-conventions==0.50b0




opt_einsum==3.4.0




optree==0.14.0




ordered-set==4.1.0




orjson==3.10.15




overrides==6.5.0




packaging==24.2




pandas==2.1.4




pandas-gbq==0.26.1




paramiko==3.5.0




parsedatetime==2.6




pathspec==0.12.1




pendulum==3.0.0




pip==23.2.1




pipdeptree==2.23.1




platformdirs==4.3.6




pluggy==1.5.0




prison==0.2.1




prometheus_client==0.21.1




prompt_toolkit==3.0.50




propcache==0.2.1




proto-plus==1.26.0




protobuf==5.29.3




psutil==6.1.1




psycopg2-binary==2.9.10




pyarrow==16.1.0




pyarrow-hotfix==0.6




pyasn1==0.6.1




pyasn1_modules==0.4.0




pycparser==2.22




pydantic==2.10.6




pydantic_core==2.27.2




pydata-google-auth==1.9.1




pydot==1.4.2




Pygments==2.19.1




PyJWT==2.10.1




pymongo==4.11




PyMySQL==1.1.1




PyNaCl==1.5.0




pyOpenSSL==25.0.0




pyparsing==3.2.1




pytest==7.4.4




python-daemon==3.1.2




python-dateutil==2.9.0.post0




python-http-client==3.3.7




python-nvd3==0.16.0




python-slugify==8.0.4




pytimeparse==1.1.8




pytz==2025.1




PyYAML==6.0.2




redis==5.2.1




referencing==0.36.2




regex==2024.11.6




requests==2.32.3




requests-oauthlib==2.0.0




requests-toolbelt==1.0.0




rfc3339-validator==0.1.4




rich==13.9.4




rich-argparse==1.6.0




rpds-py==0.22.3




rsa==4.9




scikit-learn==1.6.1




scipy==1.15.1




SecretStorage==3.3.3




sendgrid==6.11.0




setproctitle==1.3.4




setuptools==75.8.0




shapely==2.0.7




six==1.17.0




sniffio==1.3.1




snowplow-tracker==1.0.4




sortedcontainers==2.4.0




SQLAlchemy==1.4.54




sqlalchemy-bigquery==1.12.1




SQLAlchemy-JSONField==1.0.2




sqlalchemy-spanner==1.8.0




SQLAlchemy-Utils==0.41.2




sqlfluff==2.3.3




sqllineage==1.4.8




sqlparse==0.5.3




sshtunnel==0.4.0




starkbank-ecdsa==2.2.0




statsd==4.0.1




tabulate==0.9.0




tblib==3.0.0




tenacity==9.0.0




tensorboard==2.18.0




tensorboard-data-server==0.7.2




tensorflow==2.18.0




tensorflow-io-gcs-filesystem==0.37.1




termcolor==2.5.0




text-unidecode==1.3




threadpoolctl==3.5.0




time-machine==2.16.0




tornado==6.4.2




tqdm==4.67.1




types-requests==2.32.0.20241016




typing_extensions==4.12.2




tzdata==2025.1




uc-micro-py==1.0.3




unicodecsv==0.14.1




universal_pathlib==0.2.6




uritemplate==4.1.1




urllib3==2.3.0




vine==5.1.0




virtualenv==20.29.1




wcwidth==0.2.13




websocket-client==1.8.0




websockets==14.2




Werkzeug==2.2.3




wheel==0.45.1




wirerope==1.0.0




wrapt==1.17.2




WTForms==3.1.2




yarl==1.18.3




zipp==3.21.0




zstandard==0.23.0










| 
February 13, 2025 | 
[February 13, 2026](#version-support-dates) | 
| 
|

| 
composer-3-airflow-2.10.2-build.7 | 
3.11.8 | 





Packages







absl-py==2.1.0




agate==1.9.1




aiodebug==2.3.0




aiofiles==23.2.1




aiohappyeyeballs==2.4.4




aiohttp==3.11.11




aiomysql==0.2.0




aiosignal==1.3.2




aiosqlite==0.20.0




alembic==1.14.0




amqp==5.3.1




annotated-types==0.7.0




anyio==4.8.0




apache-airflow==2.10.2+composer




apache-airflow-providers-apache-beam==6.0.0




apache-airflow-providers-celery==3.8.5




apache-airflow-providers-cncf-kubernetes==10.1.0




apache-airflow-providers-common-compat==1.3.0




apache-airflow-providers-common-io==1.5.0




apache-airflow-providers-common-sql==1.21.0




apache-airflow-providers-dbt-cloud==4.0.0




apache-airflow-providers-fab==1.3.0




apache-airflow-providers-ftp==3.12.0




apache-airflow-providers-google==10.26.0




apache-airflow-providers-hashicorp==4.0.0




apache-airflow-providers-http==5.0.0




apache-airflow-providers-imap==3.8.0




apache-airflow-providers-mysql==6.0.0




apache-airflow-providers-openlineage==2.0.0




apache-airflow-providers-postgres==5.14.0




apache-airflow-providers-sendgrid==4.0.0




apache-airflow-providers-smtp==1.9.0




apache-airflow-providers-sqlite==4.0.0




apache-airflow-providers-ssh==4.0.0




apache-airflow-providers-standard==0.0.3




apache-beam==2.61.0




apispec==6.8.1




appdirs==1.4.4




argcomplete==3.5.3




asgiref==3.8.1




astunparse==1.6.3




attrs==24.3.0




babel==2.16.0




backoff==2.2.1




backports.tarfile==1.2.0




bcrypt==4.2.1




billiard==4.2.1




blinker==1.9.0




CacheControl==0.14.2




cachelib==0.9.0




cachetools==5.5.0




cattrs==24.1.2




celery==5.4.0




certifi==2024.12.14




cffi==1.17.1




chardet==5.2.0




charset-normalizer==3.4.1




click==8.1.8




click-didyoumean==0.3.1




click-plugins==1.1.1




click-repl==0.3.0




clickclick==20.10.2




cloudpickle==2.2.1




colorama==0.4.6




colorlog==6.9.0




ConfigUpdater==3.2




connexion==2.14.2




crcmod==1.7




cron-descriptor==1.4.5




croniter==6.0.0




cryptography==43.0.3




daff==1.3.46




db-dtypes==1.3.1




dbt-adapters==1.7.0




dbt-bigquery==1.9.1




dbt-common==1.10.0




dbt-core==1.8.8




dbt-extractor==0.5.1




dbt-semantic-interfaces==0.5.1




decorator==5.1.1




deepdiff==7.0.1




Deprecated==1.2.15




diff_cover==9.2.1




dill==0.3.1.1




distlib==0.3.9




dnspython==2.7.0




docopt==0.6.2




docstring_parser==0.16




durationpy==0.9




email_validator==2.2.0




fastavro==1.10.0




fasteners==0.19




filelock==3.15.4




firebase-admin==6.6.0




Flask==2.2.5




Flask-AppBuilder==4.5.0




Flask-Babel==2.0.0




Flask-Bcrypt==1.0.1




Flask-Caching==2.3.0




Flask-JWT-Extended==4.7.1




Flask-Limiter==3.10.0




Flask-Login==0.6.3




Flask-Session==0.5.0




Flask-SQLAlchemy==2.5.1




Flask-WTF==1.2.2




flatbuffers==24.12.23




flower==2.0.1




frozenlist==1.5.0




fsspec==2024.12.0




gast==0.6.0




gcloud-aio-auth==5.3.2




gcloud-aio-bigquery==7.1.0




gcloud-aio-storage==9.3.0




gcsfs==2024.12.0




google-ads==25.1.0




google-analytics-admin==0.23.3




google-api-core==2.24.0




google-api-python-client==2.158.0




google-apitools==0.5.32




google-auth==2.37.0




google-auth-httplib2==0.2.0




google-auth-oauthlib==1.2.1




google-cloud-access-context-manager==0.2.1




google-cloud-aiplatform==1.76.0




google-cloud-appengine-logging==1.5.0




google-cloud-asset==3.28.0




google-cloud-audit-log==0.3.0




google-cloud-automl==2.15.0




google-cloud-batch==0.17.33




google-cloud-bigquery==3.27.0




google-cloud-bigquery-datatransfer==3.18.0




google-cloud-bigtable==2.28.0




google-cloud-build==3.28.0




google-cloud-common==1.4.0




google-cloud-compute==1.23.0




google-cloud-container==2.55.0




google-cloud-core==2.4.1




google-cloud-datacatalog==3.24.1




google-cloud-datacatalog-lineage==0.3.11




google-cloud-datacatalog-lineage-producer-client==0.2.2




google-cloud-dataflow-client==0.8.15




google-cloud-dataform==0.5.14




google-cloud-dataplex==2.6.0




google-cloud-dataproc==5.16.0




google-cloud-dataproc-metastore==1.17.0




google-cloud-datastore==2.20.2




google-cloud-dlp==3.26.0




google-cloud-documentai==3.1.0




google-cloud-filestore==1.11.0




google-cloud-firestore==2.19.0




google-cloud-kms==3.2.1




google-cloud-language==2.16.0




google-cloud-logging==3.11.3




google-cloud-memcache==1.11.0




google-cloud-monitoring==2.25.0




google-cloud-orchestration-airflow==1.16.0




google-cloud-org-policy==1.12.0




google-cloud-os-config==1.19.0




google-cloud-os-login==2.16.0




google-cloud-pubsub==2.27.2




google-cloud-pubsublite==0.6.1




google-cloud-redis==2.17.0




google-cloud-resource-manager==1.14.0




google-cloud-run==0.10.14




google-cloud-secret-manager==2.22.0




google-cloud-spanner==3.51.0




google-cloud-speech==2.30.0




google-cloud-storage==2.19.0




google-cloud-storage-transfer==1.15.0




google-cloud-tasks==2.18.0




google-cloud-texttospeech==2.23.0




google-cloud-translate==3.19.0




google-cloud-videointelligence==2.15.0




google-cloud-vision==3.9.0




google-cloud-workflows==1.16.0




google-crc32c==1.6.0




google-pasta==0.2.0




google-re2==1.1.20240702




google-resumable-media==2.7.2




googleapis-common-protos==1.66.0




greenlet==3.1.1




grpc-google-iam-v1==0.14.0




grpc-interceptor==0.15.4




grpcio==1.65.5




grpcio-gcp==0.2.2




grpcio-status==1.62.3




gunicorn==23.0.0




h11==0.14.0




h5py==3.12.1




hdfs==2.7.3




httpcore==1.0.7




httplib2==0.22.0




httpx==0.28.1




humanize==4.11.0




hvac==2.3.0




idna==3.10




immutabledict==4.2.1




importlib-metadata==6.11.0




inflection==0.5.1




iniconfig==2.0.0




isodate==0.6.1




itsdangerous==2.2.0




jaraco.classes==3.4.0




jaraco.context==6.0.1




jaraco.functools==4.1.0




jeepney==0.8.0




Jinja2==3.1.5




jmespath==1.0.1




json-merge-patch==0.2




jsonpickle==3.4.2




jsonschema==4.23.0




jsonschema-specifications==2024.10.1




keras==3.8.0




keyring==25.5.0




keyrings.google-artifactregistry-auth==1.1.2




kombu==5.4.2




kubernetes==31.0.0




kubernetes_asyncio==30.3.1




lazy-object-proxy==1.10.0




leather==0.4.0




libclang==18.1.1




limits==4.0.0




linkify-it-py==2.0.3




lockfile==0.12.2




Logbook==1.5.3




looker-sdk==24.20.0




Mako==1.3.8




Markdown==3.7




markdown-it-py==3.0.0




MarkupSafe==3.0.2




marshmallow==3.25.1




marshmallow-oneofschema==3.1.1




marshmallow-sqlalchemy==0.28.2




mashumaro==3.15




mdit-py-plugins==0.4.2




mdurl==0.1.2




methodtools==0.4.7




minimal-snowplow-tracker==0.0.2




ml-dtypes==0.4.1




more-itertools==10.5.0




msgpack==1.1.0




multidict==6.1.0




mysql-connector-python==9.1.0




mysqlclient==2.2.7




namex==0.0.8




networkx==3.4.2




numpy==1.26.4




oauth2client==4.1.3




oauthlib==3.2.2




objsize==0.7.0




openlineage-integration-common==1.26.0




openlineage-python==1.26.0




openlineage_sql==1.26.0




opentelemetry-api==1.27.0




opentelemetry-exporter-otlp==1.27.0




opentelemetry-exporter-otlp-proto-common==1.27.0




opentelemetry-exporter-otlp-proto-grpc==1.27.0




opentelemetry-exporter-otlp-proto-http==1.27.0




opentelemetry-proto==1.27.0




opentelemetry-sdk==1.27.0




opentelemetry-semantic-conventions==0.48b0




opt_einsum==3.4.0




optree==0.13.1




ordered-set==4.1.0




orjson==3.10.14




overrides==6.5.0




packaging==24.2




pandas==2.1.4




pandas-gbq==0.26.1




paramiko==3.5.0




parsedatetime==2.6




pathspec==0.12.1




pendulum==3.0.0




pip==23.2.1




pipdeptree==2.23.1




platformdirs==4.3.6




pluggy==1.5.0




prison==0.2.1




prometheus_client==0.21.1




prompt_toolkit==3.0.48




propcache==0.2.1




proto-plus==1.25.0




protobuf==4.25.5




psutil==6.1.1




psycopg2-binary==2.9.10




pyarrow==16.1.0




pyarrow-hotfix==0.6




pyasn1==0.6.1




pyasn1_modules==0.4.0




pycparser==2.22




pydantic==2.10.5




pydantic_core==2.27.2




pydata-google-auth==1.9.0




pydot==1.4.2




Pygments==2.19.1




PyJWT==2.10.1




pymongo==4.10.1




PyMySQL==1.1.1




PyNaCl==1.5.0




pyOpenSSL==25.0.0




pyparsing==3.2.1




pytest==8.3.4




python-daemon==3.1.2




python-dateutil==2.9.0.post0




python-http-client==3.3.7




python-nvd3==0.16.0




python-slugify==8.0.4




pytimeparse==1.1.8




pytz==2024.2




PyYAML==6.0.2




redis==5.2.1




referencing==0.35.1




regex==2024.11.6




requests==2.32.3




requests-oauthlib==2.0.0




requests-toolbelt==1.0.0




rfc3339-validator==0.1.4




rich==13.9.4




rich-argparse==1.6.0




rpds-py==0.22.3




rsa==4.9




SecretStorage==3.3.3




sendgrid==6.11.0




setproctitle==1.3.4




setuptools==75.8.0




shapely==2.0.6




six==1.17.0




sniffio==1.3.1




sortedcontainers==2.4.0




SQLAlchemy==1.4.54




sqlalchemy-bigquery==1.12.0




SQLAlchemy-JSONField==1.0.2




sqlalchemy-spanner==1.8.0




SQLAlchemy-Utils==0.41.2




sqlfluff==2.3.3




sqllineage==1.4.8




sqlparse==0.5.3




sshtunnel==0.4.0




starkbank-ecdsa==2.2.0




statsd==4.0.1




tabulate==0.9.0




tblib==3.0.0




tenacity==9.0.0




tensorboard==2.18.0




tensorboard-data-server==0.7.2




tensorflow==2.18.0




tensorflow-io-gcs-filesystem==0.37.1




termcolor==2.5.0




text-unidecode==1.3




time-machine==2.16.0




tornado==6.4.2




tqdm==4.67.1




typing_extensions==4.12.2




tzdata==2024.2




uc-micro-py==1.0.3




unicodecsv==0.14.1




universal_pathlib==0.2.6




uritemplate==4.1.1




urllib3==2.2.3




vine==5.1.0




virtualenv==20.28.1




wcwidth==0.2.13




websocket-client==1.8.0




websockets==14.1




Werkzeug==2.2.3




wheel==0.45.1




wirerope==0.4.8




wrapt==1.17.1




WTForms==3.1.2




yarl==1.18.3




zipp==3.21.0




zstandard==0.23.0










| 
January 28, 2025 | 
April 17, 2026 | 
| 
|

| 
composer-3-airflow-2.9.3-build.14 | 
3.11.8 | 





Packages







absl-py==2.1.0




agate==1.9.1




aiodebug==2.3.0




aiofiles==23.2.1




aiohappyeyeballs==2.4.4




aiohttp==3.11.11




aiomysql==0.2.0




aiosignal==1.3.2




aiosqlite==0.20.0




alembic==1.14.0




amqp==5.3.1




annotated-types==0.7.0




anyio==4.8.0




apache-airflow==2.9.3+composer




apache-airflow-providers-apache-beam==6.0.0




apache-airflow-providers-celery==3.8.5




apache-airflow-providers-cncf-kubernetes==10.1.0




apache-airflow-providers-common-compat==1.3.0




apache-airflow-providers-common-io==1.5.0




apache-airflow-providers-common-sql==1.21.0




apache-airflow-providers-dbt-cloud==4.0.0




apache-airflow-providers-fab==1.2.2




apache-airflow-providers-ftp==3.12.0




apache-airflow-providers-google==10.26.0




apache-airflow-providers-hashicorp==4.0.0




apache-airflow-providers-http==5.0.0




apache-airflow-providers-imap==3.8.0




apache-airflow-providers-mysql==6.0.0




apache-airflow-providers-openlineage==2.0.0




apache-airflow-providers-postgres==5.14.0




apache-airflow-providers-sendgrid==4.0.0




apache-airflow-providers-smtp==1.9.0




apache-airflow-providers-sqlite==4.0.0




apache-airflow-providers-ssh==4.0.0




apache-airflow-providers-standard==0.0.3




apache-beam==2.61.0




apispec==6.8.1




appdirs==1.4.4




argcomplete==3.5.3




asgiref==3.8.1




astunparse==1.6.3




attrs==24.3.0




babel==2.16.0




backoff==2.2.1




backports.tarfile==1.2.0




bcrypt==4.2.1




billiard==4.2.1




blinker==1.9.0




CacheControl==0.14.2




cachelib==0.9.0




cachetools==5.5.0




cattrs==24.1.2




celery==5.4.0




certifi==2024.12.14




cffi==1.17.1




chardet==5.2.0




charset-normalizer==3.4.1




click==8.1.8




click-didyoumean==0.3.1




click-plugins==1.1.1




click-repl==0.3.0




clickclick==20.10.2




cloudpickle==2.2.1




colorama==0.4.6




colorlog==4.8.0




ConfigUpdater==3.2




connexion==2.14.2




crcmod==1.7




cron-descriptor==1.4.5




croniter==6.0.0




cryptography==43.0.3




daff==1.3.46




db-dtypes==1.3.1




dbt-adapters==1.7.0




dbt-bigquery==1.9.1




dbt-common==1.10.0




dbt-core==1.8.8




dbt-extractor==0.5.1




dbt-semantic-interfaces==0.5.1




decorator==5.1.1




deepdiff==7.0.1




Deprecated==1.2.15




diff_cover==9.2.1




dill==0.3.1.1




distlib==0.3.9




dnspython==2.7.0




docopt==0.6.2




docstring_parser==0.16




durationpy==0.9




email_validator==2.2.0




fastavro==1.10.0




fasteners==0.19




filelock==3.15.4




firebase-admin==6.6.0




Flask==2.2.5




Flask-AppBuilder==4.5.0




Flask-Babel==2.0.0




Flask-Bcrypt==1.0.1




Flask-Caching==2.3.0




Flask-JWT-Extended==4.7.1




Flask-Limiter==3.10.0




Flask-Login==0.6.3




Flask-Session==0.5.0




Flask-SQLAlchemy==2.5.1




Flask-WTF==1.2.2




flatbuffers==24.12.23




flower==2.0.1




frozenlist==1.5.0




fsspec==2024.12.0




gast==0.6.0




gcloud-aio-auth==5.3.2




gcloud-aio-bigquery==7.1.0




gcloud-aio-storage==9.3.0




gcsfs==2024.12.0




google-ads==25.1.0




google-analytics-admin==0.23.3




google-api-core==2.24.0




google-api-python-client==2.158.0




google-apitools==0.5.32




google-auth==2.37.0




google-auth-httplib2==0.2.0




google-auth-oauthlib==1.2.1




google-cloud-access-context-manager==0.2.1




google-cloud-aiplatform==1.76.0




google-cloud-appengine-logging==1.5.0




google-cloud-asset==3.28.0




google-cloud-audit-log==0.3.0




google-cloud-automl==2.15.0




google-cloud-batch==0.17.33




google-cloud-bigquery==3.27.0




google-cloud-bigquery-datatransfer==3.18.0




google-cloud-bigtable==2.28.0




google-cloud-build==3.28.0




google-cloud-common==1.4.0




google-cloud-compute==1.23.0




google-cloud-container==2.55.0




google-cloud-core==2.4.1




google-cloud-datacatalog==3.24.1




google-cloud-datacatalog-lineage==0.3.11




google-cloud-datacatalog-lineage-producer-client==0.2.2




google-cloud-dataflow-client==0.8.15




google-cloud-dataform==0.5.14




google-cloud-dataplex==2.6.0




google-cloud-dataproc==5.16.0




google-cloud-dataproc-metastore==1.17.0




google-cloud-datastore==2.20.2




google-cloud-dlp==3.26.0




google-cloud-documentai==3.1.0




google-cloud-filestore==1.11.0




google-cloud-firestore==2.19.0




google-cloud-kms==3.2.1




google-cloud-language==2.16.0




google-cloud-logging==3.11.3




google-cloud-memcache==1.11.0




google-cloud-monitoring==2.25.0




google-cloud-orchestration-airflow==1.16.0




google-cloud-org-policy==1.12.0




google-cloud-os-config==1.19.0




google-cloud-os-login==2.16.0




google-cloud-pubsub==2.27.2




google-cloud-pubsublite==0.6.1




google-cloud-redis==2.17.0




google-cloud-resource-manager==1.14.0




google-cloud-run==0.10.14




google-cloud-secret-manager==2.22.0




google-cloud-spanner==3.51.0




google-cloud-speech==2.30.0




google-cloud-storage==2.19.0




google-cloud-storage-transfer==1.15.0




google-cloud-tasks==2.18.0




google-cloud-texttospeech==2.23.0




google-cloud-translate==3.19.0




google-cloud-videointelligence==2.15.0




google-cloud-vision==3.9.0




google-cloud-workflows==1.16.0




google-crc32c==1.6.0




google-pasta==0.2.0




google-re2==1.1.20240702




google-resumable-media==2.7.2




googleapis-common-protos==1.66.0




greenlet==3.1.1




grpc-google-iam-v1==0.14.0




grpc-interceptor==0.15.4




grpcio==1.65.5




grpcio-gcp==0.2.2




grpcio-status==1.62.3




gunicorn==23.0.0




h11==0.14.0




h5py==3.12.1




hdfs==2.7.3




httpcore==1.0.7




httplib2==0.22.0




httpx==0.28.1




humanize==4.11.0




hvac==2.3.0




idna==3.10




immutabledict==4.2.1




importlib-metadata==6.11.0




inflection==0.5.1




iniconfig==2.0.0




isodate==0.6.1




itsdangerous==2.2.0




jaraco.classes==3.4.0




jaraco.context==6.0.1




jaraco.functools==4.1.0




jeepney==0.8.0




Jinja2==3.1.5




jmespath==1.0.1




json-merge-patch==0.2




jsonpickle==3.4.2




jsonschema==4.23.0




jsonschema-specifications==2024.10.1




keras==3.8.0




keyring==25.5.0




keyrings.google-artifactregistry-auth==1.1.2




kombu==5.4.2




kubernetes==31.0.0




kubernetes_asyncio==30.3.1




lazy-object-proxy==1.10.0




leather==0.4.0




libclang==18.1.1




limits==4.0.0




linkify-it-py==2.0.3




lockfile==0.12.2




Logbook==1.5.3




looker-sdk==24.20.0




Mako==1.3.8




Markdown==3.7




markdown-it-py==3.0.0




MarkupSafe==3.0.2




marshmallow==3.25.1




marshmallow-oneofschema==3.1.1




marshmallow-sqlalchemy==0.28.2




mashumaro==3.15




mdit-py-plugins==0.4.2




mdurl==0.1.2




methodtools==0.4.7




minimal-snowplow-tracker==0.0.2




ml-dtypes==0.4.1




more-itertools==10.5.0




msgpack==1.1.0




multidict==6.1.0




mysql-connector-python==9.1.0




mysqlclient==2.2.7




namex==0.0.8




networkx==3.4.2




numpy==1.26.4




oauth2client==4.1.3




oauthlib==3.2.2




objsize==0.7.0




openlineage-integration-common==1.26.0




openlineage-python==1.26.0




openlineage_sql==1.26.0




opentelemetry-api==1.27.0




opentelemetry-exporter-otlp==1.27.0




opentelemetry-exporter-otlp-proto-common==1.27.0




opentelemetry-exporter-otlp-proto-grpc==1.27.0




opentelemetry-exporter-otlp-proto-http==1.27.0




opentelemetry-proto==1.27.0




opentelemetry-sdk==1.27.0




opentelemetry-semantic-conventions==0.48b0




opt_einsum==3.4.0




optree==0.13.1




ordered-set==4.1.0




orjson==3.10.14




overrides==6.5.0




packaging==24.2




pandas==2.1.4




pandas-gbq==0.26.1




paramiko==3.5.0




parsedatetime==2.6




pathspec==0.12.1




pendulum==3.0.0




pip==23.2.1




pipdeptree==2.23.1




platformdirs==4.3.6




pluggy==1.5.0




prison==0.2.1




prometheus_client==0.21.1




prompt_toolkit==3.0.48




propcache==0.2.1




proto-plus==1.25.0




protobuf==4.25.5




psutil==6.1.1




psycopg2-binary==2.9.10




pyarrow==16.1.0




pyarrow-hotfix==0.6




pyasn1==0.6.1




pyasn1_modules==0.4.0




pycparser==2.22




pydantic==2.10.5




pydantic_core==2.27.2




pydata-google-auth==1.9.0




pydot==1.4.2




Pygments==2.19.1




PyJWT==2.10.1




pymongo==4.10.1




PyMySQL==1.1.1




PyNaCl==1.5.0




pyOpenSSL==25.0.0




pyparsing==3.2.1




pytest==7.4.4




python-daemon==3.1.2




python-dateutil==2.9.0.post0




python-http-client==3.3.7




python-nvd3==0.16.0




python-slugify==8.0.4




pytimeparse==1.1.8




pytz==2024.2




PyYAML==6.0.2




redis==5.2.1




referencing==0.35.1




regex==2024.11.6




requests==2.32.3




requests-oauthlib==2.0.0




requests-toolbelt==1.0.0




rfc3339-validator==0.1.4




rich==13.9.4




rich-argparse==1.6.0




rpds-py==0.22.3




rsa==4.9




SecretStorage==3.3.3




sendgrid==6.11.0




setproctitle==1.3.4




setuptools==75.8.0




shapely==2.0.6




six==1.17.0




sniffio==1.3.1




sortedcontainers==2.4.0




SQLAlchemy==1.4.54




sqlalchemy-bigquery==1.12.0




SQLAlchemy-JSONField==1.0.2




sqlalchemy-spanner==1.8.0




SQLAlchemy-Utils==0.41.2




sqlfluff==2.3.3




sqllineage==1.4.8




sqlparse==0.5.3




sshtunnel==0.4.0




starkbank-ecdsa==2.2.0




statsd==4.0.1




tabulate==0.9.0




tblib==3.0.0




tenacity==9.0.0




tensorboard==2.18.0




tensorboard-data-server==0.7.2




tensorflow==2.18.0




tensorflow-io-gcs-filesystem==0.37.1




termcolor==2.5.0




text-unidecode==1.3




time-machine==2.16.0




tornado==6.4.2




tqdm==4.67.1




typing_extensions==4.12.2




tzdata==2024.2




uc-micro-py==1.0.3




unicodecsv==0.14.1




universal_pathlib==0.2.6




uritemplate==4.1.1




urllib3==2.2.3




vine==5.1.0




virtualenv==20.28.1




wcwidth==0.2.13




websocket-client==1.8.0




websockets==14.1




Werkzeug==2.2.3




wheel==0.45.1




wirerope==0.4.8




wrapt==1.17.1




WTForms==3.1.2




yarl==1.18.3




zipp==3.21.0




zstandard==0.23.0










| 
January 28, 2025 | 
[January 28, 2026](#version-support-dates) | 
| 
|

| 
composer-3-airflow-2.10.2-build.5 | 
3.11.8 | 





Packages







absl-py==2.1.0




agate==1.9.1




aiodebug==2.3.0




aiofiles==23.2.1




aiohappyeyeballs==2.4.4




aiohttp==3.10.11




aiosignal==1.3.2




alembic==1.14.0




amqp==5.3.1




annotated-types==0.7.0




anyio==4.7.0




apache-airflow==2.10.2+composer




apache-airflow-providers-apache-beam==5.9.1




apache-airflow-providers-celery==3.8.5




apache-airflow-providers-cncf-kubernetes==10.0.1




apache-airflow-providers-common-compat==1.2.2




apache-airflow-providers-common-io==1.4.2




apache-airflow-providers-common-sql==1.20.0




apache-airflow-providers-dbt-cloud==3.11.2




apache-airflow-providers-fab==1.3.0




apache-airflow-providers-ftp==3.11.1




apache-airflow-providers-google==10.26.0




apache-airflow-providers-hashicorp==3.8.0




apache-airflow-providers-http==4.13.3




apache-airflow-providers-imap==3.7.0




apache-airflow-providers-mysql==5.7.4




apache-airflow-providers-postgres==5.14.0




apache-airflow-providers-sendgrid==3.6.0




apache-airflow-providers-smtp==1.8.1




apache-airflow-providers-sqlite==3.9.1




apache-airflow-providers-ssh==3.14.0




apache-airflow-providers-standard==0.0.2




apache-beam==2.61.0




apispec==6.8.0




appdirs==1.4.4




argcomplete==3.5.2




asgiref==3.8.1




astunparse==1.6.3




attrs==24.3.0




babel==2.16.0




backoff==2.2.1




backports.tarfile==1.2.0




bcrypt==4.2.1




billiard==4.2.1




blinker==1.9.0




CacheControl==0.14.1




cachelib==0.9.0




cachetools==5.5.0




cattrs==24.1.2




celery==5.4.0




certifi==2024.12.14




cffi==1.17.1




chardet==5.2.0




charset-normalizer==3.4.1




click==8.1.8




click-didyoumean==0.3.1




click-plugins==1.1.1




click-repl==0.3.0




clickclick==20.10.2




cloudpickle==2.2.1




colorama==0.4.6




colorlog==6.9.0




ConfigUpdater==3.2




connexion==2.14.2




crcmod==1.7




cron-descriptor==1.4.5




croniter==6.0.0




cryptography==44.0.0




daff==1.3.46




db-dtypes==1.3.1




dbt-adapters==1.7.0




dbt-bigquery==1.9.0




dbt-common==1.10.0




dbt-core==1.8.8




dbt-extractor==0.5.1




dbt-semantic-interfaces==0.5.1




decorator==5.1.1




deepdiff==7.0.1




Deprecated==1.2.15




diff_cover==9.2.1




dill==0.3.1.1




distlib==0.3.9




dnspython==2.7.0




docopt==0.6.2




docstring_parser==0.16




durationpy==0.9




email_validator==2.2.0




fastavro==1.10.0




fasteners==0.19




filelock==3.16.1




firebase-admin==6.6.0




Flask==2.2.5




Flask-AppBuilder==4.5.0




Flask-Babel==2.0.0




Flask-Bcrypt==1.0.1




Flask-Caching==2.3.0




Flask-JWT-Extended==4.7.1




Flask-Limiter==3.9.2




Flask-Login==0.6.3




Flask-Session==0.5.0




Flask-SQLAlchemy==2.5.1




Flask-WTF==1.2.2




flatbuffers==24.12.23




flower==2.0.1




frozenlist==1.5.0




fsspec==2024.12.0




gast==0.6.0




gcloud-aio-auth==5.3.2




gcloud-aio-bigquery==7.1.0




gcloud-aio-storage==9.3.0




gcsfs==2024.12.0




google-ads==25.1.0




google-analytics-admin==0.23.3




google-api-core==2.24.0




google-api-python-client==2.156.0




google-apitools==0.5.32




google-auth==2.37.0




google-auth-httplib2==0.2.0




google-auth-oauthlib==1.2.1




google-cloud-access-context-manager==0.2.1




google-cloud-aiplatform==1.75.0




google-cloud-appengine-logging==1.5.0




google-cloud-asset==3.28.0




google-cloud-audit-log==0.3.0




google-cloud-automl==2.15.0




google-cloud-batch==0.17.32




google-cloud-bigquery==3.27.0




google-cloud-bigquery-datatransfer==3.18.0




google-cloud-bigtable==2.27.0




google-cloud-build==3.28.0




google-cloud-common==1.4.0




google-cloud-compute==1.23.0




google-cloud-container==2.55.0




google-cloud-core==2.4.1




google-cloud-datacatalog==3.24.1




google-cloud-datacatalog-lineage==0.3.11




google-cloud-datacatalog-lineage-producer-client==0.2.2




google-cloud-dataflow-client==0.8.15




google-cloud-dataform==0.5.14




google-cloud-dataplex==2.5.0




google-cloud-dataproc==5.16.0




google-cloud-dataproc-metastore==1.17.0




google-cloud-datastore==2.20.2




google-cloud-dlp==3.26.0




google-cloud-documentai==3.1.0




google-cloud-filestore==1.11.0




google-cloud-firestore==2.19.0




google-cloud-kms==3.2.1




google-cloud-language==2.16.0




google-cloud-logging==3.11.3




google-cloud-memcache==1.11.0




google-cloud-monitoring==2.24.0




google-cloud-orchestration-airflow==1.16.0




google-cloud-org-policy==1.11.1




google-cloud-os-config==1.19.0




google-cloud-os-login==2.16.0




google-cloud-pubsub==2.27.1




google-cloud-pubsublite==0.6.1




google-cloud-redis==2.17.0




google-cloud-resource-manager==1.14.0




google-cloud-run==0.10.14




google-cloud-secret-manager==2.22.0




google-cloud-spanner==3.51.0




google-cloud-speech==2.29.0




google-cloud-storage==2.19.0




google-cloud-storage-transfer==1.15.0




google-cloud-tasks==2.18.0




google-cloud-texttospeech==2.23.0




google-cloud-translate==3.19.0




google-cloud-videointelligence==2.15.0




google-cloud-vision==3.9.0




google-cloud-workflows==1.16.0




google-crc32c==1.6.0




google-pasta==0.2.0




google-re2==1.1.20240702




google-resumable-media==2.7.2




googleapis-common-protos==1.66.0




greenlet==3.1.1




grpc-google-iam-v1==0.13.1




grpc-interceptor==0.15.4




grpcio==1.65.5




grpcio-gcp==0.2.2




grpcio-status==1.62.3




gunicorn==23.0.0




h11==0.14.0




h5py==3.12.1




hdfs==2.7.3




httpcore==1.0.7




httplib2==0.22.0




httpx==0.28.1




humanize==4.11.0




hvac==2.3.0




idna==3.10




immutabledict==4.2.1




importlib-metadata==6.11.0




inflection==0.5.1




iniconfig==2.0.0




isodate==0.6.1




itsdangerous==2.2.0




jaraco.classes==3.4.0




jaraco.context==6.0.1




jaraco.functools==4.1.0




jeepney==0.8.0




Jinja2==3.1.5




jmespath==1.0.1




json-merge-patch==0.2




jsonpickle==3.4.2




jsonschema==4.23.0




jsonschema-specifications==2024.10.1




keras==3.7.0




keyring==25.6.0




keyrings.google-artifactregistry-auth==1.1.2




kombu==5.4.2




kubernetes==31.0.0




kubernetes_asyncio==30.3.1




lazy-object-proxy==1.10.0




leather==0.4.0




libclang==18.1.1




limits==3.14.1




linkify-it-py==2.0.3




lockfile==0.12.2




Logbook==1.5.3




looker-sdk==24.20.0




Mako==1.3.8




Markdown==3.7




markdown-it-py==3.0.0




MarkupSafe==3.0.2




marshmallow==3.23.2




marshmallow-oneofschema==3.1.1




marshmallow-sqlalchemy==0.28.2




mashumaro==3.15




mdit-py-plugins==0.4.2




mdurl==0.1.2




methodtools==0.4.7




minimal-snowplow-tracker==0.0.2




ml-dtypes==0.4.1




more-itertools==10.5.0




msgpack==1.1.0




multidict==6.1.0




mysql-connector-python==9.1.0




mysqlclient==2.2.6




namex==0.0.8




networkx==3.4.2




numpy==1.26.4




oauth2client==4.1.3




oauthlib==3.2.2




objsize==0.7.0




opentelemetry-api==1.27.0




opentelemetry-exporter-otlp==1.27.0




opentelemetry-exporter-otlp-proto-common==1.27.0




opentelemetry-exporter-otlp-proto-grpc==1.27.0




opentelemetry-exporter-otlp-proto-http==1.27.0




opentelemetry-proto==1.27.0




opentelemetry-sdk==1.27.0




opentelemetry-semantic-conventions==0.48b0




opt_einsum==3.4.0




optree==0.13.1




ordered-set==4.1.0




orjson==3.10.12




overrides==6.5.0




packaging==24.2




pandas==2.1.4




pandas-gbq==0.26.0




paramiko==3.5.0




parsedatetime==2.6




pathspec==0.12.1




pendulum==3.0.0




pip==23.2.1




pipdeptree==2.23.1




platformdirs==4.3.6




pluggy==1.5.0




prison==0.2.1




prometheus_client==0.21.1




prompt_toolkit==3.0.48




propcache==0.2.1




proto-plus==1.25.0




protobuf==4.25.5




psutil==6.1.1




psycopg2-binary==2.9.10




pyarrow==16.1.0




pyarrow-hotfix==0.6




pyasn1==0.6.1




pyasn1_modules==0.4.0




pycparser==2.22




pydantic==2.10.4




pydantic_core==2.27.2




pydata-google-auth==1.9.0




pydot==1.4.2




Pygments==2.18.0




PyJWT==2.10.1




pymongo==4.10.1




PyNaCl==1.5.0




pyOpenSSL==24.3.0




pyparsing==3.2.0




pytest==8.3.4




python-daemon==3.1.2




python-dateutil==2.9.0.post0




python-http-client==3.3.7




python-nvd3==0.16.0




python-slugify==8.0.4




pytimeparse==1.1.8




pytz==2024.2




PyYAML==6.0.2




redis==5.2.1




referencing==0.35.1




regex==2024.11.6




requests==2.32.3




requests-oauthlib==2.0.0




requests-toolbelt==1.0.0




rfc3339-validator==0.1.4




rich==13.9.4




rich-argparse==1.6.0




rpds-py==0.22.3




rsa==4.9




SecretStorage==3.3.3




sendgrid==6.11.0




setproctitle==1.3.4




setuptools==75.6.0




shapely==2.0.6




six==1.17.0




sniffio==1.3.1




sortedcontainers==2.4.0




SQLAlchemy==1.4.54




sqlalchemy-bigquery==1.12.0




SQLAlchemy-JSONField==1.0.2




sqlalchemy-spanner==1.8.0




SQLAlchemy-Utils==0.41.2




sqlfluff==2.3.3




sqllineage==1.4.8




sqlparse==0.5.3




sshtunnel==0.4.0




starkbank-ecdsa==2.2.0




statsd==4.0.1




tabulate==0.9.0




tblib==3.0.0




tenacity==9.0.0




tensorboard==2.18.0




tensorboard-data-server==0.7.2




tensorflow==2.18.0




tensorflow-io-gcs-filesystem==0.37.1




termcolor==2.5.0




text-unidecode==1.3




time-machine==2.16.0




tornado==6.4.2




tqdm==4.67.1




typing_extensions==4.12.2




tzdata==2024.2




uc-micro-py==1.0.3




unicodecsv==0.14.1




universal_pathlib==0.2.6




uritemplate==4.1.1




urllib3==2.3.0




vine==5.1.0




virtualenv==20.28.0




wcwidth==0.2.13




websocket-client==1.8.0




websockets==14.1




Werkzeug==2.2.3




wheel==0.45.1




wirerope==0.4.8




wrapt==1.17.0




WTForms==3.1.2




yarl==1.18.3




zipp==3.21.0




zstandard==0.23.0










| 
January 10, 2025 | 
April 17, 2026 | 
| 
|

| 
composer-3-airflow-2.9.3-build.12 | 
3.11.8 | 





Packages







absl-py==2.1.0




agate==1.9.1




aiodebug==2.3.0




aiofiles==23.2.1




aiohappyeyeballs==2.4.4




aiohttp==3.10.11




aiosignal==1.3.2




alembic==1.14.0




amqp==5.3.1




annotated-types==0.7.0




anyio==4.7.0




apache-airflow==2.9.3+composer




apache-airflow-providers-apache-beam==5.9.1




apache-airflow-providers-celery==3.8.5




apache-airflow-providers-cncf-kubernetes==10.0.1




apache-airflow-providers-common-compat==1.2.2




apache-airflow-providers-common-io==1.4.2




apache-airflow-providers-common-sql==1.20.0




apache-airflow-providers-dbt-cloud==3.11.2




apache-airflow-providers-fab==1.2.2




apache-airflow-providers-ftp==3.11.1




apache-airflow-providers-google==10.26.0




apache-airflow-providers-hashicorp==3.8.0




apache-airflow-providers-http==4.13.3




apache-airflow-providers-imap==3.7.0




apache-airflow-providers-mysql==5.7.4




apache-airflow-providers-postgres==5.14.0




apache-airflow-providers-sendgrid==3.6.0




apache-airflow-providers-smtp==1.8.1




apache-airflow-providers-sqlite==3.9.1




apache-airflow-providers-ssh==3.14.0




apache-airflow-providers-standard==0.0.2




apache-beam==2.61.0




apispec==6.8.0




appdirs==1.4.4




argcomplete==3.5.2




asgiref==3.8.1




astunparse==1.6.3




attrs==24.3.0




babel==2.16.0




backoff==2.2.1




backports.tarfile==1.2.0




bcrypt==4.2.1




billiard==4.2.1




blinker==1.9.0




CacheControl==0.14.1




cachelib==0.9.0




cachetools==5.5.0




cattrs==24.1.2




celery==5.4.0




certifi==2024.12.14




cffi==1.17.1




chardet==5.2.0




charset-normalizer==3.4.1




click==8.1.8




click-didyoumean==0.3.1




click-plugins==1.1.1




click-repl==0.3.0




clickclick==20.10.2




cloudpickle==2.2.1




colorama==0.4.6




colorlog==4.8.0




ConfigUpdater==3.2




connexion==2.14.2




crcmod==1.7




cron-descriptor==1.4.5




croniter==6.0.0




cryptography==44.0.0




daff==1.3.46




db-dtypes==1.3.1




dbt-adapters==1.7.0




dbt-bigquery==1.9.0




dbt-common==1.10.0




dbt-core==1.8.8




dbt-extractor==0.5.1




dbt-semantic-interfaces==0.5.1




decorator==5.1.1




deepdiff==7.0.1




Deprecated==1.2.15




diff_cover==9.2.1




dill==0.3.1.1




distlib==0.3.9




dnspython==2.7.0




docopt==0.6.2




docstring_parser==0.16




durationpy==0.9




email_validator==2.2.0




fastavro==1.10.0




fasteners==0.19




filelock==3.16.1




firebase-admin==6.6.0




Flask==2.2.5




Flask-AppBuilder==4.5.0




Flask-Babel==2.0.0




Flask-Bcrypt==1.0.1




Flask-Caching==2.3.0




Flask-JWT-Extended==4.7.1




Flask-Limiter==3.9.2




Flask-Login==0.6.3




Flask-Session==0.5.0




Flask-SQLAlchemy==2.5.1




Flask-WTF==1.2.2




flatbuffers==24.12.23




flower==2.0.1




frozenlist==1.5.0




fsspec==2024.12.0




gast==0.6.0




gcloud-aio-auth==5.3.2




gcloud-aio-bigquery==7.1.0




gcloud-aio-storage==9.3.0




gcsfs==2024.12.0




google-ads==25.1.0




google-analytics-admin==0.23.3




google-api-core==2.24.0




google-api-python-client==2.156.0




google-apitools==0.5.32




google-auth==2.37.0




google-auth-httplib2==0.2.0




google-auth-oauthlib==1.2.1




google-cloud-access-context-manager==0.2.1




google-cloud-aiplatform==1.75.0




google-cloud-appengine-logging==1.5.0




google-cloud-asset==3.28.0




google-cloud-audit-log==0.3.0




google-cloud-automl==2.15.0




google-cloud-batch==0.17.32




google-cloud-bigquery==3.27.0




google-cloud-bigquery-datatransfer==3.18.0




google-cloud-bigtable==2.27.0




google-cloud-build==3.28.0




google-cloud-common==1.4.0




google-cloud-compute==1.23.0




google-cloud-container==2.55.0




google-cloud-core==2.4.1




google-cloud-datacatalog==3.24.1




google-cloud-datacatalog-lineage==0.3.11




google-cloud-datacatalog-lineage-producer-client==0.2.2




google-cloud-dataflow-client==0.8.15




google-cloud-dataform==0.5.14




google-cloud-dataplex==2.5.0




google-cloud-dataproc==5.16.0




google-cloud-dataproc-metastore==1.17.0




google-cloud-datastore==2.20.2




google-cloud-dlp==3.26.0




google-cloud-documentai==3.1.0




google-cloud-filestore==1.11.0




google-cloud-firestore==2.19.0




google-cloud-kms==3.2.1




google-cloud-language==2.16.0




google-cloud-logging==3.11.3




google-cloud-memcache==1.11.0




google-cloud-monitoring==2.24.0




google-cloud-orchestration-airflow==1.16.0




google-cloud-org-policy==1.11.1




google-cloud-os-config==1.19.0




google-cloud-os-login==2.16.0




google-cloud-pubsub==2.27.1




google-cloud-pubsublite==0.6.1




google-cloud-redis==2.17.0




google-cloud-resource-manager==1.14.0




google-cloud-run==0.10.14




google-cloud-secret-manager==2.22.0




google-cloud-spanner==3.51.0




google-cloud-speech==2.29.0




google-cloud-storage==2.19.0




google-cloud-storage-transfer==1.15.0




google-cloud-tasks==2.18.0




google-cloud-texttospeech==2.23.0




google-cloud-translate==3.19.0




google-cloud-videointelligence==2.15.0




google-cloud-vision==3.9.0




google-cloud-workflows==1.16.0




google-crc32c==1.6.0




google-pasta==0.2.0




google-re2==1.1.20240702




google-resumable-media==2.7.2




googleapis-common-protos==1.66.0




greenlet==3.1.1




grpc-google-iam-v1==0.13.1




grpc-interceptor==0.15.4




grpcio==1.65.5




grpcio-gcp==0.2.2




grpcio-status==1.62.3




gunicorn==23.0.0




h11==0.14.0




h5py==3.12.1




hdfs==2.7.3




httpcore==1.0.7




httplib2==0.22.0




httpx==0.28.1




humanize==4.11.0




hvac==2.3.0




idna==3.10




immutabledict==4.2.1




importlib-metadata==6.11.0




inflection==0.5.1




iniconfig==2.0.0




isodate==0.6.1




itsdangerous==2.2.0




jaraco.classes==3.4.0




jaraco.context==6.0.1




jaraco.functools==4.1.0




jeepney==0.8.0




Jinja2==3.1.5




jmespath==1.0.1




json-merge-patch==0.2




jsonpickle==3.4.2




jsonschema==4.23.0




jsonschema-specifications==2024.10.1




keras==3.7.0




keyring==25.6.0




keyrings.google-artifactregistry-auth==1.1.2




kombu==5.4.2




kubernetes==31.0.0




kubernetes_asyncio==30.3.1




lazy-object-proxy==1.10.0




leather==0.4.0




libclang==18.1.1




limits==3.14.1




linkify-it-py==2.0.3




lockfile==0.12.2




Logbook==1.5.3




looker-sdk==24.20.0




Mako==1.3.8




Markdown==3.7




markdown-it-py==3.0.0




MarkupSafe==3.0.2




marshmallow==3.23.2




marshmallow-oneofschema==3.1.1




marshmallow-sqlalchemy==0.28.2




mashumaro==3.15




mdit-py-plugins==0.4.2




mdurl==0.1.2




methodtools==0.4.7




minimal-snowplow-tracker==0.0.2




ml-dtypes==0.4.1




more-itertools==10.5.0




msgpack==1.1.0




multidict==6.1.0




mysql-connector-python==9.1.0




mysqlclient==2.2.6




namex==0.0.8




networkx==3.4.2




numpy==1.26.4




oauth2client==4.1.3




oauthlib==3.2.2




objsize==0.7.0




opentelemetry-api==1.27.0




opentelemetry-exporter-otlp==1.27.0




opentelemetry-exporter-otlp-proto-common==1.27.0




opentelemetry-exporter-otlp-proto-grpc==1.27.0




opentelemetry-exporter-otlp-proto-http==1.27.0




opentelemetry-proto==1.27.0




opentelemetry-sdk==1.27.0




opentelemetry-semantic-conventions==0.48b0




opt_einsum==3.4.0




optree==0.13.1




ordered-set==4.1.0




orjson==3.10.12




overrides==6.5.0




packaging==24.2




pandas==2.1.4




pandas-gbq==0.26.0




paramiko==3.5.0




parsedatetime==2.6




pathspec==0.12.1




pendulum==3.0.0




pip==23.2.1




pipdeptree==2.23.1




platformdirs==4.3.6




pluggy==1.5.0




prison==0.2.1




prometheus_client==0.21.1




prompt_toolkit==3.0.48




propcache==0.2.1




proto-plus==1.25.0




protobuf==4.25.5




psutil==6.1.1




psycopg2-binary==2.9.10




pyarrow==16.1.0




pyarrow-hotfix==0.6




pyasn1==0.6.1




pyasn1_modules==0.4.0




pycparser==2.22




pydantic==2.10.4




pydantic_core==2.27.2




pydata-google-auth==1.9.0




pydot==1.4.2




Pygments==2.18.0




PyJWT==2.10.1




pymongo==4.10.1




PyNaCl==1.5.0




pyOpenSSL==24.3.0




pyparsing==3.2.0




pytest==7.4.4




python-daemon==3.1.2




python-dateutil==2.9.0.post0




python-http-client==3.3.7




python-nvd3==0.16.0




python-slugify==8.0.4




pytimeparse==1.1.8




pytz==2024.2




PyYAML==6.0.2




redis==5.2.1




referencing==0.35.1




regex==2024.11.6




requests==2.32.3




requests-oauthlib==2.0.0




requests-toolbelt==1.0.0




rfc3339-validator==0.1.4




rich==13.9.4




rich-argparse==1.6.0




rpds-py==0.22.3




rsa==4.9




SecretStorage==3.3.3




sendgrid==6.11.0




setproctitle==1.3.4




setuptools==75.6.0




shapely==2.0.6




six==1.17.0




sniffio==1.3.1




sortedcontainers==2.4.0




SQLAlchemy==1.4.54




sqlalchemy-bigquery==1.12.0




SQLAlchemy-JSONField==1.0.2




sqlalchemy-spanner==1.8.0




SQLAlchemy-Utils==0.41.2




sqlfluff==2.3.3




sqllineage==1.4.8




sqlparse==0.5.3




sshtunnel==0.4.0




starkbank-ecdsa==2.2.0




statsd==4.0.1




tabulate==0.9.0




tblib==3.0.0




tenacity==9.0.0




tensorboard==2.18.0




tensorboard-data-server==0.7.2




tensorflow==2.18.0




tensorflow-io-gcs-filesystem==0.37.1




termcolor==2.5.0




text-unidecode==1.3




time-machine==2.16.0




tornado==6.4.2




tqdm==4.67.1




typing_extensions==4.12.2




tzdata==2024.2




uc-micro-py==1.0.3




unicodecsv==0.14.1




universal_pathlib==0.2.6




uritemplate==4.1.1




urllib3==2.3.0




vine==5.1.0




virtualenv==20.28.0




wcwidth==0.2.13




websocket-client==1.8.0




websockets==14.1




Werkzeug==2.2.3




wheel==0.45.1




wirerope==0.4.8




wrapt==1.17.0




WTForms==3.1.2




yarl==1.18.3




zipp==3.21.0




zstandard==0.23.0










| 
January 10, 2025 | 
[January 10, 2026](#version-support-dates) | 
| 
|

| 
composer-3-airflow-2.10.2-build.4 | 
3.11.8 | 


| 
December 11, 2024 | 
April 17, 2026 | 
| 
|

| 
composer-3-airflow-2.9.3-build.11 | 
3.11.8 | 


| 
December 11, 2024 | 
[December 11, 2025](#version-support-dates) | 
| 
|

| 
composer-3-airflow-2.10.2-build.3 | 
3.11.8 | 


| 
December 05, 2024 | 
April 17, 2026 | 
| 
|

| 
composer-3-airflow-2.9.3-build.10 | 
3.11.8 | 


| 
December 05, 2024 | 
[December 05, 2025](#version-support-dates) | 
| 
|

| 
composer-3-airflow-2.10.2-build.0 | 
3.11.8 | 


| 
November 13, 2024 | 
April 17, 2026 | 
| 
|

| 
composer-3-airflow-2.9.3-build.7 | 
3.11.8 | 


| 
November 13, 2024 | 
November 13, 2025 | 
| 
|

| 
composer-3-airflow-2.7.3-build.23 | 
3.11.8 | 


| 
November 13, 2024 | 
[November 13, 2025](#version-support-dates) | 
| 
|

| 
composer-3-airflow-2.9.3-build.6 | 
3.11.8 | 


| 
November 06, 2024 | 
November 13, 2025 | 
| 
|

| 
composer-3-airflow-2.7.3-build.22 | 
3.11.8 | 


| 
November 06, 2024 | 
[November 06, 2025](#version-support-dates) | 
| 
|

| 
composer-3-airflow-2.9.3-build.5 | 
3.11.8 | 


| 
October 30, 2024 | 
November 13, 2025 | 
| 
|

| 
composer-3-airflow-2.7.3-build.21 | 
3.11.8 | 


| 
October 30, 2024 | 
[October 30, 2025](#version-support-dates) | 
| 
|

| 
composer-3-airflow-2.9.3-build.4 | 
3.11.8 | 


| 
October 22, 2024 | 
November 13, 2025 | 
| 
|

| 
composer-3-airflow-2.7.3-build.20 | 
3.11.8 | 


| 
October 22, 2024 | 
[October 22, 2025](#version-support-dates) | 
| 
|

| 
composer-3-airflow-2.9.3-build.3 | 
3.11.8 | 


| 
October 16, 2024 | 
November 13, 2025 | 
| 
|

| 
composer-3-airflow-2.7.3-build.19 | 
3.11.8 | 


| 
October 16, 2024 | 
[October 16, 2025](#version-support-dates) | 
| 
|

| 
composer-3-airflow-2.9.3-build.2 | 
3.11.8 | 


| 
October 08, 2024 | 
November 13, 2025 | 
| 
|

| 
composer-3-airflow-2.9.1-build.9 | 
3.11.8 | 


| 
October 08, 2024 | 
[October 08, 2025](#version-support-dates) | 
| 
|

| 
composer-3-airflow-2.7.3-build.18 | 
3.11.8 | 


| 
October 08, 2024 | 
[October 08, 2025](#version-support-dates) | 
| 
|

| 
composer-3-airflow-2.9.3-build.1 | 
3.11.8 | 


| 
October 01, 2024 | 
November 13, 2025 | 
| 
|

| 
composer-3-airflow-2.9.1-build.8 | 
3.11.8 | 


| 
October 01, 2024 | 
[October 01, 2025](#version-support-dates) | 
| 
|

| 
composer-3-airflow-2.7.3-build.17 | 
3.11.8 | 


| 
October 01, 2024 | 
[October 01, 2025](#version-support-dates) | 
| 
|

| 
composer-3-airflow-2.9.3-build.0 | 
3.11.8 | 


| 
September 18, 2024 | 
November 13, 2025 | 
| 
|

| 
composer-3-airflow-2.9.1-build.7 | 
3.11.8 | 


| 
September 18, 2024 | 
September 18, 2025 | 
| 
|

| 
composer-3-airflow-2.7.3-build.16 | 
3.11.8 | 


| 
September 18, 2024 | 
[September 18, 2025](#version-support-dates) | 
| 
|

| 
composer-3-airflow-2.9.1-build.6 | 
3.11.8 | 


| 
September 02, 2024 | 
September 18, 2025 | 
| 
|

| 
composer-3-airflow-2.7.3-build.15 | 
3.11.8 | 


| 
September 02, 2024 | 
[September 02, 2025](#version-support-dates) | 
| 
|

| 
composer-3-airflow-2.9.1-build.5 | 
3.11.8 | 


| 
August 22, 2024 | 
September 18, 2025 | 
| 
|

| 
composer-3-airflow-2.7.3-build.14 | 
3.11.8 | 


| 
August 22, 2024 | 
[August 22, 2025](#version-support-dates) | 
| 
|

| 
composer-3-airflow-2.9.1-build.4 | 
3.11.8 | 


| 
August 13, 2024 | 
September 18, 2025 | 
| 
|

| 
composer-3-airflow-2.9.1-build.3 | 
3.11.8 | 


| 
August 08, 2024 | 
September 18, 2025 | 
| 
|

| 
composer-3-airflow-2.7.3-build.12 | 
3.11.8 | 


| 
August 08, 2024 | 
[August 08, 2025](#version-support-dates) | 
| 
|

| 
composer-3-airflow-2.9.1-build.2 | 
3.11.8 | 


| 
August 01, 2024 | 
September 18, 2025 | 
| 
|

| 
composer-3-airflow-2.7.3-build.11 | 
3.11.8 | 


| 
August 01, 2024 | 
[August 01, 2025](#version-support-dates) | 
| 
|

| 
composer-3-airflow-2.9.1-build.1 | 
3.11.8 | 


| 
July 17, 2024 | 
September 18, 2025 | 
| 
|

| 
composer-3-airflow-2.7.3-build.10 | 
3.11.8 | 


| 
July 25, 2024 | 
[July 25, 2025](#version-support-dates) | 
| 
|

| 
composer-3-airflow-2.9.1-build.0 | 
3.11.8 | 


| 
July 17, 2024 | 
September 18, 2025 | 
| 
|

| 
composer-3-airflow-2.7.3-build.9 | 
3.11.8 | 


| 
July 17, 2024 | 
July 17, 2025 | 
| 
|

| 
composer-3-airflow-2.7.3-build.8 | 
3.11.8 | 


| 
July 09, 2024 | 
July 17, 2025 | 
| 
|

| 
composer-3-airflow-2.7.3-build.7 | 
3.11.8 | 


| 
July 02, 2024 | 
July 17, 2025 | 
| 
|

| 
composer-3-airflow-2.7.3-build.6 | 
3.11.8 | 


| 
June 20, 2024 | 
July 17, 2025 | 
| 
|

| 
composer-3-airflow-2.7.3-build.5 | 
3.11.8 | 


| 
June 05, 2024 | 
July 17, 2025 | 
| 
|



### Managed Airflow (Gen 2) images




| 
Version | 
Python versions | 
PyPI packages | 
Release date | 
Support end date | 
End of life date | 
Notes | 
|




| 
composer-2.20.2-airflow-2.11.1 | 
3.12.16 | 
[See packages](/composer/docs/versions-packages#composer-2-20-2-airflow-2-11-1) | 
December 17, 2026 | 
December 17, 2027 | 
No plans | 
Latest version, Default version | 
|

| 
composer-2.20.1-airflow-2.11.1 | 
3.12.16 | 
[See packages](/composer/docs/versions-packages#composer-2-20-1-airflow-2-11-1) | 
December 15, 2026 | 
December 15, 2027 | 
No plans | 
| 
|

| 
composer-2.20.0-airflow-2.11.1 | 
3.12.16 | 
[See packages](/composer/docs/versions-packages#composer-2-20-0-airflow-2-11-1) | 
December 09, 2026 | 
December 09, 2027 | 
No plans | 
Extended upgrade timeline version | 
|

| 
composer-2.19.0-airflow-2.11.1 | 
3.12.16 | 
[See packages](/composer/docs/versions-packages#composer-2-19-0-airflow-2-11-1) | 
December 02, 2026 | 
December 02, 2027 | 
No plans | 
| 
|

| 
composer-2.18.2-airflow-2.11.1 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-18-2-airflow-2-11-1) | 
November 20, 2026 | 
November 20, 2027 | 
No plans | 
Extended upgrade timeline version | 
|

| 
composer-2.18.1-airflow-2.11.1 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-18-1-airflow-2-11-1) | 
November 16, 2026 | 
November 16, 2027 | 
No plans | 
| 
|

| 
composer-2.18.0-airflow-2.11.1 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-18-0-airflow-2-11-1) | 
November 10, 2026 | 
November 10, 2027 | 
No plans | 
| 
|

| 
composer-2.17.17-airflow-2.11.1 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-17-17-airflow-2-11-1) | 
November 06, 2026 | 
November 06, 2027 | 
No plans | 
| 
|

| 
composer-2.17.16-airflow-2.11.1 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-17-16-airflow-2-11-1) | 
October 20, 2026 | 
October 20, 2027 | 
No plans | 
| 
|

| 
composer-2.17.15-airflow-2.11.1 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-17-15-airflow-2-11-1) | 
October 13, 2026 | 
October 13, 2027 | 
No plans | 
| 
|

| 
composer-2.17.14-airflow-2.11.1 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-17-14-airflow-2-11-1) | 
September 25, 2026 | 
September 25, 2027 | 
No plans | 
Extended upgrade timeline version | 
|

| 
composer-2.17.13-airflow-2.11.1 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-17-13-airflow-2-11-1) | 
September 02, 2026 | 
September 02, 2027 | 
No plans | 
| 
|

| 
composer-2.17.13-airflow-2.10.5 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-17-13-airflow-2-10-5) | 
September 02, 2026 | 
September 02, 2027 | 
No plans | 
| 
|

| 
composer-2.17.12-airflow-2.11.1 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-17-12-airflow-2-11-1) | 
August 26, 2026 | 
August 26, 2027 | 
No plans | 
| 
|

| 
composer-2.17.12-airflow-2.10.5 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-17-12-airflow-2-10-5) | 
August 26, 2026 | 
August 26, 2027 | 
No plans | 
| 
|

| 
composer-2.17.11-airflow-2.11.1 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-17-11-airflow-2-11-1) | 
August 20, 2026 | 
August 20, 2027 | 
No plans | 
Extended upgrade timeline version | 
|

| 
composer-2.17.11-airflow-2.10.5 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-17-11-airflow-2-10-5) | 
August 20, 2026 | 
August 20, 2027 | 
No plans | 
Extended upgrade timeline version | 
|

| 
composer-2.17.10-airflow-2.11.1 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-17-10-airflow-2-11-1) | 
August 10, 2026 | 
August 10, 2027 | 
No plans | 
| 
|

| 
composer-2.17.10-airflow-2.10.5 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-17-10-airflow-2-10-5) | 
August 10, 2026 | 
August 10, 2027 | 
No plans | 
| 
|

| 
composer-2.17.9-airflow-2.11.1 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-17-9-airflow-2-11-1) | 
August 05, 2026 | 
August 05, 2027 | 
No plans | 
Extended upgrade timeline version | 
|

| 
composer-2.17.9-airflow-2.10.5 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-17-9-airflow-2-10-5) | 
August 05, 2026 | 
August 05, 2027 | 
No plans | 
Extended upgrade timeline version | 
|

| 
composer-2.17.8-airflow-2.11.1 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-17-8-airflow-2-11-1) | 
July 29, 2026 | 
July 29, 2027 | 
No plans | 
| 
|

| 
composer-2.17.8-airflow-2.10.5 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-17-8-airflow-2-10-5) | 
July 29, 2026 | 
July 29, 2027 | 
No plans | 
| 
|

| 
composer-2.17.7-airflow-2.11.1 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-17-7-airflow-2-11-1) | 
July 16, 2026 | 
July 16, 2027 | 
No plans | 
| 
|

| 
composer-2.17.7-airflow-2.10.5 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-17-7-airflow-2-10-5) | 
July 16, 2026 | 
July 16, 2027 | 
No plans | 
| 
|

| 
composer-2.17.6-airflow-2.11.1 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-17-6-airflow-2-11-1) | 
July 07, 2026 | 
July 07, 2027 | 
No plans | 
| 
|

| 
composer-2.17.6-airflow-2.10.5 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-17-6-airflow-2-10-5) | 
July 07, 2026 | 
July 07, 2027 | 
No plans | 
| 
|

| 
composer-2.17.5-airflow-2.11.1 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-17-5-airflow-2-11-1) | 
June 29, 2026 | 
June 29, 2027 | 
No plans | 
| 
|

| 
composer-2.17.5-airflow-2.10.5 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-17-5-airflow-2-10-5) | 
June 29, 2026 | 
June 29, 2027 | 
No plans | 
| 
|

| 
composer-2.17.4-airflow-2.11.1 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-17-4-airflow-2-11-1) | 
June 26, 2026 | 
June 26, 2027 | 
No plans | 
| 
|

| 
composer-2.17.4-airflow-2.10.5 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-17-4-airflow-2-10-5) | 
June 26, 2026 | 
June 26, 2027 | 
No plans | 
| 
|

| 
composer-2.17.3-airflow-2.11.1 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-17-3-airflow-2-11-1) | 
May 27, 2026 | 
May 27, 2027 | 
No plans | 
| 
|

| 
composer-2.17.3-airflow-2.10.5 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-17-3-airflow-2-10-5) | 
May 27, 2026 | 
May 27, 2027 | 
No plans | 
| 
|

| 
composer-2.17.2-airflow-2.11.1 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-17-2-airflow-2-11-1) | 
May 14, 2026 | 
May 14, 2027 | 
No plans | 
| 
|

| 
composer-2.17.2-airflow-2.10.5 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-17-2-airflow-2-10-5) | 
May 14, 2026 | 
May 14, 2027 | 
No plans | 
| 
|

| 
composer-2.17.1-airflow-2.11.1 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-17-1-airflow-2-11-1) | 
May 11, 2026 | 
May 11, 2027 | 
No plans | 
| 
|

| 
composer-2.17.1-airflow-2.10.5 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-17-1-airflow-2-10-5) | 
May 11, 2026 | 
May 11, 2027 | 
No plans | 
| 
|

| 
composer-2.17.0-airflow-2.11.1 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-17-0-airflow-2-11-1) | 
April 28, 2026 | 
April 28, 2027 | 
No plans | 
Extended upgrade timeline version | 
|

| 
composer-2.17.0-airflow-2.10.5 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-17-0-airflow-2-10-5) | 
April 28, 2026 | 
April 28, 2027 | 
No plans | 
Extended upgrade timeline version | 
|

| 
composer-2.16.11-airflow-2.11.1 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-16-11-airflow-2-11-1) | 
April 10, 2026 | 
April 10, 2027 | 
No plans | 
Extended upgrade timeline version | 
|

| 
composer-2.16.11-airflow-2.10.5 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-16-11-airflow-2-10-5) | 
April 10, 2026 | 
April 10, 2027 | 
No plans | 
Extended upgrade timeline version | 
|

| 
composer-2.16.11-airflow-2.9.3 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-16-11-airflow-2-9-3) | 
April 10, 2026 | 
April 10, 2027 | 
No plans | 
Extended upgrade timeline version | 
|

| 
composer-2.16.10-airflow-2.11.1 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-16-10-airflow-2-11-1) | 
April 01, 2026 | 
April 01, 2027 | 
No plans | 
| 
|

| 
composer-2.16.10-airflow-2.10.5 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-16-10-airflow-2-10-5) | 
April 01, 2026 | 
April 01, 2027 | 
No plans | 
| 
|

| 
composer-2.16.10-airflow-2.9.3 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-16-10-airflow-2-9-3) | 
April 01, 2026 | 
April 01, 2027 | 
No plans | 
| 
|

| 
composer-2.16.9-airflow-2.10.5 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-16-9-airflow-2-10-5) | 
March 27, 2026 | 
March 27, 2027 | 
No plans | 
| 
|

| 
composer-2.16.9-airflow-2.9.3 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-16-9-airflow-2-9-3) | 
March 27, 2026 | 
March 27, 2027 | 
No plans | 
| 
|

| 
composer-2.16.8-airflow-2.10.5 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-16-8-airflow-2-10-5) | 
March 19, 2026 | 
March 19, 2027 | 
No plans | 
| 
|

| 
composer-2.16.8-airflow-2.9.3 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-16-8-airflow-2-9-3) | 
March 19, 2026 | 
March 19, 2027 | 
No plans | 
| 
|

| 
composer-2.16.7-airflow-2.10.5 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-16-7-airflow-2-10-5) | 
March 17, 2026 | 
March 17, 2027 | 
No plans | 
| 
|

| 
composer-2.16.7-airflow-2.9.3 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-16-7-airflow-2-9-3) | 
March 17, 2026 | 
March 17, 2027 | 
No plans | 
| 
|

| 
composer-2.16.6-airflow-2.10.5 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-16-6-airflow-2-10-5) | 
March 03, 2026 | 
March 03, 2027 | 
No plans | 
| 
|

| 
composer-2.16.6-airflow-2.9.3 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-16-6-airflow-2-9-3) | 
March 03, 2026 | 
March 03, 2027 | 
No plans | 
| 
|

| 
composer-2.16.5-airflow-2.10.5 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-16-5-airflow-2-10-5) | 
February 20, 2026 | 
February 20, 2027 | 
No plans | 
Extended upgrade timeline version | 
|

| 
composer-2.16.5-airflow-2.9.3 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-16-5-airflow-2-9-3) | 
February 20, 2026 | 
February 20, 2027 | 
No plans | 
Extended upgrade timeline version | 
|

| 
composer-2.16.4-airflow-2.10.5 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-16-4-airflow-2-10-5) | 
February 16, 2026 | 
February 16, 2027 | 
No plans | 
| 
|

| 
composer-2.16.4-airflow-2.9.3 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-16-4-airflow-2-9-3) | 
February 16, 2026 | 
February 16, 2027 | 
No plans | 
| 
|

| 
composer-2.16.3-airflow-2.10.5 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-16-3-airflow-2-10-5) | 
January 29, 2026 | 
January 29, 2027 | 
No plans | 
| 
|

| 
composer-2.16.3-airflow-2.9.3 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-16-3-airflow-2-9-3) | 
January 29, 2026 | 
January 29, 2027 | 
No plans | 
| 
|

| 
composer-2.16.2-airflow-2.10.5 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-16-2-airflow-2-10-5) | 
January 14, 2026 | 
January 14, 2027 | 
No plans | 
| 
|

| 
composer-2.16.2-airflow-2.9.3 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-16-2-airflow-2-9-3) | 
January 14, 2026 | 
January 14, 2027 | 
No plans | 
| 
|

| 
composer-2.16.1-airflow-2.10.5 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-16-1-airflow-2-10-5) | 
December 12, 2025 | 
December 12, 2026 | 
No plans | 
Extended upgrade timeline version | 
|

| 
composer-2.16.1-airflow-2.9.3 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-16-1-airflow-2-9-3) | 
December 12, 2025 | 
December 12, 2026 | 
No plans | 
Extended upgrade timeline version | 
|

| 
composer-2.16.0-airflow-2.10.5 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-16-0-airflow-2-10-5) | 
December 09, 2025 | 
December 09, 2026 | 
No plans | 
| 
|

| 
composer-2.16.0-airflow-2.9.3 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-16-0-airflow-2-9-3) | 
December 09, 2025 | 
December 09, 2026 | 
No plans | 
| 
|

| 
composer-2.15.3-airflow-2.10.5 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-15-3-airflow-2-10-5) | 
November 05, 2025 | 
November 05, 2026 | 
No plans | 
| 
|

| 
composer-2.15.3-airflow-2.9.3 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-15-3-airflow-2-9-3) | 
November 05, 2025 | 
November 05, 2026 | 
No plans | 
| 
|

| 
composer-2.15.2-airflow-2.10.5 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-15-2-airflow-2-10-5) | 
October 30, 2025 | 
October 30, 2026 | 
No plans | 
Extended upgrade timeline version | 
|

| 
composer-2.15.2-airflow-2.9.3 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-15-2-airflow-2-9-3) | 
October 30, 2025 | 
October 30, 2026 | 
No plans | 
Extended upgrade timeline version | 
|

| 
composer-2.15.1-airflow-2.10.5 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-15-1-airflow-2-10-5) | 
October 27, 2025 | 
October 27, 2026 | 
No plans | 
| 
|

| 
composer-2.15.1-airflow-2.9.3 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-15-1-airflow-2-9-3) | 
October 27, 2025 | 
October 27, 2026 | 
No plans | 
| 
|

| 
composer-2.15.0-airflow-2.10.5 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-15-0-airflow-2-10-5) | 
October 22, 2025 | 
October 22, 2026 | 
No plans | 
| 
|

| 
composer-2.15.0-airflow-2.9.3 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-15-0-airflow-2-9-3) | 
October 22, 2025 | 
October 22, 2026 | 
No plans | 
| 
|

| 
composer-2.14.4-airflow-2.10.5 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-14-4-airflow-2-10-5) | 
October 10, 2025 | 
October 10, 2026 | 
No plans | 
| 
|

| 
composer-2.14.4-airflow-2.9.3 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-14-4-airflow-2-9-3) | 
October 10, 2025 | 
October 10, 2026 | 
No plans | 
| 
|

| 
composer-2.14.3-airflow-2.10.5 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-14-3-airflow-2-10-5) | 
September 30, 2025 | 
September 30, 2026 | 
No plans | 
| 
|

| 
composer-2.14.3-airflow-2.9.3 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-14-3-airflow-2-9-3) | 
September 30, 2025 | 
September 30, 2026 | 
No plans | 
| 
|

| 
composer-2.14.2-airflow-2.10.5 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-14-2-airflow-2-10-5) | 
September 11, 2025 | 
September 11, 2026 | 
No plans | 
Extended upgrade timeline version | 
|

| 
composer-2.14.2-airflow-2.9.3 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-14-2-airflow-2-9-3) | 
September 11, 2025 | 
September 11, 2026 | 
No plans | 
Extended upgrade timeline version | 
|

| 
composer-2.14.1-airflow-2.10.5 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-14-1-airflow-2-10-5) | 
September 03, 2025 | 
September 03, 2026 | 
No plans | 
| 
|

| 
composer-2.14.1-airflow-2.9.3 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-14-1-airflow-2-9-3) | 
September 03, 2025 | 
September 03, 2026 | 
No plans | 
| 
|

| 
composer-2.14.0-airflow-2.10.5 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-14-0-airflow-2-10-5) | 
August 21, 2025 | 
August 21, 2026 | 
No plans | 
| 
|

| 
composer-2.14.0-airflow-2.9.3 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-14-0-airflow-2-9-3) | 
August 21, 2025 | 
August 21, 2026 | 
No plans | 
| 
|

| 
composer-2.13.9-airflow-2.10.5 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-13-9-airflow-2-10-5) | 
August 05, 2025 | 
August 05, 2026 | 
No plans | 
| 
|

| 
composer-2.13.9-airflow-2.9.3 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-13-9-airflow-2-9-3) | 
August 05, 2025 | 
August 05, 2026 | 
No plans | 
| 
|

| 
composer-2.13.8-airflow-2.10.5 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-13-8-airflow-2-10-5) | 
July 23, 2025 | 
July 23, 2026 | 
No plans | 
| 
|

| 
composer-2.13.8-airflow-2.9.3 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-13-8-airflow-2-9-3) | 
July 23, 2025 | 
July 23, 2026 | 
No plans | 
| 
|

| 
composer-2.13.7-airflow-2.10.5 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-13-7-airflow-2-10-5) | 
July 09, 2025 | 
July 09, 2026 | 
No plans | 
| 
|

| 
composer-2.13.7-airflow-2.9.3 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-13-7-airflow-2-9-3) | 
July 09, 2025 | 
July 09, 2026 | 
No plans | 
| 
|

| 
composer-2.13.6-airflow-2.10.5 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-13-6-airflow-2-10-5) | 
July 01, 2025 | 
July 01, 2026 | 
No plans | 
| 
|

| 
composer-2.13.6-airflow-2.9.3 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-13-6-airflow-2-9-3) | 
July 01, 2025 | 
July 01, 2026 | 
No plans | 
| 
|

| 
composer-2.13.5-airflow-2.10.5 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-13-5-airflow-2-10-5) | 
June 23, 2025 | 
June 23, 2026 | 
No plans | 
| 
|

| 
composer-2.13.5-airflow-2.9.3 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-13-5-airflow-2-9-3) | 
June 23, 2025 | 
June 23, 2026 | 
No plans | 
| 
|

| 
composer-2.13.4-airflow-2.10.5 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-13-4-airflow-2-10-5) | 
June 10, 2025 | 
June 10, 2026 | 
No plans | 
| 
|

| 
composer-2.13.4-airflow-2.9.3 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-13-4-airflow-2-9-3) | 
June 10, 2025 | 
June 10, 2026 | 
No plans | 
| 
|

| 
composer-2.13.3-airflow-2.10.5 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-13-3-airflow-2-10-5) | 
June 02, 2025 | 
June 02, 2026 | 
No plans | 
| 
|

| 
composer-2.13.3-airflow-2.9.3 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-13-3-airflow-2-9-3) | 
June 02, 2025 | 
June 02, 2026 | 
No plans | 
| 
|

| 
composer-2.13.2-airflow-2.10.5 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-13-2-airflow-2-10-5) | 
May 26, 2025 | 
May 26, 2026 | 
No plans | 
| 
|

| 
composer-2.13.2-airflow-2.9.3 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-13-2-airflow-2-9-3) | 
May 26, 2025 | 
May 26, 2026 | 
No plans | 
| 
|

| 
composer-2.13.1-airflow-2.10.5 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-13-1-airflow-2-10-5) | 
May 14, 2025 | 
May 14, 2026 | 
No plans | 
Extended upgrade timeline version | 
|

| 
composer-2.13.1-airflow-2.9.3 | 
3.11.8 | 
[See packages](/composer/docs/versions-packages#composer-2-13-1-airflow-2-9-3) | 
May 14, 2025 | 
May 14, 2026 | 
No plans | 
Extended upgrade timeline version | 
|

| 
composer-2.13.0-airflow-2.10.5 | 


3.11.8



| 





Packages







absl-py==2.2.2




agate==1.9.1




aiodebug==2.3.0




aiofiles==24.1.0




aiohappyeyeballs==2.6.1




aiohttp==3.11.18




aiomysql==0.2.0




aiosignal==1.3.2




alembic==1.15.2




amqp==5.3.1




annotated-types==0.7.0




anyio==4.9.0




apache-airflow==2.10.5+composer




apache-airflow-providers-apache-beam==6.0.4




apache-airflow-providers-celery==3.10.0




apache-airflow-providers-cncf-kubernetes==10.1.0




apache-airflow-providers-common-compat==1.6.0




apache-airflow-providers-common-io==1.5.4




apache-airflow-providers-common-sql==1.26.0




apache-airflow-providers-dbt-cloud==4.3.3




apache-airflow-providers-fab==1.5.3




apache-airflow-providers-ftp==3.12.3




apache-airflow-providers-google==15.1.0




apache-airflow-providers-hashicorp==4.1.1




apache-airflow-providers-http==5.2.2




apache-airflow-providers-imap==3.8.3




apache-airflow-providers-mysql==6.2.2




apache-airflow-providers-openlineage==2.2.0




apache-airflow-providers-postgres==6.1.3




apache-airflow-providers-redis==4.0.2




apache-airflow-providers-sendgrid==4.0.1




apache-airflow-providers-smtp==2.0.3




apache-airflow-providers-sqlite==4.0.2




apache-airflow-providers-ssh==4.0.1




apache-airflow-providers-standard==1.0.0




apache-beam==2.64.0




apispec==6.8.1




appdirs==1.4.4




argcomplete==3.6.2




asgiref==3.8.1




astunparse==1.6.3




asyncpg==0.30.0




attrs==25.3.0




babel==2.17.0




backoff==2.2.1




backports.tarfile==1.2.0




bcrypt==4.3.0




billiard==4.2.1




blinker==1.9.0




CacheControl==0.14.2




cachelib==0.13.0




cachetools==5.5.2




cattrs==24.1.3




celery==5.5.1




certifi==2025.1.31




cffi==1.17.1




chardet==5.2.0




charset-normalizer==3.4.1




click==8.1.8




click-didyoumean==0.3.1




click-plugins==1.1.1




click-repl==0.3.0




clickclick==20.10.2




cloudpickle==2.2.1




colorama==0.4.6




colorlog==6.9.0




ConfigUpdater==3.2




connexion==2.14.2




crcmod==1.7




cron-descriptor==1.4.5




croniter==6.0.0




cryptography==44.0.2




daff==1.3.46




db-dtypes==1.4.2




dbt-adapters==1.14.6




dbt-bigquery==1.9.1




dbt-common==1.23.0




dbt-core==1.9.4




dbt-extractor==0.6.0




dbt-semantic-interfaces==0.7.4




decorator==5.2.1




deepdiff==7.0.1




Deprecated==1.2.18




diff_cover==9.2.4




dill==0.3.1.1




distlib==0.3.9




dnspython==2.7.0




docopt==0.6.2




docstring_parser==0.16




durationpy==0.9




email_validator==2.2.0




fastavro==1.10.0




fasteners==0.19




filelock==3.18.0




firebase-admin==6.7.0




Flask==2.2.5




Flask-AppBuilder==4.5.3




Flask-Babel==2.0.0




Flask-Bcrypt==1.0.1




Flask-Caching==2.3.1




Flask-JWT-Extended==4.7.1




Flask-Limiter==3.12




Flask-Login==0.6.3




Flask-Session==0.5.0




Flask-SQLAlchemy==2.5.1




Flask-WTF==1.2.2




flatbuffers==25.2.10




flower==2.0.1




frozenlist==1.6.0




fsspec==2025.3.2




gast==0.6.0




gcloud-aio-auth==5.4.1




gcloud-aio-bigquery==7.1.0




gcloud-aio-storage==9.4.0




gcsfs==2025.3.2




google-ads==26.1.0




google-analytics-admin==0.24.0




google-api-core==2.24.2




google-api-python-client==2.167.0




google-apitools==0.5.32




google-auth==2.39.0




google-auth-httplib2==0.2.0




google-auth-oauthlib==1.2.2




google-cloud-access-context-manager==0.2.2




google-cloud-aiplatform==1.90.0




google-cloud-alloydb==0.4.5




google-cloud-appengine-logging==1.6.1




google-cloud-asset==3.29.2




google-cloud-audit-log==0.3.2




google-cloud-automl==2.16.3




google-cloud-batch==0.17.35




google-cloud-bigquery==3.31.0




google-cloud-bigquery-datatransfer==3.19.1




google-cloud-bigtable==2.30.1




google-cloud-build==3.31.1




google-cloud-common==1.5.1




google-cloud-compute==1.30.0




google-cloud-container==2.56.1




google-cloud-core==2.4.3




google-cloud-datacatalog==3.27.0




google-cloud-datacatalog-lineage==0.3.11




google-cloud-datacatalog-lineage-producer-client==0.2.2




google-cloud-dataflow-client==0.8.17




google-cloud-dataform==0.6.1




google-cloud-dataplex==2.10.1




google-cloud-dataproc==5.18.1




google-cloud-dataproc-metastore==1.18.2




google-cloud-datastore==2.21.0




google-cloud-dlp==3.29.0




google-cloud-documentai==3.4.0




google-cloud-filestore==1.13.1




google-cloud-firestore==2.20.2




google-cloud-kms==3.4.1




google-cloud-language==2.17.1




google-cloud-logging==3.12.1




google-cloud-managedkafka==0.1.9




google-cloud-memcache==1.12.1




google-cloud-monitoring==2.27.1




google-cloud-orchestration-airflow==1.17.5




google-cloud-org-policy==1.14.0




google-cloud-os-config==1.20.1




google-cloud-os-login==2.17.1




google-cloud-pubsub==2.29.0




google-cloud-pubsublite==0.6.1




google-cloud-redis==2.18.1




google-cloud-resource-manager==1.14.2




google-cloud-run==0.10.17




google-cloud-secret-manager==2.23.3




google-cloud-spanner==3.53.0




google-cloud-speech==2.32.0




google-cloud-storage==2.19.0




google-cloud-storage-transfer==1.16.1




google-cloud-tasks==2.19.2




google-cloud-texttospeech==2.26.0




google-cloud-translate==3.20.2




google-cloud-videointelligence==2.16.1




google-cloud-vision==3.10.1




google-cloud-workflows==1.18.1




google-crc32c==1.7.1




google-pasta==0.2.0




google-re2==1.1.20240702




google-resumable-media==2.7.2




googleapis-common-protos==1.70.0




greenlet==3.2.1




grpc-google-iam-v1==0.14.2




grpc-interceptor==0.15.4




grpcio==1.65.5




grpcio-gcp==0.2.2




grpcio-status==1.65.5




gunicorn==23.0.0




h11==0.14.0




h5py==3.13.0




hdfs==2.7.3




httpcore==1.0.8




httplib2==0.22.0




httpx==0.28.1




humanize==4.12.2




hvac==2.3.0




idna==3.10




immutabledict==4.2.1




importlib-metadata==6.11.0




inflection==0.5.1




iniconfig==2.1.0




isodate==0.6.1




itsdangerous==2.2.0




jaraco.classes==3.4.0




jaraco.context==6.0.1




jaraco.functools==4.1.0




jeepney==0.9.0




Jinja2==3.1.6




jmespath==1.0.1




joblib==1.4.2




jsonpickle==3.4.2




jsonschema==4.23.0




jsonschema-specifications==2025.4.1




keras==3.9.2




keyring==25.6.0




keyrings.google-artifactregistry-auth==1.1.2




kombu==5.5.3




kubernetes==31.0.0




kubernetes_asyncio==30.3.1




lazy-object-proxy==1.11.0




leather==0.4.0




libclang==18.1.1




limits==5.1.0




linkify-it-py==2.0.3




lockfile==0.12.2




looker-sdk==25.4.0




Mako==1.3.10




Markdown==3.8




markdown-it-py==3.0.0




MarkupSafe==3.0.2




marshmallow==3.26.1




marshmallow-oneofschema==3.1.1




marshmallow-sqlalchemy==0.28.2




mashumaro==3.14




mdit-py-plugins==0.4.2




mdurl==0.1.2




methodtools==0.4.7




ml_dtypes==0.5.1




more-itertools==10.7.0




msgpack==1.1.0




multidict==6.4.3




mysql-connector-python==9.3.0




mysqlclient==2.2.7




namex==0.0.9




networkx==3.4.2




numpy==1.26.4




oauth2client==4.1.3




oauthlib==3.2.2




objsize==0.7.1




openlineage-integration-common==1.31.0




openlineage-python==1.31.0




openlineage_sql==1.31.0




opentelemetry-api==1.32.1




opentelemetry-exporter-otlp==1.32.1




opentelemetry-exporter-otlp-proto-common==1.32.1




opentelemetry-exporter-otlp-proto-grpc==1.32.1




opentelemetry-exporter-otlp-proto-http==1.32.1




opentelemetry-proto==1.32.1




opentelemetry-sdk==1.32.1




opentelemetry-semantic-conventions==0.53b1




opt_einsum==3.4.0




optree==0.15.0




ordered-set==4.1.0




orjson==3.10.16




overrides==6.5.0




packaging==25.0




pandas==2.1.4




pandas-gbq==0.28.0




paramiko==3.5.1




parsedatetime==2.6




pathspec==0.12.1




pendulum==3.1.0




pip==23.2.1




pipdeptree==2.23.1




platformdirs==4.3.7




pluggy==1.5.0




prison==0.2.1




prometheus_client==0.21.1




prompt_toolkit==3.0.51




propcache==0.3.1




proto-plus==1.26.1




protobuf==5.29.4




psutil==7.0.0




psycopg2-binary==2.9.10




pyarrow==16.1.0




pyarrow-hotfix==0.6




pyasn1==0.6.1




pyasn1_modules==0.4.1




pycparser==2.22




pydantic==2.11.3




pydantic_core==2.33.1




pydata-google-auth==1.9.1




pydot==1.4.2




Pygments==2.19.1




PyJWT==2.10.1




pymongo==4.12.0




PyMySQL==1.1.1




PyNaCl==1.5.0




pyOpenSSL==25.0.0




pyparsing==3.2.3




pytest==8.3.5




python-daemon==3.1.2




python-dateutil==2.9.0.post0




python-http-client==3.3.7




python-nvd3==0.16.0




python-slugify==8.0.4




pytimeparse==1.1.8




pytz==2025.2




PyYAML==6.0.2




redis==5.2.1




referencing==0.36.2




regex==2024.11.6




requests==2.32.3




requests-oauthlib==2.0.0




requests-toolbelt==1.0.0




rfc3339-validator==0.1.4




rich==13.9.4




rich-argparse==1.7.0




rpds-py==0.24.0




rsa==4.9.1




ruamel.yaml==0.18.10




ruamel.yaml.clib==0.2.12




scikit-learn==1.6.1




scipy==1.15.2




SecretStorage==3.3.3




sendgrid==6.11.0




setproctitle==1.3.5




setuptools==79.0.1




shapely==2.1.0




six==1.17.0




sniffio==1.3.1




snowplow-tracker==1.1.0




sortedcontainers==2.4.0




SQLAlchemy==1.4.54




sqlalchemy-bigquery==1.13.0




SQLAlchemy-JSONField==1.0.2




sqlalchemy-spanner==1.10.0




SQLAlchemy-Utils==0.41.2




sqlfluff==2.3.3




sqllineage==1.4.8




sqlparse==0.5.3




sshtunnel==0.4.0




starkbank-ecdsa==2.2.0




statsd==4.0.1




tabulate==0.9.0




tblib==3.1.0




tenacity==9.1.2




tensorboard==2.19.0




tensorboard-data-server==0.7.2




tensorflow==2.19.0




tensorflow-io-gcs-filesystem==0.37.1




termcolor==3.0.1




text-unidecode==1.3




threadpoolctl==3.6.0




tornado==6.4.2




tqdm==4.67.1




types-protobuf==5.29.1.20250403




typing_extensions==4.13.2




typing-inspection==0.4.0




tzdata==2025.2




uc-micro-py==1.0.3




universal_pathlib==0.2.6




uritemplate==4.1.1




urllib3==2.4.0




vine==5.1.0




virtualenv==20.28.1




wcwidth==0.2.13




websocket-client==1.8.0




websockets==15.0.1




Werkzeug==2.2.3




wheel==0.46.1




wirerope==1.0.0




wrapt==1.17.2




WTForms==3.1.2




yarl==1.20.0




zipp==3.21.0




zstandard==0.23.0










| 
May 07, 2025 | 
May 07, 2026 | 
No plans | 
| 
|

| 
composer-2.13.0-airflow-2.9.3 | 


3.11.8



| 





Packages







absl-py==2.2.1




agate==1.9.1




aiodebug==2.3.0




aiofiles==24.1.0




aiohappyeyeballs==2.6.1




aiohttp==3.11.14




aiomysql==0.2.0




aiosignal==1.3.2




aiosqlite==0.21.0




alembic==1.15.1




amqp==5.3.1




annotated-types==0.7.0




anyio==4.9.0




apache-airflow==2.9.3+composer




apache-airflow-providers-apache-beam==6.0.3




apache-airflow-providers-celery==3.10.0




apache-airflow-providers-cncf-kubernetes==10.1.0




apache-airflow-providers-common-compat==1.5.1




apache-airflow-providers-common-io==1.5.1




apache-airflow-providers-common-sql==1.24.0




apache-airflow-providers-dbt-cloud==4.2.1




apache-airflow-providers-fab==1.2.2




apache-airflow-providers-ftp==3.12.3




apache-airflow-providers-google==14.0.0




apache-airflow-providers-hashicorp==4.1.0




apache-airflow-providers-http==5.2.1




apache-airflow-providers-imap==3.8.3




apache-airflow-providers-mysql==6.2.0




apache-airflow-providers-openlineage==2.1.1




apache-airflow-providers-postgres==6.1.1




apache-airflow-providers-sendgrid==4.0.1




apache-airflow-providers-smtp==2.0.1




apache-airflow-providers-sqlite==4.0.1




apache-airflow-providers-ssh==4.0.1




apache-airflow-providers-standard==0.1.1




apache-beam==2.63.0




apispec==6.8.1




appdirs==1.4.4




argcomplete==3.6.1




asgiref==3.8.1




astunparse==1.6.3




asyncpg==0.30.0




attrs==25.3.0




babel==2.17.0




backoff==2.2.1




backports.tarfile==1.2.0




bcrypt==4.3.0




billiard==4.2.1




blinker==1.9.0




CacheControl==0.14.2




cachelib==0.13.0




cachetools==5.5.2




cattrs==24.1.3




celery==5.4.0




certifi==2025.1.31




cffi==1.17.1




chardet==5.2.0




charset-normalizer==3.4.1




click==8.1.8




click-didyoumean==0.3.1




click-plugins==1.1.1




click-repl==0.3.0




clickclick==20.10.2




cloudpickle==2.2.1




colorama==0.4.6




colorlog==4.8.0




ConfigUpdater==3.2




connexion==2.14.2




crcmod==1.7




cron-descriptor==1.4.5




croniter==6.0.0




cryptography==44.0.2




daff==1.3.46




db-dtypes==1.4.2




dbt-adapters==1.14.3




dbt-bigquery==1.9.1




dbt-common==1.16.0




dbt-core==1.9.3




dbt-extractor==0.5.1




dbt-semantic-interfaces==0.7.4




decorator==5.2.1




deepdiff==7.0.1




Deprecated==1.2.18




diff_cover==9.2.4




dill==0.3.1.1




distlib==0.3.9




dnspython==2.7.0




docopt==0.6.2




docstring_parser==0.16




durationpy==0.9




email_validator==2.2.0




fastavro==1.10.0




fasteners==0.19




filelock==3.18.0




firebase-admin==6.7.0




Flask==2.2.5




Flask-AppBuilder==4.5.0




Flask-Babel==2.0.0




Flask-Bcrypt==1.0.1




Flask-Caching==2.3.1




Flask-JWT-Extended==4.7.1




Flask-Limiter==3.12




Flask-Login==0.6.3




Flask-Session==0.5.0




Flask-SQLAlchemy==2.5.1




Flask-WTF==1.2.2




flatbuffers==25.2.10




flower==2.0.1




frozenlist==1.5.0




fsspec==2025.3.0




gast==0.6.0




gcloud-aio-auth==5.4.0




gcloud-aio-bigquery==7.1.0




gcloud-aio-storage==9.4.0




gcsfs==2025.3.0




google-ads==26.0.1




google-analytics-admin==0.23.6




google-api-core==2.24.2




google-api-python-client==2.166.0




google-apitools==0.5.32




google-auth==2.38.0




google-auth-httplib2==0.2.0




google-auth-oauthlib==1.2.1




google-cloud-access-context-manager==0.2.2




google-cloud-aiplatform==1.86.0




google-cloud-alloydb==0.4.5




google-cloud-appengine-logging==1.6.1




google-cloud-asset==3.29.2




google-cloud-audit-log==0.3.2




google-cloud-automl==2.16.3




google-cloud-batch==0.17.35




google-cloud-bigquery==3.31.0




google-cloud-bigquery-datatransfer==3.19.1




google-cloud-bigtable==2.30.0




google-cloud-build==3.31.1




google-cloud-common==1.5.1




google-cloud-compute==1.28.0




google-cloud-container==2.56.1




google-cloud-core==2.4.3




google-cloud-datacatalog==3.26.0




google-cloud-datacatalog-lineage==0.3.11




google-cloud-datacatalog-lineage-producer-client==0.2.2




google-cloud-dataflow-client==0.8.17




google-cloud-dataform==0.6.1




google-cloud-dataplex==2.8.0




google-cloud-dataproc==5.18.1




google-cloud-dataproc-metastore==1.18.2




google-cloud-datastore==2.20.2




google-cloud-dlp==3.29.0




google-cloud-documentai==3.3.0




google-cloud-filestore==1.13.1




google-cloud-firestore==2.20.1




google-cloud-kms==3.4.1




google-cloud-language==2.17.1




google-cloud-logging==3.11.4




google-cloud-managedkafka==0.1.9




google-cloud-memcache==1.12.1




google-cloud-monitoring==2.27.1




google-cloud-orchestration-airflow==1.17.3




google-cloud-org-policy==1.13.1




google-cloud-os-config==1.20.1




google-cloud-os-login==2.17.1




google-cloud-pubsub==2.29.0




google-cloud-pubsublite==0.6.1




google-cloud-redis==2.18.1




google-cloud-resource-manager==1.14.2




google-cloud-run==0.10.17




google-cloud-secret-manager==2.23.2




google-cloud-spanner==3.53.0




google-cloud-speech==2.31.1




google-cloud-storage==2.19.0




google-cloud-storage-transfer==1.16.1




google-cloud-tasks==2.19.2




google-cloud-texttospeech==2.25.1




google-cloud-translate==3.20.2




google-cloud-videointelligence==2.16.1




google-cloud-vision==3.10.1




google-cloud-workflows==1.18.0




google-crc32c==1.7.1




google-pasta==0.2.0




google-re2==1.1.20240702




google-resumable-media==2.7.2




googleapis-common-protos==1.69.2




greenlet==3.1.1




grpc-google-iam-v1==0.14.2




grpc-interceptor==0.15.4




grpcio==1.65.5




grpcio-gcp==0.2.2




grpcio-status==1.65.5




gunicorn==23.0.0




h11==0.14.0




h5py==3.13.0




hdfs==2.7.3




httpcore==1.0.7




httplib2==0.22.0




httpx==0.28.1




humanize==4.12.2




hvac==2.3.0




idna==3.10




immutabledict==4.2.1




importlib-metadata==6.11.0




inflection==0.5.1




iniconfig==2.1.0




isodate==0.6.1




itsdangerous==2.2.0




jaraco.classes==3.4.0




jaraco.context==6.0.1




jaraco.functools==4.1.0




jeepney==0.9.0




Jinja2==3.1.6




jmespath==1.0.1




joblib==1.4.2




json-merge-patch==0.3.0




jsonpickle==3.4.2




jsonschema==4.23.0




jsonschema-specifications==2024.10.1




keras==3.9.1




keyring==25.6.0




keyrings.google-artifactregistry-auth==1.1.2




kombu==5.5.1




kubernetes==31.0.0




kubernetes_asyncio==30.3.1




lazy-object-proxy==1.10.0




leather==0.4.0




libclang==18.1.1




limits==4.4.1




linkify-it-py==2.0.3




lockfile==0.12.2




looker-sdk==25.4.0




Mako==1.3.9




Markdown==3.7




markdown-it-py==3.0.0




MarkupSafe==3.0.2




marshmallow==3.26.1




marshmallow-oneofschema==3.1.1




marshmallow-sqlalchemy==0.28.2




mashumaro==3.14




mdit-py-plugins==0.4.2




mdurl==0.1.2




methodtools==0.4.7




ml_dtypes==0.5.1




more-itertools==10.6.0




msgpack==1.1.0




multidict==6.2.0




mysql-connector-python==9.2.0




mysqlclient==2.2.7




namex==0.0.8




networkx==3.4.2




numpy==1.26.4




oauth2client==4.1.3




oauthlib==3.2.2




objsize==0.7.1




openlineage-integration-common==1.30.1




openlineage-python==1.30.1




openlineage_sql==1.30.1




opentelemetry-api==1.31.1




opentelemetry-exporter-otlp==1.31.1




opentelemetry-exporter-otlp-proto-common==1.31.1




opentelemetry-exporter-otlp-proto-grpc==1.31.1




opentelemetry-exporter-otlp-proto-http==1.31.1




opentelemetry-proto==1.31.1




opentelemetry-sdk==1.31.1




opentelemetry-semantic-conventions==0.52b1




opt_einsum==3.4.0




optree==0.14.1




ordered-set==4.1.0




orjson==3.10.16




overrides==6.5.0




packaging==24.2




pandas==2.1.4




pandas-gbq==0.28.0




paramiko==3.5.1




parsedatetime==2.6




pathspec==0.12.1




pendulum==3.0.0




pip==23.2.1




pipdeptree==2.23.1




platformdirs==4.3.7




pluggy==1.5.0




prison==0.2.1




prometheus_client==0.21.1




prompt_toolkit==3.0.50




propcache==0.3.1




proto-plus==1.26.1




protobuf==5.29.4




psutil==7.0.0




psycopg2-binary==2.9.10




pyarrow==16.1.0




pyarrow-hotfix==0.6




pyasn1==0.6.1




pyasn1_modules==0.4.1




pycparser==2.22




pydantic==2.10.6




pydantic_core==2.27.2




pydata-google-auth==1.9.1




pydot==1.4.2




Pygments==2.19.1




PyJWT==2.10.1




pymongo==4.11.3




PyMySQL==1.1.1




PyNaCl==1.5.0




pyOpenSSL==25.0.0




pyparsing==3.2.3




pytest==7.4.4




python-daemon==3.1.2




python-dateutil==2.9.0.post0




python-http-client==3.3.7




python-nvd3==0.16.0




python-slugify==8.0.4




pytimeparse==1.1.8




pytz==2025.2




PyYAML==6.0.2




redis==5.2.1




referencing==0.36.2




regex==2024.11.6




requests==2.32.3




requests-oauthlib==2.0.0




requests-toolbelt==1.0.0




rfc3339-validator==0.1.4




rich==13.9.4




rich-argparse==1.7.0




rpds-py==0.24.0




rsa==4.9




scikit-learn==1.6.1




scipy==1.15.2




SecretStorage==3.3.3




sendgrid==6.11.0




setproctitle==1.3.5




setuptools==78.1.0




shapely==2.0.7




six==1.17.0




sniffio==1.3.1




snowplow-tracker==1.1.0




sortedcontainers==2.4.0




SQLAlchemy==1.4.54




sqlalchemy-bigquery==1.13.0




SQLAlchemy-JSONField==1.0.2




sqlalchemy-spanner==1.10.0




SQLAlchemy-Utils==0.41.2




sqlfluff==2.3.3




sqllineage==1.4.8




sqlparse==0.5.3




sshtunnel==0.4.0




starkbank-ecdsa==2.2.0




statsd==4.0.1




tabulate==0.9.0




tblib==3.0.0




tenacity==9.0.0




tensorboard==2.19.0




tensorboard-data-server==0.7.2




tensorflow==2.19.0




tensorflow-io-gcs-filesystem==0.37.1




termcolor==2.5.0




text-unidecode==1.3




threadpoolctl==3.6.0




time-machine==2.16.0




tornado==6.4.2




tqdm==4.67.1




typing_extensions==4.13.0




tzdata==2025.1




uc-micro-py==1.0.3




unicodecsv==0.14.1




universal_pathlib==0.2.6




uritemplate==4.1.1




urllib3==2.3.0




vine==5.1.0




virtualenv==20.28.1




wcwidth==0.2.13




websocket-client==1.8.0




websockets==15.0.1




Werkzeug==2.2.3




wheel==0.45.1




wirerope==1.0.0




wrapt==1.17.2




WTForms==3.1.2




yarl==1.18.3




zipp==3.21.0




zstandard==0.23.0










| 
May 07, 2025 | 
May 07, 2026 | 
No plans | 
| 
|

| 
composer-2.12.1-airflow-2.10.5 | 


3.11.8



| 





Packages







absl-py==2.2.1




agate==1.9.1




aiodebug==2.3.0




aiofiles==24.1.0




aiohappyeyeballs==2.6.1




aiohttp==3.11.14




aiomysql==0.2.0




aiosignal==1.3.2




aiosqlite==0.21.0




alembic==1.15.2




amqp==5.3.1




annotated-types==0.7.0




anyio==4.9.0




apache-airflow==2.10.5+composer




apache-airflow-providers-apache-beam==6.0.3




apache-airflow-providers-celery==3.10.0




apache-airflow-providers-cncf-kubernetes==10.1.0




apache-airflow-providers-common-compat==1.5.1




apache-airflow-providers-common-io==1.5.1




apache-airflow-providers-common-sql==1.24.0




apache-airflow-providers-dbt-cloud==4.2.1




apache-airflow-providers-fab==1.5.3




apache-airflow-providers-ftp==3.12.3




apache-airflow-providers-google==14.0.0




apache-airflow-providers-hashicorp==4.1.0




apache-airflow-providers-http==5.2.1




apache-airflow-providers-imap==3.8.3




apache-airflow-providers-mysql==6.2.0




apache-airflow-providers-openlineage==2.1.1




apache-airflow-providers-postgres==6.1.1




apache-airflow-providers-redis==4.0.2




apache-airflow-providers-sendgrid==4.0.1




apache-airflow-providers-smtp==2.0.1




apache-airflow-providers-sqlite==4.0.1




apache-airflow-providers-ssh==4.0.1




apache-airflow-providers-standard==0.1.1




apache-beam==2.63.0




apispec==6.8.1




appdirs==1.4.4




argcomplete==3.6.1




asgiref==3.8.1




astunparse==1.6.3




asyncpg==0.30.0




attrs==25.3.0




babel==2.17.0




backoff==2.2.1




backports.tarfile==1.2.0




bcrypt==4.3.0




billiard==4.2.1




blinker==1.9.0




CacheControl==0.14.2




cachelib==0.13.0




cachetools==5.5.2




cattrs==24.1.3




celery==5.4.0




certifi==2025.1.31




cffi==1.17.1




chardet==5.2.0




charset-normalizer==3.4.1




click==8.1.8




click-didyoumean==0.3.1




click-plugins==1.1.1




click-repl==0.3.0




clickclick==20.10.2




cloudpickle==2.2.1




colorama==0.4.6




colorlog==6.9.0




ConfigUpdater==3.2




connexion==2.14.2




crcmod==1.7




cron-descriptor==1.4.5




croniter==6.0.0




cryptography==44.0.2




daff==1.3.46




db-dtypes==1.4.2




dbt-adapters==1.14.3




dbt-bigquery==1.9.1




dbt-common==1.16.0




dbt-core==1.9.3




dbt-extractor==0.5.1




dbt-semantic-interfaces==0.7.4




decorator==5.2.1




deepdiff==7.0.1




Deprecated==1.2.18




diff_cover==9.2.4




dill==0.3.1.1




distlib==0.3.9




dnspython==2.7.0




docopt==0.6.2




docstring_parser==0.16




durationpy==0.9




email_validator==2.2.0




fastavro==1.10.0




fasteners==0.19




filelock==3.18.0




firebase-admin==6.7.0




Flask==2.2.5




Flask-AppBuilder==4.5.3




Flask-Babel==2.0.0




Flask-Bcrypt==1.0.1




Flask-Caching==2.3.1




Flask-JWT-Extended==4.7.1




Flask-Limiter==3.12




Flask-Login==0.6.3




Flask-Session==0.5.0




Flask-SQLAlchemy==2.5.1




Flask-WTF==1.2.2




flatbuffers==25.2.10




flower==2.0.1




frozenlist==1.5.0




fsspec==2025.3.0




gast==0.6.0




gcloud-aio-auth==5.4.0




gcloud-aio-bigquery==7.1.0




gcloud-aio-storage==9.4.0




gcsfs==2025.3.0




google-ads==26.0.1




google-analytics-admin==0.23.6




google-api-core==2.24.2




google-api-python-client==2.166.0




google-apitools==0.5.32




google-auth==2.38.0




google-auth-httplib2==0.2.0




google-auth-oauthlib==1.2.1




google-cloud-access-context-manager==0.2.2




google-cloud-aiplatform==1.86.0




google-cloud-alloydb==0.4.5




google-cloud-appengine-logging==1.6.1




google-cloud-asset==3.29.2




google-cloud-audit-log==0.3.2




google-cloud-automl==2.16.3




google-cloud-batch==0.17.35




google-cloud-bigquery==3.31.0




google-cloud-bigquery-datatransfer==3.19.1




google-cloud-bigtable==2.30.0




google-cloud-build==3.31.1




google-cloud-common==1.5.1




google-cloud-compute==1.29.0




google-cloud-container==2.56.1




google-cloud-core==2.4.3




google-cloud-datacatalog==3.26.0




google-cloud-datacatalog-lineage==0.3.11




google-cloud-datacatalog-lineage-producer-client==0.2.2




google-cloud-dataflow-client==0.8.17




google-cloud-dataform==0.6.1




google-cloud-dataplex==2.9.0




google-cloud-dataproc==5.18.1




google-cloud-dataproc-metastore==1.18.2




google-cloud-datastore==2.20.2




google-cloud-dlp==3.29.0




google-cloud-documentai==3.3.0




google-cloud-filestore==1.13.1




google-cloud-firestore==2.20.1




google-cloud-kms==3.4.1




google-cloud-language==2.17.1




google-cloud-logging==3.11.4




google-cloud-managedkafka==0.1.9




google-cloud-memcache==1.12.1




google-cloud-monitoring==2.27.1




google-cloud-orchestration-airflow==1.17.3




google-cloud-org-policy==1.13.1




google-cloud-os-config==1.20.1




google-cloud-os-login==2.17.1




google-cloud-pubsub==2.29.0




google-cloud-pubsublite==0.6.1




google-cloud-redis==2.18.1




google-cloud-resource-manager==1.14.2




google-cloud-run==0.10.17




google-cloud-secret-manager==2.23.2




google-cloud-spanner==3.53.0




google-cloud-speech==2.31.1




google-cloud-storage==2.19.0




google-cloud-storage-transfer==1.16.1




google-cloud-tasks==2.19.2




google-cloud-texttospeech==2.25.1




google-cloud-translate==3.20.2




google-cloud-videointelligence==2.16.1




google-cloud-vision==3.10.1




google-cloud-workflows==1.18.0




google-crc32c==1.7.1




google-pasta==0.2.0




google-re2==1.1.20240702




google-resumable-media==2.7.2




googleapis-common-protos==1.69.2




greenlet==3.1.1




grpc-google-iam-v1==0.14.2




grpc-interceptor==0.15.4




grpcio==1.65.5




grpcio-gcp==0.2.2




grpcio-status==1.65.5




gunicorn==23.0.0




h11==0.14.0




h5py==3.13.0




hdfs==2.7.3




httpcore==1.0.7




httplib2==0.22.0




httpx==0.28.1




humanize==4.12.2




hvac==2.3.0




idna==3.10




immutabledict==4.2.1




importlib-metadata==6.11.0




inflection==0.5.1




iniconfig==2.1.0




isodate==0.6.1




itsdangerous==2.2.0




jaraco.classes==3.4.0




jaraco.context==6.0.1




jaraco.functools==4.1.0




jeepney==0.9.0




Jinja2==3.1.6




jmespath==1.0.1




joblib==1.4.2




json-merge-patch==0.3.0




jsonpickle==3.4.2




jsonschema==4.23.0




jsonschema-specifications==2024.10.1




keras==3.9.1




keyring==25.6.0




keyrings.google-artifactregistry-auth==1.1.2




kombu==5.5.1




kubernetes==31.0.0




kubernetes_asyncio==30.3.1




lazy-object-proxy==1.10.0




leather==0.4.0




libclang==18.1.1




limits==4.4.1




linkify-it-py==2.0.3




lockfile==0.12.2




looker-sdk==25.4.0




Mako==1.3.9




Markdown==3.7




markdown-it-py==3.0.0




MarkupSafe==3.0.2




marshmallow==3.26.1




marshmallow-oneofschema==3.1.1




marshmallow-sqlalchemy==0.28.2




mashumaro==3.14




mdit-py-plugins==0.4.2




mdurl==0.1.2




methodtools==0.4.7




ml_dtypes==0.5.1




more-itertools==10.6.0




msgpack==1.1.0




multidict==6.2.0




mysql-connector-python==9.2.0




mysqlclient==2.2.7




namex==0.0.8




networkx==3.4.2




numpy==1.26.4




oauth2client==4.1.3




oauthlib==3.2.2




objsize==0.7.1




openlineage-integration-common==1.30.1




openlineage-python==1.30.1




openlineage_sql==1.30.1




opentelemetry-api==1.31.1




opentelemetry-exporter-otlp==1.31.1




opentelemetry-exporter-otlp-proto-common==1.31.1




opentelemetry-exporter-otlp-proto-grpc==1.31.1




opentelemetry-exporter-otlp-proto-http==1.31.1




opentelemetry-proto==1.31.1




opentelemetry-sdk==1.31.1




opentelemetry-semantic-conventions==0.52b1




opt_einsum==3.4.0




optree==0.14.1




ordered-set==4.1.0




orjson==3.10.16




overrides==6.5.0




packaging==24.2




pandas==2.1.4




pandas-gbq==0.28.0




paramiko==3.5.1




parsedatetime==2.6




pathspec==0.12.1




pendulum==3.0.0




pip==23.2.1




pipdeptree==2.23.1




platformdirs==4.3.7




pluggy==1.5.0




prison==0.2.1




prometheus_client==0.21.1




prompt_toolkit==3.0.50




propcache==0.3.1




proto-plus==1.26.1




protobuf==5.29.4




psutil==7.0.0




psycopg2-binary==2.9.10




pyarrow==16.1.0




pyarrow-hotfix==0.6




pyasn1==0.6.1




pyasn1_modules==0.4.1




pycparser==2.22




pydantic==2.11.0




pydantic_core==2.33.0




pydata-google-auth==1.9.1




pydot==1.4.2




Pygments==2.19.1




PyJWT==2.10.1




pymongo==4.11.3




PyMySQL==1.1.1




PyNaCl==1.5.0




pyOpenSSL==25.0.0




pyparsing==3.2.3




pytest==8.3.5




python-daemon==3.1.2




python-dateutil==2.9.0.post0




python-http-client==3.3.7




python-nvd3==0.16.0




python-slugify==8.0.4




pytimeparse==1.1.8




pytz==2025.2




PyYAML==6.0.2




redis==5.2.1




referencing==0.36.2




regex==2024.11.6




requests==2.32.3




requests-oauthlib==2.0.0




requests-toolbelt==1.0.0




rfc3339-validator==0.1.4




rich==13.9.4




rich-argparse==1.7.0




rpds-py==0.24.0




rsa==4.9




scikit-learn==1.6.1




scipy==1.15.2




SecretStorage==3.3.3




sendgrid==6.11.0




setproctitle==1.3.5




setuptools==78.1.0




shapely==2.0.7




six==1.17.0




sniffio==1.3.1




snowplow-tracker==1.1.0




sortedcontainers==2.4.0




SQLAlchemy==1.4.54




sqlalchemy-bigquery==1.13.0




SQLAlchemy-JSONField==1.0.2




sqlalchemy-spanner==1.10.0




SQLAlchemy-Utils==0.41.2




sqlfluff==2.3.3




sqllineage==1.4.8




sqlparse==0.5.3




sshtunnel==0.4.0




starkbank-ecdsa==2.2.0




statsd==4.0.1




tabulate==0.9.0




tblib==3.0.0




tenacity==9.0.0




tensorboard==2.19.0




tensorboard-data-server==0.7.2




tensorflow==2.19.0




tensorflow-io-gcs-filesystem==0.37.1




termcolor==2.5.0




text-unidecode==1.3




threadpoolctl==3.6.0




time-machine==2.16.0




tornado==6.4.2




tqdm==4.67.1




typing_extensions==4.13.0




typing-inspection==0.4.0




tzdata==2025.1




uc-micro-py==1.0.3




universal_pathlib==0.2.6




uritemplate==4.1.1




urllib3==2.3.0




vine==5.1.0




virtualenv==20.28.1




wcwidth==0.2.13




websocket-client==1.8.0




websockets==15.0.1




Werkzeug==2.2.3




wheel==0.45.1




wirerope==1.0.0




wrapt==1.17.2




WTForms==3.1.2




yarl==1.18.3




zipp==3.21.0




zstandard==0.23.0










| 
April 17, 2025 | 
April 17, 2026 | 
No plans | 
| 
|

| 
composer-2.12.1-airflow-2.10.2 | 


3.11.8



| 





Packages







absl-py==2.2.1




agate==1.9.1




aiodebug==2.3.0




aiofiles==24.1.0




aiohappyeyeballs==2.6.1




aiohttp==3.11.14




aiomysql==0.2.0




aiosignal==1.3.2




aiosqlite==0.21.0




alembic==1.15.1




amqp==5.3.1




annotated-types==0.7.0




anyio==4.9.0




apache-airflow==2.10.2+composer




apache-airflow-providers-apache-beam==6.0.3




apache-airflow-providers-celery==3.10.0




apache-airflow-providers-cncf-kubernetes==10.1.0




apache-airflow-providers-common-compat==1.5.1




apache-airflow-providers-common-io==1.5.1




apache-airflow-providers-common-sql==1.24.0




apache-airflow-providers-dbt-cloud==4.2.1




apache-airflow-providers-fab==1.3.0




apache-airflow-providers-ftp==3.12.3




apache-airflow-providers-google==14.0.0




apache-airflow-providers-hashicorp==4.1.0




apache-airflow-providers-http==5.2.1




apache-airflow-providers-imap==3.8.3




apache-airflow-providers-mysql==6.2.0




apache-airflow-providers-openlineage==2.1.1




apache-airflow-providers-postgres==6.1.1




apache-airflow-providers-sendgrid==4.0.1




apache-airflow-providers-smtp==2.0.1




apache-airflow-providers-sqlite==4.0.1




apache-airflow-providers-ssh==4.0.1




apache-airflow-providers-standard==0.1.1




apache-beam==2.63.0




apispec==6.8.1




appdirs==1.4.4




argcomplete==3.6.1




asgiref==3.8.1




astunparse==1.6.3




asyncpg==0.30.0




attrs==25.3.0




babel==2.17.0




backoff==2.2.1




backports.tarfile==1.2.0




bcrypt==4.3.0




billiard==4.2.1




blinker==1.9.0




CacheControl==0.14.2




cachelib==0.13.0




cachetools==5.5.2




cattrs==24.1.3




celery==5.4.0




certifi==2025.1.31




cffi==1.17.1




chardet==5.2.0




charset-normalizer==3.4.1




click==8.1.8




click-didyoumean==0.3.1




click-plugins==1.1.1




click-repl==0.3.0




clickclick==20.10.2




cloudpickle==2.2.1




colorama==0.4.6




colorlog==6.9.0




ConfigUpdater==3.2




connexion==2.14.2




crcmod==1.7




cron-descriptor==1.4.5




croniter==6.0.0




cryptography==44.0.2




daff==1.3.46




db-dtypes==1.4.2




dbt-adapters==1.14.3




dbt-bigquery==1.9.1




dbt-common==1.16.0




dbt-core==1.9.3




dbt-extractor==0.5.1




dbt-semantic-interfaces==0.7.4




decorator==5.2.1




deepdiff==7.0.1




Deprecated==1.2.18




diff_cover==9.2.4




dill==0.3.1.1




distlib==0.3.9




dnspython==2.7.0




docopt==0.6.2




docstring_parser==0.16




durationpy==0.9




email_validator==2.2.0




fastavro==1.10.0




fasteners==0.19




filelock==3.18.0




firebase-admin==6.7.0




Flask==2.2.5




Flask-AppBuilder==4.5.0




Flask-Babel==2.0.0




Flask-Bcrypt==1.0.1




Flask-Caching==2.3.1




Flask-JWT-Extended==4.7.1




Flask-Limiter==3.12




Flask-Login==0.6.3




Flask-Session==0.5.0




Flask-SQLAlchemy==2.5.1




Flask-WTF==1.2.2




flatbuffers==25.2.10




flower==2.0.1




frozenlist==1.5.0




fsspec==2025.3.0




gast==0.6.0




gcloud-aio-auth==5.4.0




gcloud-aio-bigquery==7.1.0




gcloud-aio-storage==9.4.0




gcsfs==2025.3.0




google-ads==26.0.1




google-analytics-admin==0.23.6




google-api-core==2.24.2




google-api-python-client==2.166.0




google-apitools==0.5.32




google-auth==2.38.0




google-auth-httplib2==0.2.0




google-auth-oauthlib==1.2.1




google-cloud-access-context-manager==0.2.2




google-cloud-aiplatform==1.86.0




google-cloud-alloydb==0.4.5




google-cloud-appengine-logging==1.6.1




google-cloud-asset==3.29.2




google-cloud-audit-log==0.3.2




google-cloud-automl==2.16.3




google-cloud-batch==0.17.35




google-cloud-bigquery==3.31.0




google-cloud-bigquery-datatransfer==3.19.1




google-cloud-bigtable==2.30.0




google-cloud-build==3.31.1




google-cloud-common==1.5.1




google-cloud-compute==1.28.0




google-cloud-container==2.56.1




google-cloud-core==2.4.3




google-cloud-datacatalog==3.26.0




google-cloud-datacatalog-lineage==0.3.11




google-cloud-datacatalog-lineage-producer-client==0.2.2




google-cloud-dataflow-client==0.8.17




google-cloud-dataform==0.6.1




google-cloud-dataplex==2.8.0




google-cloud-dataproc==5.18.1




google-cloud-dataproc-metastore==1.18.2




google-cloud-datastore==2.20.2




google-cloud-dlp==3.29.0




google-cloud-documentai==3.3.0




google-cloud-filestore==1.13.1




google-cloud-firestore==2.20.1




google-cloud-kms==3.4.1




google-cloud-language==2.17.1




google-cloud-logging==3.11.4




google-cloud-managedkafka==0.1.9




google-cloud-memcache==1.12.1




google-cloud-monitoring==2.27.1




google-cloud-orchestration-airflow==1.17.3




google-cloud-org-policy==1.13.1




google-cloud-os-config==1.20.1




google-cloud-os-login==2.17.1




google-cloud-pubsub==2.29.0




google-cloud-pubsublite==0.6.1




google-cloud-redis==2.18.1




google-cloud-resource-manager==1.14.2




google-cloud-run==0.10.17




google-cloud-secret-manager==2.23.2




google-cloud-spanner==3.53.0




google-cloud-speech==2.31.1




google-cloud-storage==2.19.0




google-cloud-storage-transfer==1.16.1




google-cloud-tasks==2.19.2




google-cloud-texttospeech==2.25.1




google-cloud-translate==3.20.2




google-cloud-videointelligence==2.16.1




google-cloud-vision==3.10.1




google-cloud-workflows==1.18.0




google-crc32c==1.7.1




google-pasta==0.2.0




google-re2==1.1.20240702




google-resumable-media==2.7.2




googleapis-common-protos==1.69.2




greenlet==3.1.1




grpc-google-iam-v1==0.14.2




grpc-interceptor==0.15.4




grpcio==1.65.5




grpcio-gcp==0.2.2




grpcio-status==1.65.5




gunicorn==23.0.0




h11==0.14.0




h5py==3.13.0




hdfs==2.7.3




httpcore==1.0.7




httplib2==0.22.0




httpx==0.28.1




humanize==4.12.2




hvac==2.3.0




idna==3.10




immutabledict==4.2.1




importlib-metadata==6.11.0




inflection==0.5.1




iniconfig==2.1.0




isodate==0.6.1




itsdangerous==2.2.0




jaraco.classes==3.4.0




jaraco.context==6.0.1




jaraco.functools==4.1.0




jeepney==0.9.0




Jinja2==3.1.6




jmespath==1.0.1




joblib==1.4.2




json-merge-patch==0.3.0




jsonpickle==3.4.2




jsonschema==4.23.0




jsonschema-specifications==2024.10.1




keras==3.9.1




keyring==25.6.0




keyrings.google-artifactregistry-auth==1.1.2




kombu==5.5.1




kubernetes==31.0.0




kubernetes_asyncio==30.3.1




lazy-object-proxy==1.10.0




leather==0.4.0




libclang==18.1.1




limits==4.4.1




linkify-it-py==2.0.3




lockfile==0.12.2




looker-sdk==25.4.0




Mako==1.3.9




Markdown==3.7




markdown-it-py==3.0.0




MarkupSafe==3.0.2




marshmallow==3.26.1




marshmallow-oneofschema==3.1.1




marshmallow-sqlalchemy==0.28.2




mashumaro==3.14




mdit-py-plugins==0.4.2




mdurl==0.1.2




methodtools==0.4.7




ml_dtypes==0.5.1




more-itertools==10.6.0




msgpack==1.1.0




multidict==6.2.0




mysql-connector-python==9.2.0




mysqlclient==2.2.7




namex==0.0.8




networkx==3.4.2




numpy==1.26.4




oauth2client==4.1.3




oauthlib==3.2.2




objsize==0.7.1




openlineage-integration-common==1.30.1




openlineage-python==1.30.1




openlineage_sql==1.30.1




opentelemetry-api==1.31.1




opentelemetry-exporter-otlp==1.31.1




opentelemetry-exporter-otlp-proto-common==1.31.1




opentelemetry-exporter-otlp-proto-grpc==1.31.1




opentelemetry-exporter-otlp-proto-http==1.31.1




opentelemetry-proto==1.31.1




opentelemetry-sdk==1.31.1




opentelemetry-semantic-conventions==0.52b1




opt_einsum==3.4.0




optree==0.14.1




ordered-set==4.1.0




orjson==3.10.16




overrides==6.5.0




packaging==24.2




pandas==2.1.4




pandas-gbq==0.28.0




paramiko==3.5.1




parsedatetime==2.6




pathspec==0.12.1




pendulum==3.0.0




pip==23.2.1




pipdeptree==2.23.1




platformdirs==4.3.7




pluggy==1.5.0




prison==0.2.1




prometheus_client==0.21.1




prompt_toolkit==3.0.50




propcache==0.3.1




proto-plus==1.26.1




protobuf==5.29.4




psutil==7.0.0




psycopg2-binary==2.9.10




pyarrow==16.1.0




pyarrow-hotfix==0.6




pyasn1==0.6.1




pyasn1_modules==0.4.1




pycparser==2.22




pydantic==2.10.6




pydantic_core==2.27.2




pydata-google-auth==1.9.1




pydot==1.4.2




Pygments==2.19.1




PyJWT==2.10.1




pymongo==4.11.3




PyMySQL==1.1.1




PyNaCl==1.5.0




pyOpenSSL==25.0.0




pyparsing==3.2.3




pytest==8.3.5




python-daemon==3.1.2




python-dateutil==2.9.0.post0




python-http-client==3.3.7




python-nvd3==0.16.0




python-slugify==8.0.4




pytimeparse==1.1.8




pytz==2025.2




PyYAML==6.0.2




redis==5.2.1




referencing==0.36.2




regex==2024.11.6




requests==2.32.3




requests-oauthlib==2.0.0




requests-toolbelt==1.0.0




rfc3339-validator==0.1.4




rich==13.9.4




rich-argparse==1.7.0




rpds-py==0.24.0




rsa==4.9




scikit-learn==1.6.1




scipy==1.15.2




SecretStorage==3.3.3




sendgrid==6.11.0




setproctitle==1.3.5




setuptools==78.1.0




shapely==2.0.7




six==1.17.0




sniffio==1.3.1




snowplow-tracker==1.1.0




sortedcontainers==2.4.0




SQLAlchemy==1.4.54




sqlalchemy-bigquery==1.13.0




SQLAlchemy-JSONField==1.0.2




sqlalchemy-spanner==1.10.0




SQLAlchemy-Utils==0.41.2




sqlfluff==2.3.3




sqllineage==1.4.8




sqlparse==0.5.3




sshtunnel==0.4.0




starkbank-ecdsa==2.2.0




statsd==4.0.1




tabulate==0.9.0




tblib==3.0.0




tenacity==9.0.0




tensorboard==2.19.0




tensorboard-data-server==0.7.2




tensorflow==2.19.0




tensorflow-io-gcs-filesystem==0.37.1




termcolor==2.5.0




text-unidecode==1.3




threadpoolctl==3.6.0




time-machine==2.16.0




tornado==6.4.2




tqdm==4.67.1




typing_extensions==4.13.0




tzdata==2025.1




uc-micro-py==1.0.3




unicodecsv==0.14.1




universal_pathlib==0.2.6




uritemplate==4.1.1




urllib3==2.3.0




vine==5.1.0




virtualenv==20.28.1




wcwidth==0.2.13




websocket-client==1.8.0




websockets==15.0.1




Werkzeug==2.2.3




wheel==0.45.1




wirerope==1.0.0




wrapt==1.17.2




WTForms==3.1.2




yarl==1.18.3




zipp==3.21.0




zstandard==0.23.0










| 
April 17, 2025 | 
April 17, 2026 | 
No plans | 
| 
|

| 
composer-2.12.1-airflow-2.9.3 | 


3.11.8



| 





Packages







absl-py==2.2.1




agate==1.9.1




aiodebug==2.3.0




aiofiles==24.1.0




aiohappyeyeballs==2.6.1




aiohttp==3.11.14




aiomysql==0.2.0




aiosignal==1.3.2




aiosqlite==0.21.0




alembic==1.15.1




amqp==5.3.1




annotated-types==0.7.0




anyio==4.9.0




apache-airflow==2.9.3+composer




apache-airflow-providers-apache-beam==6.0.3




apache-airflow-providers-celery==3.10.0




apache-airflow-providers-cncf-kubernetes==10.1.0




apache-airflow-providers-common-compat==1.5.1




apache-airflow-providers-common-io==1.5.1




apache-airflow-providers-common-sql==1.24.0




apache-airflow-providers-dbt-cloud==4.2.1




apache-airflow-providers-fab==1.2.2




apache-airflow-providers-ftp==3.12.3




apache-airflow-providers-google==14.0.0




apache-airflow-providers-hashicorp==4.1.0




apache-airflow-providers-http==5.2.1




apache-airflow-providers-imap==3.8.3




apache-airflow-providers-mysql==6.2.0




apache-airflow-providers-openlineage==2.1.1




apache-airflow-providers-postgres==6.1.1




apache-airflow-providers-sendgrid==4.0.1




apache-airflow-providers-smtp==2.0.1




apache-airflow-providers-sqlite==4.0.1




apache-airflow-providers-ssh==4.0.1




apache-airflow-providers-standard==0.1.1




apache-beam==2.63.0




apispec==6.8.1




appdirs==1.4.4




argcomplete==3.6.1




asgiref==3.8.1




astunparse==1.6.3




asyncpg==0.30.0




attrs==25.3.0




babel==2.17.0




backoff==2.2.1




backports.tarfile==1.2.0




bcrypt==4.3.0




billiard==4.2.1




blinker==1.9.0




CacheControl==0.14.2




cachelib==0.13.0




cachetools==5.5.2




cattrs==24.1.3




celery==5.4.0




certifi==2025.1.31




cffi==1.17.1




chardet==5.2.0




charset-normalizer==3.4.1




click==8.1.8




click-didyoumean==0.3.1




click-plugins==1.1.1




click-repl==0.3.0




clickclick==20.10.2




cloudpickle==2.2.1




colorama==0.4.6




colorlog==4.8.0




ConfigUpdater==3.2




connexion==2.14.2




crcmod==1.7




cron-descriptor==1.4.5




croniter==6.0.0




cryptography==44.0.2




daff==1.3.46




db-dtypes==1.4.2




dbt-adapters==1.14.3




dbt-bigquery==1.9.1




dbt-common==1.16.0




dbt-core==1.9.3




dbt-extractor==0.5.1




dbt-semantic-interfaces==0.7.4




decorator==5.2.1




deepdiff==7.0.1




Deprecated==1.2.18




diff_cover==9.2.4




dill==0.3.1.1




distlib==0.3.9




dnspython==2.7.0




docopt==0.6.2




docstring_parser==0.16




durationpy==0.9




email_validator==2.2.0




fastavro==1.10.0




fasteners==0.19




filelock==3.18.0




firebase-admin==6.7.0




Flask==2.2.5




Flask-AppBuilder==4.5.0




Flask-Babel==2.0.0




Flask-Bcrypt==1.0.1




Flask-Caching==2.3.1




Flask-JWT-Extended==4.7.1




Flask-Limiter==3.12




Flask-Login==0.6.3




Flask-Session==0.5.0




Flask-SQLAlchemy==2.5.1




Flask-WTF==1.2.2




flatbuffers==25.2.10




flower==2.0.1




frozenlist==1.5.0




fsspec==2025.3.0




gast==0.6.0




gcloud-aio-auth==5.4.0




gcloud-aio-bigquery==7.1.0




gcloud-aio-storage==9.4.0




gcsfs==2025.3.0




google-ads==26.0.1




google-analytics-admin==0.23.6




google-api-core==2.24.2




google-api-python-client==2.166.0




google-apitools==0.5.32




google-auth==2.38.0




google-auth-httplib2==0.2.0




google-auth-oauthlib==1.2.1




google-cloud-access-context-manager==0.2.2




google-cloud-aiplatform==1.86.0




google-cloud-alloydb==0.4.5




google-cloud-appengine-logging==1.6.1




google-cloud-asset==3.29.2




google-cloud-audit-log==0.3.2




google-cloud-automl==2.16.3




google-cloud-batch==0.17.35




google-cloud-bigquery==3.31.0




google-cloud-bigquery-datatransfer==3.19.1




google-cloud-bigtable==2.30.0




google-cloud-build==3.31.1




google-cloud-common==1.5.1




google-cloud-compute==1.28.0




google-cloud-container==2.56.1




google-cloud-core==2.4.3




google-cloud-datacatalog==3.26.0




google-cloud-datacatalog-lineage==0.3.11




google-cloud-datacatalog-lineage-producer-client==0.2.2




google-cloud-dataflow-client==0.8.17




google-cloud-dataform==0.6.1




google-cloud-dataplex==2.8.0




google-cloud-dataproc==5.18.1




google-cloud-dataproc-metastore==1.18.2




google-cloud-datastore==2.20.2




google-cloud-dlp==3.29.0




google-cloud-documentai==3.3.0




google-cloud-filestore==1.13.1




google-cloud-firestore==2.20.1




google-cloud-kms==3.4.1




google-cloud-language==2.17.1




google-cloud-logging==3.11.4




google-cloud-managedkafka==0.1.9




google-cloud-memcache==1.12.1




google-cloud-monitoring==2.27.1




google-cloud-orchestration-airflow==1.17.3




google-cloud-org-policy==1.13.1




google-cloud-os-config==1.20.1




google-cloud-os-login==2.17.1




google-cloud-pubsub==2.29.0




google-cloud-pubsublite==0.6.1




google-cloud-redis==2.18.1




google-cloud-resource-manager==1.14.2




google-cloud-run==0.10.17




google-cloud-secret-manager==2.23.2




google-cloud-spanner==3.53.0




google-cloud-speech==2.31.1




google-cloud-storage==2.19.0




google-cloud-storage-transfer==1.16.1




google-cloud-tasks==2.19.2




google-cloud-texttospeech==2.25.1




google-cloud-translate==3.20.2




google-cloud-videointelligence==2.16.1




google-cloud-vision==3.10.1




google-cloud-workflows==1.18.0




google-crc32c==1.7.1




google-pasta==0.2.0




google-re2==1.1.20240702




google-resumable-media==2.7.2




googleapis-common-protos==1.69.2




greenlet==3.1.1




grpc-google-iam-v1==0.14.2




grpc-interceptor==0.15.4




grpcio==1.65.5




grpcio-gcp==0.2.2




grpcio-status==1.65.5




gunicorn==23.0.0




h11==0.14.0




h5py==3.13.0




hdfs==2.7.3




httpcore==1.0.7




httplib2==0.22.0




httpx==0.28.1




humanize==4.12.2




hvac==2.3.0




idna==3.10




immutabledict==4.2.1




importlib-metadata==6.11.0




inflection==0.5.1




iniconfig==2.1.0




isodate==0.6.1




itsdangerous==2.2.0




jaraco.classes==3.4.0




jaraco.context==6.0.1




jaraco.functools==4.1.0




jeepney==0.9.0




Jinja2==3.1.6




jmespath==1.0.1




joblib==1.4.2




json-merge-patch==0.3.0




jsonpickle==3.4.2




jsonschema==4.23.0




jsonschema-specifications==2024.10.1




keras==3.9.1




keyring==25.6.0




keyrings.google-artifactregistry-auth==1.1.2




kombu==5.5.1




kubernetes==31.0.0




kubernetes_asyncio==30.3.1




lazy-object-proxy==1.10.0




leather==0.4.0




libclang==18.1.1




limits==4.4.1




linkify-it-py==2.0.3




lockfile==0.12.2




looker-sdk==25.4.0




Mako==1.3.9




Markdown==3.7




markdown-it-py==3.0.0




MarkupSafe==3.0.2




marshmallow==3.26.1




marshmallow-oneofschema==3.1.1




marshmallow-sqlalchemy==0.28.2




mashumaro==3.14




mdit-py-plugins==0.4.2




mdurl==0.1.2




methodtools==0.4.7




ml_dtypes==0.5.1




more-itertools==10.6.0




msgpack==1.1.0




multidict==6.2.0




mysql-connector-python==9.2.0




mysqlclient==2.2.7




namex==0.0.8




networkx==3.4.2




numpy==1.26.4




oauth2client==4.1.3




oauthlib==3.2.2




objsize==0.7.1




openlineage-integration-common==1.30.1




openlineage-python==1.30.1




openlineage_sql==1.30.1




opentelemetry-api==1.31.1




opentelemetry-exporter-otlp==1.31.1




opentelemetry-exporter-otlp-proto-common==1.31.1




opentelemetry-exporter-otlp-proto-grpc==1.31.1




opentelemetry-exporter-otlp-proto-http==1.31.1




opentelemetry-proto==1.31.1




opentelemetry-sdk==1.31.1




opentelemetry-semantic-conventions==0.52b1




opt_einsum==3.4.0




optree==0.14.1




ordered-set==4.1.0




orjson==3.10.16




overrides==6.5.0




packaging==24.2




pandas==2.1.4




pandas-gbq==0.28.0




paramiko==3.5.1




parsedatetime==2.6




pathspec==0.12.1




pendulum==3.0.0




pip==23.2.1




pipdeptree==2.23.1




platformdirs==4.3.7




pluggy==1.5.0




prison==0.2.1




prometheus_client==0.21.1




prompt_toolkit==3.0.50




propcache==0.3.1




proto-plus==1.26.1




protobuf==5.29.4




psutil==7.0.0




psycopg2-binary==2.9.10




pyarrow==16.1.0




pyarrow-hotfix==0.6




pyasn1==0.6.1




pyasn1_modules==0.4.1




pycparser==2.22




pydantic==2.10.6




pydantic_core==2.27.2




pydata-google-auth==1.9.1




pydot==1.4.2




Pygments==2.19.1




PyJWT==2.10.1




pymongo==4.11.3




PyMySQL==1.1.1




PyNaCl==1.5.0




pyOpenSSL==25.0.0




pyparsing==3.2.3




pytest==7.4.4




python-daemon==3.1.2




python-dateutil==2.9.0.post0




python-http-client==3.3.7




python-nvd3==0.16.0




python-slugify==8.0.4




pytimeparse==1.1.8




pytz==2025.2




PyYAML==6.0.2




redis==5.2.1




referencing==0.36.2




regex==2024.11.6




requests==2.32.3




requests-oauthlib==2.0.0




requests-toolbelt==1.0.0




rfc3339-validator==0.1.4




rich==13.9.4




rich-argparse==1.7.0




rpds-py==0.24.0




rsa==4.9




scikit-learn==1.6.1




scipy==1.15.2




SecretStorage==3.3.3




sendgrid==6.11.0




setproctitle==1.3.5




setuptools==78.1.0




shapely==2.0.7




six==1.17.0




sniffio==1.3.1




snowplow-tracker==1.1.0




sortedcontainers==2.4.0




SQLAlchemy==1.4.54




sqlalchemy-bigquery==1.13.0




SQLAlchemy-JSONField==1.0.2




sqlalchemy-spanner==1.10.0




SQLAlchemy-Utils==0.41.2




sqlfluff==2.3.3




sqllineage==1.4.8




sqlparse==0.5.3




sshtunnel==0.4.0




starkbank-ecdsa==2.2.0




statsd==4.0.1




tabulate==0.9.0




tblib==3.0.0




tenacity==9.0.0




tensorboard==2.19.0




tensorboard-data-server==0.7.2




tensorflow==2.19.0




tensorflow-io-gcs-filesystem==0.37.1




termcolor==2.5.0




text-unidecode==1.3




threadpoolctl==3.6.0




time-machine==2.16.0




tornado==6.4.2




tqdm==4.67.1




typing_extensions==4.13.0




tzdata==2025.1




uc-micro-py==1.0.3




unicodecsv==0.14.1




universal_pathlib==0.2.6




uritemplate==4.1.1




urllib3==2.3.0




vine==5.1.0




virtualenv==20.28.1




wcwidth==0.2.13




websocket-client==1.8.0




websockets==15.0.1




Werkzeug==2.2.3




wheel==0.45.1




wirerope==1.0.0




wrapt==1.17.2




WTForms==3.1.2




yarl==1.18.3




zipp==3.21.0




zstandard==0.23.0










| 
April 17, 2025 | 
April 17, 2026 | 
No plans | 
| 
|

| 
composer-2.12.0-airflow-2.10.2 | 


3.11.8



| 





Packages







absl-py==2.1.0




agate==1.9.1




aiodebug==2.3.0




aiofiles==23.2.1




aiohappyeyeballs==2.6.1




aiohttp==3.11.13




aiomysql==0.2.0




aiosignal==1.3.2




aiosqlite==0.21.0




alembic==1.15.1




amqp==5.3.1




annotated-types==0.7.0




anyio==4.8.0




apache-airflow==2.10.2+composer




apache-airflow-providers-apache-beam==6.0.3




apache-airflow-providers-celery==3.10.0




apache-airflow-providers-cncf-kubernetes==10.1.0




apache-airflow-providers-common-compat==1.5.1




apache-airflow-providers-common-io==1.5.1




apache-airflow-providers-common-sql==1.24.0




apache-airflow-providers-dbt-cloud==4.2.1




apache-airflow-providers-fab==1.3.0




apache-airflow-providers-ftp==3.12.3




apache-airflow-providers-google==14.0.0




apache-airflow-providers-hashicorp==4.1.0




apache-airflow-providers-http==5.2.1




apache-airflow-providers-imap==3.8.3




apache-airflow-providers-mysql==6.2.0




apache-airflow-providers-openlineage==2.1.1




apache-airflow-providers-postgres==6.1.1




apache-airflow-providers-sendgrid==4.0.1




apache-airflow-providers-smtp==2.0.1




apache-airflow-providers-sqlite==4.0.1




apache-airflow-providers-ssh==4.0.1




apache-airflow-providers-standard==0.1.1




apache-beam==2.63.0




apispec==6.8.1




appdirs==1.4.4




argcomplete==3.6.0




asgiref==3.8.1




astunparse==1.6.3




asyncpg==0.30.0




attrs==25.3.0




babel==2.17.0




backoff==2.2.1




backports.tarfile==1.2.0




bcrypt==4.3.0




billiard==4.2.1




blinker==1.9.0




CacheControl==0.14.2




cachelib==0.13.0




cachetools==5.5.2




cattrs==24.1.2




celery==5.4.0




certifi==2025.1.31




cffi==1.17.1




chardet==5.2.0




charset-normalizer==3.4.1




click==8.1.8




click-didyoumean==0.3.1




click-plugins==1.1.1




click-repl==0.3.0




clickclick==20.10.2




cloudpickle==2.2.1




colorama==0.4.6




colorlog==6.9.0




ConfigUpdater==3.2




connexion==2.14.2




crcmod==1.7




cron-descriptor==1.4.5




croniter==6.0.0




cryptography==44.0.2




daff==1.3.46




db-dtypes==1.4.2




dbt-adapters==1.14.1




dbt-bigquery==1.9.1




dbt-common==1.15.0




dbt-core==1.9.3




dbt-extractor==0.5.1




dbt-semantic-interfaces==0.7.4




decorator==5.2.1




deepdiff==7.0.1




Deprecated==1.2.18




diff_cover==9.2.4




dill==0.3.1.1




distlib==0.3.9




dnspython==2.7.0




docopt==0.6.2




docstring_parser==0.16




durationpy==0.9




email_validator==2.2.0




fastavro==1.10.0




fasteners==0.19




filelock==3.18.0




firebase-admin==6.7.0




Flask==2.2.5




Flask-AppBuilder==4.5.0




Flask-Babel==2.0.0




Flask-Bcrypt==1.0.1




Flask-Caching==2.3.1




Flask-JWT-Extended==4.7.1




Flask-Limiter==3.11.0




Flask-Login==0.6.3




Flask-Session==0.5.0




Flask-SQLAlchemy==2.5.1




Flask-WTF==1.2.2




flatbuffers==25.2.10




flower==2.0.1




frozenlist==1.5.0




fsspec==2025.3.0




gast==0.6.0




gcloud-aio-auth==5.3.2




gcloud-aio-bigquery==7.1.0




gcloud-aio-storage==9.3.0




gcsfs==2025.3.0




google-ads==26.0.1




google-analytics-admin==0.23.5




google-api-core==2.24.2




google-api-python-client==2.164.0




google-apitools==0.5.32




google-auth==2.38.0




google-auth-httplib2==0.2.0




google-auth-oauthlib==1.2.1




google-cloud-access-context-manager==0.2.1




google-cloud-aiplatform==1.84.0




google-cloud-alloydb==0.4.3




google-cloud-appengine-logging==1.6.0




google-cloud-asset==3.29.1




google-cloud-audit-log==0.3.1




google-cloud-automl==2.16.2




google-cloud-batch==0.17.34




google-cloud-bigquery==3.30.0




google-cloud-bigquery-datatransfer==3.19.0




google-cloud-bigtable==2.29.0




google-cloud-build==3.31.0




google-cloud-common==1.5.0




google-cloud-compute==1.26.0




google-cloud-container==2.56.0




google-cloud-core==2.4.3




google-cloud-datacatalog==3.25.1




google-cloud-datacatalog-lineage==0.3.11




google-cloud-datacatalog-lineage-producer-client==0.2.2




google-cloud-dataflow-client==0.8.16




google-cloud-dataform==0.6.0




google-cloud-dataplex==2.7.1




google-cloud-dataproc==5.18.0




google-cloud-dataproc-metastore==1.18.1




google-cloud-datastore==2.20.2




google-cloud-dlp==3.28.0




google-cloud-documentai==3.2.0




google-cloud-filestore==1.13.0




google-cloud-firestore==2.20.1




google-cloud-kms==3.4.0




google-cloud-language==2.17.0




google-cloud-logging==3.11.4




google-cloud-managedkafka==0.1.7




google-cloud-memcache==1.12.0




google-cloud-monitoring==2.27.0




google-cloud-orchestration-airflow==1.17.0




google-cloud-org-policy==1.13.0




google-cloud-os-config==1.20.0




google-cloud-os-login==2.17.0




google-cloud-pubsub==2.28.0




google-cloud-pubsublite==0.6.1




google-cloud-redis==2.18.0




google-cloud-resource-manager==1.14.1




google-cloud-run==0.10.16




google-cloud-secret-manager==2.23.1




google-cloud-spanner==3.53.0




google-cloud-speech==2.31.0




google-cloud-storage==2.19.0




google-cloud-storage-transfer==1.16.0




google-cloud-tasks==2.19.1




google-cloud-texttospeech==2.25.0




google-cloud-translate==3.20.1




google-cloud-videointelligence==2.16.0




google-cloud-vision==3.10.0




google-cloud-workflows==1.17.0




google-crc32c==1.6.0




google-pasta==0.2.0




google-re2==1.1.20240702




google-resumable-media==2.7.2




googleapis-common-protos==1.69.1




greenlet==3.1.1




grpc-google-iam-v1==0.14.1




grpc-interceptor==0.15.4




grpcio==1.65.5




grpcio-gcp==0.2.2




grpcio-status==1.65.5




gunicorn==23.0.0




h11==0.14.0




h5py==3.13.0




hdfs==2.7.3




httpcore==1.0.7




httplib2==0.22.0




httpx==0.28.1




humanize==4.12.1




hvac==2.3.0




idna==3.10




immutabledict==4.2.1




importlib-metadata==6.11.0




inflection==0.5.1




iniconfig==2.0.0




isodate==0.6.1




itsdangerous==2.2.0




jaraco.classes==3.4.0




jaraco.context==6.0.1




jaraco.functools==4.1.0




jeepney==0.9.0




Jinja2==3.1.6




jmespath==1.0.1




joblib==1.4.2




json-merge-patch==0.2




jsonpickle==3.4.2




jsonschema==4.23.0




jsonschema-specifications==2024.10.1




keras==3.9.0




keyring==25.6.0




keyrings.google-artifactregistry-auth==1.1.2




kombu==5.5.0




kubernetes==31.0.0




kubernetes_asyncio==30.3.1




lazy-object-proxy==1.10.0




leather==0.4.0




libclang==18.1.1




limits==4.2




linkify-it-py==2.0.3




lockfile==0.12.2




looker-sdk==25.4.0




Mako==1.3.9




Markdown==3.7




markdown-it-py==3.0.0




MarkupSafe==3.0.2




marshmallow==3.26.1




marshmallow-oneofschema==3.1.1




marshmallow-sqlalchemy==0.28.2




mashumaro==3.14




mdit-py-plugins==0.4.2




mdurl==0.1.2




methodtools==0.4.7




ml_dtypes==0.5.1




more-itertools==10.6.0




msgpack==1.1.0




multidict==6.1.0




mysql-connector-python==9.2.0




mysqlclient==2.2.7




namex==0.0.8




networkx==3.4.2




numpy==1.26.4




oauth2client==4.1.3




oauthlib==3.2.2




objsize==0.7.1




openlineage-integration-common==1.29.0




openlineage-python==1.29.0




openlineage_sql==1.29.0




opentelemetry-api==1.31.0




opentelemetry-exporter-otlp==1.31.0




opentelemetry-exporter-otlp-proto-common==1.31.0




opentelemetry-exporter-otlp-proto-grpc==1.31.0




opentelemetry-exporter-otlp-proto-http==1.31.0




opentelemetry-proto==1.31.0




opentelemetry-sdk==1.31.0




opentelemetry-semantic-conventions==0.52b0




opt_einsum==3.4.0




optree==0.14.1




ordered-set==4.1.0




orjson==3.10.15




overrides==6.5.0




packaging==24.2




pandas==2.1.4




pandas-gbq==0.28.0




paramiko==3.5.1




parsedatetime==2.6




pathspec==0.12.1




pendulum==3.0.0




pip==23.2.1




pipdeptree==2.23.1




platformdirs==4.3.6




pluggy==1.5.0




prison==0.2.1




prometheus_client==0.21.1




prompt_toolkit==3.0.50




propcache==0.3.0




proto-plus==1.26.1




protobuf==5.29.3




psutil==7.0.0




psycopg2-binary==2.9.10




pyarrow==16.1.0




pyarrow-hotfix==0.6




pyasn1==0.6.1




pyasn1_modules==0.4.0




pycparser==2.22




pydantic==2.10.6




pydantic_core==2.27.2




pydata-google-auth==1.9.1




pydot==1.4.2




Pygments==2.19.1




PyJWT==2.10.1




pymongo==4.11.2




PyMySQL==1.1.1




PyNaCl==1.5.0




pyOpenSSL==25.0.0




pyparsing==3.2.1




pytest==8.3.5




python-daemon==3.1.2




python-dateutil==2.9.0.post0




python-http-client==3.3.7




python-nvd3==0.16.0




python-slugify==8.0.4




pytimeparse==1.1.8




pytz==2025.1




PyYAML==6.0.2




redis==5.2.1




referencing==0.36.2




regex==2024.11.6




requests==2.32.3




requests-oauthlib==2.0.0




requests-toolbelt==1.0.0




rfc3339-validator==0.1.4




rich==13.9.4




rich-argparse==1.7.0




rpds-py==0.23.1




rsa==4.9




scikit-learn==1.6.1




scipy==1.15.2




SecretStorage==3.3.3




sendgrid==6.11.0




setproctitle==1.3.5




setuptools==76.0.0




shapely==2.0.7




six==1.17.0




sniffio==1.3.1




snowplow-tracker==1.1.0




sortedcontainers==2.4.0




SQLAlchemy==1.4.54




sqlalchemy-bigquery==1.13.0




SQLAlchemy-JSONField==1.0.2




sqlalchemy-spanner==1.9.0




SQLAlchemy-Utils==0.41.2




sqlfluff==2.3.3




sqllineage==1.4.8




sqlparse==0.5.3




sshtunnel==0.4.0




starkbank-ecdsa==2.2.0




statsd==4.0.1




tabulate==0.9.0




tblib==3.0.0




tenacity==9.0.0




tensorboard==2.19.0




tensorboard-data-server==0.7.2




tensorflow==2.19.0




tensorflow-io-gcs-filesystem==0.37.1




termcolor==2.5.0




text-unidecode==1.3




threadpoolctl==3.6.0




time-machine==2.16.0




tornado==6.4.2




tqdm==4.67.1




typing_extensions==4.12.2




tzdata==2025.1




uc-micro-py==1.0.3




unicodecsv==0.14.1




universal_pathlib==0.2.6




uritemplate==4.1.1




urllib3==2.3.0




vine==5.1.0




virtualenv==20.28.1




wcwidth==0.2.13




websocket-client==1.8.0




websockets==15.0.1




Werkzeug==2.2.3




wheel==0.45.1




wirerope==1.0.0




wrapt==1.17.2




WTForms==3.1.2




yarl==1.18.3




zipp==3.21.0




zstandard==0.23.0










| 
March 26, 2025 | 
March 26, 2026 | 
No plans | 
| 
|

| 
composer-2.12.0-airflow-2.9.3 | 


3.11.8



| 





Packages







absl-py==2.1.0




agate==1.9.1




aiodebug==2.3.0




aiofiles==23.2.1




aiohappyeyeballs==2.6.1




aiohttp==3.11.13




aiomysql==0.2.0




aiosignal==1.3.2




aiosqlite==0.21.0




alembic==1.15.1




amqp==5.3.1




annotated-types==0.7.0




anyio==4.8.0




apache-airflow==2.9.3+composer




apache-airflow-providers-apache-beam==6.0.3




apache-airflow-providers-celery==3.10.0




apache-airflow-providers-cncf-kubernetes==10.1.0




apache-airflow-providers-common-compat==1.5.1




apache-airflow-providers-common-io==1.5.1




apache-airflow-providers-common-sql==1.24.0




apache-airflow-providers-dbt-cloud==4.2.1




apache-airflow-providers-fab==1.2.2




apache-airflow-providers-ftp==3.12.3




apache-airflow-providers-google==14.0.0




apache-airflow-providers-hashicorp==4.1.0




apache-airflow-providers-http==5.2.1




apache-airflow-providers-imap==3.8.3




apache-airflow-providers-mysql==6.2.0




apache-airflow-providers-openlineage==2.1.1




apache-airflow-providers-postgres==6.1.1




apache-airflow-providers-sendgrid==4.0.1




apache-airflow-providers-smtp==2.0.1




apache-airflow-providers-sqlite==4.0.1




apache-airflow-providers-ssh==4.0.1




apache-airflow-providers-standard==0.1.1




apache-beam==2.63.0




apispec==6.8.1




appdirs==1.4.4




argcomplete==3.6.0




asgiref==3.8.1




astunparse==1.6.3




asyncpg==0.30.0




attrs==25.3.0




babel==2.17.0




backoff==2.2.1




backports.tarfile==1.2.0




bcrypt==4.3.0




billiard==4.2.1




blinker==1.9.0




CacheControl==0.14.2




cachelib==0.13.0




cachetools==5.5.2




cattrs==24.1.2




celery==5.4.0




certifi==2025.1.31




cffi==1.17.1




chardet==5.2.0




charset-normalizer==3.4.1




click==8.1.8




click-didyoumean==0.3.1




click-plugins==1.1.1




click-repl==0.3.0




clickclick==20.10.2




cloudpickle==2.2.1




colorama==0.4.6




colorlog==4.8.0




ConfigUpdater==3.2




connexion==2.14.2




crcmod==1.7




cron-descriptor==1.4.5




croniter==6.0.0




cryptography==44.0.2




daff==1.3.46




db-dtypes==1.4.2




dbt-adapters==1.14.1




dbt-bigquery==1.9.1




dbt-common==1.15.0




dbt-core==1.9.3




dbt-extractor==0.5.1




dbt-semantic-interfaces==0.7.4




decorator==5.2.1




deepdiff==7.0.1




Deprecated==1.2.18




diff_cover==9.2.4




dill==0.3.1.1




distlib==0.3.9




dnspython==2.7.0




docopt==0.6.2




docstring_parser==0.16




durationpy==0.9




email_validator==2.2.0




fastavro==1.10.0




fasteners==0.19




filelock==3.18.0




firebase-admin==6.7.0




Flask==2.2.5




Flask-AppBuilder==4.5.0




Flask-Babel==2.0.0




Flask-Bcrypt==1.0.1




Flask-Caching==2.3.1




Flask-JWT-Extended==4.7.1




Flask-Limiter==3.11.0




Flask-Login==0.6.3




Flask-Session==0.5.0




Flask-SQLAlchemy==2.5.1




Flask-WTF==1.2.2




flatbuffers==25.2.10




flower==2.0.1




frozenlist==1.5.0




fsspec==2025.3.0




gast==0.6.0




gcloud-aio-auth==5.3.2




gcloud-aio-bigquery==7.1.0




gcloud-aio-storage==9.3.0




gcsfs==2025.3.0




google-ads==26.0.1




google-analytics-admin==0.23.5




google-api-core==2.24.2




google-api-python-client==2.164.0




google-apitools==0.5.32




google-auth==2.38.0




google-auth-httplib2==0.2.0




google-auth-oauthlib==1.2.1




google-cloud-access-context-manager==0.2.1




google-cloud-aiplatform==1.84.0




google-cloud-alloydb==0.4.3




google-cloud-appengine-logging==1.6.0




google-cloud-asset==3.29.1




google-cloud-audit-log==0.3.1




google-cloud-automl==2.16.2




google-cloud-batch==0.17.34




google-cloud-bigquery==3.30.0




google-cloud-bigquery-datatransfer==3.19.0




google-cloud-bigtable==2.29.0




google-cloud-build==3.31.0




google-cloud-common==1.5.0




google-cloud-compute==1.26.0




google-cloud-container==2.56.0




google-cloud-core==2.4.3




google-cloud-datacatalog==3.25.1




google-cloud-datacatalog-lineage==0.3.11




google-cloud-datacatalog-lineage-producer-client==0.2.2




google-cloud-dataflow-client==0.8.16




google-cloud-dataform==0.6.0




google-cloud-dataplex==2.7.1




google-cloud-dataproc==5.18.0




google-cloud-dataproc-metastore==1.18.1




google-cloud-datastore==2.20.2




google-cloud-dlp==3.28.0




google-cloud-documentai==3.2.0




google-cloud-filestore==1.13.0




google-cloud-firestore==2.20.1




google-cloud-kms==3.4.0




google-cloud-language==2.17.0




google-cloud-logging==3.11.4




google-cloud-managedkafka==0.1.7




google-cloud-memcache==1.12.0




google-cloud-monitoring==2.27.0




google-cloud-orchestration-airflow==1.17.0




google-cloud-org-policy==1.13.0




google-cloud-os-config==1.20.0




google-cloud-os-login==2.17.0




google-cloud-pubsub==2.28.0




google-cloud-pubsublite==0.6.1




google-cloud-redis==2.18.0




google-cloud-resource-manager==1.14.1




google-cloud-run==0.10.16




google-cloud-secret-manager==2.23.1




google-cloud-spanner==3.53.0




google-cloud-speech==2.31.0




google-cloud-storage==2.19.0




google-cloud-storage-transfer==1.16.0




google-cloud-tasks==2.19.1




google-cloud-texttospeech==2.25.0




google-cloud-translate==3.20.1




google-cloud-videointelligence==2.16.0




google-cloud-vision==3.10.0




google-cloud-workflows==1.17.0




google-crc32c==1.6.0




google-pasta==0.2.0




google-re2==1.1.20240702




google-resumable-media==2.7.2




googleapis-common-protos==1.69.1




greenlet==3.1.1




grpc-google-iam-v1==0.14.1




grpc-interceptor==0.15.4




grpcio==1.65.5




grpcio-gcp==0.2.2




grpcio-status==1.65.5




gunicorn==23.0.0




h11==0.14.0




h5py==3.13.0




hdfs==2.7.3




httpcore==1.0.7




httplib2==0.22.0




httpx==0.28.1




humanize==4.12.1




hvac==2.3.0




idna==3.10




immutabledict==4.2.1




importlib-metadata==6.11.0




inflection==0.5.1




iniconfig==2.0.0




isodate==0.6.1




itsdangerous==2.2.0




jaraco.classes==3.4.0




jaraco.context==6.0.1




jaraco.functools==4.1.0




jeepney==0.9.0




Jinja2==3.1.6




jmespath==1.0.1




joblib==1.4.2




json-merge-patch==0.2




jsonpickle==3.4.2




jsonschema==4.23.0




jsonschema-specifications==2024.10.1




keras==3.9.0




keyring==25.6.0




keyrings.google-artifactregistry-auth==1.1.2




kombu==5.5.0




kubernetes==31.0.0




kubernetes_asyncio==30.3.1




lazy-object-proxy==1.10.0




leather==0.4.0




libclang==18.1.1




limits==4.2




linkify-it-py==2.0.3




lockfile==0.12.2




looker-sdk==25.4.0




Mako==1.3.9




Markdown==3.7




markdown-it-py==3.0.0




MarkupSafe==3.0.2




marshmallow==3.26.1




marshmallow-oneofschema==3.1.1




marshmallow-sqlalchemy==0.28.2




mashumaro==3.14




mdit-py-plugins==0.4.2




mdurl==0.1.2




methodtools==0.4.7




ml_dtypes==0.5.1




more-itertools==10.6.0




msgpack==1.1.0




multidict==6.1.0




mysql-connector-python==9.2.0




mysqlclient==2.2.7




namex==0.0.8




networkx==3.4.2




numpy==1.26.4




oauth2client==4.1.3




oauthlib==3.2.2




objsize==0.7.1




openlineage-integration-common==1.29.0




openlineage-python==1.29.0




openlineage_sql==1.29.0




opentelemetry-api==1.31.0




opentelemetry-exporter-otlp==1.31.0




opentelemetry-exporter-otlp-proto-common==1.31.0




opentelemetry-exporter-otlp-proto-grpc==1.31.0




opentelemetry-exporter-otlp-proto-http==1.31.0




opentelemetry-proto==1.31.0




opentelemetry-sdk==1.31.0




opentelemetry-semantic-conventions==0.52b0




opt_einsum==3.4.0




optree==0.14.1




ordered-set==4.1.0




orjson==3.10.15




overrides==6.5.0




packaging==24.2




pandas==2.1.4




pandas-gbq==0.28.0




paramiko==3.5.1




parsedatetime==2.6




pathspec==0.12.1




pendulum==3.0.0




pip==23.2.1




pipdeptree==2.23.1




platformdirs==4.3.6




pluggy==1.5.0




prison==0.2.1




prometheus_client==0.21.1




prompt_toolkit==3.0.50




propcache==0.3.0




proto-plus==1.26.1




protobuf==5.29.3




psutil==7.0.0




psycopg2-binary==2.9.10




pyarrow==16.1.0




pyarrow-hotfix==0.6




pyasn1==0.6.1




pyasn1_modules==0.4.0




pycparser==2.22




pydantic==2.10.6




pydantic_core==2.27.2




pydata-google-auth==1.9.1




pydot==1.4.2




Pygments==2.19.1




PyJWT==2.10.1




pymongo==4.11.2




PyMySQL==1.1.1




PyNaCl==1.5.0




pyOpenSSL==25.0.0




pyparsing==3.2.1




pytest==7.4.4




python-daemon==3.1.2




python-dateutil==2.9.0.post0




python-http-client==3.3.7




python-nvd3==0.16.0




python-slugify==8.0.4




pytimeparse==1.1.8




pytz==2025.1




PyYAML==6.0.2




redis==5.2.1




referencing==0.36.2




regex==2024.11.6




requests==2.32.3




requests-oauthlib==2.0.0




requests-toolbelt==1.0.0




rfc3339-validator==0.1.4




rich==13.9.4




rich-argparse==1.7.0




rpds-py==0.23.1




rsa==4.9




scikit-learn==1.6.1




scipy==1.15.2




SecretStorage==3.3.3




sendgrid==6.11.0




setproctitle==1.3.5




setuptools==76.0.0




shapely==2.0.7




six==1.17.0




sniffio==1.3.1




snowplow-tracker==1.1.0




sortedcontainers==2.4.0




SQLAlchemy==1.4.54




sqlalchemy-bigquery==1.13.0




SQLAlchemy-JSONField==1.0.2




sqlalchemy-spanner==1.9.0




SQLAlchemy-Utils==0.41.2




sqlfluff==2.3.3




sqllineage==1.4.8




sqlparse==0.5.3




sshtunnel==0.4.0




starkbank-ecdsa==2.2.0




statsd==4.0.1




tabulate==0.9.0




tblib==3.0.0




tenacity==9.0.0




tensorboard==2.19.0




tensorboard-data-server==0.7.2




tensorflow==2.19.0




tensorflow-io-gcs-filesystem==0.37.1




termcolor==2.5.0




text-unidecode==1.3




threadpoolctl==3.6.0




time-machine==2.16.0




tornado==6.4.2




tqdm==4.67.1




typing_extensions==4.12.2




tzdata==2025.1




uc-micro-py==1.0.3




unicodecsv==0.14.1




universal_pathlib==0.2.6




uritemplate==4.1.1




urllib3==2.3.0




vine==5.1.0




virtualenv==20.28.1




wcwidth==0.2.13




websocket-client==1.8.0




websockets==15.0.1




Werkzeug==2.2.3




wheel==0.45.1




wirerope==1.0.0




wrapt==1.17.2




WTForms==3.1.2




yarl==1.18.3




zipp==3.21.0




zstandard==0.23.0










| 
March 26, 2025 | 
March 26, 2026 | 
No plans | 
| 
|

| 
composer-2.11.5-airflow-2.10.2 | 


3.11.8



| 





Packages







absl-py==2.1.0




agate==1.9.1




aiodebug==2.3.0




aiofiles==23.2.1




aiohappyeyeballs==2.4.6




aiohttp==3.11.12




aiomysql==0.2.0




aiosignal==1.3.2




aiosqlite==0.21.0




alembic==1.14.1




amqp==5.3.1




annotated-types==0.7.0




anyio==4.8.0




apache-airflow==2.10.2+composer




apache-airflow-providers-apache-beam==6.0.0




apache-airflow-providers-celery==3.10.0




apache-airflow-providers-cncf-kubernetes==10.1.0




apache-airflow-providers-common-compat==1.3.0




apache-airflow-providers-common-io==1.5.0




apache-airflow-providers-common-sql==1.21.0




apache-airflow-providers-dbt-cloud==4.0.0




apache-airflow-providers-fab==1.3.0




apache-airflow-providers-ftp==3.12.0




apache-airflow-providers-google==10.26.0




apache-airflow-providers-hashicorp==4.0.0




apache-airflow-providers-http==5.0.0




apache-airflow-providers-imap==3.8.0




apache-airflow-providers-mysql==6.0.0




apache-airflow-providers-openlineage==2.0.0




apache-airflow-providers-postgres==5.14.0




apache-airflow-providers-sendgrid==4.0.0




apache-airflow-providers-smtp==1.9.0




apache-airflow-providers-sqlite==4.0.0




apache-airflow-providers-ssh==4.0.0




apache-airflow-providers-standard==0.0.3




apache-beam==2.63.0




apispec==6.8.1




appdirs==1.4.4




argcomplete==3.5.3




asgiref==3.8.1




astunparse==1.6.3




attrs==25.1.0




babel==2.17.0




backoff==2.2.1




backports.tarfile==1.2.0




bcrypt==4.2.1




billiard==4.2.1




blinker==1.9.0




CacheControl==0.14.2




cachelib==0.9.0




cachetools==5.5.1




cattrs==24.1.2




celery==5.4.0




certifi==2025.1.31




cffi==1.17.1




chardet==5.2.0




charset-normalizer==3.4.1




click==8.1.8




click-didyoumean==0.3.1




click-plugins==1.1.1




click-repl==0.3.0




clickclick==20.10.2




cloudpickle==2.2.1




colorama==0.4.6




colorlog==6.9.0




ConfigUpdater==3.2




connexion==2.14.2




crcmod==1.7




cron-descriptor==1.4.5




croniter==6.0.0




cryptography==44.0.1




daff==1.3.46




db-dtypes==1.4.1




dbt-adapters==1.14.0




dbt-bigquery==1.9.1




dbt-common==1.15.0




dbt-core==1.9.2




dbt-extractor==0.5.1




dbt-semantic-interfaces==0.7.4




decorator==5.1.1




deepdiff==7.0.1




Deprecated==1.2.18




diff_cover==9.2.3




dill==0.3.1.1




distlib==0.3.9




dnspython==2.7.0




docopt==0.6.2




docstring_parser==0.16




durationpy==0.9




email_validator==2.2.0




fastavro==1.10.0




fasteners==0.19




filelock==3.17.0




firebase-admin==6.6.0




Flask==2.2.5




Flask-AppBuilder==4.5.0




Flask-Babel==2.0.0




Flask-Bcrypt==1.0.1




Flask-Caching==2.3.0




Flask-JWT-Extended==4.7.1




Flask-Limiter==3.10.1




Flask-Login==0.6.3




Flask-Session==0.5.0




Flask-SQLAlchemy==2.5.1




Flask-WTF==1.2.2




flatbuffers==25.2.10




flower==2.0.1




frozenlist==1.5.0




fsspec==2025.2.0




gast==0.6.0




gcloud-aio-auth==5.3.2




gcloud-aio-bigquery==7.1.0




gcloud-aio-storage==9.3.0




gcsfs==2025.2.0




google-ads==25.1.0




google-analytics-admin==0.23.4




google-api-core==2.24.1




google-api-python-client==2.161.0




google-apitools==0.5.32




google-auth==2.38.0




google-auth-httplib2==0.2.0




google-auth-oauthlib==1.2.1




google-cloud-access-context-manager==0.2.1




google-cloud-aiplatform==1.81.0




google-cloud-appengine-logging==1.6.0




google-cloud-asset==3.29.0




google-cloud-audit-log==0.3.0




google-cloud-automl==2.16.0




google-cloud-batch==0.17.34




google-cloud-bigquery==3.29.0




google-cloud-bigquery-datatransfer==3.19.0




google-cloud-bigtable==2.28.1




google-cloud-build==3.30.0




google-cloud-common==1.5.0




google-cloud-compute==1.25.0




google-cloud-container==2.56.0




google-cloud-core==2.4.1




google-cloud-datacatalog==3.25.0




google-cloud-datacatalog-lineage==0.3.11




google-cloud-datacatalog-lineage-producer-client==0.2.2




google-cloud-dataflow-client==0.8.16




google-cloud-dataform==0.5.15




google-cloud-dataplex==2.7.0




google-cloud-dataproc==5.17.0




google-cloud-dataproc-metastore==1.18.0




google-cloud-datastore==2.20.2




google-cloud-dlp==3.27.0




google-cloud-documentai==3.2.0




google-cloud-filestore==1.12.0




google-cloud-firestore==2.20.0




google-cloud-kms==3.3.0




google-cloud-language==2.17.0




google-cloud-logging==3.11.4




google-cloud-memcache==1.12.0




google-cloud-monitoring==2.27.0




google-cloud-orchestration-airflow==1.17.0




google-cloud-org-policy==1.13.0




google-cloud-os-config==1.20.0




google-cloud-os-login==2.17.0




google-cloud-pubsub==2.28.0




google-cloud-pubsublite==0.6.1




google-cloud-redis==2.17.0




google-cloud-resource-manager==1.14.0




google-cloud-run==0.10.15




google-cloud-secret-manager==2.23.0




google-cloud-spanner==3.51.0




google-cloud-speech==2.31.0




google-cloud-storage==2.19.0




google-cloud-storage-transfer==1.16.0




google-cloud-tasks==2.19.0




google-cloud-texttospeech==2.25.0




google-cloud-translate==3.20.0




google-cloud-videointelligence==2.16.0




google-cloud-vision==3.10.0




google-cloud-workflows==1.17.0




google-crc32c==1.6.0




google-pasta==0.2.0




google-re2==1.1.20240702




google-resumable-media==2.7.2




googleapis-common-protos==1.67.0




greenlet==3.1.1




grpc-google-iam-v1==0.14.0




grpc-interceptor==0.15.4




grpcio==1.65.5




grpcio-gcp==0.2.2




grpcio-status==1.65.5




gunicorn==23.0.0




h11==0.14.0




h5py==3.13.0




hdfs==2.7.3




httpcore==1.0.7




httplib2==0.22.0




httpx==0.28.1




humanize==4.12.1




hvac==2.3.0




idna==3.10




immutabledict==4.2.1




importlib-metadata==6.11.0




inflection==0.5.1




iniconfig==2.0.0




isodate==0.6.1




itsdangerous==2.2.0




jaraco.classes==3.4.0




jaraco.context==6.0.1




jaraco.functools==4.1.0




jeepney==0.8.0




Jinja2==3.1.5




jmespath==1.0.1




joblib==1.4.2




json-merge-patch==0.2




jsonpickle==3.4.2




jsonschema==4.23.0




jsonschema-specifications==2024.10.1




keras==3.8.0




keyring==25.6.0




keyrings.google-artifactregistry-auth==1.1.2




kombu==5.4.2




kubernetes==31.0.0




kubernetes_asyncio==30.3.1




lazy-object-proxy==1.10.0




leather==0.4.0




libclang==18.1.1




limits==4.0.1




linkify-it-py==2.0.3




lockfile==0.12.2




looker-sdk==25.2.0




Mako==1.3.9




Markdown==3.7




markdown-it-py==3.0.0




MarkupSafe==3.0.2




marshmallow==3.26.1




marshmallow-oneofschema==3.1.1




marshmallow-sqlalchemy==0.28.2




mashumaro==3.14




mdit-py-plugins==0.4.2




mdurl==0.1.2




methodtools==0.4.7




ml-dtypes==0.4.1




more-itertools==10.6.0




msgpack==1.1.0




multidict==6.1.0




mysql-connector-python==9.2.0




mysqlclient==2.2.7




namex==0.0.8




networkx==3.4.2




numpy==1.26.4




oauth2client==4.1.3




oauthlib==3.2.2




objsize==0.7.1




openlineage-integration-common==1.28.0




openlineage-python==1.28.0




openlineage_sql==1.28.0




opentelemetry-api==1.30.0




opentelemetry-exporter-otlp==1.30.0




opentelemetry-exporter-otlp-proto-common==1.30.0




opentelemetry-exporter-otlp-proto-grpc==1.30.0




opentelemetry-exporter-otlp-proto-http==1.30.0




opentelemetry-proto==1.30.0




opentelemetry-sdk==1.30.0




opentelemetry-semantic-conventions==0.51b0




opt_einsum==3.4.0




optree==0.14.0




ordered-set==4.1.0




orjson==3.10.15




overrides==6.5.0




packaging==24.2




pandas==2.1.4




pandas-gbq==0.27.0




paramiko==3.5.1




parsedatetime==2.6




pathspec==0.12.1




pendulum==3.0.0




pip==23.2.1




pipdeptree==2.23.1




platformdirs==4.3.6




pluggy==1.5.0




prison==0.2.1




prometheus_client==0.21.1




prompt_toolkit==3.0.50




propcache==0.2.1




proto-plus==1.26.0




protobuf==5.29.3




psutil==7.0.0




psycopg2-binary==2.9.10




pyarrow==16.1.0




pyarrow-hotfix==0.6




pyasn1==0.6.1




pyasn1_modules==0.4.0




pycparser==2.22




pydantic==2.10.6




pydantic_core==2.27.2




pydata-google-auth==1.9.1




pydot==1.4.2




Pygments==2.19.1




PyJWT==2.10.1




pymongo==4.11.1




PyMySQL==1.1.1




PyNaCl==1.5.0




pyOpenSSL==25.0.0




pyparsing==3.2.1




pytest==8.3.4




python-daemon==3.1.2




python-dateutil==2.9.0.post0




python-http-client==3.3.7




python-nvd3==0.16.0




python-slugify==8.0.4




pytimeparse==1.1.8




pytz==2025.1




PyYAML==6.0.2




redis==5.2.1




referencing==0.36.2




regex==2024.11.6




requests==2.32.3




requests-oauthlib==2.0.0




requests-toolbelt==1.0.0




rfc3339-validator==0.1.4




rich==13.9.4




rich-argparse==1.7.0




rpds-py==0.22.3




rsa==4.9




scikit-learn==1.6.1




scipy==1.15.2




SecretStorage==3.3.3




sendgrid==6.11.0




setproctitle==1.3.4




setuptools==75.8.0




shapely==2.0.7




six==1.17.0




sniffio==1.3.1




snowplow-tracker==1.0.4




sortedcontainers==2.4.0




SQLAlchemy==1.4.54




sqlalchemy-bigquery==1.12.1




SQLAlchemy-JSONField==1.0.2




sqlalchemy-spanner==1.8.0




SQLAlchemy-Utils==0.41.2




sqlfluff==2.3.3




sqllineage==1.4.8




sqlparse==0.5.3




sshtunnel==0.4.0




starkbank-ecdsa==2.2.0




statsd==4.0.1




tabulate==0.9.0




tblib==3.0.0




tenacity==9.0.0




tensorboard==2.18.0




tensorboard-data-server==0.7.2




tensorflow==2.18.0




tensorflow-io-gcs-filesystem==0.37.1




termcolor==2.5.0




text-unidecode==1.3




threadpoolctl==3.5.0




time-machine==2.16.0




tornado==6.4.2




tqdm==4.67.1




types-requests==2.32.0.20241016




typing_extensions==4.12.2




tzdata==2025.1




uc-micro-py==1.0.3




unicodecsv==0.14.1




universal_pathlib==0.2.6




uritemplate==4.1.1




urllib3==2.3.0




vine==5.1.0




virtualenv==20.28.1




wcwidth==0.2.13




websocket-client==1.8.0




websockets==15.0




Werkzeug==2.2.3




wheel==0.45.1




wirerope==1.0.0




wrapt==1.17.2




WTForms==3.1.2




yarl==1.18.3




zipp==3.21.0




zstandard==0.23.0










| 
March 11, 2025 | 
March 11, 2026 | 
No plans | 
| 
|

| 
composer-2.11.5-airflow-2.9.3 | 


3.11.8



| 





Packages







absl-py==2.1.0




agate==1.9.1




aiodebug==2.3.0




aiofiles==23.2.1




aiohappyeyeballs==2.4.6




aiohttp==3.11.12




aiomysql==0.2.0




aiosignal==1.3.2




aiosqlite==0.21.0




alembic==1.14.1




amqp==5.3.1




annotated-types==0.7.0




anyio==4.8.0




apache-airflow==2.9.3+composer




apache-airflow-providers-apache-beam==6.0.0




apache-airflow-providers-celery==3.10.0




apache-airflow-providers-cncf-kubernetes==10.1.0




apache-airflow-providers-common-compat==1.3.0




apache-airflow-providers-common-io==1.5.0




apache-airflow-providers-common-sql==1.21.0




apache-airflow-providers-dbt-cloud==4.0.0




apache-airflow-providers-fab==1.2.2




apache-airflow-providers-ftp==3.12.0




apache-airflow-providers-google==10.26.0




apache-airflow-providers-hashicorp==4.0.0




apache-airflow-providers-http==5.0.0




apache-airflow-providers-imap==3.8.0




apache-airflow-providers-mysql==6.0.0




apache-airflow-providers-openlineage==2.0.0




apache-airflow-providers-postgres==5.14.0




apache-airflow-providers-sendgrid==4.0.0




apache-airflow-providers-smtp==1.9.0




apache-airflow-providers-sqlite==4.0.0




apache-airflow-providers-ssh==4.0.0




apache-airflow-providers-standard==0.0.3




apache-beam==2.63.0




apispec==6.8.1




appdirs==1.4.4




argcomplete==3.5.3




asgiref==3.8.1




astunparse==1.6.3




attrs==25.1.0




babel==2.17.0




backoff==2.2.1




backports.tarfile==1.2.0




bcrypt==4.2.1




billiard==4.2.1




blinker==1.9.0




CacheControl==0.14.2




cachelib==0.9.0




cachetools==5.5.1




cattrs==24.1.2




celery==5.4.0




certifi==2025.1.31




cffi==1.17.1




chardet==5.2.0




charset-normalizer==3.4.1




click==8.1.8




click-didyoumean==0.3.1




click-plugins==1.1.1




click-repl==0.3.0




clickclick==20.10.2




cloudpickle==2.2.1




colorama==0.4.6




colorlog==4.8.0




ConfigUpdater==3.2




connexion==2.14.2




crcmod==1.7




cron-descriptor==1.4.5




croniter==6.0.0




cryptography==44.0.1




daff==1.3.46




db-dtypes==1.4.1




dbt-adapters==1.14.0




dbt-bigquery==1.9.1




dbt-common==1.15.0




dbt-core==1.9.2




dbt-extractor==0.5.1




dbt-semantic-interfaces==0.7.4




decorator==5.1.1




deepdiff==7.0.1




Deprecated==1.2.18




diff_cover==9.2.3




dill==0.3.1.1




distlib==0.3.9




dnspython==2.7.0




docopt==0.6.2




docstring_parser==0.16




durationpy==0.9




email_validator==2.2.0




fastavro==1.10.0




fasteners==0.19




filelock==3.17.0




firebase-admin==6.6.0




Flask==2.2.5




Flask-AppBuilder==4.5.0




Flask-Babel==2.0.0




Flask-Bcrypt==1.0.1




Flask-Caching==2.3.0




Flask-JWT-Extended==4.7.1




Flask-Limiter==3.10.1




Flask-Login==0.6.3




Flask-Session==0.5.0




Flask-SQLAlchemy==2.5.1




Flask-WTF==1.2.2




flatbuffers==25.2.10




flower==2.0.1




frozenlist==1.5.0




fsspec==2025.2.0




gast==0.6.0




gcloud-aio-auth==5.3.2




gcloud-aio-bigquery==7.1.0




gcloud-aio-storage==9.3.0




gcsfs==2025.2.0




google-ads==25.1.0




google-analytics-admin==0.23.4




google-api-core==2.24.1




google-api-python-client==2.161.0




google-apitools==0.5.32




google-auth==2.38.0




google-auth-httplib2==0.2.0




google-auth-oauthlib==1.2.1




google-cloud-access-context-manager==0.2.1




google-cloud-aiplatform==1.81.0




google-cloud-appengine-logging==1.6.0




google-cloud-asset==3.29.0




google-cloud-audit-log==0.3.0




google-cloud-automl==2.16.0




google-cloud-batch==0.17.34




google-cloud-bigquery==3.29.0




google-cloud-bigquery-datatransfer==3.19.0




google-cloud-bigtable==2.28.1




google-cloud-build==3.30.0




google-cloud-common==1.5.0




google-cloud-compute==1.25.0




google-cloud-container==2.56.0




google-cloud-core==2.4.1




google-cloud-datacatalog==3.25.0




google-cloud-datacatalog-lineage==0.3.11




google-cloud-datacatalog-lineage-producer-client==0.2.2




google-cloud-dataflow-client==0.8.16




google-cloud-dataform==0.5.15




google-cloud-dataplex==2.7.0




google-cloud-dataproc==5.17.0




google-cloud-dataproc-metastore==1.18.0




google-cloud-datastore==2.20.2




google-cloud-dlp==3.27.0




google-cloud-documentai==3.2.0




google-cloud-filestore==1.12.0




google-cloud-firestore==2.20.0




google-cloud-kms==3.3.0




google-cloud-language==2.17.0




google-cloud-logging==3.11.4




google-cloud-memcache==1.12.0




google-cloud-monitoring==2.27.0




google-cloud-orchestration-airflow==1.17.0




google-cloud-org-policy==1.13.0




google-cloud-os-config==1.20.0




google-cloud-os-login==2.17.0




google-cloud-pubsub==2.28.0




google-cloud-pubsublite==0.6.1




google-cloud-redis==2.17.0




google-cloud-resource-manager==1.14.0




google-cloud-run==0.10.15




google-cloud-secret-manager==2.23.0




google-cloud-spanner==3.51.0




google-cloud-speech==2.31.0




google-cloud-storage==2.19.0




google-cloud-storage-transfer==1.16.0




google-cloud-tasks==2.19.0




google-cloud-texttospeech==2.25.0




google-cloud-translate==3.20.0




google-cloud-videointelligence==2.16.0




google-cloud-vision==3.10.0




google-cloud-workflows==1.17.0




google-crc32c==1.6.0




google-pasta==0.2.0




google-re2==1.1.20240702




google-resumable-media==2.7.2




googleapis-common-protos==1.67.0




greenlet==3.1.1




grpc-google-iam-v1==0.14.0




grpc-interceptor==0.15.4




grpcio==1.65.5




grpcio-gcp==0.2.2




grpcio-status==1.65.5




gunicorn==23.0.0




h11==0.14.0




h5py==3.13.0




hdfs==2.7.3




httpcore==1.0.7




httplib2==0.22.0




httpx==0.28.1




humanize==4.12.1




hvac==2.3.0




idna==3.10




immutabledict==4.2.1




importlib-metadata==6.11.0




inflection==0.5.1




iniconfig==2.0.0




isodate==0.6.1




itsdangerous==2.2.0




jaraco.classes==3.4.0




jaraco.context==6.0.1




jaraco.functools==4.1.0




jeepney==0.8.0




Jinja2==3.1.5




jmespath==1.0.1




joblib==1.4.2




json-merge-patch==0.2




jsonpickle==3.4.2




jsonschema==4.23.0




jsonschema-specifications==2024.10.1




keras==3.8.0




keyring==25.6.0




keyrings.google-artifactregistry-auth==1.1.2




kombu==5.4.2




kubernetes==31.0.0




kubernetes_asyncio==30.3.1




lazy-object-proxy==1.10.0




leather==0.4.0




libclang==18.1.1




limits==4.0.1




linkify-it-py==2.0.3




lockfile==0.12.2




looker-sdk==25.2.0




Mako==1.3.9




Markdown==3.7




markdown-it-py==3.0.0




MarkupSafe==3.0.2




marshmallow==3.26.1




marshmallow-oneofschema==3.1.1




marshmallow-sqlalchemy==0.28.2




mashumaro==3.14




mdit-py-plugins==0.4.2




mdurl==0.1.2




methodtools==0.4.7




ml-dtypes==0.4.1




more-itertools==10.6.0




msgpack==1.1.0




multidict==6.1.0




mysql-connector-python==9.2.0




mysqlclient==2.2.7




namex==0.0.8




networkx==3.4.2




numpy==1.26.4




oauth2client==4.1.3




oauthlib==3.2.2




objsize==0.7.1




openlineage-integration-common==1.28.0




openlineage-python==1.28.0




openlineage_sql==1.28.0




opentelemetry-api==1.30.0




opentelemetry-exporter-otlp==1.30.0




opentelemetry-exporter-otlp-proto-common==1.30.0




opentelemetry-exporter-otlp-proto-grpc==1.30.0




opentelemetry-exporter-otlp-proto-http==1.30.0




opentelemetry-proto==1.30.0




opentelemetry-sdk==1.30.0




opentelemetry-semantic-conventions==0.51b0




opt_einsum==3.4.0




optree==0.14.0




ordered-set==4.1.0




orjson==3.10.15




overrides==6.5.0




packaging==24.2




pandas==2.1.4




pandas-gbq==0.27.0




paramiko==3.5.1




parsedatetime==2.6




pathspec==0.12.1




pendulum==3.0.0




pip==23.2.1




pipdeptree==2.23.1




platformdirs==4.3.6




pluggy==1.5.0




prison==0.2.1




prometheus_client==0.21.1




prompt_toolkit==3.0.50




propcache==0.2.1




proto-plus==1.26.0




protobuf==5.29.3




psutil==7.0.0




psycopg2-binary==2.9.10




pyarrow==16.1.0




pyarrow-hotfix==0.6




pyasn1==0.6.1




pyasn1_modules==0.4.0




pycparser==2.22




pydantic==2.10.6




pydantic_core==2.27.2




pydata-google-auth==1.9.1




pydot==1.4.2




Pygments==2.19.1




PyJWT==2.10.1




pymongo==4.11.1




PyMySQL==1.1.1




PyNaCl==1.5.0




pyOpenSSL==25.0.0




pyparsing==3.2.1




pytest==7.4.4




python-daemon==3.1.2




python-dateutil==2.9.0.post0




python-http-client==3.3.7




python-nvd3==0.16.0




python-slugify==8.0.4




pytimeparse==1.1.8




pytz==2025.1




PyYAML==6.0.2




redis==5.2.1




referencing==0.36.2




regex==2024.11.6




requests==2.32.3




requests-oauthlib==2.0.0




requests-toolbelt==1.0.0




rfc3339-validator==0.1.4




rich==13.9.4




rich-argparse==1.7.0




rpds-py==0.22.3




rsa==4.9




scikit-learn==1.6.1




scipy==1.15.2




SecretStorage==3.3.3




sendgrid==6.11.0




setproctitle==1.3.4




setuptools==75.8.0




shapely==2.0.7




six==1.17.0




sniffio==1.3.1




snowplow-tracker==1.0.4




sortedcontainers==2.4.0




SQLAlchemy==1.4.54




sqlalchemy-bigquery==1.12.1




SQLAlchemy-JSONField==1.0.2




sqlalchemy-spanner==1.8.0




SQLAlchemy-Utils==0.41.2




sqlfluff==2.3.3




sqllineage==1.4.8




sqlparse==0.5.3




sshtunnel==0.4.0




starkbank-ecdsa==2.2.0




statsd==4.0.1




tabulate==0.9.0




tblib==3.0.0




tenacity==9.0.0




tensorboard==2.18.0




tensorboard-data-server==0.7.2




tensorflow==2.18.0




tensorflow-io-gcs-filesystem==0.37.1




termcolor==2.5.0




text-unidecode==1.3




threadpoolctl==3.5.0




time-machine==2.16.0




tornado==6.4.2




tqdm==4.67.1




types-requests==2.32.0.20241016




typing_extensions==4.12.2




tzdata==2025.1




uc-micro-py==1.0.3




unicodecsv==0.14.1




universal_pathlib==0.2.6




uritemplate==4.1.1




urllib3==2.3.0




vine==5.1.0




virtualenv==20.28.1




wcwidth==0.2.13




websocket-client==1.8.0




websockets==15.0




Werkzeug==2.2.3




wheel==0.45.1




wirerope==1.0.0




wrapt==1.17.2




WTForms==3.1.2




yarl==1.18.3




zipp==3.21.0




zstandard==0.23.0










| 
March 11, 2025 | 
March 11, 2026 | 
No plans | 
| 
|

| 
composer-2.11.4-airflow-2.10.2 | 


3.11.8



| 





Packages







absl-py==2.1.0




agate==1.9.1




aiodebug==2.3.0




aiofiles==23.2.1




aiohappyeyeballs==2.4.6




aiohttp==3.11.12




aiomysql==0.2.0




aiosignal==1.3.2




aiosqlite==0.21.0




alembic==1.14.1




amqp==5.3.1




annotated-types==0.7.0




anyio==4.8.0




apache-airflow==2.10.2+composer




apache-airflow-providers-apache-beam==6.0.0




apache-airflow-providers-celery==3.10.0




apache-airflow-providers-cncf-kubernetes==10.1.0




apache-airflow-providers-common-compat==1.3.0




apache-airflow-providers-common-io==1.5.0




apache-airflow-providers-common-sql==1.21.0




apache-airflow-providers-dbt-cloud==4.0.0




apache-airflow-providers-fab==1.3.0




apache-airflow-providers-ftp==3.12.0




apache-airflow-providers-google==10.26.0




apache-airflow-providers-hashicorp==4.0.0




apache-airflow-providers-http==5.0.0




apache-airflow-providers-imap==3.8.0




apache-airflow-providers-mysql==6.0.0




apache-airflow-providers-openlineage==2.0.0




apache-airflow-providers-postgres==5.14.0




apache-airflow-providers-sendgrid==4.0.0




apache-airflow-providers-smtp==1.9.0




apache-airflow-providers-sqlite==4.0.0




apache-airflow-providers-ssh==4.0.0




apache-airflow-providers-standard==0.0.3




apache-beam==2.63.0




apispec==6.8.1




appdirs==1.4.4




argcomplete==3.5.3




asgiref==3.8.1




astunparse==1.6.3




attrs==25.1.0




babel==2.17.0




backoff==2.2.1




backports.tarfile==1.2.0




bcrypt==4.2.1




billiard==4.2.1




blinker==1.9.0




CacheControl==0.14.2




cachelib==0.9.0




cachetools==5.5.1




cattrs==24.1.2




celery==5.4.0




certifi==2025.1.31




cffi==1.17.1




chardet==5.2.0




charset-normalizer==3.4.1




click==8.1.8




click-didyoumean==0.3.1




click-plugins==1.1.1




click-repl==0.3.0




clickclick==20.10.2




cloudpickle==2.2.1




colorama==0.4.6




colorlog==6.9.0




ConfigUpdater==3.2




connexion==2.14.2




crcmod==1.7




cron-descriptor==1.4.5




croniter==6.0.0




cryptography==44.0.1




daff==1.3.46




db-dtypes==1.4.1




dbt-adapters==1.14.0




dbt-bigquery==1.9.1




dbt-common==1.15.0




dbt-core==1.9.2




dbt-extractor==0.5.1




dbt-semantic-interfaces==0.7.4




decorator==5.1.1




deepdiff==7.0.1




Deprecated==1.2.18




diff_cover==9.2.3




dill==0.3.1.1




distlib==0.3.9




dnspython==2.7.0




docopt==0.6.2




docstring_parser==0.16




durationpy==0.9




email_validator==2.2.0




fastavro==1.10.0




fasteners==0.19




filelock==3.17.0




firebase-admin==6.6.0




Flask==2.2.5




Flask-AppBuilder==4.5.0




Flask-Babel==2.0.0




Flask-Bcrypt==1.0.1




Flask-Caching==2.3.0




Flask-JWT-Extended==4.7.1




Flask-Limiter==3.10.1




Flask-Login==0.6.3




Flask-Session==0.5.0




Flask-SQLAlchemy==2.5.1




Flask-WTF==1.2.2




flatbuffers==25.2.10




flower==2.0.1




frozenlist==1.5.0




fsspec==2025.2.0




gast==0.6.0




gcloud-aio-auth==5.3.2




gcloud-aio-bigquery==7.1.0




gcloud-aio-storage==9.3.0




gcsfs==2025.2.0




google-ads==25.1.0




google-analytics-admin==0.23.4




google-api-core==2.24.1




google-api-python-client==2.161.0




google-apitools==0.5.32




google-auth==2.38.0




google-auth-httplib2==0.2.0




google-auth-oauthlib==1.2.1




google-cloud-access-context-manager==0.2.1




google-cloud-aiplatform==1.81.0




google-cloud-appengine-logging==1.6.0




google-cloud-asset==3.29.0




google-cloud-audit-log==0.3.0




google-cloud-automl==2.16.0




google-cloud-batch==0.17.34




google-cloud-bigquery==3.29.0




google-cloud-bigquery-datatransfer==3.19.0




google-cloud-bigtable==2.28.1




google-cloud-build==3.30.0




google-cloud-common==1.5.0




google-cloud-compute==1.25.0




google-cloud-container==2.56.0




google-cloud-core==2.4.1




google-cloud-datacatalog==3.25.0




google-cloud-datacatalog-lineage==0.3.11




google-cloud-datacatalog-lineage-producer-client==0.2.2




google-cloud-dataflow-client==0.8.16




google-cloud-dataform==0.5.15




google-cloud-dataplex==2.7.0




google-cloud-dataproc==5.17.0




google-cloud-dataproc-metastore==1.18.0




google-cloud-datastore==2.20.2




google-cloud-dlp==3.27.0




google-cloud-documentai==3.2.0




google-cloud-filestore==1.12.0




google-cloud-firestore==2.20.0




google-cloud-kms==3.3.0




google-cloud-language==2.17.0




google-cloud-logging==3.11.4




google-cloud-memcache==1.12.0




google-cloud-monitoring==2.27.0




google-cloud-orchestration-airflow==1.17.0




google-cloud-org-policy==1.13.0




google-cloud-os-config==1.20.0




google-cloud-os-login==2.17.0




google-cloud-pubsub==2.28.0




google-cloud-pubsublite==0.6.1




google-cloud-redis==2.17.0




google-cloud-resource-manager==1.14.0




google-cloud-run==0.10.15




google-cloud-secret-manager==2.23.0




google-cloud-spanner==3.51.0




google-cloud-speech==2.31.0




google-cloud-storage==2.19.0




google-cloud-storage-transfer==1.16.0




google-cloud-tasks==2.19.0




google-cloud-texttospeech==2.25.0




google-cloud-translate==3.20.0




google-cloud-videointelligence==2.16.0




google-cloud-vision==3.10.0




google-cloud-workflows==1.17.0




google-crc32c==1.6.0




google-pasta==0.2.0




google-re2==1.1.20240702




google-resumable-media==2.7.2




googleapis-common-protos==1.67.0




greenlet==3.1.1




grpc-google-iam-v1==0.14.0




grpc-interceptor==0.15.4




grpcio==1.65.5




grpcio-gcp==0.2.2




grpcio-status==1.65.5




gunicorn==23.0.0




h11==0.14.0




h5py==3.13.0




hdfs==2.7.3




httpcore==1.0.7




httplib2==0.22.0




httpx==0.28.1




humanize==4.12.1




hvac==2.3.0




idna==3.10




immutabledict==4.2.1




importlib-metadata==6.11.0




inflection==0.5.1




iniconfig==2.0.0




isodate==0.6.1




itsdangerous==2.2.0




jaraco.classes==3.4.0




jaraco.context==6.0.1




jaraco.functools==4.1.0




jeepney==0.8.0




Jinja2==3.1.5




jmespath==1.0.1




joblib==1.4.2




json-merge-patch==0.2




jsonpickle==3.4.2




jsonschema==4.23.0




jsonschema-specifications==2024.10.1




keras==3.8.0




keyring==25.6.0




keyrings.google-artifactregistry-auth==1.1.2




kombu==5.4.2




kubernetes==31.0.0




kubernetes_asyncio==30.3.1




lazy-object-proxy==1.10.0




leather==0.4.0




libclang==18.1.1




limits==4.0.1




linkify-it-py==2.0.3




lockfile==0.12.2




looker-sdk==25.2.0




Mako==1.3.9




Markdown==3.7




markdown-it-py==3.0.0




MarkupSafe==3.0.2




marshmallow==3.26.1




marshmallow-oneofschema==3.1.1




marshmallow-sqlalchemy==0.28.2




mashumaro==3.14




mdit-py-plugins==0.4.2




mdurl==0.1.2




methodtools==0.4.7




ml-dtypes==0.4.1




more-itertools==10.6.0




msgpack==1.1.0




multidict==6.1.0




mysql-connector-python==9.2.0




mysqlclient==2.2.7




namex==0.0.8




networkx==3.4.2




numpy==1.26.4




oauth2client==4.1.3




oauthlib==3.2.2




objsize==0.7.1




openlineage-integration-common==1.28.0




openlineage-python==1.28.0




openlineage_sql==1.28.0




opentelemetry-api==1.30.0




opentelemetry-exporter-otlp==1.30.0




opentelemetry-exporter-otlp-proto-common==1.30.0




opentelemetry-exporter-otlp-proto-grpc==1.30.0




opentelemetry-exporter-otlp-proto-http==1.30.0




opentelemetry-proto==1.30.0




opentelemetry-sdk==1.30.0




opentelemetry-semantic-conventions==0.51b0




opt_einsum==3.4.0




optree==0.14.0




ordered-set==4.1.0




orjson==3.10.15




overrides==6.5.0




packaging==24.2




pandas==2.1.4




pandas-gbq==0.27.0




paramiko==3.5.1




parsedatetime==2.6




pathspec==0.12.1




pendulum==3.0.0




pip==23.2.1




pipdeptree==2.23.1




platformdirs==4.3.6




pluggy==1.5.0




prison==0.2.1




prometheus_client==0.21.1




prompt_toolkit==3.0.50




propcache==0.2.1




proto-plus==1.26.0




protobuf==5.29.3




psutil==7.0.0




psycopg2-binary==2.9.10




pyarrow==16.1.0




pyarrow-hotfix==0.6




pyasn1==0.6.1




pyasn1_modules==0.4.0




pycparser==2.22




pydantic==2.10.6




pydantic_core==2.27.2




pydata-google-auth==1.9.1




pydot==1.4.2




Pygments==2.19.1




PyJWT==2.10.1




pymongo==4.11.1




PyMySQL==1.1.1




PyNaCl==1.5.0




pyOpenSSL==25.0.0




pyparsing==3.2.1




pytest==8.3.4




python-daemon==3.1.2




python-dateutil==2.9.0.post0




python-http-client==3.3.7




python-nvd3==0.16.0




python-slugify==8.0.4




pytimeparse==1.1.8




pytz==2025.1




PyYAML==6.0.2




redis==5.2.1




referencing==0.36.2




regex==2024.11.6




requests==2.32.3




requests-oauthlib==2.0.0




requests-toolbelt==1.0.0




rfc3339-validator==0.1.4




rich==13.9.4




rich-argparse==1.7.0




rpds-py==0.22.3




rsa==4.9




scikit-learn==1.6.1




scipy==1.15.2




SecretStorage==3.3.3




sendgrid==6.11.0




setproctitle==1.3.4




setuptools==75.8.0




shapely==2.0.7




six==1.17.0




sniffio==1.3.1




snowplow-tracker==1.0.4




sortedcontainers==2.4.0




SQLAlchemy==1.4.54




sqlalchemy-bigquery==1.12.1




SQLAlchemy-JSONField==1.0.2




sqlalchemy-spanner==1.8.0




SQLAlchemy-Utils==0.41.2




sqlfluff==2.3.3




sqllineage==1.4.8




sqlparse==0.5.3




sshtunnel==0.4.0




starkbank-ecdsa==2.2.0




statsd==4.0.1




tabulate==0.9.0




tblib==3.0.0




tenacity==9.0.0




tensorboard==2.18.0




tensorboard-data-server==0.7.2




tensorflow==2.18.0




tensorflow-io-gcs-filesystem==0.37.1




termcolor==2.5.0




text-unidecode==1.3




threadpoolctl==3.5.0




time-machine==2.16.0




tornado==6.4.2




tqdm==4.67.1




types-requests==2.32.0.20241016




typing_extensions==4.12.2




tzdata==2025.1




uc-micro-py==1.0.3




unicodecsv==0.14.1




universal_pathlib==0.2.6




uritemplate==4.1.1




urllib3==2.3.0




vine==5.1.0




virtualenv==20.28.1




wcwidth==0.2.13




websocket-client==1.8.0




websockets==15.0




Werkzeug==2.2.3




wheel==0.45.1




wirerope==1.0.0




wrapt==1.17.2




WTForms==3.1.2




yarl==1.18.3




zipp==3.21.0




zstandard==0.23.0










| 
March 05, 2025 | 
March 05, 2026 | 
No plans | 
| 
|

| 
composer-2.11.4-airflow-2.9.3 | 


3.11.8



| 





Packages







absl-py==2.1.0




agate==1.9.1




aiodebug==2.3.0




aiofiles==23.2.1




aiohappyeyeballs==2.4.6




aiohttp==3.11.12




aiomysql==0.2.0




aiosignal==1.3.2




aiosqlite==0.21.0




alembic==1.14.1




amqp==5.3.1




annotated-types==0.7.0




anyio==4.8.0




apache-airflow==2.9.3+composer




apache-airflow-providers-apache-beam==6.0.0




apache-airflow-providers-celery==3.10.0




apache-airflow-providers-cncf-kubernetes==10.1.0




apache-airflow-providers-common-compat==1.3.0




apache-airflow-providers-common-io==1.5.0




apache-airflow-providers-common-sql==1.21.0




apache-airflow-providers-dbt-cloud==4.0.0




apache-airflow-providers-fab==1.2.2




apache-airflow-providers-ftp==3.12.0




apache-airflow-providers-google==10.26.0




apache-airflow-providers-hashicorp==4.0.0




apache-airflow-providers-http==5.0.0




apache-airflow-providers-imap==3.8.0




apache-airflow-providers-mysql==6.0.0




apache-airflow-providers-openlineage==2.0.0




apache-airflow-providers-postgres==5.14.0




apache-airflow-providers-sendgrid==4.0.0




apache-airflow-providers-smtp==1.9.0




apache-airflow-providers-sqlite==4.0.0




apache-airflow-providers-ssh==4.0.0




apache-airflow-providers-standard==0.0.3




apache-beam==2.63.0




apispec==6.8.1




appdirs==1.4.4




argcomplete==3.5.3




asgiref==3.8.1




astunparse==1.6.3




attrs==25.1.0




babel==2.17.0




backoff==2.2.1




backports.tarfile==1.2.0




bcrypt==4.2.1




billiard==4.2.1




blinker==1.9.0




CacheControl==0.14.2




cachelib==0.9.0




cachetools==5.5.1




cattrs==24.1.2




celery==5.4.0




certifi==2025.1.31




cffi==1.17.1




chardet==5.2.0




charset-normalizer==3.4.1




click==8.1.8




click-didyoumean==0.3.1




click-plugins==1.1.1




click-repl==0.3.0




clickclick==20.10.2




cloudpickle==2.2.1




colorama==0.4.6




colorlog==4.8.0




ConfigUpdater==3.2




connexion==2.14.2




crcmod==1.7




cron-descriptor==1.4.5




croniter==6.0.0




cryptography==44.0.1




daff==1.3.46




db-dtypes==1.4.1




dbt-adapters==1.14.0




dbt-bigquery==1.9.1




dbt-common==1.15.0




dbt-core==1.9.2




dbt-extractor==0.5.1




dbt-semantic-interfaces==0.7.4




decorator==5.1.1




deepdiff==7.0.1




Deprecated==1.2.18




diff_cover==9.2.3




dill==0.3.1.1




distlib==0.3.9




dnspython==2.7.0




docopt==0.6.2




docstring_parser==0.16




durationpy==0.9




email_validator==2.2.0




fastavro==1.10.0




fasteners==0.19




filelock==3.17.0




firebase-admin==6.6.0




Flask==2.2.5




Flask-AppBuilder==4.5.0




Flask-Babel==2.0.0




Flask-Bcrypt==1.0.1




Flask-Caching==2.3.0




Flask-JWT-Extended==4.7.1




Flask-Limiter==3.10.1




Flask-Login==0.6.3




Flask-Session==0.5.0




Flask-SQLAlchemy==2.5.1




Flask-WTF==1.2.2




flatbuffers==25.2.10




flower==2.0.1




frozenlist==1.5.0




fsspec==2025.2.0




gast==0.6.0




gcloud-aio-auth==5.3.2




gcloud-aio-bigquery==7.1.0




gcloud-aio-storage==9.3.0




gcsfs==2025.2.0




google-ads==25.1.0




google-analytics-admin==0.23.4




google-api-core==2.24.1




google-api-python-client==2.161.0




google-apitools==0.5.32




google-auth==2.38.0




google-auth-httplib2==0.2.0




google-auth-oauthlib==1.2.1




google-cloud-access-context-manager==0.2.1




google-cloud-aiplatform==1.81.0




google-cloud-appengine-logging==1.6.0




google-cloud-asset==3.29.0




google-cloud-audit-log==0.3.0




google-cloud-automl==2.16.0




google-cloud-batch==0.17.34




google-cloud-bigquery==3.29.0




google-cloud-bigquery-datatransfer==3.19.0




google-cloud-bigtable==2.28.1




google-cloud-build==3.30.0




google-cloud-common==1.5.0




google-cloud-compute==1.25.0




google-cloud-container==2.56.0




google-cloud-core==2.4.1




google-cloud-datacatalog==3.25.0




google-cloud-datacatalog-lineage==0.3.11




google-cloud-datacatalog-lineage-producer-client==0.2.2




google-cloud-dataflow-client==0.8.16




google-cloud-dataform==0.5.15




google-cloud-dataplex==2.7.0




google-cloud-dataproc==5.17.0




google-cloud-dataproc-metastore==1.18.0




google-cloud-datastore==2.20.2




google-cloud-dlp==3.27.0




google-cloud-documentai==3.2.0




google-cloud-filestore==1.12.0




google-cloud-firestore==2.20.0




google-cloud-kms==3.3.0




google-cloud-language==2.17.0




google-cloud-logging==3.11.4




google-cloud-memcache==1.12.0




google-cloud-monitoring==2.27.0




google-cloud-orchestration-airflow==1.17.0




google-cloud-org-policy==1.13.0




google-cloud-os-config==1.20.0




google-cloud-os-login==2.17.0




google-cloud-pubsub==2.28.0




google-cloud-pubsublite==0.6.1




google-cloud-redis==2.17.0




google-cloud-resource-manager==1.14.0




google-cloud-run==0.10.15




google-cloud-secret-manager==2.23.0




google-cloud-spanner==3.51.0




google-cloud-speech==2.31.0




google-cloud-storage==2.19.0




google-cloud-storage-transfer==1.16.0




google-cloud-tasks==2.19.0




google-cloud-texttospeech==2.25.0




google-cloud-translate==3.20.0




google-cloud-videointelligence==2.16.0




google-cloud-vision==3.10.0




google-cloud-workflows==1.17.0




google-crc32c==1.6.0




google-pasta==0.2.0




google-re2==1.1.20240702




google-resumable-media==2.7.2




googleapis-common-protos==1.67.0




greenlet==3.1.1




grpc-google-iam-v1==0.14.0




grpc-interceptor==0.15.4




grpcio==1.65.5




grpcio-gcp==0.2.2




grpcio-status==1.65.5




gunicorn==23.0.0




h11==0.14.0




h5py==3.13.0




hdfs==2.7.3




httpcore==1.0.7




httplib2==0.22.0




httpx==0.28.1




humanize==4.12.1




hvac==2.3.0




idna==3.10




immutabledict==4.2.1




importlib-metadata==6.11.0




inflection==0.5.1




iniconfig==2.0.0




isodate==0.6.1




itsdangerous==2.2.0




jaraco.classes==3.4.0




jaraco.context==6.0.1




jaraco.functools==4.1.0




jeepney==0.8.0




Jinja2==3.1.5




jmespath==1.0.1




joblib==1.4.2




json-merge-patch==0.2




jsonpickle==3.4.2




jsonschema==4.23.0




jsonschema-specifications==2024.10.1




keras==3.8.0




keyring==25.6.0




keyrings.google-artifactregistry-auth==1.1.2




kombu==5.4.2




kubernetes==31.0.0




kubernetes_asyncio==30.3.1




lazy-object-proxy==1.10.0




leather==0.4.0




libclang==18.1.1




limits==4.0.1




linkify-it-py==2.0.3




lockfile==0.12.2




looker-sdk==25.2.0




Mako==1.3.9




Markdown==3.7




markdown-it-py==3.0.0




MarkupSafe==3.0.2




marshmallow==3.26.1




marshmallow-oneofschema==3.1.1




marshmallow-sqlalchemy==0.28.2




mashumaro==3.14




mdit-py-plugins==0.4.2




mdurl==0.1.2




methodtools==0.4.7




ml-dtypes==0.4.1




more-itertools==10.6.0




msgpack==1.1.0




multidict==6.1.0




mysql-connector-python==9.2.0




mysqlclient==2.2.7




namex==0.0.8




networkx==3.4.2




numpy==1.26.4




oauth2client==4.1.3




oauthlib==3.2.2




objsize==0.7.1




openlineage-integration-common==1.28.0




openlineage-python==1.28.0




openlineage_sql==1.28.0




opentelemetry-api==1.30.0




opentelemetry-exporter-otlp==1.30.0




opentelemetry-exporter-otlp-proto-common==1.30.0




opentelemetry-exporter-otlp-proto-grpc==1.30.0




opentelemetry-exporter-otlp-proto-http==1.30.0




opentelemetry-proto==1.30.0




opentelemetry-sdk==1.30.0




opentelemetry-semantic-conventions==0.51b0




opt_einsum==3.4.0




optree==0.14.0




ordered-set==4.1.0




orjson==3.10.15




overrides==6.5.0




packaging==24.2




pandas==2.1.4




pandas-gbq==0.27.0




paramiko==3.5.1




parsedatetime==2.6




pathspec==0.12.1




pendulum==3.0.0




pip==23.2.1




pipdeptree==2.23.1




platformdirs==4.3.6




pluggy==1.5.0




prison==0.2.1




prometheus_client==0.21.1




prompt_toolkit==3.0.50




propcache==0.2.1




proto-plus==1.26.0




protobuf==5.29.3




psutil==7.0.0




psycopg2-binary==2.9.10




pyarrow==16.1.0




pyarrow-hotfix==0.6




pyasn1==0.6.1




pyasn1_modules==0.4.0




pycparser==2.22




pydantic==2.10.6




pydantic_core==2.27.2




pydata-google-auth==1.9.1




pydot==1.4.2




Pygments==2.19.1




PyJWT==2.10.1




pymongo==4.11.1




PyMySQL==1.1.1




PyNaCl==1.5.0




pyOpenSSL==25.0.0




pyparsing==3.2.1




pytest==7.4.4




python-daemon==3.1.2




python-dateutil==2.9.0.post0




python-http-client==3.3.7




python-nvd3==0.16.0




python-slugify==8.0.4




pytimeparse==1.1.8




pytz==2025.1




PyYAML==6.0.2




redis==5.2.1




referencing==0.36.2




regex==2024.11.6




requests==2.32.3




requests-oauthlib==2.0.0




requests-toolbelt==1.0.0




rfc3339-validator==0.1.4




rich==13.9.4




rich-argparse==1.7.0




rpds-py==0.22.3




rsa==4.9




scikit-learn==1.6.1




scipy==1.15.2




SecretStorage==3.3.3




sendgrid==6.11.0




setproctitle==1.3.4




setuptools==75.8.0




shapely==2.0.7




six==1.17.0




sniffio==1.3.1




snowplow-tracker==1.0.4




sortedcontainers==2.4.0




SQLAlchemy==1.4.54




sqlalchemy-bigquery==1.12.1




SQLAlchemy-JSONField==1.0.2




sqlalchemy-spanner==1.8.0




SQLAlchemy-Utils==0.41.2




sqlfluff==2.3.3




sqllineage==1.4.8




sqlparse==0.5.3




sshtunnel==0.4.0




starkbank-ecdsa==2.2.0




statsd==4.0.1




tabulate==0.9.0




tblib==3.0.0




tenacity==9.0.0




tensorboard==2.18.0




tensorboard-data-server==0.7.2




tensorflow==2.18.0




tensorflow-io-gcs-filesystem==0.37.1




termcolor==2.5.0




text-unidecode==1.3




threadpoolctl==3.5.0




time-machine==2.16.0




tornado==6.4.2




tqdm==4.67.1




types-requests==2.32.0.20241016




typing_extensions==4.12.2




tzdata==2025.1




uc-micro-py==1.0.3




unicodecsv==0.14.1




universal_pathlib==0.2.6




uritemplate==4.1.1




urllib3==2.3.0




vine==5.1.0




virtualenv==20.28.1




wcwidth==0.2.13




websocket-client==1.8.0




websockets==15.0




Werkzeug==2.2.3




wheel==0.45.1




wirerope==1.0.0




wrapt==1.17.2




WTForms==3.1.2




yarl==1.18.3




zipp==3.21.0




zstandard==0.23.0










| 
March 05, 2025 | 
March 05, 2026 | 
No plans | 
| 
|

| 
composer-2.11.3-airflow-2.10.2 | 


3.11.8



| 





Packages







absl-py==2.1.0




agate==1.9.1




aiodebug==2.3.0




aiofiles==23.2.1




aiohappyeyeballs==2.4.6




aiohttp==3.11.12




aiomysql==0.2.0




aiosignal==1.3.2




aiosqlite==0.21.0




alembic==1.14.1




amqp==5.3.1




annotated-types==0.7.0




anyio==4.8.0




apache-airflow==2.10.2+composer




apache-airflow-providers-apache-beam==6.0.0




apache-airflow-providers-celery==3.10.0




apache-airflow-providers-cncf-kubernetes==10.1.0




apache-airflow-providers-common-compat==1.3.0




apache-airflow-providers-common-io==1.5.0




apache-airflow-providers-common-sql==1.21.0




apache-airflow-providers-dbt-cloud==4.0.0




apache-airflow-providers-fab==1.3.0




apache-airflow-providers-ftp==3.12.0




apache-airflow-providers-google==10.26.0




apache-airflow-providers-hashicorp==4.0.0




apache-airflow-providers-http==5.0.0




apache-airflow-providers-imap==3.8.0




apache-airflow-providers-mysql==6.0.0




apache-airflow-providers-openlineage==2.0.0




apache-airflow-providers-postgres==5.14.0




apache-airflow-providers-sendgrid==4.0.0




apache-airflow-providers-smtp==1.9.0




apache-airflow-providers-sqlite==4.0.0




apache-airflow-providers-ssh==4.0.0




apache-airflow-providers-standard==0.0.3




apache-beam==2.62.0




apispec==6.8.1




appdirs==1.4.4




argcomplete==3.5.3




asgiref==3.8.1




astunparse==1.6.3




attrs==25.1.0




babel==2.17.0




backoff==2.2.1




backports.tarfile==1.2.0




bcrypt==4.2.1




billiard==4.2.1




blinker==1.9.0




CacheControl==0.14.2




cachelib==0.9.0




cachetools==5.5.1




cattrs==24.1.2




celery==5.4.0




certifi==2025.1.31




cffi==1.17.1




chardet==5.2.0




charset-normalizer==3.4.1




click==8.1.8




click-didyoumean==0.3.1




click-plugins==1.1.1




click-repl==0.3.0




clickclick==20.10.2




cloudpickle==2.2.1




colorama==0.4.6




colorlog==6.9.0




ConfigUpdater==3.2




connexion==2.14.2




crcmod==1.7




cron-descriptor==1.4.5




croniter==6.0.0




cryptography==44.0.1




daff==1.3.46




db-dtypes==1.4.1




dbt-adapters==1.14.0




dbt-bigquery==1.9.1




dbt-common==1.14.0




dbt-core==1.9.2




dbt-extractor==0.5.1




dbt-semantic-interfaces==0.7.4




decorator==5.1.1




deepdiff==7.0.1




Deprecated==1.2.18




diff_cover==9.2.2




dill==0.3.1.1




distlib==0.3.9




dnspython==2.7.0




docopt==0.6.2




docstring_parser==0.16




durationpy==0.9




email_validator==2.2.0




fastavro==1.10.0




fasteners==0.19




filelock==3.17.0




firebase-admin==6.6.0




Flask==2.2.5




Flask-AppBuilder==4.5.0




Flask-Babel==2.0.0




Flask-Bcrypt==1.0.1




Flask-Caching==2.3.0




Flask-JWT-Extended==4.7.1




Flask-Limiter==3.10.1




Flask-Login==0.6.3




Flask-Session==0.5.0




Flask-SQLAlchemy==2.5.1




Flask-WTF==1.2.2




flatbuffers==25.2.10




flower==2.0.1




frozenlist==1.5.0




fsspec==2025.2.0




gast==0.6.0




gcloud-aio-auth==5.3.2




gcloud-aio-bigquery==7.1.0




gcloud-aio-storage==9.3.0




gcsfs==2025.2.0




google-ads==25.1.0




google-analytics-admin==0.23.4




google-api-core==2.24.1




google-api-python-client==2.160.0




google-apitools==0.5.32




google-auth==2.38.0




google-auth-httplib2==0.2.0




google-auth-oauthlib==1.2.1




google-cloud-access-context-manager==0.2.1




google-cloud-aiplatform==1.80.0




google-cloud-appengine-logging==1.6.0




google-cloud-asset==3.29.0




google-cloud-audit-log==0.3.0




google-cloud-automl==2.16.0




google-cloud-batch==0.17.34




google-cloud-bigquery==3.29.0




google-cloud-bigquery-datatransfer==3.19.0




google-cloud-bigtable==2.28.1




google-cloud-build==3.30.0




google-cloud-common==1.5.0




google-cloud-compute==1.25.0




google-cloud-container==2.56.0




google-cloud-core==2.4.1




google-cloud-datacatalog==3.25.0




google-cloud-datacatalog-lineage==0.3.11




google-cloud-datacatalog-lineage-producer-client==0.2.2




google-cloud-dataflow-client==0.8.16




google-cloud-dataform==0.5.15




google-cloud-dataplex==2.7.0




google-cloud-dataproc==5.17.0




google-cloud-dataproc-metastore==1.18.0




google-cloud-datastore==2.20.2




google-cloud-dlp==3.27.0




google-cloud-documentai==3.2.0




google-cloud-filestore==1.12.0




google-cloud-firestore==2.20.0




google-cloud-kms==3.3.0




google-cloud-language==2.17.0




google-cloud-logging==3.11.4




google-cloud-memcache==1.12.0




google-cloud-monitoring==2.27.0




google-cloud-orchestration-airflow==1.17.0




google-cloud-org-policy==1.13.0




google-cloud-os-config==1.20.0




google-cloud-os-login==2.17.0




google-cloud-pubsub==2.28.0




google-cloud-pubsublite==0.6.1




google-cloud-redis==2.17.0




google-cloud-resource-manager==1.14.0




google-cloud-run==0.10.15




google-cloud-secret-manager==2.23.0




google-cloud-spanner==3.51.0




google-cloud-speech==2.31.0




google-cloud-storage==2.19.0




google-cloud-storage-transfer==1.16.0




google-cloud-tasks==2.19.0




google-cloud-texttospeech==2.25.0




google-cloud-translate==3.20.0




google-cloud-videointelligence==2.16.0




google-cloud-vision==3.10.0




google-cloud-workflows==1.17.0




google-crc32c==1.6.0




google-pasta==0.2.0




google-re2==1.1.20240702




google-resumable-media==2.7.2




googleapis-common-protos==1.67.0




greenlet==3.1.1




grpc-google-iam-v1==0.14.0




grpc-interceptor==0.15.4




grpcio==1.65.5




grpcio-gcp==0.2.2




grpcio-status==1.65.5




gunicorn==23.0.0




h11==0.14.0




h5py==3.12.1




hdfs==2.7.3




httpcore==1.0.7




httplib2==0.22.0




httpx==0.28.1




humanize==4.11.0




hvac==2.3.0




idna==3.10




immutabledict==4.2.1




importlib-metadata==6.11.0




inflection==0.5.1




iniconfig==2.0.0




isodate==0.6.1




itsdangerous==2.2.0




jaraco.classes==3.4.0




jaraco.context==6.0.1




jaraco.functools==4.1.0




jeepney==0.8.0




Jinja2==3.1.5




jmespath==1.0.1




joblib==1.4.2




json-merge-patch==0.2




jsonpickle==3.4.2




jsonschema==4.23.0




jsonschema-specifications==2024.10.1




keras==3.8.0




keyring==25.6.0




keyrings.google-artifactregistry-auth==1.1.2




kombu==5.4.2




kubernetes==31.0.0




kubernetes_asyncio==30.3.1




lazy-object-proxy==1.10.0




leather==0.4.0




libclang==18.1.1




limits==4.0.1




linkify-it-py==2.0.3




lockfile==0.12.2




looker-sdk==25.2.0




Mako==1.3.9




Markdown==3.7




markdown-it-py==3.0.0




MarkupSafe==3.0.2




marshmallow==3.26.1




marshmallow-oneofschema==3.1.1




marshmallow-sqlalchemy==0.28.2




mashumaro==3.14




mdit-py-plugins==0.4.2




mdurl==0.1.2




methodtools==0.4.7




ml-dtypes==0.4.1




more-itertools==10.6.0




msgpack==1.1.0




multidict==6.1.0




mysql-connector-python==9.2.0




mysqlclient==2.2.7




namex==0.0.8




networkx==3.4.2




numpy==1.26.4




oauth2client==4.1.3




oauthlib==3.2.2




objsize==0.7.1




openlineage-integration-common==1.28.0




openlineage-python==1.28.0




openlineage_sql==1.28.0




opentelemetry-api==1.30.0




opentelemetry-exporter-otlp==1.30.0




opentelemetry-exporter-otlp-proto-common==1.30.0




opentelemetry-exporter-otlp-proto-grpc==1.30.0




opentelemetry-exporter-otlp-proto-http==1.30.0




opentelemetry-proto==1.30.0




opentelemetry-sdk==1.30.0




opentelemetry-semantic-conventions==0.51b0




opt_einsum==3.4.0




optree==0.14.0




ordered-set==4.1.0




orjson==3.10.15




overrides==6.5.0




packaging==24.2




pandas==2.1.4




pandas-gbq==0.27.0




paramiko==3.5.1




parsedatetime==2.6




pathspec==0.12.1




pendulum==3.0.0




pip==23.2.1




pipdeptree==2.23.1




platformdirs==4.3.6




pluggy==1.5.0




prison==0.2.1




prometheus_client==0.21.1




prompt_toolkit==3.0.50




propcache==0.2.1




proto-plus==1.26.0




protobuf==5.29.3




psutil==6.1.1




psycopg2-binary==2.9.10




pyarrow==16.1.0




pyarrow-hotfix==0.6




pyasn1==0.6.1




pyasn1_modules==0.4.0




pycparser==2.22




pydantic==2.10.6




pydantic_core==2.27.2




pydata-google-auth==1.9.1




pydot==1.4.2




Pygments==2.19.1




PyJWT==2.10.1




pymongo==4.11.1




PyMySQL==1.1.1




PyNaCl==1.5.0




pyOpenSSL==25.0.0




pyparsing==3.2.1




pytest==8.3.4




python-daemon==3.1.2




python-dateutil==2.9.0.post0




python-http-client==3.3.7




python-nvd3==0.16.0




python-slugify==8.0.4




pytimeparse==1.1.8




pytz==2025.1




PyYAML==6.0.2




redis==5.2.1




referencing==0.36.2




regex==2024.11.6




requests==2.32.3




requests-oauthlib==2.0.0




requests-toolbelt==1.0.0




rfc3339-validator==0.1.4




rich==13.9.4




rich-argparse==1.7.0




rpds-py==0.22.3




rsa==4.9




scikit-learn==1.6.1




scipy==1.15.1




SecretStorage==3.3.3




sendgrid==6.11.0




setproctitle==1.3.4




setuptools==75.8.0




shapely==2.0.7




six==1.17.0




sniffio==1.3.1




snowplow-tracker==1.0.4




sortedcontainers==2.4.0




SQLAlchemy==1.4.54




sqlalchemy-bigquery==1.12.1




SQLAlchemy-JSONField==1.0.2




sqlalchemy-spanner==1.8.0




SQLAlchemy-Utils==0.41.2




sqlfluff==2.3.3




sqllineage==1.4.8




sqlparse==0.5.3




sshtunnel==0.4.0




starkbank-ecdsa==2.2.0




statsd==4.0.1




tabulate==0.9.0




tblib==3.0.0




tenacity==9.0.0




tensorboard==2.18.0




tensorboard-data-server==0.7.2




tensorflow==2.18.0




tensorflow-io-gcs-filesystem==0.37.1




termcolor==2.5.0




text-unidecode==1.3




threadpoolctl==3.5.0




time-machine==2.16.0




tornado==6.4.2




tqdm==4.67.1




types-requests==2.32.0.20241016




typing_extensions==4.12.2




tzdata==2025.1




uc-micro-py==1.0.3




unicodecsv==0.14.1




universal_pathlib==0.2.6




uritemplate==4.1.1




urllib3==2.3.0




vine==5.1.0




virtualenv==20.28.1




wcwidth==0.2.13




websocket-client==1.8.0




websockets==14.2




Werkzeug==2.2.3




wheel==0.45.1




wirerope==1.0.0




wrapt==1.17.2




WTForms==3.1.2




yarl==1.18.3




zipp==3.21.0




zstandard==0.23.0










| 
February 20, 2025 | 
February 20, 2026 | 
No plans | 
| 
|

| 
composer-2.11.3-airflow-2.9.3 | 


3.11.8



| 





Packages







absl-py==2.1.0




agate==1.9.1




aiodebug==2.3.0




aiofiles==23.2.1




aiohappyeyeballs==2.4.6




aiohttp==3.11.12




aiomysql==0.2.0




aiosignal==1.3.2




aiosqlite==0.21.0




alembic==1.14.1




amqp==5.3.1




annotated-types==0.7.0




anyio==4.8.0




apache-airflow==2.9.3+composer




apache-airflow-providers-apache-beam==6.0.0




apache-airflow-providers-celery==3.10.0




apache-airflow-providers-cncf-kubernetes==10.1.0




apache-airflow-providers-common-compat==1.3.0




apache-airflow-providers-common-io==1.5.0




apache-airflow-providers-common-sql==1.21.0




apache-airflow-providers-dbt-cloud==4.0.0




apache-airflow-providers-fab==1.2.2




apache-airflow-providers-ftp==3.12.0




apache-airflow-providers-google==10.26.0




apache-airflow-providers-hashicorp==4.0.0




apache-airflow-providers-http==5.0.0




apache-airflow-providers-imap==3.8.0




apache-airflow-providers-mysql==6.0.0




apache-airflow-providers-openlineage==2.0.0




apache-airflow-providers-postgres==5.14.0




apache-airflow-providers-sendgrid==4.0.0




apache-airflow-providers-smtp==1.9.0




apache-airflow-providers-sqlite==4.0.0




apache-airflow-providers-ssh==4.0.0




apache-airflow-providers-standard==0.0.3




apache-beam==2.62.0




apispec==6.8.1




appdirs==1.4.4




argcomplete==3.5.3




asgiref==3.8.1




astunparse==1.6.3




attrs==25.1.0




babel==2.17.0




backoff==2.2.1




backports.tarfile==1.2.0




bcrypt==4.2.1




billiard==4.2.1




blinker==1.9.0




CacheControl==0.14.2




cachelib==0.9.0




cachetools==5.5.1




cattrs==24.1.2




celery==5.4.0




certifi==2025.1.31




cffi==1.17.1




chardet==5.2.0




charset-normalizer==3.4.1




click==8.1.8




click-didyoumean==0.3.1




click-plugins==1.1.1




click-repl==0.3.0




clickclick==20.10.2




cloudpickle==2.2.1




colorama==0.4.6




colorlog==4.8.0




ConfigUpdater==3.2




connexion==2.14.2




crcmod==1.7




cron-descriptor==1.4.5




croniter==6.0.0




cryptography==44.0.1




daff==1.3.46




db-dtypes==1.4.1




dbt-adapters==1.14.0




dbt-bigquery==1.9.1




dbt-common==1.14.0




dbt-core==1.9.2




dbt-extractor==0.5.1




dbt-semantic-interfaces==0.7.4




decorator==5.1.1




deepdiff==7.0.1




Deprecated==1.2.18




diff_cover==9.2.2




dill==0.3.1.1




distlib==0.3.9




dnspython==2.7.0




docopt==0.6.2




docstring_parser==0.16




durationpy==0.9




email_validator==2.2.0




fastavro==1.10.0




fasteners==0.19




filelock==3.17.0




firebase-admin==6.6.0




Flask==2.2.5




Flask-AppBuilder==4.5.0




Flask-Babel==2.0.0




Flask-Bcrypt==1.0.1




Flask-Caching==2.3.0




Flask-JWT-Extended==4.7.1




Flask-Limiter==3.10.1




Flask-Login==0.6.3




Flask-Session==0.5.0




Flask-SQLAlchemy==2.5.1




Flask-WTF==1.2.2




flatbuffers==25.2.10




flower==2.0.1




frozenlist==1.5.0




fsspec==2025.2.0




gast==0.6.0




gcloud-aio-auth==5.3.2




gcloud-aio-bigquery==7.1.0




gcloud-aio-storage==9.3.0




gcsfs==2025.2.0




google-ads==25.1.0




google-analytics-admin==0.23.4




google-api-core==2.24.1




google-api-python-client==2.160.0




google-apitools==0.5.32




google-auth==2.38.0




google-auth-httplib2==0.2.0




google-auth-oauthlib==1.2.1




google-cloud-access-context-manager==0.2.1




google-cloud-aiplatform==1.80.0




google-cloud-appengine-logging==1.6.0




google-cloud-asset==3.29.0




google-cloud-audit-log==0.3.0




google-cloud-automl==2.16.0




google-cloud-batch==0.17.34




google-cloud-bigquery==3.29.0




google-cloud-bigquery-datatransfer==3.19.0




google-cloud-bigtable==2.28.1




google-cloud-build==3.30.0




google-cloud-common==1.5.0




google-cloud-compute==1.25.0




google-cloud-container==2.56.0




google-cloud-core==2.4.1




google-cloud-datacatalog==3.25.0




google-cloud-datacatalog-lineage==0.3.11




google-cloud-datacatalog-lineage-producer-client==0.2.2




google-cloud-dataflow-client==0.8.16




google-cloud-dataform==0.5.15




google-cloud-dataplex==2.7.0




google-cloud-dataproc==5.17.0




google-cloud-dataproc-metastore==1.18.0




google-cloud-datastore==2.20.2




google-cloud-dlp==3.27.0




google-cloud-documentai==3.2.0




google-cloud-filestore==1.12.0




google-cloud-firestore==2.20.0




google-cloud-kms==3.3.0




google-cloud-language==2.17.0




google-cloud-logging==3.11.4




google-cloud-memcache==1.12.0




google-cloud-monitoring==2.27.0




google-cloud-orchestration-airflow==1.17.0




google-cloud-org-policy==1.13.0




google-cloud-os-config==1.20.0




google-cloud-os-login==2.17.0




google-cloud-pubsub==2.28.0




google-cloud-pubsublite==0.6.1




google-cloud-redis==2.17.0




google-cloud-resource-manager==1.14.0




google-cloud-run==0.10.15




google-cloud-secret-manager==2.23.0




google-cloud-spanner==3.51.0




google-cloud-speech==2.31.0




google-cloud-storage==2.19.0




google-cloud-storage-transfer==1.16.0




google-cloud-tasks==2.19.0




google-cloud-texttospeech==2.25.0




google-cloud-translate==3.20.0




google-cloud-videointelligence==2.16.0




google-cloud-vision==3.10.0




google-cloud-workflows==1.17.0




google-crc32c==1.6.0




google-pasta==0.2.0




google-re2==1.1.20240702




google-resumable-media==2.7.2




googleapis-common-protos==1.67.0




greenlet==3.1.1




grpc-google-iam-v1==0.14.0




grpc-interceptor==0.15.4




grpcio==1.65.5




grpcio-gcp==0.2.2




grpcio-status==1.65.5




gunicorn==23.0.0




h11==0.14.0




h5py==3.12.1




hdfs==2.7.3




httpcore==1.0.7




httplib2==0.22.0




httpx==0.28.1




humanize==4.11.0




hvac==2.3.0




idna==3.10




immutabledict==4.2.1




importlib-metadata==6.11.0




inflection==0.5.1




iniconfig==2.0.0




isodate==0.6.1




itsdangerous==2.2.0




jaraco.classes==3.4.0




jaraco.context==6.0.1




jaraco.functools==4.1.0




jeepney==0.8.0




Jinja2==3.1.5




jmespath==1.0.1




joblib==1.4.2




json-merge-patch==0.2




jsonpickle==3.4.2




jsonschema==4.23.0




jsonschema-specifications==2024.10.1




keras==3.8.0




keyring==25.6.0




keyrings.google-artifactregistry-auth==1.1.2




kombu==5.4.2




kubernetes==31.0.0




kubernetes_asyncio==30.3.1




lazy-object-proxy==1.10.0




leather==0.4.0




libclang==18.1.1




limits==4.0.1




linkify-it-py==2.0.3




lockfile==0.12.2




looker-sdk==25.2.0




Mako==1.3.9




Markdown==3.7




markdown-it-py==3.0.0




MarkupSafe==3.0.2




marshmallow==3.26.1




marshmallow-oneofschema==3.1.1




marshmallow-sqlalchemy==0.28.2




mashumaro==3.14




mdit-py-plugins==0.4.2




mdurl==0.1.2




methodtools==0.4.7




ml-dtypes==0.4.1




more-itertools==10.6.0




msgpack==1.1.0




multidict==6.1.0




mysql-connector-python==9.2.0




mysqlclient==2.2.7




namex==0.0.8




networkx==3.4.2




numpy==1.26.4




oauth2client==4.1.3




oauthlib==3.2.2




objsize==0.7.1




openlineage-integration-common==1.28.0




openlineage-python==1.28.0




openlineage_sql==1.28.0




opentelemetry-api==1.30.0




opentelemetry-exporter-otlp==1.30.0




opentelemetry-exporter-otlp-proto-common==1.30.0




opentelemetry-exporter-otlp-proto-grpc==1.30.0




opentelemetry-exporter-otlp-proto-http==1.30.0




opentelemetry-proto==1.30.0




opentelemetry-sdk==1.30.0




opentelemetry-semantic-conventions==0.51b0




opt_einsum==3.4.0




optree==0.14.0




ordered-set==4.1.0




orjson==3.10.15




overrides==6.5.0




packaging==24.2




pandas==2.1.4




pandas-gbq==0.27.0




paramiko==3.5.1




parsedatetime==2.6




pathspec==0.12.1




pendulum==3.0.0




pip==23.2.1




pipdeptree==2.23.1




platformdirs==4.3.6




pluggy==1.5.0




prison==0.2.1




prometheus_client==0.21.1




prompt_toolkit==3.0.50




propcache==0.2.1




proto-plus==1.26.0




protobuf==5.29.3




psutil==6.1.1




psycopg2-binary==2.9.10




pyarrow==16.1.0




pyarrow-hotfix==0.6




pyasn1==0.6.1




pyasn1_modules==0.4.0




pycparser==2.22




pydantic==2.10.6




pydantic_core==2.27.2




pydata-google-auth==1.9.1




pydot==1.4.2




Pygments==2.19.1




PyJWT==2.10.1




pymongo==4.11.1




PyMySQL==1.1.1




PyNaCl==1.5.0




pyOpenSSL==25.0.0




pyparsing==3.2.1




pytest==7.4.4




python-daemon==3.1.2




python-dateutil==2.9.0.post0




python-http-client==3.3.7




python-nvd3==0.16.0




python-slugify==8.0.4




pytimeparse==1.1.8




pytz==2025.1




PyYAML==6.0.2




redis==5.2.1




referencing==0.36.2




regex==2024.11.6




requests==2.32.3




requests-oauthlib==2.0.0




requests-toolbelt==1.0.0




rfc3339-validator==0.1.4




rich==13.9.4




rich-argparse==1.7.0




rpds-py==0.22.3




rsa==4.9




scikit-learn==1.6.1




scipy==1.15.1




SecretStorage==3.3.3




sendgrid==6.11.0




setproctitle==1.3.4




setuptools==75.8.0




shapely==2.0.7




six==1.17.0




sniffio==1.3.1




snowplow-tracker==1.0.4




sortedcontainers==2.4.0




SQLAlchemy==1.4.54




sqlalchemy-bigquery==1.12.1




SQLAlchemy-JSONField==1.0.2




sqlalchemy-spanner==1.8.0




SQLAlchemy-Utils==0.41.2




sqlfluff==2.3.3




sqllineage==1.4.8




sqlparse==0.5.3




sshtunnel==0.4.0




starkbank-ecdsa==2.2.0




statsd==4.0.1




tabulate==0.9.0




tblib==3.0.0




tenacity==9.0.0




tensorboard==2.18.0




tensorboard-data-server==0.7.2




tensorflow==2.18.0




tensorflow-io-gcs-filesystem==0.37.1




termcolor==2.5.0




text-unidecode==1.3




threadpoolctl==3.5.0




time-machine==2.16.0




tornado==6.4.2




tqdm==4.67.1




types-requests==2.32.0.20241016




typing_extensions==4.12.2




tzdata==2025.1




uc-micro-py==1.0.3




unicodecsv==0.14.1




universal_pathlib==0.2.6




uritemplate==4.1.1




urllib3==2.3.0




vine==5.1.0




virtualenv==20.28.1




wcwidth==0.2.13




websocket-client==1.8.0




websockets==14.2




Werkzeug==2.2.3




wheel==0.45.1




wirerope==1.0.0




wrapt==1.17.2




WTForms==3.1.2




yarl==1.18.3




zipp==3.21.0




zstandard==0.23.0










| 
February 20, 2025 | 
February 20, 2026 | 
No plans | 
| 
|

| 
composer-2.11.2-airflow-2.10.2 | 


3.11.8



| 





Packages







absl-py==2.1.0




agate==1.9.1




aiodebug==2.3.0




aiofiles==23.2.1




aiohappyeyeballs==2.4.4




aiohttp==3.11.11




aiomysql==0.2.0




aiosignal==1.3.2




aiosqlite==0.20.0




alembic==1.14.1




amqp==5.3.1




annotated-types==0.7.0




anyio==4.8.0




apache-airflow==2.10.2+composer




apache-airflow-providers-apache-beam==6.0.0




apache-airflow-providers-celery==3.10.0




apache-airflow-providers-cncf-kubernetes==10.1.0




apache-airflow-providers-common-compat==1.3.0




apache-airflow-providers-common-io==1.5.0




apache-airflow-providers-common-sql==1.21.0




apache-airflow-providers-dbt-cloud==4.0.0




apache-airflow-providers-fab==1.3.0




apache-airflow-providers-ftp==3.12.0




apache-airflow-providers-google==10.26.0




apache-airflow-providers-hashicorp==4.0.0




apache-airflow-providers-http==5.0.0




apache-airflow-providers-imap==3.8.0




apache-airflow-providers-mysql==6.0.0




apache-airflow-providers-openlineage==2.0.0




apache-airflow-providers-postgres==5.14.0




apache-airflow-providers-sendgrid==4.0.0




apache-airflow-providers-smtp==1.9.0




apache-airflow-providers-sqlite==4.0.0




apache-airflow-providers-ssh==4.0.0




apache-airflow-providers-standard==0.0.3




apache-beam==2.62.0




apispec==6.8.1




appdirs==1.4.4




argcomplete==3.5.3




asgiref==3.8.1




astunparse==1.6.3




attrs==25.1.0




babel==2.16.0




backoff==2.2.1




backports.tarfile==1.2.0




bcrypt==4.2.1




billiard==4.2.1




blinker==1.9.0




CacheControl==0.14.2




cachelib==0.9.0




cachetools==5.5.1




cattrs==24.1.2




celery==5.4.0




certifi==2025.1.31




cffi==1.17.1




chardet==5.2.0




charset-normalizer==3.4.1




click==8.1.8




click-didyoumean==0.3.1




click-plugins==1.1.1




click-repl==0.3.0




clickclick==20.10.2




cloudpickle==2.2.1




colorama==0.4.6




colorlog==6.9.0




ConfigUpdater==3.2




connexion==2.14.2




crcmod==1.7




cron-descriptor==1.4.5




croniter==6.0.0




cryptography==44.0.0




daff==1.3.46




db-dtypes==1.4.0




dbt-adapters==1.13.2




dbt-bigquery==1.9.1




dbt-common==1.14.0




dbt-core==1.9.2




dbt-extractor==0.5.1




dbt-semantic-interfaces==0.7.4




decorator==5.1.1




deepdiff==7.0.1




Deprecated==1.2.18




diff_cover==9.2.2




dill==0.3.1.1




distlib==0.3.9




dnspython==2.7.0




docopt==0.6.2




docstring_parser==0.16




durationpy==0.9




email_validator==2.2.0




fastavro==1.10.0




fasteners==0.19




filelock==3.17.0




firebase-admin==6.6.0




Flask==2.2.5




Flask-AppBuilder==4.5.0




Flask-Babel==2.0.0




Flask-Bcrypt==1.0.1




Flask-Caching==2.3.0




Flask-JWT-Extended==4.7.1




Flask-Limiter==3.10.1




Flask-Login==0.6.3




Flask-Session==0.5.0




Flask-SQLAlchemy==2.5.1




Flask-WTF==1.2.2




flatbuffers==25.1.24




flower==2.0.1




frozenlist==1.5.0




fsspec==2024.12.0




gast==0.6.0




gcloud-aio-auth==5.3.2




gcloud-aio-bigquery==7.1.0




gcloud-aio-storage==9.3.0




gcsfs==2024.12.0




google-ads==25.1.0




google-analytics-admin==0.23.3




google-api-core==2.24.1




google-api-python-client==2.160.0




google-apitools==0.5.32




google-auth==2.38.0




google-auth-httplib2==0.2.0




google-auth-oauthlib==1.2.1




google-cloud-access-context-manager==0.2.1




google-cloud-aiplatform==1.79.0




google-cloud-appengine-logging==1.5.0




google-cloud-asset==3.28.0




google-cloud-audit-log==0.3.0




google-cloud-automl==2.15.0




google-cloud-batch==0.17.33




google-cloud-bigquery==3.29.0




google-cloud-bigquery-datatransfer==3.18.0




google-cloud-bigtable==2.28.1




google-cloud-build==3.29.0




google-cloud-common==1.4.0




google-cloud-compute==1.24.0




google-cloud-container==2.55.1




google-cloud-core==2.4.1




google-cloud-datacatalog==3.24.1




google-cloud-datacatalog-lineage==0.3.11




google-cloud-datacatalog-lineage-producer-client==0.2.2




google-cloud-dataflow-client==0.8.15




google-cloud-dataform==0.5.14




google-cloud-dataplex==2.6.0




google-cloud-dataproc==5.16.0




google-cloud-dataproc-metastore==1.17.0




google-cloud-datastore==2.20.2




google-cloud-dlp==3.26.0




google-cloud-documentai==3.1.0




google-cloud-filestore==1.11.0




google-cloud-firestore==2.20.0




google-cloud-kms==3.2.2




google-cloud-language==2.16.0




google-cloud-logging==3.11.4




google-cloud-memcache==1.11.0




google-cloud-monitoring==2.26.0




google-cloud-orchestration-airflow==1.16.1




google-cloud-org-policy==1.12.0




google-cloud-os-config==1.19.0




google-cloud-os-login==2.16.0




google-cloud-pubsub==2.28.0




google-cloud-pubsublite==0.6.1




google-cloud-redis==2.17.0




google-cloud-resource-manager==1.14.0




google-cloud-run==0.10.14




google-cloud-secret-manager==2.22.1




google-cloud-spanner==3.51.0




google-cloud-speech==2.30.0




google-cloud-storage==2.19.0




google-cloud-storage-transfer==1.15.0




google-cloud-tasks==2.18.0




google-cloud-texttospeech==2.24.0




google-cloud-translate==3.19.0




google-cloud-videointelligence==2.15.0




google-cloud-vision==3.9.0




google-cloud-workflows==1.16.0




google-crc32c==1.6.0




google-pasta==0.2.0




google-re2==1.1.20240702




google-resumable-media==2.7.2




googleapis-common-protos==1.66.0




greenlet==3.1.1




grpc-google-iam-v1==0.14.0




grpc-interceptor==0.15.4




grpcio==1.65.5




grpcio-gcp==0.2.2




grpcio-status==1.65.5




gunicorn==23.0.0




h11==0.14.0




h5py==3.12.1




hdfs==2.7.3




httpcore==1.0.7




httplib2==0.22.0




httpx==0.28.1




humanize==4.11.0




hvac==2.3.0




idna==3.10




immutabledict==4.2.1




importlib-metadata==6.11.0




inflection==0.5.1




iniconfig==2.0.0




isodate==0.6.1




itsdangerous==2.2.0




jaraco.classes==3.4.0




jaraco.context==6.0.1




jaraco.functools==4.1.0




jeepney==0.8.0




Jinja2==3.1.5




jmespath==1.0.1




joblib==1.4.2




json-merge-patch==0.2




jsonpickle==3.4.2




jsonschema==4.23.0




jsonschema-specifications==2024.10.1




keras==3.8.0




keyring==25.6.0




keyrings.google-artifactregistry-auth==1.1.2




kombu==5.4.2




kubernetes==31.0.0




kubernetes_asyncio==30.3.1




lazy-object-proxy==1.10.0




leather==0.4.0




libclang==18.1.1




limits==4.0.1




linkify-it-py==2.0.3




lockfile==0.12.2




looker-sdk==25.0.0




Mako==1.3.8




Markdown==3.7




markdown-it-py==3.0.0




MarkupSafe==3.0.2




marshmallow==3.26.0




marshmallow-oneofschema==3.1.1




marshmallow-sqlalchemy==0.28.2




mashumaro==3.14




mdit-py-plugins==0.4.2




mdurl==0.1.2




methodtools==0.4.7




ml-dtypes==0.4.1




more-itertools==10.6.0




msgpack==1.1.0




multidict==6.1.0




mysql-connector-python==9.2.0




mysqlclient==2.2.7




namex==0.0.8




networkx==3.4.2




numpy==1.26.4




oauth2client==4.1.3




oauthlib==3.2.2




objsize==0.7.1




openlineage-integration-common==1.27.0




openlineage-python==1.27.0




openlineage_sql==1.27.0




opentelemetry-api==1.29.0




opentelemetry-exporter-otlp==1.29.0




opentelemetry-exporter-otlp-proto-common==1.29.0




opentelemetry-exporter-otlp-proto-grpc==1.29.0




opentelemetry-exporter-otlp-proto-http==1.29.0




opentelemetry-proto==1.29.0




opentelemetry-sdk==1.29.0




opentelemetry-semantic-conventions==0.50b0




opt_einsum==3.4.0




optree==0.14.0




ordered-set==4.1.0




orjson==3.10.15




overrides==6.5.0




packaging==24.2




pandas==2.1.4




pandas-gbq==0.26.1




paramiko==3.5.0




parsedatetime==2.6




pathspec==0.12.1




pendulum==3.0.0




pip==23.2.1




pipdeptree==2.23.1




platformdirs==4.3.6




pluggy==1.5.0




prison==0.2.1




prometheus_client==0.21.1




prompt_toolkit==3.0.50




propcache==0.2.1




proto-plus==1.26.0




protobuf==5.29.3




psutil==6.1.1




psycopg2-binary==2.9.10




pyarrow==16.1.0




pyarrow-hotfix==0.6




pyasn1==0.6.1




pyasn1_modules==0.4.0




pycparser==2.22




pydantic==2.10.6




pydantic_core==2.27.2




pydata-google-auth==1.9.1




pydot==1.4.2




Pygments==2.19.1




PyJWT==2.10.1




pymongo==4.11




PyMySQL==1.1.1




PyNaCl==1.5.0




pyOpenSSL==25.0.0




pyparsing==3.2.1




pytest==8.3.4




python-daemon==3.1.2




python-dateutil==2.9.0.post0




python-http-client==3.3.7




python-nvd3==0.16.0




python-slugify==8.0.4




pytimeparse==1.1.8




pytz==2025.1




PyYAML==6.0.2




redis==5.2.1




referencing==0.36.2




regex==2024.11.6




requests==2.32.3




requests-oauthlib==2.0.0




requests-toolbelt==1.0.0




rfc3339-validator==0.1.4




rich==13.9.4




rich-argparse==1.6.0




rpds-py==0.22.3




rsa==4.9




scikit-learn==1.6.1




scipy==1.15.1




SecretStorage==3.3.3




sendgrid==6.11.0




setproctitle==1.3.4




setuptools==75.8.0




shapely==2.0.7




six==1.17.0




sniffio==1.3.1




snowplow-tracker==1.0.4




sortedcontainers==2.4.0




SQLAlchemy==1.4.54




sqlalchemy-bigquery==1.12.1




SQLAlchemy-JSONField==1.0.2




sqlalchemy-spanner==1.8.0




SQLAlchemy-Utils==0.41.2




sqlfluff==2.3.3




sqllineage==1.4.8




sqlparse==0.5.3




sshtunnel==0.4.0




starkbank-ecdsa==2.2.0




statsd==4.0.1




tabulate==0.9.0




tblib==3.0.0




tenacity==9.0.0




tensorboard==2.18.0




tensorboard-data-server==0.7.2




tensorflow==2.18.0




tensorflow-io-gcs-filesystem==0.37.1




termcolor==2.5.0




text-unidecode==1.3




threadpoolctl==3.5.0




time-machine==2.16.0




tornado==6.4.2




tqdm==4.67.1




types-requests==2.32.0.20241016




typing_extensions==4.12.2




tzdata==2025.1




uc-micro-py==1.0.3




unicodecsv==0.14.1




universal_pathlib==0.2.6




uritemplate==4.1.1




urllib3==2.3.0




vine==5.1.0




virtualenv==20.29.1




wcwidth==0.2.13




websocket-client==1.8.0




websockets==14.2




Werkzeug==2.2.3




wheel==0.45.1




wirerope==1.0.0




wrapt==1.17.2




WTForms==3.1.2




yarl==1.18.3




zipp==3.21.0




zstandard==0.23.0










| 
February 13, 2025 | 
February 13, 2026 | 
No plans | 
| 
|

| 
composer-2.11.2-airflow-2.9.3 | 


3.11.8



| 





Packages







absl-py==2.1.0




agate==1.9.1




aiodebug==2.3.0




aiofiles==23.2.1




aiohappyeyeballs==2.4.4




aiohttp==3.11.11




aiomysql==0.2.0




aiosignal==1.3.2




aiosqlite==0.20.0




alembic==1.14.1




amqp==5.3.1




annotated-types==0.7.0




anyio==4.8.0




apache-airflow==2.9.3+composer




apache-airflow-providers-apache-beam==6.0.0




apache-airflow-providers-celery==3.10.0




apache-airflow-providers-cncf-kubernetes==10.1.0




apache-airflow-providers-common-compat==1.3.0




apache-airflow-providers-common-io==1.5.0




apache-airflow-providers-common-sql==1.21.0




apache-airflow-providers-dbt-cloud==4.0.0




apache-airflow-providers-fab==1.2.2




apache-airflow-providers-ftp==3.12.0




apache-airflow-providers-google==10.26.0




apache-airflow-providers-hashicorp==4.0.0




apache-airflow-providers-http==5.0.0




apache-airflow-providers-imap==3.8.0




apache-airflow-providers-mysql==6.0.0




apache-airflow-providers-openlineage==2.0.0




apache-airflow-providers-postgres==5.14.0




apache-airflow-providers-sendgrid==4.0.0




apache-airflow-providers-smtp==1.9.0




apache-airflow-providers-sqlite==4.0.0




apache-airflow-providers-ssh==4.0.0




apache-airflow-providers-standard==0.0.3




apache-beam==2.62.0




apispec==6.8.1




appdirs==1.4.4




argcomplete==3.5.3




asgiref==3.8.1




astunparse==1.6.3




attrs==25.1.0




babel==2.16.0




backoff==2.2.1




backports.tarfile==1.2.0




bcrypt==4.2.1




billiard==4.2.1




blinker==1.9.0




CacheControl==0.14.2




cachelib==0.9.0




cachetools==5.5.1




cattrs==24.1.2




celery==5.4.0




certifi==2025.1.31




cffi==1.17.1




chardet==5.2.0




charset-normalizer==3.4.1




click==8.1.8




click-didyoumean==0.3.1




click-plugins==1.1.1




click-repl==0.3.0




clickclick==20.10.2




cloudpickle==2.2.1




colorama==0.4.6




colorlog==4.8.0




ConfigUpdater==3.2




connexion==2.14.2




crcmod==1.7




cron-descriptor==1.4.5




croniter==6.0.0




cryptography==44.0.0




daff==1.3.46




db-dtypes==1.4.0




dbt-adapters==1.13.2




dbt-bigquery==1.9.1




dbt-common==1.14.0




dbt-core==1.9.2




dbt-extractor==0.5.1




dbt-semantic-interfaces==0.7.4




decorator==5.1.1




deepdiff==7.0.1




Deprecated==1.2.18




diff_cover==9.2.2




dill==0.3.1.1




distlib==0.3.9




dnspython==2.7.0




docopt==0.6.2




docstring_parser==0.16




durationpy==0.9




email_validator==2.2.0




fastavro==1.10.0




fasteners==0.19




filelock==3.17.0




firebase-admin==6.6.0




Flask==2.2.5




Flask-AppBuilder==4.5.0




Flask-Babel==2.0.0




Flask-Bcrypt==1.0.1




Flask-Caching==2.3.0




Flask-JWT-Extended==4.7.1




Flask-Limiter==3.10.1




Flask-Login==0.6.3




Flask-Session==0.5.0




Flask-SQLAlchemy==2.5.1




Flask-WTF==1.2.2




flatbuffers==25.1.24




flower==2.0.1




frozenlist==1.5.0




fsspec==2024.12.0




gast==0.6.0




gcloud-aio-auth==5.3.2




gcloud-aio-bigquery==7.1.0




gcloud-aio-storage==9.3.0




gcsfs==2024.12.0




google-ads==25.1.0




google-analytics-admin==0.23.3




google-api-core==2.24.1




google-api-python-client==2.160.0




google-apitools==0.5.32




google-auth==2.38.0




google-auth-httplib2==0.2.0




google-auth-oauthlib==1.2.1




google-cloud-access-context-manager==0.2.1




google-cloud-aiplatform==1.79.0




google-cloud-appengine-logging==1.5.0




google-cloud-asset==3.28.0




google-cloud-audit-log==0.3.0




google-cloud-automl==2.15.0




google-cloud-batch==0.17.33




google-cloud-bigquery==3.29.0




google-cloud-bigquery-datatransfer==3.18.0




google-cloud-bigtable==2.28.1




google-cloud-build==3.29.0




google-cloud-common==1.4.0




google-cloud-compute==1.24.0




google-cloud-container==2.55.1




google-cloud-core==2.4.1




google-cloud-datacatalog==3.24.1




google-cloud-datacatalog-lineage==0.3.11




google-cloud-datacatalog-lineage-producer-client==0.2.2




google-cloud-dataflow-client==0.8.15




google-cloud-dataform==0.5.14




google-cloud-dataplex==2.6.0




google-cloud-dataproc==5.16.0




google-cloud-dataproc-metastore==1.17.0




google-cloud-datastore==2.20.2




google-cloud-dlp==3.26.0




google-cloud-documentai==3.1.0




google-cloud-filestore==1.11.0




google-cloud-firestore==2.20.0




google-cloud-kms==3.2.2




google-cloud-language==2.16.0




google-cloud-logging==3.11.4




google-cloud-memcache==1.11.0




google-cloud-monitoring==2.26.0




google-cloud-orchestration-airflow==1.16.1




google-cloud-org-policy==1.12.0




google-cloud-os-config==1.19.0




google-cloud-os-login==2.16.0




google-cloud-pubsub==2.28.0




google-cloud-pubsublite==0.6.1




google-cloud-redis==2.17.0




google-cloud-resource-manager==1.14.0




google-cloud-run==0.10.14




google-cloud-secret-manager==2.22.1




google-cloud-spanner==3.51.0




google-cloud-speech==2.30.0




google-cloud-storage==2.19.0




google-cloud-storage-transfer==1.15.0




google-cloud-tasks==2.18.0




google-cloud-texttospeech==2.24.0




google-cloud-translate==3.19.0




google-cloud-videointelligence==2.15.0




google-cloud-vision==3.9.0




google-cloud-workflows==1.16.0




google-crc32c==1.6.0




google-pasta==0.2.0




google-re2==1.1.20240702




google-resumable-media==2.7.2




googleapis-common-protos==1.66.0




greenlet==3.1.1




grpc-google-iam-v1==0.14.0




grpc-interceptor==0.15.4




grpcio==1.65.5




grpcio-gcp==0.2.2




grpcio-status==1.65.5




gunicorn==23.0.0




h11==0.14.0




h5py==3.12.1




hdfs==2.7.3




httpcore==1.0.7




httplib2==0.22.0




httpx==0.28.1




humanize==4.11.0




hvac==2.3.0




idna==3.10




immutabledict==4.2.1




importlib-metadata==6.11.0




inflection==0.5.1




iniconfig==2.0.0




isodate==0.6.1




itsdangerous==2.2.0




jaraco.classes==3.4.0




jaraco.context==6.0.1




jaraco.functools==4.1.0




jeepney==0.8.0




Jinja2==3.1.5




jmespath==1.0.1




joblib==1.4.2




json-merge-patch==0.2




jsonpickle==3.4.2




jsonschema==4.23.0




jsonschema-specifications==2024.10.1




keras==3.8.0




keyring==25.6.0




keyrings.google-artifactregistry-auth==1.1.2




kombu==5.4.2




kubernetes==31.0.0




kubernetes_asyncio==30.3.1




lazy-object-proxy==1.10.0




leather==0.4.0




libclang==18.1.1




limits==4.0.1




linkify-it-py==2.0.3




lockfile==0.12.2




looker-sdk==25.0.0




Mako==1.3.8




Markdown==3.7




markdown-it-py==3.0.0




MarkupSafe==3.0.2




marshmallow==3.26.0




marshmallow-oneofschema==3.1.1




marshmallow-sqlalchemy==0.28.2




mashumaro==3.14




mdit-py-plugins==0.4.2




mdurl==0.1.2




methodtools==0.4.7




ml-dtypes==0.4.1




more-itertools==10.6.0




msgpack==1.1.0




multidict==6.1.0




mysql-connector-python==9.2.0




mysqlclient==2.2.7




namex==0.0.8




networkx==3.4.2




numpy==1.26.4




oauth2client==4.1.3




oauthlib==3.2.2




objsize==0.7.1




openlineage-integration-common==1.27.0




openlineage-python==1.27.0




openlineage_sql==1.27.0




opentelemetry-api==1.29.0




opentelemetry-exporter-otlp==1.29.0




opentelemetry-exporter-otlp-proto-common==1.29.0




opentelemetry-exporter-otlp-proto-grpc==1.29.0




opentelemetry-exporter-otlp-proto-http==1.29.0




opentelemetry-proto==1.29.0




opentelemetry-sdk==1.29.0




opentelemetry-semantic-conventions==0.50b0




opt_einsum==3.4.0




optree==0.14.0




ordered-set==4.1.0




orjson==3.10.15




overrides==6.5.0




packaging==24.2




pandas==2.1.4




pandas-gbq==0.26.1




paramiko==3.5.0




parsedatetime==2.6




pathspec==0.12.1




pendulum==3.0.0




pip==23.2.1




pipdeptree==2.23.1




platformdirs==4.3.6




pluggy==1.5.0




prison==0.2.1




prometheus_client==0.21.1




prompt_toolkit==3.0.50




propcache==0.2.1




proto-plus==1.26.0




protobuf==5.29.3




psutil==6.1.1




psycopg2-binary==2.9.10




pyarrow==16.1.0




pyarrow-hotfix==0.6




pyasn1==0.6.1




pyasn1_modules==0.4.0




pycparser==2.22




pydantic==2.10.6




pydantic_core==2.27.2




pydata-google-auth==1.9.1




pydot==1.4.2




Pygments==2.19.1




PyJWT==2.10.1




pymongo==4.11




PyMySQL==1.1.1




PyNaCl==1.5.0




pyOpenSSL==25.0.0




pyparsing==3.2.1




pytest==7.4.4




python-daemon==3.1.2




python-dateutil==2.9.0.post0




python-http-client==3.3.7




python-nvd3==0.16.0




python-slugify==8.0.4




pytimeparse==1.1.8




pytz==2025.1




PyYAML==6.0.2




redis==5.2.1




referencing==0.36.2




regex==2024.11.6




requests==2.32.3




requests-oauthlib==2.0.0




requests-toolbelt==1.0.0




rfc3339-validator==0.1.4




rich==13.9.4




rich-argparse==1.6.0




rpds-py==0.22.3




rsa==4.9




scikit-learn==1.6.1




scipy==1.15.1




SecretStorage==3.3.3




sendgrid==6.11.0




setproctitle==1.3.4




setuptools==75.8.0




shapely==2.0.7




six==1.17.0




sniffio==1.3.1




snowplow-tracker==1.0.4




sortedcontainers==2.4.0




SQLAlchemy==1.4.54




sqlalchemy-bigquery==1.12.1




SQLAlchemy-JSONField==1.0.2




sqlalchemy-spanner==1.8.0




SQLAlchemy-Utils==0.41.2




sqlfluff==2.3.3




sqllineage==1.4.8




sqlparse==0.5.3




sshtunnel==0.4.0




starkbank-ecdsa==2.2.0




statsd==4.0.1




tabulate==0.9.0




tblib==3.0.0




tenacity==9.0.0




tensorboard==2.18.0




tensorboard-data-server==0.7.2




tensorflow==2.18.0




tensorflow-io-gcs-filesystem==0.37.1




termcolor==2.5.0




text-unidecode==1.3




threadpoolctl==3.5.0




time-machine==2.16.0




tornado==6.4.2




tqdm==4.67.1




types-requests==2.32.0.20241016




typing_extensions==4.12.2




tzdata==2025.1




uc-micro-py==1.0.3




unicodecsv==0.14.1




universal_pathlib==0.2.6




uritemplate==4.1.1




urllib3==2.3.0




vine==5.1.0




virtualenv==20.29.1




wcwidth==0.2.13




websocket-client==1.8.0




websockets==14.2




Werkzeug==2.2.3




wheel==0.45.1




wirerope==1.0.0




wrapt==1.17.2




WTForms==3.1.2




yarl==1.18.3




zipp==3.21.0




zstandard==0.23.0










| 
February 13, 2025 | 
February 13, 2026 | 
No plans | 
| 
|

| 
composer-2.11.1-airflow-2.10.2 | 


3.11.8



| 





Packages







absl-py==2.1.0




agate==1.9.1




aiodebug==2.3.0




aiofiles==23.2.1




aiohappyeyeballs==2.4.4




aiohttp==3.11.11




aiomysql==0.2.0




aiosignal==1.3.2




aiosqlite==0.20.0




alembic==1.14.0




amqp==5.3.1




annotated-types==0.7.0




anyio==4.8.0




apache-airflow==2.10.2+composer




apache-airflow-providers-apache-beam==6.0.0




apache-airflow-providers-celery==3.8.5




apache-airflow-providers-cncf-kubernetes==10.1.0




apache-airflow-providers-common-compat==1.3.0




apache-airflow-providers-common-io==1.5.0




apache-airflow-providers-common-sql==1.21.0




apache-airflow-providers-dbt-cloud==4.0.0




apache-airflow-providers-fab==1.3.0




apache-airflow-providers-ftp==3.12.0




apache-airflow-providers-google==10.26.0




apache-airflow-providers-hashicorp==4.0.0




apache-airflow-providers-http==5.0.0




apache-airflow-providers-imap==3.8.0




apache-airflow-providers-mysql==6.0.0




apache-airflow-providers-openlineage==2.0.0




apache-airflow-providers-postgres==5.14.0




apache-airflow-providers-sendgrid==4.0.0




apache-airflow-providers-smtp==1.9.0




apache-airflow-providers-sqlite==4.0.0




apache-airflow-providers-ssh==4.0.0




apache-airflow-providers-standard==0.0.3




apache-beam==2.61.0




apispec==6.8.1




appdirs==1.4.4




argcomplete==3.5.3




asgiref==3.8.1




astunparse==1.6.3




attrs==24.3.0




babel==2.16.0




backoff==2.2.1




backports.tarfile==1.2.0




bcrypt==4.2.1




billiard==4.2.1




blinker==1.9.0




CacheControl==0.14.2




cachelib==0.9.0




cachetools==5.5.0




cattrs==24.1.2




celery==5.4.0




certifi==2024.12.14




cffi==1.17.1




chardet==5.2.0




charset-normalizer==3.4.1




click==8.1.8




click-didyoumean==0.3.1




click-plugins==1.1.1




click-repl==0.3.0




clickclick==20.10.2




cloudpickle==2.2.1




colorama==0.4.6




colorlog==6.9.0




ConfigUpdater==3.2




connexion==2.14.2




crcmod==1.7




cron-descriptor==1.4.5




croniter==6.0.0




cryptography==43.0.3




daff==1.3.46




db-dtypes==1.3.1




dbt-adapters==1.7.0




dbt-bigquery==1.9.1




dbt-common==1.10.0




dbt-core==1.8.8




dbt-extractor==0.5.1




dbt-semantic-interfaces==0.5.1




decorator==5.1.1




deepdiff==7.0.1




Deprecated==1.2.15




diff_cover==9.2.1




dill==0.3.1.1




distlib==0.3.9




dnspython==2.7.0




docopt==0.6.2




docstring_parser==0.16




durationpy==0.9




email_validator==2.2.0




fastavro==1.10.0




fasteners==0.19




filelock==3.15.4




firebase-admin==6.6.0




Flask==2.2.5




Flask-AppBuilder==4.5.0




Flask-Babel==2.0.0




Flask-Bcrypt==1.0.1




Flask-Caching==2.3.0




Flask-JWT-Extended==4.7.1




Flask-Limiter==3.10.0




Flask-Login==0.6.3




Flask-Session==0.5.0




Flask-SQLAlchemy==2.5.1




Flask-WTF==1.2.2




flatbuffers==24.12.23




flower==2.0.1




frozenlist==1.5.0




fsspec==2024.12.0




gast==0.6.0




gcloud-aio-auth==5.3.2




gcloud-aio-bigquery==7.1.0




gcloud-aio-storage==9.3.0




gcsfs==2024.12.0




google-ads==25.1.0




google-analytics-admin==0.23.3




google-api-core==2.24.0




google-api-python-client==2.158.0




google-apitools==0.5.32




google-auth==2.37.0




google-auth-httplib2==0.2.0




google-auth-oauthlib==1.2.1




google-cloud-access-context-manager==0.2.1




google-cloud-aiplatform==1.76.0




google-cloud-appengine-logging==1.5.0




google-cloud-asset==3.28.0




google-cloud-audit-log==0.3.0




google-cloud-automl==2.15.0




google-cloud-batch==0.17.33




google-cloud-bigquery==3.27.0




google-cloud-bigquery-datatransfer==3.18.0




google-cloud-bigtable==2.28.0




google-cloud-build==3.28.0




google-cloud-common==1.4.0




google-cloud-compute==1.23.0




google-cloud-container==2.55.0




google-cloud-core==2.4.1




google-cloud-datacatalog==3.24.1




google-cloud-datacatalog-lineage==0.3.11




google-cloud-datacatalog-lineage-producer-client==0.2.2




google-cloud-dataflow-client==0.8.15




google-cloud-dataform==0.5.14




google-cloud-dataplex==2.6.0




google-cloud-dataproc==5.16.0




google-cloud-dataproc-metastore==1.17.0




google-cloud-datastore==2.20.2




google-cloud-dlp==3.26.0




google-cloud-documentai==3.1.0




google-cloud-filestore==1.11.0




google-cloud-firestore==2.19.0




google-cloud-kms==3.2.1




google-cloud-language==2.16.0




google-cloud-logging==3.11.3




google-cloud-memcache==1.11.0




google-cloud-monitoring==2.25.0




google-cloud-orchestration-airflow==1.16.0




google-cloud-org-policy==1.12.0




google-cloud-os-config==1.19.0




google-cloud-os-login==2.16.0




google-cloud-pubsub==2.27.2




google-cloud-pubsublite==0.6.1




google-cloud-redis==2.17.0




google-cloud-resource-manager==1.14.0




google-cloud-run==0.10.14




google-cloud-secret-manager==2.22.0




google-cloud-spanner==3.51.0




google-cloud-speech==2.30.0




google-cloud-storage==2.19.0




google-cloud-storage-transfer==1.15.0




google-cloud-tasks==2.18.0




google-cloud-texttospeech==2.23.0




google-cloud-translate==3.19.0




google-cloud-videointelligence==2.15.0




google-cloud-vision==3.9.0




google-cloud-workflows==1.16.0




google-crc32c==1.6.0




google-pasta==0.2.0




google-re2==1.1.20240702




google-resumable-media==2.7.2




googleapis-common-protos==1.66.0




greenlet==3.1.1




grpc-google-iam-v1==0.14.0




grpc-interceptor==0.15.4




grpcio==1.65.5




grpcio-gcp==0.2.2




grpcio-status==1.62.3




gunicorn==23.0.0




h11==0.14.0




h5py==3.12.1




hdfs==2.7.3




httpcore==1.0.7




httplib2==0.22.0




httpx==0.28.1




humanize==4.11.0




hvac==2.3.0




idna==3.10




immutabledict==4.2.1




importlib-metadata==6.11.0




inflection==0.5.1




iniconfig==2.0.0




isodate==0.6.1




itsdangerous==2.2.0




jaraco.classes==3.4.0




jaraco.context==6.0.1




jaraco.functools==4.1.0




jeepney==0.8.0




Jinja2==3.1.5




jmespath==1.0.1




json-merge-patch==0.2




jsonpickle==3.4.2




jsonschema==4.23.0




jsonschema-specifications==2024.10.1




keras==3.8.0




keyring==25.5.0




keyrings.google-artifactregistry-auth==1.1.2




kombu==5.4.2




kubernetes==31.0.0




kubernetes_asyncio==30.3.1




lazy-object-proxy==1.10.0




leather==0.4.0




libclang==18.1.1




limits==4.0.0




linkify-it-py==2.0.3




lockfile==0.12.2




Logbook==1.5.3




looker-sdk==24.20.0




Mako==1.3.8




Markdown==3.7




markdown-it-py==3.0.0




MarkupSafe==3.0.2




marshmallow==3.25.1




marshmallow-oneofschema==3.1.1




marshmallow-sqlalchemy==0.28.2




mashumaro==3.15




mdit-py-plugins==0.4.2




mdurl==0.1.2




methodtools==0.4.7




minimal-snowplow-tracker==0.0.2




ml-dtypes==0.4.1




more-itertools==10.5.0




msgpack==1.1.0




multidict==6.1.0




mysql-connector-python==9.1.0




mysqlclient==2.2.7




namex==0.0.8




networkx==3.4.2




numpy==1.26.4




oauth2client==4.1.3




oauthlib==3.2.2




objsize==0.7.0




openlineage-integration-common==1.26.0




openlineage-python==1.26.0




openlineage_sql==1.26.0




opentelemetry-api==1.27.0




opentelemetry-exporter-otlp==1.27.0




opentelemetry-exporter-otlp-proto-common==1.27.0




opentelemetry-exporter-otlp-proto-grpc==1.27.0




opentelemetry-exporter-otlp-proto-http==1.27.0




opentelemetry-proto==1.27.0




opentelemetry-sdk==1.27.0




opentelemetry-semantic-conventions==0.48b0




opt_einsum==3.4.0




optree==0.13.1




ordered-set==4.1.0




orjson==3.10.14




overrides==6.5.0




packaging==24.2




pandas==2.1.4




pandas-gbq==0.26.1




paramiko==3.5.0




parsedatetime==2.6




pathspec==0.12.1




pendulum==3.0.0




pip==23.2.1




pipdeptree==2.23.1




platformdirs==4.3.6




pluggy==1.5.0




prison==0.2.1




prometheus_client==0.21.1




prompt_toolkit==3.0.48




propcache==0.2.1




proto-plus==1.25.0




protobuf==4.25.5




psutil==6.1.1




psycopg2-binary==2.9.10




pyarrow==16.1.0




pyarrow-hotfix==0.6




pyasn1==0.6.1




pyasn1_modules==0.4.0




pycparser==2.22




pydantic==2.10.5




pydantic_core==2.27.2




pydata-google-auth==1.9.0




pydot==1.4.2




Pygments==2.19.1




PyJWT==2.10.1




pymongo==4.10.1




PyMySQL==1.1.1




PyNaCl==1.5.0




pyOpenSSL==25.0.0




pyparsing==3.2.1




pytest==8.3.4




python-daemon==3.1.2




python-dateutil==2.9.0.post0




python-http-client==3.3.7




python-nvd3==0.16.0




python-slugify==8.0.4




pytimeparse==1.1.8




pytz==2024.2




PyYAML==6.0.2




redis==5.2.1




referencing==0.35.1




regex==2024.11.6




requests==2.32.3




requests-oauthlib==2.0.0




requests-toolbelt==1.0.0




rfc3339-validator==0.1.4




rich==13.9.4




rich-argparse==1.6.0




rpds-py==0.22.3




rsa==4.9




SecretStorage==3.3.3




sendgrid==6.11.0




setproctitle==1.3.4




setuptools==75.8.0




shapely==2.0.6




six==1.17.0




sniffio==1.3.1




sortedcontainers==2.4.0




SQLAlchemy==1.4.54




sqlalchemy-bigquery==1.12.0




SQLAlchemy-JSONField==1.0.2




sqlalchemy-spanner==1.8.0




SQLAlchemy-Utils==0.41.2




sqlfluff==2.3.3




sqllineage==1.4.8




sqlparse==0.5.3




sshtunnel==0.4.0




starkbank-ecdsa==2.2.0




statsd==4.0.1




tabulate==0.9.0




tblib==3.0.0




tenacity==9.0.0




tensorboard==2.18.0




tensorboard-data-server==0.7.2




tensorflow==2.18.0




tensorflow-io-gcs-filesystem==0.37.1




termcolor==2.5.0




text-unidecode==1.3




time-machine==2.16.0




tornado==6.4.2




tqdm==4.67.1




typing_extensions==4.12.2




tzdata==2024.2




uc-micro-py==1.0.3




unicodecsv==0.14.1




universal_pathlib==0.2.6




uritemplate==4.1.1




urllib3==2.2.3




vine==5.1.0




virtualenv==20.28.1




wcwidth==0.2.13




websocket-client==1.8.0




websockets==14.1




Werkzeug==2.2.3




wheel==0.45.1




wirerope==0.4.8




wrapt==1.17.1




WTForms==3.1.2




yarl==1.18.3




zipp==3.21.0




zstandard==0.23.0










| 
January 28, 2025 | 
January 28, 2026 | 
No plans | 
| 
|

| 
composer-2.11.1-airflow-2.9.3 | 


3.11.8



| 





Packages







absl-py==2.1.0




agate==1.9.1




aiodebug==2.3.0




aiofiles==23.2.1




aiohappyeyeballs==2.4.4




aiohttp==3.11.11




aiomysql==0.2.0




aiosignal==1.3.2




aiosqlite==0.20.0




alembic==1.14.0




amqp==5.3.1




annotated-types==0.7.0




anyio==4.8.0




apache-airflow==2.9.3+composer




apache-airflow-providers-apache-beam==6.0.0




apache-airflow-providers-celery==3.8.5




apache-airflow-providers-cncf-kubernetes==10.1.0




apache-airflow-providers-common-compat==1.3.0




apache-airflow-providers-common-io==1.5.0




apache-airflow-providers-common-sql==1.21.0




apache-airflow-providers-dbt-cloud==4.0.0




apache-airflow-providers-fab==1.2.2




apache-airflow-providers-ftp==3.12.0




apache-airflow-providers-google==10.26.0




apache-airflow-providers-hashicorp==4.0.0




apache-airflow-providers-http==5.0.0




apache-airflow-providers-imap==3.8.0




apache-airflow-providers-mysql==6.0.0




apache-airflow-providers-openlineage==2.0.0




apache-airflow-providers-postgres==5.14.0




apache-airflow-providers-sendgrid==4.0.0




apache-airflow-providers-smtp==1.9.0




apache-airflow-providers-sqlite==4.0.0




apache-airflow-providers-ssh==4.0.0




apache-airflow-providers-standard==0.0.3




apache-beam==2.61.0




apispec==6.8.1




appdirs==1.4.4




argcomplete==3.5.3




asgiref==3.8.1




astunparse==1.6.3




attrs==24.3.0




babel==2.16.0




backoff==2.2.1




backports.tarfile==1.2.0




bcrypt==4.2.1




billiard==4.2.1




blinker==1.9.0




CacheControl==0.14.2




cachelib==0.9.0




cachetools==5.5.0




cattrs==24.1.2




celery==5.4.0




certifi==2024.12.14




cffi==1.17.1




chardet==5.2.0




charset-normalizer==3.4.1




click==8.1.8




click-didyoumean==0.3.1




click-plugins==1.1.1




click-repl==0.3.0




clickclick==20.10.2




cloudpickle==2.2.1




colorama==0.4.6




colorlog==4.8.0




ConfigUpdater==3.2




connexion==2.14.2




crcmod==1.7




cron-descriptor==1.4.5




croniter==6.0.0




cryptography==43.0.3




daff==1.3.46




db-dtypes==1.3.1




dbt-adapters==1.7.0




dbt-bigquery==1.9.1




dbt-common==1.10.0




dbt-core==1.8.8




dbt-extractor==0.5.1




dbt-semantic-interfaces==0.5.1




decorator==5.1.1




deepdiff==7.0.1




Deprecated==1.2.15




diff_cover==9.2.1




dill==0.3.1.1




distlib==0.3.9




dnspython==2.7.0




docopt==0.6.2




docstring_parser==0.16




durationpy==0.9




email_validator==2.2.0




fastavro==1.10.0




fasteners==0.19




filelock==3.15.4




firebase-admin==6.6.0




Flask==2.2.5




Flask-AppBuilder==4.5.0




Flask-Babel==2.0.0




Flask-Bcrypt==1.0.1




Flask-Caching==2.3.0




Flask-JWT-Extended==4.7.1




Flask-Limiter==3.10.0




Flask-Login==0.6.3




Flask-Session==0.5.0




Flask-SQLAlchemy==2.5.1




Flask-WTF==1.2.2




flatbuffers==24.12.23




flower==2.0.1




frozenlist==1.5.0




fsspec==2024.12.0




gast==0.6.0




gcloud-aio-auth==5.3.2




gcloud-aio-bigquery==7.1.0




gcloud-aio-storage==9.3.0




gcsfs==2024.12.0




google-ads==25.1.0




google-analytics-admin==0.23.3




google-api-core==2.24.0




google-api-python-client==2.158.0




google-apitools==0.5.32




google-auth==2.37.0




google-auth-httplib2==0.2.0




google-auth-oauthlib==1.2.1




google-cloud-access-context-manager==0.2.1




google-cloud-aiplatform==1.76.0




google-cloud-appengine-logging==1.5.0




google-cloud-asset==3.28.0




google-cloud-audit-log==0.3.0




google-cloud-automl==2.15.0




google-cloud-batch==0.17.33




google-cloud-bigquery==3.27.0




google-cloud-bigquery-datatransfer==3.18.0




google-cloud-bigtable==2.28.0




google-cloud-build==3.28.0




google-cloud-common==1.4.0




google-cloud-compute==1.23.0




google-cloud-container==2.55.0




google-cloud-core==2.4.1




google-cloud-datacatalog==3.24.1




google-cloud-datacatalog-lineage==0.3.11




google-cloud-datacatalog-lineage-producer-client==0.2.2




google-cloud-dataflow-client==0.8.15




google-cloud-dataform==0.5.14




google-cloud-dataplex==2.6.0




google-cloud-dataproc==5.16.0




google-cloud-dataproc-metastore==1.17.0




google-cloud-datastore==2.20.2




google-cloud-dlp==3.26.0




google-cloud-documentai==3.1.0




google-cloud-filestore==1.11.0




google-cloud-firestore==2.19.0




google-cloud-kms==3.2.1




google-cloud-language==2.16.0




google-cloud-logging==3.11.3




google-cloud-memcache==1.11.0




google-cloud-monitoring==2.25.0




google-cloud-orchestration-airflow==1.16.0




google-cloud-org-policy==1.12.0




google-cloud-os-config==1.19.0




google-cloud-os-login==2.16.0




google-cloud-pubsub==2.27.2




google-cloud-pubsublite==0.6.1




google-cloud-redis==2.17.0




google-cloud-resource-manager==1.14.0




google-cloud-run==0.10.14




google-cloud-secret-manager==2.22.0




google-cloud-spanner==3.51.0




google-cloud-speech==2.30.0




google-cloud-storage==2.19.0




google-cloud-storage-transfer==1.15.0




google-cloud-tasks==2.18.0




google-cloud-texttospeech==2.23.0




google-cloud-translate==3.19.0




google-cloud-videointelligence==2.15.0




google-cloud-vision==3.9.0




google-cloud-workflows==1.16.0




google-crc32c==1.6.0




google-pasta==0.2.0




google-re2==1.1.20240702




google-resumable-media==2.7.2




googleapis-common-protos==1.66.0




greenlet==3.1.1




grpc-google-iam-v1==0.14.0




grpc-interceptor==0.15.4




grpcio==1.65.5




grpcio-gcp==0.2.2




grpcio-status==1.62.3




gunicorn==23.0.0




h11==0.14.0




h5py==3.12.1




hdfs==2.7.3




httpcore==1.0.7




httplib2==0.22.0




httpx==0.28.1




humanize==4.11.0




hvac==2.3.0




idna==3.10




immutabledict==4.2.1




importlib-metadata==6.11.0




inflection==0.5.1




iniconfig==2.0.0




isodate==0.6.1




itsdangerous==2.2.0




jaraco.classes==3.4.0




jaraco.context==6.0.1




jaraco.functools==4.1.0




jeepney==0.8.0




Jinja2==3.1.5




jmespath==1.0.1




json-merge-patch==0.2




jsonpickle==3.4.2




jsonschema==4.23.0




jsonschema-specifications==2024.10.1




keras==3.8.0




keyring==25.5.0




keyrings.google-artifactregistry-auth==1.1.2




kombu==5.4.2




kubernetes==31.0.0




kubernetes_asyncio==30.3.1




lazy-object-proxy==1.10.0




leather==0.4.0




libclang==18.1.1




limits==4.0.0




linkify-it-py==2.0.3




lockfile==0.12.2




Logbook==1.5.3




looker-sdk==24.20.0




Mako==1.3.8




Markdown==3.7




markdown-it-py==3.0.0




MarkupSafe==3.0.2




marshmallow==3.25.1




marshmallow-oneofschema==3.1.1




marshmallow-sqlalchemy==0.28.2




mashumaro==3.15




mdit-py-plugins==0.4.2




mdurl==0.1.2




methodtools==0.4.7




minimal-snowplow-tracker==0.0.2




ml-dtypes==0.4.1




more-itertools==10.5.0




msgpack==1.1.0




multidict==6.1.0




mysql-connector-python==9.1.0




mysqlclient==2.2.7




namex==0.0.8




networkx==3.4.2




numpy==1.26.4




oauth2client==4.1.3




oauthlib==3.2.2




objsize==0.7.0




openlineage-integration-common==1.26.0




openlineage-python==1.26.0




openlineage_sql==1.26.0




opentelemetry-api==1.27.0




opentelemetry-exporter-otlp==1.27.0




opentelemetry-exporter-otlp-proto-common==1.27.0




opentelemetry-exporter-otlp-proto-grpc==1.27.0




opentelemetry-exporter-otlp-proto-http==1.27.0




opentelemetry-proto==1.27.0




opentelemetry-sdk==1.27.0




opentelemetry-semantic-conventions==0.48b0




opt_einsum==3.4.0




optree==0.13.1




ordered-set==4.1.0




orjson==3.10.14




overrides==6.5.0




packaging==24.2




pandas==2.1.4




pandas-gbq==0.26.1




paramiko==3.5.0




parsedatetime==2.6




pathspec==0.12.1




pendulum==3.0.0




pip==23.2.1




pipdeptree==2.23.1




platformdirs==4.3.6




pluggy==1.5.0




prison==0.2.1




prometheus_client==0.21.1




prompt_toolkit==3.0.48




propcache==0.2.1




proto-plus==1.25.0




protobuf==4.25.5




psutil==6.1.1




psycopg2-binary==2.9.10




pyarrow==16.1.0




pyarrow-hotfix==0.6




pyasn1==0.6.1




pyasn1_modules==0.4.0




pycparser==2.22




pydantic==2.10.5




pydantic_core==2.27.2




pydata-google-auth==1.9.0




pydot==1.4.2




Pygments==2.19.1




PyJWT==2.10.1




pymongo==4.10.1




PyMySQL==1.1.1




PyNaCl==1.5.0




pyOpenSSL==25.0.0




pyparsing==3.2.1




pytest==7.4.4




python-daemon==3.1.2




python-dateutil==2.9.0.post0




python-http-client==3.3.7




python-nvd3==0.16.0




python-slugify==8.0.4




pytimeparse==1.1.8




pytz==2024.2




PyYAML==6.0.2




redis==5.2.1




referencing==0.35.1




regex==2024.11.6




requests==2.32.3




requests-oauthlib==2.0.0




requests-toolbelt==1.0.0




rfc3339-validator==0.1.4




rich==13.9.4




rich-argparse==1.6.0




rpds-py==0.22.3




rsa==4.9




SecretStorage==3.3.3




sendgrid==6.11.0




setproctitle==1.3.4




setuptools==75.8.0




shapely==2.0.6




six==1.17.0




sniffio==1.3.1




sortedcontainers==2.4.0




SQLAlchemy==1.4.54




sqlalchemy-bigquery==1.12.0




SQLAlchemy-JSONField==1.0.2




sqlalchemy-spanner==1.8.0




SQLAlchemy-Utils==0.41.2




sqlfluff==2.3.3




sqllineage==1.4.8




sqlparse==0.5.3




sshtunnel==0.4.0




starkbank-ecdsa==2.2.0




statsd==4.0.1




tabulate==0.9.0




tblib==3.0.0




tenacity==9.0.0




tensorboard==2.18.0




tensorboard-data-server==0.7.2




tensorflow==2.18.0




tensorflow-io-gcs-filesystem==0.37.1




termcolor==2.5.0




text-unidecode==1.3




time-machine==2.16.0




tornado==6.4.2




tqdm==4.67.1




typing_extensions==4.12.2




tzdata==2024.2




uc-micro-py==1.0.3




unicodecsv==0.14.1




universal_pathlib==0.2.6




uritemplate==4.1.1




urllib3==2.2.3




vine==5.1.0




virtualenv==20.28.1




wcwidth==0.2.13




websocket-client==1.8.0




websockets==14.1




Werkzeug==2.2.3




wheel==0.45.1




wirerope==0.4.8




wrapt==1.17.1




WTForms==3.1.2




yarl==1.18.3




zipp==3.21.0




zstandard==0.23.0










| 
January 28, 2025 | 
January 28, 2026 | 
No plans | 
| 
|

| 
composer-2.10.2-airflow-2.10.2 | 


3.11.8



| 





Packages







absl-py==2.1.0




agate==1.9.1




aiodebug==2.3.0




aiofiles==23.2.1




aiohappyeyeballs==2.4.4




aiohttp==3.10.11




aiosignal==1.3.2




alembic==1.14.0




amqp==5.3.1




annotated-types==0.7.0




anyio==4.7.0




apache-airflow==2.10.2+composer




apache-airflow-providers-apache-beam==5.9.1




apache-airflow-providers-celery==3.8.5




apache-airflow-providers-cncf-kubernetes==10.0.1




apache-airflow-providers-common-compat==1.2.2




apache-airflow-providers-common-io==1.4.2




apache-airflow-providers-common-sql==1.20.0




apache-airflow-providers-dbt-cloud==3.11.2




apache-airflow-providers-fab==1.3.0




apache-airflow-providers-ftp==3.11.1




apache-airflow-providers-google==10.26.0




apache-airflow-providers-hashicorp==3.8.0




apache-airflow-providers-http==4.13.3




apache-airflow-providers-imap==3.7.0




apache-airflow-providers-mysql==5.7.4




apache-airflow-providers-postgres==5.14.0




apache-airflow-providers-sendgrid==3.6.0




apache-airflow-providers-smtp==1.8.1




apache-airflow-providers-sqlite==3.9.1




apache-airflow-providers-ssh==3.14.0




apache-airflow-providers-standard==0.0.2




apache-beam==2.61.0




apispec==6.8.0




appdirs==1.4.4




argcomplete==3.5.2




asgiref==3.8.1




astunparse==1.6.3




attrs==24.3.0




babel==2.16.0




backoff==2.2.1




backports.tarfile==1.2.0




bcrypt==4.2.1




billiard==4.2.1




blinker==1.9.0




CacheControl==0.14.1




cachelib==0.9.0




cachetools==5.5.0




cattrs==24.1.2




celery==5.4.0




certifi==2024.12.14




cffi==1.17.1




chardet==5.2.0




charset-normalizer==3.4.1




click==8.1.8




click-didyoumean==0.3.1




click-plugins==1.1.1




click-repl==0.3.0




clickclick==20.10.2




cloudpickle==2.2.1




colorama==0.4.6




colorlog==6.9.0




ConfigUpdater==3.2




connexion==2.14.2




crcmod==1.7




cron-descriptor==1.4.5




croniter==6.0.0




cryptography==44.0.0




daff==1.3.46




db-dtypes==1.3.1




dbt-adapters==1.7.0




dbt-bigquery==1.9.0




dbt-common==1.10.0




dbt-core==1.8.8




dbt-extractor==0.5.1




dbt-semantic-interfaces==0.5.1




decorator==5.1.1




deepdiff==7.0.1




Deprecated==1.2.15




diff_cover==9.2.1




dill==0.3.1.1




distlib==0.3.9




dnspython==2.7.0




docopt==0.6.2




docstring_parser==0.16




durationpy==0.9




email_validator==2.2.0




fastavro==1.10.0




fasteners==0.19




filelock==3.16.1




firebase-admin==6.6.0




Flask==2.2.5




Flask-AppBuilder==4.5.0




Flask-Babel==2.0.0




Flask-Bcrypt==1.0.1




Flask-Caching==2.3.0




Flask-JWT-Extended==4.7.1




Flask-Limiter==3.9.2




Flask-Login==0.6.3




Flask-Session==0.5.0




Flask-SQLAlchemy==2.5.1




Flask-WTF==1.2.2




flatbuffers==24.12.23




flower==2.0.1




frozenlist==1.5.0




fsspec==2024.12.0




gast==0.6.0




gcloud-aio-auth==5.3.2




gcloud-aio-bigquery==7.1.0




gcloud-aio-storage==9.3.0




gcsfs==2024.12.0




google-ads==25.1.0




google-analytics-admin==0.23.3




google-api-core==2.24.0




google-api-python-client==2.156.0




google-apitools==0.5.32




google-auth==2.37.0




google-auth-httplib2==0.2.0




google-auth-oauthlib==1.2.1




google-cloud-access-context-manager==0.2.1




google-cloud-aiplatform==1.75.0




google-cloud-appengine-logging==1.5.0




google-cloud-asset==3.28.0




google-cloud-audit-log==0.3.0




google-cloud-automl==2.15.0




google-cloud-batch==0.17.32




google-cloud-bigquery==3.27.0




google-cloud-bigquery-datatransfer==3.18.0




google-cloud-bigtable==2.27.0




google-cloud-build==3.28.0




google-cloud-common==1.4.0




google-cloud-compute==1.23.0




google-cloud-container==2.55.0




google-cloud-core==2.4.1




google-cloud-datacatalog==3.24.1




google-cloud-datacatalog-lineage==0.3.11




google-cloud-datacatalog-lineage-producer-client==0.2.2




google-cloud-dataflow-client==0.8.15




google-cloud-dataform==0.5.14




google-cloud-dataplex==2.5.0




google-cloud-dataproc==5.16.0




google-cloud-dataproc-metastore==1.17.0




google-cloud-datastore==2.20.2




google-cloud-dlp==3.26.0




google-cloud-documentai==3.1.0




google-cloud-filestore==1.11.0




google-cloud-firestore==2.19.0




google-cloud-kms==3.2.1




google-cloud-language==2.16.0




google-cloud-logging==3.11.3




google-cloud-memcache==1.11.0




google-cloud-monitoring==2.24.0




google-cloud-orchestration-airflow==1.16.0




google-cloud-org-policy==1.11.1




google-cloud-os-config==1.19.0




google-cloud-os-login==2.16.0




google-cloud-pubsub==2.27.1




google-cloud-pubsublite==0.6.1




google-cloud-redis==2.17.0




google-cloud-resource-manager==1.14.0




google-cloud-run==0.10.14




google-cloud-secret-manager==2.22.0




google-cloud-spanner==3.51.0




google-cloud-speech==2.29.0




google-cloud-storage==2.19.0




google-cloud-storage-transfer==1.15.0




google-cloud-tasks==2.18.0




google-cloud-texttospeech==2.23.0




google-cloud-translate==3.19.0




google-cloud-videointelligence==2.15.0




google-cloud-vision==3.9.0




google-cloud-workflows==1.16.0




google-crc32c==1.6.0




google-pasta==0.2.0




google-re2==1.1.20240702




google-resumable-media==2.7.2




googleapis-common-protos==1.66.0




greenlet==3.1.1




grpc-google-iam-v1==0.13.1




grpc-interceptor==0.15.4




grpcio==1.65.5




grpcio-gcp==0.2.2




grpcio-status==1.62.3




gunicorn==23.0.0




h11==0.14.0




h5py==3.12.1




hdfs==2.7.3




httpcore==1.0.7




httplib2==0.22.0




httpx==0.28.1




humanize==4.11.0




hvac==2.3.0




idna==3.10




immutabledict==4.2.1




importlib-metadata==6.11.0




inflection==0.5.1




iniconfig==2.0.0




isodate==0.6.1




itsdangerous==2.2.0




jaraco.classes==3.4.0




jaraco.context==6.0.1




jaraco.functools==4.1.0




jeepney==0.8.0




Jinja2==3.1.5




jmespath==1.0.1




json-merge-patch==0.2




jsonpickle==3.4.2




jsonschema==4.23.0




jsonschema-specifications==2024.10.1




keras==3.7.0




keyring==25.6.0




keyrings.google-artifactregistry-auth==1.1.2




kombu==5.4.2




kubernetes==31.0.0




kubernetes_asyncio==30.3.1




lazy-object-proxy==1.10.0




leather==0.4.0




libclang==18.1.1




limits==3.14.1




linkify-it-py==2.0.3




lockfile==0.12.2




Logbook==1.5.3




looker-sdk==24.20.0




Mako==1.3.8




Markdown==3.7




markdown-it-py==3.0.0




MarkupSafe==3.0.2




marshmallow==3.23.2




marshmallow-oneofschema==3.1.1




marshmallow-sqlalchemy==0.28.2




mashumaro==3.15




mdit-py-plugins==0.4.2




mdurl==0.1.2




methodtools==0.4.7




minimal-snowplow-tracker==0.0.2




ml-dtypes==0.4.1




more-itertools==10.5.0




msgpack==1.1.0




multidict==6.1.0




mysql-connector-python==9.1.0




mysqlclient==2.2.6




namex==0.0.8




networkx==3.4.2




numpy==1.26.4




oauth2client==4.1.3




oauthlib==3.2.2




objsize==0.7.0




opentelemetry-api==1.27.0




opentelemetry-exporter-otlp==1.27.0




opentelemetry-exporter-otlp-proto-common==1.27.0




opentelemetry-exporter-otlp-proto-grpc==1.27.0




opentelemetry-exporter-otlp-proto-http==1.27.0




opentelemetry-proto==1.27.0




opentelemetry-sdk==1.27.0




opentelemetry-semantic-conventions==0.48b0




opt_einsum==3.4.0




optree==0.13.1




ordered-set==4.1.0




orjson==3.10.12




overrides==6.5.0




packaging==24.2




pandas==2.1.4




pandas-gbq==0.26.0




paramiko==3.5.0




parsedatetime==2.6




pathspec==0.12.1




pendulum==3.0.0




pip==23.2.1




pipdeptree==2.23.1




platformdirs==4.3.6




pluggy==1.5.0




prison==0.2.1




prometheus_client==0.21.1




prompt_toolkit==3.0.48




propcache==0.2.1




proto-plus==1.25.0




protobuf==4.25.5




psutil==6.1.1




psycopg2-binary==2.9.10




pyarrow==16.1.0




pyarrow-hotfix==0.6




pyasn1==0.6.1




pyasn1_modules==0.4.0




pycparser==2.22




pydantic==2.10.4




pydantic_core==2.27.2




pydata-google-auth==1.9.0




pydot==1.4.2




Pygments==2.18.0




PyJWT==2.10.1




pymongo==4.10.1




PyNaCl==1.5.0




pyOpenSSL==24.3.0




pyparsing==3.2.0




pytest==8.3.4




python-daemon==3.1.2




python-dateutil==2.9.0.post0




python-http-client==3.3.7




python-nvd3==0.16.0




python-slugify==8.0.4




pytimeparse==1.1.8




pytz==2024.2




PyYAML==6.0.2




redis==5.2.1




referencing==0.35.1




regex==2024.11.6




requests==2.32.3




requests-oauthlib==2.0.0




requests-toolbelt==1.0.0




rfc3339-validator==0.1.4




rich==13.9.4




rich-argparse==1.6.0




rpds-py==0.22.3




rsa==4.9




SecretStorage==3.3.3




sendgrid==6.11.0




setproctitle==1.3.4




setuptools==75.6.0




shapely==2.0.6




six==1.17.0




sniffio==1.3.1




sortedcontainers==2.4.0




SQLAlchemy==1.4.54




sqlalchemy-bigquery==1.12.0




SQLAlchemy-JSONField==1.0.2




sqlalchemy-spanner==1.8.0




SQLAlchemy-Utils==0.41.2




sqlfluff==2.3.3




sqllineage==1.4.8




sqlparse==0.5.3




sshtunnel==0.4.0




starkbank-ecdsa==2.2.0




statsd==4.0.1




tabulate==0.9.0




tblib==3.0.0




tenacity==9.0.0




tensorboard==2.18.0




tensorboard-data-server==0.7.2




tensorflow==2.18.0




tensorflow-io-gcs-filesystem==0.37.1




termcolor==2.5.0




text-unidecode==1.3




time-machine==2.16.0




tornado==6.4.2




tqdm==4.67.1




typing_extensions==4.12.2




tzdata==2024.2




uc-micro-py==1.0.3




unicodecsv==0.14.1




universal_pathlib==0.2.6




uritemplate==4.1.1




urllib3==2.3.0




vine==5.1.0




virtualenv==20.28.0




wcwidth==0.2.13




websocket-client==1.8.0




websockets==14.1




Werkzeug==2.2.3




wheel==0.45.1




wirerope==0.4.8




wrapt==1.17.0




WTForms==3.1.2




yarl==1.18.3




zipp==3.21.0




zstandard==0.23.0










| 
January 10, 2025 | 
January 10, 2026 | 
No plans | 
Extended upgrade timeline version | 
|

| 
composer-2.10.2-airflow-2.9.3 | 


3.11.8



| 





Packages







absl-py==2.1.0




agate==1.9.1




aiodebug==2.3.0




aiofiles==23.2.1




aiohappyeyeballs==2.4.4




aiohttp==3.10.11




aiosignal==1.3.2




alembic==1.14.0




amqp==5.3.1




annotated-types==0.7.0




anyio==4.7.0




apache-airflow==2.9.3+composer




apache-airflow-providers-apache-beam==5.9.1




apache-airflow-providers-celery==3.8.5




apache-airflow-providers-cncf-kubernetes==10.0.1




apache-airflow-providers-common-compat==1.2.2




apache-airflow-providers-common-io==1.4.2




apache-airflow-providers-common-sql==1.20.0




apache-airflow-providers-dbt-cloud==3.11.2




apache-airflow-providers-fab==1.2.2




apache-airflow-providers-ftp==3.11.1




apache-airflow-providers-google==10.26.0




apache-airflow-providers-hashicorp==3.8.0




apache-airflow-providers-http==4.13.3




apache-airflow-providers-imap==3.7.0




apache-airflow-providers-mysql==5.7.4




apache-airflow-providers-postgres==5.14.0




apache-airflow-providers-sendgrid==3.6.0




apache-airflow-providers-smtp==1.8.1




apache-airflow-providers-sqlite==3.9.1




apache-airflow-providers-ssh==3.14.0




apache-airflow-providers-standard==0.0.2




apache-beam==2.61.0




apispec==6.8.0




appdirs==1.4.4




argcomplete==3.5.2




asgiref==3.8.1




astunparse==1.6.3




attrs==24.3.0




babel==2.16.0




backoff==2.2.1




backports.tarfile==1.2.0




bcrypt==4.2.1




billiard==4.2.1




blinker==1.9.0




CacheControl==0.14.1




cachelib==0.9.0




cachetools==5.5.0




cattrs==24.1.2




celery==5.4.0




certifi==2024.12.14




cffi==1.17.1




chardet==5.2.0




charset-normalizer==3.4.1




click==8.1.8




click-didyoumean==0.3.1




click-plugins==1.1.1




click-repl==0.3.0




clickclick==20.10.2




cloudpickle==2.2.1




colorama==0.4.6




colorlog==4.8.0




ConfigUpdater==3.2




connexion==2.14.2




crcmod==1.7




cron-descriptor==1.4.5




croniter==6.0.0




cryptography==44.0.0




daff==1.3.46




db-dtypes==1.3.1




dbt-adapters==1.7.0




dbt-bigquery==1.9.0




dbt-common==1.10.0




dbt-core==1.8.8




dbt-extractor==0.5.1




dbt-semantic-interfaces==0.5.1




decorator==5.1.1




deepdiff==7.0.1




Deprecated==1.2.15




diff_cover==9.2.1




dill==0.3.1.1




distlib==0.3.9




dnspython==2.7.0




docopt==0.6.2




docstring_parser==0.16




durationpy==0.9




email_validator==2.2.0




fastavro==1.10.0




fasteners==0.19




filelock==3.16.1




firebase-admin==6.6.0




Flask==2.2.5




Flask-AppBuilder==4.5.0




Flask-Babel==2.0.0




Flask-Bcrypt==1.0.1




Flask-Caching==2.3.0




Flask-JWT-Extended==4.7.1




Flask-Limiter==3.9.2




Flask-Login==0.6.3




Flask-Session==0.5.0




Flask-SQLAlchemy==2.5.1




Flask-WTF==1.2.2




flatbuffers==24.12.23




flower==2.0.1




frozenlist==1.5.0




fsspec==2024.12.0




gast==0.6.0




gcloud-aio-auth==5.3.2




gcloud-aio-bigquery==7.1.0




gcloud-aio-storage==9.3.0




gcsfs==2024.12.0




google-ads==25.1.0




google-analytics-admin==0.23.3




google-api-core==2.24.0




google-api-python-client==2.156.0




google-apitools==0.5.32




google-auth==2.37.0




google-auth-httplib2==0.2.0




google-auth-oauthlib==1.2.1




google-cloud-access-context-manager==0.2.1




google-cloud-aiplatform==1.75.0




google-cloud-appengine-logging==1.5.0




google-cloud-asset==3.28.0




google-cloud-audit-log==0.3.0




google-cloud-automl==2.15.0




google-cloud-batch==0.17.32




google-cloud-bigquery==3.27.0




google-cloud-bigquery-datatransfer==3.18.0




google-cloud-bigtable==2.27.0




google-cloud-build==3.28.0




google-cloud-common==1.4.0




google-cloud-compute==1.23.0




google-cloud-container==2.55.0




google-cloud-core==2.4.1




google-cloud-datacatalog==3.24.1




google-cloud-datacatalog-lineage==0.3.11




google-cloud-datacatalog-lineage-producer-client==0.2.2




google-cloud-dataflow-client==0.8.15




google-cloud-dataform==0.5.14




google-cloud-dataplex==2.5.0




google-cloud-dataproc==5.16.0




google-cloud-dataproc-metastore==1.17.0




google-cloud-datastore==2.20.2




google-cloud-dlp==3.26.0




google-cloud-documentai==3.1.0




google-cloud-filestore==1.11.0




google-cloud-firestore==2.19.0




google-cloud-kms==3.2.1




google-cloud-language==2.16.0




google-cloud-logging==3.11.3




google-cloud-memcache==1.11.0




google-cloud-monitoring==2.24.0




google-cloud-orchestration-airflow==1.16.0




google-cloud-org-policy==1.11.1




google-cloud-os-config==1.19.0




google-cloud-os-login==2.16.0




google-cloud-pubsub==2.27.1




google-cloud-pubsublite==0.6.1




google-cloud-redis==2.17.0




google-cloud-resource-manager==1.14.0




google-cloud-run==0.10.14




google-cloud-secret-manager==2.22.0




google-cloud-spanner==3.51.0




google-cloud-speech==2.29.0




google-cloud-storage==2.19.0




google-cloud-storage-transfer==1.15.0




google-cloud-tasks==2.18.0




google-cloud-texttospeech==2.23.0




google-cloud-translate==3.19.0




google-cloud-videointelligence==2.15.0




google-cloud-vision==3.9.0




google-cloud-workflows==1.16.0




google-crc32c==1.6.0




google-pasta==0.2.0




google-re2==1.1.20240702




google-resumable-media==2.7.2




googleapis-common-protos==1.66.0




greenlet==3.1.1




grpc-google-iam-v1==0.13.1




grpc-interceptor==0.15.4




grpcio==1.65.5




grpcio-gcp==0.2.2




grpcio-status==1.62.3




gunicorn==23.0.0




h11==0.14.0




h5py==3.12.1




hdfs==2.7.3




httpcore==1.0.7




httplib2==0.22.0




httpx==0.28.1




humanize==4.11.0




hvac==2.3.0




idna==3.10




immutabledict==4.2.1




importlib-metadata==6.11.0




inflection==0.5.1




iniconfig==2.0.0




isodate==0.6.1




itsdangerous==2.2.0




jaraco.classes==3.4.0




jaraco.context==6.0.1




jaraco.functools==4.1.0




jeepney==0.8.0




Jinja2==3.1.5




jmespath==1.0.1




json-merge-patch==0.2




jsonpickle==3.4.2




jsonschema==4.23.0




jsonschema-specifications==2024.10.1




keras==3.7.0




keyring==25.6.0




keyrings.google-artifactregistry-auth==1.1.2




kombu==5.4.2




kubernetes==31.0.0




kubernetes_asyncio==30.3.1




lazy-object-proxy==1.10.0




leather==0.4.0




libclang==18.1.1




limits==3.14.1




linkify-it-py==2.0.3




lockfile==0.12.2




Logbook==1.5.3




looker-sdk==24.20.0




Mako==1.3.8




Markdown==3.7




markdown-it-py==3.0.0




MarkupSafe==3.0.2




marshmallow==3.23.2




marshmallow-oneofschema==3.1.1




marshmallow-sqlalchemy==0.28.2




mashumaro==3.15




mdit-py-plugins==0.4.2




mdurl==0.1.2




methodtools==0.4.7




minimal-snowplow-tracker==0.0.2




ml-dtypes==0.4.1




more-itertools==10.5.0




msgpack==1.1.0




multidict==6.1.0




mysql-connector-python==9.1.0




mysqlclient==2.2.6




namex==0.0.8




networkx==3.4.2




numpy==1.26.4




oauth2client==4.1.3




oauthlib==3.2.2




objsize==0.7.0




opentelemetry-api==1.27.0




opentelemetry-exporter-otlp==1.27.0




opentelemetry-exporter-otlp-proto-common==1.27.0




opentelemetry-exporter-otlp-proto-grpc==1.27.0




opentelemetry-exporter-otlp-proto-http==1.27.0




opentelemetry-proto==1.27.0




opentelemetry-sdk==1.27.0




opentelemetry-semantic-conventions==0.48b0




opt_einsum==3.4.0




optree==0.13.1




ordered-set==4.1.0




orjson==3.10.12




overrides==6.5.0




packaging==24.2




pandas==2.1.4




pandas-gbq==0.26.0




paramiko==3.5.0




parsedatetime==2.6




pathspec==0.12.1




pendulum==3.0.0




pip==23.2.1




pipdeptree==2.23.1




platformdirs==4.3.6




pluggy==1.5.0




prison==0.2.1




prometheus_client==0.21.1




prompt_toolkit==3.0.48




propcache==0.2.1




proto-plus==1.25.0




protobuf==4.25.5




psutil==6.1.1




psycopg2-binary==2.9.10




pyarrow==16.1.0




pyarrow-hotfix==0.6




pyasn1==0.6.1




pyasn1_modules==0.4.0




pycparser==2.22




pydantic==2.10.4




pydantic_core==2.27.2




pydata-google-auth==1.9.0




pydot==1.4.2




Pygments==2.18.0




PyJWT==2.10.1




pymongo==4.10.1




PyNaCl==1.5.0




pyOpenSSL==24.3.0




pyparsing==3.2.0




pytest==7.4.4




python-daemon==3.1.2




python-dateutil==2.9.0.post0




python-http-client==3.3.7




python-nvd3==0.16.0




python-slugify==8.0.4




pytimeparse==1.1.8




pytz==2024.2




PyYAML==6.0.2




redis==5.2.1




referencing==0.35.1




regex==2024.11.6




requests==2.32.3




requests-oauthlib==2.0.0




requests-toolbelt==1.0.0




rfc3339-validator==0.1.4




rich==13.9.4




rich-argparse==1.6.0




rpds-py==0.22.3




rsa==4.9




SecretStorage==3.3.3




sendgrid==6.11.0




setproctitle==1.3.4




setuptools==75.6.0




shapely==2.0.6




six==1.17.0




sniffio==1.3.1




sortedcontainers==2.4.0




SQLAlchemy==1.4.54




sqlalchemy-bigquery==1.12.0




SQLAlchemy-JSONField==1.0.2




sqlalchemy-spanner==1.8.0




SQLAlchemy-Utils==0.41.2




sqlfluff==2.3.3




sqllineage==1.4.8




sqlparse==0.5.3




sshtunnel==0.4.0




starkbank-ecdsa==2.2.0




statsd==4.0.1




tabulate==0.9.0




tblib==3.0.0




tenacity==9.0.0




tensorboard==2.18.0




tensorboard-data-server==0.7.2




tensorflow==2.18.0




tensorflow-io-gcs-filesystem==0.37.1




termcolor==2.5.0




text-unidecode==1.3




time-machine==2.16.0




tornado==6.4.2




tqdm==4.67.1




typing_extensions==4.12.2




tzdata==2024.2




uc-micro-py==1.0.3




unicodecsv==0.14.1




universal_pathlib==0.2.6




uritemplate==4.1.1




urllib3==2.3.0




vine==5.1.0




virtualenv==20.28.0




wcwidth==0.2.13




websocket-client==1.8.0




websockets==14.1




Werkzeug==2.2.3




wheel==0.45.1




wirerope==0.4.8




wrapt==1.17.0




WTForms==3.1.2




yarl==1.18.3




zipp==3.21.0




zstandard==0.23.0










| 
January 10, 2025 | 
January 10, 2026 | 
No plans | 
Extended upgrade timeline version | 
|

| 
composer-2.10.1-airflow-2.10.2 | 


3.11.8



| 


| 
December 11, 2024 | 
December 11, 2025 | 
No plans | 
Extended upgrade timeline version | 
|

| 
composer-2.10.1-airflow-2.9.3 | 


3.11.8



| 


| 
December 11, 2024 | 
December 11, 2025 | 
No plans | 
Extended upgrade timeline version | 
|

| 
composer-2.10.0-airflow-2.10.2 | 


3.11.8



| 


| 
December 05, 2024 | 
December 05, 2025 | 
No plans | 
| 
|

| 
composer-2.10.0-airflow-2.9.3 | 


3.11.8



| 


| 
December 05, 2024 | 
December 05, 2025 | 
No plans | 
| 
|

| 
composer-2.9.11-airflow-2.10.2 | 


3.11.8



| 


| 
November 13, 2024 | 
November 13, 2025 | 
No plans | 
| 
|

| 
composer-2.9.11-airflow-2.9.3 | 


3.11.8



| 


| 
November 13, 2024 | 
November 13, 2025 | 
No plans | 
| 
|

| 
composer-2.9.11-airflow-2.7.3 | 


3.11.8



| 


| 
November 13, 2024 | 
November 13, 2025 | 
No plans | 
| 
|

| 
composer-2.9.10-airflow-2.9.3 | 


3.11.8



| 


| 
November 06, 2024 | 
November 06, 2025 | 
No plans | 
| 
|

| 
composer-2.9.10-airflow-2.7.3 | 


3.11.8



| 


| 
November 06, 2024 | 
November 06, 2025 | 
No plans | 
| 
|

| 
composer-2.9.9-airflow-2.9.3 | 


3.11.8



| 


| 
October 30, 2024 | 
October 30, 2025 | 
No plans | 
| 
|

| 
composer-2.9.9-airflow-2.7.3 | 


3.11.8



| 


| 
October 30, 2024 | 
October 30, 2025 | 
No plans | 
| 
|

| 
composer-2.9.8-airflow-2.9.3 | 


3.11.8



| 


| 
October 22, 2024 | 
October 22, 2025 | 
No plans | 
| 
|

| 
composer-2.9.8-airflow-2.7.3 | 


3.11.8



| 


| 
October 22, 2024 | 
October 22, 2025 | 
No plans | 
| 
|

| 
composer-2.9.7-airflow-2.9.3 | 


3.11.8



| 


| 
October 16, 2024 | 
October 16, 2025 | 
No plans | 
Extended upgrade timeline version | 
|

| 
composer-2.9.7-airflow-2.7.3 | 


3.11.8



| 


| 
October 16, 2024 | 
October 16, 2025 | 
No plans | 
Extended upgrade timeline version | 
|

| 
composer-2.9.6-airflow-2.9.3 | 


3.11.8



| 


| 
October 08, 2024 | 
October 08, 2025 | 
No plans | 
| 
|

| 
composer-2.9.6-airflow-2.9.1 | 


3.11.8



| 


| 
October 08, 2024 | 
October 08, 2025 | 
No plans | 
| 
|

| 
composer-2.9.6-airflow-2.7.3 | 


3.11.8



| 


| 
October 08, 2024 | 
October 08, 2025 | 
No plans | 
| 
|

| 
composer-2.9.5-airflow-2.9.3 | 


3.11.8



| 


| 
October 01, 2024 | 
October 01, 2025 | 
No plans | 
| 
|

| 
composer-2.9.5-airflow-2.9.1 | 


3.11.8



| 


| 
October 01, 2024 | 
October 01, 2025 | 
No plans | 
| 
|

| 
composer-2.9.5-airflow-2.7.3 | 


3.11.8



| 


| 
October 01, 2024 | 
October 01, 2025 | 
No plans | 
| 
|

| 
composer-2.9.4-airflow-2.9.3 | 


3.11.8



| 


| 
September 18, 2024 | 
September 18, 2025 | 
No plans | 
| 
|

| 
composer-2.9.4-airflow-2.9.1 | 


3.11.8



| 


| 
September 18, 2024 | 
September 18, 2025 | 
No plans | 
| 
|

| 
composer-2.9.4-airflow-2.7.3 | 


3.11.8



| 


| 
September 18, 2024 | 
September 18, 2025 | 
No plans | 
| 
|

| 
composer-2.9.3-airflow-2.9.1 | 


3.11.8



| 


| 
September 02, 2024 | 
September 02, 2025 | 
No plans | 
| 
|

| 
composer-2.9.3-airflow-2.7.3 | 


3.11.8



| 


| 
September 02, 2024 | 
September 02, 2025 | 
No plans | 
| 
|

| 
composer-2.9.2-airflow-2.9.1 | 


3.11.8



| 


| 
August 22, 2024 | 
August 22, 2025 | 
No plans | 
| 
|

| 
composer-2.9.2-airflow-2.7.3 | 


3.11.8



| 


| 
August 22, 2024 | 
August 22, 2025 | 
No plans | 
| 
|

| 
composer-2.9.1-airflow-2.9.1 | 


3.11.8



| 


| 
August 13, 2024 | 
August 13, 2025 | 
No plans | 
| 
|

| 
composer-2.9.1-airflow-2.7.3 | 


3.11.8



| 


| 
August 13, 2024 | 
August 13, 2025 | 
No plans | 
| 
|

| 
composer-2.9.0-airflow-2.9.1 | 


3.11.8



| 


| 
August 08, 2024 | 
August 08, 2025 | 
No plans | 
| 
|

| 
composer-2.9.0-airflow-2.7.3 | 


3.11.8



| 


| 
August 08, 2024 | 
August 08, 2025 | 
No plans | 
| 
|

| 
composer-2.8.8-airflow-2.9.1 | 


3.11.8



| 


| 
August 01, 2024 | 
August 01, 2025 | 
No plans | 
| 
|

| 
composer-2.8.8-airflow-2.7.3 | 


3.11.8



| 


| 
August 01, 2024 | 
August 01, 2025 | 
No plans | 
| 
|

| 
composer-2.8.7-airflow-2.9.1 | 


3.11.8



| 


| 
July 25, 2024 | 
July 25, 2025 | 
No plans | 
| 
|

| 
composer-2.8.7-airflow-2.7.3 | 


3.11.8



| 


| 
July 25, 2024 | 
July 25, 2025 | 
No plans | 
| 
|

| 
composer-2.8.7-airflow-2.6.3 | 


3.11.8



| 


| 
July 25, 2024 | 
July 25, 2025 | 
No plans | 
| 
|


| 
composer-2.8.6-airflow-2.9.1 | 


3.11.8



| 


| 
July 17, 2024 | 
July 17, 2025 | 
No plans | 
Extended upgrade timeline version | 
|


| 
composer-2.8.6-airflow-2.7.3 | 


3.11.8



| 


| 
July 17, 2024 | 
July 17, 2025 | 
No plans | 
Extended upgrade timeline version | 
|


| 
composer-2.8.6-airflow-2.6.3 | 


3.11.8



| 


| 
July 17, 2024 | 
July 17, 2025 | 
No plans | 
Extended upgrade timeline version | 
|

| 
composer-2.8.5-airflow-2.7.3 | 


3.11.8



| 


| 
July 09, 2024 | 
July 09, 2025 | 
No plans | 
| 
|

| 
composer-2.8.5-airflow-2.6.3 | 


3.11.8



| 


| 
July 09, 2024 | 
July 09, 2025 | 
No plans | 
| 
|

| 
composer-2.8.4-airflow-2.7.3 | 


3.11.8



| 


| 
July 02, 2024 | 
July 02, 2025 | 
No plans | 
| 
|

| 
composer-2.8.4-airflow-2.6.3 | 


3.11.8



| 


| 
July 02, 2024 | 
July 02, 2025 | 
No plans | 
| 
|


| 
composer-2.8.3-airflow-2.7.3 | 


3.11.8



| 


| 
June 20, 2024 | 
June 20, 2025 | 
No plans | 
Extended upgrade timeline version | 
|


| 
composer-2.8.3-airflow-2.6.3 | 


3.11.8



| 


| 
June 20, 2024 | 
June 20, 2025 | 
No plans | 
Extended upgrade timeline version | 
|

| 
composer-2.8.2-airflow-2.7.3 | 


3.11.8



| 


| 
June 05, 2024 | 
June 05, 2025 | 
No plans | 
| 
|

| 
composer-2.8.2-airflow-2.6.3 | 


3.11.8



| 


| 
June 05, 2024 | 
June 05, 2025 | 
No plans | 
| 
|

| 
composer-2.8.1-airflow-2.7.3 | 


3.11.8



| 


| 
May 27, 2024 | 
May 27, 2025 | 
No plans | 
| 
|

| 
composer-2.8.1-airflow-2.6.3 | 


3.11.8



| 


| 
May 27, 2024 | 
May 27, 2025 | 
No plans | 
| 
|

| 
composer-2.8.0-airflow-2.7.3 | 


3.11.8



| 


| 
May 11, 2024 | 
May 11, 2025 | 
No plans | 
| 
|

| 
composer-2.8.0-airflow-2.6.3 | 


3.11.8



| 


| 
May 11, 2024 | 
May 11, 2025 | 
No plans | 
| 
|

| 
composer-2.7.1-airflow-2.7.3 | 


3.11.8



| 


| 
April 29, 2024 | 
April 29, 2025 | 
No plans | 
| 
|

| 
composer-2.7.1-airflow-2.6.3 | 


3.11.8



| 


| 
April 29, 2024 | 
April 29, 2025 | 
No plans | 
| 
|

| 
composer-2.7.0-airflow-2.7.3 | 


3.11.8



| 


| 
April 18, 2024 | 
April 18, 2025 | 
No plans | 
| 
|

| 
composer-2.7.0-airflow-2.6.3 | 


3.11.8



| 


| 
April 18, 2024 | 
April 18, 2025 | 
No plans | 
| 
|

| 
composer-2.6.6-airflow-2.7.3 | 


3.11.5



| 


| 
March 26, 2024 | 
March 26, 2025 | 
No plans | 
| 
|

| 
composer-2.6.6-airflow-2.6.3 | 


3.11.5



| 


| 
March 26, 2024 | 
March 26, 2025 | 
No plans | 
| 
|

| 
composer-2.6.6-airflow-2.5.3 | 


3.8.12



| 


| 
March 26, 2024 | 
March 26, 2025 | 
No plans | 
| 
|


| 
composer-2.6.5-airflow-2.7.3 | 


3.11.5



| 


| 
March 19, 2024 | 
March 19, 2025 | 
No plans | 
Extended upgrade timeline version | 
|


| 
composer-2.6.5-airflow-2.6.3 | 


3.11.5



| 


| 
March 19, 2024 | 
March 19, 2025 | 
No plans | 
Extended upgrade timeline version | 
|


| 
composer-2.6.5-airflow-2.5.3 | 


3.8.12



| 


| 
March 19, 2024 | 
March 19, 2025 | 
No plans | 
Extended upgrade timeline version | 
|


| 
composer-2.6.0-airflow-2.6.3 | 


3.11.5



| 


| 
February 05, 2024 | 
February 05, 2025 | 
No plans | 
Extended upgrade timeline version | 
|


| 
composer-2.6.0-airflow-2.5.3 | 


3.8.12



| 


| 
February 05, 2024 | 
February 05, 2025 | 
No plans | 
Extended upgrade timeline version | 
|


| 
composer-2.3.5-airflow-2.5.3 | 


3.8.12



| 


| 
July 25, 2023 | 
July 25, 2024 | 
No plans | 
Extended upgrade timeline version | 
|


| 
composer-2.3.5-airflow-2.4.3 | 


3.8.12



| 


| 
July 25, 2023 | 
July 25, 2024 | 
No plans | 
Extended upgrade timeline version | 
|


| 
composer-2.1.11-airflow-2.4.3 | 


3.8.12



| 


| 
March 24, 2023 | 
March 24, 2024 | 
No plans | 
Extended upgrade timeline version | 
|


| 
composer-2.1.11-airflow-2.3.4 | 


3.8.12



| 


| 
March 24, 2023 | 
March 24, 2024 | 
No plans | 
Extended upgrade timeline version | 
|


| 
composer-2.1.8-airflow-2.4.3 | 


3.8.12



| 


| 
March 02, 2023 | 
March 02, 2024 | 
No plans | 
Extended upgrade timeline version | 
|


| 
composer-2.1.8-airflow-2.3.4 | 


3.8.12



| 


| 
March 02, 2023 | 
March 02, 2024 | 
No plans | 
Extended upgrade timeline version | 
|


| 
composer-2.1.8-airflow-2.2.5 | 


3.8.12



| 


| 
March 02, 2023 | 
March 02, 2024 | 
No plans | 
Extended upgrade timeline version | 
|


| 
composer-2.1.2-airflow-2.3.4 | 


3.8.12



| 


| 
December 13, 2022 | 
December 13, 2023 | 
No plans | 
Extended upgrade timeline version | 
|


| 
composer-2.1.2-airflow-2.2.5 | 


3.8.12



| 


| 
December 13, 2022 | 
December 13, 2023 | 
No plans | 
Extended upgrade timeline version | 
|


| 
composer-2.0.19-airflow-2.2.5 | 


3.8.12



| 


| 
June 29, 2022 | 
June 29, 2023 | 
** End of life: ** September 15, 2026 | 
Extended upgrade timeline version | 
|


| 
composer-2.0.19-airflow-2.1.4 | 


3.8.12



| 


| 
June 29, 2022 | 
June 29, 2023 | 
** End of life: ** September 15, 2026 | 
Extended upgrade timeline version | 
|



### Managed Airflow (Legacy Gen 1) images




| 
Version | 
Python versions | 
PyPI packages | 
Release date | 
Full support end date | 
End of life date | 
Notes | 
|




| 
composer-1.20.12-airflow-2.4.3 | 


3.8.12



| 





Packages







absl-py==1.4.0




agate==1.7.0




aiofiles==22.1.0




aiohttp==3.8.3




aiosignal==1.3.1




alembic==1.8.1




amqp==5.1.1




anyio==3.6.2




apache-airflow==2.4.3+composer




apache-airflow-providers-apache-beam==4.2.0




apache-airflow-providers-cncf-kubernetes==5.2.0




apache-airflow-providers-common-sql==1.3.3




apache-airflow-providers-dbt-cloud==3.0.0




apache-airflow-providers-ftp==3.3.1




apache-airflow-providers-google==2023.4.13+composer




apache-airflow-providers-hashicorp==3.2.0




apache-airflow-providers-http==4.1.1




apache-airflow-providers-imap==3.1.1




apache-airflow-providers-mysql==4.0.1




apache-airflow-providers-postgres==5.4.0




apache-airflow-providers-sendgrid==3.1.0




apache-airflow-providers-sqlite==3.3.1




apache-airflow-providers-ssh==3.4.0




apache-beam==2.44.0




apispec==3.3.2




appdirs==1.4.4




argcomplete==2.0.0




asgiref==3.6.0




astunparse==1.6.3




async-timeout==4.0.2




attrs==22.1.0




Babel==2.11.0




backoff==2.2.1




bcrypt==4.0.1




betterproto==1.2.5




billiard==3.6.4.0




blinker==1.5




CacheControl==0.12.11




cachelib==0.9.0




cachetools==5.2.0




cattrs==22.2.0




celery==5.2.7




certifi==2022.9.24




cffi==1.15.1




chardet==4.0.0




charset-normalizer==2.1.1




click==8.1.3




click-didyoumean==0.3.0




click-plugins==1.1.1




click-repl==0.2.0




clickclick==20.10.2




cloudpickle==2.2.0




colorama==0.4.6




colorlog==4.8.0




commonmark==0.9.1




ConfigUpdater==3.1.1




connexion==2.14.1




crcmod==1.7




cron-descriptor==1.2.31




croniter==1.3.7




cryptography==36.0.2




db-dtypes==1.0.5




dbt-core==1.4.1




dbt-extractor==0.4.1




decorator==5.1.1




Deprecated==1.2.13




dill==0.3.1.1




distlib==0.3.6




dnspython==2.2.1




docopt==0.6.2




docutils==0.19




email-validator==1.3.0




exceptiongroup==1.0.1




fastavro==1.7.1




fasteners==0.18




filelock==3.8.0




firebase-admin==6.0.1




Flask==2.2.2




Flask-AppBuilder==4.1.4




Flask-Babel==2.0.0




Flask-Bcrypt==1.0.1




Flask-Caching==2.0.1




Flask-JWT-Extended==4.4.4




Flask-Login==0.6.2




Flask-Session==0.4.0




Flask-SQLAlchemy==2.5.1




Flask-WTF==1.0.1




flatbuffers==23.1.21




flower==1.0.0




frozenlist==1.3.3




fsspec==2022.11.0




future==0.18.2




gast==0.4.0




gcloud-aio-auth==4.0.1




gcloud-aio-bigquery==6.2.0




gcloud-aio-storage==8.0.0




gcsfs==2022.11.0




google-ads==20.0.0+composer




google-api-core==2.8.1




google-api-python-client==1.12.11




google-apitools==0.5.32




google-auth==2.16.0




google-auth-httplib2==0.1.0




google-auth-oauthlib==0.4.6




google-cloud-aiplatform==1.16.1




google-cloud-appengine-logging==1.1.3




google-cloud-audit-log==0.2.4




google-cloud-automl==2.8.0




google-cloud-bigquery==2.34.4




google-cloud-bigquery-datatransfer==3.7.0




google-cloud-bigquery-storage==2.14.1




google-cloud-bigtable==1.7.3




google-cloud-build==3.9.0




google-cloud-common==1.0.3




google-cloud-compute==0.7.0




google-cloud-container==2.11.1




google-cloud-core==2.3.2




google-cloud-datacatalog==3.9.0




google-cloud-datacatalog-lineage==0.1.6




google-cloud-datacatalog-lineage-producer-client==0.0.9




google-cloud-dataflow-client==0.5.4




google-cloud-dataform==0.2.0




google-cloud-dataplex==1.1.0




google-cloud-dataproc==5.0.0




google-cloud-dataproc-metastore==1.6.0




google-cloud-datastore==2.8.0




google-cloud-dlp==3.7.1




google-cloud-filestore==1.2.0




google-cloud-firestore==2.5.0




google-cloud-kms==2.12.0




google-cloud-language==1.3.2




google-cloud-logging==3.2.1




google-cloud-memcache==1.4.1




google-cloud-monitoring==2.11.0




google-cloud-orchestration-airflow==1.4.1




google-cloud-os-login==2.7.1




google-cloud-pubsub==2.13.4




google-cloud-pubsublite==0.6.1




google-cloud-redis==2.9.0




google-cloud-resource-manager==1.6.0




google-cloud-secret-manager==1.0.2




google-cloud-spanner==1.19.3




google-cloud-speech==1.3.4




google-cloud-storage==2.7.0




google-cloud-tasks==2.10.1




google-cloud-texttospeech==1.0.3




google-cloud-translate==1.7.2




google-cloud-videointelligence==1.16.3




google-cloud-vision==1.0.2




google-cloud-workflows==1.7.1




google-crc32c==1.5.0




google-pasta==0.2.0




google-resumable-media==2.4.1




googleapis-common-protos==1.56.4




graphviz==0.20.1




greenlet==2.0.1




grpc-google-iam-v1==0.12.4




grpcio==1.51.1




grpcio-gcp==0.2.2




grpcio-status==1.47.0




grpclib==0.4.3




gunicorn==20.1.0




h11==0.12.0




h2==4.1.0




h5py==3.8.0




hdfs==2.7.0




hologram==0.0.15




hpack==4.0.0




httpcore==0.15.0




httplib2==0.20.4




httpx==0.23.0




humanize==4.4.0




hvac==1.0.2




hyperframe==6.0.1




idna==3.4




importlib-metadata==5.0.0




importlib-resources==5.10.0




inflection==0.5.1




isodate==0.6.1




itsdangerous==2.1.2




jaraco.classes==3.2.3




jeepney==0.8.0




Jinja2==3.1.2




json-merge-patch==0.2




jsonschema==3.2.0




keras==2.8.0




Keras-Preprocessing==1.1.2




keyring==23.13.1




keyrings.google-artifactregistry-auth==1.1.1




kombu==5.2.4




kubernetes==23.6.0




kubernetes-asyncio==24.2.2




lazy-object-proxy==1.8.0




leather==0.3.4




libclang==15.0.6.1




libcst==0.4.9




linkify-it-py==2.0.0




lockfile==0.12.2




Logbook==1.5.3




looker-sdk==22.20.0




Mako==1.2.3




Markdown==3.4.1




markdown-it-py==2.1.0




MarkupSafe==2.1.1




marshmallow==3.18.0




marshmallow-enum==1.5.1




marshmallow-oneofschema==3.0.1




marshmallow-sqlalchemy==0.26.1




mashumaro==3.3.1




mdit-py-plugins==0.3.1




mdurl==0.1.2




minimal-snowplow-tracker==0.0.2




more-itertools==9.0.0




msgpack==1.0.4




multidict==6.0.2




mypy-extensions==1.0.0




mysql-connector-python==8.0.32




mysqlclient==2.1.1




networkx==2.8.8




numpy==1.22.4




oauth2client==4.1.3




oauthlib==3.2.2




objsize==0.6.1




opt-einsum==3.3.0




orjson==3.8.6




overrides==6.5.0




packaging==21.3




pandas==1.5.1




pandas-gbq==0.17.9




paramiko==3.0.0




parsedatetime==2.4




pathspec==0.9.0




pendulum==2.1.2




pip==20.2.4




pipdeptree==2.3.3




platformdirs==2.5.3




pluggy==1.0.0




prison==0.2.1




prometheus-client==0.15.0




prompt-toolkit==3.0.32




proto-plus==1.19.6




protobuf==3.20.0




psutil==5.9.4




psycopg2==2.9.5




psycopg2-binary==2.9.5




pyarrow==9.0.0




pyasn1==0.4.8




pyasn1-modules==0.2.8




pycparser==2.21




pydata-google-auth==1.7.0




pydot==1.4.2




Pygments==2.13.0




pyhcl==0.4.4




PyJWT==2.6.0




pymongo==3.13.0




PyNaCl==1.5.0




pyOpenSSL==22.0.0




pyparsing==3.0.9




pyrsistent==0.19.2




python-daemon==2.3.2




python-dateutil==2.8.2




python-http-client==3.3.7




python-nvd3==0.15.0




python-slugify==6.1.2




pytimeparse==1.1.8




pytz==2022.6




pytzdata==2020.1




PyYAML==6.0




redis==3.5.3




regex==2022.10.31




requests==2.28.1




requests-oauthlib==1.3.1




requests-toolbelt==0.10.1




rfc3986==1.5.0




rich==12.6.0




rsa==4.9




SecretStorage==3.3.3




sendgrid==6.9.7




setproctitle==1.3.2




setuptools==67.6.1




six==1.16.0




sniffio==1.3.0




SQLAlchemy==1.4.40




sqlalchemy-bigquery==1.5.0




SQLAlchemy-JSONField==1.0.0




SQLAlchemy-Utils==0.38.3




sqllineage==1.3.7




sqlparse==0.4.3




sshtunnel==0.4.0




starkbank-ecdsa==2.2.0




statsd==4.0.1




stringcase==1.2.0




swagger-ui-bundle==0.0.9




tabulate==0.9.0




tenacity==8.1.0




tensorboard==2.8.0




tensorboard-data-server==0.6.1




tensorboard-plugin-wit==1.8.1




tensorflow==2.8.0




tensorflow-io-gcs-filesystem==0.30.0




termcolor==2.1.0




text-unidecode==1.3




tf-estimator-nightly==2.8.0.dev2021122109




tornado==6.2




typing-extensions==4.4.0




typing-inspect==0.8.0




uc-micro-py==1.0.1




unicodecsv==0.14.1




uritemplate==3.0.1




urllib3==1.26.12




vine==5.0.0




virtualenv==20.16.6




wcwidth==0.2.5




websocket-client==1.4.2




Werkzeug==2.2.2




wheel==0.40.0




wrapt==1.14.1




WTForms==3.0.1




yarl==1.8.1




zipp==3.10.0




zstandard==0.19.0










| 
April 25, 2023 | 
March 25, 2024 | 
** End of life: ** September 15, 2026 | 
Latest version, Maintenance release | 
|


| 
composer-1.20.12-airflow-2.3.4 | 


3.8.12



| 





Packages







absl-py==1.4.0




agate==1.7.0




aiofiles==22.1.0




aiohttp==3.8.4




aiosignal==1.3.1




alembic==1.8.1




amqp==5.1.1




anyio==3.6.1




apache-airflow==2.3.4+composer




apache-airflow-providers-apache-beam==4.2.0




apache-airflow-providers-cncf-kubernetes==5.2.0




apache-airflow-providers-common-sql==1.3.3




apache-airflow-providers-dbt-cloud==3.0.0




apache-airflow-providers-ftp==3.3.1




apache-airflow-providers-google==2023.4.13+composer




apache-airflow-providers-hashicorp==3.2.0




apache-airflow-providers-http==4.1.1




apache-airflow-providers-imap==3.1.1




apache-airflow-providers-mysql==4.0.1




apache-airflow-providers-postgres==5.4.0




apache-airflow-providers-sendgrid==3.1.0




apache-airflow-providers-sqlite==3.3.1




apache-airflow-providers-ssh==3.4.0




apache-beam==2.44.0




apispec==3.3.2




appdirs==1.4.4




argcomplete==2.0.0




asgiref==3.6.0




astunparse==1.6.3




async-timeout==4.0.2




attrs==22.1.0




Babel==2.10.3




backoff==2.2.1




bcrypt==3.2.2




betterproto==1.2.5




billiard==3.6.4.0




blinker==1.5




CacheControl==0.12.11




cachelib==0.9.0




cachetools==5.2.0




cattrs==22.1.0




celery==5.2.7




certifi==2022.6.15




cffi==1.15.1




chardet==4.0.0




charset-normalizer==2.1.0




click==8.1.3




click-didyoumean==0.3.0




click-plugins==1.1.1




click-repl==0.2.0




clickclick==20.10.2




cloudpickle==2.2.0




colorama==0.4.5




colorlog==4.8.0




commonmark==0.9.1




connexion==2.14.0




crcmod==1.7




cron-descriptor==1.2.31




croniter==1.3.5




cryptography==37.0.4




db-dtypes==1.0.5




dbt-core==1.4.1




dbt-extractor==0.4.1




decorator==5.1.1




Deprecated==1.2.13




dill==0.3.1.1




distlib==0.3.5




dnspython==2.2.1




docopt==0.6.2




docutils==0.19




email-validator==1.2.1




exceptiongroup==1.0.0rc8




fastavro==1.7.1




fasteners==0.18




filelock==3.8.0




firebase-admin==6.0.1




Flask==2.2.2




Flask-AppBuilder==4.1.3




Flask-Babel==2.0.0




Flask-Bcrypt==1.0.1




Flask-Caching==2.0.1




Flask-JWT-Extended==4.4.4




Flask-Login==0.6.2




Flask-Session==0.4.0




Flask-SQLAlchemy==2.5.1




Flask-WTF==0.15.1




flatbuffers==23.1.21




flower==1.0.0




frozenlist==1.3.3




fsspec==2022.11.0




future==0.18.3




gast==0.4.0




gcloud-aio-auth==4.1.5




gcloud-aio-bigquery==6.2.0




gcloud-aio-storage==8.0.0




gcsfs==2022.11.0




google-ads==20.0.0+composer




google-api-core==2.8.1




google-api-python-client==1.12.11




google-apitools==0.5.32




google-auth==2.14.0




google-auth-httplib2==0.1.0




google-auth-oauthlib==0.4.6




google-cloud-aiplatform==1.16.1




google-cloud-appengine-logging==1.1.3




google-cloud-audit-log==0.2.4




google-cloud-automl==2.8.0




google-cloud-bigquery==2.34.4




google-cloud-bigquery-datatransfer==3.7.0




google-cloud-bigquery-storage==2.14.1




google-cloud-bigtable==1.7.3




google-cloud-build==3.9.0




google-cloud-common==1.0.3




google-cloud-compute==0.7.0




google-cloud-container==2.11.1




google-cloud-core==2.3.2




google-cloud-datacatalog==3.9.0




google-cloud-datacatalog-lineage==0.1.6




google-cloud-datacatalog-lineage-producer-client==0.0.9




google-cloud-dataflow-client==0.5.4




google-cloud-dataform==0.2.0




google-cloud-dataplex==1.1.0




google-cloud-dataproc==5.0.0




google-cloud-dataproc-metastore==1.6.0




google-cloud-datastore==2.8.0




google-cloud-dlp==3.7.1




google-cloud-filestore==1.2.0




google-cloud-firestore==2.5.0




google-cloud-kms==2.12.0




google-cloud-language==1.3.2




google-cloud-logging==3.2.1




google-cloud-memcache==1.4.1




google-cloud-monitoring==2.11.0




google-cloud-orchestration-airflow==1.4.1




google-cloud-os-login==2.7.1




google-cloud-pubsub==2.13.4




google-cloud-pubsublite==0.6.1




google-cloud-redis==2.9.0




google-cloud-resource-manager==1.6.0




google-cloud-secret-manager==1.0.2




google-cloud-spanner==1.19.3




google-cloud-speech==1.3.4




google-cloud-storage==2.7.0




google-cloud-tasks==2.10.1




google-cloud-texttospeech==1.0.3




google-cloud-translate==1.7.2




google-cloud-videointelligence==1.16.3




google-cloud-vision==1.0.2




google-cloud-workflows==1.7.1




google-crc32c==1.5.0




google-pasta==0.2.0




google-resumable-media==2.4.1




googleapis-common-protos==1.56.4




graphviz==0.20.1




greenlet==1.1.2




grpc-google-iam-v1==0.12.4




grpcio==1.51.1




grpcio-gcp==0.2.2




grpcio-status==1.47.0




grpclib==0.4.3




gunicorn==20.1.0




h11==0.12.0




h2==4.1.0




h5py==3.8.0




hdfs==2.7.0




hologram==0.0.15




hpack==4.0.0




httpcore==0.15.0




httplib2==0.20.4




httpx==0.23.0




humanize==4.3.0




hvac==1.0.2




hyperframe==6.0.1




idna==3.3




importlib-metadata==4.12.0




importlib-resources==5.9.0




inflection==0.5.1




isodate==0.6.1




itsdangerous==2.1.2




jaraco.classes==3.2.3




jeepney==0.8.0




Jinja2==3.1.2




json-merge-patch==0.2




jsonschema==3.2.0




keras==2.8.0




Keras-Preprocessing==1.1.2




keyring==23.13.1




keyrings.google-artifactregistry-auth==1.1.1




kombu==5.2.4




kubernetes==23.6.0




kubernetes-asyncio==24.2.2




lazy-object-proxy==1.7.1




leather==0.3.4




libclang==15.0.6.1




libcst==0.4.9




linkify-it-py==2.0.0




lockfile==0.12.2




Logbook==1.5.3




looker-sdk==22.20.0




Mako==1.2.1




Markdown==3.4.1




markdown-it-py==2.1.0




MarkupSafe==2.1.1




marshmallow==3.17.0




marshmallow-enum==1.5.1




marshmallow-oneofschema==3.0.1




marshmallow-sqlalchemy==0.26.1




mashumaro==3.3.1




mdit-py-plugins==0.3.0




mdurl==0.1.2




minimal-snowplow-tracker==0.0.2




more-itertools==9.0.0




msgpack==1.0.4




multidict==6.0.4




mypy-extensions==1.0.0




mysql-connector-python==8.0.32




mysqlclient==2.1.1




networkx==2.8.8




numpy==1.22.4




oauth2client==4.1.3




oauthlib==3.2.0




objsize==0.6.1




opt-einsum==3.3.0




orjson==3.8.6




overrides==6.5.0




packaging==21.3




pandas==1.4.3




pandas-gbq==0.17.9




paramiko==3.0.0




parsedatetime==2.4




pathspec==0.9.0




pendulum==2.1.2




pip==20.2.4




pipdeptree==2.3.3




platformdirs==2.5.2




pluggy==1.0.0




prison==0.2.1




prometheus-client==0.14.1




prompt-toolkit==3.0.30




proto-plus==1.19.6




protobuf==3.20.0




psutil==5.9.1




psycopg2-binary==2.9.5




pyarrow==9.0.0




pyasn1==0.4.8




pyasn1-modules==0.2.8




pycparser==2.21




pydata-google-auth==1.7.0




pydot==1.4.2




Pygments==2.13.0




pyhcl==0.4.4




PyJWT==2.5.0




pymongo==3.13.0




PyNaCl==1.5.0




pyOpenSSL==22.0.0




pyparsing==3.0.9




pyrsistent==0.18.1




python-daemon==2.3.1




python-dateutil==2.8.2




python-http-client==3.3.7




python-nvd3==0.15.0




python-slugify==6.1.2




pytimeparse==1.1.8




pytz==2022.2.1




pytzdata==2020.1




PyYAML==6.0




redis==3.5.3




regex==2022.10.31




requests==2.28.1




requests-oauthlib==1.3.1




requests-toolbelt==0.10.1




rfc3986==1.5.0




rich==12.5.1




rsa==4.9




SecretStorage==3.3.3




sendgrid==6.9.7




setproctitle==1.3.2




setuptools==67.6.1




six==1.16.0




sniffio==1.2.0




SQLAlchemy==1.4.40




sqlalchemy-bigquery==1.6.1




SQLAlchemy-JSONField==1.0.0




SQLAlchemy-Utils==0.38.3




sqllineage==1.3.7




sqlparse==0.4.3




sshtunnel==0.4.0




starkbank-ecdsa==2.2.0




statsd==3.3.0




stringcase==1.2.0




swagger-ui-bundle==0.0.9




tabulate==0.8.10




tenacity==8.0.1




tensorboard==2.8.0




tensorboard-data-server==0.6.1




tensorboard-plugin-wit==1.8.1




tensorflow==2.8.0




tensorflow-io-gcs-filesystem==0.30.0




termcolor==1.1.0




text-unidecode==1.3




tf-estimator-nightly==2.8.0.dev2021122109




tornado==6.2




typing-extensions==4.3.0




typing-inspect==0.8.0




uc-micro-py==1.0.1




unicodecsv==0.14.1




uritemplate==3.0.1




urllib3==1.26.11




vine==5.0.0




virtualenv==20.16.3




wcwidth==0.2.5




websocket-client==1.3.3




Werkzeug==2.2.2




wheel==0.40.0




wrapt==1.14.1




WTForms==2.3.3




yarl==1.8.2




zipp==3.8.1




zstandard==0.19.0










| 
April 25, 2023 | 
March 25, 2024 | 
** End of life: ** September 15, 2026 | 
Latest version, Maintenance release | 
|


| 
composer-1.20.12-airflow-1.10.15 | 


3.8.12



| 





Packages







absl-py==1.2.0




alembic==1.5.7




amqp==2.6.1




apache-airflow==1.10.15+composer




apache-airflow-backport-providers-apache-beam==2022.7.21+composer




apache-airflow-backport-providers-cncf-kubernetes==2021.3.3




apache-airflow-backport-providers-google==2022.9.20+composer




apache-beam==2.39.0




apispec==1.3.3




appdirs==1.4.4




argcomplete==1.12.2




astunparse==1.6.3




attrs==20.3.0




Babel==2.9.0




bcrypt==3.2.0




billiard==3.6.3.0




cached-property==1.5.2




cachetools==4.2.1




cattrs==1.1.2




celery==4.4.7




certifi==2020.12.5




cffi==1.14.5




chardet==4.0.0




click==6.7




cloudpickle==2.2.0




colorama==0.4.4




colorlog==4.0.2




configparser==3.5.3




crcmod==1.7




croniter==0.3.37




cryptography==3.4.6




defusedxml==0.7.1




dill==0.3.1.1




distlib==0.3.1




dnspython==2.1.0




docopt==0.6.2




docutils==0.16




email-validator==1.1.2




fastavro==1.3.4




fasteners==0.18




filelock==3.0.12




Flask==1.1.2




Flask-Admin==1.5.4




Flask-AppBuilder==2.3.4




Flask-Babel==1.0.0




Flask-Bcrypt==0.7.1




Flask-Caching==1.3.3




Flask-JWT-Extended==3.25.1




Flask-Login==0.4.1




Flask-OpenID==1.3.0




Flask-SQLAlchemy==2.5.1




flask-swagger==0.2.14




Flask-WTF==0.14.3




flower==0.9.7




funcsigs==1.0.2




future==0.18.2




gast==0.3.3




google-ads==16.0.0




google-api-core==1.32.0




google-api-python-client==1.12.8




google-apitools==0.5.31




google-auth==1.28.0




google-auth-httplib2==0.1.0




google-auth-oauthlib==0.4.3




google-cloud-aiplatform==1.16.1




google-cloud-automl==2.8.0




google-cloud-bigquery==2.13.0




google-cloud-bigquery-datatransfer==3.7.0




google-cloud-bigquery-storage==2.6.3




google-cloud-bigtable==1.7.0




google-cloud-build==2.0.0




google-cloud-container==1.0.1




google-cloud-core==1.6.0




google-cloud-datacatalog==3.9.0




google-cloud-dataplex==1.1.0




google-cloud-dataproc==3.3.2




google-cloud-dataproc-metastore==1.6.0




google-cloud-datastore==1.15.3




google-cloud-dlp==1.0.0




google-cloud-kms==2.12.0




google-cloud-language==1.3.0




google-cloud-logging==2.2.0




google-cloud-memcache==1.4.1




google-cloud-monitoring==2.0.0




google-cloud-os-login==2.7.1




google-cloud-pubsub==2.13.5




google-cloud-pubsublite==1.5.0




google-cloud-redis==2.9.0




google-cloud-resource-manager==1.6.0




google-cloud-secret-manager==1.0.0




google-cloud-spanner==1.19.1




google-cloud-speech==1.3.2




google-cloud-storage==1.36.2




google-cloud-tasks==2.10.1




google-cloud-texttospeech==1.0.1




google-cloud-translate==1.7.0




google-cloud-videointelligence==1.16.1




google-cloud-vision==1.0.0




google-cloud-workflows==1.7.1




google-crc32c==1.1.2




google-pasta==0.2.0




google-resumable-media==1.2.0




googleapis-common-protos==1.56.4




graphviz==0.16




grpc-google-iam-v1==0.12.4




grpcio==1.49.1




grpcio-gcp==0.2.2




grpcio-status==1.48.2




gunicorn==20.0.4




h5py==2.10.0




hdfs==2.6.0




httplib2==0.17.4




humanize==3.3.0




idna==2.8




importlib-metadata==2.1.3




importlib-resources==1.5.0




iso8601==0.1.14




itsdangerous==1.1.0




jeepney==0.8.0




Jinja2==2.11.3




json-merge-patch==0.2




jsonschema==3.2.0




Keras-Preprocessing==1.1.2




keyring==22.3.0




keyrings.google-artifactregistry-auth==1.1.1




kombu==4.6.11




kubernetes==11.0.0




lazy-object-proxy==1.4.3




libcst==0.3.17




lockfile==0.12.2




Mako==1.1.4




Markdown==2.6.11




MarkupSafe==1.1.1




marshmallow==2.21.0




marshmallow-enum==1.5.1




marshmallow-sqlalchemy==0.23.1




mock==2.0.0




monotonic==1.5




mypy-extensions==0.4.3




mysqlclient==1.3.14




natsort==7.1.1




numpy==1.19.5




oauth2client==4.1.3




oauthlib==3.1.0




opt-einsum==3.3.0




orjson==3.8.0




overrides==6.2.0




packaging==20.9




pandas==1.1.5




pandas-gbq==0.15.0




pbr==5.5.1




pendulum==1.4.4




pip==20.1.1




pipdeptree==1.0.0




pluggy==0.13.1




prison==0.1.3




prometheus-client==0.8.0




proto-plus==1.19.6




protobuf==3.20.0




psutil==5.8.0




psycopg2-binary==2.8.6




pyarrow==3.0.0




pyasn1==0.4.8




pyasn1-modules==0.2.8




pycparser==2.20




pydata-google-auth==1.1.0




pydot==1.4.2




Pygments==2.8.1




PyJWT==1.7.1




pymongo==3.11.3




pyOpenSSL==20.0.1




pyparsing==2.4.7




pyrsistent==0.17.3




python-daemon==2.3.0




python-dateutil==2.8.1




python-editor==1.0.4




python-http-client==3.3.4




python-nvd3==0.15.0




python-slugify==4.0.1




python3-openid==3.2.0




pytz==2021.1




pytzdata==2020.1




PyYAML==5.4.1




redis==3.5.3




requests==2.25.1




requests-oauthlib==1.3.0




rsa==4.7.2




scipy==1.4.1




SecretStorage==3.3.3




sendgrid==5.6.0




setproctitle==1.2.2




setuptools==57.5.0




six==1.15.0




SQLAlchemy==1.3.20




SQLAlchemy-JSONField==0.9.0




SQLAlchemy-Utils==0.36.8




statsd==3.3.0




tabulate==0.8.9




tenacity==4.12.0




tensorboard==2.2.2




tensorboard-plugin-wit==1.8.1




tensorflow==2.2.0




tensorflow-estimator==2.2.0




termcolor==2.0.1




text-unidecode==1.3




thrift==0.13.0




tornado==5.1.1




typing-extensions==3.7.4.3




typing-inspect==0.6.0




tzlocal==1.5.1




unicodecsv==0.14.1




uritemplate==3.0.1




urllib3==1.26.4




vine==1.3.0




virtualenv==20.4.3




websocket-client==0.58.0




Werkzeug==0.16.1




wheel==0.37.1




wrapt==1.12.1




WTForms==2.3.3




zipp==3.4.1




zope.deprecation==4.4.0










| 
April 25, 2023 | 
March 25, 2024 | 
** End of life: ** September 15, 2026 | 
Latest version, Maintenance release | 
|



## What's next

- [Managed Airflow versioning](/composer/docs/composer-versioning-overview)

- [Preinstalled packages changelog](/composer/docs/versions-packages)

- [Release notes](/composer/docs/release-notes)