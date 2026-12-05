---
title: "You Shall Boot: Bringing Bare-Metal Servers to Life with IPv6 and Tinkerbell"
date: 2026-12-04
description: "Tinkerbell can now boot bare-metal servers over IPv6. On a network that uses SLAAC, Smee can supply the boot URL while hosts configure their own addresses. Some UEFI firmware still asks DHCPv6 for an address, even when the router advertises M=0. Smee’s derived mode gives that firmware a short-lived address to fetch iPXE. From there, iPXE and CaptainOS can use SLAAC."
release: v0.26
author: "Viacheslav Biriukov"
authorGithub: "brk0v"
tags: ["ipv6", "smee", "DHCPv6", "deep-dive"]
image: "/images/blog/tinkerbell-ipv6.png"
previewImagePosition: "0% 59%"
toc: true
wide: true
largeText: true
---

# TL;DR

Tinkerbell can now boot bare-metal servers over <strong>IPv6</strong>. On a network that uses <strong>SLAAC</strong>, Smee can supply the boot URL while hosts configure their own addresses. Some UEFI firmware still asks DHCPv6 for an address, even when the router advertises `M=0`. Smee’s `derived` mode gives that firmware a short-lived address to fetch iPXE. From there, iPXE and CaptainOS can use SLAAC.

# Introduction

When you build a bare-metal provisioning service for a modern data center or lab, some decisions are hard to revisit. Your choice of framework, services, and network design determines how you’ll provision every machine that follows.

A network boot service should be simple enough to avoid frequent debugging over a slow and laggy KVM-over-IP. However it also needs to be flexible to support new hardware as you bring it into the rack, whether that means a different CPU architecture, a new accelerator, or a different network card.

The usual components of a network boot service are:

* <strong>IP address management system (IPAM)</strong> – to partition the address space and allocate addresses from it;
* <strong>DHCP server</strong> – to assign these addresses during network boot;
* <strong>Workflow manager</strong> – to process netboot execution graphs;
* <strong>Artifact storage</strong> – to keep netboot images, kernels, configs, etc;
* <strong>TFTP and HTTP(S) servers</strong> – to deliver the above artifacts;
* <strong>BMC services</strong> – IPMI, Redfish, etc.
* <strong>Orchestrator</strong> – the control plane for all of the above.

All these components should be resilient, highly available and configured with a single control plane that brings all these components together in a simple declarative way.

Tinkerbell has long been a solid choice for bare-metal provisioning. <strong>Version 0.26 added native IPv6 support</strong>, giving operators more flexibility in address management and network design.

We’ll explore IPv6 and its differences from IPv4, DHCPv6 and its deployment with DHCPv6 relays, the  core Tinkerbell components, and available options for building your own bare-metal provisioning and netboot service with IPv6 and SLAAC.

# Why boot over the network?

Before we dive into Tinkerbell and IPv6, let’s take a step back for a moment to answer a question. **Why do we need network booting in the first place?** There are several use cases.

* **Install an operating system on local disks.** \
For example, you can boot the same unattended Linux installer on every server with a predefined disk layout and packages.
* **Boot a system that runs entirely from memory.** \
A diskless compute node can load a Linux image into RAM at startup and keep a temporary filesystem in RAM.
* **Recover a machine with a broken operating system, bootloader, or kernel.**  \
A network-booted rescue environment lets you mount the local disks, repair the boot loader, replace a broken kernel, or copy important files.
* **Run hardware acceptance tests.** \
Boot a diagnostic image to stress-test CPU, GPU, memory, disks and network throughput before putting a new server into production.

# Why IPv6?

You might be curious why you should even care about IPv6 when IPv4 just works.

