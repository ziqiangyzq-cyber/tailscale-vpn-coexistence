# Making Tailscale Work Alongside a Full-Tunnel Corporate VPN on macOS

*English | [中文](README.zh-CN.md)*

When a full-tunnel corporate VPN client (the kind that captures your default route
and runs as a macOS Network Extension) is connected, Tailscale often breaks: peers
become unreachable, `tailscale ping` times out, and the client gets stuck in
`NoState` / "hasn't received a network map" errors.

This is a writeup of the **actual root cause** (which is *not* what most guides
assume) and a reproducible fix that does **not** require disabling the VPN or
fighting it over the routing table.

> The VPN here is a generic full-tunnel client that installs a macOS
> `NEPacketTunnelProvider`. Examples include several enterprise SSL-VPN clients.
> The behavior below was observed with one such client but applies to any VPN
> with the same architecture.

---

## TL;DR

The popular explanation — "the VPN steals Tailscale's `100.64.0.0/10` CGNAT route" —
is a **red herring**. The real killer is the VPN's **IPv6 black-hole default route**.

The fix has three parts:

1. **Run Tailscale in userspace-networking mode** with a SOCKS5 proxy, so it never
   touches the routing table and therefore never fights the VPN over routes.
2. **Pin `controlplane.tailscale.com` to IPv4 in `/etc/hosts`** so the control
   plane bootstrap doesn't get black-holed over IPv6.
3. **Continuously delete the VPN's IPv6 default route** so `tailscaled` stops
   trying (and failing on) IPv6 DERP relays and falls back to IPv4.
4. *(If `tailscaled` is started unattended and still loops on IPv6:)*
   **reject-route the control-plane IPv6 prefix** so the dialer fails over to
   IPv4 deterministically instead of relying on winning the route-deletion race.
   See [step 3b](#3b-if-step-13-isnt-enough-reject-route-the-control-plane-ipv6-prefix).

---

## Symptoms

With the VPN **disconnected**, Tailscale is healthy:

```bash
route -n get <PEER_TAILSCALE_IP>     # interface: utun10  (Tailscale)
tailscale ping <PEER_TAILSCALE_IP>   # pong
```

With the VPN **connected**:

```bash
route -n get <PEER_TAILSCALE_IP>     # interface: utunN   (the VPN tunnel)
route -n get 100.100.100.100         # interface: utunN
ping <PEER_TAILSCALE_IP>             # timeout
tailscale ping <PEER_TAILSCALE_IP>   # timeout / unstable
tailscale status                     # Health: hasn't received a network map ...
```

## What does NOT work (and why)

These are the usual suggestions. Every one of them failed:

| Attempt | Why it fails |
|---|---|
| Static route `100.64.0.0/10 -> utun10` | The VPN's Network Extension **reasserts** its routes on a timer and removes yours. |
| Host route `<PEER_IP>/32 -> utun10` | Even if the overlay route wins, Tailscale's **underlay** (WireGuard UDP to the peer's real endpoint) must still escape to the internet; and the deeper problem below is unaffected. |
| Deleting the VPN's `100.64/10 -> utunN` | Reasserted within seconds. |
| PF `route-to utun10` | The VPN may also run an `NEFilterDataProvider` content filter above PF; routing decisions aren't changed. |
| Editing the VPN client profile | Split-tunnel is enforced **server-side** by the VPN concentrator; the client profile can't override it. |
| **PF `block return out inet6`** | **Does not help** — see "The PF dead end" below. |

## Root cause

Two independent failures, both caused by the VPN's IPv6 handling:

1. **Control plane over IPv6.** `controlplane.tailscale.com` has AAAA records.
   macOS prefers IPv6. The VPN installs an IPv6 **default route to a black hole**
   (it advertises "drop all IPv6" but still claims the route). So the control-plane
   HTTPS request goes into the void → `NoState` / no netmap.

2. **DERP over IPv6.** Same story for the relay servers. `tailscaled` binds the
   link-local address on the VPN's `utunN` and writes to the DERP server's IPv6
   address → `write: socket is not connected` → the tunnel never establishes.

