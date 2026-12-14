# Topología del laboratorio

El [diagrama detallado](lab-architecture.png) muestra los flujos de emulación controlada y telemetría. El [archivo editable de Draw.io](lab-architecture.drawio) conserva la arquitectura original del laboratorio. Los puertos de LDAP y Kerberos identifican servicios de referencia.

```mermaid
flowchart LR
    subgraph Lab["VirtualBox NAT Network · 10.10.10.0/24"]
        WS["Windows 10 Pro<br/>Workstation · 10.10.10.20"]
        DC["Windows Server 2022 Core<br/>DC01 · 10.10.10.10"]
        SOC["Ubuntu Server<br/>Splunk Enterprise · 10.10.10.30"]
        WS -->|"DNS · LDAP · Kerberos"| DC
        WS -->|"Sysmon + Windows logs · UF · TCP 9997"| SOC
        DC -->|"Windows logs · UF · TCP 9997"| SOC
    end
```

| Activo | IP | Sistema y función documentados |
| --- | --- | --- |
| `DC01` | `10.10.10.10` | Windows Server 2022 Core, AD DS y DNS para `tecno.local`. Reenvía registros de Windows |
| `Workstation` | `10.10.10.20` | Windows 10 Pro unido al dominio. Ejecuta Sysmon y Universal Forwarder para registros de Windows |
| `Ubuntu-SOC` | `10.10.10.30` | Ubuntu Server. Aloja Splunk Enterprise, el receptor TCP `9997` y el índice `ad_lab` |

El diagrama original documenta las IP y los roles. Para la estación, la [salida de Universal Forwarder](../screenshots/20-telemetry-estacion-forwarder-activo.png) muestra Ubuntu-SOC como destino activo. En DC01, la [prueba TCP](../screenshots/18-telemetry-dc-receptor-tcp.png) alcanzó el puerto `9997`. Que el puerto responda y que un canal llegue al índice son comprobaciones distintas.

El [inventario de Splunk](../screenshots/19-telemetry-splunk-inventario.png) muestra Sysmon, Security, System y Application de la estación, además de Security, System, Directory Service y DNS Server de DC01 para la ventana capturada. Una [consulta independiente](../screenshots/23-telemetry-splunk-dc-security.png) corrobora eventos XML de Security de DC01. Las capturas históricas de LDAP y 4768 dan contexto al flujo hacia AD. La resolución DNS es parte del diseño y de las comprobaciones anotadas. Quedan pendientes la salida de una consulta DNS histórica, una captura a nivel de paquetes y la configuración efectiva final de ambos forwarders.

Las máquinas comparten una NAT Network de VirtualBox. La documentación de Oracle describe la posibilidad de salida hacia otras redes. La revisión se limitó a las evidencias exportadas y no midió esa salida. [Redes virtuales de Oracle VirtualBox](https://docs.oracle.com/en/virtualization/virtualbox/7.2/user/networkingdetails.html)
