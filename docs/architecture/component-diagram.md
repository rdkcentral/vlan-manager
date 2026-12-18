# VLAN Manager Architecture

## 1. Overview

VLAN Manager is an RDK-B component that owns two TR-181 subtrees:

- `Device.X_RDK_Ethernet.VLANTermination.{i}.` – tagged VLAN interfaces.
- `Device.X_RDK_Ethernet.Link.{i}.` – untagged links and per-link egress priority markings.

It creates and deletes the Linux interfaces (through `ip link` or a JSON HAL server) and tells WAN Manager when a VLAN interface goes `Up` or `Down`.

VLAN Manager has no state machine and no network monitor. Interface status is read on demand from the kernel (`ioctl(SIOCGIFFLAGS)`, `IFF_RUNNING`), and WAN Manager is notified by a bus write.

```mermaid
graph LR
    WAN["WAN Manager"] -->|"sets Enable, X_RDK_Refresh"| VLAN["VLAN Manager"]
    VLAN -->|"VlanStatus Up/Down"| WAN
    VLAN -->|"reads Marking table"| WAN
    VLAN -->|"ip link or JSON HAL"| NET["Linux interfaces"]
```

---

## 2. Layers

```mermaid
graph TB
    BUS["CCSP message bus"]

    subgraph SSP["SSP (source/RdkVlanManager)"]
        MAIN["ssp_main.c<br/>process, bus engage"]
        ACT["ssp_action.c<br/>register component and data model"]
    end

    subgraph DML["Data model (source/TR-181/middle_layer_src)"]
        PLUG["plugin_main.c / plugin_main_apis.c<br/>VlanManager_Init, BackEndManager"]
        VDML["vlan_dml.c"]
        EDML["ethernet_dml.c"]
        VINT["vlan_internal.c<br/>PSM load"]
        EINT["ethernet_internal.c<br/>PSM load"]
    end

    subgraph API["Backend APIs"]
        VAPI["vlan_apis.c<br/>Vlan_Enable / Vlan_Disable"]
        EAPI["ethernet_apis.c<br/>EthLink_Enable / Disable / Refresh<br/>WAN Manager access"]
    end

    subgraph PLAT["Platform"]
        HALC["vlan_eth_hal.c<br/>JSON HAL client"]
        IP["ip link"]
    end

    BUS <--> MAIN
    MAIN --> ACT
    ACT --> PLUG
    PLUG --> VINT
    PLUG --> EINT
    BUS <--> VDML
    BUS <--> EDML
    VDML --> VAPI
    EDML --> EAPI
    VAPI -->|"sets Link.PriorityTagging / Enable"| EDML
    VAPI --> HALC
    VAPI --> IP
    EAPI --> HALC
    EAPI --> IP
```

| Layer        | Responsibility                                                                                          |
| ------------ | ------------------------------------------------------------------------------------------------------- |
| SSP          | Daemon lifecycle, bus connection, component registration. See [ssp.md](../components/ssp.md).           |
| Data model   | TR-181 get/set handlers and PSM load. See [data-model-layer.md](../components/data-model-layer.md).    |
| Backend APIs | Interface create/delete, status polling, marking, WAN Manager notification. See [vlan-termination.md](../components/vlan-termination.md) and [eth-link.md](../components/eth-link.md). |
| Platform     | JSON HAL client or `ip link`. See [hal-abstraction.md](../components/hal-abstraction.md).               |

Key dependency: `Vlan_Enable` and `Vlan_Disable` drive the `Link` instance named in `LowerLayers` (`Device.X_RDK_Ethernet.Link.<n>`) by calling the `Link` set handlers directly. A `VLANTermination` therefore needs a valid `LowerLayers` to work.

---

## 3. Threads

| Context                               | Created by                                                                   | Notes                                                                                   |
| ------------------------------------- | ---------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| SSP main thread                       | process start                                                                | Engages the bus, then sleeps in a 30 s loop (reads stdin with `-c`).                    |
| `Vlan_Enable` / `Vlan_Disable` thread | `Vlan_SetParamBoolValue` (`pthread_create`, the thread detaches itself)      | One per `Enable` change. Serialised by the recursive mutex `vlan_access_mutex`.         |
| `EthLink_RefreshHandleThread`         | `EthLink_SetParamBoolValue`, `X_RDK_Refresh=true` on an enabled Link         | Detached. Not covered by `vlan_access_mutex`.                                           |
| `Link.Enable` handling                | Link set handler                                                             | Runs inline in the calling thread. When called from `Vlan_Enable`, that is the `Vlan_Enable` thread. |

The mutex is created by `VLAN_InitMutex()` in `main()` and destroyed by `VLAN_DelMutex()`.

---

## 4. Execution flows

### 4.1 Tagged VLAN enable (`VLANTermination.Enable = true`, `VLANID > 0`)

