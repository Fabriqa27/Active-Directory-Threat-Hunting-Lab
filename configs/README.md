# Implementación del laboratorio

[Español](README.md) · [English](README.en.md) · [Volver al proyecto](../README.md)

Esta guía reconstruye la instalación a partir de las notas, el diagrama y las capturas históricas. Cuando una etapa solo figura en las notas, lo indico junto a lo que sí quedó en pantalla. Los enlaces oficiales sirven como referencias de implementación. Las capturas conservan regiones continuas con máscaras opacas donde hizo falta.

1. [VirtualBox y máquinas virtuales](#1-virtualbox-y-máquinas-virtuales)
2. [Windows Server](#2-windows-server)
3. [Active Directory y DNS](#3-active-directory-y-dns)
4. [Windows 10 y unión al dominio](#4-windows-10-y-unión-al-dominio)
5. [Preparación y población con BadBlood](#5-preparación-y-población-con-badblood)
6. [Ubuntu Server](#6-ubuntu-server)
7. [Splunk Enterprise](#7-splunk-enterprise)
8. [Índice y recepción](#8-índice-y-recepción)
9. [Splunk Universal Forwarder](#9-splunk-universal-forwarder)
10. [Sysmon](#10-sysmon)
11. [Conectividad telemetría e ingesta](#11-conectividad-telemetría-e-ingesta)

## 1. VirtualBox y máquinas virtuales

Mantener las tres VM en el mismo segmento. El diagrama documenta una **NAT Network** `10.10.10.0/24` con DC01 en `10.10.10.10`, la estación en `10.10.10.20` y Ubuntu-SOC en `10.10.10.30`. La modalidad admite salida hacia otras redes. Esa salida no se midió.

Las capturas muestran máquinas en ejecución y una prueba TCP entre DC01 y el SIEM. Las notas usan `Pre-BadBlood` para un checkpoint previo. La ventana con ese rótulo ya muestra 223 OU y 101 equipos, así que el nombre no fija la fase de la sesión ni demuestra una restauración. Faltan la pantalla de Network Manager, el modo DHCP, las reglas NAT y la asignación inicial de CPU y RAM.

Durante la preparación de la telemetría, las notas registran una incidencia de salida por NAT tras reanudar el host. El flujo de trabajo pasó a descargar los instaladores en el host y transferirlos mediante una carpeta compartida. No se conservó una captura de la configuración de esa carpeta.

![DC01 en VirtualBox con el rótulo histórico Pre-BadBlood y recuentos visibles.](../screenshots/16-infra-virtualbox-dc-recuento.png)

*DC01 en VirtualBox con el rótulo histórico Pre-BadBlood y recuentos visibles.*

[Redes virtuales de Oracle](https://docs.oracle.com/en/virtualization/virtualbox/7.2/user/networkingdetails.html).

## 2. Windows Server

Preparar el controlador de dominio. La documentación identifica **Windows Server 2022 Core** en DC01. La consola histórica muestra el aviso de `SConfig` y sesiones de administración de AD y servicios. El diagrama asigna al servidor `10.10.10.10`.

La prueba TCP posterior muestra esa dirección como origen. Quedaron sin recuperar el asistente, la ISO, la edición exacta, la compilación y el registro de configuración inicial.

La [captura de preparación del MSI](../screenshots/22-telemetry-dc-descarga-forwarder.png) también muestra el aviso de `SConfig` en la consola del servidor.

[Consola del servidor y prueba TCP](../screenshots/18-telemetry-dc-receptor-tcp.png)

[Instalación de Windows Server](https://learn.microsoft.com/en-us/windows-server/get-started/install-windows-server) · [Opciones de Server Core](https://learn.microsoft.com/windows-server/get-started/install-options-server-core-desktop-experience).

## 3. Active Directory y DNS

Dar identidad y resolución al laboratorio. DC01 alojó AD DS y DNS para `tecno.local`. Las notas de preparación indican comprobar conectividad con el controlador y resolver el dominio antes de trabajar con AD.

Los cmdlets devolvieron objetos del directorio. El inventario de Splunk incluye Directory Service y DNS Server de DC01. Faltan el registro de promoción, los niveles funcionales, las zonas y reenviadores DNS y la salida original de una consulta SRV.

[Fuentes Directory Service y DNS Server en Splunk](../screenshots/19-telemetry-splunk-inventario.png)

[Instalación de AD DS](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/deploy/install-active-directory-domain-services--level-100-).

## 4. Windows 10 y unión al dominio

Preparar una estación miembro y fuente de telemetría. El diagrama identifica **Windows 10 Pro** en `10.10.10.20`. La documentación registra su unión a `tecno.local`. Las notas describen que se añadió un disco virtual de 20 GB para instaladores y telemetría al quedar poco espacio en el disco original.

La IP de la estación aparece como origen en la muestra 4768 de referencia y Splunk conserva telemetría Sysmon de la estación. Quedaron sin recuperar la pantalla de unión, la configuración del adaptador y el DNS efectivo del cliente.

[Telemetría de la estación en Splunk](../screenshots/14-telemetry-splunk-sysmon-394.png)

[Diagnóstico de unión al dominio](https://learn.microsoft.com/en-us/troubleshoot/windows-server/active-directory/active-directory-domain-join-troubleshooting-guidance).

## 5. Preparación y población con BadBlood

Crear un directorio sintético para el entorno de pruebas. Las notas describen checkpoints previos y comprobaciones de DNS, permisos y módulo de AD. Una captura registra descarga, extracción y presencia de `Invoke-BadBlood.ps1`. Otra muestra operaciones de esquema y avance en la creación de objetos.

PowerShell devolvió **2.492 usuarios, 547 grupos, 223 OU y 101 equipos** como totales del directorio. Los parámetros de la pantalla de ejecución describen el tamaño solicitado. Falta una línea base anterior, el log íntegro de cierre y evidencia para atribuir cada objeto a la herramienta.

![ZIP descargado y script presente tras la extracción.](../screenshots/13-infra-badblood-preparacion.png)

*ZIP descargado y script presente tras la extracción.*

![Consola de BadBlood con operaciones y avance de población.](../screenshots/15-infra-badblood-poblacion.png)

*Consola de BadBlood con operaciones y avance de población.*

[Los cuatro recuentos del directorio](../screenshots/01-infra-recuentos-directorio.png)

[Descripción de BadBlood](https://secframe.com/docs/badblood/whatisbadblood/).

## 6. Ubuntu Server

Preparar el host del SIEM y su almacenamiento. El diagrama identifica Ubuntu-SOC en `10.10.10.30`. Según las notas, el disco de 15 GB llegó al límite durante las búsquedas. Se añadió un disco de 30 GB y se amplió el volumen LVM y el sistema de archivos. Las notas también registran que se permitió SSH antes de activar UFW.

La prueba TCP y la interfaz Splunk corroboran el uso del host. No se encontró una captura del instalador, de LVM ni de UFW. Quedan sin confirmar la versión de Ubuntu, el esquema de particiones y las reglas efectivas de firewall.

[Prueba de conectividad hacia Ubuntu-SOC](../screenshots/18-telemetry-dc-receptor-tcp.png)

[Instalación de Ubuntu Server](https://ubuntu.com/server/docs/installation/).

## 7. Splunk Enterprise

Concentrar recepción y análisis en Ubuntu-SOC. El Word registra la instalación de **Splunk Enterprise 10.4.2** desde un paquete `.deb`, el primer arranque y el inicio automático. También describe un arranque como root y un diagnóstico de protocolo al acceder a Splunk Web. Se trata del registro histórico. Para repetir la instalación, consulta la guía del fabricante y revisa cuenta de servicio, TLS y alcance de la interfaz.

El navegador histórico muestra la versión 10.4.2. Las notas y el diagrama registran Splunk Web en `8000`. Faltan la salida del instalador, el estado persistente del servicio y un inventario corroborado de add-ons y TLS.

[Splunk Web en uso durante las búsquedas](../screenshots/14-telemetry-splunk-sysmon-394.png)

[Instalación de Splunk Enterprise en Linux](https://help.splunk.com/en/splunk-enterprise/administer/install-and-upgrade/10.4/install-splunk-enterprise-on-linux-or-macos/install-on-linux).

## 8. Índice y recepción

Recibir datos de Windows en un índice dedicado. Las notas registran `ad_lab` y `9997/TCP`. Desde DC01, `Test-NetConnection` hacia Ubuntu-SOC devolvió `TcpTestSucceeded : True`. Por separado, el inventario de Splunk muestra resultados de Windows en el índice.

La prueba TCP acredita alcance del puerto. El inventario por fuente acredita presencia de datos en la ventana consultada. Faltan la configuración efectiva del receptor y la política de retención del índice.

![DC01 alcanza TCP 9997 y SplunkForwarder aparece en estado Running.](../screenshots/18-telemetry-dc-receptor-tcp.png)

*DC01 alcanza TCP 9997 y SplunkForwarder aparece en estado Running.*

[Habilitar un receptor](https://help.splunk.com/en/data-management/forward-data/universal-forwarder-manual/10.4/configure-the-universal-forwarder/enable-a-receiver-for-splunk-enterprise) · [Crear índices de eventos](https://help.splunk.com/en/splunk-enterprise/administer/manage-indexers-and-indexer-clusters/10.4/manage-indexes/create-custom-indexes).

## 9. Splunk Universal Forwarder

Recolectar registros en las dos máquinas Windows. Según las notas, el instalador de la estación omitió la pantalla del receptor y se añadió `10.10.10.30:9997` manualmente. También registran un error de acceso al canal Sysmon. La ingesta se observó después de cambiar el servicio a Local System y reiniciar la VM. En una instalación nueva, primero se deben revisar los permisos requeridos por el canal.

La consola de DC01 muestra entradas para Security, System, Application, Directory Service y DNS Server con `renderXml = 1`, `index = ad_lab` y `start_from = oldest`, además del servicio en `Running`. El inventario visible corrobora cuatro de esos canales para DC01 en la ventana capturada. No muestra Application de ese equipo. Quedan pendientes versiones efectivas, configuraciones finales, cuentas actuales, add-ons y `useACK`.

![Edición de entradas de eventos de DC01 y comprobación de SplunkForwarder.](../screenshots/17-telemetry-dc-forwarder-inputs.png)

*Edición de entradas de eventos de DC01 y comprobación de SplunkForwarder.*

En DC01 descargué el **MSI x64 10.4.2**, comprobé su tamaño y ejecuté el instalador en modo silencioso. En el [comando visible](../screenshots/18-telemetry-dc-receptor-tcp.png) configuré el receptor `10.10.10.30:9997`, el arranque automático y la recolección inicial de Security, System y Application. La versión del paquete descargado queda documentada. Falta comprobar la versión efectiva instalada en cada máquina.

![Consola de DC01 con la descarga del MSI y su tamaño](../screenshots/22-telemetry-dc-descarga-forwarder.png)

*La URL del proveedor identifica el paquete x64 10.4.2. La consola confirma el archivo local después de la descarga.*

![Consola de la estación mostrando el destino activo del forwarder](../screenshots/20-telemetry-estacion-forwarder-activo.png)

*En la estación, list forward-server muestra 10.10.10.30:9997 como activo y el servicio aparece en Running.*

En una comprobación posterior, el servicio de DC01 estaba en `Running`, aunque la primera consulta del destino falló al autenticar. La consulta posterior mostró `10.10.10.30:9997` activo y ningún destino configurado inactivo. La captura documenta esa secuencia. La causa de la recuperación queda sin determinar. La [búsqueda de Security de DC01](../screenshots/23-telemetry-splunk-dc-security.png) verifica por separado la recepción de eventos en Splunk.

![Consola de DC01 con el estado del servicio y la comprobación del destino](../screenshots/25-telemetry-dc-forwarder-active.png)

*La consola muestra la cuenta genérica `admin`, los prompts sin valores de contraseña, el fallo de autenticación y la comprobación posterior del destino.*

[Instalación de Universal Forwarder en Windows](https://help.splunk.com/en/data-management/forward-data/universal-forwarder-manual/10.4/install-the-universal-forwarder/install-a-windows-universal-forwarder) · [Ingesta de eventos Windows](https://help.splunk.com/en/splunk-enterprise/get-data-in/get-started-with-getting-data-in/9.4/get-windows-data/how-to-get-windows-data-into-your-splunk-deployment).

## 10. Sysmon

Generar telemetría de procesos en la estación. SwiftOnSecurity sirvió como punto de partida. La consola registra Sysmon `v15.21`, carga de `sysmonconfig-export.xml` con esquema `4.50`, esquema del binario `4.91`, validación e inicio de controlador y servicio. El servicio `Sysmon64` aparece en `Running`.

Splunk recibió `Microsoft-Windows-Sysmon/Operational`. El [fragmento LSASS](sysmon_lsass_rule.xml) es un ejemplo `ProcessAccess` con raíz `RuleGroup` para integrar en `EventFiltering`. Quedan pendientes el XML completo desplegado, la revisión exacta de SwiftOnSecurity, el cotejo de inclusiones y exclusiones y la prueba del fragmento con eventos. Para revisar el esquema del binario, Microsoft documenta `sysmon64.exe -s`.

![Instalación de Sysmon con versión, esquemas y estado del servicio.](../screenshots/08-telemetry-instalacion-sysmon.png)

*Instalación de Sysmon con versión, esquemas y estado del servicio.*

[Sysmon en Microsoft Learn](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) · [Configuración SwiftOnSecurity](https://github.com/SwiftOnSecurity/sysmon-config).

## 11. Conectividad telemetría e ingesta

Comprobar resolución, alcance del receptor y disponibilidad de eventos por separado. El inventario histórico agrupó por host, fuente y tipo de fuente: **24.242 eventos y ocho filas** en esa ventana. Incluye Sysmon de la estación y Security de DC01. La búsqueda histórica de `EventCode=1` devolvió **394 eventos** en la ventana de últimas 24 horas configurada en la captura. La de **61 eventos** corresponde a otra búsqueda del canal con ventana en tiempo real y sin ese filtro.

Una búsqueda aparte restringida a `host=DC01` y `XmlWinEventLog:Security` devolvió **539 eventos**. La hora de cierre de esa consulta difiere de la del inventario agregado, que muestra 533 eventos Security de DC01 para su propia ventana.

La [comprobación histórica de Kerberos 4768](../screenshots/26-blueteam-kerberos-validation.png) muestra dos eventos del servicio `krbtgt` en DC01. La tabla omite el tipo de cifrado y la prueba posterior al endurecimiento sigue pendiente.

Faltan exportaciones depuradas, medidas de pérdida y latencia y retests. Los comandos de PowerShell son referencias actuales. La SPL conserva el filtro histórico sin fijar una ventana temporal.

```powershell
Resolve-DnsName -Type SRV '_ldap._tcp.dc._msdcs.tecno.local'
Test-NetConnection 10.10.10.30 -Port 9997
```

```spl
index=ad_lab source="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=1
```

![Inventario histórico de fuentes en ad_lab.](../screenshots/19-telemetry-splunk-inventario.png)

*Inventario histórico de fuentes en ad_lab.*

![Tabla de eventos Security de DC01 con 539 resultados](../screenshots/23-telemetry-splunk-dc-security.png)

*El filtro combina el índice ad_lab, el alias DC01 y la fuente XML. Las filas conservan fecha, origen y tipo de fuente.*

![Búsqueda separada que muestra 61 coincidencias del canal Sysmon.](../screenshots/07-telemetry-splunk-sysmon-operational.png)

*Búsqueda separada que muestra 61 coincidencias del canal Sysmon.*

[Vista histórica con 394 eventos de creación de procesos](../screenshots/14-telemetry-splunk-sysmon-394.png)

[Resolve-DnsName](https://learn.microsoft.com/en-us/powershell/module/dnsclient/resolve-dnsname) · [Test-NetConnection](https://learn.microsoft.com/en-us/powershell/module/nettcpip/test-netconnection) · [Eventos Windows en Splunk](https://help.splunk.com/en/splunk-enterprise/get-data-in/get-started-with-getting-data-in/9.4/get-windows-data/how-to-get-windows-data-into-your-splunk-deployment).

## Referencia de endurecimiento

Esta consulta de solo lectura devuelve un recuento de cuentas con la propiedad de preautenticación desactivada en el ámbito consultado.

```powershell
Get-ADUser -Filter 'DoesNotRequirePreAuth -eq $true' -Properties DoesNotRequirePreAuth | Measure-Object
```

En el laboratorio, la consola registró `RunAsPPL` como `REG_DWORD` con valor `1` en `HKLM\SYSTEM\CurrentControlSet\Control\Lsa`. La denegación posterior requiere comprobar el arranque protegido de LSASS y el detalle del aviso de Defender. WinInit 12 y los eventos Defender 1116/1117 son referencias para ese cotejo. No se recuperaron esos registros.

[Protección LSA](https://learn.microsoft.com/en-us/windows-server/security/credentials-protection-and-management/configuring-additional-lsa-protection) · [Eventos de Defender](https://learn.microsoft.com/en-us/defender-endpoint/troubleshoot-microsoft-defender-antivirus).
