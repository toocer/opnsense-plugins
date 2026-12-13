# OPNsense plugin repository

Signed `pkg` repository with community plugins for OPNsense. Packages are built
automatically and published here; this repository contains no source code.

| Plugin | Description |
|---|---|
| `os-gre-ddns` | Keep the remote address of GRE devices in sync with DNS names (peers on dynamic IP) |

## Add the repository to OPNsense

Run as root on the firewall:

```sh
fetch -o /usr/local/etc/ssl/opnsense-plugins.pub \
  https://toocer.github.io/opnsense-plugins/opnsense-plugins.pub

cat > /usr/local/etc/pkg/repos/opnsense-plugins.conf <<'EOF'
opnsense-plugins: {
  url: "https://toocer.github.io/opnsense-plugins/repo",
  signature_type: "pubkey",
  pubkey: "/usr/local/etc/ssl/opnsense-plugins.pub",
  mirror_type: "none",
  enabled: yes
}
EOF

pkg update -f
```

Then go to **System → Firmware → Plugins**, press **Check for updates** and install the plugin.
Updates show up there like for any other plugin.

## Remove the repository

```sh
rm /usr/local/etc/pkg/repos/opnsense-plugins.conf /usr/local/etc/ssl/opnsense-plugins.pub
pkg update -f
```

Installed plugins keep working but will no longer receive updates.

Plugins from this repository are community plugins and are not reviewed or supported by the OPNsense project.
