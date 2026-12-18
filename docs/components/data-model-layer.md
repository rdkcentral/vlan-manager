# Data Model Layer

Location: `source/TR-181/middle_layer_src/`. Object layout: `config/RdkVlanManager.xml`.

The layer maps bus get/set requests to the backend APIs in [vlan-termination.md](vlan-termination.md) and [eth-link.md](eth-link.md).

```mermaid
graph LR
    BUS["CCSP bus"] --> VDML["vlan_dml.c"]
    BUS --> EDML["ethernet_dml.c"]
    VDML --> VAPI["vlan_apis.c"]
    EDML --> EAPI["ethernet_apis.c"]
    PSM["PSM"] --> VINT["vlan_internal.c"]
    PSM --> EINT["ethernet_internal.c"]
    VINT -->|"DML_VLAN[]"| VDML
    EINT -->|"DML_ETHERNET[]"| EDML
```

---

## Startup

1. `ssp_create()` sets `VlanManager_Init` as the library `InitLibrary` callback.
2. `VlanManager_Init` creates the backend manager (`BackEndManagerCreate` / `BackEndManagerInitialize` in `plugin_main_apis.c`).
3. The backend manager calls `VlanCreate()` and `EthernetCreate()`, which run `VlanInitialize` and `EthernetInitialize`.
4. `VlanInitialize`: `Vlan_Init()` (starts the HAL client when `VLAN_MANAGER_HAL_ENABLED`), then `VlanTerminationInitialize()` loads the table from PSM.
5. `EthernetInitialize`: `EthLink_Init()` (opens sysevent), then `EthLink_Initialize()` loads the table from PSM.

PSM keys are in the [configuration guide](../configuration-guide.md). With `_HUB4_PRODUCT_REQ_`, `VlanTerminationInitialize` filters the entries by router region using `dmsb.vlanmanager.cfg.*`.

---

## Object model

| Object                                              | Type           | Max | Purpose                               |
| --------------------------------------------------- | -------------- | --- | ------------------------------------- |
| `Device.X_RDK_Ethernet.VLANTermination.{i}.`        | `staticTable`  | 128 | Tagged VLAN interface                 |
| `Device.X_RDK_Ethernet.Link.{i}.`                   | `staticTable`  | 128 | Untagged link, priority tagging       |
| `Device.X_RDK_Ethernet.Link.{i}.X_RDK_Marking.{i}.` | `dynamicTable` | 128 | Egress priority markings of a link    |

Status values (both objects): `Up`(1), `Down`(2), `Unknown`(3), `Dormant`(4), `NotPresent`(5), `LowerLayerDown`(6), `Error`(7).

### `VLANTermination`

| Parameter             | Type         | RW | Notes                                                       |
| --------------------- | ------------ | -- | ----------------------------------------------------------- |
| `Enable`              | boolean      | RW | Starts `Vlan_Enable` / `Vlan_Disable` in a new thread       |
| `Status`              | string(enum) | R  | Read from the kernel (`Vlan_GetStatus`)                     |
| `Alias`               | string(64)   | RW | In non-HAL mode used as the base interface for `ip link add link <Alias>` |
| `Name`                | string(64)   | RW | Linux interface name                                        |
| `LastChange`          | unsignedInt  | R  | Seconds since the stored change time (uptime recorded at the last enable) |
| `LowerLayers`         | string(1024) | RW | `Device.X_RDK_Ethernet.Link.<n>` of the matching Link       |
| `VLANID`              | int          | RW | `> 0` tagged; `<= 0` handled as untagged by `Vlan_Enable`   |
| `TPID`                | unsignedInt  | RW | Tag protocol identifier                                     |
| `X_RDK_BaseInterface` | string(64)   | RW | Base interface                                              |

### `Link`

