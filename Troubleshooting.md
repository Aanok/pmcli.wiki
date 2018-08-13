## `certificate verify failed` errors
First, please make sure your server is running and is accessible through a regular web interface from the same address you use in PMCLI.

### `Hostname mismatch` or `IP address mismatch`
Set `require_hostname_validation = false`.

### Other errors
Double check that `base_addr` in your configuration file is correct and refers to the right port. The default is *not* 32400 if you don't specify any, but the one corresponding to the protocol (80 for HTTP, 443 for HTTPS).

If the error persists, please do open an issue and I'll see what I can do.