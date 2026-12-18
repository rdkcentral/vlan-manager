# HAL Abstraction

`source/TR-181/middle_layer_src/vlan_eth_hal.c` is a JSON HAL client. It is compiled only with `VLAN_MANAGER_HAL_ENABLED`. Without it, the same operations run through `ip link` (see [vlan-termination.md](vlan-termination.md) and [eth-link.md](eth-link.md)).

Contract: `hal_schema/ethlinkvlanterm_hal_schema.json` (module `ethvlanhal`).

```mermaid
graph LR
    VAPI["vlan_apis.c"] --> HAL["vlan_eth_hal.c"]
    EAPI["ethernet_apis.c"] --> HAL
    CFG["/etc/rdk/conf/vlan_manager_conf.json"] --> HAL
    HAL <-->|"JSON RPC, TCP"| SRV["JSON HAL server"]
```

---

## Initialisation

`vlan_eth_hal_init()` (called from `Vlan_Init`):

1. `json_hal_client_init("/etc/rdk/conf/vlan_manager_conf.json")`.
2. `json_hal_client_run()`.
3. Waits up to 10 s (1 s steps) for `json_hal_is_client_connected()`. Failure returns an error.

---

## Requests

All requests use the `setParameters` action and then read the result with `json_hal_get_result_status`. A failed result is logged, but the function still returns `RETURN_OK`; only a transport failure returns an error.

| Function                       | Used for                          | Parameters sent                                                                                                                  |
| ------------------------------ | --------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| `vlan_eth_hal_createInterface` | Tagged and untagged interface     | `Device.Ethernet.VLANTermination.<n>.{Alias, Name, VLANID, TPID}` and, per marking, `Device.Ethernet.Link.<n>.X_RDK_Marking.<m>.{SKBPort, EthernetPriorityMark}` |
| `vlan_eth_hal_setMarkings`     | Link refresh                      | Same parameters as create                                                                                                        |
| `vlan_eth_hal_deleteInterface` | Tagged and untagged interface     | `Device.Ethernet.Link.<n>.Enable=false`, `Device.Ethernet.Link.<n>.Name=<ifname>`                                               |

Mapping from `vlan_configuration_t`: `Alias` ← `L2Interface` (base interface), `Name` ← `L3Interface` (interface name). `<n>` is `IfaceInstanceNumber` for create and refresh. That field is never assigned in the current code, so it is `0`. Delete uses the instance number passed by the caller.

`deleteObject` and `getParameters` are defined in the schema; the client does not send them.

---

## Configuration

`vlan_manager_conf.json`:

| Setting           | Value                                              |
| ----------------- | -------------------------------------------------- |
| `hal_schema_path` | `/etc/rdk/schemas/ethlinkvlanterm_hal_schema.json` |
| `server_port`     | `4096`                                             |

See the [configuration guide](../configuration-guide.md). `hal_schema/example_setParameters.json` uses the module name `vlanhal`; the schema and other examples use `ethvlanhal`. Use the schema value.
