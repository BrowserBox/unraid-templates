# BrowserBox on Unraid

**Installed on Unraid and need a key?** [**Get your product key**](https://browserbox.io/go/gh-unraid-readme-key?to=truenas). BrowserBox will not start without one. A commercial license is $119/seat/year. To try it first: $20/seat for 7 days with any email (refunded when you buy), or $5 for 14 days with a company domain.

This repository contains a prepared Unraid template for the official BrowserBox container.

The template sets a persistent home, 1 GiB of shared memory, the SYS_NICE capability and four TCP ports. Set a hostname and provide HTTPS on ports 8886-8889 through a reverse proxy, or mount certificates and select provided TLS mode. The login link is written to `login.link` in the container home.

The XML has been parsed and the image has been checked up to its license gate. A licensed installation on Unraid and Community Apps validation and scanning have not yet been completed. This repository is not yet listed in Community Apps.

The MIT license in this repository applies to the template files. BrowserBox itself is commercial software and is licensed separately.
