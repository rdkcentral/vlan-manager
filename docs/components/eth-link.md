# Ethernet Link

Manages `Device.X_RDK_Ethernet.Link.{i}.`: one instance is a link on a base interface plus its `X_RDK_Marking` table. `PriorityTagging` decides whether the link creates an untagged interface.

Code: `ethernet_apis.c` (logic, WAN Manager access), `ethernet_dml.c` (handlers), `ethernet_internal.c` (PSM load), `ethernet_apis.h`.

A Link is normally driven by a `VLANTermination` (see [vlan-termination.md](vlan-termination.md)), but it can also be set directly.

---

## How it works

```mermaid
flowchart TD
    EN["EthLink_Enable"] --> M["EthLink_AddMarking<br/>(read WAN Manager Marking table)"]
    M --> PT{"PriorityTagging == false?"}
    PT -- no --> DONE["return (markings only)"]
    PT -- yes --> S["read interface status"]
    S --> H{"HAL mode and interface exists?"}
    H -- yes --> DEL["vlan_eth_hal_deleteInterface"]
    H -- no --> CR
    DEL --> CR["EthLink_CreateUnTaggedInterface"]
    CR --> POLL["poll IFF_RUNNING, 10 x 2 s"]
    POLL -->|"up"| UP["VlanStatus=Up to WAN Manager"]
    UP --> ST["Status=Up"]
    POLL --> ST
```

---

## Functions

### `EthLink_Enable()`

1. `EthLink_AddMarking`. On failure it logs and continues without markings (the source has a TODO for a retry).
2. If `PriorityTagging` is `false`:
   1. Read the interface status. In HAL mode, delete the interface if it exists.
   2. `EthLink_CreateUnTaggedInterface`. On failure `Status=Error` and return.
   3. Poll up to 10 times, 2 s apart. On `IFF_RUNNING`, send `VlanStatus=Up`.
   4. `Status=Up`.
3. If `PriorityTagging` is `true`, nothing else is done and `Status` is not changed.

### `EthLink_Disable()`

1. `EthLink_DeleteMarking` frees the marking table. Failure returns an error.
2. If `PriorityTagging` is `false`: delete the untagged interface (HAL: `vlan_eth_hal_deleteInterface`; non-HAL and not `COMCAST_VLAN_HAL_ENABLED`: `ip link set <Name> down` and `ip link delete <Name>`), set `Status=Down`, send `VlanStatus=Down`.

### `EthLink_CreateUnTaggedInterface()`

Builds a `vlan_configuration_t` (VLAN ID `DEFAULT_VLAN_ID` = -1, TPID 0, markings from `EthLink_GetMarking`) and then:

- **HAL** (`VLAN_MANAGER_HAL_ENABLED`): `vlan_eth_hal_createInterface`.
- **`ip link`** (default): delete an existing interface of that name; compute the MAC (`EthLink_GetMacAddr`); `ip link add link <BaseInterface> name <Name> [address <MAC>] type macvlan mode private` (no `address` if the MAC cannot be read); `allmulticast on`, `multicast on`, `mtu 1500`, `up`.
- **`COMCAST_VLAN_HAL_ENABLED`** (without the HAL macro): calls `EthLink_CreateBridgeInterface`, a platform-specific bridge setup that is not covered here.

### `EthLink_RefreshHandleThread()` / `EthLink_TriggerVlanRefresh()`

Started by `X_RDK_Refresh=true` on an enabled Link.

1. `EthLink_AddMarking` (reload markings from WAN Manager).
2. `EthLink_GetVlanIdAndTPId`: finds the `VLANTermination` whose `X_RDK_BaseInterface` matches the Link's `BaseInterface` in the first 3 characters, and reads its `VLANID` and `TPID`.
3. `EthLink_GetMarking`, then apply: HAL `vlan_eth_hal_setMarkings`; otherwise `ip link set <Name>.<VLANId> type vlan egress-qos-map <SKBMark>:<EthernetPriorityMark>` per marking.
4. Poll up to 10 × 2 s, send `VlanStatus=Up` when running.
5. If the Link alias starts with `veip`, run `/etc/gpon_vlan_init.sh`.

### Marking table

`EthLink_AddMarking` finds the WAN Manager interface whose PSM `dmsb.wanmanager.if.<i>.Name` equals the Link alias, then reads the `Alias`, `SKBPort`, `SKBMark` and `EthernetPriorityMark` of each entry of its `Marking` table over the bus. The result is stored in `pstDataModelMarking` and appears as `X_RDK_Marking.{i}`. `EthLink_DeleteMarking` frees it.

### WAN Manager notification

`EthLink_SendVirtualIfaceVlanStatus(path, status)` sets `<path>.VlanStatus` (`Up` or `Down`) on the WAN Manager component. The return value of the bus call is not checked.

### MAC address

`EthLink_GetMacAddr`: base MAC from PAM (`Device.DeviceInfo.X_CISCO_COM_BaseMacAddress`) + `MACAddrOffSet`. It backs the `MACAddress` parameter and the macvlan MAC.