The IPv6 ([RFC 8200](https://datatracker.ietf.org/doc/html/rfc8200)) offers several practical advantages for data center networks:

* <strong>The initial address allocation is simpler and logical, with room for future growth</strong>. Standardized `/64` subnets remove tight IPv4 subnet-sizing math and reduce the risk of overlapping private address spaces. Every pod, microservice, and hypervisor can allocate  a `/64` prefix without overlay complexity or IPv4 private addresses ([RFC 1918 Address Allocation for Private Internets](https://www.rfc-editor.org/info/rfc1918/)).
* <strong>Reduced reliance on broadcast traffic</strong>. Replacing broadcast with multicast and Neighbor Discovery Protocol ([NDP](https://en.wikipedia.org/wiki/Neighbor_Discovery_Protocol)) cuts unnecessary packet processing across large Layer 2/Layer 3 fabrics.
* <strong>IPv6’s fixed 40-byte base header and lack of an IP header checksum</strong> simplify routine forwarding on routers and Layer 3 switches.

Although these IPv4 limitations can be mitigated to some extent, they can still introduce operational complexity.

# IPv6

Before we start, it is worth revisiting the IPv6 address assignment mechanisms and some fundamental concepts. If you are already familiar with these concepts, feel free to [jump to the Tinkerbell section](#tinkerbell).

## IPv6 unicast addresses

For this article, two types of IPv6 unicast address matter. The first is **Global Unicast Addresses (GUA)**, currently allocated from `2000::/3`. The second is **Link-Local Addresses (LLA)** belonging to `fe80::/10`. These are valid only within a single network link. There are more types and sub-types, but they are beyond the scope of this article.

The LLA plays a fundamental role in IPv6 operations, including Neighbor Discovery, Router Advertisements and DHCPv6.

## IPv6 address assignment

In IPv4 there are basically three common mechanisms for configuring addresses and routes on a host:

* **Static configuration** – static IPs and static routes configured during the system boot.
* **Dynamic addresses assigned by a DHCPv4 server** and dynamically configured routes from DHCPv4 and/or from dynamic routing protocols (BGPv4, OSPFv4), etc.
* **IPv4 link-local address** 169.254.0.0/16 ([RFC 3927](https://www.rfc-editor.org/rfc/rfc3927.html)) – if a host has no routable IPv4 address, for example because it received no DHCPv4 lease, it can automatically assign itself a link-local address to communicate with devices on the same link.

IPv6 continues to support these mechanisms, but extends them with a new mechanism called **Router Advertisement (RA)**. It enables more automation, adaptability and flexibility in designing and operating networks.

## Router Advertisement (RA)

IPv6 Router Advertisement (RA) is part of the Neighbor Discovery Protocol ([NDP](https://en.wikipedia.org/wiki/Neighbor_Discovery_Protocol)). Routers periodically multicast RAs to all IPv6 nodes on the local link (`ff02::1`). Each RA is an ICMPv6 message (type 134) sent from the router’s link-local address. When a host joins the network, it can send an ICMPv6 Router Solicitation (RS) (type 133) to request an RA. Hosts use RAs to discover routes, including the default route (not from DHCPv6) and can learn which prefixes to use for address autoconfiguration and even which DNS servers to use ([RFC 4861](https://www.rfc-editor.org/rfc/rfc4861.html), [RFC 8106](https://www.rfc-editor.org/rfc/rfc8106.html)).

> **Note**:
> IPv4 also defines ICMP Router Advertisements for discovering default routers in [RFC 1256](https://www.rfc-editor.org/rfc/rfc1256.html) but this mechanism is rarely used in practice.

To capture a Router Advertisement, run `tcpdump` on the client-facing interface. Replace `eth0` with your interface name.

```bash
sudo tcpdump -i eth0 -nn -vv -c 1 'icmp6 and ip6[40] = 134'
```

In this abbreviated example, `other stateful` means `O=1`, and the absence of `managed` means `M=0`. The prefix's `auto` flag means `A=1`.

```text
fe80::1 > ff02::1: ICMP6, router advertisement, length 48
    hop limit 64, Flags [other stateful], pref medium, router lifetime 1800s
      prefix info option (3), length 32 (4): 2001:db8:1::/64, Flags [onlink, auto]
```

The `managed` and `other stateful` flags are part of the [RA header](https://www.rfc-editor.org/rfc/rfc4861.html#section-4.2). The `onlink` and `auto` flags apply to the advertised prefix.

In order to fully grasp the Tinkerbell configuration options and DHCPv6 modes we need to get a quick overview of the main IPv6 RA flags. This will help us understand how to integrate IPv6 network devices with Tinkerbell.

## RA flags: M, O, and A

There are three flags particularly relevant to network booting: `M`, `O` and `A`:

* **`M` stands for Managed Address Configuration.** Setting `M=1` in the RA header signals that stateful DHCPv6 address configuration is available. The exchange follows `Solicit → Advertise → Request → Reply` (SARR), similar to how DHCPv4 allocates IPv4 addresses.
* **`O` stands for Other Configuration**. Setting `O=1` signals that clients can obtain other configuration information through DHCPv6, such as DNS server addresses or a <strong>boot URL</strong>. The Stateless DHCPv6 responds to `INFORMATION-REQUEST` messages. The client sends them to obtain DNS resolvers, NTP servers, and **network boot URL**. This flag can be set regardless of the `M` flag.
* **`A` stands for Autonomous.** Setting `A=1` on an advertised prefix allows a host to use that prefix for Stateless Address Configuration ([SLAAC](https://www.rfc-editor.org/rfc/rfc4862.html#section-5.5.3)). Simply speaking, it allows a receiver (a bare metal) to generate its own IPv6 address in a stateless manner using several predefined algorithms (we’ll talk about this later).

## DHCPv6 vs DHCPv4

When we set the `M=1`, `O=1`, or both, we should provide a DHCPv6 server in the network.

* With `M=1` the DHCPv6 server should be **Stateful** and it is responsible for allocating and assigning IPv6 addresses.
* With `M=0` and `O=1` we should deploy a **Stateless** DHCPv6 server, which responds to `INFORMATION-REQUEST` (message type 11) requests.

Tinkerbell includes a fully integrated DHCPv6 server called Smee.

Let’s take a look at the differences between DHCPv6 and DHCPv4, and understand the implications for network booting.

<div class="blog-post__table" role="region" aria-label="DHCPv4 and DHCPv6 comparison" tabindex="0">

| Feature | DHCPv4 | DHCPv6 |
| --- | --- | --- |
| Address assignment | `DISCOVER` → `OFFER` → `REQUEST` → `ACK` | `SOLICIT` → `ADVERTISE` → `REQUEST` → `REPLY` |
| Configuration only | `DHCPINFORM` → `DHCPACK` ([RFC 2131](https://www.rfc-editor.org/rfc/rfc2131.html#section-3.4)) | `INFORMATION-REQUEST` → `REPLY` |
| Initial discovery | `DHCPDISCOVER` from `0.0.0.0` to the broadcast address `255.255.255.255`. | `SOLICIT` from a link-local address to the link-scoped multicast group `ff02::1:2`. |
| Client identity | On Ethernet, `chaddr` carries a MAC address. Option 61 can carry a separate client identifier. | The client DUID identifies the client. |
| Default gateway | DHCP can advertise routers in option 3. | Clients learn default routers from Router Advertisements. |
| Network boot information | Typically a `next-server` address and boot filename. | Option 59 carries a boot URL ([RFC 5970](https://www.rfc-editor.org/rfc/rfc5970.html#section-3.1)). |

</div>

The table has some important differences that affect Tinkerbell netboot logic and features. We will explore these differences in more detail in later sections and show how Tinkerbell deals with these differences for IPv6 support, and how you need to configure Smee and network components.

Capture DHCPv6 traffic on the client-facing interface.

```bash
sudo tcpdump -i eth0 -nn -vv -s0 'ip6 and udp and (port 546 or port 547)'
```

The example output shows the four-message SARR exchange.

```text {hl_lines=[2,10,19,29]}
12:00:01.000001 IP6 fe80::100.546 > ff02::1:2.547:
    dhcp6 solicit
    (xid=a1b2c3
      (client-ID hwaddr type 1 525400123456)
      (IA_NA IAID:1 T1:0 T2:0)
      (elapsed-time 0)
      (option-request DNS-server))

12:00:01.002001 IP6 fe80::1.547 > fe80::100.546:
    dhcp6 advertise
    (xid=a1b2c3
      (client-ID hwaddr type 1 525400123456)
      (server-ID hwaddr type 1 525400abcdef)
      (IA_NA IAID:1 T1:1800 T2:2880
        (IA_ADDR 2001:db8:1::100
          pltime:3600 vltime:7200)))

12:00:02.000001 IP6 fe80::100.546 > ff02::1:2.547:
    dhcp6 request
    (xid=d4e5f6
      (client-ID hwaddr type 1 525400123456)
      (server-ID hwaddr type 1 525400abcdef)
      (IA_NA IAID:1 T1:0 T2:0
        (IA_ADDR 2001:db8:1::100
          pltime:3600 vltime:7200))
      (option-request DNS-server))

12:00:02.002001 IP6 fe80::1.547 > fe80::100.546:
    dhcp6 reply
    (xid=d4e5f6
      (client-ID hwaddr type 1 525400123456)
      (server-ID hwaddr type 1 525400abcdef)
      (IA_NA IAID:1 T1:1800 T2:2880
        (IA_ADDR 2001:db8:1::100
          pltime:3600 vltime:7200))
      (DNS-server 2001:db8:1::53))
```

As you can see the **client uses its link-local addresses** for the request. And the server assigns the address `2001:db8:1::100` address and a DNS resolver: `2001:db8:1::53`.

## DNS resolvers, search domains, and hostnames

Another difference from DHCPv4 is that IPv6 provides several mechanisms to advertise DNS resolvers, a search domain and a hostname to nodes.

DHCPv6 options 23 and 24 carry recursive DNS server addresses and a DNS search list. Routers can also advertise those settings in the `RDNSS` and `DNSSL` RA options.

Option 39 is the DHCPv6 Client FQDN option. The specification limits it to Solicit, Request, Renew, and Rebind, which restricts its use to stateful DHCPv6 exchanges and a client that sends only `INFORMATION-REQUEST`messages can not get its hostname through option 39.

One workaround is to configure the CaptainOS hostname during early boot, by  passing `systemd.hostname=grizzly01` to the CaptainOS kernel command line. To configure the hostname of the installed operating system, write its hostname in the target filesystem as part of the provisioning workflow.

## Stateless Address Autoconfiguration (SLAAC)

Setting the `A=1` flag allows hosts to configure their own IPv6 addresses using the advertised prefix.

SLAAC lets a Linux host configure its own IPv6 addresses without a stateful DHCPv6 server assigning an address. When an IPv6-enabled interface comes up, it typically creates a link-local address in the `fe80::/10` range. If a router sends an RA with a prefix marked with `A=1` flag, the host combines that prefix, typically a `/64`, with an interface MAC address (the default behaviour) to form a final address. Before using the address, the host normally runs Duplicate Address Detection (DAD) to check whether another device on the same link already uses it ([RFC 4862](https://datatracker.ietf.org/doc/html/rfc4862)).

There are several mechanisms for generating the IPv6 address on the host, but we are primarily interested in [modified EUI-64](https://en.wikipedia.org/wiki/MAC_address). The DHCPv6 client uses the interface’s 48-bit MAC hardware address to deterministically generate its IPv6 address by encoding MAC address in the IPv6 address.

For example: the MAC address `00:1A:2B:3C:4D:5E` becomes the IPv6 link-local address `fe80::21a:2bff:fe3c:4d5e` using EUI-64.

<strong>There are two important implications for Tinkerbell:</strong>

1. **It is possible to extract a MAC address from the SLAAC IPv6 address** including the link-local address used as a source address for a DHCPv6 request.
2. **You can build a network boot service with Tinkerbell without a stateful DHCPv6 by delegating address configuration to routers and hosts**. However, there is a catch, which we will explore in the section on Smee's `derived` mode.

# Tinkerbell

Now that we have a basic understanding of IPv6 and DHCPv6, let's explore the fundamentals of Tinkerbell. This walkthrough uses the `tinkerbell.org/v1alpha1` API. First thing to know is tinkerbell uses Kubernetes as its control plane.

> **Note**:
> To anticipate a common question: What if I don't have a Kubernetes cluster running? You can build a single self-contained binary that includes Tinkerbell, the Kubernetes API server, the controller manager, etcd.
> <strong>The combined binary can run even on modern network switches.</strong>

Tinkerbell defines the following Kubernetes custom resources (CRs) in its current `v1alpha1` API:

* <code><a href="https://tinkerbell.org/docs/v0.22/concepts/hardware/">Hardware</a></code> – a hardware inventory record containing boot settings, MAC addresses, networking configuration and per-host overrides for the global config.
* <code><a href="https://tinkerbell.org/docs/v0.22/concepts/templates/">Template</a></code> – the installation steps, a reusable definition for different `Hardware` objects and `Workflows`.
* <code><a href="https://tinkerbell.org/docs/v0.22/concepts/workflows/">Workflow</a></code> – an execution of a `Template` on a machine. It also provides a way to supply template variables for each execution.

<img src="/images/blog/tinkerbell-ipv6/tinkerbell-crds.png" alt="" width="80%">

Tinkerbell consists of the following components:

* <strong>[Smee](https://tinkerbell.org/docs/v0.22/services/smee/)</strong> – a DHCP server that also serves iPXE binaries and scripts over TFTP and HTTP. It reads the boot policy from `Hardware` and provides the files required for network booting.
* <strong>[Tink Controller](https://tinkerbell.org/docs/v0.22/services/tink-controller/)</strong> – a custom Kubernetes controller that reconciles `Workflow` objects and tracks their status.  In other words it’s a netboot workflow manager.
* <strong>[Tink Server](https://tinkerbell.org/docs/v0.22/services/tink-server/)</strong>  exposes a gRPC API, through which Tink Agent retrieves actions and reports their status.
* <strong>[Tink Agent](https://tinkerbell.org/docs/v0.22/services/tink-worker/)</strong> – a worker that runs within CaptainOS.
* Artifact server – an NGINX-backed HTTP server that serves kernels and images `initramfs`.
* <strong>[CaptainOS](https://github.com/tinkerbell/captain/)</strong> – a minimal, systemd-based in-memory OS for Tinkerbell bare-metal provisioning.

## The Tinkerbell network boot sequence

The general bare-metal network boot sequence and interactions between components:

<img src="/images/blog/tinkerbell-ipv6/tinkerbell-services.png" alt="" width="">

The firmware requests a boot URL and fetches an architecture-appropriate iPXE EFI binary over HTTP or TFTP, depending on the boot path.

1. iPXE gets a script URL from Smee for the subsequent boot stages.
2. iPXE executes the script, which downloads the CaptainOS kernel and `initramfs` from an HTTP server.
3. CaptainOS brings up networking, retrieves the Tink Agent image, and starts the agent.
4. The agent fetches workflow actions from Tink Server over gRPC and reports their status.
5. Tink Controller reconciles the `Workflow` state in Kubernetes.

## IPv6 support in Tinkerbell

Tinkerbell v0.26.0 added IPv6 support to the `Hardware` resource and introduced four DHCPv6 modes in Smee:

* `stateless` – handles requests from clients whose MAC addresses match existing `Hardware` objects. The client gets its address through SLAAC. The DHCPv6 server is stateless and responds only to `INFORMATION-REQUEST` messages, providing information such as DNS server addresses and boot URLs.
* `auto-stateless` –  extends `stateless`  mode to support unknown machines, with default boot information and a static fallback iPXE script. Suitable for node discovery and building zero-touch provisioning workflows. The DHCPv6 is still in stateless mode.
* `reservation` – assigns the IPv6 address recorded on the matching `Hardware` CR interface by MAC address. The DHCPv6 runs in Stateful mode and handles stateful DHCPv6 exchanges.
* `derived` – a special mode, it behaves like the `reservation` mode when `Hardware `has address information. Otherwise, it derives a short-lived IPv6 address from the MAC address on demand.

The following guidelines can help you choose the appropriate mode.

Start with `stateless` if your clients already have `Hardware` records and can boot using SLAAC and DHCPv6 `INFORMATION-REQUEST` messages.

Use `auto-stateless` for a discovery flow that also serves clients without `Hardware` records.

Use `reservation` when Smee should assign a recorded IPv6 address. You may need additional IPAM integrations on top of `Hardware` CR.

And use `derived` when known clients need a short-time addresses through stateful DHCPv6, and you want to do it in a flexible way. See the [dedicated section for more details](#smees-derived-dhcpv6-mode)).

> **Note**:
> One limitation for the current `v1alpha1` API is that each `Hardware` interface supports a single address reservation. That address could be IPv4 or IPv6 ([address reservation limits](https://github.com/tinkerbell/tinkerbell/blob/6e7d277/docs/technical/DHCP_BOOT_MODES.md#address-reservation-limitations)).

So let’s now compare the Smee modes with the available network configuration options. For our netboot service the most useful combinations of settings are:

<div class="blog-post__table" role="region" aria-label="Router Advertisement flags and Smee modes" tabindex="0">

| M | O | A | Expected client behavior | Smee mode |
| :-: | :-: | :-: | --- | --- |
| 0 | 1 | 1 | Clients that follow the flags use SLAAC and send `INFORMATION-REQUEST`. | `stateless` or `auto-stateless` for discovery. |
| 0 | 1 | 1 | Some firmware, such as EDK II, sends `SOLICIT` anyway. | `derived` with a usable prefix or an IPv6 reservation. `reservation` also works with a reserved address. |
| 1 | 0 | 0 | Clients use DHCPv6 for addresses and RA for the default router. | `reservation` or `derived`. |
| 1 | 1 | 1 | Clients can use both DHCPv6 addressing and SLAAC. | `reservation` or `derived`. |

</div>

For more detailed information please read the official documentation about [DHCP boot modes](https://github.com/tinkerbell/tinkerbell/blob/v0.26.0/docs/technical/DHCP_BOOT_MODES.md).

## Client identity with DHCPv6

As we saw earlier, DHCPv6 does not include a dedicated client MAC address field and instead identifies clients using a **DHCP Unique Identifier (DUID)**.

When Tinkerbell boots a server over a network it **goes through several firmware and software stages**. In DHCPv4 the stable identity for a request is usually a MAC address (even though there is also a Client Identifier option). But with DHCPv6 we don’t have MAC address anymore in the request. The reason for the migration in DHCPv6 was the understanding that a host with multiple network interfaces should have a consistent identity.

However, DUIDs come in several [formats](https://www.rfc-editor.org/rfc/rfc9915.html#section-11) that still contain a MAC address if these types are `DUID-LL` or `DUID-LLT`. But for the other two types `DUID-UUID` and `DUID-EN` it is not possible to extract a MAC address at all.

This adds complexity for Tinkerbell, where **during the boot cycle a bare-metal node passes through several stages with different DHCPv6 clients**. Each boot stage can use a different DUID format.

In the particular Tinkerbell case, the boot sequence usually: UEFI from [EDK II](https://github.com/tianocore/edk2/blob/fcac2f3a6dfc7d7ba24ae12c70264e9caca1bf53/NetworkPkg/Dhcp6Dxe/Dhcp6Utility.c#L65-L151) sends `DUID-LLT`, but iPXE uses [DUID-UUID](https://github.com/ipxe/ipxe/blob/master/src/net/udp/dhcpv6.c#L971-L979), finally, `systemd-networkd` in CaptainOS uses [DUID-EN](https://www.freedesktop.org/software/systemd/man/262/networkd.conf.html) options by default. 
**So as you can see the DUID changes several times and takes several different forms.**

It’s critical for a network boot service to be able to reliably identify the host and provide the correct configs and binaries regardless of the current boot stage. Debugging and troubleshooting are also much simpler when the node can be reliably identified.

**Tinkerbell used MAC addresses as identifiers for a host**. For IPv6 Tinkerbell keeps MAC addresses as the hardware identifier. In order to deal with the multiple Ethernet interfaces on one server, the `Hardware` CRD allows users to specify a list of MAC addresses.

The only question here is how to extract the MAC address properly from all clients’ DHCPv6 requests within Tinkerbell's Smee DHCPv6 server.

But before we talk about it, we need to cover one more topic – the data center networking with top of rack switches (ToR) and why we need DHCPv6 relays.

## Top-of-rack switches (ToR) and DHCPv6 relays

Without going into too much detail, let's understand modern data center design and the importance of controlling the size of Layer 2 (L2) networks. Large L2 domains increase the scope of broadcast and unknown unicast traffic, and put additional pressure on switch MAC address tables. A single misbehaving device can potentially affect many servers within the same L2 domain. DHCPv6 service relies on link-local multicast and wants to avoid all these issues.

In order to mitigate these risks, modern data center architectures typically limit Layer 2 domains to a single rack, or in some cases they may extend across an entire data hall row. These architectures therefore rely on Layer 3 (L3) routing for inter-rack communication (aggregation spine devices). This approach reduces the blast radius of network failures and makes the network more scalable, predictable, and easier to operate.

The switch that forms the Layer 2 boundary for a rack is called a top of rack (ToR) or a leaf switch. End of row (EoR) switches play the same role but they aggregate connections at the row level rather than the rack level.

As we aim to keep our Layer 2 domains small, we need to deal with protocols which rely on link-local multicast. Tinkerbell Smee DHCPv6 server alone can only serve clients in its rack in such a design, because the link-local multicast `ff02::1:2` address is limited to the L2 rack domain.

The solution is a DHCPv6 relay. The relay usually sits on a ToR switch and listens to the same multicast address as a DHCPv6 server `[ff02::1:2]:547`. It wraps the message in a unicast `RELAY-FORWARD` request and sends it to the upstream DHCPv6 server over UDP 547. The relay also adds additional metadata needed for the target DHCP server to make the appropriate address allocation.

Tinkerbell Smee handles `RELAY-FORWARD` messages, and returns a `RELAY-REPLY` message to the relay on the ToR, which finally delivers the inner reply to the client ([RFC 9915](https://www.rfc-editor.org/rfc/rfc9915.html#section-19)).

<img src="/images/blog/tinkerbell-ipv6/dhcpv6-relay.png" alt="" width="90%">

## How Smee extracts MAC addresses

Now we are ready to talk about how Tinkerbell extracts MAC addresses from DHCPv6 messages. Smee supports the following mechanisms for identifying the client's MAC address from a DHCPv6 request ([Smee client identification](https://github.com/tinkerbell/tinkerbell/blob/6e7d277/docs/technical/DHCP_BOOT_MODES.md#dhcpv6-client-identification)).

**Direct traffic**: Smee checks for a link-layer address in `DUID-LL` or `DUID-LLT`, then attempts to extract it from the client's link-local source address if it is derived from modified [EUI-64](https://en.wikipedia.org/wiki/IPv6_address).

**Relayed traffic**: Smee checks [option 79 (RFC 6939)](https://www.rfc-editor.org/rfc/rfc6939.html#section-5) in the innermost `RELAY-FORWARD`, then attempts to extract it from the relay message's `peer-address` field, then checks `DUID-LL` or `DUID-LLT` in the encapsulated client message.

If none of those paths yields a usable MAC, Smee ignores the request. This also applies in `auto-stateless` mode: the machine may not have a corresponding `Hardware` object, but Smee must still be able to determine its MAC address.

## DHCPv6 Relay option 79

DHCPv6 Relay Option 79 is the **Client Link-Layer Address** option. A DHCPv6 relay  can add a client’s MAC address to its `RELAY-FORWARD` message to provide this information to Smee DHCPv6 server ([RFC 6939](https://www.rfc-editor.org/rfc/rfc6939.html)).

**Production-grade network equipment often supports option 79 out of the box**. But implementing your own relay on the GNU/Linux networking stack is less straightforward than it may look. The reason is a UDP socket does not expose the original Ethernet header. It makes sense, because the L3 datagram can be forwarded by a number of routers. In our particular case we know that it’s in the same L2 domain, but still can’t easily access it. Possible approaches could be (without delving deep):

* Querying the neighbor table to extract MAC addresses from it. It's not reliable and can return empty results. A race condition can occur if a multicast `Solicit` message reaches the relay before Neighbor Discovery has learned the client’s MAC.
* Capturing incoming Ethernet frames using `PF_PACKET` sockets. Linux exposes this family as `AF_PACKET`. With `SOCK_RAW`, we can extract the source MAC address from the Ethernet header. One example of this approach is the [SONiC option 79](https://github.com/sonic-net/sonic-dhcp-relay/blob/6a6ce245125d600ad07fc02638e96ba6c18d1b4b/src/relay.cpp) relay. It filters incoming DHCPv6 frames, copies the Ethernet source into option 79, and sends `RELAY-FORWARD` over UDP. This approach is robust but could be complex to write correctly.
* Using `eBPF` with `tc`. An ingress  `tc` program could extract the source MAC and insert the option 79 into the DHCPv6 message or update an `eBPF` map.

## Smee's derived DHCPv6 mode

One of the advantages of an IPv6 network with `M=0`, `O=1` and SLAAC is that the address allocation can be handled independently of the network boot service. Routers and hosts can handle much of the network configuration themselves – assign an IPv6 address, configure the default route using Router Advertisements, and leave Smee responsible only for providing the boot URL and other configuration information.

The `stateless` Smee mode works well with well-tested hardware that fully supports SLAAC in their firmware, but in reality some firmware implementations do not fully support this functionality.

Some firmware boot paths initiate stateful DHCPv6 even on a link configured for SLAAC with `M=0`. So far, we have treated the RA flags as rules that clients are expected to follow (which is generally a reasonable assumption), but nothing prevents a client from sending a `Solicit` request with `M=0`. For example, the [EDK II](https://github.com/tianocore/edk2/blob/fcac2f3a6dfc7d7ba24ae12c70264e9caca1bf53/NetworkPkg/Dhcp6Dxe/Dhcp6Utility.c#L65-L151) HTTP Boot implementation and the UEFI specification’s IPv6 HTTP Boot start with `Solicit` regardless of whether the `M` flag is set. The interface could even have a routable IPv6 address assigned to the interface. This GitHub [issue](https://github.com/tianocore/edk2/issues/9832) reports such behaviour, where a netboot client sends a Solicit DHCPv6 request in such cases.  If there is no response, the boot fails. However, a Smee server configured to handle only `INFORMATION-REQUEST` (`stateless` mode) cannot satisfy that exchange.

One possible solution is to switch to `reservation` mode and configure an IPv6 address for every `Hardware` object. However, this introduces additional operational complexity and completely ignores one of the main benefits of automatic address configuration (SLAAC).

This is why Smee provides a hybrid mode called `derived`. This mode derives an IPv6 address when a client initiates a stateful DHCPv6 exchange if no address is reserved in the corresponding `Hardware` object. In order to do that Smee needs to decide which prefix to use and what algorithm to use with the prefix.

To generate the interface identifier, Smee uses a deterministic hash of the MAC address.

To determine the prefix, Smee behaves differently for direct `SARR` requests and for requests received from relays with `RELAY-FORWARD` messages.

* **For direct requests** – Tinkerbell has a configuration option, where you can specify an address pool.
* **For relay requests** – Smee uses the `link-address` field from the relay’s `RELAY-FORWARD`.

To inspect the `link-address` field, let's capture DHCPv6 relay traffic on the server-facing interface.

```bash
sudo tcpdump -i eth0 -nn -vv -s0 'ip6 and udp src port 547 and udp dst port 547'
```

In the example output, `tcpdump` prints this field as `linkaddr`.

```text
2001:db8:99::1.547 > 2001:db8:99::20.547:
  dhcp6 relay-fwd (linkaddr=2001:db8:120:10::1 peeraddr=fe80::abcd:1234
    (relay-message (dhcp6 solicit (xid=a1b2c3
      (client-ID hwaddr type 1 525400123456)
      (IA_NA IAID:1 T1:0 T2:0)))
    (opt_79))
```

As shown in the `tcpdump` capture the `link-address` contains the network prefix information, but the prefix length is still unknown, so there is a setting to specify it globally too (the default is `/64`).

**These are boot-only addresses**. Smee does not maintain a lease database. If the client detects a duplicate, Smee will derive the same address on retry as long as the MAC address and prefix remain the same. We don’t expect a high rate of collisions, because these generated addresses are short-lived and should be used as a workaround to quickly download the iPXE binary. Deterministic address generation also simplifies debugging and troubleshooting. Subsequent stages of the boot process with iPXE and CaptainOS can use SLAAC properly, and don’t send SARR requests.

For more information, see the [derived DHCPv6 documentation](https://github.com/tinkerbell/tinkerbell/blob/6e7d277/docs/technical/DHCP_BOOT_MODES.md#derived-dhcpv6).

With these mechanisms in place Tinkerbell and Smee can offer **`derived` mode as a flexible default** if you need maximum flexibility and support a variety of hardware.

## An IPv6 network boot, step by step

This example uses UEFI HTTP Boot over IPv6 with `M=0`, `O=1`, and `A=1` on a link without a DHCPv6 relay.

1. **UEFI firmware** uses stateful DHCPv6 to get a derived address and download the iPXE `snp.efi` binary.
2. **iPXE** uses SLAAC for its address and sends `INFORMATION-REQUEST` for boot information. It then retrieves `auto6.ipxe` and the CaptainOS boot artifacts.
3. **CaptainOS** brings up Linux networking and starts the provisioning agent.

<img src="/images/blog/tinkerbell-ipv6/tinkerbell-ipv6-flow.png" alt="" width="80%">

# What about dual-stack networking?

A natural question is whether IPv4 and IPv6 can be used simultaneously.

While this is possible, it may not be the best approach. Although it could be necessary in some environments where the firmware supports network booting only over IPv4, a simpler approach can be to deploy a minimal DHCPv4 service only to deliver iPXE as soon as possible. You could even deploy it on ToRs alongside with DHCPv6 relay.

A dual-stack setup introduces several potential issues:

* **Possible races between DHCPv4 and DHCPv6** make the boot process non-deterministic and hard to debug.
* **Dual-stack name resolution can decide to use unreachable addresses** and introduce delays and complicate retry behaviour. For example, iPXE asks for `AAAA` records first when IPv6 DNS is configured.

<div style="text-align:right">
    <strong style="font-size: 24px; margin-top:20px">You shall boot</strong>
</div>
