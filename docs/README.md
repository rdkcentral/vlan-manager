# VLAN Manager

VLAN Manager (`vlan-manager`) is an RDK-B component responsible for managing WAN-side VLAN interfaces and Ethernet links. It handles the creation, deletion, and status reporting of these interfaces, working in coordination with WAN Manager.

It exposes two TR-181 data model subtrees:

- `Device.X_RDK_Ethernet.VLANTermination.{i}.`: manages tagged VLAN interfaces used for WAN connectivity.
- `Device.X_RDK_Ethernet.Link.{i}.`: manages untagged Ethernet links and associated egress priority markings (`X_RDK_Marking`).

Interfaces are created with `ip link`, or through a vendor JSON HAL server when built with `VLAN_MANAGER_HAL_ENABLED`.

---

## Where to start

1. [architecture/component-diagram.md](architecture/component-diagram.md) – layers, threads, flows, interaction with WAN Manager and other components, build variants.
2. Components:
   - [components/ssp.md](components/ssp.md) – process and bus registration
   - [components/data-model-layer.md](components/data-model-layer.md) – objects, parameters, data structures
   - [components/vlan-termination.md](components/vlan-termination.md) – tagged VLAN enable/disable
   - [components/eth-link.md](components/eth-link.md) – untagged link, markings, refresh
   - [components/hal-abstraction.md](components/hal-abstraction.md) – JSON HAL client
3. [configuration-guide.md](configuration-guide.md) – runtime config, PSM keys, integration steps.

---

## Source layout

```text
source/RdkVlanManager/                  SSP: process, bus registration
source/TR-181/include/                  vlan_apis.h, ethernet_apis.h
source/TR-181/middle_layer_src/         data model handlers, backend APIs, HAL client
config/                                 RdkVlanManager.xml, vlan_manager_conf.json
hal_schema/                             JSON HAL schema and example messages
docs/                                   this documentation
```

---

## Interfaces

| Interface / Mechanism | Purpose                                                   | How VLAN Manager uses it                                                                                                                                           |
| --------------------- | --------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Message Bus (CCSP)    | Communication with other RDK-B components                 | Registers as `com.cisco.spvtg.ccsp.vlanmanager` so WAN Manager can set `Enable` on its objects. Sets `VlanStatus` (`Up`/`Down`) on WAN Manager and reads its `Marking` table. |
| PSM                   | Persistent storage of configuration                       | Reads the saved VLAN termination and Link instances at startup.                                                                                                    |
| JSON HAL (TCP)        | Platform-specific interface and marking configuration     | In HAL builds, sends `setParameters` requests to the vendor HAL server to create or delete interfaces and apply markings. Port is `server_port` in the JSON config. |
| Linux (`ip link`)     | Direct interface configuration                            | In non-HAL builds, creates and deletes VLAN/macvlan interfaces and applies egress QoS maps with `ip link`.                                                         |
