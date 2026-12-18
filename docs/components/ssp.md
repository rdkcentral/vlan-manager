# SSP (Service Process)

`source/RdkVlanManager/`. Standard service-process (SSP) shell: process lifecycle, bus connection, component registration. It contains no VLAN logic.

```mermaid
graph LR
    MAIN["ssp_main.c<br/>main, daemonize, cmd_dispatch"] --> MBI["ssp_messagebus_interface.c<br/>ssp_Mbi_MessageBusEngage"]
    MAIN --> ACT["ssp_action.c<br/>ssp_create, ssp_engage, ssp_cancel"]
    ACT -->|"InitLibrary = VlanManager_Init"| DML["Data model layer"]
```

---

## Startup sequence (`main()`)

1. Parse `-subsys <prefix>` and `-c` (foreground / console mode).
2. `rdk_logger_init("/etc/debug.ini")`.
3. `daemonize()` (fork, `setsid`; stdio to `/dev/null` unless `_DEBUG`), skipped with `-c`.
4. Write the PID to `/var/tmp/vlanmanager.pid`.
5. `VLAN_InitMutex()`.
6. `cmd_dispatch('e')`: bus engage, `ssp_create()`, `ssp_engage()`.
7. `Cdm_Init()`.
8. `sd_notify READY=1` when built with `ENABLE_SD_NOTIFY`.
9. `touch /tmp/vlanmanager_initialized`.
10. Daemon mode: loop with `sleep(30)`. Console mode: read commands from stdin until `q`.
11. On exit: `VLAN_DelMutex()`.

Console commands: `e` engage, `m` component memory table, `t` ANSC memory trace, `c` cancel (`ssp_cancel`), `q` quit.

---

## Component registration

- **`ssp_Mbi_MessageBusEngage()`**: `CCSP_Message_Bus_Init`, `CcspBaseIf_SetCallback`, registers the `currentSessionIDSignal` event.
- **`ssp_create()`**: allocates the component, creates the CCD interface and the library callback interface (`InitLibrary = VlanManager_Init`), then `DslhCreateCpeController()`.
- **`ssp_engage()`**: adds the interfaces, calls `RegisterCcspDataModel2` with the XML from `DMPackCreateDataModelXML`, health Yellow → Green.
- **`ssp_cancel()`**: unregisters the component and frees its objects.

Component identity (`ssp_internal.h`): `com.cisco.spvtg.ccsp.vlanmanager`, path `/com/cisco/spvtg/ccsp/vlanmanager`.

`DMPackCreateDataModelXML` is defined in `dm_pack_datamodel.c`, which is not in this repository. The object tree is described by `config/RdkVlanManager.xml`.