Crucially, the machine in this case had **no global IPv6 address at all** — yet
`tailscaled` still *tried* IPv6, because an IPv6 **default route existed**.
`tailscaled` decides whether to use IPv6 based on **route presence**, not on
whether packets actually get through.

> The CGNAT route hijacking is real, but irrelevant: userspace mode sidesteps it
> entirely, and with the IPv6 issue fixed, connections establish fine.

## The fix

### 0. Prerequisite: confirm the VPN allows general internet

```bash
curl -s -m 8 ifconfig.me     # returns an IP while VPN is connected?
```

If you get an IP, the VPN is full-tunnel **but routes internet traffic** — good,
WireGuard's UDP can escape. If this fails (the VPN blocks all internet), Tailscale
cannot work while connected and this guide won't help; you'd need a server-side
split-exclude from your VPN admin.

### 1. Pin the control plane to IPv4

`tailscaled` uses the system resolver for the control-plane hostname, so
`/etc/hosts` works (unlike for DERP — see below).

```bash
# Resolve the current IPv4 yourself; the anycast IPs change over time:
dig +short controlplane.tailscale.com A
# Pin one of them:
sudo sh -c 'echo "<CONTROLPLANE_IPV4> controlplane.tailscale.com" >> /etc/hosts'
```

### 2. Run Tailscale in userspace mode with SOCKS5

Install the open-source CLI daemon (e.g. via Homebrew: `brew install tailscale`)
— **not** the GUI App Store build, which forces kernel mode.

```bash
mkdir -p "$HOME/.tailscale-userspace"

/opt/homebrew/bin/tailscaled \
  --tun=userspace-networking \
  --socks5-server=localhost:1055 \
  --outbound-http-proxy-listen=localhost:1055 \
  --statedir="$HOME/.tailscale-userspace" \
  --socket="$HOME/.tailscale-userspace/tailscaled.sock" &

/usr/local/bin/tailscale --socket="$HOME/.tailscale-userspace/tailscaled.sock" \
  up --accept-routes
# follow the auth URL once
```

Because this mode creates no `utun` and writes no routes, it cannot conflict with
the VPN. Your apps reach the tailnet through the SOCKS5 proxy on `localhost:1055`.

### 3. Suppress the VPN's IPv6 black-hole route

This is the part that makes DERP (and thus NAT traversal) work. The VPN reasserts
the route, so we delete it continuously — but **only** when the IPv6 default
points at a `utun*` (the VPN), so a real IPv6 default on a physical NIC is left
alone.

`ipv6-suppress.sh`:

```bash
#!/bin/bash
while true; do
  iface=$(/sbin/route -n get -inet6 default 2>/dev/null | awk '/interface:/{print $2}')
  case "$iface" in
    utun*) /sbin/route -n delete -inet6 default >/dev/null 2>&1 ;;
  esac
  sleep 3
done
```

Run it as a root LaunchDaemon (`KeepAlive`, `RunAtLoad`). Once `tailscaled` has
established its IPv4 DERP/direct paths, they **persist** even if the VPN re-adds
the IPv6 route, because existing IPv4 connections don't depend on it.

### 3b. If step 1+3 isn't enough: reject-route the control-plane IPv6 prefix

Steps 1 and 3 are sometimes **not sufficient on their own**, especially when
`tailscaled` is started **unattended** (a LaunchAgent / at boot) rather than by an
interactive `tailscale up`. Two things conspire:

- **The `/etc/hosts` IPv4 pin does not suppress AAAA.** macOS still resolves the
  hostname's IPv6 records from DNS and merges them with the hosts `A` record:

  ```bash
  dscacheutil -q host -a name controlplane.tailscale.com
  # returns BOTH the pinned 192.x A records AND ~16 2606:b740:49::x AAAA records
  ```

  So `tailscaled` still has IPv6 candidates for the **control plane** and, preferring
  IPv6, dials them first — straight into the black hole (`socket is not connected`).

- **The step-3 race is lost at cold start.** Deleting `::/0` every few seconds only
  helps if `tailscaled` happens to dial during a window where the route is absent.
  An interactive `up` often wins this race once; an auto-started daemon retrying
  against a VPN that reasserts its route on a timer can lose it *every* time and
  stay stuck in `NoState`.

