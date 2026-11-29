# Sandbox lesson 3: Subnet Boundaries & Masks

_Level: Beginner — BuildTheNet 3D Sandbox_

**Status: Verified.** Completed on 2026-11-29; every requirement was machine-checked against the network built in BuildTheNet and passed.

Snapshot taken 2026-11-29. Built in a simulation — no physical or production equipment was involved.

## Scenario

Devices without a default gateway can only communicate with peers on the exact same subnet mask boundary.

## Objective

Deploy 1 Switch and 2 PCs. Configure PC-1 with 172.16.1.10/24 and PC-2 with 172.16.1.20/24. Ping to verify successful local subnet transmission.

## Checks

| # | Check | Status | Checked by |
|---|---|---|---|
| 1 | Deploy 1 Switch and 2 PCs. Configure PC-1 with 172.16.1.10/24 and PC-2 with 172.16.1.20/24. Ping to verify successful local subnet transmission. | Passed | Sandbox check |

## Result

The lesson's check passed on this snapshot:

> Subnet boundary check passed!

## What I did

Built from an empty canvas: 3 devices and 2 cables.

- Juniper-EX-1 (SWITCH): [running-config](configs/Juniper-EX-1.txt)
- PC-1 (PC): 172.16.1.10 255.255.255.0
- PC-2 (PC): 172.16.1.20 255.255.255.0

- Cabled PC-2 Eth0 to Juniper-EX-1 ge-0/0/0
- Cabled PC-1 Eth0 to Juniper-EX-1 ge-0/0/1

## Topology

![Topology diagram](topology.svg)

## Addressing

| Device | Interface | Address | Mask | Mode | Gateway |
|---|---|---|---|---|---|
| PC-1 | Eth0 | 172.16.1.10/24 | 255.255.255.0 | VLAN 1 |  |
| PC-2 | Eth0 | 172.16.1.20/24 | 255.255.255.0 | VLAN 1 |  |

## Device configurations

Running-configs as `show running-config` prints them in the BuildTheNet sandbox. Passwords, secrets, keys and SNMP communities are replaced with `<removed>`.

- [Juniper-EX-1](configs/Juniper-EX-1.txt)

---

Built on [BuildTheNet](https://www.buildthenet.io/sandbox)
