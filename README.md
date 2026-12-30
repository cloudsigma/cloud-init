# CloudSigma support in cloud-init

**Historical source — do not install this tree.** CloudSigma support is part of [upstream cloud-init](https://github.com/canonical/cloud-init). Use the maintained package for your distribution rather than this 2014 copy.

## Provision a guest

1. Choose an image with the [CloudSigma datasource](https://docs.cloud-init.io/en/latest/reference/datasources/cloudsigma.html) enabled. Check that the guest has access to the [server-context serial device](https://docs.cloudsigma.com/en/latest/server_context.html) and that the Python environment used by cloud-init includes pyserial. The metadata transport does not require a network interface.
2. Attach a [public SSH key](https://docs.cloudsigma.com/en/latest/keypairs.html#attaching-pubkeys-to-a-server) to the server before first boot. Without one, cloud-init ignores the server's user data. Do not put credentials in user data.
3. Supply `#cloud-config` user data using the server's [cloudinit-user-data metadata field](https://docs.cloudsigma.com/en/latest/meta.html#server-s-metadata-fields-with-special-meaning). If you Base64-encode the value, include `cloudinit-user-data` in `base64_fields`.
4. Verify `cloud-id`, `cloud-init status --long`, and the intended result inside the guest. Saving user data alone does not prove it ran.

## Compatibility and contributions

Two problems are still present in cloud-init 26.2:

- [A server without an SSH key loses its user data](https://github.com/canonical/cloud-init/issues/3396).
- [Setting `cloudinit-dsmode` to `disabled` does not work correctly](https://github.com/canonical/cloud-init/pull/7355). The server can boot without its default user or a working SSH server, so do not use this setting.

Report cloud-init issues and propose changes [upstream](https://github.com/canonical/cloud-init/issues), without attaching keys, credentials or raw server context.
