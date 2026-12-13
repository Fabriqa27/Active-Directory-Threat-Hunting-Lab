# Topología del laboratorio

```mermaid
flowchart LR
    subgraph Lab["VirtualBox NAT Network 10.10.10.0/24"]
        WS["Workstation<br/>10.10.10.20"]
        DC["DC01<br/>10.10.10.10"]
        SOC["Ubuntu-SOC<br/>10.10.10.30"]
        WS -->|"LDAP / Kerberos"| DC
        WS -->|"Sysmon via Universal Forwarder · TCP 9997"| SOC
        DC -->|"Windows Security via Universal Forwarder · TCP 9997"| SOC
    end
```

| Activo | IP | Sistema y función documentados |
| --- | --- | --- |
| `DC01` | `10.10.10.10` | Windows Server 2022 Core, AD DS y DNS para `tecno.local`. Reenvía Windows Security |
| `Workstation` | `10.10.10.20` | Windows 10 Pro unido al dominio. Ejecuta Sysmon y Universal Forwarder |
| `Ubuntu-SOC` | `10.10.10.30` | Ubuntu Server. Aloja Splunk Enterprise, el receptor TCP `9997` y el índice `ad_lab` |

El diagrama original documenta las IP y los roles. La captura de SharpHound muestra actividad LDAP hacia el entorno AD. Los eventos Kerberos de DC01 incluyen la dirección de origen de Workstation. En Splunk se ven fuentes de Sysmon y Security, y el receptor `9997` aparece en la configuración documentada. Esto describe el trayecto de los eventos observados. Quedan sin verificar los flujos a nivel de paquetes y los parámetros efectivos del Universal Forwarder.

Las máquinas comparten una NAT Network de VirtualBox. La documentación de Oracle describe la posibilidad de salida hacia otras redes. La revisión se limitó a las evidencias exportadas y no midió esa salida. [Redes virtuales de Oracle VirtualBox](https://docs.oracle.com/en/virtualization/virtualbox/7.2/user/networkingdetails.html)