```mermaid
sequenceDiagram
    participant C as Bus client
    participant D as vlan_dml.c
    participant T as Vlan_Enable thread
    participant L as Link handler / EthLink_Enable
    participant W as WAN Manager
    participant P as HAL or ip link

    C->>D: Set Enable=true
    D->>T: pthread_create(Vlan_Enable)
    D-->>C: TRUE (returns immediately)
    T->>T: lock vlan_access_mutex
    T->>L: Link.PriorityTagging=true, Link.Enable=true (Link from LowerLayers)
    L->>W: get Marking table
    W-->>L: marking entries
    Note over L: PriorityTagging=true, so no untagged interface is created
    T->>P: HAL: delete (unless NotPresent/Error), then create tagged interface<br/>ip link: add type vlan, set up, set MAC
    loop up to 10 times, 2 s apart
        T->>T: read IFF_RUNNING
    end
    T->>W: set VlanStatus=Up
    T->>T: LastChange=uptime, Status=Up, unlock
```

If `VLANID` is `0` or less, `Vlan_Enable` only calls the Link handlers with `PriorityTagging=false`. `EthLink_Enable` then creates the untagged interface (see [eth-link.md](../components/eth-link.md)).

### 4.2 Tagged VLAN disable

1. `Vlan_Disable` thread locks the mutex.
2. Sets `Link.Enable=false`, then `Link.PriorityTagging=false`. `EthLink_Disable` frees the marking table.
3. Deletes the tagged interface (HAL delete, or `ip link delete`).
4. Sets `Status=Down` and writes `VlanStatus=Down` to WAN Manager.

### 4.3 Link refresh (`Link.X_RDK_Refresh = true`)

```mermaid
sequenceDiagram
    participant C as Bus client
    participant E as ethernet_dml.c
    participant R as Refresh thread
    participant W as WAN Manager
    participant P as HAL or ip link

    C->>E: Set X_RDK_Refresh=true (Link enabled)
    E->>R: pthread_create(EthLink_RefreshHandleThread)
    R->>W: get Marking table, rebuild Link.X_RDK_Marking
    R->>R: look up VLANID and TPID of the matching VLANTermination
    R->>P: HAL: setParameters (markings)<br/>ip link: set type vlan egress-qos-map
    loop up to 10 times, 2 s apart
        R->>R: read IFF_RUNNING
    end
    R->>W: set VlanStatus=Up
```

---

## 5. Interaction with other components

How a WAN agent talks to WAN Manager is described in the WAN Manager documentation. Only the VLAN Manager side is listed here.

| Peer            | Direction       | What                                                                                                   | Code                                                    |
| --------------- | --------------- | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------- |
| WAN Manager     | WAN → VLAN Mgr  | Sets `Enable` on `VLANTermination` / `Link`, and `X_RDK_Refresh`                                       | `vlan_dml.c`, `ethernet_dml.c`                          |
| WAN Manager     | VLAN Mgr → WAN  | Sets `<Path>.VlanStatus` to `Up` / `Down`. `<Path>` is the `path` PSM key of the instance              | `EthLink_SendVirtualIfaceVlanStatus`                    |
| WAN Manager     | VLAN Mgr ← WAN  | Reads the `Marking` table of the matching WAN interface. The index is found by comparing the Link alias with PSM `dmsb.wanmanager.if.<i>.Name` | `EthLink_AddMarking`, `EthLink_GetActiveWanInterfaces` |
| PSM             | read            | Saved instances at startup (see [configuration-guide.md](../configuration-guide.md))                   | `vlan_internal.c`, `ethernet_internal.c`                |
| PAM             | read            | `Device.DeviceInfo.X_CISCO_COM_BaseMacAddress`, used for the untagged link MAC                         | `EthLink_GetMacAddr`                                    |
| `platform_hal`  | call            | `platform_hal_GetBaseMacAddress`, used for the tagged interface MAC (non-HAL mode)                     | `Vlan_SetMacAddr`                                       |
| JSON HAL server | request / reply | `setParameters` over TCP. See [hal-abstraction.md](../components/hal-abstraction.md)                   | `vlan_eth_hal.c`                                        |
| sysevent        | open / read     | `EthLink_Init` opens a sysevent connection; `FEATURE_MAPT` reads `wan_ifname`                          | `ethernet_apis.c`, `vlan_apis.c`                        |
| systemd         | notify          | `sd_notify READY=1` when built with `ENABLE_SD_NOTIFY`                                                 | `ssp_main.c`                                            |

WAN Manager is addressed as `eRT.com.cisco.spvtg.ccsp.wanmanager` at `/com/cisco/spvtg/ccsp/wanmanager`. The marking table path depends on `WAN_MANAGER_UNIFICATION_ENABLED`:

| Build                             | Marking table                                        |
| --------------------------------- | ---------------------------------------------------- |
| `WAN_MANAGER_UNIFICATION_ENABLED` | `Device.X_RDK_WanManager.Interface.<i>.Marking.`     |
| not defined                       | `Device.X_RDK_WanManager.CPEInterface.<i>.Marking.`  |

---

## 6. Build variants

Only feature flags that change behaviour are listed.

| Flag                                   | Effect                                                                                                                  |
| -------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| `VLAN_MANAGER_HAL_ENABLED`             | Interface and marking operations go through the JSON HAL client. Not set by `configure.ac`; the platform build sets it. Without it, `ip link` is used. |
| `ENABLE_SD_NOTIFY` (`--enable-notify`) | Sends `sd_notify READY=1` after startup.                                                                                |
| `WAN_MANAGER_UNIFICATION_ENABLED`      | Selects the WAN Manager marking table path (section 5).                                                                 |
| `FEATURE_MAPT`                         | When disabling a tagged interface that is the WAN interface, unloads `ivi.ko` first.                                    |
