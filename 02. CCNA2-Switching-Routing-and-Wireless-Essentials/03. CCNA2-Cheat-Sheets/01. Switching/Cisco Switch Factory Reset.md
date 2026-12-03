<h1 align="center"> Cisco Switch Factory Reset </h1>



---


We want to completely erase the existing configuration and return our switch to its default settings, ready for a new configuration.


> **Note**: Before starting: Back up any important configuration, disconnect all Ethernet cables, and keep the console cable connected.


> [!WARNING]
> This process permanently removes the existing switch configuration and VLAN database. Back up any important configuration before proceeding.



---


### 1. Enter privileged mode

```cisco
Switch> enable
```

### 2. Erase the Old Configuration

```cisco
Switch# erase startup-config
```

When prompted:

```plaintext
Continue? [confirm]
```

Press **Enter** to confirm.

### 3. Delete the Old VLAN Database

```cisco
Switch# delete flash:vlan.dat
```

When prompted:

```plaintext
Delete filename [vlan.dat]?
```

Press **Enter**.

```plaintext
Delete flash:vlan.dat? [confirm]
```

Press **Enter** again to confirm.

> [!NOTE]
> If `vlan.dat` does not exist, continue to the next step.

### 4. Restart the Switch

```cisco
Switch# reload
```

When prompted:

```plaintext
System configuration has been modified. Save? [yes/no]:
```

Type `no` and press **Enter**.

```plaintext
Proceed with reload? [confirm]
```

Press **Enter** to restart the switch.

### 5. Allow IOS to Load

The switch will begin loading the Cisco IOS image.

```plaintext
Loading "flash:/c2960-lanbasek9-mz.122-55.SE9.bin"...
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
```

> [!IMPORTANT]
> Do not disconnect the power or interrupt the switch during the boot process.

### 6. Skip the Initial Configuration

When prompted:

```plaintext
Would you like to enter the initial configuration dialog? [yes/no]:
```

Type `no` and press **Enter**.

If prompted:

```plaintext
Would you like to terminate autoinstall? [yes]:
```

Type `yes` and press **Enter**.

```plaintext
Press RETURN to get started!
```

Press **Enter**.

We should now see the default switch prompt:

```plaintext
Switch>
```

### 7. Verify the Factory Default Configuration

Execute the following commands to verify that the old configuration has been removed.

```cisco
Switch> enable
Switch# terminal length 0
Switch# show vlan brief
Switch# show running-config
Switch# show interfaces status
Switch# show startup-config
Switch# show interfaces trunk
```


---

### Command Explanation

| Command | Description |
|---|---|
| `enable` | Enter privileged EXEC mode. |
| `terminal length 0` | Display all output without pausing. |
| `show vlan brief` | Display VLANs and assigned access ports. |
| `show running-config` | Display the current running configuration. |
| `show interfaces status` | Verify interface connection status. |
| `show startup-config` | Verify whether a saved configuration exists. |
| `show interfaces trunk` | Display active trunk interfaces. |

### Expected Results

| Parameter | Expected Result |
|---|---|
| Hostname | Switch |
| Custom VLANs | Removed |
| Default VLANs | Available |
| Custom trunk configuration | Removed |
| Custom STP priorities | Removed |
| Bridge priority | 32768 by default |
| Startup configuration | Not present |
| Interface descriptions | Removed |


---

### 8. Fix the IOS Boot Path (Optional)

If the Cisco Catalyst 2960G displays a `no such device` boot warning, verify that the IOS image exists in flash memory.

```cisco
Switch# dir flash:
Switch# show boot
```

If the correct IOS image exists, configure the boot path.

```cisco
Switch# configure terminal
Switch(config)# no boot system
Switch(config)# boot system flash:/c2960-lanbasek9-mz.122-55.SE9.bin
Switch(config)# end
Switch# write memory
Switch# show boot
```

### Command Explanation

| Command | Description |
|---|---|
| `dir flash:` | Display files stored in flash memory. |
| `no boot system` | Remove the existing boot system configuration. |
| `boot system flash:/c2960-lanbasek9-mz.122-55.SE9.bin` | Configure the correct Cisco IOS boot image. |
| `write memory` | Save the updated configuration. |
| `show boot` | Verify the configured boot path. |

> [!CAUTION]
> Verify the IOS filename on each switch before configuring the boot path. Never delete the Cisco IOS `.bin` image.

### 9. Reset Workflow

```mermaid
flowchart TD
    A["Enter Privileged Mode"] --> B["Erase Startup Configuration"]
    B --> C["Delete VLAN Database"]
    C --> D["Reload Switch"]
    D --> E["Load Cisco IOS"]
    E --> F["Skip Initial Configuration"]
    F --> G["Verify Default Configuration"]
    G --> H{"Boot Path Correct?"}
    H -->|Yes| J["Ready for New Configuration"]
    H -->|No| I["Correct IOS Boot Path"]
    I --> J

    classDef normal fill:#1e293b,stroke:#64748b,color:#f8fafc
    classDef reset fill:#450a0a,stroke:#ef4444,color:#fecaca
    classDef decision fill:#422006,stroke:#eab308,color:#fef08a
    classDef success fill:#052e16,stroke:#22c55e,color:#bbf7d0

    class A,D,E,F,G,I normal
    class B,C reset
    class H decision
    class J success
```



------------

