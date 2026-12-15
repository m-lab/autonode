<div align="center">

<!-- logos copied from https://github.com/m-lab/measurementlab.net
(public/logo-extended-*.svg); white for dark mode -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/logo-white.svg">
  <img alt="Measurement Lab" src="docs/img/logo-blue.svg" width="256">
</picture>

# autonode

</div>

> [!WARNING]
> This project is deprecated. M-Lab now distributes the node software as
> a Debian package, `mlab-node`.
>
> - **To set up a new node**, see the
>   [BYOS overview](https://www.measurementlab.net/kb/byos-overview/).
>
> - **To migrate a node that runs this Docker Compose setup** to the
>   package, see [migrating from Docker Compose](https://github.com/m-lab/byos-debian/blob/main/docs/operator/migrating.md).

## About This Project

<!-- first two sentences from https://www.measurementlab.net/kb/welcome-to-mlab/ -->

Measurement Lab (M-Lab) is the world's largest open internet measurement
platform. Since 2009, M-Lab has collected billions of measurements from
users around the globe, all published as open data under a Creative
Commons license.

This repository contains the Docker Compose configuration that runs the
Network Diagnostic Tool (NDT) measurement stack on host-managed M-Lab
servers.

## Documentation

How to set up and operate a host-managed M-Lab server with Docker Compose
is documented in [the Wiki of this
repository](https://github.com/m-lab/autonode/wiki/Host%E2%80%90managed-Deployments).
