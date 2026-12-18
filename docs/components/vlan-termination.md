# VLAN Termination

Manages `Device.X_RDK_Ethernet.VLANTermination.{i}.`: one instance is one tagged VLAN interface.

Code: `vlan_apis.c` (logic), `vlan_dml.c` (handlers), `vlan_internal.c` (PSM load), `vlan_apis.h`.

For the end-to-end sequence see [architecture/component-diagram.md](../architecture/component-diagram.md#4-execution-flows).

---

## How it works

`Enable` set → `Vlan_SetParamBoolValue` starts a thread (`Vlan_Enable` or `Vlan_Disable`) and returns. All work happens in that thread under `vlan_access_mutex` (recursive).

The tagged interface is not created before the matching `Link` is prepared. The thread finds the Link from `LowerLayers` (`Device.X_RDK_Ethernet.Link.<n>`) and sets its parameters through `EthLink_SetParamBoolValue` and `EthLink_Commit`.

```mermaid
flowchart TD
    A["Vlan_Enable"] --> B{"VLANId > 0?"}
    B -- yes --> C["Link: PriorityTagging=true, Enable=true<br/>(loads markings, no interface)"]
    C --> D["read interface status"]
    D --> E{"HAL mode and interface exists?"}
    E -- yes --> F["vlan_eth_hal_deleteInterface"]
    E -- no --> G
    F --> G["Vlan_CreateTaggedInterface"]
    G --> H["poll IFF_RUNNING, 10 x 2 s"]
    H -->|"up"| I["VlanStatus=Up to WAN Manager"]
    H --> J["LastChange=uptime"]
    I --> J
    J --> K["Status=Up"]
    B -- no --> L["Link: PriorityTagging=false, Enable=true<br/>(EthLink_Enable creates untagged interface)"]
    L --> K
```

---

## Functions

### `Vlan_Enable()`

1. Lock `vlan_access_mutex`.
2. `VLANId > 0`:
   1. `Vlan_SetEthLink(TRUE, TRUE)`: Link `PriorityTagging=true`, `Enable=true`, commit.
   2. Read the interface status. In HAL mode, call `vlan_eth_hal_deleteInterface` unless the status is `NotPresent`/`Error`. A failed `ioctl` is reported as `Down`, so for a missing interface the delete is still sent.
   3. `Vlan_CreateTaggedInterface`:
      - HAL: `EthLink_GetMarking(Alias)` to collect the markings, then `vlan_eth_hal_createInterface` (VLAN ID, TPID, markings).
      - `ip link`: `ip link add link <Alias> name <Name> type vlan id <VLANId>`, `ip link set <Name> up`, then `Vlan_SetMacAddr` (`platform_hal_GetBaseMacAddress` + Link `MACAddrOffSet`, `ip link set dev <Name> address <MAC>`).
   4. Poll up to 10 times, 2 s apart. On `IFF_RUNNING`, send `VlanStatus=Up`.
   5. Store `LastChange` from the system uptime.
3. `VLANId <= 0`: `Vlan_SetEthLink(TRUE, FALSE)` and nothing else.
4. Set `Status=Up`, unlock.

A creation failure sets `Status=Error` but the function still ends with `Status=Up` and does not stop the polling loop. `Status` read through the data model always comes from the kernel (`Vlan_GetStatus`), so the stored value is only a cache.

### `Vlan_Disable()`

1. Lock the mutex.
2. `Vlan_SetEthLink(FALSE, FALSE)`: Link `Enable=false` (frees the marking table), then `PriorityTagging=false`.
3. If `VLANId > 0`: delete the tagged interface (HAL: `vlan_eth_hal_deleteInterface` if the interface is present; otherwise `ip link delete <Name>`). With `FEATURE_MAPT`, if `<Name>` equals sysevent `wan_ifname`, `ivi.ko` is unloaded first.
4. `Status=Down`, send `VlanStatus=Down`, unlock.

### `Vlan_GetStatus()` / interface status

`ioctl(SIOCGIFFLAGS)` on a datagram socket. `IFF_RUNNING` → `Up`, otherwise `Down`. An ioctl failure sets `Error` for the caller's status, but the function then still evaluates the flag (which is `FALSE`) and returns `Down`.

### `Vlan_Init()`

Calls `vlan_eth_hal_init()` when `VLAN_MANAGER_HAL_ENABLED` is defined.

---

## Persistent configuration

Instances are loaded from `dmsb.vlanmanager.*` by `VlanTerminationInitialize()` (see the [configuration guide](../configuration-guide.md)). Changes made through the data model are not written back to PSM by this component's code.