The deterministic fix is a **reject route** for the control plane's IPv6 prefix.
Unlike PF packet-blocking (see "The PF dead end"), a reject route changes the
**route lookup result**: `connect()` to those IPv6 addresses fails *immediately and
synchronously* with `EHOSTUNREACH`, so the dialer falls back to IPv4 at once instead
of committing to IPv6 and only failing later on `write`.

```bash
# Resolve the current control-plane IPv6 prefix yourself (it changes over time):
dig +short controlplane.tailscale.com AAAA      # e.g. all under 2606:b740:49::/48

# Install a reject route for that /48 (routes it to loopback with the REJECT flag):
sudo route -n add -inet6 2606:b740:49::/48 ::1 -reject

# Verify — should report lo0 and a REJECT flag, NOT utunN:
route -n get -inet6 2606:b740:49::1
#   interface: lo0
#       flags: <UP,GATEWAY,REJECT,DONE,STATIC,PRCLONING>
```

Bake it into the same suppressor loop so it survives `LinkChange` events and the
VPN's reassertions (which can flush it):

```bash
#!/bin/bash
CTRL6="2606:b740:49::/48"     # re-check after Tailscale infra changes
while true; do
  iface=$(/sbin/route -n get -inet6 default 2>/dev/null | awk '/interface:/{print $2}')
  case "$iface" in
    utun*) /sbin/route -n delete -inet6 default >/dev/null 2>&1 ;;
  esac
  # keep the control-plane IPv6 prefix reject-routed
  if /sbin/route -n get -inet6 2606:b740:49::1 2>/dev/null | grep -qi "interface: utun"; then
    /sbin/route -n add -inet6 "$CTRL6" ::1 -reject >/dev/null 2>&1
  fi
  sleep 2
done
```

> Observed 2026-06 behind Cisco Secure Client: with only steps 1+3, an auto-started
> userspace `tailscaled` looped forever on
> `...->[2606:b740:49::103]:443: write: socket is not connected` and never reached
> `Success`. Adding the `/48` reject route made it fall back to IPv4 on the first
> attempt and connect immediately.

### Use it

Point any client at the SOCKS5 proxy. For SSH:

```sshconfig
Host my-peer-vpn
  HostName <PEER_TAILSCALE_IP>
  User <user>
  ProxyCommand nc -X 5 -x localhost:1055 %h %p
```

```bash
ssh my-peer-vpn
```

Use the peer's Tailscale **IP** rather than its MagicDNS name — MagicDNS
(`100.100.100.100`) is also captured by the VPN.

## The PF dead end (don't bother)

A natural idea: block outbound IPv6 with PF so connects fail *fast* and
`tailscaled` falls back to IPv4:

```
block return out quick inet6 all
```

**This does not work.** `tailscaled` keeps choosing IPv6 because the IPv6 default
*route* still exists — it never gets to the "connection failed, try IPv4" stage in
a way that disables IPv6 selection. Dropping the packets just produces the same
`socket is not connected` errors in a loop. **Deleting the route is what changes
`tailscaled`'s decision; blocking the packets does not.**

## Verification

```bash
TS=/usr/local/bin/tailscale
SOCK="$HOME/.tailscale-userspace/tailscaled.sock"

$TS --socket="$SOCK" ping <PEER_TAILSCALE_IP>
# pong from <peer> via <SERVER_PUBLIC_IP>:41641 in ~300ms   (direct, no relay)

$TS --socket="$SOCK" netcheck
#   * IPv4: yes
#   * IPv6: no, but OS has support   <-- correctly disabled now
```

## Notes

- The GUI Tailscale (kernel mode) still works normally when the VPN is
  **disconnected**; the userspace daemon is purely for the VPN-connected case and
  can coexist (it just shows up as a second device in your tailnet).
- The IPv6 suppressor only acts when the IPv6 default route points at a `utun*`,
  so it's a no-op when the VPN is down.
- If your VPN admin can add a **split-exclude** for `100.64.0.0/10` and
  `100.100.100.100/32`, that is the clean supported fix and makes all of the above
  unnecessary. This guide is for when you don't control the VPN concentrator.

---

*Provided as-is. Adjust interface names and paths for your machine.*
