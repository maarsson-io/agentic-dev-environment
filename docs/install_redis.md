# Install Redis

Install Redis Server from the official Ubuntu repositories:

```bash
sudo apt install -y redis-server
```

Enable and start the service:

```bash
sudo systemctl enable --now redis-server
```

Verify the installation:

```bash
redis-server --version
sudo systemctl is-active redis-server
redis-cli ping
```

Expected service status: `active`.

Expected Redis response: `PONG`.

## Verify Network Binding

Check which interfaces Redis listens on:

```bash
sudo ss -lntp | grep ':6379'
```

Redis should listen only on the VM's loopback interfaces, typically `127.0.0.1:6379` and, if IPv6 is enabled, `[::1]:6379`.

> [!IMPORTANT]
> Redis must not be exposed to external networks. Keep it accessible only from within the VM. No UTM port forwarding is required.

---

<table>
  <tr>
    <td align="left"><a href="install_postgresql.md">&larr; Install PostgreSQL (Optional)</a></td>
    <td align="center"><a href="../README.md#step-by-step-setup-instructions">Back to Table of Contents</a></td>
    <td align="right"><a href="configure_mutagen.md">Configure File Synchronization &rarr;</a></td>
  </tr>
</table>