| Parameter             | Type         | RW | Notes                                                                   |
| --------------------- | ------------ | -- | ----------------------------------------------------------------------- |
| `Enable`              | boolean      | RW | Calls `EthLink_Enable` / `EthLink_Disable` inline                       |
| `Status`              | string(enum) | R  | Read from the kernel (`EthLink_GetStatus`)                              |
| `Alias`, `Name`       | string(64)   | RW | Alias is also used to find the WAN Manager interface (marking table)    |
| `LowerLayers`         | string(1024) | RW |                                                                         |
| `X_RDK_BaseInterface` | string(64)   | RW | Parent interface of the untagged macvlan                                |
| `MACAddress`          | string(17)   | R  | Computed: PAM base MAC + `MACAddrOffSet`                                |
| `MACAddrOffSet`       | int          | RW | Offset added to the base MAC                                            |
| `PriorityTagging`     | boolean      | RW | `false`: `EthLink_Enable` creates the untagged interface. `true`: the Link only loads markings |
| `X_RDK_Refresh`       | boolean      | RW | `true` on an enabled Link starts the refresh thread                     |

### `X_RDK_Marking`

| Parameter              | Type        | RW | Notes                                   |
| ---------------------- | ----------- | -- | --------------------------------------- |
| `SKBPort`              | unsignedInt | R  | From WAN Manager                        |
| `EthernetPriorityMark` | int         | RW | From WAN Manager                        |

`SKBMark` and `Alias` of a marking are stored in the backend structure but are not exposed in the data model.

---

## In-memory data models

Defined in `source/TR-181/include/vlan_apis.h` and `ethernet_apis.h`.

```c
typedef struct _DML_VLAN {            // one VLANTermination instance
    ULONG              InstanceNumber;
    BOOLEAN            Enable;
    vlan_link_status_e Status;         // UP=1, DOWN, UNKNOWN, DORMANT, NOTPRESENT, LOWERLAYERDOWN, ERROR
    CHAR  Alias[64], Name[64];
    UINT               LastChange;
    CHAR  LowerLayers[1024], BaseInterface[64];
    INT                VLANId;
    UINT               TPId;
    CHAR               Path[1024];     // PSM "path": WAN Manager virtual interface to notify
} DML_VLAN;

typedef struct _DML_ETHERNET {        // one Link instance
    ULONG                  InstanceNumber;
    BOOLEAN                Enable;
    ethernet_link_status_e Status;
    CHAR  Alias[64], Name[64], BaseInterface[64];
    UINT                   LastChange;
    CHAR  LowerLayers[1024], Path[1024], MACAddress[18];
    LONG                   MACAddrOffSet;
    BOOLEAN                PriorityTagging;
    UINT                   NumberofMarkingEntries;
    PCOSA_DML_MARKING      pstDataModelMarking;   // X_RDK_Marking table
} DML_ETHERNET;

typedef struct _COSA_DML_MARKING {    // one X_RDK_Marking instance
    ULONG InstanceNumber;
    CHAR  Alias[32];
    UINT  SKBPort;
    INT   SKBMark;
    INT   EthernetPriorityMark;
} COSA_DML_MARKING;
```

The HAL/`ip link` layer uses `vlan_configuration_t` (`vlan_eth_hal.h`):

```c
typedef struct _vlan_configuration {
    unsigned int IfaceInstanceNumber;  // never assigned in the current code (0)
    char BaseInterface[64], L2Interface[64], L3Interface[64];
    int  VLANId;
    unsigned int TPId;
    unsigned int skbMarkingNumOfEntries;
    vlan_skb_config_t *skb_config;     // {alias, skbMark, skbPort, skbEthPriorityMark}[]
} vlan_configuration_t;
```

Defaults at load: `Enable=FALSE`, `Status=DOWN`, and for a Link also `PriorityTagging=FALSE`, no markings.

---

## Set-handler behaviour

| Handler                       | Behaviour                                                                                                         |
| ----------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| `Vlan_SetParamBoolValue`      | `Enable`: no-op if the value is unchanged; otherwise stores it and starts the enable/disable thread. Returns `FALSE` only if the thread cannot be created. |
| `EthLink_SetParamBoolValue`   | `Enable`: no-op if unchanged; otherwise stores it and calls enable/disable inline. `PriorityTagging`: stores the value. `X_RDK_Refresh`: starts the refresh thread if the Link is enabled. |
