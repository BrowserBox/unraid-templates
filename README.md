# BrowserBox on Unraid

**Installed on Unraid and need a key?** [**Get your product key**](https://browserbox.io/go/gh-unraid-readme-key?to=truenas). BrowserBox requires a valid license key to start. A commercial license is $149/seat/year. Three evaluation options are available on `browserbox.io/evaluate`:

- **Free 14-day organization evaluation:** for validated organizations applying with a work email on their own domain (up to 2 concurrent sessions, reviewed, no payment details required).
- **$5 instant 14-day company-domain evaluation:** 2 concurrent sessions for eligible company domains, including a $5 promo code toward a commercial license.
- **$29/seat 7-day paid evaluation:** available with any email address; the evaluation fee is refunded after a commercial license payment clears (otherwise all sales are final).

## Installing

BrowserBox is listed in **Unraid Community Applications**: open the **Apps** tab in Unraid and search for `BrowserBox`.

If you prefer a manual install, use `browserbox.xml` from this repository as an Unraid template for the official BrowserBox container.

The template sets a persistent home, 1 GiB of shared memory, the `SYS_NICE` capability, and four TCP ports. Set a hostname and provide HTTPS on ports 8886-8889 through a reverse proxy, or mount certificates and select provided TLS mode. The login link is written to `login.link` in the container home.

## Testing status

The XML parses, the template is indexed in Community Applications, and the image has been checked up to its license gate. A live licensed installation on an Unraid host has not yet been tested.

## License

The MIT license in this repository applies to the template files. BrowserBox itself is commercial software and is licensed separately.
