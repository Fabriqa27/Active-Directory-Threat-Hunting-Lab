# Active Directory Threat Hunting Lab

[Español](README.md) · [English](README.en.md)

Monté un laboratorio de Active Directory en VirtualBox para investigar señales de acceso a LSASS, autenticación Kerberos y enumeración con SharpHound. Centralicé telemetría de Windows en Splunk, redacté consultas SPL y reglas Sigma experimentales y documenté qué muestran las comprobaciones de endurecimiento.

**Tecnologías** VirtualBox · Windows Server / AD DS · Windows 10 · Ubuntu Server · Splunk Enterprise / Universal Forwarder · Sysmon · SPL · Sigma

[Arquitectura](#arquitectura) · [Implementación](#implementación) · [Investigaciones](#investigaciones) · [Endurecimiento](#endurecimiento) · [Validaciones](#validaciones) · [Lecciones](#lecciones) · [Créditos](#créditos)

## Arquitectura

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

DC01 presta AD DS y DNS para `tecno.local`. Ubuntu-SOC aloja Splunk Enterprise **10.4.2**, Splunk Web en `8000` y el índice `ad_lab`. El esquema resume los flujos principales observados. La [topología detallada](architecture/lab-topology.md) recoge el alcance del diseño.

## Implementación

La [guía de implementación](configs/README.md) recorre las once etapas, desde VirtualBox y la unión al dominio hasta la comprobación de ingesta. Incluye el contexto del receptor `9997/TCP`, las entradas de DC01 y la instalación de Sysmon.

**2.492 usuarios · 547 grupos · 223 OU · 101 equipos**

Estos son los totales observados en el directorio. Las notas y las capturas documentan la población con BadBlood. Atribuir cada objeto al script requeriría una línea base anterior.

![Cuatro consultas de recuento de Active Directory en PowerShell](screenshots/01-infra-recuentos-directorio.png)

*La consola conserva cada comando y el total de su clase de objeto.*

En DC01, la prueba TCP a Ubuntu-SOC devolvió `True`. El comando de instalación muestra el receptor y el servicio aparece en `Running`.

![Consola de DC01 con la prueba TCP, el comando MSI y el estado del forwarder](screenshots/18-telemetry-dc-receptor-tcp.png)

*La captura reúne los parámetros de instalación visibles y la comprobación del puerto 9997.*

![Splunk Search con el histograma de Sysmon y una tabla que muestra 394 eventos](screenshots/14-telemetry-splunk-sysmon-394.png)

*Esta búsqueda filtró el canal Sysmon por EventCode=1. La guía conserva la vista separada de 61 coincidencias y el inventario de 24.242 eventos.*

Las capturas conservan regiones continuas del laboratorio, que incluye datos sintéticos generados con BadBlood. Las cuentas ficticias confirmadas por el autor se muestran completas. Las máscaras opacas protegen el contenido sensible y las opciones operativas excluidas de las capturas.

## Investigaciones

Ejecuté SharpHound y Rubeus desde una sesión de dominio estándar en el laboratorio autorizado. La prueba separada de Mimikatz se hizo después de cambiar de sesión a una cuenta administrativa que ya controlaba. El cambio de sesión y la procedencia del privilegio constan como confirmación del autor. El material de autenticación quedó privado.

### Acceso a LSASS

La [búsqueda de tres eventos](screenshots/05-blueteam-sysmon-acceso-lsass.png) conserva el filtro histórico `EventCode=10` con destino `lsass.exe`. Una búsqueda separada devolvió **29 resultados** al proyectar `SourceImage`, `TargetImage`, `GrantedAccess` y `CallTrace`. Las filas visibles incluyen `svchost.exe` y `Sysmon64.exe` apuntando a LSASS. Esos campos ayudan al triaje. La atribución a una herramienta concreta necesita evidencia adicional.

[Sigma](detections/lsass_process_access.yml) · [SPL](queries/lsass_access.spl) · [T1003.001](https://attack.mitre.org/techniques/T1003/001/)

![Tabla de Splunk con procesos de origen, destino LSASS y permisos](screenshots/21-blueteam-lsass-campos-acceso.png)

*Los valores de GrantedAccess y los tramos visibles de CallTrace permiten revisar el contexto de cada acceso.*

### Kerberos

En la muestra histórica filtrada por RC4, las filas visibles de Security 4768 muestran `TicketEncryptionType=0x17`, `PreAuthType=0` y `Status=0x0` juntos. El total de 332 pertenece a la búsqueda filtrada por RC4. La captura solo permite comprobar esas combinaciones en las filas visibles. La [referencia separada AES256](screenshots/02-blueteam-kerberos-referencia-aes256.png) muestra `0x12` y `PreAuthType=2`. La diferencia entre muestras no prueba una degradación de cifrado.

[Sigma](detections/asrep_roasting_rc4.yml) · [SPL](queries/asrep_roasting.spl) · [T1558.004](https://attack.mitre.org/techniques/T1558/004/)

![Resultados de Security 4768 con RC4 y PreAuthType cero](screenshots/06-blueteam-kerberos-rc4-historico.png)

*Las columnas permiten cotejar los valores por fila. El contador corresponde al filtro RC4.*

### SharpHound

La consulta histórica abarcó `EventCode=1` y `11`. La tabla proyectó un resultado con `SharpHound.exe` y omitió la columna de código de evento. La rama actual para creación de un archivo `_BloodHound.zip` sigue pendiente de validación con Sysmon 11 y puede omitir nombres personalizados. El recuento histórico de consola de 3.603 era progreso reportado. El listado separado del ZIP acredita siete tipos de JSON, con su contenido pendiente de verificación.

[Sigma](detections/sharphound_enumeration.yml) · [SPL](queries/sharphound_enumeration.spl) · [T1087.002](https://attack.mitre.org/techniques/T1087/002/)

![Resultado histórico de SharpHound con las columnas de proceso](screenshots/11-blueteam-sharphound-resultado-historico.png)

*La fila conserva las rutas de SharpHound y PowerShell. La tabla omite el código de evento. La cuenta ficticia queda visible y las opciones de la invocación permanecen ocultas.*

## Endurecimiento

Antes del ajuste había cuentas con `DoesNotRequirePreAuth` activado. Después, la consulta de esa propiedad devolvió **cero** en el ámbito consultado. Queda pendiente comprobar los eventos 4768 posteriores al cambio.

![Consulta de Active Directory con filas de cuentas antes del ajuste](screenshots/24-remediation-preautenticacion-antes.png)

*El prompt identifica la cuenta administrativa genérica del laboratorio. Las columnas Name y SamAccountName muestran las cuentas ficticias autorizadas. La salida anterior muestra una lista con resultados y carece de un total.*

![Consulta de Active Directory con Count igual a cero después del ajuste](screenshots/03-remediation-preautenticacion-recuento-posterior.png)

*El cero corresponde a la comprobación de la propiedad en el ámbito consultado.*

La [consola de configuración](screenshots/04-remediation-lsa-runasppl-ajuste.png) registra `RunAsPPL=1`. En otro momento, la consola mostró acceso denegado y Windows presentó un aviso de Microsoft Defender. La captura no identifica qué disparó el aviso, qué acción tomó Defender ni qué causó la denegación. Quedan pendientes el detalle de Defender para ese intento y WinInit 12 tras el reinicio. Credential Guard quedó fuera del ejercicio. [Protección LSA](https://learn.microsoft.com/en-us/windows-server/security/credentials-protection-and-management/configuring-additional-lsa-protection) · [Eventos de Defender](https://learn.microsoft.com/en-us/defender-endpoint/troubleshoot-microsoft-defender-antivirus) · [Credential Guard](https://learn.microsoft.com/en-us/windows/security/identity-protection/credential-guard/configure).

![Ventana de comandos con acceso denegado y aviso de Seguridad de Windows](screenshots/12-remediation-intento-posterior-denegado.png)

*La captura conserva el nombre del ejecutable, la denegación y el aviso de Defender. La alerta carece del detalle necesario para atribuir el bloqueo. Los argumentos de extracción están ocultos.*

## Validaciones

| Control | Resultado documentado | Pendiente |
| --- | --- | --- |
| Ingesta | Sysmon de la estación y Security de DC01 en `ad_lab`. Los 394 eventos y las 61 coincidencias pertenecen a búsquedas distintas. | Configuración efectiva de los forwarders, add-ons y `useACK`. |
| Detecciones | Sigma CLI informó 0 errores de regla o condición, 5 avisos y 3 conversiones a SPL. | Prueba con eventos representativos y comprobación de extracciones locales, incluida la rama Sysmon 11. |
| Sysmon | Captura de instalación y fragmento XML ilustrativo. | XML completo efectivo, efecto del fragmento y cobertura. |
| Controles AD y LSA | Recuento posterior de cero, ajuste de registro y denegación observada. | Retest de Kerberos y causa de la denegación. |

La [revisión de Sigma](detections/README.md) explica los avisos y la diferencia entre las fuentes de la conversión Windows y las consultas manuales del laboratorio. La [vista de 61 coincidencias](screenshots/07-telemetry-splunk-sysmon-operational.png) queda como evidencia independiente.

## Lecciones

Un puerto accesible y un servicio en ejecución son comprobaciones intermedias. El inventario por fuente me permitió comprobar qué canales aparecían realmente en el índice. Mostrar la consulta y su ventana junto a la tabla también evitó confundir recuentos. Para atribuir un bloqueo hacen falta registros del control efectivo y del intento en cuestión.

## Créditos

Laboratorio, documentación y reglas originales de **Fabricio Quesada Araya**. Referencias de implementación y contexto: [Oracle VirtualBox](https://docs.oracle.com/en/virtualization/virtualbox/7.2/user/networkingdetails.html) · [Microsoft AD DS](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/deploy/install-active-directory-domain-services--level-100-) · [BadBlood de Secframe](https://secframe.com/docs/badblood/whatisbadblood/) · [Microsoft Sysinternals Sysmon](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) · [SwiftOnSecurity](https://github.com/SwiftOnSecurity/sysmon-config) · [Splunk Enterprise](https://help.splunk.com/en/splunk-enterprise/administer/install-and-upgrade/10.4/install-splunk-enterprise-on-linux-or-macos/install-on-linux). La [licencia MIT](LICENSE) cubre las contribuciones originales licenciables del autor. Las interfaces, capturas, marcas, referencias y herramientas de terceros conservan sus condiciones y derechos aplicables.
