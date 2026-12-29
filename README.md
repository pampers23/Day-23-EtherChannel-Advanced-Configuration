# Day 23 – EtherChannel Advanced Configuration

## Overview

This lab explores advanced EtherChannel configuration using Cisco Packet Tracer. It covers two EtherChannel negotiation protocols: Port Aggregation Protocol (PAgP) and Link Aggregation Control Protocol (LACP).

The objective is to configure, test, compare, and troubleshoot EtherChannel negotiation modes while verifying how Spanning Tree Protocol (STP) handles bundled physical links.

## Objectives

- Configure EtherChannel using PAgP.
- Understand PAgP Desirable and Auto modes.
- Test why Auto + Auto does not establish a PAgP channel.
- Configure EtherChannel using LACP.
- Understand LACP Active and Passive modes.
- Compare LACP Active + Passive with Passive + Passive.
- Verify EtherChannel operation using Cisco IOS commands.
- Verify STP recognizes EtherChannel as one logical interface.
- Test end-to-end connectivity between PCs.
- Save switch configurations.

## Network Topology

### Devices Used

| Device | Quantity |
|---|---:|
| Cisco 2960 Switch | 2 |
| PC | 2 |
| Copper Cross-Over cables | 2 |
| PC-to-switch connections | 2 |

### Connections

| Source | Interface | Destination | Interface |
|---|---|---|---|
| PC1 | FastEthernet0 | SW1 | Fa0/1 |
| PC2 | FastEthernet0 | SW2 | Fa0/1 |
| SW1 | Fa0/23 | SW2 | Fa0/23 |
| SW1 | Fa0/24 | SW2 | Fa0/24 |

Two physical links connect SW1 and SW2 and are bundled into one logical EtherChannel interface, Port-channel 1 (Po1).

## IP Addressing

| Device | IPv4 Address | Subnet Mask | Default Gateway |
|---|---|---|---|
| PC1 | 192.168.22.1 | 255.255.255.0 | Blank |
| PC2 | 192.168.22.2 | 255.255.255.0 | Blank |

Both PCs belong to the same subnet, so a default gateway is not required for this connectivity test.

---

# Lab 1 – PAgP Fundamentals

## Step 1 – Configure PAgP Desirable on SW1

PAgP is Cisco's proprietary EtherChannel negotiation protocol.

The Desirable mode actively initiates negotiation to establish an EtherChannel.

On SW1:

```cisco
enable
configure terminal
interface range fastEthernet 0/23 - 24
channel-group 1 mode desirable
end
```

This configures both physical interfaces to participate in EtherChannel group 1 using PAgP Desirable mode.

Initially, suspended member warnings were expected because SW2 had not yet been configured.

## Step 2 – Configure PAgP Auto on SW2

Auto mode waits for the other switch to initiate negotiation.

On SW2:

```cisco
enable
configure terminal
interface range fastEthernet 0/23 - 24
channel-group 1 mode auto
end
```

## Step 3 – Troubleshoot Physical Interface Compatibility

During initial configuration, Packet Tracer reported:

```text
%EC-5-CANNOT_BUNDLE2:
Fa0/24 is not compatible with Fa0/23 and will be suspended
(duplex of Fa0/24 is half, Fa0/23 is full)
```

The interfaces had a duplex mismatch.

We configured full duplex on both member interfaces on SW2:

```cisco
configure terminal
interface range fastEthernet 0/23 - 24
duplex full
end
```

Fa0/24 still appeared as `notconnect`, even though its configuration showed full duplex.

We then removed and reconnected the physical cable between SW1 Fa0/24 and SW2 Fa0/24 using a Copper Cross-Over connection.

After reconnecting, both interfaces showed connected status.

## Step 4 – Verify PAgP EtherChannel

On both switches:

```cisco
show etherchannel summary
```

Expected operational output:

```text
Group  Port-channel  Protocol  Ports

1      Po1(SU)       PAgP      Fa0/23(P) Fa0/24(P)
```

Interpretation:

- `Po1` – Port-channel 1.
- `S` – Layer 2 EtherChannel.
- `U` – Port-channel is in use.
- `P` – Physical interface is successfully bundled.
- `PAgP` – EtherChannel negotiation protocol.

Both physical links successfully joined the logical EtherChannel.

## Step 5 – Test PAgP Auto + Auto

To understand the difference between negotiation modes, we changed SW1 from Desirable to Auto.

On SW1:

```cisco
enable
configure terminal
interface range fastEthernet 0/23 - 24
channel-group 1 mode auto
end
```

Both SW1 and SW2 were now configured for Auto mode.

Verification:

```cisco
show etherchannel summary
```

Observed output:

```text
1  Po1(SD)  PAgP  Fa0/23(I) Fa0/24(D)
```

The EtherChannel did not establish successfully.

**Explanation:**

