## `certificate verify failed` errors

### `Hostname mismatch` or `IP address mismatch`
Amend your certificate if possible or set `require_hostname_validation = false`.


### `unable to get local issuer certificate`
There is currently an open [issue](https://github.com/Aanok/pmcli/issues/1) about this.


### `self signed certificate`
The clean solution to this is to import your self-signed certificate into your store of trusted certificates, in PEM format. In Arch, this is located in `/etc/ca-certificates/extracted/cadir/` and will then require a symlink in `/etc/ssl/certs/`.

Otherwise, see the next paragraph.

### Other
Set `verify_server_certificates = false` and this will disable certificate validation altogether. Use with caution!


## Other errors
Double check that `base_addr` in your configuration file is correct and refers to the right port. The default is *not* 32400 if you don't specify any, but the one corresponding to the protocol (80 for HTTP, 443 for HTTPS).

If the error persists, please do open an issue and I'll see what I can do.