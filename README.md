# vm-bhyve-vmls

A tiny, dependency-free script that prints a **colorized `vm list` for
[vm-bhyve](https://github.com/churchers/vm-bhyve)** — with a **guest IP column**
that plain `vm list` doesn't have.

```
┌───────────────┬───────────┬──────┬─────────┬───────────┬─────────────────┐
│ NAME          │ LOADER    │ CPU  │ MEMORY  │ STATE     │ IP ADDRESS      │
├───────────────┼───────────┼──────┼─────────┼───────────┼─────────────────┤
│ ghostbsd      │ uefi      │ 2    │ 8G      │ stopped   │ -               │
│ smartos       │ uefi      │ 4    │ 6G      │ running   │ 192.168.0.63    │
│ ubuntu-web    │ uefi      │ 2    │ 2G      │ running   │ 192.168.0.42    │
└───────────────┴───────────┴──────┴─────────┴───────────┴─────────────────┘
```

Header is cyan, `running` is green, `stopped` is yellow.

## Why

`vm-bhyve` never learns a guest's IP address — the guest configures it inside
(DHCP or static), so `vm list` can't show it. This script fills that gap: for
each **running** VM it takes the VM's `fixed-mac-address` and looks it up in the
host's **ARP table**, giving you name → IP at a glance.

## Requirements

Just a base FreeBSD system — `/bin/sh`, `awk`, `arp`, and `vm-bhyve`. No Go, no
packages, no Python. Tested on FreeBSD 15.1.

## Install

```sh
fetch -o /usr/local/bin/vmls \
  https://raw.githubusercontent.com/ufuk64-del/vm-bhyve-vmls/main/vmls
chmod +x /usr/local/bin/vmls
vmls
```

### Optional: make `vm ls` work too

`vm` is vm-bhyve's own command, so add a tiny wrapper to your shell rc that
routes `vm ls` to `vmls` and passes everything else straight through. For
`/bin/sh` (`~/.shrc`):

```sh
vm() {
    if [ "$1" = "ls" ]; then shift; vmls "$@"; else /usr/local/sbin/vm "$@"; fi
}
```

Now `vm ls` is the colorized view and `vm list` stays the stock vm-bhyve output.

## How the IP lookup works

1. Read the host ARP table once, building a `normalized-mac -> ip` map
   (MACs are normalized so `58:9c:fc:06:62:15` and `58:9c:fc:6:62:15` match).
2. For each running VM, read its `fixed-mac-address` from `vm info <name>`.
3. Match against the ARP map.

### Limitations

- Only **running** VMs get an IP (stopped ones show `-`). This is inherent —
  a stopped guest has no address.
- The VM must be reachable at **layer 2 from the host** (e.g. bridged onto the
  same switch) and must have generated some traffic so it appears in ARP; a
  brand-new VM may show `?` until it talks to the network.
- IPv4 only.

## License

MIT — see [LICENSE](LICENSE).