Both switches were waiting for the other switch to initiate negotiation. Neither switch initiated the negotiation process.

PAgP Desirable + Auto can establish a channel, but Auto + Auto cannot.

## Step 6 – Restore PAgP Desirable + Auto

On SW1:

```cisco
enable
configure terminal
interface range fastEthernet 0/23 - 24
channel-group 1 mode desirable
end
```

We verified the EtherChannel again:

```cisco
show etherchannel summary
```

The channel returned to:

```text
1  Po1(SU)  PAgP  Fa0/23(P) Fa0/24(P)
```

PAgP Desirable + Auto was operational again.

---

# Lab 2 – LACP Active vs. Passive

## Step 1 – Remove the Previous PAgP Configuration

Before testing LACP, we removed the existing EtherChannel membership on both switches.

On both SW1 and SW2:

```cisco
configure terminal
interface range fastEthernet 0/23 - 24
no channel-group 1
end
```

We then configured LACP as the channel protocol on each physical interface.

On both switches:

```cisco
configure terminal
interface fa0/23
channel-protocol lacp
exit
interface fa0/24
channel-protocol lacp
end
```

## Step 2 – Clear the Previous Port-channel Interface

During protocol migration, Packet Tracer continued showing the old PAgP protocol even after changing the physical interface configuration.

We investigated the logical Port-channel interface and cleared the stale Port-channel configuration.

On both switches, where the interface existed:

```cisco
configure terminal
no interface port-channel 1
end
```

After clearing the old logical interface, the EtherChannel summary showed zero channel groups.

The physical interfaces were then prepared for the new LACP configuration.

## Step 3 – Configure LACP Active on SW2

Active mode actively initiates LACP negotiation.

On SW2:

```cisco
configure terminal
interface range fastEthernet 0/23 - 24
no shutdown
channel-protocol lacp
channel-group 1 mode active
end
```

## Step 4 – Configure LACP Passive on SW1

Passive mode waits for an LACP negotiation request from the other switch.

On SW1:

```cisco
configure terminal
interface range fastEthernet 0/23 - 24
no shutdown
channel-protocol lacp
channel-group 1 mode passive
end
```

A temporary suspended warning appeared while the remote interfaces were not yet participating in LACP. After negotiation, the EtherChannel successfully formed.

## Step 5 – Verify LACP Active + Passive

On both switches:

```cisco
show etherchannel summary
```

Observed output:

```text
1  Po1(SU)  LACP  Fa0/23(P) Fa0/24(P)
```

We also checked the running configuration to confirm the negotiation modes.

On SW1:

```cisco
show running-config
```

Relevant configuration:

```cisco
interface FastEthernet0/23
 channel-protocol lacp
 channel-group 1 mode passive

interface FastEthernet0/24
 channel-protocol lacp
 channel-group 1 mode passive
```

On SW2:

```cisco
show running-config
```

Relevant configuration:

```cisco
interface FastEthernet0/23
 channel-protocol lacp
 channel-group 1 mode active

interface FastEthernet0/24
 channel-protocol lacp
 channel-group 1 mode active
```

**Result:** LACP Active + Passive successfully established the EtherChannel.

## Step 6 – Test LACP Passive + Passive

We changed SW2 to Passive mode to test whether two passive switches could establish a new LACP EtherChannel.

On SW2:

```cisco
configure terminal
interface range fastEthernet 0/23 - 24
channel-group 1 mode passive
end
```

Both switches were now configured for Passive mode.

We cleared the old Port-channel interfaces on both switches and rebuilt the configuration with Passive mode on both sides.

On SW1:

```cisco
configure terminal
interface range fastEthernet 0/23 - 24
no shutdown
channel-protocol lacp
channel-group 1 mode passive
end
```

On SW2:

```cisco
configure terminal
interface range fastEthernet 0/23 - 24
no shutdown
channel-protocol lacp
channel-group 1 mode passive
end
```

Unexpectedly, Packet Tracer showed:

```text
1  Po1(SU)  LACP  Fa0/23(P) Fa0/24(P)
```

The channel formed in the simulation despite both interfaces being configured as Passive.

**Important protocol note:**

Under normal Cisco LACP negotiation behavior, Passive + Passive should not establish a new EtherChannel because neither side initiates negotiation.

Packet Tracer did not accurately demonstrate this expected behavior in our test. We documented this as a simulator limitation rather than treating the observed result as correct protocol behavior.

## Step 7 – Restore LACP Active + Passive

We restored the intended working configuration.

On SW2:

```cisco
configure terminal
interface range fastEthernet 0/23 - 24
channel-group 1 mode active
end
```

SW1 remained in Passive mode.

We verified both switches:

```cisco
show etherchannel summary
```

Final output on both switches:

```text
1  Po1(SU)  LACP  Fa0/23(P) Fa0/24(P)
```

LACP Active + Passive was restored successfully.

---

# Lab 3 – EtherChannel and Spanning Tree Verification

## Step 1 – Verify Spanning Tree

On SW1:

```cisco
show spanning-tree vlan 1
```

Relevant output:

```text
Interface        Role Sts Cost      Prio.Nbr Type

Po1              Desg FWD 12        128.27   P2p
Fa0/1            Desg FWD 19        128.1    P2p
```

**Explanation:**

- `Po1` is the logical EtherChannel interface.
- `Desg` means Designated Port.
- `FWD` means Forwarding state.
- `Fa0/1` is the PC-facing interface.
- The individual member interfaces Fa0/23 and Fa0/24 are represented by Po1 in the STP output.

This confirms that Spanning Tree recognizes the EtherChannel as one logical connection instead of treating the two physical links as separate paths.

---

# Lab 4 – End-to-End Connectivity Testing

## Step 1 – Configure PC1

Open PC1:

Desktop → IP Configuration

Configure:

```text
IPv4 Address: 192.168.22.1
Subnet Mask:  255.255.255.0
Default Gateway: Blank
```

## Step 2 – Configure PC2

Open PC2:

Desktop → IP Configuration

Configure:

```text
IPv4 Address: 192.168.22.2
Subnet Mask:  255.255.255.0
Default Gateway: Blank
```

Initially, the ping test timed out because the PC IP configuration fields were blank.

After configuring both PCs, we repeated the connectivity test.

## Step 3 – Test PC1 to PC2

On PC1:

```text
ping 192.168.22.2
```

Successful output:

```text
Pinging 192.168.22.2 with 32 bytes of data:

Reply from 192.168.22.2: bytes=32 time<1ms TTL=128
Reply from 192.168.22.2: bytes=32 time<1ms TTL=128
Reply from 192.168.22.2: bytes=32 time<1ms TTL=128
Reply from 192.168.22.2: bytes=32 time<1ms TTL=128

Ping statistics for 192.168.22.2:

Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)
```

**Result:** PC1 successfully communicated with PC2 through the switches and their EtherChannel connection.

---

# Lab 5 – Save Configurations

After completing the tests, we saved the configurations on both switches.

On SW1:

```cisco
copy running-config startup-config
```

On SW2:

```cisco
copy running-config startup-config
```

We also saved the Packet Tracer project using:

```text
Ctrl + S
```

Project filename:

```text
Day-23-EtherChannel-Advanced-Configuration.pkt
```

---

# EtherChannel Mode Comparison

| Protocol | Mode | Description |
|---|---|---|
| PAgP | Desirable | Actively initiates negotiation |
| PAgP | Auto | Passively waits for negotiation |
| LACP | Active | Actively initiates negotiation |
| LACP | Passive | Passively waits for negotiation |

### Successful and Unsuccessful Negotiation Combinations

| Protocol | Combination | Expected Result |
|---|---|---|
| PAgP | Desirable + Desirable | Successful |
| PAgP | Desirable + Auto | Successful |
| PAgP | Auto + Auto | Unsuccessful |
| LACP | Active + Active | Successful |
| LACP | Active + Passive | Successful |
| LACP | Passive + Passive | Unsuccessful |

Note: Passive + Passive was unexpectedly successful in our Packet Tracer simulation. The table reflects normal protocol behavior, not that particular simulator result.

---

# Final Verification Results

| Test | Result |
|---|---|
| PAgP Desirable + Auto | Successful |
| PAgP Auto + Auto | Did not establish |
| LACP Active + Passive | Successful |
| LACP Passive + Passive | Packet Tracer behavior differed from expected |
| EtherChannel member bundling | Successful |
| STP recognizes Po1 | Successful |
| PC1 to PC2 ping | Successful |
| Packet loss | 0% |
| SW1 configuration saved | Successful |
| SW2 configuration saved | Successful |
| Packet Tracer project saved | Successful |

## Key Takeaways

1. EtherChannel combines multiple physical links into one logical connection.
2. PAgP is Cisco proprietary, while LACP is an open-standard negotiation protocol.
3. PAgP Auto + Auto does not establish a new EtherChannel.
4. LACP Active + Passive successfully establishes an EtherChannel.
5. LACP Passive + Passive should not establish a new channel under normal negotiation behavior.
6. Physical interface settings, including speed and duplex, must be compatible.
7. Spanning Tree recognizes a properly configured EtherChannel as one logical interface.
8. EtherChannel can maintain connectivity when one bundled physical member fails, provided another member remains operational.

## Skills Practiced

- Cisco IOS interface configuration
- EtherChannel configuration
- PAgP negotiation
- LACP negotiation
- Port-channel verification
- STP verification
- Physical interface troubleshooting
- End-to-end connectivity testing
- Configuration backup

## Project File

`Day-23-EtherChannel-Advanced-Configuration.pkt`

**Status:** Lab completed and Packet Tracer project saved.
